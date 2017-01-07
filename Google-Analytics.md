* _A note about the Google Analytics Javascript_

All GA script _must be_ modified to include cross-domain tracking. Registration & Donation take users to Blackbaud's secure domain of `secure2.convio.net`.
```
ga('create', 'TRACKING_ID', 'auto', {'allowLinker': true});
ga('require', 'linker');
ga('linker:autoLink', ['secure2.convio.net']);
```
[https://support.google.com/analytics/answer/1034342?hl=en](Cross Domain Tracking)

---

* [Goals / Funnels](#goals-/-funnels)
* [2017](#2017)

# Goals / Funnels

* _Taken from [https://community.blackbaud.com/forums/viewtopic/135/27381?post_id=100371](Luminate Forum)_

In your goal details, make the destination a regex rule of `.*pg=rthanks.*` and you're good to go.

The dot means "match any character", the asterisk means "match 0 or more of previous character", and the text is what's unique to the page you're tracking. So, If you want to add a funnel in GA, just use the same format and swap out the rthanks for whatever's in the URLS leading up to the thank you page (set it to not required, since some users will probably skip steps in the process). In our case, we've got:
```
.*pg=ptype.*
.*pg=reg.*
.*pg=waiver.*
.*pg=regsummary.*
.*pg=paymentForm.*
```
As for donations, you want `.*donation=completed.*` for the goal page. funnel will probably be something like:
```
.*pg=pfind.*
.*donation=form1.*
```
---
# 2017
* [Toronto](#toronto-2017)
* [Vancouver](#vancouver-2017)
* [Montreal](#montreal-2017)
* [Alberta](#alberta-2017)

---

# Toronto 2017
### Tracking ID: UA-89878215-2
* with cross-domain tracking
* added to `<head>` in Luminate Online wrapper

```javascript
<!-- MG's Google Analytics to17.conquercancer.ca -->
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-89878215-2', 'auto', {'allowLinker': true});
  ga('require', 'linker');
  ga('linker:autoLink', ['secure2.convio.net'] );
  ga('send', 'pageview');
</script>
<!-- end MG's GA -->
```

# Vancouver 2017
### Tracking ID: UA-89878215-3
* with cross-domain tracking
* added to `<head>` in Luminate Online wrapper

```javascript
<!-- MG's Google Analytics va17.conquerancer.ca -->
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-89878215-3', 'auto', {'allowLinker': true});
  ga('require', 'linker');
  ga('linker:autoLink', ['secure2.convio.net'] );
  ga('send', 'pageview');
</script>
<!-- end GA -->
```


# Montreal 2017
### Tracking ID: UA-89878215-5
* with cross-domain tracking
* added to `<head>` in Luminate Online wrapper

```javascript
<!-- MG's Google Analytics mo17.conquercancer.ca -->
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-89878215-5', 'auto', {'allowLinker': true});
  ga('require', 'linker');
  ga('linker:autoLink', ['secure2.convio.net']);
  ga('send', 'pageview');
</script>
<!-- end GA -->
```

# Alberta 2017
### Tracking ID: UA-89878215-4
* with cross-domain tracking
* added to `<head>` in Luminate Online wrapper

```javascript
<!-- MG's Google Analytics ab17.conquercancer.ca -->
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-89878215-4', 'auto', {'allowLinker': true});
  ga('require', 'linker');
  ga('linker:autoLink', ['secure2.convio.net']);
  ga('send', 'pageview');
</script>
<!-- end GA -->
```