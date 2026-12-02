# 🎯 Laravel Statecraft

**Advanced State Machine implementation for Laravel applications**

Laravel Statecraft provides declarative state management through YAML configuration. Build complex workflows with conditional transitions, guards, actions, and comprehensive state tracking - perfect for order processing, user workflows, approval systems, and any application requiring sophisticated state management.

## 🌟 Why Laravel Statecraft?

- **📄 YAML-Driven**: Define state machines in simple, readable YAML files
- **🔄 Flexible Transitions**: Conditional transitions with guards and actions
- **🎯 Event System**: Built-in events for state changes and transitions
- **📊 State History**: Track all state changes with timestamps
- **🛡️ Guards & Actions**: Pre/post transition validation and processing
- **🔗 Model Integration**: Seamless Eloquent model integration
- **🎨 CLI Tools**: Artisan commands for state machine management
- **📈 Visualization**: Export state machines to Mermaid diagrams and Graphviz DOT graphs
- **🧪 Test-Friendly**: Built-in testing utilities

## ⚡ Quick Start

### 1. Install the Package
```bash
composer require grazulex/laravel-statecraft
```

### 2. Create Your First State Machine
```bash
php artisan statecraft:make OrderStateMachine --model=Order
```

### 3. Define States and Transitions in YAML
```yaml
# state-machines/OrderStateMachine.yaml
name: OrderStateMachine
model: App\Models\Order
initial_state: pending

states:
  - name: pending
    description: Order is pending payment
  - name: paid
    description: Order has been paid
  - name: shipped
    description: Order has been shipped

transitions:
  - name: pay
    from: pending
    to: paid
    guard: PaymentGuard
    action: ProcessPayment
  
  - name: ship
    from: paid
    to: shipped
    action: CreateShipment
```

### 4. Add the Trait to Your Model
```php
use Grazulex\LaravelStatecraft\HasStateMachine;

class Order extends Model
{
    use HasStateMachine;
    
    protected $stateMachine = 'OrderStateMachine';
}
```

### 5. Use State Transitions
```php
$order = Order::create(['amount' => 100]);

// Check current state
$order->getCurrentState(); // 'pending'

// Transition to next state
$order->transitionTo('pay');
$order->getCurrentState(); // 'paid'

// Check if transition is possible
$order->canTransitionTo('ship'); // true
```

## 🎯 Use Cases

Laravel Statecraft excels in scenarios requiring complex state management:

- **📦 Order Processing** - E-commerce order workflows with payment, fulfillment, and shipping
- **👥 User Registration** - Multi-step user onboarding and verification processes
- **📝 Approval Systems** - Document review, request approval, and content moderation
- **📰 Content Publishing** - Article drafting, review, and publication workflows
- **💳 Subscription Management** - User subscription lifecycle and payment handling

## 📚 Documentation

Ready to dive deeper? Our comprehensive guides will get you up to speed:

### Getting Started
- [Installation & Setup](Installation-&-Setup) - Install and configure Laravel Statecraft
- [Basic Usage Guide](Basic-Usage-Guide) - Learn the fundamentals
- [Your First State Machine](Configuration-Guide) - Step-by-step tutorial

### Core Concepts
- [YAML Configuration](YAML-Configuration) - Complete YAML syntax reference
- [Guards & Actions](Guards-&-Actions) - Implement conditional logic and side effects
- [Events System](Events-System) - Handle state change events
- [State History](State-History) - Track and audit state changes

### Advanced Topics
- [Console Commands](Console-Commands) - CLI tools and utilities
- [Testing Guide](Testing-Guide) - Test your state machines effectively

### Examples
- [Order Workflow Example](Order-Workflow-Example) - Complete e-commerce order processing
- [Article Publishing Example](Article-Publishing-Example) - Content management workflow
- [User Subscription Example](User-Subscription-Example) - Subscription lifecycle management
- [Event Usage Example](Event-Usage-Example) - Working with state machine events
- [Examples Collection](Examples-Collection) - More real-world examples

## 🚀 What's Next?

1. **[Install Laravel Statecraft](Installation-&-Setup)** and get up and running in minutes
2. **[Follow the Basic Usage Guide](Basic-Usage-Guide)** to understand core concepts
3. **[Explore Examples](Examples-Collection)** to see real-world implementations
4. **[Join our Community](https://github.com/Grazulex/laravel-statecraft)** and contribute to the project

---

**Ready to transform your Laravel application's state management?** Let's get started! 🎯
