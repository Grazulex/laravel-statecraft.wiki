# 📄 YAML Configuration

This guide covers the complete YAML syntax for defining state machines in Laravel Statecraft. YAML files provide a clean, readable way to define your state machine logic.

## 📁 File Location

State machine YAML files are stored in:
```
resources/state-machines/
├── OrderStateMachine.yaml
├── UserStateMachine.yaml
└── ArticleStateMachine.yaml
```

## 🏗️ Basic Structure

Every state machine YAML file follows this basic structure:

```yaml
name: StateMachineName
model: App\Models\ModelName
initial_state: initial_state_name
field: status  # Optional: custom field name (defaults to 'status')

states:
  - name: state_one
    description: Description of state one
  - name: state_two
    description: Description of state two

transitions:
  - name: transition_name
    from: source_state
    to: target_state
    guard: GuardClass
    action: ActionClass
```

## 🎯 State Machine Properties

### Required Properties

#### `name`
The unique identifier for your state machine:
```yaml
name: OrderStateMachine
```

#### `model`
The Eloquent model class this state machine applies to:
```yaml
model: App\Models\Order
```

#### `initial_state`
The default state for new model instances:
```yaml
initial_state: pending
```

### Optional Properties

#### `field`
The database column that stores the current state (defaults to `status`):
```yaml
field: current_status
```

#### `final`
The list of final (terminal) states, where the workflow is allowed to end:
```yaml
state_machine:
  name: order-workflow
  model: App\Models\Order
  states: [pending, paid, shipped, delivered, cancelled]
  initial: pending
  final: [delivered, cancelled]
```

`final` is only used by `statecraft:validate`. When it is set, any other state without outgoing transitions is reported as a sink state. When it is omitted, every state without outgoing transitions counts as final.

#### `description`
Human-readable description of the state machine:
```yaml
description: "Manages the complete order lifecycle from creation to delivery"
```

## 🔄 States Configuration

### Simple State List
For basic state machines, use a simple array:
```yaml
states: [draft, pending, approved, rejected, completed]
```

### Detailed State Objects
For more complex state machines with metadata:
```yaml
states:
  - name: pending
    description: Order is awaiting payment
    metadata:
      color: yellow
      icon: clock
      
  - name: paid
    description: Payment has been processed
    metadata:
      color: green
      icon: check-circle
      
  - name: cancelled
    description: Order was cancelled by customer
    metadata:
      color: red
      icon: x-circle
      final: true  # Mark as final state
```

### State Metadata
Add custom metadata to states for UI rendering or business logic:
```yaml
states:
  - name: processing
    description: Order is being processed
    metadata:
      estimated_duration: 24  # hours
      requires_notification: true
      department: fulfillment
```

## ⚡ Transitions Configuration

### Basic Transition
```yaml
transitions:
  - name: pay
    from: pending
    to: paid
```

### Transition with Guard
```yaml
transitions:
  - name: approve
    from: pending
    to: approved
    guard: ManagerGuard
```

### Transition with Action
```yaml
transitions:
  - name: ship
    from: paid
    to: shipped
    action: CreateShipmentAction
```

### Transition with Both Guard and Action
```yaml
transitions:
  - name: process_payment
    from: pending
    to: paid
    guard: PaymentValidationGuard
    action: ProcessPaymentAction
```

### Multiple Source States
Allow transitions from multiple states:
```yaml
transitions:
  - name: cancel
    from: [pending, paid, processing]
    to: cancelled
    action: RefundPaymentAction
```

### Transition Metadata
Add metadata for UI or business logic:
```yaml
transitions:
  - name: expedite
    from: processing
    to: expedited
    guard: IsVIPCustomer
    action: ExpediteOrder
    metadata:
      cost: 25.00
      description: "Rush processing for VIP customers"
      requires_approval: false
```

## 🛡️ Guards Configuration

### Simple Guard
Reference a guard class:
```yaml
guard: PaymentGuard
```

### Method-based Guard
Use a method from your model:
```yaml
guard: canBeShipped  # Calls $model->canBeShipped()
```

### Complex Guard Expressions
Combine multiple guards with logical operators:

#### AND Logic
All guards must pass:
```yaml
guard:
  and:
    - IsManager
    - HasMinimumAmount
    - not: IsBlacklisted
```

#### OR Logic
At least one guard must pass:
```yaml
guard:
  or:
    - IsAdmin
    - IsOwner
    - IsVIPCustomer
```

#### Mixed Logic
Combine AND/OR logic:
```yaml
guard:
  and:
    - or:
        - IsManager
        - IsAdmin
    - HasValidPayment
    - not: IsBlacklisted
```

