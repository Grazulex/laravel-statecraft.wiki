# 📊 State History

Track and audit all state changes with Laravel Statecraft's comprehensive history system.

## 📖 Overview

Laravel Statecraft can automatically track state transitions, providing a complete audit trail of state changes for your models. This is essential for:

- **Compliance and auditing** - Track who changed what and when
- **Debugging workflows** - Understand how models reached their current state
- **Business analytics** - Analyze workflow performance and patterns
- **User transparency** - Show customers their order/request history

## ⚙️ Configuration

### Enabling History

History tracking is configured in `config/statecraft.php`:

```php
return [
    'history' => [
        'enabled' => true, // Enable history tracking globally
        'table' => 'state_machine_histories', // Database table name
        'model' => \Grazulex\LaravelStatecraft\Models\StateMachineHistory::class,
        
        // Performance options
        'queue_recording' => false, // Queue history recording for performance
        'batch_size' => 100, // Batch size for bulk operations
        
        // Cleanup options
        'cleanup_enabled' => false, // Auto-cleanup old records
        'retention_days' => 365, // Keep records for 1 year
    ],
];
```

### Per-State Machine History

You can also configure history per state machine in YAML:

```yaml
name: OrderStateMachine
model: App\Models\Order
initial_state: pending

config:
  enable_history: true
  history_metadata: true

states:
  # ... states definition
```

### Database Migration

Publish and run the history migration:

```bash
php artisan vendor:publish --tag=statecraft-migrations
php artisan migrate
```

This creates the `state_machine_histories` table:

```php
Schema::create('state_machine_histories', function (Blueprint $table) {
    $table->id();
    $table->morphs('model'); // model_type, model_id
    $table->string('state_machine');
    $table->string('transition')->nullable();
    $table->string('from_state')->nullable();
    $table->string('to_state');
    $table->string('guard')->nullable();
    $table->string('action')->nullable();
    $table->json('context')->nullable(); // Transition context data
    $table->json('metadata')->nullable(); // Additional metadata
    $table->unsignedBigInteger('user_id')->nullable(); // Who made the change
    $table->timestamps();
    
    $table->index(['model_type', 'model_id']);
    $table->index('created_at');
    $table->index('user_id');
});
```

## 🔧 Model Setup

### HasStateHistory Trait

Add the `HasStateHistory` trait to your models:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Grazulex\LaravelStatecraft\HasStateMachine;
use Grazulex\LaravelStatecraft\HasStateHistory;

class Order extends Model
{
    use HasStateMachine, HasStateHistory;
    
    protected $stateMachine = 'OrderStateMachine';
    
    protected $fillable = [
        'customer_id',
        'total',
        'status',
    ];
}
```

### Custom History Model

Create a custom history model if needed:

```php
<?php

namespace App\Models;

use Grazulex\LaravelStatecraft\Models\StateMachineHistory as BaseHistory;

class OrderHistory extends BaseHistory
{
    protected $table = 'order_state_histories';
    
    protected $casts = [
        'context' => 'array',
        'metadata' => 'array',
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
    ];
    
    // Add custom relationships
    public function user()
    {
        return $this->belongsTo(User::class);
    }
    
    public function order()
    {
        return $this->morphTo('model');
    }
}
```

## 📝 Recording History

### Automatic Recording

When history is enabled, transitions are automatically recorded:

```php
$order = Order::create(['total' => 100.00]);
// History: null -> pending (initial state)

$order->transition('pay');
// History: pending -> paid (via 'pay' transition)

$order->transition('process');
// History: paid -> processing (via 'process' transition)
```

### Manual Recording

You can also manually record history entries:

```php
use Grazulex\LaravelStatecraft\Models\StateMachineHistory;

StateMachineHistory::create([
    'model_type' => Order::class,
    'model_id' => $order->id,
    'state_machine' => 'OrderStateMachine',
    'transition' => 'manual_update',
    'from_state' => 'processing',
    'to_state' => 'on_hold',
    'context' => ['reason' => 'Customer request'],
    'metadata' => ['manual' => true],
    'user_id' => auth()->id(),
]);
```

### Recording with Context

Provide additional context during transitions:

```php
$order->transition('ship', [
    'tracking_number' => 'ABC123',
    'carrier' => 'DHL',
    'estimated_delivery' => '2024-01-15',
    'warehouse_id' => 5
]);

// Context is automatically saved to history
```

## 🔍 Querying History

### Basic History Retrieval

```php
$order = Order::find(1);

// Get all history for the model
$history = $order->stateHistory()
    ->orderBy('created_at')
    ->get();

foreach ($history as $record) {
    echo "Transition: {$record->from_state} → {$record->to_state}\n";
    echo "Via: {$record->transition}\n";
    echo "When: {$record->created_at}\n";
    echo "Who: {$record->user_id}\n";
    
    if ($record->context) {
        echo "Context: " . json_encode($record->context) . "\n";
    }
    
    echo "---\n";
}
```

### Latest Transition

```php
// Get the most recent transition
$latest = $order->latestStateTransition();

