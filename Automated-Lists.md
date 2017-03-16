The lists are currently provided in HTML format. We've been using jQuery to load the list into a `div` and then manipulate it.

```
jQuery('div.load-list-here').load("../top_ten_lists/cfrca.top_ten_fundraisers.html", function() {

     jQuery('div.load-list-here li .team-name').attr('data-toggle', 'tooltip').attr('data-placement',       'top').attr('title', 'Team Name.');

});
```