### Only show products and not subcategories in the Category View

#### Override partials/categoryList.html

Replace top div ng-show so that the category list only displays on the main /catalog view. 

```
<!--<div class="panel-category-list panel-collapse" ng-show="currentCategory.SubCategories.length">-->
<div class="panel-category-list panel-collapse" ng-show="isActive('catalog')">
```