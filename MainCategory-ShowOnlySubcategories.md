### To show only subcategories of a main category and not products.

Update line 37 of partials/categoryView.html to below. 
```
<productlistview ng-show="!currentCategory.SubCategories.length"></productlistview>
```