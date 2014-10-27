### If a store has one default billing address for all orders

>**!Important!**  There must only be one billing address created for the buyer.

Create a File Override for ``js/directives/orderbilling.js``

Within the AddressList.billing function add the following code:

```
AddressList.billing(function(list) {
   $scope.billaddresses = list;
      if ($scope.isEditforApproval) {
         if (!AddressList.contains($scope.currentOrder.BillAddress))
            $scope.billaddresses.push($scope.currentOrder.BillAddress);
       }
       //add this line here to default billing address to shipping address
       $scope.currentOrder.BillAddressID = $scope.orderShipAddress.ID;
});
```