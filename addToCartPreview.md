## Four51 addToCartPreview
The following will allow you to set up the addToCartPreview feature

 To get started, you'll first have to include [addToCartPreview.js](https://github.com/JennyJJ/CustomSolutions/blob/master/addToCartPreview.js) as a directive file override and reference it in the app's index.html file.

 The following will need to be added to the product detail template in place of the "AddToOrder" button
 <addtocartpreview lineitem="LineItem" errors="lineItemErrors" user="user"></addtocartpreview>

***
