# 💡 Examples Collection

Explore comprehensive real-world examples and templates for Laravel Statecraft.

## 📚 Overview

This collection provides complete, working examples that demonstrate Laravel Statecraft's capabilities across different domains and use cases. Each example includes YAML configurations, PHP classes, and detailed documentation.

## 🎯 Quick Start Examples

### Basic State Machine

The simplest possible state machine to get you started:

```yaml
# state-machines/BasicWorkflow.yaml
name: BasicWorkflow
model: App\Models\Document
initial_state: draft

states:
  - name: draft
    description: Document is being written
  - name: published
    description: Document is published

transitions:
  - name: publish
    from: draft
    to: published
```

### Simple Approval Workflow

A basic approval process:

```yaml
# state-machines/ApprovalWorkflow.yaml
name: ApprovalWorkflow
model: App\Models\Request
initial_state: pending

states:
  - name: pending
    description: Awaiting review
  - name: approved
    description: Request approved
  - name: rejected
    description: Request rejected

transitions:
  - name: approve
    from: pending
    to: approved
    guard: IsManagerGuard
    action: SendApprovalNotification
    
  - name: reject
    from: pending
    to: rejected
    guard: IsManagerGuard
    action: SendRejectionNotification
```

## 🏢 Business Domain Examples

### 📦 E-commerce Order Processing

Complete order workflow with payment, inventory, and shipping:

**YAML Configuration:**
```yaml
name: OrderStateMachine
model: App\Models\Order
initial_state: pending

states:
  - name: pending
    description: Order awaiting payment
  - name: paid
    description: Payment confirmed
  - name: processing
    description: Order being prepared
  - name: shipped
    description: Order shipped to customer
  - name: delivered
    description: Order delivered
  - name: cancelled
    description: Order cancelled

transitions:
  - name: pay
    from: pending
    to: paid
    guard: PaymentGuard
    action: ProcessPaymentAction
    
  - name: process
    from: paid
    to: processing
    guard: InventoryGuard
    action: ReserveInventoryAction
    
  - name: ship
    from: processing
    to: shipped
    guards: [AddressGuard, InventoryGuard]
    actions: [CreateShipmentAction, SendTrackingEmailAction]
    
  - name: deliver
    from: shipped
    to: delivered
    action: MarkAsDeliveredAction
    
  - name: cancel
    from: [pending, paid, processing]
    to: cancelled
    action: CancelOrderAction
```

**Model Implementation:**
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Grazulex\LaravelStatecraft\HasStateMachine;

class Order extends Model
{
    use HasStateMachine;
    
    protected $stateMachine = 'OrderStateMachine';
    
    protected $fillable = [
        'customer_id',
        'total',
        'items',
        'shipping_address',
        'status'
    ];
    
    protected $casts = [
        'items' => 'array',
        'shipping_address' => 'array',
        'total' => 'decimal:2'
    ];
    
    public function customer()
    {
        return $this->belongsTo(User::class);
    }
}
```

**Guards Example:**
```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;

class PaymentGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        return $model->total > 0 && 
               $model->customer->hasValidPaymentMethod();
    }
}

class InventoryGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        foreach ($model->items as $item) {
            if (!$this->hasStock($item['product_id'], $item['quantity'])) {
                return false;
            }
        }
        return true;
    }
    
    private function hasStock(int $productId, int $quantity): bool
    {
        // Check inventory logic
        return true;
    }
}
```

### 📝 Content Management System

Article publishing workflow with review process:

```yaml
name: ArticleStateMachine
model: App\Models\Article
initial_state: draft

states:
  - name: draft
    description: Article being written
  - name: submitted
    description: Submitted for review
  - name: under_review
    description: Being reviewed by editor
  - name: published
    description: Article is live
  - name: archived
    description: Article archived

transitions:
  - name: submit
    from: draft
    to: submitted
    guard: ArticleCompleteGuard
    action: NotifyEditorsAction
    
  - name: review
    from: submitted
    to: under_review
    guard: IsEditorGuard
    action: AssignReviewerAction
    
  - name: publish
    from: under_review
    to: published
    guard: IsEditorGuard
    actions: [PublishArticleAction, NotifyAuthorAction]
    
  - name: archive
    from: published
    to: archived
    guard: IsEditorGuard
    action: ArchiveArticleAction
