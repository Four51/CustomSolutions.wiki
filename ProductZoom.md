## Four51 Carousel Guide
This is a guide for anyone attempting to setup a product with zoom capabilites.

To get started, you'll first have to include [productZoom.js](https://github.com/JennyJJ/CustomSolutions/blob/master/ProductZoom/productZoom.js) as a directive file override and reference it in the app's index.html file.

***
### Product Configuration

#####Static Product Setup
Static specs will have to be added to the respective product. Certain "default" specs, which are specified below, need to be included, or the plugin will not work.
If you are using the product zoom on a non-VBOSS product, the plugin uses the large image and thumbnail image for the product, so appropriate sized images should be used for best results.The static specs need to be created under a spec group called "ProductZoom".

The following properties are available. (Default values are provided, but they can be changed for customization purposes):

* tintClr : black (required)
* tintOpcty: .025 (required)
* fadeTm : 750 (required)
* autoCircle: autoCircle
* iZoom: iZoom

#####VBOSS Product Setup
You will need to do the following in addition to the normal setup if you are using product zoom with a VBOSS product.

Extra static specs containing an image for the thumbnail variations will be needed. For example if you are varying your images based on the color, then you would create a variable spec called "Variation" with a label of "color", and then give it the respective color options. Note, your static spec group name needs to be called "Variation", and the static spec names need to match the option values you set up in your variable spec. (in this example, Red, Blue, etc.)

Also, you will need to make sure that the images you set up within each variant are larger than the images you set in you static specs.

### Setting up your custom Carousel
For the sake of this tutorial, let's put the slider under the branding area, just above the catalog (at the top of `categoryView.html`. The very first element of your carousel will be an unordered list with the `rn-carousel` directive implemented as an attribute. We will cover the configurable options later.

```HTML
<!--top of categoryView.html-->
<ul rn-carousel>
   <!--empty-->
</ul>
```
####Implementing `customSlide`
The `customSlide` directive requires only one attribute to function properly. This is the `template-name` attribute. For the first slide, create a basic HTML template on the OrderCloud 2.0 tab under the file overrides section for the site you're working on.

The path for the file override must begin with `partials/SlideTemplates/`.  Name the template anything you like, as long as the HTML file extension follows suit. For example:

File override path:
`partials/SlideTemplates/customslideone.html`

File override (custom slide template) example:
```HTML
<h1>Custom Slide Test</h1>
<p>Subtext subtext subtext</p>
```
Now let's return to the `categoryView.html` and add our `customSlide` directive to the HTML.
```HTML
<!--top of categoryView.html-->
<ul rn-carousel>
   <custom-slide
        template-name="'customslideone'">
   </custom-slide>
</ul>
```
Notice we had to put two sets of quotes when setting the `template-name` attribute. The value for `template-name` should be the exact same as the name of the file you just added to the file overrides section under the OrderCloud 2.0 tab.

At this point, our custom slide template will be visible on the page! Go ahead and check to see if you can see the first slide of the carousel.

Given that we are creating a slider, add a few more file overrides for a second and third custom template while including a new `customSlide` element inside your carousel for each. Be sure to reference the correct `template-name`.

```HTML
<ul rn-carousel>
   <custom-slide
        template-name="'customslideone'">
   </custom-slide><custom-slide
        template-name="'customslidetwo'">
   </custom-slide><custom-slide
        template-name="'customslidethree'">
   </custom-slide>
</ul>
```
>**!Important!** If you put a line break in your html between `customSlides` there will be a slight offset in the display of the slides. In order to keep everything looking correct, follow the structure laid out above.

#### `rnCarousel` Options
The following are attributes that can be added to the unordered list that wraps the custom slides.
* `rn-carousel-control` - boolean true/false - Adds next and previous arrows to the carousel

* `rn-carousel-indicator` - boolean true/false - Adds dot navigation to the bottom of the slider

* `rn-carousel-auto-slide` - number - How long each slide should wait before proceeding to the next. If you leave this attribute off entirely, the slides will not autoslide.

* `rn-carousel-pause-on-hover` - boolean true/false - This will pause the carousel's autoslide functionality when the user hovers over the carousel.

**Example:** This carousel will have indicators and autoslide every 5 seconds:
```HTML
<ul rn-carousel rn-carousel-indicator="true" rn-carousel-auto-slide="5">
   <custom-slide
        template-name="'customslideone'">
   </custom-slide><custom-slide
        template-name="'customslidetwo'">
   </custom-slide><custom-slide
        template-name="'customslidethree'">
   </custom-slide>
</ul>
```
#### `customSlide` Options
The following are attributes that can be added (in addition to `template-name` to each instance of `<custom-slide></custom-slide>`.

* `bg-color` - Any valid CSS3 color value - This will give the slide a background color - _must be wrapped in quotes_

* `bg-img` - URL - This will give the slide a background image that covers the entire slide - _must be wrapped in quotes_

* `contain` - boolean true/false - This will limit the inner content of the slider to BootStrap 3.0s default container widths. The slide's background image and background color will remain fluid.


**Example:**
```HTML
<ul rn-carousel rn-carousel-indicator="true" rn-carousel-auto-slide="5">
   <custom-slide
        template-name="'customslideone'"
        bg-img="'https://www.imagesource.com/background.jpg'"
        contain="true">
   </custom-slide><custom-slide
        template-name="'customslidetwo'"
        bg-color="'blue'"
        contain="true">
   </custom-slide><custom-slide
        template-name="'customslidethree'">
   </custom-slide>
</ul>
```
>**Note:** It is possible to use both bg-img and bg-color at the same time; however, unless the bg-img is somewhat transparent, the bg-color will not be visible.

>**Note:** The third slide will remain the same as before.

