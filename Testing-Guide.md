# 🧪 Testing Guide

Comprehensive testing strategies for Laravel Statecraft state machines, guards, and actions.

## 📖 Overview

Testing state machines requires verifying:
- **State transitions** work correctly
- **Guards** properly validate conditions
- **Actions** execute expected business logic
- **Events** are dispatched correctly
- **History** is recorded accurately

Laravel Statecraft provides built-in testing utilities and follows Laravel testing conventions.

## 🛠️ Testing Utilities

### StateMachineTester Class

Laravel Statecraft includes testing assertions for common state machine testing scenarios:

```php
use Grazulex\LaravelStatecraft\Testing\StateMachineTester;

class OrderTest extends TestCase
{
    public function test_order_workflow()
    {
        $order = Order::factory()->create();
        
        // Test current state
        StateMachineTester::assertInState($order, 'pending');
        
        // Test allowed transitions
        StateMachineTester::assertTransitionAllowed($order, 'pay');
        StateMachineTester::assertTransitionBlocked($order, 'ship');
        
        // Test available transitions
        StateMachineTester::assertHasAvailableTransitions($order, ['pay', 'cancel']);
    }
}
```

### Available Assertions

#### State Assertions

```php
// Assert model is in specific state
StateMachineTester::assertInState($model, 'pending');
StateMachineTester::assertInState($model, 'pending', 'Custom error message');

// Assert model is not in specific state
StateMachineTester::assertNotInState($model, 'cancelled');
```

#### Transition Assertions

```php
// Assert transition is allowed
StateMachineTester::assertTransitionAllowed($model, 'approve');

// Assert transition is blocked
StateMachineTester::assertTransitionBlocked($model, 'ship');

// Assert model has specific available transitions
StateMachineTester::assertHasAvailableTransitions($model, ['approve', 'reject']);

// Assert model has no available transitions
StateMachineTester::assertHasNoAvailableTransitions($model);
```

#### Method Assertions

```php
// Assert dynamic method can be executed
StateMachineTester::assertCanExecuteMethod($model, 'approve');

// Assert dynamic method cannot be executed
StateMachineTester::assertCannotExecuteMethod($model, 'ship');
```

## 🔄 Testing State Transitions

### Basic Transition Testing

```php
<?php

namespace Tests\Feature;

use App\Models\Order;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Grazulex\LaravelStatecraft\Testing\StateMachineTester;

class OrderStateMachineTest extends TestCase
{
    use RefreshDatabase;
    
    public function test_order_starts_in_pending_state()
    {
        $order = Order::factory()->create();
        
        StateMachineTester::assertInState($order, 'pending');
        $this->assertEquals('pending', $order->currentState());
    }
    
    public function test_order_can_transition_to_paid()
    {
        $order = Order::factory()->withValidPayment()->create();
        
        StateMachineTester::assertTransitionAllowed($order, 'pay');
        
        $order->transition('pay');
        
        StateMachineTester::assertInState($order, 'paid');
        $this->assertNotNull($order->payment_processed_at);
    }
    
    public function test_order_cannot_skip_payment()
    {
        $order = Order::factory()->create();
        
        StateMachineTester::assertTransitionBlocked($order, 'process');
        
        $this->expectException(\Exception::class);
        $order->transition('process');
    }
    
    public function test_complete_workflow()
    {
        $order = Order::factory()->withValidPayment()->create();
        
        // Payment flow
        $order->transition('pay');
        StateMachineTester::assertInState($order, 'paid');
        
        // Processing flow
        $order->transition('process');
        StateMachineTester::assertInState($order, 'processing');
        
        // Shipping flow
        $order->transition('ship', ['tracking_number' => 'ABC123']);
        StateMachineTester::assertInState($order, 'shipped');
        
        // Delivery flow
        $order->transition('deliver');
        StateMachineTester::assertInState($order, 'delivered');
        
        // No more transitions available
        StateMachineTester::assertHasNoAvailableTransitions($order);
    }
}
```

### Testing with Context Data

```php
public function test_transition_with_context_data()
{
    $order = Order::factory()->create(['status' => 'processing']);
    
    $order->transition('ship', [
        'tracking_number' => 'ABC123',
        'carrier' => 'DHL',
        'estimated_delivery' => '2024-01-15'
    ]);
    
    StateMachineTester::assertInState($order, 'shipped');
    
    $this->assertEquals('ABC123', $order->tracking_number);
    $this->assertEquals('DHL', $order->carrier);
}
```

### Testing Failed Transitions

