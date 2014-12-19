#### js/directives/orderbilling.js

1. Inject $rootScope, OrderService, and ShipperService
2. 
```
four51.app.directive('orderbilling', ['$rootScope', 'Order', 'Shipper', 'Address', 'AddressList', function($rootScope, Order, Shipper, Address, AddressList) {
	var obj = {
		restrict: 'AE',
		templateUrl: 'partials/controls/orderBilling.html',
		controller: ['$scope', function($scope) {
			AddressList.clear();
			AddressList.billing(function(list) {
				$scope.billaddresses = list;
				if ($scope.isEditforApproval) {
					if (!AddressList.contains($scope.currentOrder.BillAddress))
						$scope.billaddresses.push($scope.currentOrder.BillAddress);
				}
				$scope.currentOrder.copyBillingAddress = false;
				//add this line here to default billing address to shipping address
				//$scope.currentOrder.BillAddressID = $scope.orderShipAddress.ID;
			});
			$scope.billaddress = { Country: 'US', IsShipping: false, IsBilling: true };

			$scope.$on('event:AddressSaved', function(event, address) {
				if (address.IsBilling) {
					$scope.currentOrder.BillAddressID = address.ID;
					$scope.billaddressform = false;
				}

				AddressList.billing(function(list) {
					$scope.billaddresses = list;
					if ($scope.isEditforApproval) {
						$scope.billaddresses.push($scope.currentOrder.BillAddress);
					}
				});
				$scope.billaddress = { Country: 'US', IsShipping: false, IsBilling: true };
			});
			
			$scope.$watch('currentOrder.BillAddressID', function(newValue) {
				if (newValue) {
					Address.get(newValue, function(add) {
						if ($scope.user.Permissions.contains('EditBillToName') && !add.IsCustEditable) {
							$scope.currentOrder.BillFirstName = add.FirstName;
							$scope.currentOrder.BillLastName = add.LastName;
						}
						$scope.BillAddress = add;
					});
				}
			});

			$scope.$on('event:AddressCancel', function(event) {
				$scope.billaddressform = false;
			});
			
			//custom	
			$scope.resetBilling = function() {
			
				if ($scope.currentOrder.copyBillingAddress == true) {
					$scope.currentOrder.BillAddressID = $scope.orderShipAddress.ID;
					$scope.shipaddress.IsBilling = true;
				}
				if ($scope.currentOrder.copyBillingAddress == false) {
					$scope.currentOrder.BillAddressID = '';
					$scope.shipaddress.IsBilling = false;
				}
			}

			$scope.$on('shipAddressChange', function() {
				$scope.currentOrder.BillAddressID = '';
				$scope.shipaddress.IsBilling = false;
				$scope.currentOrder.copyBillingAddress = false;
			});
			//
		}]
	};
	return obj;
}]);

four51.app.directive('billingmessage', function() {
	var obj = {
		restrict: 'E',
		templateUrl: 'partials/messages/billing.html'
	};
	return obj;
});
```

/* js/directives/ordershipping.js */

