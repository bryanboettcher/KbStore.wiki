# Inventory Business Rules by MassTransit States

## Initially State

### When receiving CreateInventoryRequest:
#### When StockQuantity < 0:
- Do: Nothing (don't create saga)
- Raise: No events
- Respond: InventoryFailure (ValidationError, "Stock quantity cannot be negative")

#### When PartNumber is unique AND StockQuantity >= 0:
- Do: Create saga, set PartNumber/Description/StockQuantity properties
- Transition: To Available state
- Raise: InventoryCreated event
- Respond: CreateInventoryResponse

### When receiving CreateInventoryRequest for existing PartNumber:
*Note: This triggers "During Available, When Created" since saga already exists*
- Do: Nothing (don't modify existing saga)
- Stay: In Available state
- Raise: No events
- Respond: InventoryFailure (ConflictError, "part number already exists")

---

## Available State

### When receiving IncreaseInventoryQuantityRequest:
- Do: Add quantity to StockQuantity
- Stay: In Available state
- Raise: InventoryQuantityIncreased event
- Respond: UpdateInventoryResponse

### When receiving DecreaseInventoryQuantityRequest:
#### When requested quantity <= current StockQuantity:
- Do: Subtract quantity from StockQuantity
- Stay: In Available state
- Raise: InventoryQuantityDecreased event
- Respond: UpdateInventoryResponse

#### When requested quantity > current StockQuantity:
- Do: Nothing (don't modify StockQuantity)
- Stay: In Available state
- Raise: No events
- Respond: InventoryFailure (InvalidState, "Cannot decrease quantity by X. Current stock: Y")

### When receiving UpdateInventoryDescriptionRequest:
- Do: Update Description property
- Stay: In Available state
- Raise: InventoryDescriptionUpdated event
- Respond: UpdateInventoryResponse

### When receiving HoldInventoryRequest:
- Do: Nothing to properties
- Transition: To OnHold state
- Raise: InventoryHeld event
- Respond: HoldInventoryResponse

### When receiving DeleteInventoryRequest:
- Do: Nothing to properties
- Transition: To Discontinued state
- Raise: InventoryDiscontinued event
- Respond: DeleteInventoryResponse

### When receiving InventoryStatusRequest:
- Do: Nothing
- Stay: In Available state
- Raise: No events
- Respond: InventoryStatusResponse

---

## OnHold State

### When receiving UpdateInventoryDescriptionRequest:
- Do: Update Description property
- Stay: In OnHold state
- Raise: InventoryDescriptionUpdated event
- Respond: UpdateInventoryResponse

### When receiving ReleaseInventoryRequest:
- Do: Nothing to properties
- Transition: To Available state
- Raise: InventoryReleased event
- Respond: ReleaseInventoryResponse

### When receiving DeleteInventoryRequest:
- Do: Nothing to properties
- Transition: To Discontinued state
- Raise: InventoryDiscontinued event
- Respond: DeleteInventoryResponse

### When receiving InventoryStatusRequest:
- Do: Nothing
- Stay: In OnHold state
- Raise: No events
- Respond: InventoryStatusResponse

### When receiving IncreaseInventoryQuantityRequest:
- Do: Nothing
- Stay: In OnHold state
- Raise: No events
- Respond: InventoryFailure (InvalidState, "Cannot modify quantity while inventory item is on hold")

### When receiving DecreaseInventoryQuantityRequest:
- Do: Nothing
- Stay: In OnHold state
- Raise: No events
- Respond: InventoryFailure (InvalidState, "Cannot modify quantity while inventory item is on hold")

---

## Discontinued State

### When receiving InventoryStatusRequest:
- Do: Nothing
- Stay: In Discontinued state
- Raise: No events
- Respond: InventoryStatusResponse

### When receiving DeleteInventoryRequest:
- Do: Complete saga lifecycle
- Transition: Finalize saga (remove from repository)
- Raise: InventoryDeleted event
- Respond: DeleteInventoryResponse

### When receiving ANY other request:
- Do: Nothing
- Stay: In Discontinued state
- Raise: No events
- Respond: InventoryFailure (InvalidState, "Cannot modify discontinued inventory item")

---

## Backordered State

### When receiving UpdateInventoryDescriptionRequest:
- Do: Update Description property
- Stay: In Backordered state
- Raise: InventoryDescriptionUpdated event
- Respond: UpdateInventoryResponse

### When receiving IncreaseInventoryQuantityRequest:
- Do: Add quantity to StockQuantity
- Transition: To Available state
- Raise: InventoryQuantityIncreased event
- Respond: UpdateInventoryResponse

### When receiving DeleteInventoryRequest:
- Do: Nothing to properties
- Transition: To Discontinued state
- Raise: InventoryDiscontinued event
- Respond: DeleteInventoryResponse

### When receiving InventoryStatusRequest:
- Do: Nothing
- Stay: In Backordered state
- Raise: No events
- Respond: InventoryStatusResponse

### When receiving DecreaseInventoryQuantityRequest:
- Do: Nothing
- Stay: In Backordered state
- Raise: No events
- Respond: InventoryFailure (InvalidState, "Cannot decrease quantity of backordered inventory item")

### When receiving HoldInventoryRequest:
- Do: Nothing
- Stay: In Backordered state
- Raise: No events
- Respond: InventoryFailure (InvalidState, "Cannot hold backordered inventory item")

---

## Questions for Business Clarification:

1. **Backordered Transitions**: How/when do items transition TO Backordered state? Should DecreaseQuantity automatically transition to Backordered when stock hits 0?

2. **Hold Business Logic**: What triggers the need to hold inventory items? Is this for maintenance, quality control, or administrative purposes?

3. **Discontinued vs Deleted**: What business event should trigger the final DeleteInventoryRequest after an item is discontinued?

4. **Missing Operations**: Are there any other operations needed (like transferring between locations, adjusting for damage, etc.)?