## Four51 List Carousel
The following will aid in the setup of the three-sixty view feature. Allows a product image to be displayed in a 360 degree fashion by utilizing images uploaded as static specs.

To get started, Add [threeSixtyView.js](https://github.com/JennyJJ/CustomSolutions/blob/master/threeSixtyView.js) as a directive file override to your index.html file.

### Product Configuration:
Static specs will have to be added to the respective product.  Under the static specs tab, choose a custom spec group and name the spec group "threesixty".
Then upload all the product images in the desired order as specs of type "file". (smaller images work better)
Then create a new Product Detail Template and include the following code within the "figure" tags: 
'''<threesixtyfield p="LineItem.Product"></threesixtyfield>'''