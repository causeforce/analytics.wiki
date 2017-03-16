# Create Survey

## Content > Surveys
RFI Forms render content from a survey created in Luminate. This survey must be published for this page to work successfully. The survey will provide a URL where you can view the rendered content. 

Scott Tower is your knowledgebase here.

# PageBuilder

## Get unique ID's

View the survey provided URL in a browser to get the following info.

The Constituent Info <`input>` are always the same _e.g. name="cons_first_name", name="cons_email"_

Inspect the `<select>` element for 'How did you hear about us?'. This will have a unique ID, name, and onchange: _e.g._ `id="1900_81548_2_85142" name="1900_81548_2_85142"`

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

<input type="submit" name="ACTION_SUBMIT_SURVEY_RESPONSE" id="ACTION_SUBMIT_SURVEY_RESPONSE" value="Request Info">
```

The `<option value="">` in the 'How did you hear about us?' must be the same as provided in the survey, otherwise the form will not send successfully.

_e.g. 'Community Event' not 'communityevent'_

### Hidden Inputs

These need to be included to capture the values in the database.

```
<input type="hidden" name="SURVEY_ID" id="SURVEY_ID" value="81486"/>
<input type="hidden" name="cons_info_component" id="cons_info_component" value="t">
<input type="hidden" name="1900_81486_3_84921" id="1900_81486_3_84921" value="Toronto"/>
<input type="hidden" name="1900_81486_4_84922" id="1900_81486_4_84922" value="1581"/>
```