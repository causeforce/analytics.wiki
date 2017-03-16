The lists are currently provided in HTML format. We've been using jQuery `.load` method to load the list into a `div` and then manipulate it.

```
jQuery('div.load-list-here').load("../top_ten_lists/cfrca.top_ten_fundraisers.html", function() {

});
```

Often times there will be a JS loop to go through each list item to prepend, append, or remove text.

```
jQuery('.top-part-list-created dl dt a').each(function() {
        jQuery(this).parents('dt').prepend('<span class="badges"></span>');
        var name = jQuery(this).text();

        for (var z = 0; z < array.length; z++) {
            if (array[z] == name) {
                jQuery(this).parents('dt').find('span.badges').append('<span class="self-badge"><img src="http://www.conquercancer.ca/images/friendraiser_uploads/1042_lg_1022.1650033843.orig.png" alt=""></span>');
            }
        }
        for (var y = 0; y < dotArray.length; y++) {
            if (dotArray[y] == name) {
                jQuery(this).parents('dt').find('span.badges').append('<span class="dot-badge"></span>');
            } 
        }

    });

```

## Going Forward

Ideally the Leaderboards / Automated Lists should all be in the same format so the implementation across different Luminate instances can be streamlined. They are currently in HTML format; if the lists can be provided in XML, or even better, JSON, it will be easier for the Front & Back End Developers to manipulate the data.
