In addition to having a guest user assigned for your application, you will need to make the following changes in the `cartCtrl.js` and `userEditCtrl.js` files. 

### js/controllers/cartCtrl.js
Code modification will check if the user is a tempCustomer and if so redirect to the admin view and not checkout (default). 

* Replace line 110 with the following snippet
```
//$location.path(isEditforApproval ? 'checkout/' + $routeParams.id : 'checkout');
 if($scope.user.Type == 'TempCustomer'){
    $location.path('admin');
}
else {
    $location.path(isEditforApproval ? 'checkout/' + $routeParams.id : 'checkout');
}
```

### js/controllers/userEditCtrl.js
Code modification will check if the user is a tempCustomer and has a current order. If there is a current order, the user will be redirected to checkout once they login or register. 

* Replace lines 1-2  with the following snippet to inject the Order Service into the controller
```
four51.app.controller('UserEditCtrl', ['$scope', '$location', '$sce', 'User', 'Order',
function ($scope, $location, $sce, User, Order) {
```

* Add right underneath line 47 (`$scope.user.TempUsername = u.Username;`) the following snippet for new registered user
```
if($scope.currentOrder){
    $location.path("/checkout");
}
else{
    $location.path("/catalog");
}
```

* Replace line 67 with the following snippet for previously registered logged in user
```
//$location.path("/catalog");
if($scope.currentOrder){
    $location.path("/checkout");
}
else{
    $location.path("/catalog");
}
```