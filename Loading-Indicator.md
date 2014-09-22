# Loading Indicator Enhancements

### When .container-view is contained
When the .container-view is modified to not be the full width of the page, the loading indicator bar will still load full-width, running outside of the main container. 

**Override partials/controls/loadingIndicator.html**

Replace ```<div class="container col-xs-12 app-loading-indicator-cell">``` with ```<div class="col-xs-12 app-loading-indicator-cell">``` removing the .container class

### Changing the default loading bar colors

```
.app-loading-indicator-cell {
    background-color: #e4f2f9;
    bottom: 0;
    left: 0;
    opacity: 0.75;
    padding: 10px 0;
    position: absolute;
    right: 0;
    text-align: center;
    top: 0;
    z-index: 1029;
}

.app-loading-indicator-cell i {
    **color: #0c2a3a;**
    font-size: 24px;
    left: 49%;
    margin-top: -15px;
    position: absolute;
    top: 49%;
}

.app-loading-indicator-cell p {
    background-color: #e4f2f9;
    bottom: 0;
    color: #154964;
    font-weight: 700;
    left: 0;
    position: absolute;
    right: 0;
    text-align: center;
}
```