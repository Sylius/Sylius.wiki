## Successful Order

<table>
<tr>
 <th>Action</th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/OrderBundle/Model/OrderStates.php">Order Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/PaymentsBundle/Model/PaymentInterface.php">Payment Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/InventoryBundle/Model/InventoryUnitInterface.php">Inventory Units Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/ShippingBundle/Model/ShipmentInterface.php">Shipments Status</a></th>
 <th>Note</th>
</tr>
<tr>
 <td>Add item to cart</td>
 <td>cart</td>
 <td>new</td>
 <td>checkout</td>
 <td>checkout</td>
 <td>Payment and Shipment not created yet</td>
</tr>
<tr>
 <td>Checkout process</td>
 <td>cart</td>
 <td>new</td>
 <td>checkout</td>
 <td>checkout</td>
 <td>Payment and Shipment are created</td>
</tr>
<tr>
 <td>Checkout finished (not paid)</td>
 <td>pending</td>
 <td>new</td>
 <td>on-hold</td>
 <td>on-hold</td>
 <td>Inventory units and shipments are locked via on-hold status. Order `completedAt` attribute is filled.</td>
</tr>
<tr>
 <td>Payment received</td>
 <td>confirmed</td>
 <td>completed</td>
 <td>sold</td>
 <td>ready</td>
 <td>Notified by paypal, be2bill, etc.</td>
</tr>
<tr>
 <td>Shipping</td>
 <td>shipped</td>
 <td>completed</td>
 <td>sold</td>
 <td>shipped</td>
 <td>Shipments shipped</td>
</tr>
<tr>
 <td colspan="6"><i>Addition if an item is returned</i></td>
</tr>
<tr>
 <td>Return item</td>
 <td>(partially_)returned</td>
 <td>completed or (partially_)refunded</td>
 <td>sold or returned</td>
 <td>(partially)_returned</td>
 <td></td>
</tr>
</table>

## Payment not received
<table>
<tr>
 <th>Action</th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/OrderBundle/Model/OrderStates.php">Order Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/PaymentsBundle/Model/PaymentInterface.php">Payment Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/InventoryBundle/Model/InventoryUnitInterface.php">Inventory Units Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/ShippingBundle/Model/ShipmentInterface.php">Shipments Status</a></th>
 <th>Note</th>
</tr>
<tr>
 <td>Add item to cart</td>
 <td>cart</td>
 <td></td>
 <td>checkout</td>
 <td></td>
 <td>Payment and Shipment not created yet</td>
</tr>
<tr>
 <td>Checkout process</td>
 <td>cart</td>
 <td>new</td>
 <td>checkout</td>
 <td>checkout</td>
 <td>Payment and Shipment are created</td>
</tr>
<tr>
 <td>Checkout finished (not paid)</td>
 <td>pending</td>
 <td>new</td>
 <td>on-hold</td>
 <td>on-hold</td>
 <td>Inventory units and shipments are locked via on-hold status. Order `completedAt` attribute is filled.</td>
</tr>
<tr>
 <td>Time out short after payment not received</td>
 <td>cart</td>
 <td>void</td>
 <td>checkout</td>
 <td>checkout</td>
 <td>Use case: visitor didn't pay in like 15min. We release inventory units but keep its cart. Action by cron, fixed time after a delay of payment not received.</td>
</tr>
<tr>
 <td>Time out 2 after payment not received</td>
 <td>abandoned</td>
 <td>void</td>
 <td>(deleted)</td>
 <td>(deleted)</td>
 <td>Use case: visitor didn't pay in like 1 day. We consider his cart as abandoned and if he returns, a new cart will be created. Action by cron, fixed time after a delay of payment not received.</td>
</tr>
</table>

## Payment cancelled or failed
<table>
<tr>
 <th>Action</th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/OrderBundle/Model/OrderStates.php">Order Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/PaymentsBundle/Model/PaymentInterface.php">Payment Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/InventoryBundle/Model/InventoryUnitInterface.php">Inventory Units Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/ShippingBundle/Model/ShipmentInterface.php">Shipments Status</a></th>
 <th>Note</th>
</tr>
<tr>
 <td>Add item to cart</td>
 <td>cart</td>
 <td></td>
 <td>checkout</td>
 <td></td>
 <td>Payment and Shipment not created yet</td>
</tr>
<tr>
 <td>Checkout process</td>
 <td>cart</td>
 <td>new</td>
 <td>checkout</td>
 <td>checkout</td>
 <td>Payment and Shipment are created</td>
</tr>
<tr>
 <td>Checkout finished (not paid)</td>
 <td>pending</td>
 <td>new</td>
 <td>on-hold</td>
 <td>on-hold</td>
 <td>Inventory units and shipments are locked via on-hold status. Order `completedAt` attribute is filled.</td>
</tr>
<tr>
 <td>Payment cancelled or failed</td>
 <td>cart</td>
 <td>cancelled or failed</td>
 <td>checkout</td>
 <td>checkout</td>
 <td>Revert the order at a "cart" status: release inventory units but keep everything in the cart for a new payment (after modification of the cart or not). Keep in mind that all payment statuses are logged in PaymentLog for follow up.</td>
</tr>
</table>

## Order Cancelled
<table>
<tr>
 <th>Action</th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/OrderBundle/Model/OrderStates.php">Order Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/PaymentsBundle/Model/PaymentInterface.php">Payment Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/InventoryBundle/Model/InventoryUnitInterface.php">Inventory Units Status</a></th>
 <th><a href="https://github.com/Sylius/Sylius/blob/master/src/Sylius/Bundle/ShippingBundle/Model/ShipmentInterface.php">Shipments Status</a></th>
 <th>Note</th>
</tr>
<tr>
 <td>Add item to cart</td>
 <td>cart</td>
 <td></td>
 <td>checkout</td>
 <td></td>
 <td>Payment and Shipment not created yet</td>
</tr>
<tr>
 <td>Checkout process</td>
 <td>cart</td>
 <td>new</td>
 <td>checkout</td>
 <td>checkout</td>
 <td>Payment and Shipment are created</td>
</tr>
<tr>
 <td>Checkout finished (not paid)</td>
 <td>pending</td>
 <td>new</td>
 <td>on-hold</td>
 <td>on-hold</td>
 <td>Inventory units and shipments are locked via on-hold status. Order `completedAt` attribute is filled.</td>
</tr>
<tr>
 <td>Order Cancelled</td>
 <td>cancelled</td>
 <td>void</td>
 <td>(deleted)</td>
 <td>(deleted)</td>
 <td>Order cancelled by user or admin</td>
</tr>
</table>