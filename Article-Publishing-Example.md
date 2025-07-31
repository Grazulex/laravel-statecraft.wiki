# 📝 Article Publishing Example

A comprehensive content management workflow showcasing editorial processes with Laravel Statecraft.

## 📖 Overview

This example demonstrates a sophisticated article publishing workflow that includes:

- **Multi-stage editorial process** - Draft, review, revision, approval
- **Role-based permissions** - Authors, editors, publishers with different capabilities
- **Collaborative workflows** - Multiple reviewers and approval processes
- **Publication scheduling** - Automatic publishing at scheduled times
- **Content moderation** - Flagging and removal processes

## 🎯 Workflow States

### State Diagram

```
draft → submitted → under_review → approved → published
  ↓        ↓            ↓           ↓
rejected ← rejected ← needs_revision ← rejected
  ↓        ↓            ↓           ↓
archived ← archived ← archived ← archived
```

### State Definitions

- **draft** - Author is writing the article
- **submitted** - Article submitted for editorial review
- **under_review** - Editor is reviewing the article
- **needs_revision** - Editor requests changes from author
- **approved** - Article approved for publication
- **published** - Article is live on the site
- **rejected** - Article rejected by editor
- **archived** - Article removed from active use

## ⚙️ YAML Configuration

```yaml
name: ArticleStateMachine
model: App\Models\Article
initial_state: draft
description: "Content management and publishing workflow"

config:
  enable_history: true
  enable_events: true

states:
  - name: draft
    description: "Article being written by author"
    metadata:
      color: "#94A3B8"
      icon: "edit"
      permissions: ["author", "editor"]
      
  - name: submitted
    description: "Article submitted for review"
    metadata:
      color: "#3B82F6"
      icon: "send"
      permissions: ["editor"]
      
  - name: under_review
    description: "Article being reviewed by editor"
    metadata:
      color: "#F59E0B"
      icon: "eye"
      permissions: ["editor"]
      
  - name: needs_revision
    description: "Article requires author revisions"
    metadata:
      color: "#EF4444"
      icon: "edit-3"
      permissions: ["author", "editor"]
      
  - name: approved
    description: "Article approved for publication"
    metadata:
      color: "#10B981"
      icon: "check"
      permissions: ["publisher"]
      
  - name: published
    description: "Article is live on the website"
    metadata:
      color: "#059669"
      icon: "globe"
      permissions: ["publisher"]
      
  - name: rejected
    description: "Article rejected by editorial team"
    metadata:
      color: "#DC2626"
      icon: "x"
      permissions: ["editor"]
      
  - name: archived
    description: "Article archived and hidden"
    metadata:
      color: "#6B7280"
      icon: "archive"
      permissions: ["admin"]

transitions:
  - name: submit
    description: "Submit article for editorial review"
    from: [draft, needs_revision]
    to: submitted
    guard: ArticleCompleteGuard
    action: NotifyEditorsAction
    
  - name: start_review
    description: "Editor begins reviewing article"
    from: submitted
    to: under_review
    guard: IsEditorGuard
    action: AssignReviewerAction
    
  - name: request_revision
    description: "Request revisions from author"
    from: under_review
    to: needs_revision
    guard: IsEditorGuard
    action: SendRevisionRequestAction
    
  - name: approve
    description: "Approve article for publication"
    from: under_review
    to: approved
    guard:
      and:
        - IsEditorGuard
        - ContentQualityGuard
        - not: HasPlagiarismGuard
    action: SendApprovalNotificationAction
    
  - name: publish
    description: "Publish article to website"
    from: approved
    to: published
    guard: IsPublisherGuard
    actions: [PublishArticleAction, IndexForSearchAction, NotifySubscribersAction]
    
  - name: reject
    description: "Reject article"
    from: [submitted, under_review]
    to: rejected
    guard: IsEditorGuard
    action: SendRejectionNotificationAction
    
  - name: archive
    description: "Archive article"
    from: [published, rejected, needs_revision]
    to: archived
    guard: CanArchiveGuard
    action: ArchiveArticleAction
    
  - name: republish
    description: "Re-publish archived article"
    from: archived
    to: published
    guard:
      and:
        - IsPublisherGuard
        - ContentStillValidGuard
    action: RepublishArticleAction
```

