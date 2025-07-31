# 🎓 Basic Usage Guide

Learn how to effectively use Laravel Statecraft state machines in your Laravel applications.

## 🔄 Understanding State Transitions

State transitions are the core of Laravel Statecraft. They define how your models move from one state to another.

### Basic Transition Usage

```php
// Create a model instance
$order = Order::create(['total' => 100.00]);
echo $order->currentState(); // 'pending' (initial state)

// Execute a transition
$order->transition('pay');
echo $order->currentState(); // 'paid'

// Check if a transition is possible
if ($order->canTransition('process')) {
    $order->transition('process');
    echo $order->currentState(); // 'processing'
}
```

### Transition with Context Data

You can pass additional data during transitions:

```php
// Transition with context
$order->transition('ship', [
    'tracking_number' => 'ABC123',
    'carrier' => 'DHL',
    'estimated_delivery' => '2024-01-15'
]);

// Access context in guards or actions
public function execute($model, $context = [])
{
    $trackingNumber = $context['tracking_number'] ?? null;
    // Process shipment with tracking number
}
```

## 🔍 Querying State Information

### Current State

```php
// Get current state
$currentState = $order->currentState();

// Check if model is in specific state
if ($order->isInState('processing')) {
    // Model is in processing state
}

// Check multiple states
if ($order->isInState(['paid', 'processing'])) {
    // Model is in either paid or processing state
}
```

### Available Transitions

```php
// Get all available transitions from current state
$transitions = $order->availableTransitions();
// Returns: ['process', 'cancel'] (example)

// Check if specific transition is available
if ($order->hasAvailableTransition('ship')) {
    $order->transition('ship');
}
```

### Querying Models by State

```php
// Get all orders in specific state
$pendingOrders = Order::inState('pending')->get();

// Get orders in multiple states
$activeOrders = Order::inState(['paid', 'processing', 'shipped'])->get();

// Get orders NOT in specific state
$nonCancelledOrders = Order::notInState('cancelled')->get();

// Chain with other query methods
$recentPaidOrders = Order::inState('paid')
    ->where('created_at', '>=', now()->subDays(7))
    ->orderBy('created_at', 'desc')
    ->get();
```

## 🎯 Working with Guards and Actions

### Understanding Guards

Guards are validation checks that run before a transition:

```php
// In your YAML configuration
transitions:
  - name: pay
    from: pending
    to: paid
    guard: PaymentGuard  # Validates before transition
    action: ProcessPayment
```

### Understanding Actions

Actions are code that executes during a transition:

```php
// In your YAML configuration
transitions:
  - name: ship
    from: processing
    to: shipped
    action: CreateShipment  # Executes during transition
```

### Multiple Guards and Actions

```php
# Multiple guards (all must pass)
transitions:
  - name: process
    from: paid
    to: processing
    guards: [InventoryGuard, PaymentVerificationGuard]
    actions: [StartProcessing, NotifyWarehouse]
```

## 📊 State History

If history tracking is enabled, you can access the complete state change history:

```php
// Get full state history
$history = $order->stateHistory();

foreach ($history as $record) {
    echo "Changed from {$record->from_state} to {$record->to_state}";
    echo " via transition '{$record->transition}' at {$record->created_at}";
}

// Get history for specific transition
$paymentHistory = $order->stateHistory()
    ->where('transition', 'pay')
    ->first();

// Get recent state changes
$recentChanges = $order->stateHistory()
    ->where('created_at', '>=', now()->subDays(7))
    ->get();
```

## 🎯 Event-Driven Workflows

Laravel Statecraft fires events during state transitions:

### Listening to State Events

```php
// In your EventServiceProvider
use Grazulex\LaravelStatecraft\Events\StateTransitioned;

protected $listen = [
    StateTransitioned::class => [
        SendOrderConfirmationEmail::class,
        UpdateInventory::class,
    ],
];
```

### Event Listener Example

```php
<?php

namespace App\Listeners;

use Grazulex\LaravelStatecraft\Events\StateTransitioned;

class SendOrderConfirmationEmail
{
    public function handle(StateTransitioned $event)
    {
        if ($event->transition === 'pay' && $event->model instanceof Order) {
            // Send confirmation email
            Mail::to($event->model->customer)
                ->send(new OrderConfirmationMail($event->model));
        }
    }
}
```

## 🔧 Advanced Usage Patterns

### Conditional Transitions

Use guards to create conditional business logic:

```php
// PaymentGuard.php
public function passes($model, $context = []): bool
{
    return $model->total > 0 && 
           $model->customer->hasValidPaymentMethod();
}
```

### Bulk State Operations

```php
// Process multiple orders
$pendingOrders = Order::inState('pending')
    ->where('created_at', '<', now()->subHours(24))
    ->get();

foreach ($pendingOrders as $order) {
    if ($order->canTransition('cancel')) {
        $order->transition('cancel', [
            'reason' => 'Payment timeout'
        ]);
    }
}
```

### State Machine in Controllers

```php
<?php

namespace App\Http\Controllers;

use App\Models\Order;
use Illuminate\Http\Request;

class OrderController extends Controller
{
    public function pay(Request $request, Order $order)
    {
        if (!$order->canTransition('pay')) {
            return response()->json([
                'error' => 'Order cannot be paid in current state'
            ], 422);
        }

        try {
            $order->transition('pay', [
                'payment_method' => $request->payment_method,
                'payment_id' => $request->payment_id
            ]);

            return response()->json([
                'message' => 'Payment processed successfully',
                'state' => $order->currentState()
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'error' => 'Payment processing failed'
            ], 500);
        }
    }

    public function getAvailableActions(Order $order)
    {
        return response()->json([
            'current_state' => $order->currentState(),
            'available_transitions' => $order->availableTransitions()
        ]);
    }
}
```

## 🧪 Testing State Machines

### Basic Testing

```php
<?php

namespace Tests\Feature;

use App\Models\Order;
use Tests\TestCase;

class OrderStateMachineTest extends TestCase
{
    public function test_order_starts_in_pending_state()
    {
        $order = Order::factory()->create();
        
        $this->assertEquals('pending', $order->currentState());
    }

    public function test_order_can_transition_to_paid()
    {
        $order = Order::factory()->create();
        
        $this->assertTrue($order->canTransition('pay'));
        
        $order->transition('pay');
        
        $this->assertEquals('paid', $order->currentState());
    }

    public function test_order_cannot_skip_states()
    {
        $order = Order::factory()->create(); // starts in 'pending'
        
        $this->assertFalse($order->canTransition('ship')); // can't ship pending order
    }
}
```

## 🚀 Next Steps

Now that you understand the basics, explore these advanced topics:

### Core Features
- [📋 YAML Configuration](YAML-Configuration) - Master the YAML syntax
- [🛡️ Guards & Actions](Guards-&-Actions) - Implement business logic
- [🎯 Events System](Events-System) - Build event-driven workflows

### Real-World Examples
- [📦 Order Workflow](Order-Workflow-Example) - E-commerce order processing
- [📝 Article Publishing](Article-Publishing-Example) - Content management
- [👤 User Subscription](User-Subscription-Example) - Subscription management

### Advanced Topics
- [📊 State History](State-History) - Track and audit changes
- [🧪 Testing Guide](Testing-Guide) - Comprehensive testing strategies
- [⚙️ Configuration Guide](Configuration-Guide) - Advanced configuration

Ready to implement complex business logic? Check out [🛡️ Guards & Actions](Guards-&-Actions)!