```php
public function test_invalid_transition_throws_exception()
{
    $order = Order::factory()->create(); // starts in 'pending'
    
    $this->expectException(\Grazulex\LaravelStatecraft\Exceptions\InvalidTransitionException::class);
    $this->expectExceptionMessage('Transition "ship" is not allowed from state "pending"');
    
    $order->transition('ship');
}

public function test_guard_failure_blocks_transition()
{
    $order = Order::factory()->create(['total' => 0]); // Invalid amount
    
    StateMachineTester::assertTransitionBlocked($order, 'pay');
    
    $this->expectException(\Grazulex\LaravelStatecraft\Exceptions\GuardFailedException::class);
    $order->transition('pay');
}
```

## 🛡️ Testing Guards

### Unit Testing Guards

```php
<?php

namespace Tests\Unit\Guards;

use App\Guards\PaymentGuard;
use App\Models\Order;
use App\Models\User;
use Tests\TestCase;

class PaymentGuardTest extends TestCase
{
    public function test_passes_with_valid_payment()
    {
        $customer = User::factory()->withValidPaymentMethod()->create();
        $order = Order::factory()->create([
            'customer_id' => $customer->id,
            'total' => 100.00
        ]);
        
        $guard = new PaymentGuard();
        
        $this->assertTrue($guard->passes($order));
    }
    
    public function test_fails_with_zero_total()
    {
        $order = Order::factory()->create(['total' => 0]);
        $guard = new PaymentGuard();
        
        $this->assertFalse($guard->passes($order));
    }
    
    public function test_fails_without_payment_method()
    {
        $customer = User::factory()->withoutPaymentMethod()->create();
        $order = Order::factory()->create([
            'customer_id' => $customer->id,
            'total' => 100.00
        ]);
        
        $guard = new PaymentGuard();
        
        $this->assertFalse($guard->passes($order));
    }
    
    public function test_passes_with_context()
    {
        $order = Order::factory()->create(['total' => 50]);
        $guard = new PaymentGuard();
        
        // Fails with default minimum
        $this->assertFalse($guard->passes($order));
        
        // Passes with lower minimum in context
        $this->assertTrue($guard->passes($order, ['minimum_amount' => 25]));
    }
}
```

### Testing Guard Dependencies

```php
public function test_guard_with_service_dependencies()
{
    // Mock external services
    $paymentService = $this->createMock(PaymentService::class);
    $paymentService->expects($this->once())
               ->method('isValidPaymentMethod')
               ->willReturn(true);
    
    $this->app->instance(PaymentService::class, $paymentService);
    
    $order = Order::factory()->create(['total' => 100]);
    $guard = app(PaymentGuard::class);
    
    $this->assertTrue($guard->passes($order));
}
```

### Testing Complex Guard Expressions

```php
public function test_complex_guard_expression()
{
    $order = Order::factory()->vip()->create(['total' => 50]);
    
    // Test that VIP customer bypasses minimum amount
    StateMachineTester::assertTransitionAllowed($order, 'expedite');
    
    $regularOrder = Order::factory()->regular()->create(['total' => 50]);
    StateMachineTester::assertTransitionBlocked($regularOrder, 'expedite');
}
```

## ⚡ Testing Actions

### Unit Testing Actions

```php
<?php

namespace Tests\Unit\Actions;

use App\Actions\ProcessPaymentAction;
use App\Models\Order;
use App\Services\PaymentService;
use Illuminate\Support\Facades\Mail;
use Tests\TestCase;

class ProcessPaymentActionTest extends TestCase
{
    public function test_processes_payment_successfully()
    {
        $paymentService = $this->createMock(PaymentService::class);
        $paymentService->expects($this->once())
                      ->method('processPayment')
                      ->willReturn([
                          'payment_id' => 'pay_123',
                          'status' => 'succeeded'
                      ]);
        
        $this->app->instance(PaymentService::class, $paymentService);
        
        $order = Order::factory()->create(['total' => 100]);
        $action = app(ProcessPaymentAction::class);
        
        $action->execute($order);
        
        $this->assertEquals('pay_123', $order->fresh()->payment_id);
        $this->assertNotNull($order->fresh()->payment_processed_at);
    }
    
    public function test_sends_confirmation_email()
    {
        Mail::fake();
        
        $order = Order::factory()->create([
            'customer_email' => 'customer@example.com'
        ]);
        
        $action = new ProcessPaymentAction();
        $action->execute($order);
        
        Mail::assertSent(\App\Mail\PaymentConfirmationMail::class, function ($mail) {
            return $mail->hasTo('customer@example.com');
        });
    }
    
    public function test_handles_payment_failure()
    {
        $paymentService = $this->createMock(PaymentService::class);
        $paymentService->method('processPayment')
                      ->will($this->throwException(new \Exception('Payment failed')));
        
        $this->app->instance(PaymentService::class, $paymentService);
        
        $order = Order::factory()->create();
        $action = app(ProcessPaymentAction::class);
        
        $this->expectException(\Exception::class);
        $action->execute($order);
    }
}
```

