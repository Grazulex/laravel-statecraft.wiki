# 🛡️ Guards & Actions

Implement powerful business logic with Guards and Actions in Laravel Statecraft.

## 📖 Overview

Guards and Actions are the core components that bring business logic to your state machines:

- **Guards** - Validate whether a transition can occur (pre-transition checks)
- **Actions** - Execute code during state transitions (business logic)

Both Guards and Actions can be configured in YAML and are dynamically resolved through Laravel's container.

## 🛡️ Guards

Guards are validation classes that determine if a state transition is allowed.

### Creating a Guard

Guards must implement the `Guard` contract:

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;

class PaymentGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        // Return true if transition should be allowed
        return $model->total > 0 && 
               $model->customer->hasValidPaymentMethod();
    }
}
```

### Guard Examples

#### Simple Validation Guard

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;

class CanSubmitGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        return !empty($model->customer_email) && 
               !empty($model->items) && 
               $model->total > 0;
    }
}
```

#### Permission-Based Guard

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Auth;

class IsManagerGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        $user = Auth::user();
        
        return $user && $user->hasRole('manager');
    }
}
```

#### Business Rule Guard

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;

class MinimumAmountGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        $minimumAmount = $context['minimum_amount'] ?? 100;
        
        return $model->total >= $minimumAmount;
    }
}
```

### Using Guards in YAML

#### Simple Guard

```yaml
transitions:
  - name: pay
    from: pending
    to: paid
    guard: PaymentGuard
```

#### Multiple Guards (AND logic)

```yaml
transitions:
  - name: approve
    from: pending
    to: approved
    guards: [IsManagerGuard, MinimumAmountGuard]
```

#### Guard with Context

```yaml
transitions:
  - name: process_large_order
    from: paid
    to: processing
    guard: 
      class: MinimumAmountGuard
      context:
        minimum_amount: 1000
```

## ⚡ Actions

Actions execute business logic during state transitions.

### Creating an Action

Actions must implement the `Action` contract:

```php
<?php

namespace App\Actions;

use Grazulex\LaravelStatecraft\Contracts\Action;
use Illuminate\Database\Eloquent\Model;

class ProcessPaymentAction implements Action
{
    public function execute(Model $model, array $context = []): void
    {
        // Execute business logic
        $paymentService = app(PaymentService::class);
        $paymentService->processPayment($model, $context);
        
        // Update model
        $model->update([
            'payment_processed_at' => now(),
            'payment_method' => $context['payment_method'] ?? 'default'
        ]);
    }
}
```

### Action Examples

#### Notification Action

```php
<?php

namespace App\Actions;

use Grazulex\LaravelStatecraft\Contracts\Action;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Mail;
use App\Mail\OrderConfirmationMail;

class SendConfirmationEmailAction implements Action
{
    public function execute(Model $model, array $context = []): void
    {
        if ($model->customer_email) {
            Mail::to($model->customer_email)
                ->send(new OrderConfirmationMail($model));
        }
    }
}
```

#### Integration Action

```php
<?php

namespace App\Actions;

use Grazulex\LaravelStatecraft\Contracts\Action;
use Illuminate\Database\Eloquent\Model;
use App\Services\InventoryService;

class UpdateInventoryAction implements Action
{
    public function __construct(
        private InventoryService $inventoryService
    ) {}

    public function execute(Model $model, array $context = []): void
    {
        foreach ($model->items as $item) {
            $this->inventoryService->reserve(
                $item['product_id'], 
                $item['quantity']
            );
        }
        
        $model->update(['inventory_reserved_at' => now()]);
    }
}
```

#### Logging Action

```php
<?php

namespace App\Actions;

use Grazulex\LaravelStatecraft\Contracts\Action;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Log;

class LogTransitionAction implements Action
{
    public function execute(Model $model, array $context = []): void
    {
        Log::info('State transition executed', [
            'model' => get_class($model),
            'model_id' => $model->id,
            'from_state' => $context['from'] ?? 'unknown',
            'to_state' => $context['to'] ?? 'unknown',
            'transition' => $context['transition'] ?? 'unknown',
            'user_id' => auth()->id(),
            'timestamp' => now()
        ]);
    }
}
```

