### Analytics 
A good practice in determining what **size and resolution of graphics you should provide for your OrderCloud 2.0 storefront** is by learning your audience, or _users_. Google or other analytic services can help to provide information about your users which can guide you in making the right decisions.

* What is the largest screen size of your users?

* What are the most common device formats your users are using to access your site?

* What percentage of users have a _retina_ or high resolution display? *

### Four51 Storefront Example
Since we have already learned that newer Apple devices have _retina_ aka high resolution displays, we can make some basic deductions by comparing Four51’s Storefront Analytics to the same period last year. **As we can see below, iPad and iPhone user bases alone have grown 1300-2000%.**

![Anayltics - Four51 Storefront](/Four51/SiteImplementation/wiki/images/ga-four51-storefront.jpg)

#### * Adding High Resolution Display Tracking in Google Analytics

Resolution tracking is not a default option in Google Analytics, but we can add it using a custom variable. The below code snippet is for example purpose only as it references the now obsolete ga.js method which has recently been replaced with the Google Universal Analytics method (analytics.js) that is utilized in 2.0. 

```
<!-- asynchronous syntax analytics javascript snippet (ga.js) !not angulartics! -->
<script type="text/javascript">
var pixelRatio = (window.devicePixelRatio >= 1.5) ? "retina" : "normal";
var _gaq = _gaq || [];
_gaq.push(['_setAccount', 'UA-xxxxxxxx-x']);
_gaq.push(['_setCustomVar', 1, 'Pixel Ratio', pixelRatio, 2 ]);
_gaq.push(['_trackPageview']);
(function() {
      var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
      ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
      var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
    })();
</script>
```
Source: http://www.creare.co.uk/track-retina-ga

#### Recommended add to Four51Ctrl.js
In <a target="_blank" href="https://support.google.com/analytics/answer/2790010?hl=en&ref_topic=6010376">Google Universal Analytics</a>, custom variables have been replaced with Custom Dimensions and Custom Metrics. 
![Anayltics - Custom Dimension](/Four51/SiteImplementation/wiki/images/ga-custom-dimension.JPG)
```
<!-- based on new Google Universal Analytics (analytics.js)  -->
var pixelRatio = (window.devicePixelRatio >= 1.5) ? "retina" : "normal";
ga('set', 'dimension1', pixelRatio);
```
Sources: 

https://developers.google.com/analytics/devguides/collection/analyticsjs/advanced
http://stackoverflow.com/questions/16440499/how-to-set-custom-variables-through-the-new-analytics-js-of-ga