## 🛡️ Guards Implementation

### Article Completeness Guard

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;

class ArticleCompleteGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        // Check required fields
        if (empty($model->title) || empty($model->content)) {
            return false;
        }
        
        // Check minimum content length
        if (str_word_count($model->content) < 100) {
            return false;
        }
        
        // Check for featured image
        if (!$model->featured_image && $model->category->requires_image) {
            return false;
        }
        
        // Check SEO requirements
        if (empty($model->meta_description) || empty($model->slug)) {
            return false;
        }
        
        return true;
    }
}
```

### Permission-Based Guards

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Auth;

class IsEditorGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        $user = Auth::user();
        
        return $user && (
            $user->hasRole('editor') ||
            $user->hasRole('admin') ||
            ($user->hasRole('senior_author') && $model->author_id === $user->id)
        );
    }
}

class IsPublisherGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        $user = Auth::user();
        
        return $user && (
            $user->hasRole('publisher') ||
            $user->hasRole('admin')
        );
    }
}

class IsAuthorOrEditorGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        $user = Auth::user();
        
        if (!$user) {
            return false;
        }
        
        // Author can edit their own articles
        if ($model->author_id === $user->id) {
            return true;
        }
        
        // Editors can edit any article
        return $user->hasRole(['editor', 'admin']);
    }
}
```

### Content Quality Guards

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;
use App\Services\ContentModerationService;

class ContentQualityGuard implements Guard
{
    public function __construct(
        private ContentModerationService $moderationService
    ) {}

    public function passes(Model $model, array $context = []): bool
    {
        // Check content moderation
        $moderationResult = $this->moderationService->moderateContent($model->content);
        
        if ($moderationResult['inappropriate_content']) {
            return false;
        }
        
        // Check readability score
        if ($moderationResult['readability_score'] < 60) {
            return false;
        }
        
        // Check for spam patterns
        if ($moderationResult['spam_score'] > 0.3) {
            return false;
        }
        
        return true;
    }
}

class HasPlagiarismGuard implements Guard
{
    public function __construct(
        private PlagiarismDetectionService $plagiarismService
    ) {}

    public function passes(Model $model, array $context = []): bool
    {
        $result = $this->plagiarismService->checkPlagiarism($model->content);
        
        // Fail if plagiarism score is too high
        return $result['similarity_score'] < 0.15; // Less than 15% similarity
    }
}
```

## ⚡ Actions Implementation

### Editorial Workflow Actions

```php
<?php

namespace App\Actions;

use Grazulex\LaravelStatecraft\Contracts\Action;
use Illuminate\Database\Eloquent\Model;
use App\Services\NotificationService;

class NotifyEditorsAction implements Action
{
    public function __construct(
        private NotificationService $notificationService
    ) {}

    public function execute(Model $model, array $context = []): void
    {
        // Get available editors for this category
        $editors = User::whereHas('roles', function ($query) {
                $query->where('name', 'editor');
            })
            ->whereHas('categories', function ($query) use ($model) {
                $query->where('id', $model->category_id);
            })
            ->get();
        
        // Notify each editor
        foreach ($editors as $editor) {
            $this->notificationService->send($editor, 'article_submitted', [
                'article' => $model,
                'author' => $model->author,
                'submitted_at' => now(),
                'url' => route('admin.articles.review', $model->id)
            ]);
        }
        
        // Update article metadata
        $model->update([
            'submitted_at' => now(),
            'submitted_by' => auth()->id(),
            'editor_notified' => true
        ]);
    }
}

class AssignReviewerAction implements Action
{
    public function execute(Model $model, array $context = []): void
    {
        $reviewer = auth()->user();
        
        // Assign reviewer
        $model->update([
            'reviewer_id' => $reviewer->id,
            'review_started_at' => now(),
            'review_deadline' => now()->addDays(3)
        ]);
        
        // Create review record
        $model->reviews()->create([
            'reviewer_id' => $reviewer->id,
            'status' => 'in_progress',
            'started_at' => now()
        ]);
        
        // Notify author that review has started
        $this->notificationService->send($model->author, 'review_started', [
            'article' => $model,
            'reviewer' => $reviewer,
            'estimated_completion' => now()->addDays(3)
        ]);
    }
}
```

### Publishing Actions

```php
<?php

