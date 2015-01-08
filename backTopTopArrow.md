#### add to index.html under bottom .wrapper `<div>`
``` 
<div>
	<back-to-top duration="500" title="Back To Top" offset="400">
		<span class="fa fa-chevron-circle-up"></span>
	</back-to-top>
</div>
``` 

#### add to custom.css
``` 
a.back-to-top {
    bottom: 2em;
    right: 0px;
    background-color: #FFF;
	color: #DD5900;
    font-size: 30px;
    padding: 0.5em;
    cursor: pointer;
    -moz-transition: all 200ms ease-in-out;
    -o-transition: all 200ms ease-in-out;
    -webkit-transition: all 200ms ease-in-out;
    transition: all 200ms ease-in-out;
}
a.back-to-top:hover {
     background-color: #DD5900;
	 color: #FFF;
 }
```