```

### 👤 User Registration & Onboarding

Multi-step user verification and onboarding:

```yaml
name: UserOnboardingStateMachine
model: App\Models\User
initial_state: registered

states:
  - name: registered
    description: User just registered
  - name: email_verified
    description: Email verified
  - name: profile_completed
    description: Profile information completed
  - name: active
    description: Fully active user
  - name: suspended
    description: Account suspended

transitions:
  - name: verify_email
    from: registered
    to: email_verified
    guard: EmailVerificationGuard
    action: WelcomeEmailAction
    
  - name: complete_profile
    from: email_verified
    to: profile_completed
    guard: ProfileCompleteGuard
    action: ProfileCompletionBonusAction
    
  - name: activate
    from: profile_completed
    to: active
    action: ActivationEmailAction
    
  - name: suspend
    from: [active, profile_completed]
    to: suspended
    guard: IsAdminGuard
    action: SuspensionNotificationAction
```

## 🔧 Advanced Examples

### Complex Guard Expressions

Using boolean logic for complex business rules:

```yaml
name: LoanApprovalStateMachine
model: App\Models\LoanApplication
initial_state: submitted

states:
  - name: submitted
  - name: under_review
  - name: approved
  - name: rejected

transitions:
  - name: auto_approve
    from: submitted
    to: approved
    guard:
      and:
        - CreditScoreGuard
        - or:
          - IsExistingCustomerGuard
          - HasCollateralGuard
        - not: IsBlacklistedGuard
    action: AutoApprovalAction
    
  - name: manual_review
    from: submitted
    to: under_review
    guard:
      not:
        and:
          - CreditScoreGuard
          - or:
            - IsExistingCustomerGuard
            - HasCollateralGuard
    action: AssignToUnderwriterAction
```

### Event-Driven Workflows

Using events for complex integrations:

```yaml
name: OrderIntegrationStateMachine
model: App\Models\Order
initial_state: pending

config:
  enable_events: true
  enable_history: true

transitions:
  - name: pay
    from: pending
    to: paid
    guard: PaymentGuard
    actions: [ProcessPaymentAction, TriggerInventoryEventAction]
    
  - name: ship
    from: processing
    to: shipped
    actions: [CreateShipmentAction, TriggerCRMUpdateAction, TriggerAnalyticsAction]
```

**Event Listener:**
```php
<?php

namespace App\Listeners;

use Grazulex\LaravelStatecraft\Events\StateTransitioned;
use App\Services\CRMService;
use App\Services\AnalyticsService;

class OrderIntegrationListener
{
    public function handle(StateTransitioned $event): void
    {
        if ($event->model instanceof Order) {
            match ($event->to) {
                'paid' => $this->handlePayment($event),
                'shipped' => $this->handleShipment($event),
                'delivered' => $this->handleDelivery($event),
                default => null,
            };
        }
    }
    
    private function handlePayment(StateTransitioned $event): void
    {
        // Update CRM
        app(CRMService::class)->updateCustomerOrder($event->model);
        
        // Track analytics
        app(AnalyticsService::class)->trackPurchase($event->model);
    }
}
```

## 🧪 Testing Examples

### Complete Test Suite

```php
<?php

namespace Tests\Feature;

