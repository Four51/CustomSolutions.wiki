# If a user wants to only show products for a category, but not the subcategories in the Category View

### Override partials/categoryView.html

Remove or comment out the ```<categorylistview></categorylistview>``` directive in the last div. 

```
<div class="col-collapse" ng-class="{ 'col-md-8 col-md-offset-1': navStatus.visible }">

        <!--<categorylistview></categorylistview>-->

		<loadingindicator ng-show="productLoadingIndicator" title="{{'Please wait while we fetch all products' | r}}"/>

        <productlistview></productlistview>

    </div>
```