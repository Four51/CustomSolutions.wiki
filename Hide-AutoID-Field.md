### Hide the AutoID text when Checkout Behavior Permission 'Allow system-generated PO ID' is not selected

Override partials/controls/orderDetails.html

1.  ```<span class="input-group-addon">{{('Auto' | r) + ' ' + ('ID' | r) | xlat}}</span>``` should be 
 ```<span ng-if="user.Permissions.contains('AllowAutoGenPOID')" class="input-group-addon">{{('Auto' | r) + ' ' + ('ID' | r) | xlat}}</span>``` so that the Auto ID text area does not show when the checkbox for auto id doesn't show
	
2. ```<div class="input-group">``` needs to be ```<div class="col-sm-12 input-group">``` so that when AllowAutoGenPOID is not selected the input field is 100% width.