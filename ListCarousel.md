## Four51 List Carousel
The following will aid in the setup of the list carousel feature. Allows for images to be displayed in a carousel format. This works well for displaying category or product list items (and is currently configured to do so).

To get started, Add [listCarousel.js](https://github.com/JennyJJ/CustomSolutions/blob/master/ListCarousel/listCarousel.js) as a directive file override, and the other two files in the "ListCarousel" folder ([78067e931a62195f14f7fb82873b3773.js](https://github.com/JennyJJ/CustomSolutions/blob/master/ListCarousel/78067e931a62195f14f7fb82873b3773.js) and [listCarouselCode.js](https://github.com/JennyJJ/CustomSolutions/blob/master/ListCarousel/listCarouselCode.js)) as overrides in the following path: lib/angular/plugins/
```
Example Implementation:
Add the following in place of <categorylistview></categorylistview>: <listcarousel></listcarousel>
```