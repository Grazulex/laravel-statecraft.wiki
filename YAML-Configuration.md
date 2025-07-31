# 📋 YAML Configuration

Master the complete YAML syntax for defining state machines in Laravel Statecraft.

## 📖 Overview

Laravel Statecraft uses YAML files to define state machines in a clean, readable format. These files are stored in the `state-machines/` directory and follow a specific schema.

## 🏗️ Basic YAML Structure

### Minimal State Machine

```yaml
name: OrderStateMachine
model: App\Models\Order
initial_state: pending

states:
  - name: pending
    description: Order awaiting payment
  - name: paid
    description: Order has been paid

transitions:
  - name: pay
    from: pending
    to: paid
```

### Complete YAML Schema

```yaml
# Required: State machine name (must match filename)
name: OrderStateMachine

# Required: Eloquent model class
model: App\Models\Order

# Required: Initial state when model is created
initial_state: pending

# Optional: State machine description
description: "Order processing workflow"

# Optional: Configuration options
config:
  enable_history: true
  enable_events: true

# Required: List of all possible states
states:
  - name: pending
    description: "Order is pending payment"
    metadata:
      color: "#FFA500"
      icon: "clock"
  
  - name: paid
    description: "Order has been paid"
    metadata:
      color: "#00FF00"
      icon: "check"

# Required: State transitions
transitions:
  - name: pay
    description: "Process payment for order"
    from: pending
    to: paid
    guard: PaymentGuard
    action: ProcessPayment
    metadata:
      requires_confirmation: true
```

## 🎯 States Configuration

### Basic State Definition

```yaml
states:
  - name: pending
    description: "Order awaiting payment"
  
  - name: processing
    description: "Order is being processed"
```

### States with Metadata

```yaml
states:
  - name: pending
    description: "Order awaiting payment"
    metadata:
      color: "#FFA500"
      icon: "clock"
      department: "sales"
      priority: "normal"
  
  - name: shipped
    description: "Order has been shipped"
    metadata:
      color: "#0066CC"
      icon: "truck"
      department: "logistics"
      requires_tracking: true
```

### State Validation Rules

States must follow these rules:
- **Unique names**: Each state name must be unique
- **Valid identifiers**: Names must be valid PHP identifiers (no spaces, special characters)
- **Initial state**: Must exist in the states list

## 🔄 Transitions Configuration

### Basic Transition

```yaml
transitions:
  - name: pay
    from: pending
    to: paid
```

### Transition with Single Guard and Action

```yaml
transitions:
  - name: process
    description: "Start processing the order"
    from: paid
    to: processing
    guard: InventoryGuard
    action: StartProcessing
```

### Multiple Source States

```yaml
transitions:
  - name: cancel
    from: [pending, paid, processing]
    to: cancelled
    action: CancelOrder
```

### Multiple Guards and Actions

```yaml
transitions:
  - name: ship
    from: processing
    to: shipped
    guards: [InventoryGuard, AddressVerificationGuard]
    actions: [CreateShipment, NotifyCustomer, UpdateInventory]
```

### Transitions with Metadata

```yaml
transitions:
  - name: expedite
    from: processing
    to: shipped
    guard: IsVIPCustomer
    action: ExpediteShipping
    metadata:
      cost: 25.00
      requires_approval: true
      max_weight: 10
```

## 🛡️ Guards Configuration

Guards validate whether a transition can occur.

### Simple Guard

```yaml
transitions:
  - name: pay
    from: pending
    to: paid
    guard: PaymentGuard
```

### Multiple Guards (AND logic)

```yaml
transitions:
  - name: ship
    from: processing
    to: shipped
    guards: [InventoryGuard, AddressGuard]
```

### Guard with Configuration

```yaml
transitions:
  - name: process_large_order
    from: paid
    to: processing
    guard: 
      class: MinimumAmountGuard
      config:
        minimum_amount: 1000
        currency: "USD"
```

## ⚡ Actions Configuration

Actions execute during state transitions.

### Simple Action

```yaml
transitions:
  - name: pay
    from: pending
    to: paid
    action: ProcessPayment
```

### Multiple Actions (executed in order)

```yaml
transitions:
  - name: ship
    from: processing
    to: shipped
    actions: [CreateShipment, SendTrackingEmail, UpdateInventory]
```

### Action with Configuration

```yaml
transitions:
  - name: send_reminder
    from: pending
    to: pending
    action:
      class: SendReminderEmail
      config:
        template: "order_reminder"
        delay_hours: 24
```

## 🔍 Guard Expressions

For complex conditional logic, use guard expressions:

### Boolean Operators

```yaml
transitions:
  - name: approve_order
    from: pending
    to: approved
    guard:
      and:
        - IsCustomerVerified
        - HasValidPaymentMethod
        - or:
          - IsVIPCustomer
          - IsManagerApproved
```

### Negation

