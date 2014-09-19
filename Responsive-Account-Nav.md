### Better Responsive Account Navigation

The Account dropdown menu when on smaller viewports only shows the User Information button and pills. Use the following instructions to add responsive navigation for all children of account Nav.

```
- partials/Messages/favoriteOrderListView.html
- userView.html
- addressListView.html
- partials/Messages/messageListView.html
- partials/Messages/contactus.html 
_or _
- partials/contact.html **
```

In the above files, add ```<accountnavigation />``` under the panel-body div and above the alert paragraph. 
```
<div class="panel-body">
   <accountnavigation />
   <p class="alert alert-warning">You have no {{'Messages' | rl}} yet!</p>
</div>
```

