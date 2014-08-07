### Objective
Discourage users from _hotlinking_ to resources by educating them about the risks. Inline linking will compromise their storefront's SSL encryption chain and the user data that is entered, specifically credit card information. To mitigate these risks, resources should be added to the storefront using [Custom User Fields] (/Four51/SiteImplementation/wiki/Custom-User-Fields/), [Product Static Spec Fields] (/Four51/SiteImplementation/wiki/Product-Static-Spec-Fields/), and [Themes] (/Four51/SiteImplementation/wiki/Themes/).

### SSL

#### What is SSL?
SSL or _Secure Sockets Layer_ is the standard security technology for creating an encrypted link between a web server and a browser to ensure that all data passed between the server and browser remains private and secure. When a web site or application is encrypted with an SSL certificate, the content is served over an https (secured) rather than http connection. Millions of websites use SSL to protect their customer data and online transactions.

#### Why is SSL important?
SSL certificates are used to secure the transmission of data through web applications, keeping your customers personal and banking information secure. Any web application that processes credit card information is required to comply with <a target="_blank" href="https://www.pcisecuritystandards.org/">PCI (Personal Card Information) Data Security Standards</a>, which includes protecting cardholder data by _"encrypting transmissions of cardholder data and sensitive information across public networks"_.

A lock in the upper left of the browser url bar shows whether a website is encrypted (trusted). 

![SSL - Secure](/Four51/SiteImplementation/wiki/images/ssl-secure.jpg)

### What is _hotlinking_?
Inline linking, or _hotlinking_, is “the use of a linked object, often an image, from one site by a web page belonging to a second site”. In OrderCloud 2.0, hotlinking can result in your app having **Mixed Content** if the link is not secure, i.e. served over http and not https. 

### What is Mixed Content?
Mixed content is when plain text content (i.e http) is served over an https connection. Attackers may then use these resources to modify data during transit, such as images and script files, and therefore compromise the entire encryption chain. 

![SSL - Insecure](/Four51/SiteImplementation/wiki/images/ssl-insecure.jpg)

Mixed content, most importantly, can make a web application vulnerable to attacks such as cross-site scripting (XSS) and MITM (Man in the Middle) attacks, but also results in additional page load time, as the server has to contact the remote server to request the resource. 

#### Passive Mixed Content
`<img>` `<audio>` `<video>` `<object>`

#### Active Mixed Content
`<script>` `<link>` `<iframe>` `<object>`

#### Mixed Content Risks / Vulnerabilites
The use of inline linking can make a web page or application vulnerable to cross-site scripting (XSS) and MITM (Man in the Middle) attacks. Mixed content is <a target="_blank" 
href="https://community.qualys.com/blogs/securitylabs/2014/03/19/https-mixed-content-still-the-easiest-way-to-break-ssl">&quot;arguably the easiest way to completely mess up your web site encryption&quot;</a> or _SSL_.

#### Why does this matter?
Order Cloud 2.0 is a SPA (single page application) which means any time a page is hit that has an insecure (inline linked) resource, the transaction from that point forward is insecure and vulnerable to attack.

_"By default, mixed (active) content is blocked in Internet Explorer (version 10+), Mozilla Firefox (version 23+) and Google Chrome (version 21+). When mixed content is blocked, you may see a blank page or a message saying that "Only secure content is displayed"._  - 
<a target="_blank" href="//kb.iu.edu/d/bdny">//kb.iu.edu/d/bdny</a>

![Mixed Content Blocking](/Four51/SiteImplementation/wiki/images/blocked-mixed-content-errors.png) 