```yaml
transitions:
  - name: reject
    from: pending
    to: rejected
    guard:
      not: IsBlacklisted
```

### Complex Expression

```yaml
transitions:
  - name: expedite
    from: processing
    to: shipped
    guard:
      and:
        - or:
          - IsVIPCustomer
          - HasExpressShipping
        - not: IsInternationalOrder
        - InventoryGuard
```

## ⚙️ Configuration Options

### State Machine Configuration

```yaml
name: OrderStateMachine
model: App\Models\Order
initial_state: pending

# Configuration block
config:
  # Enable state history tracking
  enable_history: true
  
  # Enable event firing
  enable_events: true
  
  # Custom state field name (default: 'status')
  state_field: 'current_state'
  
  # Validation rules
  strict_transitions: true
  
  # Custom namespaces
  guards_namespace: "App\\OrderGuards"
  actions_namespace: "App\\OrderActions"
```

### Global Metadata

```yaml
name: OrderStateMachine
model: App\Models\Order
initial_state: pending

# Global metadata
metadata:
  version: "1.0"
  author: "Development Team"
  created_at: "2024-01-01"
  tags: ["e-commerce", "orders"]

states:
  # ... states definition
```

## 📁 File Organization

### Single File Structure

```
state-machines/
├── OrderStateMachine.yaml
├── UserRegistrationStateMachine.yaml
└── ArticleWorkflow.yaml
```

### Directory Structure (for complex workflows)

```
state-machines/
├── order/
│   ├── OrderStateMachine.yaml
│   ├── RefundStateMachine.yaml
│   └── PaymentStateMachine.yaml
├── user/
│   ├── RegistrationStateMachine.yaml
│   └── SubscriptionStateMachine.yaml
└── content/
    ├── ArticleStateMachine.yaml
    └── CommentModerationStateMachine.yaml
```

## ✅ Best Practices

### Naming Conventions

```yaml
# Good: Clear, descriptive names
name: OrderProcessingStateMachine
states:
  - name: awaiting_payment
  - name: payment_confirmed
  - name: being_processed

transitions:
  - name: confirm_payment
    from: awaiting_payment
    to: payment_confirmed
```

### Documentation

```yaml
name: OrderStateMachine
description: "Handles the complete order lifecycle from creation to delivery"

states:
  - name: pending
    description: "Order created but payment not yet processed"
  
transitions:
  - name: pay
    description: "Process customer payment and move to paid state"
    from: pending
    to: paid
```

### Logical Grouping

```yaml
# Group related transitions
transitions:
  # Payment flow
  - name: pay
    from: pending
    to: paid
  
  - name: refund
    from: paid
    to: refunded
  
  # Fulfillment flow
  - name: process
    from: paid
    to: processing
  
  - name: ship
    from: processing
    to: shipped
```

## 🚨 Common Validation Errors

### Missing Required Fields

```yaml
# ❌ Invalid: Missing required fields
name: OrderStateMachine
# Missing: model, initial_state, states, transitions
```

### Invalid State References

```yaml
# ❌ Invalid: Referenced state doesn't exist
states:
  - name: pending
  - name: paid

transitions:
  - name: process
    from: paid
    to: processing  # Error: 'processing' state not defined
```

### Circular Dependencies

```yaml
# ❌ Invalid: Circular transition
transitions:
  - name: transition_a
    from: state_a
    to: state_b
    guard: TransitionBGuard
  
  - name: transition_b
    from: state_b
    to: state_a
    guard: TransitionAGuard  # Potential circular dependency
```

## 🛠️ Validation Tools

### Validate YAML Files

```bash
# Validate all state machines
php artisan statecraft:validate --all

# Validate specific state machine
php artisan statecraft:validate OrderStateMachine

# Show detailed validation output
php artisan statecraft:validate --verbose
```

### Export to Mermaid Diagram

```bash
# Export state machine to Mermaid diagram
php artisan statecraft:export OrderStateMachine --format=mermaid

# Export to file
php artisan statecraft:export OrderStateMachine --format=mermaid --output=order-diagram.md
```

## 🚀 Next Steps

Now that you understand YAML configuration, explore:

### Implementation
- [🛡️ Guards & Actions](Guards-&-Actions) - Implement business logic
- [🎯 Events System](Events-System) - Add event-driven workflows
- [📊 State History](State-History) - Track state changes

### Examples
- [📦 Order Workflow](Order-Workflow-Example) - Complete order processing example
- [📝 Article Publishing](Article-Publishing-Example) - Content management workflow
- [👤 User Subscription](User-Subscription-Example) - Subscription management

### Advanced Topics
- [🧪 Testing Guide](Testing-Guide) - Test your state machines
- [⚙️ Configuration Guide](Configuration-Guide) - Advanced configuration
- [🛠️ Console Commands](Console-Commands) - Master the CLI tools

Ready to add business logic? Check out [🛡️ Guards & Actions](Guards-&-Actions)!
