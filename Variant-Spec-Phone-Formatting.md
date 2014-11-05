### Variant Spec Phone Formatting

Add to js/controllers/specFormCtrl.js within the  ``scope.save = function(hideErrorWindowAlert){}`` function.

#### For phone format 111.111.1111
```
if($scope.Variant.Specs.Phone1) {
	var num1 = $scope.Variant.Specs.Phone1.Value;
	if ($scope.Variant.Specs.Phone1.Value && $scope.Variant.Specs.Phone1.Value.indexOf(".") == -1) {
		$scope.Variant.Specs.Phone1.Value = num1.substring(0, 3) + "." + num1.substring(3, 6) + "." + num1.substring(6, 10);
	}
}
```

#### For phone format (111) 111-1111
```
if($scope.Variant.Specs.Phone) {
	var num = $scope.Variant.Specs.Phone.Value;
	if ($scope.Variant.Specs.Phone.Value && $scope.Variant.Specs.Phone.Value.indexOf("-") == -1) {
	$scope.Variant.Specs.Phone.Value = "(" + num.substring(0, 3) + ")" + " " + num.substring(3, 6) + "-" + num.substring(6, 10);
	}
}
```