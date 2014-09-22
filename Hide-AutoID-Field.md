### Hide the AutoID text when Checkout Behavior Permission 'Allow system-generated PO ID' is not selected

## Override partials/controls/orderDetails.html

1.  Modify the original code with the modified code below so that the Auto ID text area does not show when the checkbox for auto id doesn't show. 

#### Original
```
<span class="input-group-addon">
     {{('Auto' | r) + ' ' + ('ID' | r) | xlat}}
   </span>
``` 

#### Modified
 ```
<span ng-if="user.Permissions.contains('AllowAutoGenPOID')" class="input-group-addon">
      {{('Auto' | r) + ' ' + ('ID' | r) | xlat}}
    </span>
``` 


2. Modify the surrounding div so that when AllowAutoGenPOID is not selected the input field is 100% width.

**Original**

```<div class="input-group">``` 

**Modified**

 ```<div class="col-sm-12 input-group">```