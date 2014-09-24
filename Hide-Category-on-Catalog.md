Create a File Override for partials/categoryList.html 

Add ng-hide="{{c.Name === 'All'}}" to the following line (where 'All' equals the Category Name you wish to hide). 

```
<li class="col-lg-3 col-md-6 col-sm-6 col-xs-12" 
    ng-repeat="c in currentCategory.SubCategories" 
    ng-hide="{{c.Name === 'All'}}"
>
```

To hide multiple categories, simply repeat the instruction with || (double brackets) seperating the category names.
```
<li class="col-lg-3 col-md-6 col-sm-6 col-xs-12" 
    ng-repeat="c in currentCategory.SubCategories" 
    ng-hide="{{c.Name === 'All'}}" || ng-hide="{{c.Name === 'ExampleCategory'}}"
>