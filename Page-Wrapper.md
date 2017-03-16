Setup > Page Wrapper Setup

### Site Title

The title you enter here will be added after the title of any pages associated with this page wrapper 

*(Page Title - Site Title)*

Blackbaud S-Tag to pull in name associated with Luminate instance? _e.g. The Ride to Conquer Cancer_ (This could probably get updated - tag is deprecated. Probably consult Erin @ Blackbaud on best one?) 

```[[S0:SITE_NAME]]```

### Additional HTML Tags for HEAD Element

This is our area for entering our own CSS/JS/anything else to the `<head>` i.e. Bootstrap, FontAwesome, conditional loading, etc. We've traditionally stored global tags in a PageBuilder for use across multiple sites. 

```
<convio:session name="51" param="to17_head_tags_v2"></convio:session> 
<script>
if (window.location.href.indexOf("TRR") != -1) {
	console.log('YOU\'RE ON THE REG FORM');
}
</script>
<!-- blackbaud conditional for mobile
[[?xxtruex::x[[S80:mobile]]x::mobile::]]
-->
```

### HTML Body

This is where you layout the HTML structure of your website. 

```
<!-- wrapper header -->
<convio:session name="51" param="to17_header_v2"></convio:session>
<!-- end wrapper header -->


<!-- wrapper content -->
<div id="page-wrapper">        

<convio:session name="63" param="2"></convio:session>	

</div>
<!-- end wrapper content -->


<!-- wrapper footer -->
<convio:session name="51" param="to17_footer_v2"></convio:session>        
<!-- end wrapper footer -->

<!-- js -->
<convio:session name="51" param="2017_scripts_v3"></convio:session>
<convio:session name="51" param="to17_tracking"></convio:session>
```