### Using Actions in YAML

#### Simple Action

```yaml
transitions:
  - name: pay
    from: pending
    to: paid
    action: ProcessPaymentAction
```

#### Multiple Actions (executed in sequence)

```yaml
transitions:
  - name: ship
    from: processing
    to: shipped
    actions: [CreateShipmentAction, SendTrackingEmailAction, UpdateInventoryAction]
```

#### Action with Context

```yaml
transitions:
  - name: notify
    from: pending
    to: pending
    action:
      class: SendEmailAction
      context:
        template: reminder
        delay_minutes: 60
```

## 🧩 Guard Expressions

For complex business logic, use guard expressions with boolean operators.

### AND Logic

All conditions must be true:

```yaml
transitions:
  - name: approve
    from: pending
    to: approved
    guard:
      and:
        - IsManagerGuard
        - MinimumAmountGuard
        - HasValidPaymentGuard
```

### OR Logic

At least one condition must be true:

```yaml
transitions:
  - name: expedite
    from: processing
    to: shipped
    guard:
      or:
        - IsVIPCustomerGuard
        - HasExpressShippingGuard
        - IsUrgentOrderGuard
```

### NOT Logic

Condition must be false:

```yaml
transitions:
  - name: approve
    from: pending
    to: approved
    guard:
      not: IsBlacklistedCustomerGuard
```

### Complex Expressions

Combine multiple operators:

```yaml
transitions:
  - name: auto_approve
    from: pending
    to: approved
    guard:
      and:
        - or:
          - IsVIPCustomerGuard
          - HasManagerApprovalGuard
        - not: IsBlacklistedCustomerGuard
        - MinimumAmountGuard
```

### Nested Expressions

```yaml
guard:
  and:
    - IsManagerGuard
    - or:
      - and:
        - MinimumAmountGuard
        - HasValidPaymentGuard
      - IsVIPCustomerGuard
    - not:
      - or:
        - IsBlacklistedGuard
        - IsFraudulentGuard
```

## 🔧 Advanced Features

### Guards with Dependency Injection

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;
use App\Services\PaymentService;
use App\Services\FraudDetectionService;

class PaymentSecurityGuard implements Guard
{
    public function __construct(
        private PaymentService $paymentService,
        private FraudDetectionService $fraudService
    ) {}

    public function passes(Model $model, array $context = []): bool
    {
        // Check payment method validity
        if (!$this->paymentService->isValidPaymentMethod($model->payment_method)) {
            return false;
        }
        
        // Check for fraud
        if ($this->fraudService->isSuspicious($model)) {
            return false;
        }
        
        return true;
    }
}
```

### Actions with Service Integration

```php
<?php

namespace App\Actions;

use Grazulex\LaravelStatecraft\Contracts\Action;
use Illuminate\Database\Eloquent\Model;
use App\Services\NotificationService;
use App\Services\AuditService;

class ComplexNotificationAction implements Action
{
    public function __construct(
        private NotificationService $notificationService,
        private AuditService $auditService
    ) {}

    public function execute(Model $model, array $context = []): void
    {
        // Send notifications
        $this->notificationService->notifyStakeholders($model, [
            'customer' => $model->customer_email,
            'manager' => 'manager@company.com',
            'warehouse' => 'warehouse@company.com'
        ]);
        
        // Log audit trail
        $this->auditService->logStateTransition($model, $context);
        
        // Update model with metadata
        $model->update([
            'notifications_sent_at' => now(),
            'notified_parties' => ['customer', 'manager', 'warehouse']
        ]);
    }
}
```

### Context-Aware Guards

```php
<?php

namespace App\Guards;

use Grazulex\LaravelStatecraft\Contracts\Guard;
use Illuminate\Database\Eloquent\Model;

