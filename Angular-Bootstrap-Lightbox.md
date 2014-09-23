#### Add File Override for js/angular/bootstrapLightbox.js

#### Add the script to the index.html file 
```
<script src="lib/angular/bootstrapLightbox.js" data-group="cdn"></script>
```

#### Add the dependency injection to js/app.js
```
'use strict';

var four51 = {};
four51.app = angular.module('451order', ['ngResource', 'ngRoute', 'ngAnimate', 'ngSanitize', 'ngCookies', 'ngTouch', 'ui.validate', 'ui.mask', 'headroom', 'ui.bootstrap', 'angulartics', 'angulartics.google.analytics', 'bootstrapLightbox']);
```