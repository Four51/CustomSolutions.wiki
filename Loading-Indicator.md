# Loading Indicator Enhancements

### When .container-view is contained
When the .container-view is modified to not be the full width of the page, the loading indicator bar will still load full-width, running outside of the main container. 

**Override partials/controls/loadingIndicator.html**

Replace ```<div class="container col-xs-12 app-loading-indicator-cell">``` with ```<div class="col-xs-12 app-loading-indicator-cell">``` removing the .container class

### Changing the default > loading >  colors

```app-loading-indicator-cell```