#### js/directives/ordershipping.js

* Inject $rootScope (line 1)
```
four51.app.directive('ordershipping', ['$rootScope', 'Order', 'Shipper', 'Address', 'AddressList', function($rootScope, Order, Shipper, Address, AddressList) {
```
* add broadcast for ship address change / line 152 right above `saveChanges()` fn.
```
// broadcast to orderbilling.js that ship address changed
$rootScope.$broadcast('shipChange');
```

* add broadcast for ship method change / line 204 right above `$scope.$on`
```
// broadcast to orderbilling.js that ship method changed
$rootScope.$broadcast('shipChange');
```

#### js/directives/orderbilling.js

* Inject $rootScope, OrderService, and ShipperService (line 1)
```
four51.app.directive('orderbilling', ['$rootScope', 'Order', 'Shipper', 'Address', 'AddressList', function($rootScope, Order, Shipper, Address, AddressList) {
```
* add currentOrder.copyShipAddress scope (line 14) before `$scope.billaddress = { Country: 'US', IsShipping: false, IsBilling: true };`
```
$scope.currentOrder.copyShipAddress = false;
```

* update $scope.watch on line 36 with code below / lines 36-54
```
$scope.$watch('currentOrder.BillAddressID', function(newValue) {
	if (newValue) {
		Address.get(newValue, function(add) {
			if ($scope.user.Permissions.contains('EditBillToName') && !add.IsCustEditable) {
				$scope.currentOrder.BillFirstName = add.FirstName;
				$scope.currentOrder.BillLastName = add.LastName;
			}
			$scope.BillAddress = add;
		});

		if ($scope.currentOrder.BillAddressID != $scope.orderShipAddress.ID) {
			$scope.currentOrder.copyShipAddress = false;
		}
		if ($scope.currentOrder.BillAddressID == $scope.orderShipAddress.ID) {
			$scope.currentOrder.copyShipAddress = true;
		}
		
	}
});
```
* add resetBilling fn and $scope.$on for same as shipping checkbox under `$scope.$on('event:AddressCancel')` / lines 60-78
```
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
```

#### partials/controls/orderBilling.html

* Update the ng-show on line 13 as shown below
```
<div ng-show="billaddressform || (!currentOrder.BillAddressID && billaddresses.length == 0 && user.Permissions.contains('CreateBillToAddress'))">
```

* Update the ng-hide on line 15 as shown below
```
<div ng-hide="billaddressform || (!currentOrder.BillAddressID && billaddresses.length == 0 && user.Permissions.contains('CreateBillToAddress'))">
```

#### partials/controls/paymentSelection.html

* Add ng-disabled to the New Address button on line 30 as shown below
```
<button class="btn btn-info pull-right" type="button"
		ng-hide="(billaddressform || (!addressform && (addresses | filter:{IsBilling:true}).length == 0) || !user.Permissions.contains('CreateBillToAddress'))"
		ng-click="billaddressform = true" ng-disabled="currentOrder.copyShipAddress">
	{{('New' | r) + ' ' +  ('Address' | r) | xlat}}
</button>
```