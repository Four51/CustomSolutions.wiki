### Loading Indicator Enhancements

**Override partials/controls/loadingIndicator.html**

>**Note:** January 2015 - This has been added to the base repository and will be included in the next maintenance release. 

Replace ```<div class="container col-xs-12 app-loading-indicator-cell">``` with ```<div class="col-xs-12 app-loading-indicator-cell">``` removing the .container class

#### Changing the default loading bar colors
Add the following css definitions to the css/custom.css file and update your colors accordingly.
```
.app-loading-indicator-cell i {
    color: #0c2a3a;
}

.app-loading-indicator-cell p {
    background-color: #e4f2f9;
    color: #154964;
}
```

#### Changing the default loading cell background
Recommend either transparent or a light color as the cell covers the full view. 
```
.app-loading-indicator-cell {
    background-color: #e4f2f9;
}
```