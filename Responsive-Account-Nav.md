# Better Responsive Account Navigation

The Account dropdown menu when on smaller viewports only shows the User Information button and pills. Use the following instructions to add responsive navigation for all children of account Nav.

```
- partials/Messages/favoriteOrderListView.html
- userView.html
- addressListView.html
- partials/Messages/messageListView.html
- partials/Messages/contactus.html or
- partials/contact.html **
```

In the above files, follow these steps.

1. Update the panel-heading div to have conditional titles for xs,sm and md,lg displays. This example is based on the Contact Us partial. 
```
<div class="panel-heading">
   <h3 class="panel-title panel-primary visible-xs visible-sm">{{(user.Type == 'TempCustomer' ? 'Create' : 'My') + ' ' + ('Account' | r)}}</h3>
    <h3 class="panel-title panel-primary visible-md visible-lg">{{('Contact' | r) + ' ' + ('Us' | r)}}</h3>
        </div>
```

2. Add ```<accountnavigation />``` under the panel-body div and above the alert paragraph. 
```
<div class="panel-body">
   <accountnavigation />
   <p class="alert alert-warning">You have no {{'Messages' | rl}} yet!</p>
</div>
```

Update ```partials/accountNav.html``` with the following code: 
```
<nav class="nav visible-sm visible-xs">
    <span class="btn-group">
		<button class="btn btn-default" ng-class="{'active': isActive('admin')}" redirect="/admin">{{'User Information' | r}}</button>
		<button class="btn btn-default" ng-show="user.Permissions.contains('CreateShipToAddress') || user.Permissions.contains('CreateBillToAddress')" ng-class="{'active': isActive('addresses')}" redirect="/addresses">{{'Addresses' | r}}</button>
        <button class="btn btn-default" ng-show="user.Permissions.contains('ViewMessaging')" ng-class="{'active': isActive('message')}" redirect="/message">{{'Messages' | r}}</button>
        <button class="btn btn-default" id="451qa_fave_link" ng-class="{'active': isActive('favoriteorders')}" redirect="/favoriteorders">{{'Favorites' | r}}</button>
        <button class="btn btn-default" ng-show="user.Permissions.contains('ViewContactUs')" ng-class="{'active': isActive('contact')}" redirect="/contact">{{'Contact Us' | r}}</button>
        <button ng-if="AppConst.debug" href="#" class="btn btn-default" ng-click="Clear()">Clear Cache</button>
        <button class="btn btn-danger pull-right 451_btn_logout" ng-click="Logout()" ng-if="user.Type=='Customer'"><i class="fa fa-power-off"></i> {{'Log Out' | r}}</button>
    </span>
</nav>
```

### Contact Us
When implementing this solution, keep in mind that using the Partials/Messages/contactus.html partial results in the Contact Us button not showing as active when you are on the page. 