class TimeBasedGuard implements Guard
{
    public function passes(Model $model, array $context = []): bool
    {
        $allowedHours = $context['allowed_hours'] ?? [9, 17]; // 9 AM to 5 PM
        $currentHour = now()->hour;
        
        return $currentHour >= $allowedHours[0] && 
               $currentHour <= $allowedHours[1];
    }
}
```

## 🧪 Testing Guards and Actions

### Testing Guards

```php
<?php

namespace Tests\Unit\Guards;

use App\Guards\PaymentGuard;
use App\Models\Order;
use App\Models\Customer;
use Tests\TestCase;

class PaymentGuardTest extends TestCase
{
    public function test_passes_with_valid_payment()
    {
        $customer = Customer::factory()->withValidPayment()->create();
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
}
```

### Testing Actions

```php
<?php

namespace Tests\Unit\Actions;

use App\Actions\SendConfirmationEmailAction;
use App\Models\Order;
use Illuminate\Support\Facades\Mail;
use App\Mail\OrderConfirmationMail;
use Tests\TestCase;

class SendConfirmationEmailActionTest extends TestCase
{
    public function test_sends_confirmation_email()
    {
        Mail::fake();
        
        $order = Order::factory()->create([
            'customer_email' => 'test@example.com'
        ]);
        
        $action = new SendConfirmationEmailAction();
        $action->execute($order);
        
        Mail::assertSent(OrderConfirmationMail::class, function ($mail) use ($order) {
            return $mail->hasTo('test@example.com');
        });
    }
}
```

### Integration Testing

```php
<?php

namespace Tests\Feature;

use App\Models\Order;
use Tests\TestCase;

class OrderStateMachineTest extends TestCase
{
    public function test_payment_transition_with_guard_and_action()
    {
        $order = Order::factory()->withValidPayment()->create();
        
        // Verify guard passes
        $this->assertTrue($order->canTransition('pay'));
        
        // Execute transition (guard + action)
        $order->transition('pay');
        
        // Verify state change
        $this->assertEquals('paid', $order->currentState());
        
        // Verify action was executed
        $this->assertNotNull($order->payment_processed_at);
    }
}
```

## 📁 Project Organization

### Directory Structure

```
app/
├── Guards/
│   ├── Payment/
│   │   ├── PaymentGuard.php
│   │   ├── PaymentSecurityGuard.php
│   │   └── MinimumAmountGuard.php
│   ├── Access/
│   │   ├── IsManagerGuard.php
│   │   ├── IsCustomerGuard.php
│   │   └── IsVIPGuard.php
│   └── Business/
│       ├── InventoryGuard.php
│       ├── TimeBasedGuard.php
│       └── RegionGuard.php
├── Actions/
│   ├── Notifications/
│   │   ├── SendEmailAction.php
│   │   ├── SendSMSAction.php
│   │   └── PushNotificationAction.php
│   ├── Integration/
│   │   ├── UpdateInventoryAction.php
│   │   ├── CreateShipmentAction.php
│   │   └── ProcessPaymentAction.php
│   └── Audit/
│       ├── LogTransitionAction.php
│       └── CreateAuditTrailAction.php
```

## 🚀 Next Steps

Now that you understand Guards and Actions, explore:

### Core Features
- [🎯 Events System](Events-System) - Event-driven workflows
- [📊 State History](State-History) - Track state changes
- [📋 YAML Configuration](YAML-Configuration) - Master YAML syntax

### Real-World Examples
- [📦 Order Workflow](Order-Workflow-Example) - E-commerce processing
- [📝 Article Publishing](Article-Publishing-Example) - Content management
- [👤 User Subscription](User-Subscription-Example) - Subscription workflows

### Advanced Topics
- [🧪 Testing Guide](Testing-Guide) - Test your guards and actions
- [⚙️ Configuration Guide](Configuration-Guide) - Advanced configuration
- [🛠️ Console Commands](Console-Commands) - CLI tools

Ready to implement event-driven workflows? Check out [🎯 Events System](Events-System)!
