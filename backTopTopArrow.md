#### Add a partial for the directive as js/directives/backtotop.js

``` 
four51.app.directive("backToTop", ["$window", function ($window) {
    return {
        restrict: 'E',
        transclude: true,
        template: '<a href class="back-to-top"><style>' +
            '.back-to-top {' +
            ' position: fixed;' +
            ' opacity: 0;' +
            '}' +
            '.back-to-top.active {' +
            ' opacity: 1;' +
            '}' +
            '</style>' +
            '<div ng-transclude /></a',
        replace: true,
        link: function (scope, element, attrs) {
            var offset = parseInt(attrs.offset) || 220;
            var duration = parseInt(attrs.duration) || 100;
            var window = angular.element($window);
            window.scroll(function () {
                element.toggleClass("active", window.scrollTop() > offset);
            });

            element.click(function (event) {
                event.preventDefault();
                angular.element("html, body").animate({ scrollTop: 0 }, duration);
                return false;
            });
        }
    };
}]);
``` 

#### Add the script to index.html
```
<script src="js/directives/backtotop.js" data-group="source"></script>
```
#### Add the directive html to index.html under bottom .wrapper `<div>` and before the scripts
``` 
<div>
	<back-to-top duration="500" title="Back To Top" offset="400">
		<span class="fa fa-chevron-circle-up"></span>
	</back-to-top>
</div>
``` 

#### Add css to css/custom.css updating the background-color and color to your preference. 
``` 
a.back-to-top {
    bottom: 2em;
    right: 0px;
    background-color: #FFF;
	color: #DD5900;
    font-size: 30px;
    padding: 0.5em;
    cursor: pointer;
    -moz-transition: all 200ms ease-in-out;
    -o-transition: all 200ms ease-in-out;
    -webkit-transition: all 200ms ease-in-out;
    transition: all 200ms ease-in-out;
}
a.back-to-top:hover {
     background-color: #DD5900;
	 color: #FFF;
 }
```