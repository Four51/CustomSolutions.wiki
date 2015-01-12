#### js/directives/ordershipping.js

* Inject $rootScope (line 1)
```
four51.app.directive('ordershipping', ['$rootScope', 'Order', 'Shipper', 'Address', 'AddressList', function($rootScope, Order, Shipper, Address, AddressList) {
```
* add broadcast for ship address change / line 153
* add broadcast for ship method change / line 203

#### js/directives/orderbilling.js

* Inject $rootScope, OrderService, and ShipperService (line 1)
```
four51.app.directive('orderbilling', ['$rootScope', 'Order', 'Shipper', 'Address', 'AddressList', function($rootScope, Order, Shipper, Address, AddressList) {
```
* add currentOrder.copyShipAddress scope (line 14) before `$scope.billaddress = { Country: 'US', IsShipping: false, IsBilling: true };`
```
/*same as ship address checkbox*/
$scope.currentOrder.copyShipAddress = false;
/*same as ship address checkbox*/
```

* add to $scope.watch for same as shipping checkbox / lines 52-57
* add resetBilling fn for same as shipping checkbox / lines 66-84