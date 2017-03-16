**A few notes:**

1. You cannot edit a currently published Page Wrapper. The best practice is to copy the current wrapper, edit the new one, and publish that. This also means you cannot even preview any settings of a currently published Page Wrapper.

2. I've named versions of Page Wrappers based on what I add, just like Github.

3. I believe you can only set the Security Category of a Page Wrapper during it's creation. You can change if it is the default of that Security Category after creation.



## Setup > Page Wrapper Setup

_e.g. TO17 Wrapper_ > Manage Versions

### Site Title

The title you enter here will be added after the title of any pages associated with this page wrapper 

*(Page Title - Site Title)*

Blackbaud S-Tag to pull in name associated with Luminate instance? _e.g. The Ride to Conquer Cancer_ (This could probably get updated - tag is deprecated. Probably consult Erin @ Blackbaud on best one?) 

```[[S0:SITE_NAME]]```

### Additional HTML Tags for HEAD Element

This is our area for entering our own CSS/JS/anything else to the `<head>` _i.e. Bootstrap, FontAwesome, conditional loading, etc_. We've traditionally stored global tags in a PageBuilder for use across multiple sites. 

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
<convio:session name="51" param="to17_footer"></convio:session>        
<!-- end wrapper footer -->

<!-- js -->
<convio:session name="51" param="2017_scripts_v3"></convio:session>
<convio:session name="51" param="to17_tracking"></convio:session>
```

This starts every page with a `header`, followed by a `div#page-wrapper` containing the Blackbaud rendered content _e.g. PageBuilder, Registration, Donation, Participant Center, etc._

_(Oddly, this is the 'placeholder' tag, though that's what is used to render content)_

```<convio:session name="63" param="2"></convio:session>```

### Printable Version

I believe this is a Blackbaud default here - probably not needed.

```
<table width="650" align="center" class=AINoBorder border="0" cellspacing="0" cellpadding="0" style="border-collapse: collapse">
	<tr valign="top">
		<td>
		</td>
	</tr>
	<tr valign="top">
		<td width="100%">
			[[S63:2]]
		</td>
	</tr>
	<tr valign="top">
		<td>
		</td>
	</tr>
</table>
```

### Preview Page Wrapper

Unfortunately, I've found this unreliable.