if ($latest) {
    echo "Last changed from {$latest->from_state} to {$latest->to_state}";
    echo " on {$latest->created_at}";
}
```

### Filtered History

```php
// Get transitions for specific transition name
$paymentHistory = $order->stateHistory()
    ->where('transition', 'pay')
    ->get();

// Get transitions to specific state
$approvedHistory = $order->stateHistory()
    ->where('to_state', 'approved')
    ->get();

// Get transitions in date range
$recentHistory = $order->stateHistory()
    ->where('created_at', '>=', now()->subDays(30))
    ->get();

// Get transitions by user
$userHistory = $order->stateHistory()
    ->where('user_id', auth()->id())
    ->get();
```

### Advanced Queries

```php
// Count transitions by state
$stateDistribution = $order->stateHistory()
    ->select('to_state', DB::raw('count(*) as total'))
    ->groupBy('to_state')
    ->get();

// Average time in each state
$stateTimings = $order->stateHistory()
    ->select(
        'to_state',
        DB::raw('AVG(TIMESTAMPDIFF(SECOND, LAG(created_at) OVER (ORDER BY created_at), created_at)) as avg_seconds')
    )
    ->get();

// Find longest time between transitions
$longestGap = $order->stateHistory()
    ->select(
        'from_state',
        'to_state',
        'created_at',
        DB::raw('TIMESTAMPDIFF(SECOND, LAG(created_at) OVER (ORDER BY created_at), created_at) as gap_seconds')
    )
    ->orderBy('gap_seconds', 'desc')
    ->first();
```

## 📊 History Analytics

### State Duration Analysis

```php
class OrderAnalytics
{
    public function getAverageStateTime(string $state): float
    {
        // Calculate average time spent in a specific state
        return StateMachineHistory::where('to_state', $state)
            ->join(
                'state_machine_histories as next',
                function ($join) {
                    $join->on('next.model_id', '=', 'state_machine_histories.model_id')
                         ->whereRaw('next.created_at > state_machine_histories.created_at');
                }
            )
            ->select(DB::raw('AVG(TIMESTAMPDIFF(HOUR, state_machine_histories.created_at, next.created_at)) as avg_hours'))
            ->value('avg_hours') ?? 0;
    }
    
    public function getTransitionFrequency(): Collection
    {
        // Get most common transitions
        return StateMachineHistory::select(
                'transition',
                'from_state',
                'to_state',
                DB::raw('count(*) as frequency')
            )
            ->whereNotNull('transition')
            ->groupBy(['transition', 'from_state', 'to_state'])
            ->orderBy('frequency', 'desc')
            ->get();
    }
    
    public function getFailurePatterns(): Collection
    {
        // Find patterns in cancelled/failed orders
        return StateMachineHistory::where('to_state', 'cancelled')
            ->with('model')
            ->select(
                'from_state',
                DB::raw('count(*) as cancellation_count'),
                DB::raw('JSON_EXTRACT(context, "$.reason") as reason')
            )
            ->groupBy(['from_state', 'reason'])
            ->orderBy('cancellation_count', 'desc')
            ->get();
    }
}
```

### Performance Metrics

```php
class WorkflowMetrics
{
    public function getCompletionTimes(): Collection
    {
        // Calculate time from start to completion
        return Order::join('state_machine_histories as start', function ($join) {
                $join->on('start.model_id', '=', 'orders.id')
                     ->where('start.to_state', 'pending');
            })
            ->join('state_machine_histories as end', function ($join) {
                $join->on('end.model_id', '=', 'orders.id')
                     ->where('end.to_state', 'delivered');
            })
            ->select([
                'orders.id',
                'start.created_at as started_at',
                'end.created_at as completed_at',
                DB::raw('TIMESTAMPDIFF(HOUR, start.created_at, end.created_at) as completion_hours')
            ])
            ->orderBy('completion_hours', 'desc')
            ->get();
    }
    
    public function getBottlenecks(): Collection
    {
        // Find states where orders spend the most time
        return StateMachineHistory::select([
                'to_state',
                DB::raw('AVG(TIMESTAMPDIFF(HOUR, created_at, LEAD(created_at) OVER (PARTITION BY model_id ORDER BY created_at))) as avg_hours'),
                DB::raw('COUNT(*) as transition_count')
            ])
            ->having('avg_hours', '>', 0)
            ->groupBy('to_state')
            ->orderBy('avg_hours', 'desc')
            ->get();
    }
}
```

## 🧪 Testing History

### Testing History Recording

```php
<?php

namespace Tests\Feature;

use App\Models\Order;
use Grazulex\LaravelStatecraft\Models\StateMachineHistory;
use Tests\TestCase;

