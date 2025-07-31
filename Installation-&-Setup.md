# 📖 Installation & Setup

Welcome to Laravel Statecraft! This guide will help you get started with advanced state machine implementation for Laravel applications.

## 📦 Installation

### Requirements

- PHP ^8.1
- Laravel ^10.0 || ^11.0

### Install via Composer

Install the package via Composer:

```bash
composer require grazulex/laravel-statecraft
```

> **💡 Auto-Discovery**  
> The service provider will be automatically registered thanks to Laravel's package auto-discovery.

### Publish Configuration

Publish the configuration file:

```bash
php artisan vendor:publish --tag=statecraft-config
```

This will create `config/statecraft.php` with default configuration options.

### Publish Migrations (Optional)

If you want to use state history tracking, publish and run the migrations:

```bash
php artisan vendor:publish --tag=statecraft-migrations
php artisan migrate
```

This creates the `state_machine_histories` table for tracking state changes.

## 🚀 Quick Start

### 1. Create a State Machine Definition

Generate a new state machine using the Artisan command:

```bash
php artisan statecraft:make OrderStateMachine --model=Order
```

This creates:
- `state-machines/OrderStateMachine.yaml` - State machine definition
- `app/Guards/` directory for guard classes
- `app/Actions/` directory for action classes

### 2. Define Your State Machine in YAML

Edit the generated `state-machines/OrderStateMachine.yaml`:

```yaml
name: OrderStateMachine
model: App\Models\Order
initial_state: pending

states:
  - name: pending
    description: Order is pending payment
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
    action: MarkAsDelivered
  
  - name: cancel
    from: [pending, paid, processing]
    to: cancelled
    action: CancelOrder
```

### 3. Add the Trait to Your Model

Update your Eloquent model to use the state machine:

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
        'status', // This field will store the current state
    ];
}
```

### 4. Create Database Migration

Ensure your model's table has a state field:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::create('orders', function (Blueprint $table) {
            $table->id();
            $table->unsignedBigInteger('customer_id');
            $table->decimal('total', 10, 2);
            $table->string('status')->default('pending'); // State field
            $table->timestamps();
        });
    }

    public function down()
    {
        Schema::dropIfExists('orders');
    }
};
```

### 5. Basic Usage

Now you can use state transitions in your application:

```php
// Create a new order (starts in 'pending' state)
$order = Order::create([
    'customer_id' => 1,
    'total' => 100.00
]);

// Check current state
echo $order->currentState(); // 'pending'

// Transition to next state
$order->transition('pay'); // Moves to 'paid' state

// Check if transition is possible
if ($order->canTransition('process')) {
    $order->transition('process');
}

// Get available transitions
$availableTransitions = $order->availableTransitions();
// Returns: ['process'] (if in 'paid' state)

// Get state history (if enabled)
$history = $order->stateHistory();
```

## ⚙️ Configuration

The configuration file `config/statecraft.php` provides several options:

```php
return [
    // Path where state machine YAML files are stored
    'state_machines_path' => base_path('state-machines'),
    
    // Enable state history tracking
    'enable_history' => true,
    
    // Cache state machine definitions
    'cache_enabled' => true,
    'cache_ttl' => 3600, // 1 hour
    
    // Default directories for guards and actions
    'guards_namespace' => 'App\\Guards',
    'actions_namespace' => 'App\\Actions',
    
    // Events configuration
    'enable_events' => true,
];
```

## 🎯 Next Steps

Congratulations! You've successfully installed and configured Laravel Statecraft. Here's what to explore next:

### Learn the Basics
- [📋 YAML Configuration](YAML-Configuration) - Learn the complete YAML syntax
- [🎓 Basic Usage Guide](Basic-Usage-Guide) - Dive deeper into state machine usage
- [💡 Examples Collection](Examples-Collection) - Explore real-world examples

### Add Business Logic
- [🛡️ Guards & Actions](Guards-&-Actions) - Add validation and processing logic
- [🎯 Events System](Events-System) - Implement event-driven workflows
- [📊 State History](State-History) - Track state changes

### Advanced Features
- [⚙️ Configuration Guide](Configuration-Guide) - Advanced configuration options
- [🧪 Testing Guide](Testing-Guide) - Test your state machines
- [🛠️ Console Commands](Console-Commands) - Master the CLI tools

## 🔧 Troubleshooting

### Common Issues

**State machine file not found**
- Ensure the YAML file exists in the `state-machines/` directory
- Check the file name matches the class name exactly

**Model trait not working**
- Verify the `HasStateMachine` trait is imported
- Ensure the `$stateMachine` property is set correctly

**Migrations not running**
- Run `php artisan migrate` after publishing migrations
- Check database connection configuration

### Getting Help

- Check the [💡 Examples Collection](Examples-Collection) for working examples
- Review the [🛡️ Guards & Actions](Guards-&-Actions) guide for business logic
- Explore the [📋 YAML Configuration](YAML-Configuration) for syntax reference

Ready to build powerful workflows? Start with our [💡 Examples Collection](Examples-Collection)!
