### Output a selection field as buttons _(Variant Specs)_
```
<div class="row"> 
	<div class="col-xs-12 col-sm-12 col-md-12 col-lg-12">
		<div class="btn btn-default btn-block"
			 ng-repeat="option in Variant.Specs.v.Options"
			 ng-click="Variant.Specs.v.Value = option.Value"
			 ng-class="{'active':option.Value == Variant.Specs.v.Value}">
			{{option.Value}}
		</div>
	</div>
</div>
```
_v = Variant Specs Value_