use App\Models\Order;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class OrderWorkflowTest extends TestCase
{
    use RefreshDatabase;
    
    public function test_complete_order_workflow()
    {
        // Create order
        $order = Order::factory()->create();
        $this->assertEquals('pending', $order->currentState());
        
        // Payment flow
        $this->assertTrue($order->canTransition('pay'));
        $order->transition('pay');
        $this->assertEquals('paid', $order->currentState());
        
        // Processing flow
        $this->assertTrue($order->canTransition('process'));
        $order->transition('process');
        $this->assertEquals('processing', $order->currentState());
        
        // Shipping flow
        $order->transition('ship', [
            'tracking_number' => 'ABC123',
            'carrier' => 'DHL'
        ]);
        $this->assertEquals('shipped', $order->currentState());
        
        // Delivery
        $order->transition('deliver');
        $this->assertEquals('delivered', $order->currentState());
        
        // Verify no more transitions available
        $this->assertEmpty($order->availableTransitions());
    }
    
    public function test_cancellation_scenarios()
    {
        $order = Order::factory()->create();
        
        // Can cancel from pending
        $this->assertTrue($order->canTransition('cancel'));
        
        $order->transition('pay');
        // Can still cancel after payment
        $this->assertTrue($order->canTransition('cancel'));
        
        $order->transition('process');
        // Can still cancel during processing
        $this->assertTrue($order->canTransition('cancel'));
        
        $order->transition('ship');
        // Cannot cancel once shipped
        $this->assertFalse($order->canTransition('cancel'));
    }
}
```

## 📁 Project Templates

### Minimal Template

For simple state tracking:

```
app/
├── Models/
│   └── Document.php
├── state-machines/
│   └── DocumentWorkflow.yaml
└── tests/
    └── Feature/
        └── DocumentWorkflowTest.php
```

### Full-Featured Template

For complex business workflows:

```
app/
├── Models/
│   ├── Order.php
│   └── OrderHistory.php
├── Guards/
│   ├── PaymentGuard.php
│   ├── InventoryGuard.php
│   └── AddressGuard.php
├── Actions/
│   ├── ProcessPaymentAction.php
│   ├── ReserveInventoryAction.php
│   └── CreateShipmentAction.php
├── Listeners/
│   └── OrderStateTransitionListener.php
├── state-machines/
│   └── OrderStateMachine.yaml
└── tests/
    ├── Unit/
    │   ├── Guards/
    │   └── Actions/
    └── Feature/
        └── OrderWorkflowTest.php
```

## 🔄 Migration Examples

### From Simple to Complex

**Step 1: Basic States**
```yaml
states:
  - name: pending
  - name: completed
```

**Step 2: Add Business Logic**
```yaml
states:
  - name: pending
  - name: paid
  - name: completed

transitions:
  - name: pay
    from: pending
    to: paid
    guard: PaymentGuard
```

**Step 3: Add Complex Workflows**
```yaml
# Full workflow with multiple paths, guards, and actions
```

### Versioning State Machines

```yaml
name: OrderStateMachine
description: "Order processing workflow"

metadata:
  version: "2.0"
  migration_from: "1.0"
  changelog:
    - "Added express shipping state"
    - "Added VIP customer fast-track"

# ... rest of configuration
```

## 🚀 Getting Started

### Choose Your Starting Point

1. **Simple Project** - Start with [Basic Usage Guide](Basic-Usage-Guide)
2. **E-commerce** - Use the [Order Workflow Example](Order-Workflow-Example)
3. **Content Management** - Try the [Article Publishing Example](Article-Publishing-Example)
4. **User Management** - Explore the [User Subscription Example](User-Subscription-Example)

### Implementation Steps

1. **Copy** a relevant example YAML file
2. **Modify** the model class and states for your needs
3. **Create** your guards and actions
4. **Add** the trait to your model
5. **Test** your workflow
6. **Add** events and history as needed

## 🔗 Related Documentation

### Core Features
- [📖 Installation & Setup](Installation-&-Setup) - Get started quickly
- [📋 YAML Configuration](YAML-Configuration) - Master the syntax
- [🛡️ Guards & Actions](Guards-&-Actions) - Implement business logic

### Detailed Examples
- [📦 Order Workflow](Order-Workflow-Example) - E-commerce processing
- [📝 Article Publishing](Article-Publishing-Example) - Content management
- [👤 User Subscription](User-Subscription-Example) - Subscription workflows
- [⚡ Event Usage](Event-Usage-Example) - Event-driven patterns

### Advanced Topics
- [🎯 Events System](Events-System) - Event-driven architecture
- [📊 State History](State-History) - Audit and tracking
- [🧪 Testing Guide](Testing-Guide) - Test your workflows

Ready to dive deeper? Explore our detailed [📦 Order Workflow Example](Order-Workflow-Example)!