namespace App\Actions;

use Grazulex\LaravelStatecraft\Contracts\Action;
use Illuminate\Database\Eloquent\Model;
use App\Services\SearchIndexService;
use App\Services\CDNService;
use App\Services\SocialMediaService;

class PublishArticleAction implements Action
{
    public function __construct(
        private SearchIndexService $searchService,
        private CDNService $cdnService,
        private SocialMediaService $socialService
    ) {}

    public function execute(Model $model, array $context = []): void
    {
        // Set publication timestamp
        $publishedAt = $context['publish_at'] ?? now();
        
        $model->update([
            'published_at' => $publishedAt,
            'published_by' => auth()->id(),
            'is_published' => true,
            'view_count' => 0
        ]);
        
        // Generate and cache static version
        $this->cdnService->generateStaticVersion($model);
        
        // Update sitemap
        $this->generateSitemap();
        
        // Notify author of publication
        $this->notificationService->send($model->author, 'article_published', [
            'article' => $model,
            'published_at' => $publishedAt,
            'url' => $model->public_url
        ]);
        
        // Schedule social media posts if configured
        if ($model->auto_share) {
            $this->socialService->scheduleSharing($model);
        }
    }
}

class IndexForSearchAction implements Action
{
    public function __construct(
        private SearchIndexService $searchService
    ) {}

    public function execute(Model $model, array $context = []): void
    {
        // Index article for search
        $this->searchService->index($model, [
            'title' => $model->title,
            'content' => strip_tags($model->content),
            'excerpt' => $model->excerpt,
            'tags' => $model->tags->pluck('name')->toArray(),
            'category' => $model->category->name,
            'author' => $model->author->name,
            'published_at' => $model->published_at,
            'reading_time' => $model->estimated_reading_time
        ]);
        
        // Update search statistics
        $model->update(['indexed_at' => now()]);
    }
}

class NotifySubscribersAction implements Action
{
    public function execute(Model $model, array $context = []): void
    {
        // Get subscribers for this category/author
        $subscribers = $model->category->subscribers()
            ->where('email_notifications', true)
            ->get();
        
        // Also get author followers
        $authorSubscribers = $model->author->followers()
            ->where('email_notifications', true)
            ->get();
        
        $allSubscribers = $subscribers->merge($authorSubscribers)->unique('id');
        
        // Queue email notifications
        foreach ($allSubscribers as $subscriber) {
            dispatch(new SendNewArticleNotification($subscriber, $model))
                ->delay(now()->addMinutes(rand(1, 30))); // Spread out emails
        }
        
        // Update notification stats
        $model->update([
            'subscribers_notified' => $allSubscribers->count(),
            'notifications_sent_at' => now()
        ]);
    }
}
```

## 📊 Model Implementation

### Article Model

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Grazulex\LaravelStatecraft\HasStateMachine;
use Grazulex\LaravelStatecraft\HasStateHistory;

class Article extends Model
{
    use HasFactory, HasStateMachine, HasStateHistory;
    
    protected $stateMachine = 'ArticleStateMachine';
    
    protected $fillable = [
        'title',
        'slug',
        'content',
        'excerpt',
        'meta_description',
        'featured_image',
        'author_id',
        'category_id',
        'status',
        'published_at',
        'scheduled_at',
        'is_featured',
        'allow_comments',
        'auto_share'
    ];
    
    protected $casts = [
        'published_at' => 'datetime',
        'scheduled_at' => 'datetime',
        'submitted_at' => 'datetime',
        'review_started_at' => 'datetime',
        'review_deadline' => 'datetime',
        'is_featured' => 'boolean',
        'allow_comments' => 'boolean',
        'auto_share' => 'boolean',
        'indexed_at' => 'datetime'
    ];
    
    // Relationships
    public function author()
    {
        return $this->belongsTo(User::class, 'author_id');
    }
    
    public function category()
    {
        return $this->belongsTo(Category::class);
    }
    
    public function tags()
    {
        return $this->belongsToMany(Tag::class);
    }
    
    public function reviews()
    {
        return $this->hasMany(ArticleReview::class);
    }
    
    public function comments()
    {
        return $this->hasMany(Comment::class);
    }
    
    // Scopes
    public function scopePublished($query)
    {
        return $query->where('status', 'published')
                    ->where('published_at', '<=', now());
    }
    
    public function scopeByAuthor($query, $authorId)
    {
        return $query->where('author_id', $authorId);
    }
    
    public function scopeInCategory($query, $categoryId)
    {
        return $query->where('category_id', $categoryId);
    }
    
    // Helper methods
    public function getPublicUrlAttribute(): string
    {
        return route('articles.show', $this->slug);
    }
    
    public function getEstimatedReadingTimeAttribute(): int
    {
        $wordCount = str_word_count(strip_tags($this->content));
        return max(1, round($wordCount / 200)); // 200 words per minute
    }
    
    public function canBeEditedBy(User $user): bool
    {
        // Authors can edit their own drafts and revisions
        if ($this->author_id === $user->id && 
            in_array($this->status, ['draft', 'needs_revision'])) {
            return true;
        }
        
        // Editors can edit any article not yet published
        if ($user->hasRole(['editor', 'admin']) && 
            !in_array($this->status, ['published', 'archived'])) {
            return true;
        }
        
        return false;
    }
}
```