### Testing Action Side Effects

```php
public function test_inventory_reservation_action()
{
    $inventoryService = $this->createMock(InventoryService::class);
    $inventoryService->expects($this->exactly(2))
                    ->method('reserve')
                    ->willReturn(['reservation_id' => 'res_123']);
    
    $this->app->instance(InventoryService::class, $inventoryService);
    
    $order = Order::factory()->create([
        'items' => [
            ['product_id' => 1, 'quantity' => 2],
            ['product_id' => 2, 'quantity' => 1],
        ]
    ]);
    
    $action = app(ReserveInventoryAction::class);
    $action->execute($order);
    
    $this->assertNotNull($order->fresh()->inventory_reserved_at);
    $this->assertNotEmpty($order->fresh()->inventory_reservations);
}
```

## 🎯 Testing Events

### Testing Event Dispatch

```php
<?php

namespace Tests\Feature;

use App\Models\Order;
use Grazulex\LaravelStatecraft\Events\StateTransitioned;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class OrderEventsTest extends TestCase
{
    public function test_state_transitioned_event_is_dispatched()
    {
        Event::fake();
        
        $order = Order::factory()->create();
        $order->transition('pay');
        
        Event::assertDispatched(StateTransitioned::class, function ($event) use ($order) {
            return $event->model->id === $order->id &&
                   $event->from === 'pending' &&
                   $event->to === 'paid' &&
                   $event->transition === 'pay';
        });
    }
    
    public function test_events_contain_correct_context()
    {
        Event::fake();
        
        $order = Order::factory()->create(['status' => 'processing']);
        $order->transition('ship', [
            'tracking_number' => 'ABC123',
            'carrier' => 'DHL'
        ]);
        
        Event::assertDispatched(StateTransitioned::class, function ($event) {
            return $event->context['tracking_number'] === 'ABC123' &&
                   $event->context['carrier'] === 'DHL';
        });
    }
    
    public function test_event_listeners_execute()
    {
        $order = Order::factory()->create();
        
        // Mock the listener
        $listener = $this->createMock(OrderStateTransitionListener::class);
        $listener->expects($this->once())->method('handle');
        
        Event::listen(StateTransitioned::class, function ($event) use ($listener) {
            $listener->handle($event);
        });
        
        $order->transition('pay');
    }
}
```

### Testing Event Listeners

```php
<?php

namespace Tests\Unit\Listeners;

use App\Listeners\OrderStateTransitionListener;
use App\Models\Order;
use Grazulex\LaravelStatecraft\Events\StateTransitioned;
use Illuminate\Support\Facades\Mail;
use Tests\TestCase;

class OrderStateTransitionListenerTest extends TestCase
{
    public function test_sends_email_on_payment()
    {
        Mail::fake();
        
        $order = Order::factory()->create(['customer_email' => 'test@example.com']);
        $event = new StateTransitioned($order, 'pending', 'paid', 'pay');
        
        $listener = new OrderStateTransitionListener();
        $listener->handle($event);
        
        Mail::assertSent(\App\Mail\PaymentConfirmationMail::class);
    }
    
    public function test_updates_crm_on_shipping()
    {
        $crmService = $this->createMock(CRMService::class);
        $crmService->expects($this->once())
                  ->method('updateOrderStatus');
        
        $this->app->instance(CRMService::class, $crmService);
        
        $order = Order::factory()->create();
        $event = new StateTransitioned($order, 'processing', 'shipped', 'ship');
        
        $listener = app(OrderStateTransitionListener::class);
        $listener->handle($event);
    }
}
```

## 📊 Testing History

### Testing History Recording

