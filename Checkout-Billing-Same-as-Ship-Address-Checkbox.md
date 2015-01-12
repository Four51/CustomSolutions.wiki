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
```
/*same as ship address checkbox*/
if ($scope.currentOrder.BillAddressID != $scope.orderShipAddress.ID) {
	$scope.currentOrder.copyShipAddress = false;
}
if ($scope.currentOrder.BillAddressID == $scope.orderShipAddress.ID) {
	$scope.currentOrder.copyShipAddress = true;
}
/*same as ship address checkbox*/
```
* add resetBilling fn for same as shipping checkbox / lines 66-84
```
/*same as ship address checkbox*/
$scope.resetBilling = function() {

	if ($scope.currentOrder.copyShipAddress == true) {
		$scope.currentOrder.BillAddressID = $scope.orderShipAddress.ID;
		$scope.shipaddress.IsBilling = true;
	}
	if ($scope.currentOrder.copyShipAddress == false) {
		$scope.currentOrder.BillAddressID = '';
		$scope.shipaddress.IsBilling = false;
	}
}

$scope.$on('shipChange', function() {
	$scope.currentOrder.BillAddressID = '';
	$scope.shipaddress.IsBilling = false;
	$scope.currentOrder.copyShipAddress = false;
});
/*same as ship address checkbox*/
```
