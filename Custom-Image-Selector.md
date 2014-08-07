The _**Custom Image Selector**_ directive can be used in Product Spec Forms and Variable Text Spec Forms.  

It takes two values - 

1. the **_customfield_**

2. the **_static spec group_** that relates to the values in the customfield's dropdown ... called **_imagespecgroup_**

You need to have as many images in the static spec group as you do dropdown values for the spec you are enhancing. The names for the static file specs need to match the value they are meant for exactly.

All of the styling and the templates are within the <a target="_blank" href="/Four51/SiteImplementation/blob/master/Custom%20Solutions/customimageselector.js">
customimageselector.js</a> file.

//USE IN A REPEAT:
//A is the name of the spec you are replacing.
//B is the name of the static spec group where your images are stored.
//IMPORTANT: A and B should be named the same.
//IMPORTANT: The spec names of B should reflect the drop down values for A.
//
//<div ng-repeat="s in LineItem.Specs">
//  <customimageselector
//      customfield="s"
//      imagespecgroup="LineItem.Product.StaticSpecGroups.B"
//      ng-if="s.ControlType == 'Selection' && s.Name == 'A'">
//  </customimageselector>
//
//NOTE: You will have to exclude this spec in the <customselectionfield> directive with an ng-if="s.Name != 'A'" or else it will show up twice.

```
//DIRECTLY REFERENCING SPECS IN A SPEC FORM:
//A is the name of the spec you are replacing.
//B is the name of the static spec group where your images are stored.
//IMPORTANT: A and B should be named the same.
//IMPORTANT: The spec names of B should reflect the drop down values for A.
//
//<div ng-repeat="s in LineItem.Specs">
//  <customimageselector
//      customfield="LineItem.Specs.A"
//      imagespecgroup="LineItem.Product.StaticSpecGroups.B || Product.StaticSpecGroups.B"
//      ng-if="s.ControlType == 'Selection'">
//  </customimageselector>
```