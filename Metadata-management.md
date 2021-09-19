# Content
* [Health Areas](#health-areas)
  - [Action: Update an existing Health Area](#action-update-an-existing-health-area)
  - [Action: Add a new Health Area](#action-add-a-new-health-area)
  - [Action: Remove a Health Area](#action-remove-a-health-area)
* [RDQA Indicators](#rdqa-indicators)
  - [Action: Update an existing Indicator](#action-update-an-existing-indicator)
  - [Action: Add a new Indicator](#action-add-a-new-indicator)
  - [Action: Remove an Indicator](#action-remove-an-indicator)
* [RDQA Indicators - Form Logic](#rdqa-indicators---form-logic)
    - [Hide/Show Indicators according to health area](#hideshow-indicators-according-to-health-area)
      - [Update rules names](#to-update-rule-names)
      - [Create new rule](#to-create-a-new-rule)
* [Donors](#donors)
   - [Action: Update an existing Donor](#action-update-an-existing-donor) 
   - [Action: Add a new Donor](#action-add-a-new-donor) 
   - [Action: Remove a Donor](#action-remove-a-donor) 
* [Projects](#projects)
   - [Action: Update an existing Project](#action-update-an-existing-project) 
   - [Action: Add a new Project](#action-add-a-new-project) 
   - [Action: Remove a Project](#action-remove-a-project) 
* [Remove Donor AND/OR Project fields from the form](#remove-donor-andor-project-fields-from-the-form)

> I strongly recommend indicating the steps within this guide in the order they appear in DHIS2. They do not see "Option set" when looking for it, they must click "Other" to see it. Thus, I recommend going through every single section to change the sentence "Open `Option set` menu (in `Other` section)" for "Go to `Other` section and select from the left side of the screen the `Option set` menu". 

> The first steps for "new Option set" barely makes any sense unless you modify the Indicator Option set. Either, the screenshot is wrong for the option set group OR the instructions needs to be re-structured, however, it is hard to tell as a result of having some issues while attempting to add a new option set. 

# Metadata Management

This guide will help you to edit, create or remove health areas, donors, projects and indicators. All of these are configured as `option sets` objects, thus it is necessary to have an user with access to edit, update and delete this type of object.

> The following images are from servers 2.35 and above

## Health Areas
For all the actions below follow the next steps to open the correct option set.

1. Open Maintenance app.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Maintenance%20App.png"/>
</span>

2. Open `Option set` menu (in `Other` section).
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Option%20set%20menu.png"/>
</span>

3. Search for `RDQA - Health Areas`.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Health%20Area.png"/>
</span>

[Back to top](#content)
### Action: Update an existing Health Area

1. In the `Options` section select the health area you want to update.

2. Change the `Name`, `Color` or `Icon` parameter according to your needs.

3. Save changes.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/HA%20-%20Update%20Health%20Area.png"/>
</span>

[Back to top](#content)
### Action: Add a new Health Area

1. In the `Options` section click on `ADD OPTION` button.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/HA%20-%20Add%20option.png"/>
</span>

2. Add the name of the health area.

3. Add the code. We recommend to use letters or letters and numbers.

4. OPTIONAL - Select a color and Icon.

5. Save new option.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/HA%20-%20Save%20new%20option.png"/>
</span>


> For each health area it is necessary to create an `option group` which will contain all the indicators related to the health area created.

1. Open `Option group` object.

2. Click on the  "+" button.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/HA%20-%20Option%20group.png"/>
</span> 

3. Add a name and short name.

4. Select `RDQA - Indicators` in the option set parameter.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/HA%20-%20Add%20group.png"/>
</span> 

5. Select all the new indicators that are related to the health area.

6. Save the option group.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/HA%20-%20Add%20options%20to%20group.png"/>
</span> 

[Back to top](#content)

### Action: Remove a Health Area

1. Click on the 3 dot menu in the health area you want to remove.

2. Select `Delete` option.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/HA%20-%20Delete.png"/>
</span> 

[Back to top](#content)
## RDQA Indicators

For all the actions below follow the next steps to open the correct option set.

1. Open Maintenance app.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Maintenance%20App.png"/>
</span>

2. Open `Option set` menu (in `Other` section).
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Option%20set%20menu.png"/>
</span>

3. Search for `RDQA - Indicators`.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator.png"/>
</span>

[Back to top](#content)
### Action: Update an existing Indicator

1. In the `Options` section select the indicator you want to update.

2. Change the `Name`, `Color` or `Icon` parameter according to your needs.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20Update.png"/>
</span>

[Back to top](#content)

### Action: Add a new Indicator

1. In the `Options` section click on `ADD OPTION` button.

2. Add the name of the health area.

3. Add the code. We recommend to use letters or letters and numbers.

4. OPTIONAL - Select a color and Icon.

5. Save new option.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20Add%20new.png"/>
</span>

> We recommend to create an "other" indicator if there is a new health area. This will prevent blocking the data entry in case the user can't find the indicator to assess.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20Add%20new%20-%20other.png"/>
</span>

6. Exit the option set and open `Option group` object.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20Option%20Group.png"/>
</span>


7. Select the health area group that the indicator belongs to.

8. Add the new indicator to the list and save changes.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20Add%20options%20to%20group.png"/>
</span>

[Back to top](#content)
### Action: Remove an Indicator

1. Open Maintenance app.

2. Open `Option Group` object.

3. Select the health area group that the indicator belongs to.

4. Remove the indicator from the list and save changes.

> These steps don't remove the indicator from the option set but will remove it from the form. This will prevent the user from selecting the wrong indicator.

[Back to top](#content)
## RDQA Indicators - Form Logic

For all the actions below follow the next steps to open the correct program rules.

1. Open Maintenance app.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Maintenance%20App.png"/>
</span>

2. Select `Program` Menu and open `Program rule` section.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20program%20rule.png"/>
</span>

3. Filter the rules by `RDQA Program`.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20Filter%20rules.png"/>
</span>

[Back to top](#content)
### Hide/Show Indicators according to health area

> These rules manage the logic of hiding and showing the list of RDQA indicators in the data verification stage according to the health area selected in the registration form.

[Back to top](#content)
#### To update rules names:

1. Select any rule from PR34 to PR41.

2. Change the name of the rule.

[Back to top](#content)
#### To create a new rule:

> Follow these steps if you added a new health area to the option set.

1. Click on the 3 dot menu of any rule from PR34 to PR 41 and select `clone`.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20clone%20rule.png"/>
</span>

2. Change the name of the rule.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20change%20name.png"/>
</span>

3. In the rule expression change the code in single quote to the one from the new health area (see the code in the option).
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20change%20expression.png"/>
</span>

4. In the rule action, click on the current `show option group action` and change the group to the new one (which is the one according to the health area).

5. Click on commit and then save the program rule.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Indicator%20-%20change%20action.png"/>
</span>

[Back to top](#content)
## Donors

For all the actions below follow the next steps to open the correct option set.

1. Open Maintenance app.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Maintenance%20App.png"/>
</span>

2. Open `Option set` menu (in `Other` section).
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Option%20set%20menu.png"/>
</span>

3. Search for `RDQA - Donor List`.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Donor.png"/>
</span>

[Back to top](#content)
### Action: Update an existing Donor.

1. In the `Options` section select the donor you want to update.

2. Change the `Name`, `Color` or `Icon` parameter according to your needs.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Donor%20-%20update.png"/>
</span>

[Back to top](#content)
### Action: Add a new Donor

1. In the `Options` section click on `ADD OPTION` button.

2. Add the name of the donor.

3. Add the code. We recommend to use letters or letters and numbers.

4. OPTIONAL - Select a color and Icon.

5. Save new option.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Donor%20-%20Add%20new.png"/>
</span>

[Back to top](#content)
### Action: Remove a Donor

1. Click on the 3 dot menu in the donor you want to remove.

2. Select `Delete` option.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Donor%20-%20Delete.png"/>
</span>

[Back to top](#content)
## Projects

For all the actions below follow the next steps to open the correct option set.

1. Open Maintenance app.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Maintenance%20App.png"/>
</span>

2. Open `Option set` menu (in `Other` section).
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Option%20set%20menu.png"/>
</span>

3. Search for `RDQA - Project List`.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Project.png"/>
</span>

[Back to top](#content)
### Action: Update an existing Project

1. In the `Options` section select the project you want to update.

2. Change the `Name`, `Color` or `Icon` parameter according to your needs.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Project%20-%20update.png"/>
</span>

[Back to top](#content)
### Action: Add a new Project

1. In the `Options` section click on `ADD OPTION` button.

2. Add the name of the project.

3. Add the code. We recommend to use letters or letters and numbers.

4. OPTIONAL - Select a color and Icon.

5. Save new option.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Project%20-%20Add%20new.png"/>
</span>

[Back to top](#content)
### Action: Remove a Project

1. Click on the 3 dot menu in the project you want to remove.

2. Select `Delete` option.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Project%20-%20Delete.png"/>
</span>

[Back to top](#content)
## Remove Donor AND/OR Project fields from the form

1. Open maintenance App.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Maintenance%20App.png"/>
</span>

2. Open RDQA - Program.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Remove%20fields%20-%20Program.png"/>
</span>

3. Open Data Verification Stage.
<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Remove%20fields%20-%20create%20data%20entry%20form.png"/>
</span>

4. In the `Create data entry form` section remove the fields by clicking the "X".

Remove: 
* RDQA - Donor List AND RDQA - Donor List - Other
AND/OR 
* RDQA - Project AND RDQA - Project - Other

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Metadata%20management/Remove%20fields%20-%20clear%20field.png"/>
</span>

[Back to top](#content)
