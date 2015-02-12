## Four51 Product Zoom Guide
This is a guide for anyone attempting to setup a product with zoom capabilites.

To get started, you'll first have to include [productZoom.js](https://github.com/JennyJJ/CustomSolutions/blob/master/productZoom.js) as a directive file override and reference it in the app's index.html file.

So the file override path would look like this: `js/directives/productzoom.js` and you would reference that path in the index: `<script src="js/directives/productzoom.js" data-group="source"></script>`

***
### Product Configuration

#####Static Product Setup
Static specs will have to be added to the respective product. Certain "default" specs, which are specified below, need to be included, or the plugin will not work.
If you are using the product zoom on a non-VBOSS product, the plugin uses the large image and thumbnail image for the product, so appropriate sized images should be used for best results.The static specs need to be created under a spec group called "ProductZoom".

The following properties are available. (Default values are provided, but they can be changed for customization purposes):

* tintClr : black (required)
* tintOpcty: .025 (required)
* fadeTm : 750 (required)
* autoCircle: autoCircle (_optional_)
* iZoom: iZoom (_optional_)

#####VBOSS Product Setup
You will need to do the following in addition to the normal setup if you are using product zoom with a VBOSS product.

Extra static specs containing an image for the thumbnail variations will be needed. For example if you are varying your images based on the color, then you would create a variable spec called "Variation" with a label of "color", and then give it the respective color options. Note, your static spec group name needs to be called "Variation", and the static spec names need to match the option values you set up in your variable spec. (in this example, Red, Blue, etc.)

Also, you will need to make sure that the images you upload within each variant are larger than the images you uploaded in your static specs.

### Additional Setup
User will have to create a new Product Detail Template and reference the directive within the `<figure>` tags using the following code. Also update the `<img>` tag to include the below `ng-show`: 
```
<productzoom lineitem="LineItem"></productzoom>
<img ng-show="LineItem.Product.Type=='VariableText' && LineItem.Variant" id="451_img_prod_lg" class="product-image-large img-responsive" ng-src="{{LineItem.Variant.PreviewUrl || LineItem.Variant.LargeImageUrl || LineItem.Product.LargeImageUrl}}" imageonload />
```
>**Note:** The current plugin code will only be officially "licensed" when using the domain "four51ordercloud.com". If using this on TEST/QA/STAGING, it will still work, but will show as an "unlicensed JetZoom Product". If a new domain needs to set up for this plugin, it can be done from Four51's Star Plugins Account.

***
### Image Recommendations 

### Images
#####Thumbnail
* minimum of 300w x 300h, cropped to top, no white space (1)
* All images should retain the same aspect ratio and height (2)
* Minimum of 72dpi

* If a product has multiple sides, use the cover image only for the thumbnail.
* Additional detail can be provided via the large image

#####Large
* minimum of 500w x 500h, cropped to top, no white space (1)
* Minimum of 72dpi

#####Large - Front/back images 
* crop left/right not top/bottom (the page will get too long) 
* use product zoom if necessary

#####Large - Multiple folds 
* crop left to right 
* use product zoom if necessary

#####Large - Product Zoom (replaces large image)
* For any large image with detail or multiple pages, product zoom should be considered
* minimum of 1000w, cropped to top, no white space
* Minimum of 72dpi

>**Notes**
* (1) white space can be added via css and shouldn't be added to the image for consistency. 
* (2) maintaining a consistent height and width for the thumbnail (i.e. category, product list views) is preferable to avoid additional css considerations. 
