# Create Survey

## Content > Surveys
RFI Forms render content from a survey created in Luminate. This survey must be published for this page to work successfully. The survey will provide a URL where you can view the rendered content.

## Get unique ID's

View the survey URL in a browser and inspect the `<select>` element for 'How did you hear about us?'. This will have a unique ID e.g. `id="1900_81548_2_85142" name="1900_81548_2_85142"`

## HTML

```
<!-- first name-->
<input class="form-control" type="text" name="cons_first_name" id="cons_first_name" placeholder="First Name" size="21" maxlength="50">
<!-- last name -->
<input class="form-control" type="text" name="cons_last_name" id="cons_last_name" placeholder="Last Name" size="22" maxlength="50">
<!-- email-->
<input class="form-control" type="text" name="cons_email" id="cons_email" placeholder="Email" size="45" maxlength="255">
<!-- phone -->
<input class="form-control" type="text" name="cons_phone" id="cons_phone" value="" placeholder="Phone" size="15" maxlength="50">
<!-- how did you hear about us? -->
<select class="form-control" name="1900_81486_2_84920" id="1900_81486_2_84920" onchange="choiceSelected('1900_81486_2_84920', this.selectedIndex);">
<option selected disabled>Please select response</option>
<option value="value1">value1</option>
</select>
```