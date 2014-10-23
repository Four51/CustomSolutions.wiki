### Add a checkbox to Checkout - Shipping to save a new shipping address as the billing address

#### Add below code to partials/controls/addressInput.html underneath the div ``<div class="row create-address-type">``
```
<div class="row create-address-shipping">
   <div class="checkbox">
      <label ng-show="user.Permissions.contains('CreateBillToAddress')">
      <input name="isBilling" type="checkbox" ng-model="address.IsBilling" ng-required="!address.IsShipping" />
      {{'Same Address for Billing' | r | xlat}}
      </label>
   </div>
</div>
```
***
#### Add below style to custom.css
```
.create-address-shipping {
	display:none;
}

.shipSection .create-address-shipping {
    display: block;
}
```
***
#### Add shipSection class to partials/controls/orderShipping.html top div

```
<div class="panel panel-default panel-order shipSection">
```