# 🚀 Basic Usage Guide

This guide covers the fundamental concepts and basic usage patterns of Laravel Statecraft. After reading this, you'll understand how to create and use state machines in your Laravel applications.

## 🎯 Core Concepts

### State Machine Components

A state machine in Laravel Statecraft consists of four main components:

- **States**: The different conditions your model can be in
- **Transitions**: The allowed changes between states
- **Guards**: Conditions that must be met before a transition
- **Actions**: Side effects that happen during transitions

### Model Integration

Laravel Statecraft integrates seamlessly with Eloquent models using the `HasStateMachine` trait.

## 📋 Basic State Machine Structure

Here's a simple state machine for an order workflow:

```yaml
# resources/state-machines/OrderStateMachine.yaml
name: OrderStateMachine
model: App\Models\Order
initial_state: pending

states:
  - name: pending
    description: Order is awaiting payment
  - name: paid
    description: Order has been paid
  - name: processing
    description: Order is being processed
  - name: shipped
    description: Order has been shipped
  - name: delivered
    description: Order has been delivered
  - name: cancelled
    description: Order was cancelled

transitions:
  - name: pay
    from: pending
    to: paid
    guard: PaymentGuard
    action: ProcessPayment
  
  - name: process
    from: paid
    to: processing
    action: StartProcessing
  
  - name: ship
    from: processing
    to: shipped
    guard: InventoryGuard
    action: CreateShipment
  
  - name: deliver
    from: shipped
    to: delivered
    action: NotifyDelivery
  
  - name: cancel
    from: [pending, paid, processing]
    to: cancelled
    action: RefundPayment
```

## 🏗️ Setting Up Your Model

### 1. Add the Trait

Add the `HasStateMachine` trait to your Eloquent model:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Grazulex\LaravelStatecraft\Traits\HasStateMachine;

class Order extends Model
{
    use HasStateMachine;

    protected $stateMachine = 'OrderStateMachine';

    protected $fillable = [
        'amount',
        'customer_email',
        'status',
    ];
}
```

### 2. Database Schema

Ensure your model's table has a column for storing the current state:

```php
Schema::create('orders', function (Blueprint $table) {
    $table->id();
    $table->decimal('amount', 10, 2);
    $table->string('customer_email');
    $table->string('status')->default('pending'); // State column
    $table->timestamps();
});
```

## 🔄 Working with States

### Getting Current State

```php
$order = Order::find(1);

// Get current state name
$currentState = $order->getCurrentState();
echo $currentState; // 'pending'

// Get state object with metadata
$stateObject = $order->getStateObject();
echo $stateObject->getDescription(); // 'Order is awaiting payment'
```

### Checking State

```php
// Check if model is in specific state
if ($order->isInState('pending')) {
    echo "Order is waiting for payment";
}

// Check multiple states
if ($order->isInAnyState(['paid', 'processing'])) {
    echo "Order is being handled";
}
```

## ⚡ Performing Transitions

### Basic Transitions

```php
$order = Order::create([
    'amount' => 99.99,
    'customer_email' => 'customer@example.com'
]);

// Perform transition
$order->transitionTo('pay');
echo $order->getCurrentState(); // 'paid'
```

### Checking Transition Availability

```php
// Check if transition is possible
if ($order->canTransitionTo('process')) {
    $order->transitionTo('process');
} else {
    echo "Cannot process this order yet";
}

// Get all available transitions
$availableTransitions = $order->getAvailableTransitions();
foreach ($availableTransitions as $transition) {
    echo "Can transition to: " . $transition;
}
```

### Explaining a Refused Transition

`transition()` returns `false` and `canTransitionTo()` only returns a boolean. Use `explainTransition()` to know why a transition is refused. It returns `null` when the transition is allowed, otherwise a human-readable reason:

```php
if (! $order->transition('approved')) {
    echo $order->explainTransition('approved');
}

// Possible reasons:
// No transition is defined from the current state 'draft' to 'approved'.
// State 'shipped' is not defined in the state machine.
// Guard 'IsManager' refused the transition from 'pending' to 'approved'.
// Guard expression {"and":["IsManager","HasMinimumAmount"]} refused the transition from 'pending' to 'approved'.
```

Like `canTransitionTo()`, it accepts an optional context passed to context-aware guards:

```php
$order->explainTransition('paid', ['payment_method' => 'credit_card']);
```

The same method is available on the manager: `StateMachineManager::explainTransition($model, $to, $context = [])`.

### Transition with Context

`transition()` accepts an optional context array as second argument (a reason, the actor, any custom payload):

```php
$order->transition('paid', [
    'reason' => 'Paid by bank transfer',
    'actor_id' => auth()->id(),
    'payment_method' => 'credit_card',
]);

// Magic transition methods accept the context as first argument
$order->approve(['reason' => 'Checked by finance']);

