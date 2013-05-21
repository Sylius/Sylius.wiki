The aim of this RFC is to introduce a my account section for Sylius as presented [here](https://github.com/Sylius/Sylius/issues/88).

The _my account_ section is restricted to logged users. A _my account_ link appears in the menu of the site.

## Features
### Your information
Allows the user to edit his information : firstname, lastname, email and his billing address (see further)...

### Your password
Allows the user to change his password.

### Address book
Allows the user to store his different addresses. A user has :
* several addresses
* one billing address
* one default shipping address

These addresses will be used during the order process : the user will be able to choose between them.

The default shipping address appears first. The billing address appears second. The others addresses follows in their descendant order of creation.

Actions available :
* delete the address (the billing address can not be deleted) after having validated a confirmation dialog
* edit the address (editing the billing address redirect to the _Your information_ section) : opens a popin allowing to edit the address
* use the address as default shipping address

### Wish list
Allows the user to retrieve the products he added to his wish list. Several actions are available :
* remove a product from the wish list
* add a product to the cart

Once ordered, the article is automatically removed from the wish list.

### Tracking orders / invoices
Allows the user to list all the orders he placed with the following information :
<table>
<tr>
 <th>Date</th>
 <th>Order number</th>
 <th>Amount</th>
 <th>Status</th>
 <th>Invoice</th>
 <th></th>
</tr>
<tr>
 <td>May 5, 2013</td>
 <td>30510110607C</td>
 <td>173,67 €</td>
 <td>Sent on May 8, 2013<br/>Tracking number : <a href="#">8V69692580122</a></td>
 <td><a href="#">PDF export of the invoice</a></td>
 <td><a href="#">Details</a></td>
</tr>
<tr>
 <td>June 22, 2012</td>
 <td>01228101495C</td>
 <td> 29,84 € </td>
 <td>Canceled by the customer</td>
 <td>-</td>
 <td>-</td>
</tr>
</table>

The Details link opens a popin with the details of the order:
* date, shipment mode, payment mode, order number, status, tracking number
* the list of products with thumbnail, name, unit price, amount
* shipping, amount total, a link to a PDF export of the invoice

### Your discount vouchers / assets
Allows the user to view the list of his discount vouchers. **TODO**

Allows the user to view the list of his assets. **TODO**

### Saved carts
Allows the user to retrieve the carts he saved with the following information :
<table>
<tr>
 <th>Name of the cart</th>
 <th>Availability</th>
 <th>Creation date</th>
 <th>Amount</th>
 <th></th>
</tr>
<tr>
 <td>Gift for Virginie</td>
 <td>Available</td>
 <td>May 18, 2013</td>
 <td>102,36 €</td>
 <td><a ref="#">Details</a></td>
</tr>
<tr>
 <td>Beautiful mugs</td>
 <td>Unavailable</td>
 <td>February 03, 2013</td>
 <td>26 €</td>
 <td><a ref="#">Details</a></td>
</tr>
</table>

The Details link opens a popin that lists all the product of this saved cart. Two actions are availables :
* Delete the saved cart
* Order the saved cart : products which are not "orderable" anymore (ie : deleted or disabled) are not added to the new order.

## Implementation

### Founding principles
* code located in `SyliusWebBundle`
* new `Frontend` controller `AccountController` ?

### Your information
* import (or customize) `FOSUserBundle` routes (Profile)
* override `FOSUserBundle` templates (Profile)

### Your password
* import (or customize) `FOSUserBundle` routes (ChangePassword)
* override `FOSUserBundle` templates (ChangePassword)

### Address book
* a user has several addresses : add a one-to-one unidirectional relationship from `User` to `Sylius\Bundle\AddressingBundle\Model\AddressInterface`
* a user has one billing address : add a one-to-many relationship with joined table from `User` to `Sylius\Bundle\AddressingBundle\Model\AddressInterface`
* a user has one default shipping address : add a one-to-many unidirectional with joined table relationship from `User` to `Sylius\Bundle\AddressingBundle\Model\AddressInterface`
* adding a small template in `SyliusAddressingBundle` to display one address (can be easily overridden in the app if needed) 
 
### Wish list
**TODO**

### Tracking orders / invoices
**TODO**

### Your discount vouchers / assets
**TODO**

### Saved carts
**TODO**


## Enhancements / Later