four51.app.directive('ordershipping', ['$rootScope', 'Order', 'Shipper', 'Address', 'AddressList', function($rootScope, Order, Shipper, Address, AddressList) {
	var obj = {
		restrict: 'AE',
		templateUrl: 'partials/controls/orderShipping.html',
		controller: ['$scope', function($scope) {
			AddressList.clear();
			AddressList.shipping(function(list) {
				$scope.shipaddresses = list;
				if ($scope.isEditforApproval) {
					if (!AddressList.contains($scope.currentOrder.ShipAddress))
						$scope.shipaddresses.push($scope.currentOrder.ShipAddress);
				}
			});
			$scope.shipaddress = { Country: 'US', IsShipping: true, IsBilling: false };
			$scope.$on('event:AddressCancel', function() {
				$scope.shipaddressform = false;
			});
			$scope.$on('event:AddressSaved', function(event, address) {
				if (address.IsShipping) {
					$scope.currentOrder.ShipAddressID = address.ID;
					if (!$scope.shipToMultipleAddresses)
						$scope.setShipAddressAtOrderLevel();
					$scope.shipaddressform = false;
				}

				AddressList.shipping(function(list) {
					$scope.shipaddresses = list;
					if ($scope.isEditforApproval) {
						$scope.shipaddresses.push($scope.currentOrder.ShipAddress);
						$scope.shipaddresses.push($scope.currentOrder.BillAddress);
					}
				});
				$scope.shipaddress = { Country: 'US', IsShipping: true, IsBilling: false };
			});

			var saveChanges = function(callback, error) {
				$scope.errorMessage = null;
				var auto = $scope.currentOrder.autoID;
				Order.save($scope.currentOrder,
					function(data) {
						$scope.currentOrder = data;
						$scope.displayLoadingIndicator = false;
						if (auto) {
							$scope.currentOrder.autoID = true;
							$scope.currentOrder.ExternalID = 'auto';
						}
						if (callback) callback($scope.currentOrder);
					},
					function(ex) {
						if (auto)
							$scope.currentOrder.ExternalID = auto;
						$scope.errorMessage = ex.Message;
						$scope.shippingUpdatingIndicator = false;
						$scope.shippingFetchIndicator = false;
						if (error) error(ex);
					}
				);
			};

			Shipper.query($scope.currentOrder, function(list) {
				$scope.shippers = list;
				// sometimes the current shipper is not longer available. we need to clear the shipping information in that case
				var exists = false;
				angular.forEach(list, function(s) {
					if (!exists && $scope.currentOrder.LineItems[0].ShipperID == s.ID)
						exists = true;
				});
				if (!exists) {
					Order.clearshipping($scope.currentOrder);
				}
			});

			$scope.setMultipleShipAddress = function() {
				$scope.currentOrder.forceMultipleShip(true);
				angular.forEach($scope.currentOrder.LineItems, function(li, i) {
					if (i == 0) return;
					li.ShipAddressID = null;
					li.ShipFirstName = null;
					li.ShipLastName = null;
					li.ShipperID = null;
					li.ShipperName = null;
					li.ShipAccount = null;
				});
			}

			$scope.setSingleShipAddress = function() {
				$scope.currentOrder.forceMultipleShip(false);
				angular.forEach($scope.currentOrder.LineItems, function(li) {
					li.ShipAddressID = $scope.currentOrder.LineItems[0].ShipAddressID;
					li.ShipFirstName = $scope.currentOrder.LineItems[0].ShipFirstName;
					li.ShipLastName = $scope.currentOrder.LineItems[0].ShipLastName;
					li.ShipperID = $scope.currentOrder.LineItems[0].ShipperID;
					li.ShipAccount = $scope.currentOrder.LineItems[0].ShipAccount;
				});
			};

			$scope.$watch('currentOrder.ShipAddressID', function(newValue) {
				$scope.orderShipAddress = {};
				if ($scope.currentOrder) {
					$scope.currentOrder.ShipFirstName = null;
					$scope.currentOrder.ShipLastName = null;
					angular.forEach($scope.currentOrder.LineItems, function(item) {
						item.ShipFirstName = null;
						item.ShipLastName = null;
					});
				}

				if (newValue) {
					Address.get(newValue, function(add) {
						if ($scope.user.Permissions.contains('EditShipToName') && !add.IsCustEditable) {
							angular.forEach($scope.currentOrder.LineItems, function(item) {
								item.ShipFirstName = add.FirstName;
								item.ShipLastName = add.LastName;
							});
						}
						$scope.orderShipAddress = add;
					});
				}
			});

			$scope.setShipAddressAtLineItem = function(item) {
				item.ShipFirstName = null;
				item.ShipLastName = null;
				saveChanges(
					function(order) {
						Shipper.query(order,
							function(list) {
								$scope.shippers = list;
							}
						);
					},
					function(ex) {
						item.ShipAddressID = null;
					}
				);
			};

			$scope.setShipAddressAtOrderLevel = function() {
				$scope.shippingFetchIndicator = true;
				$scope.currentOrder.ShipperName = null;
				$scope.currentOrder.Shipper = null;
				$scope.currentOrder.ShipperID = null;
				angular.forEach($scope.currentOrder.LineItems, function(li) {
					li.ShipAddressID = $scope.currentOrder.ShipAddressID;
					li.ShipFirstName = null;
					li.ShipLastName = null;
					li.ShipperName = null;
					li.Shipper = null;
					li.ShipperID = null;
				});
				
				// broadcast to orderbilling.js that ship address changed
				$rootScope.$broadcast('shipAddressChange');
				
				saveChanges(
					function(order) {
						Shipper.query(order, function(list) {
							$scope.shippers = list;
								$scope.shippingFetchIndicator = false;
							}
						);
					},
					function(ex) {
						$scope.currentOrder.ShipAddressID = null;
						angular.forEach($scope.currentOrder.LineItems, function(li) {
							li.ShipAddressID = null;
						});
					}
				);
			};
			$scope.updateShipper = function(li) {
				$scope.shippingUpdatingIndicator = true;
				$scope.shippingFetchIndicator = true;
				if (!li) { // at the order level
					angular.forEach($scope.shippers, function(s) {
						if (s.Name == $scope.currentOrder.LineItems[0].ShipperName)
							$scope.currentOrder.Shipper = s;
					});

					angular.forEach($scope.currentOrder.LineItems, function(item) {
						item.ShipperName = $scope.currentOrder.Shipper ? $scope.currentOrder.Shipper.Name : null;
						item.ShipperID = $scope.currentOrder.Shipper ? $scope.currentOrder.Shipper.ID : null;
					});

					saveChanges(function() {
						$scope.shippingUpdatingIndicator = false;
						$scope.shippingFetchIndicator = false;
					});
				}
				else { // at the lineitem level for multiple shipping
					angular.forEach($scope.shippers, function(s) {
						if (s.Name == li.ShipperName)
							li.Shipper = s;
					});
					li.ShipperName = li.Shipper.Name;
					li.ShipperID = li.Shipper.ID;
					saveChanges(function() {
						$scope.shippingUpdatingIndicator = false;
						$scope.shippingFetchIndicator = false;
					});
				}
				
				// broadcast to orderbilling.js that ship method changed
				$rootScope.$broadcast('shipAddressChange');
			};

			$scope.$on('event:AddressCancel', function(event) {
				$scope.addressform = false;
			});
		}]
	};
	return obj;
}]);

