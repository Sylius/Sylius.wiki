## Cart Change
* `RefreshCartListener::onCartChange` (priority 255)
  * `Order:calculateTotal` : refreshes the order
* `OrderTaxationListener::onCartChange`
  * `TaxationProcessor::applyTaxes` : matches the tax zone with shipping address if any, and handle TaxAdjustments
* `OrderPromotionListener::processOrderPromotion` (priority -50)
  * `PromotionProcessor::process(Order)` : reverts all already applied promotions, and then apply eligible promotions
  * `Order::calculateTotal` : refreshes the order
* `OrderInventoryListener::onCartChange` (priority -100)
  * `InventoryHandler::processInventoryUnits` : creates inventory units according to order items, with state `in_cart`

## Addressing Step
### Addressing Initialize
### Addressing Pre Complete
* `OrderTaxation::onCartChange` (idem as for event Cart Change)
  * `TaxationProcessor::applyTaxes` : matches the tax zone with shipping address if any, and handle TaxAdjustments
* `OrderPromotionListener::processOrderPromotion` (idem as for event Cart Change)
  * `PromotionProcessor::process(Order)` : reverts all already applied promotions, and then apply eligible promotions
  * `Order::calculateTotal` : refreshes the order

## Shipping Step
### Shipping Initialize
* `OrderShippingListener::processOrderShipments`
  * `ShipmentFactory::createShipment(Order)` : Create a shipment based on inventory units if it doesn't already exist

### Shipping Pre Complete
* `OrderShippingListener::processOrderShippingCharges`
  * `ShippingProcessor::applyShippingCharges(Order)` : Delete and add all shipping adjustments