```php
<?php

namespace Tests\Feature;

use App\Models\Order;
use Grazulex\LaravelStatecraft\Models\StateMachineHistory;
use Tests\TestCase;

class StateHistoryTest extends TestCase
{
    public function test_history_is_recorded()
    {
        config(['statecraft.history.enabled' => true]);
        
        $order = Order::factory()->create();
        
        // Initial state should be recorded
        $this->assertDatabaseHas('state_machine_histories', [
            'model_type' => Order::class,
            'model_id' => $order->id,
            'to_state' => 'pending',
            'from_state' => null,
        ]);
        
        $order->transition('pay');
        
        // Transition should be recorded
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
        config(['statecraft.history.enabled' => true]);
        
        $order = Order::factory()->create(['status' => 'processing']);
        
        $order->transition('ship', [
            'tracking_number' => 'ABC123',
            'carrier' => 'DHL'
        ]);
        
        $history = StateMachineHistory::where('model_id', $order->id)
                                     ->where('transition', 'ship')
                                     ->first();
        
        $this->assertEquals('ABC123', $history->context['tracking_number']);
        $this->assertEquals('DHL', $history->context['carrier']);
    }
    
    public function test_history_relationships()
    {
        config(['statecraft.history.enabled' => true]);
        
        $order = Order::factory()->create();
        $order->transition('pay');
        
        $history = $order->stateHistory()->first();
        
        $this->assertInstanceOf(Order::class, $history->model);
        $this->assertEquals($order->id, $history->model->id);
    }
}
```

## 🔧 Testing Utilities and Helpers

### Custom Test Assertions

Create custom assertions for your specific use cases:

```php
<?php

namespace Tests\Concerns;

use Grazulex\LaravelStatecraft\Testing\StateMachineTester;

trait OrderAssertions
{
    protected function assertOrderCanBePaid($order, $message = '')
    {
        StateMachineTester::assertTransitionAllowed($order, 'pay', $message);
        $this->assertTrue($order->customer->hasValidPaymentMethod(), 'Customer must have valid payment method');
        $this->assertGreaterThan(0, $order->total, 'Order total must be greater than 0');
    }
    
    protected function assertOrderIsProcessable($order, $message = '')
    {
        StateMachineTester::assertInState($order, 'paid', $message);
        $this->assertNotNull($order->payment_id, 'Order must have payment ID');
        $this->assertTrue($this->hasInventoryAvailable($order), 'Inventory must be available');
    }
    
    protected function assertOrderIsShippable($order, $message = '')
    {
        StateMachineTester::assertInState($order, 'processing', $message);
        $this->assertNotNull($order->shipping_address, 'Order must have shipping address');
        $this->assertNotNull($order->inventory_reserved_at, 'Inventory must be reserved');
    }
    
    private function hasInventoryAvailable($order): bool
    {
        // Custom inventory check logic
        return true;
    }
}
```

### Factory States

Create factory states for different workflow states:

```php
<?php

namespace Database\Factories;

use App\Models\Order;
use Illuminate\Database\Eloquent\Factories\Factory;

class OrderFactory extends Factory
{
    public function definition()
    {
        return [
            'customer_id' => User::factory(),
            'total' => $this->faker->randomFloat(2, 10, 1000),
            'items' => [
                ['product_id' => 1, 'quantity' => 1, 'price' => 50],
                ['product_id' => 2, 'quantity' => 2, 'price' => 25],
            ],
            'status' => 'pending',
        ];
    }
    
    public function paid()
    {
        return $this->state(function (array $attributes) {
            return [
                'status' => 'paid',
                'payment_id' => 'pay_' . $this->faker->uuid,
                'payment_processed_at' => now(),
            ];
        });
    }
    
    public function processing()
    {
        return $this->paid()->state(function (array $attributes) {
            return [
                'status' => 'processing',
                'inventory_reserved_at' => now(),
            ];
        });
    }
    
    public function shipped()
    {
        return $this->processing()->state(function (array $attributes) {
            return [
                'status' => 'shipped',
                'tracking_number' => 'TRK' . $this->faker->uuid,
                'shipped_at' => now(),
            ];
        });
    }
    
    public function withValidPayment()
    {
        return $this->afterCreating(function (Order $order) {
            $order->customer->payment_methods()->create([
                'type' => 'credit_card',
                'is_valid' => true,
                'is_default' => true,
            ]);
        });
    }
}
```

### Test Database Helpers

```php
<?php

namespace Tests\Concerns;

trait StateMachineTestHelpers
{
    protected function createOrderInState(string $state, array $attributes = [])
    {
        $order = Order::factory()->create($attributes);
        
        // Transition to desired state
        $this->transitionOrderToState($order, $state);
        
        return $order;
    }
    
    protected function transitionOrderToState($order, string $targetState)
    {
        $paths = [
            'paid' => ['pay'],
            'processing' => ['pay', 'process'],
            'shipped' => ['pay', 'process', 'ship'],
            'delivered' => ['pay', 'process', 'ship', 'deliver'],
        ];
        
        if (!isset($paths[$targetState])) {
            throw new \InvalidArgumentException("Unknown target state: {$targetState}");
        }
        
        foreach ($paths[$targetState] as $transition) {
            if ($order->canTransition($transition)) {
                $order->transition($transition);
            }
        }
        
        return $order;
    }
    
    protected function assertWorkflowPath(array $expectedPath, $model)
    {
        $history = $model->stateHistory()->orderBy('created_at')->get();
        $actualPath = $history->pluck('to_state')->toArray();
        
        $this->assertEquals($expectedPath, $actualPath, 'Workflow path does not match expected sequence');
    }
}
```