### Database Migration

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::create('articles', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->string('slug')->unique();
            $table->longText('content');
            $table->text('excerpt')->nullable();
            $table->string('meta_description')->nullable();
            $table->string('featured_image')->nullable();
            
            $table->foreignId('author_id')->constrained('users');
            $table->foreignId('category_id')->constrained();
            $table->foreignId('reviewer_id')->nullable()->constrained('users');
            
            $table->string('status')->default('draft');
            
            // Publishing information
            $table->timestamp('published_at')->nullable();
            $table->timestamp('scheduled_at')->nullable();
            $table->foreignId('published_by')->nullable()->constrained('users');
            
            // Editorial workflow
            $table->timestamp('submitted_at')->nullable();
            $table->foreignId('submitted_by')->nullable()->constrained('users');
            $table->timestamp('review_started_at')->nullable();
            $table->timestamp('review_deadline')->nullable();
            
            // SEO and features
            $table->boolean('is_featured')->default(false);
            $table->boolean('allow_comments')->default(true);
            $table->boolean('auto_share')->default(false);
            
            // Statistics
            $table->integer('view_count')->default(0);
            $table->integer('subscribers_notified')->default(0);
            $table->timestamp('notifications_sent_at')->nullable();
            $table->timestamp('indexed_at')->nullable();
            
            $table->timestamps();
            
            $table->index(['status', 'published_at']);
            $table->index(['author_id', 'status']);
            $table->index('category_id');
        });
    }

    public function down()
    {
        Schema::dropIfExists('articles');
    }
};
```

## 🎯 Event Integration

### Article State Event Listener

```php
<?php

namespace App\Listeners;

use Grazulex\LaravelStatecraft\Events\StateTransitioned;
use App\Models\Article;
use App\Services\AnalyticsService;
use App\Services\NotificationService;

class ArticleStateTransitionListener
{
    public function __construct(
        private AnalyticsService $analytics,
        private NotificationService $notificationService
    ) {}

    public function handle(StateTransitioned $event): void
    {
        if (!$event->model instanceof Article) {
            return;
        }

        $article = $event->model;
        
        // Track analytics
        $this->analytics->trackArticleStateChange($article, $event->from, $event->to);
        
        // Handle specific transitions
        match ($event->to) {
            'submitted' => $this->handleSubmission($article),
            'under_review' => $this->handleReviewStart($article),
            'needs_revision' => $this->handleRevisionRequest($article),
            'approved' => $this->handleApproval($article),
            'published' => $this->handlePublication($article),
            'rejected' => $this->handleRejection($article),
            default => null,
        };
    }
    
    private function handleSubmission(Article $article): void
    {
        // Update editorial metrics
        $article->author->increment('articles_submitted');
        
        // Schedule reminder for editors
        dispatch(new ReviewReminderJob($article))->delay(now()->addDays(2));
    }
    
    private function handleReviewStart(Article $article): void
    {
        // Track review metrics
        $article->reviews()->where('status', 'in_progress')->update([
            'actual_start_time' => now()
        ]);
    }
    
