Images that will be used throughout the Order Cloud 2.0 application can be added and referenced via Custom User Fields.
```
angular.forEach($scope.user.CustomFields, function(field) {
   if (field.Name == 'Foo') {
   $scope.Bar = field.Value;
   }
});
```
