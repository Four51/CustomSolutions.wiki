### Hide the AutoID text when Checkout Behavior Permission 'Allow system-generated PO ID' is not selected

>**Note:** January 2015 - This has been added to the base repository and will be included in the next maintenance release. 

#### Override partials/controls/orderDetails.html

##### Don't show autoID text when checkbox isn't active
Replace  ```<span class="input-group-addon">``` with  ```<span ng-if="user.Permissions.contains('AllowAutoGenPOID')" class="input-group-addon">``` so that the Auto ID text area does not show when the checkbox for auto id doesn't show. 

##### Order ID input field width
Replace ```<div class="input-group">``` with   ```<div class="col-sm-12 input-group">``` so that when AllowAutoGenPOID is not selected the input field is 100% width.

