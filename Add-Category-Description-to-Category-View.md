### Add the Category Description to the Category View 

1. Add File Override for partials/categoryView.html
2. Add below code above top ``<section>`` tag
```
<section ng-show="currentCategory.Description" ng-hide="!currentCategory.Description">
   <div ng-bind-html="currentCategory.Description">
      {{currentCategory.Description}}
   </div>
</section>
```