### Inline Guard Expressions
Define simple conditions inline:
```yaml
guard: "amount > 100"  # Simple expression
```

## ⚙️ Actions Configuration

### Simple Action
Reference an action class:
```yaml
action: SendEmailAction
```

### Method-based Action
Use a method from your model:
```yaml
action: sendNotification  # Calls $model->sendNotification()
```

### Multiple Actions
Execute multiple actions in sequence:
```yaml
action:
  - ProcessPaymentAction
  - SendConfirmationEmail
  - UpdateInventory
```

### Action with Parameters
Pass parameters to actions:
```yaml
action:
  class: SendEmailAction
  parameters:
    template: order_confirmation
    priority: high
```

## 📋 Complete Example

Here's a comprehensive order workflow example:

```yaml
name: OrderWorkflow
model: App\Models\Order
initial_state: draft
field: status
description: "Complete e-commerce order processing workflow"

states:
  - name: draft
    description: Order is being created
    metadata:
      editable: true
      
  - name: pending
    description: Order is awaiting payment
    metadata:
      color: yellow
      
  - name: paid
    description: Payment has been processed
    metadata:
      color: blue
      
  - name: processing
    description: Order is being fulfilled
    metadata:
      color: orange
      estimated_duration: 24
      
  - name: shipped
    description: Order has been shipped
    metadata:
      color: purple
      
  - name: delivered
    description: Order has been delivered
    metadata:
      color: green
      final: true
      
  - name: cancelled
    description: Order was cancelled
    metadata:
      color: red
      final: true
      
  - name: returned
    description: Order was returned
    metadata:
      color: gray
      final: true

transitions:
  - name: submit
    from: draft
    to: pending
    guard:
      and:
        - hasValidItems
        - hasShippingAddress
    action: notifyPaymentDue
    
  - name: pay
    from: pending
    to: paid
    guard:
      and:
        - PaymentGuard
        - not: IsBlacklisted
    action:
      - ProcessPaymentAction
      - SendConfirmationEmail
    metadata:
      requires_payment: true
      
  - name: process
    from: paid
    to: processing
    guard: hasInventory
    action:
      - ReserveInventory
      - NotifyWarehouse
      
  - name: ship
    from: processing
    to: shipped
    guard:
      and:
        - isPackaged
        - hasShippingLabel
    action:
      - CreateShipment
      - SendTrackingInfo
      
  - name: deliver
    from: shipped
    to: delivered
    action:
      - MarkAsDelivered
      - SendDeliveryConfirmation
      
  - name: cancel
    from: [draft, pending, paid]
    to: cancelled
    action:
      - RefundPayment
      - SendCancellationEmail
      
  - name: return
    from: delivered
    to: returned
    guard: isWithinReturnPeriod
    action:
      - ProcessReturn
      - InitiateRefund
```

## 🔧 Advanced Features

### Conditional Transitions
Use complex conditions:
```yaml
transitions:
  - name: auto_approve
    from: pending
    to: approved
    guard:
      and:
        - "amount < 1000"
        - IsRegularCustomer
        - not: RequiresManualReview
```

### Nested State Machines
Reference other state machines:
```yaml
states:
  - name: payment_processing
    description: Processing payment
    sub_state_machine: PaymentStateMachine
```

### Time-based Transitions
Configure automatic transitions:
```yaml
transitions:
  - name: auto_cancel
    from: pending
    to: cancelled
    trigger: timeout
    delay: 24h  # Cancel after 24 hours
    action: SendTimeoutNotification
```

## ✅ Validation

Laravel Statecraft validates your YAML configuration. Common validation rules:

- All referenced states must be defined
- Transitions must reference valid states
- Guard and action classes must exist, including every guard inside `and`/`or`/`not` expressions (short names are also looked up in `App\StateMachines\Guards` / `App\StateMachines\Actions`, and container bindings are accepted)
- Initial state must be defined
- Every state must be reachable from the initial state
- States listed under `final` must be defined
- No sink states: when `final` is set, a state without outgoing transitions must be listed as final
- Every state must have a path to a final state (states caught in a loop with no exit are reported). Machines with no final state at all, such as an on/off toggle, are treated as cyclic by design and skip this check

Use the validation command:
```bash
php artisan statecraft:validate OrderWorkflow
```

## 🚀 What's Next?

Now that you understand YAML configuration:

1. **[Learn Guards & Actions](Guards-&-Actions)** - Implement business logic
2. **[Explore Examples](Examples-Collection)** - See complete workflows
3. **[Set up Events](Events-System)** - Handle state change notifications
4. **[Test Your State Machine](Testing-Guide)** - Ensure everything works

---

**Need help with complex workflows?** Check out our [examples collection](Examples-Collection) for real-world implementations.