    private function handleRevisionRequest(Article $article): void
    {
        // Notify author with specific feedback
        $this->notificationService->send($article->author, 'revision_requested', [
            'article' => $article,
            'reviewer' => $article->reviewer,
            'feedback' => $article->reviews()->latest()->first()->feedback
        ]);
    }
    
    private function handleApproval(Article $article): void
    {
        // Update author's approval rate
        $this->updateAuthorMetrics($article->author);
        
        // Schedule publication if auto-publish is enabled
        if ($article->category->auto_publish_approved) {
            dispatch(new AutoPublishJob($article))->delay(now()->addMinutes(30));
        }
    }
    
    private function handlePublication(Article $article): void
    {
        // Update publication metrics
        $article->author->increment('articles_published');
        $article->category->increment('articles_count');
        
        // Clear any page caches
        Cache::tags(['articles', 'category:' . $article->category_id])->flush();
    }
    
    private function handleRejection(Article $article): void
    {
        // Provide constructive feedback
        $latestReview = $article->reviews()->latest()->first();
        
        $this->notificationService->send($article->author, 'article_rejected', [
            'article' => $article,
            'reviewer' => $article->reviewer,
            'feedback' => $latestReview->feedback,
            'suggestions' => $latestReview->suggestions
        ]);
    }
}
```

## 🧪 Testing

### Feature Tests

```php
<?php

namespace Tests\Feature;

use App\Models\Article;
use App\Models\User;
use App\Models\Category;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class ArticleWorkflowTest extends TestCase
{
    use RefreshDatabase;
    
    public function test_complete_editorial_workflow()
    {
        $author = User::factory()->author()->create();
        $editor = User::factory()->editor()->create();
        $publisher = User::factory()->publisher()->create();
        
        $article = Article::factory()->create([
            'author_id' => $author->id,
            'title' => 'Test Article',
            'content' => str_repeat('This is test content. ', 50) // 200+ words
        ]);
        
        // Start in draft
        $this->assertEquals('draft', $article->currentState());
        
        // Author submits for review
        $this->actingAs($author);
        $this->assertTrue($article->canTransition('submit'));
        $article->transition('submit');
        $this->assertEquals('submitted', $article->currentState());
        
        // Editor starts review
        $this->actingAs($editor);
        $article->transition('start_review');
        $this->assertEquals('under_review', $article->currentState());
        $this->assertEquals($editor->id, $article->reviewer_id);
        
        // Editor approves
        $article->transition('approve');
        $this->assertEquals('approved', $article->currentState());
        
        // Publisher publishes
        $this->actingAs($publisher);
        $article->transition('publish');
        $this->assertEquals('published', $article->currentState());
        $this->assertNotNull($article->published_at);
    }
    
    public function test_revision_cycle()
    {
        $author = User::factory()->author()->create();
        $editor = User::factory()->editor()->create();
        
        $article = Article::factory()->submitted()->create(['author_id' => $author->id]);
        
        $this->actingAs($editor);
        $article->transition('start_review');
        
        // Request revision
        $article->transition('request_revision');
        $this->assertEquals('needs_revision', $article->currentState());
        
        // Author resubmits
        $this->actingAs($author);
        $article->transition('submit');
        $this->assertEquals('submitted', $article->currentState());
        
        // Can go through review again
        $this->actingAs($editor);
        $article->transition('start_review');
        $article->transition('approve');
        $this->assertEquals('approved', $article->currentState());
    }
    
    public function test_rejection_workflow()
    {
        $article = Article::factory()->underReview()->create();
        $editor = User::factory()->editor()->create();
        
        $this->actingAs($editor);
        $article->transition('reject');
        
        $this->assertEquals('rejected', $article->currentState());
        
        // Can be archived from rejected state
        $admin = User::factory()->admin()->create();
        $this->actingAs($admin);
        $article->transition('archive');
        $this->assertEquals('archived', $article->currentState());
    }
}
```

## 📈 Usage Examples

### Controller Integration

```php
<?php

namespace App\Http\Controllers\Admin;

use App\Models\Article;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;

