### To include actual (not custom) Ship Rates in Ship Method Select

Add a File Override for ``partials/controls/orderShipping.html``

Replace the following code (on lines 56, 138)

```ng-options="shipper.Name as shipper.Name for shipper in shippers | noliverates"```

with the below code

```ng-options="shipper.Name as (shipper.Name + ' ' + (shipper.ShippingRate.Price | culturecurrency)) for shipper in shippers"```