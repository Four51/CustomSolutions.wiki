### To show only subcategories of a main category and not products.

**In partials/categoryView.html**

Add the ng-show to the productlistview directive on line 37. 
```
<productlistview ng-show="!currentCategory.SubCategories.length"></productlistview>
```