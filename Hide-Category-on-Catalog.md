Create a File Override for partials/categoryList.html 

Add ng-hide="{{c.Name === 'ExampleCategoryName'}}" to the following line:

```
<li class="col-lg-3 col-md-6 col-sm-6 col-xs-12" 
    ng-repeat="c in currentCategory.SubCategories" 
    ng-hide="{{c.Name === 'ExampleCategoryName'}}"
>
```

To hide multiple categories, simply repeat the instruction with || (double brackets) separating the category names.
```
<li class="col-lg-3 col-md-6 col-sm-6 col-xs-12" 
    ng-repeat="c in currentCategory.SubCategories" 
    ng-hide="{{c.Name === 'ExampleCategoryName'}}" || ng-hide="{{c.Name === 'ExampleCategoryName2'}}"
>