four51.app.directive('shippingmessage', function() {
	var obj = {
		restrict: 'E',
		templateUrl: 'partials/messages/shipping.html'
	};
	return obj;
});


/* partials/controls/orderBilling.html */

<div class="panel panel-default panel-order">
    <div class="panel-heading" ng-class="{'no': cart_billing.$invalid, 'yes': !cart_billing.$invalid, 'open': checkOutSection == 'billing' }">
        <h3 ng-click="checkOutSection = 'billing'" class="panel-title">
            <i class="pull-left" ng-class="{'fa fa-warning': cart_billing.$invalid, 'fa fa-check-circle': !cart_billing.$invalid }"></i>
            {{'Billing' | r | xlat}}
			<i class="pull-right" ng-class="{'fa fa-caret-up': currentOrder.checkOutSection == 'billing', 'fa fa-caret-down': currentOrder.checkOutSection != 'billing' }"></i>
        </h3>
    </div>
    <div class="panel-body collapse" collapse="checkOutSection != 'billing'">
		<div>
			<billingmessage />
		</div>
		<!--custom: add checkbox-->
		<div class="row" ng-hide="billaddressform">
			<div class="checkbox">
				<label>
					<input name="sameAsShipping" type="checkbox" ng-model="currentOrder.copyShipAddress" ng-change="resetBilling()" 
					ng-disabled="!currentOrder.ShipAddressID" />
					{{'Same as Shipping Address' | r | xlat}}
				</label>
			</div>
		</div>
		<!--custom: add checkbox-->
		<!--<div ng-show="billaddressform || (billaddresses.length == 0 && user.Permissions.contains('CreateBillToAddress'))">-->
        <div ng-show="billaddressform || (!currentOrder.BillAddressID && billaddresses.length == 0 && user.Permissions.contains('CreateBillToAddress'))">
            <addressinput address='billaddress' user='user'></addressinput>
        </div>
        <!--<div ng-hide="billaddressform || (billaddresses.length == 0 && user.Permissions.contains('CreateBillToAddress'))">-->
		<div ng-hide="billaddressform || (!currentOrder.BillAddressID && billaddresses.length == 0 && user.Permissions.contains('CreateBillToAddress'))">
            <form name="cart_billing" novalidate="">
                <div>
                    <paymentselector></paymentselector>
                    <div class="view-form-icon" ng-hide="currentOrder.copyShipAddress" ng-show="billaddresses.length > 0">
                        <div ng-class="{'view-form-select': !currentOrder.BillAddressID, '': currentOrder.BillAddressID }">
                            <label class="required">{{('Billing' | r) + ' ' + ('Address' | r) | xlat}}</label>
                            <select class="form-control" ng-show="billaddresses" name="billingAddress"
                                    ng-options="address.ID as address.AddressName for address in billaddresses | filter:{IsBilling:true}" 
									ng-model="currentOrder.BillAddressID" required>
                                <option value=""></option>
                            </select>
                            <i class="fa fa-map-marker"></i>
                        </div>
                    </div>
                    <!--<div class="order-location" ng-show="BillAddress">-->
					<div class="order-location" ng-show="currentOrder.BillAddressID">
                        <p><strong><small>{{('Billing' | r) + ' ' + ('Location' | r) | xlat}}</small></strong></p>
                        <!--<p ng-show="BillAddress.AddressName"><small>{{BillAddress.AddressName}}</small></p>-->
                        <p ng-show="BillAddress.CompanyName"><small>{{BillAddress.CompanyName}}</small></p>
                        <p ng-show="(BillAddress.FirstName || BillAddress.LastName) && (!user.Permissions.contains('EditBillToName') && BillAddress.IsCustEditable)">
                            <small>{{BillAddress.FirstName + ' ' + BillAddress.LastName}}</small>
                        </p>
                        <div class="row" ng-show="user.Permissions.contains('EditBillToName') && !BillAddress.IsCustEditable">
                            <div class="col-sm-2">
                                <input class="form-control" ng-required="user.Permissions.contains('EditBillToName') && !BillAddress.IsCustEditable" type="text" ng-model="currentOrder.BillFirstName" placeholder="{{('First' | r) + ' ' + ('Name' | r) | xlat}}" autocomplete="off" />
                            </div>
                            <div class="col-sm-2">
                                <input class="form-control" ng-required="user.Permissions.contains('EditBillToName') && !BillAddress.IsCustEditable" type="text" ng-model="currentOrder.BillLastName" placeholder="{{('Last' | r) + ' ' + ('Name' | r) | xlat}}"  />
                            </div>
                        </div>
                        <p ng-show="BillAddress.Street1"><small>{{BillAddress.Street1}}</small></p>
                        <p ng-show="BillAddress.Street2"><small>{{BillAddress.Street2}}</small></p>
                        <p ng-show="BillAddress.City || BillAddress.State || BillAddress.Zip"><small>{{BillAddress.City}}<span ng-if="ShipAddress.City && ShipAddress.State">, </span> {{BillAddress.State}} {{BillAddress.Zip}}</small></p>
                        <p ng-show="BillAddress.Phone"><small>{{BillAddress.Phone}}</small></p>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>