## 🚀 Integration Testing

### API Testing

```php
<?php

namespace Tests\Feature\Api;

use App\Models\Order;
use Tests\TestCase;

class OrderWorkflowApiTest extends TestCase
{
    public function test_payment_endpoint()
    {
        $order = Order::factory()->create();
        
        $response = $this->postJson("/api/orders/{$order->id}/pay", [
            'payment_method' => 'credit_card',
            'payment_token' => 'tok_123'
        ]);
        
        $response->assertOk()
                ->assertJson([
                    'status' => 'paid',
                    'message' => 'Payment processed successfully'
                ]);
        
        StateMachineTester::assertInState($order->fresh(), 'paid');
    }
    
    public function test_invalid_transition_returns_error()
    {
        $order = Order::factory()->create(); // starts in 'pending'
        
        $response = $this->postJson("/api/orders/{$order->id}/ship");
        
        $response->assertStatus(422)
                ->assertJson([
                    'error' => 'Invalid transition'
                ]);
    }
}
```

### Job Testing

```php
public function test_order_processing_job()
{
    Queue::fake();
    
    $order = Order::factory()->create();
    $order->transition('pay');
    
    // Assert job was dispatched
    Queue::assertPushed(ProcessOrderJob::class, function ($job) use ($order) {
        return $job->order->id === $order->id;
    });
    
    // Execute the job
    $job = new ProcessOrderJob($order);
    $job->handle();
    
    // Assert state change
    StateMachineTester::assertInState($order->fresh(), 'processing');
}
```

## 📊 Performance Testing

### Testing State Machine Performance

```php
<?php

namespace Tests\Performance;

use App\Models\Order;
use Tests\TestCase;

class StateMachinePerformanceTest extends TestCase
{
    public function test_bulk_transitions_performance()
    {
        $orders = Order::factory()->count(1000)->create();
        
        $start = microtime(true);
        
        foreach ($orders as $order) {
            if ($order->canTransition('pay')) {
                $order->transition('pay');
            }
        }
        
        $duration = microtime(true) - $start;
        
        $this->assertLessThan(5.0, $duration, 'Bulk transitions should complete in under 5 seconds');
    }
    
    public function test_guard_resolution_caching()
    {
        $order = Order::factory()->create();
        
        // First call (should cache)
        $start = microtime(true);
        $order->canTransition('pay');
        $firstCallDuration = microtime(true) - $start;
        
        // Second call (should use cache)
        $start = microtime(true);
        $order->canTransition('pay');
        $secondCallDuration = microtime(true) - $start;
        
        $this->assertLessThan($firstCallDuration, $secondCallDuration, 'Cached call should be faster');
    }
}
```

## 🚀 Best Practices

### Test Organization

1. **Separate concerns** - Unit tests for guards/actions, integration tests for workflows
2. **Use factories** - Create models in different states easily
3. **Mock dependencies** - Isolate state machine logic from external services
4. **Test edge cases** - Invalid states, failed guards, exception handling
5. **Performance testing** - Ensure state machines scale with your application

### Test Coverage

Ensure comprehensive coverage of:
- All state transitions
- All guard conditions (pass/fail scenarios)
- All action executions and side effects
- Event dispatch and handling
- History recording
- Error conditions and exception handling

## 🚀 Next Steps

Now that you understand testing, explore:

### Core Features
- [⚙️ Configuration Guide](Configuration-Guide) - Advanced configuration
- [🛠️ Console Commands](Console-Commands) - CLI tools for testing
- [📊 State History](State-History) - Test history functionality

### Examples and Patterns
- [💡 Examples Collection](Examples-Collection) - Testing examples
- [📦 Order Workflow](Order-Workflow-Example) - Complete test suite
- [🔄 User Workflow](User-Workflow-Guide) - Advanced testing patterns

### Advanced Topics
- [🎯 Events System](Events-System) - Event testing
- [🛡️ Guards & Actions](Guards-&-Actions) - Guard and action testing

Ready to explore CLI tools? Check out [🛠️ Console Commands](Console-Commands)!