class StateHistoryTest extends TestCase
{
    public function test_history_is_recorded_on_transition()
    {
        $order = Order::factory()->create();
        
        $this->assertDatabaseHas('state_machine_histories', [
            'model_type' => Order::class,
            'model_id' => $order->id,
            'to_state' => 'pending',
            'from_state' => null, // Initial state
        ]);
        
        $order->transition('pay');
        
        $this->assertDatabaseHas('state_machine_histories', [
            'model_type' => Order::class,
            'model_id' => $order->id,
            'from_state' => 'pending',
            'to_state' => 'paid',
            'transition' => 'pay',
        ]);
    }
    
    public function test_context_is_stored_in_history()
    {
        $order = Order::factory()->create();
        
        $order->transition('ship', [
            'tracking_number' => 'ABC123',
            'carrier' => 'DHL'
        ]);
        
        $history = $order->latestStateTransition();
        
        $this->assertEquals('ABC123', $history->context['tracking_number']);
        $this->assertEquals('DHL', $history->context['carrier']);
    }
    
    public function test_history_relationships()
    {
        $order = Order::factory()->create();
        $order->transition('pay');
        
        $history = $order->stateHistory()->first();
        
        $this->assertInstanceOf(Order::class, $history->model);
        $this->assertEquals($order->id, $history->model->id);
    }
}
```

### Testing History Queries

```php
public function test_history_filtering()
{
    $order = Order::factory()->create();
    
    $order->transition('pay');
    $order->transition('process');
    $order->transition('ship');
    
    // Test filtering by transition
    $payHistory = $order->stateHistory()
        ->where('transition', 'pay')
        ->first();
    
    $this->assertEquals('pending', $payHistory->from_state);
    $this->assertEquals('paid', $payHistory->to_state);
    
    // Test counting
    $this->assertEquals(4, $order->stateHistory()->count()); // Including initial
}
```

## 🧹 History Cleanup

### Automatic Cleanup

Configure automatic cleanup for old records:

```php
// config/statecraft.php
'history' => [
    'cleanup_enabled' => true,
    'retention_days' => 365, // Keep for 1 year
    'cleanup_command' => true, // Enable cleanup command
],
```

### Manual Cleanup

```bash
# Clean up old history records
php artisan statecraft:cleanup-history --days=365

# Clean up for specific model
php artisan statecraft:cleanup-history --model="App\\Models\\Order" --days=90

# Dry run to see what would be deleted
php artisan statecraft:cleanup-history --days=365 --dry-run
```

### Custom Cleanup Logic

```php
class HistoryCleanupService
{
    public function cleanupCompletedOrders(int $days = 90): int
    {
        // Only cleanup history for completed orders older than X days
        $deletedCount = StateMachineHistory::whereHasMorph('model', Order::class, function ($query) use ($days) {
                $query->where('status', 'delivered')
                      ->where('updated_at', '<', now()->subDays($days));
            })
            ->delete();
            
        return $deletedCount;
    }
}
```

## 📈 Best Practices

### Performance Optimization

1. **Index frequently queried columns**:
```php
Schema::table('state_machine_histories', function (Blueprint $table) {
    $table->index(['model_type', 'model_id', 'created_at']);
    $table->index(['to_state', 'created_at']);
    $table->index('user_id');
});
```

2. **Queue history recording** for high-volume applications:
```php
'history' => [
    'queue_recording' => true,
    'queue_connection' => 'database',
]
```

3. **Partition large tables** by date for better performance.

### Data Retention

1. **Set appropriate retention periods** based on compliance requirements
2. **Archive old data** instead of deleting for audit purposes  
3. **Implement tiered storage** (hot/warm/cold) for large datasets

### Monitoring

```php
class HistoryMonitoring
{
    public function checkHistoryHealth(): array
    {
        return [
            'total_records' => StateMachineHistory::count(),
            'oldest_record' => StateMachineHistory::oldest('created_at')->value('created_at'),
            'newest_record' => StateMachineHistory::latest('created_at')->value('created_at'),
            'models_with_history' => StateMachineHistory::distinct('model_type')->count(),
            'average_records_per_model' => StateMachineHistory::count() / StateMachineHistory::distinct(['model_type', 'model_id'])->count(),
        ];
    }
}
```

## 🚀 Next Steps

Now that you understand state history, explore:

### Core Features
- [🧪 Testing Guide](Testing-Guide) - Test your state machines
- [⚙️ Configuration Guide](Configuration-Guide) - Advanced configuration
- [🛠️ Console Commands](Console-Commands) - CLI tools for history management

### Real-World Examples
- [📦 Order Workflow](Order-Workflow-Example) - Order processing with history
- [📝 Article Publishing](Article-Publishing-Example) - Content workflow history
- [👤 User Subscription](User-Subscription-Example) - Subscription history

### Advanced Topics
- [💡 Examples Collection](Examples-Collection) - Complete examples
- [🔄 User Workflow](User-Workflow-Guide) - Advanced patterns

Ready to test your state machines? Check out [🧪 Testing Guide](Testing-Guide)!
