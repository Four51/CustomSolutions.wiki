## Four51 addToCartPreview
The following will allow you to set up the addToCartPreview feature. This allows you to build up a list of variants for a respective product without leaving the product view, and then add them all to your cart at once.

 To get started, you'll first have to include [addToCartPreview.js](https://github.com/JennyJJ/CustomSolutions/blob/master/addToCartPreview.js) as a directive file override and reference it in the app's index.html file.

 The following will need to be added to the product detail template in place of the "AddToOrder" button:
 `<addtocartpreview lineitem="LineItem" errors="lineItemErrors" user="user"></addtocartpreview>`

***
