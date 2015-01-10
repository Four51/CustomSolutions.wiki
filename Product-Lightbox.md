The Product Lightbox requires additions of and to the following files.
Code samples are also located at: [CustomSolutions/bootstrapLightbox](//github.com/Four51/CustomSolutions/tree/master/bootstrapLightbox)

```
- bootstrapLightbox.js
- index.html
- app.js
- productCtrl.js
- productDisplayService.js
- custom.css
- productDetailTemplate.html
```

#### Code Setup

In the above files, follow these steps.

* **Add a file override for the Bootstrap Lightbox plugin file [CustomSolutions/bootstrapLightbox/bootstrapLightbox.js](//github.com/Four51/CustomSolutions/blob/master/bootstrapLightbox/bootstrapLightbox.js)**
`lib/angular/plugins/bootstrapLightbox.js`

* **Add the plugin script reference to index.html**
`<script src="lib/angular/plugins/bootstrapLightbox.js" data-group="cdn"></script>`

* **Add the plugin dependency to js/app.js**
```
'use strict';

var four51 = {};
four51.app = angular.module('451order', ['ngResource', 'ngRoute', 'ngAnimate', 'ngSanitize', 'ngCookies', 'ngTouch', 'ui.validate', 'ui.mask', 'headroom', 'ui.bootstrap',
    'angulartics', 'angulartics.google.analytics', 'ngAutocomplete', 'bootstrapLightbox']);
```

>**Note:** Failure to complete the above three steps prior to the below steps may result in the site not loading properly. 

* **Inject the dependency into js/controllers/productCtrl.js**

(lines 1-2)
```
four51.app.controller('ProductCtrl', ['$scope', '$routeParams', '$route', '$location', '$451', 'Product', 'ProductDisplayService', 'Order', 'Variant', 'User', 'Lightbox',
    function ($scope, $routeParams, $route, $location, $451, Product, ProductDisplayService, Order, Variant, User, Lightbox) {
```

* **Add the following functions to js/controllers/productCtrl.js**

(lines 43-54)
```
/*bootstrap lightbox*/
$scope.$watch('LineItem.Specs.Color.Value', function(n,o){
    if ( n!= o) {
        ProductDisplayService.setProductViewScope($scope);
        Lightbox.setImages($scope.LineItem.images);
    }
});

$scope.openLightboxModal = function (index) {
    Lightbox.openModal($scope.LineItem.images, index);
};
/*bootstrap lightbox*/
```

* **Add the following functions to js/services/productDisplayService.js**

(lines 111-160)
```
 /*bootstrap lightbox*/
if (scope.LineItem.Product.StaticSpecGroups) {

    if (scope.LineItem.Product.StaticSpecGroups.GalleryImages) {

        scope.LineItem.images = [];
        var count = 1;

        angular.forEach (scope.LineItem.Product.StaticSpecGroups.GalleryImages.Specs, function(spec) {
            var image = {};
            image.url = spec.FileURL;
            image.thumbUrl = scope.LineItem.Product.StaticSpecGroups.GalleryThumbs.Specs[count].FileURL;
            image.Number = count;
            scope.LineItem.images.push(image);
            count++;
        });
    }
}

if (scope.LineItem.Specs && scope.LineItem.Product.StaticSpecGroups) {

    if (scope.LineItem.Specs.Color) {

        scope.LineItem.images = [];
        var count = 1;

        var color = scope.LineItem.Specs.Color.Value;
        var colorLarge = color + 'Large';
        var colorSmall = color + 'Small';

        if (scope.LineItem.Product.StaticSpecGroups[colorLarge]) {

            angular.forEach (scope.LineItem.Product.StaticSpecGroups[colorLarge].Specs, function(spec) {
                var image = {};
                image.url = spec.FileURL;
                image.thumbUrl = scope.LineItem.Product.StaticSpecGroups[colorSmall].Specs[count].FileURL;
                image.Number = count;
                scope.LineItem.images.push(image);
                count++;
            });
        }

        scope.imageLoaded = true;
    }
}

//console.dir(scope.LineItem.images);
//trigger the click for the first image (gives the large image)
scope.index = 0;
/*bootstrap lightbox*/
```

* **Update the css/custom.css file override with the lightbox css [CustomSolutions/bootstrapLightbox/custom.css](//github.com/Four51/CustomSolutions/blob/master/bootstrapLightbox/custom.css)**

#### Product Setup