// Checks can use the same context
$order->canTransitionTo('paid', ['payment_method' => 'credit_card']);
$order->getAvailableTransitions(['actor_id' => auth()->id()]);
```

The context is:
- passed to guards implementing `ContextAwareGuard` and actions implementing `ContextAwareAction`;
- stored in the `metadata` column of the state history (when history is enabled);
- exposed as `$event->context` on the `StateTransitioning` and `StateTransitioned` events.

It defaults to `[]`, so existing calls such as `$order->transition('paid')` are unchanged.

## 🛡️ Basic Guards

Guards are conditions that must be met before a transition can occur:

```php
<?php

namespace App\StateMachine\Guards;

use Grazulex\LaravelStatecraft\Contracts\ContextAwareGuard;
use Illuminate\Database\Eloquent\Model;

class PaymentGuard implements ContextAwareGuard
{
    public function check(Model $model, string $from, string $to, array $context = []): bool
    {
        // Check if payment amount is valid
        $amount = $context['amount'] ?? $model->amount;
        
        return $amount > 0 && $amount <= 10000;
    }
}
```

## ⚙️ Basic Actions

Actions are side effects that occur during transitions:

```php
<?php

namespace App\StateMachine\Actions;

use Grazulex\LaravelStatecraft\Contracts\ContextAwareAction;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Mail;

class ProcessPayment implements ContextAwareAction
{
    public function execute(Model $model, string $from, string $to, array $context = []): void
    {
        // Process the payment
        $paymentMethod = $context['payment_method'] ?? 'default';
        
        // Your payment processing logic here
        // PaymentService::process($model, $paymentMethod);
        
        // Send confirmation email
        Mail::to($model->customer_email)->send(
            new PaymentConfirmationMail($model)
        );
        
        // Update model attributes
        $model->update([
            'payment_method' => $paymentMethod,
            'paid_at' => now()
        ]);
    }
}
```

## 📊 State History

Track all state changes automatically:

```php
// Get state history
$history = $order->getStateHistory();

foreach ($history as $record) {
    echo "Changed from {$record->from_state} to {$record->to_state} at {$record->created_at}";
}

// Get latest state change
$lastChange = $order->getLastStateChange();
echo "Last changed to: {$lastChange->to_state}";
```

## 🎯 Events

Laravel Statecraft fires events during transitions:

```php
// Listen for state changes in EventServiceProvider
use Grazulex\LaravelStatecraft\Events\StateTransitioned;

protected $listen = [
    StateTransitioned::class => [
        \App\Listeners\OrderStateChangedListener::class,
    ],
];
```

Create a listener:

```php
<?php

namespace App\Listeners;

use Grazulex\LaravelStatecraft\Events\StateTransitioned;

class OrderStateChangedListener
{
    public function handle(StateTransitioned $event): void
    {
        $model = $event->model;
        $fromState = $event->fromState;
        $toState = $event->toState;
        
        // Log state change
        logger("Order {$model->id} changed from {$fromState} to {$toState}");
        
        // Send notifications, update external systems, etc.
    }
}
```

## 🔍 Common Patterns

### Conditional Transitions

```php
// Multiple guards with logic operators
transitions:
  - name: approve
    from: pending
    to: approved
    guard:
      and:
        - IsManager
        - HasMinimumAmount
        - not: IsBlacklisted
```

### Bulk State Operations

```php
// Update multiple models
Order::whereIn('id', [1, 2, 3])
    ->get()
    ->each(function ($order) {
        if ($order->canTransitionTo('process')) {
            $order->transitionTo('process');
        }
    });
```

### Error Handling

```php
use Grazulex\LaravelStatecraft\Exceptions\TransitionNotAllowedException;

try {
    $order->transitionTo('ship');
} catch (TransitionNotAllowedException $e) {
    // Handle invalid transition
    logger("Cannot ship order {$order->id}: " . $e->getMessage());
}
```

## 🎨 Artisan Commands

Generate components quickly:

```bash
# Create state machine
php artisan statecraft:make OrderStateMachine --model=Order

# Create guard
php artisan statecraft:make:guard PaymentGuard

# Create action
php artisan statecraft:make:action ProcessPayment

# Validate state machine
php artisan statecraft:validate OrderStateMachine

# List all state machines
php artisan statecraft:list
```

## 🧪 Testing Your State Machine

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
        
        $this->assertEquals('pending', $order->getCurrentState());
    }
    
    public function test_order_can_be_paid()
    {
        $order = Order::factory()->create();
        
        $this->assertTrue($order->canTransitionTo('pay'));
        
        $order->transitionTo('pay');
        
        $this->assertEquals('paid', $order->getCurrentState());
    }
    
    public function test_pending_order_cannot_be_shipped()
    {
        $order = Order::factory()->create();
        
        $this->assertFalse($order->canTransitionTo('ship'));
    }
}
```

## 🚀 What's Next?

Now that you understand the basics:

1. **[Learn YAML Configuration](YAML-Configuration)** - Master the complete YAML syntax
2. **[Explore Guards & Actions](Guards-&-Actions)** - Build complex business logic
3. **[Study Real Examples](Examples-Collection)** - See complete implementations
4. **[Set up Events](Events-System)** - Handle state change notifications

---

**Ready for more advanced topics?** Dive into our [comprehensive examples](Examples-Collection) or learn about [Guards & Actions](Guards-&-Actions).
