This guide will help you to edit, create or remove health areas, donors, projects and indicators. All of these are configured as `option sets` objects and it is necessary to have a user with access to edit, update and delete this type of object.

> The following images are from servers 2.35 and above

## Health Areas
For all the actions below follow the next steps to open the correct option set

1. Open Maintenance app

2. Open `Option set` menu (in `Other` section)

3. Search for `RDQA - Health Areas`

### Action: Update an existing Health Area

1. In the `Options` section select the health area you want to update

2. Change the `Name`, `Color` or `Icon` parameter according to your necessity

### Action: Add a new Health Area

1. In the `Options` section click on `ADD OPTION` button

2. Add the name of the health area

3. Add the code. We recommend to use lowercase letters or lowercaseletters and numbers.

4. OPTIONAL - Select a color and Icon

5. Save new option

> For each health area it is necessary to create an `option group` which will contain all the indicators related to the health area created.

1. Open `Option group` object

2. Click on the  "+" button 

3. Add a name and short name

4. Select `RDQA - Indicators` in the option set parameter

5. Select all the new indicators that are related to the health area

6. Save the option group

### Action: Remove a Health Area

1. Click on the 3 dot menu in the health area you want to remove

2. Select `Delete` option

## RDQA Indicators

For all the actions below follow the next steps to open the correct option set

1. Open Maintenance app

2. Open `Option set` menu (in `Other` section)

3. Search for `RDQA - Indicators`

### Action: Update an existing Indicator

1. In the `Options` section select the indicator you want to update

2. Change the `Name`, `Color` or `Icon` parameter according to your necessity

### Action: Add a new Indicator

1. In the `Options` section click on `ADD OPTION` button

2. Add the name of the health area

3. Add the code. We recommend to use lowercase letters or lowercaseletters and numbers.

4. OPTIONAL - Select a color and Icon

5. Save new option

6. Exit the option set and open `Option grpup` object

7. Select the health area group that the indicator belongs to

8. Add the new indicator to the list and save changes.

### Action: Remove an Indicator

1. Open Maintenance app

2. Open `Option Group` object

3. Select the health area group that the indicator belongs to

4. Remove the indicator from the list and save changes

> These steps don't remove the indicator from the option set but will remove it from the form. This will prevent the user from selecting the wrong indicator.

## RDQA Indicators - Form Logic

For all the actions below follow the next steps to open the correct program rules

1. Open Maintenance app

2. Select `Program` Menu and open `Program rule` section

3. Filter the rules by `RDQA Program`

### Hide/Show Indicators according to health area

> These rules manage the logic of hiding and showing the list of RDQA indicators in the data verification stage according to the health area selected in the registration form.

#### To update rule names:

1. Select any rule from PR34 to PR41

2. Change the name of the rule

#### To create a new rule:

> Follow these steps if you added a new health area to the option set.

1. Click on the 3 dot menu of any rule from PR34 to PR 41 and select `clone`

2. Change the name of the rule

3. In the rule expression change the code in single quote to the one from the new health area (see the code in the option)

4. In the rule action, click on the current `show option group action` and change the group to the new one (which is the one according to the health area)

5. Click on commit and then save the program rule

### Hide/Show Other

> This kind of rule is necessary only if you have created a new health area. Once a health area is created, you'll need to create the indicators that apply to that new health area. Always include an "other" indicator to prevent blocking the data entry.

1. Click on the 3 dot menu of any rule from PR34 to PR 41 and select `clone`

2. Change the name of the rule

## Donors

For all the actions below follow the next steps to open the correct option set

1. Open Maintenance app

2. Open `Option set` menu (in `Other` section)

3. Search for `RDQA - Donor List`

### Action: Update an existing Donor

1. In the `Options` section select the donor you want to update

2. Change the `Name`, `Color` or `Icon` parameter according to your necessity

### Action: Add a new Donor

1. In the `Options` section click on `ADD OPTION` button

2. Add the name of the donor

3. Add the code. We recommend to use lowercase letters or lowercaseletters and numbers.

4. OPTIONAL - Select a color and Icon

5. Save new option

### Action: Remove a Donor

1. Click on the 3 dot menu in the donor you want to remove

2. Select `Delete` option

## Projects

For all the actions below follow the next steps to open the correct option set

1. Open Maintenance app

2. Open `Option set` menu (in `Other` section)

3. Search for `RDQA - Project List`

### Action: Update an existing Project

1. In the `Options` section select the project you want to update

2. Change the `Name`, `Color` or `Icon` parameter according to your necessity

### Action: Add a new Project

1. In the `Options` section click on `ADD OPTION` button

2. Add the name of the project

3. Add the code. We recommend to use lowercase letters or lowercaseletters and numbers.

4. OPTIONAL - Select a color and Icon

5. Save new option

### Action: Remove a Project

1. Click on the 3 dot menu in the project you want to remove

2. Select `Delete` option

## Remove Donor AND/OR Project fields from the form

1. Open maintenance App

2. Open RDQA - Program

3. Open Data Verification Stage

4. In the `Create data entry form` section remove the fields by clicking the "X".

Remove: 
* RDQA - Donor List AND RDQA - Donor List - Other
AND/OR 
* RDQA - Project AND RDQA - Project - Other