class ArticleWorkflowController extends Controller
{
    public function submit(Request $request, Article $article): JsonResponse
    {
        $this->authorize('submit', $article);
        
        if (!$article->canTransition('submit')) {
            return response()->json([
                'error' => 'Article cannot be submitted in current state',
                'current_state' => $article->currentState(),
                'required_state' => 'draft or needs_revision'
            ], 422);
        }

        try {
            $article->transition('submit');

            return response()->json([
                'message' => 'Article submitted for review',
                'article' => $article->fresh(),
                'next_steps' => [
                    'description' => 'Your article is now in the editorial queue',
                    'estimated_review_time' => '2-3 business days'
                ]
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'error' => 'Submission failed: ' . $e->getMessage()
            ], 500);
        }
    }
    
    public function approve(Request $request, Article $article): JsonResponse
    {
        $this->authorize('approve', $article);
        
        $request->validate([
            'feedback' => 'nullable|string|max:1000',
            'schedule_publication' => 'nullable|boolean',
            'publish_at' => 'nullable|date|after:now'
        ]);

        if (!$article->canTransition('approve')) {
            return response()->json([
                'error' => 'Article cannot be approved in current state'
            ], 422);
        }

        // Add review feedback
        $article->reviews()->create([
            'reviewer_id' => auth()->id(),
            'action' => 'approved',
            'feedback' => $request->feedback,
            'completed_at' => now()
        ]);

        $article->transition('approve');

        // Schedule publication if requested
        if ($request->schedule_publication && $request->publish_at) {
            dispatch(new ScheduledPublishJob($article, $request->publish_at))
                ->delay($request->publish_at);
        }

        return response()->json([
            'message' => 'Article approved successfully',
            'article' => $article->fresh(),
            'available_actions' => $article->availableTransitions()
        ]);
    }
}
```

## 🚀 Advanced Features

### Scheduled Publishing

```php
<?php

namespace App\Jobs;

use App\Models\Article;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class ScheduledPublishJob implements ShouldQueue
{
    use Queueable, InteractsWithQueue;
    
    public function __construct(
        private Article $article,
        private Carbon $publishAt
    ) {}
    
    public function handle(): void
    {
        // Check if article is still in approved state
        if ($this->article->currentState() !== 'approved') {
            logger()->warning('Scheduled publish cancelled - article state changed', [
                'article_id' => $this->article->id,
                'current_state' => $this->article->currentState()
            ]);
            return;
        }
        
        // Publish the article
        $this->article->transition('publish', [
            'scheduled' => true,
            'publish_at' => $this->publishAt
        ]);
        
        logger()->info('Article published via scheduled job', [
            'article_id' => $this->article->id,
            'scheduled_for' => $this->publishAt
        ]);
    }
}
```

### Bulk Operations

```php
<?php

namespace App\Services;

class BulkArticleService
{
    public function bulkPublish(array $articleIds): array
    {
        $results = ['published' => 0, 'failed' => 0, 'errors' => []];
        
        $articles = Article::whereIn('id', $articleIds)
                          ->where('status', 'approved')
                          ->get();
        
        foreach ($articles as $article) {
            try {
                if ($article->canTransition('publish')) {
                    $article->transition('publish');
                    $results['published']++;
                } else {
                    $results['errors'][] = "Article {$article->id} cannot be published";
                    $results['failed']++;
                }
            } catch (\Exception $e) {
                $results['errors'][] = "Article {$article->id}: " . $e->getMessage();
                $results['failed']++;
            }
        }
        
        return $results;
    }
}
```

## 🚀 Next Steps

This comprehensive editorial workflow example demonstrates:

- **Role-based workflows** with different permission levels
- **Multi-stage approval processes** with revision cycles
- **Content quality controls** with automated moderation
- **Publishing automation** with scheduling and notifications
- **Complete audit trails** for editorial decisions

### Explore More Examples

- [📦 Order Workflow Example](Order-Workflow-Example) - E-commerce processing
- [👤 User Subscription Example](User-Subscription-Example) - Subscription management
- [⚡ Event Usage Example](Event-Usage-Example) - Event-driven patterns

### Advanced Topics

- [🎯 Events System](Events-System) - Editorial event handling
- [📊 State History](State-History) - Editorial audit trails
- [🧪 Testing Guide](Testing-Guide) - Testing editorial workflows
- [⚙️ Configuration Guide](Configuration-Guide) - Advanced configuration

Ready to implement subscription workflows? Check out [👤 User Subscription Example](User-Subscription-Example)!
