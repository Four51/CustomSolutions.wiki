### Add below code right before ending </head> tag including the comment tags (IMPORTANT!)
```
<!--[if IE]>
<div style="position:absolute; top:0; left:0; right:0; bottom:0; background-position:center center; background-size:cover; background-repeat:no-repeat;">
</div>
<div style="margin:50px auto 0; max-width:600px; text-align: center; padding:20px; border:3px solid #bdd54a;font-family: Arial, Helvetica, sans-serif;">
<img ng-src="//www.four51.com/Images/Company/f027dfd12d9547a4a5528a7bfff94f5f.jpg" style="width:100%; height:auto;"src="https://www.four51.com/Images/Company/f027dfd12d9547a4a5528a7bfff94f5f.jpg">
    <h1 style="color:#bdd54a; padding:20px;">This page requires a newer version of Internet Explorer.</h1>
    <p style="color:#000; font-size:16px;">We recommend that you update your browser to the latest version.<br/>
       <a style="color:#f58220; font-size:16px;" target="_blank" href="http://windows.microsoft.com/en-
       us/internet-explorer/download-ie">
       Click here to find your upgrade link <i class="fa fa-external-link-square"></i>
       </a>
   </p>
   <p style="color:#000;">
      <small>
         <em>*Site works best with most recent versions of <a style="color:#014688;" target="_blank" 
         href="//windows.microsoft.com/en-us/internet-explorer/download-ie">Internet Explorer</a>, 
         <a style="color:#014688;" target="_blank" href="//www.mozilla.org/en-US/firefox/new/"       
         target="_blank">FireFox</a> and 
         <a style="color:#014688;"href="//www.google.com/chrome/browser/" target="_blank">Chrome</a>
         </em>
     </small>
   </p>
</div>
<![endif]-->
```

### Wrap everything within body tag with below code to avoid IE errors tag including the comment tags (IMPORTANT!)
```
<body>
<!--[if !IE]> -->
<section> 
</section>
<scripts />
<!-- <![endif]-->
</body>
```