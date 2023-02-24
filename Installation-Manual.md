# Content
* [Server Information](#server-information)
  - [DHIS2 Installation](#dhis2-installation)
  - [Recommended versions](#recommended-versions)
* [Metadata Packages](#metadata-packages)
  - [Packages content](#packages-content)
    - [1. RDQA Server Attributes](#1-rdqa-server-attributes)
    - [2. RDQA Program](#2-rdqa-program)
    - [3. RDQA Analytics](#3-rdqa-analytics)
  - [Metadata packages location](#metadata-packages-location)
  - [Requirements for installation](#requirements-for-installation)
    - [User](#user)
  - [Installation](#installation)
    - [Download Packages](#download-packages)
    - [Importing packages](#importing-packages)
    - [Organisation Unit Assignment](#organisation-unit-assignment)
    - [Sharings](#sharings)
* [Data Capture](#data-capture)
  - [User roles](#user-roles)
  - [Recommended devices](#recommended-devices)
  - [DHIS Android versions](#dhis-android-versions)
  - [PSI Android](#psi-android)
    - [Unique features](#unique-features)
* [User/User Group Management](#useruser-group-management)
  - [PSI user groups](#psi-user-groups)
* [What's next?](#whats-next)

# Server Information

## DHIS2 Installation
DHIS2 is an open source software and is free for any user to install. The deployment of the instance requires a web server. Visit [DHIS2 Website](https://dhis2.org/downloads/) to learn more about the different versions and how to install or upgrade your server.

## Recommended versions
The RDQA Metadata packages have been tested in versions 2.33 to 2.36. Any version outside this list, should be tested before any implementation.
It is possible to find differences in behaviors of the legends and program rules.

[Back to top](#content)

# Metadata Packages
## Packages content
Metadata is divided in three json files:

### 1. **RDQA Server Attributes**

This is the first file to import into the server. This package contains attributes objects, which works as additional fields of information to most of the metadata objects. These attributes are fully compatible with any of the server versions mentioned above. 

It is necessary to import this package since some of the objects in `RDQA Program package` refer to the attributes.

Learn more about RDQA Server Attributes in the [technical manual](https://github.com/psi-mis/rdqa/wiki/Technical-Manual:-Attributes).

### 2. **RDQA Program**

This file contains all the objects related to the program: Data elements, Tracked Entity Attributes, Option sets, Option Groups, Program, Program stages, Program rules, Program indicators and legends. 

Learn more about RDQA Program in the [technical manual](https://github.com/psi-mis/rdqa/wiki/Technical-Manual:-RDQA-Program).

### 3. **RDQA Analytics**

The Analytics file contains two dashboards:

* _Basic Dashboard:_ Displays 4 event reports and one pivot table indicating information such as number of assessments in a given period of time, main scores per health area and per donor and indicator. 

* _RDQA Data Quality Score, Data Verification & M&E Systems Assessment:_ Displays a pivot table per health with the 3 scores (Overall Data Quality score, Assessment Score and Data verification Score). It also displays an event report with the data verification score per dimension per indicator.

Learn more about RDQA Analytics in the [technical manual](https://github.com/psi-mis/rdqa/wiki/Technical-Manual:-Analytics).

[Back to top](#content)

## Metadata packages location

The three packages are located in the Metadata folder in this repository. Click [here](https://github.com/psi-mis/rdqa/tree/main/Metadata) to open the folder.

[Back to top](#content)

## Requirements for installation
### User
The minimun roles for a user to import the metadata packages are summarized in the tables below:

1. For RDQA Server Attributes json file:

|Metadata|Apps|Tracker|Import-Export|System|
|--------|----|-------|-------------|------|
|<u>**Add/Update Private**</u> <br> Attribute|Maintenance App <br> Import-Export app <br> Browser Cache Cleaner app <br> Dashboard App|NA|Export metadata <br> Import metadata|NA|

2. For RDQA Program json file:

|Metadata|Apps|Tracker|Import-Export|System|
|--------|----|-------|-------------|------|
|<u>**Add/Update Private**</u> <br> Category <br> Category option <br> Data Element <br> Data Element Groups <br> Option Group <br> Legend Set <br> Option Set <br> Program <br> Tracked Entity Attribute <br><br> <u>**Add/Update Public**</u><br> Program Rule <br> Program Stage|Maintenance App <br> Import-Export app <br> Browser Cache Cleaner app <br> Dashboard App|Manage Program Rule|Export metadata <br> Import metadata|NA|

3. For RDQA Analytics json file:

|Metadata|Apps|Tracker|Import-Export|System|
|--------|----|-------|-------------|------|
|<u>**Add/Update Private**</u> <br> Legend Set <br> Program Indicator <br> Category Combo <br><br> <u>**Add/Update Public**</u><br> Indicator <br> Indicator Group <br> Indicator Type<br>|Maintenance App <br> Import-Export app <br> Browser Cache Cleaner app <br> Pivot Table app <br> Event Reports app <br> Dashboard App|Manage Program Rule|Export metadata <br> Import metadata|NA|

Also, data entry users can't have more than 30 organisation units. Having too many OUs can lead to performance issues using the Android App. 

[Back to top](#content)

## Installation

### Download Packages
1. Open the Metadata folder located in [this repository](https://github.com/psi-mis/rdqa/tree/main/Metadata). 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Download%20Metadata%20-%20Folder.png"/>
</span>

2. Click on the file and then click on the Download button. 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Download%20Metadata%20-%20Download%20Button.png"/>
</span>

[Back to top](#content)

## Importing packages

> The following screenshots are from servers 2.35 and above

The same process applies to the three json files but it is important to upload the files in the following order:
1. RDQA Server Attributes
2. RDQA Program
3. RDQA Analytics - This package is optional. It does not affect the data capture behavior.

To import any file:

1. Open the Import/Export App

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Import%20-%20Open%20app.png"/>
</span>

2. Select the `Metadata import` button at the left side menu
3. Select the correspondent json file
4. Select `JSON` as the format

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Import%20-%20select%20file.png"/>
</span>

5. Do a dry run before importing the file - This step will provide information if there is any incompatibility between your server and the file
6. If the dry run is successful, start the import process

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Import%20-%20Dry%20run.png"/>
</span>

7. Repeat the process for the next file

[Back to top](#content)

## Organisation Unit Assignment

Now that you have imported the files, it is necessary to add organisation units to the program to be able to capture data.

1. Open maintenance app

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/OU%20Access%20-%20Open%20App.png"/>
</span>

2. Open Program and select the RDQA Program

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/OU%20Access%20-%20Open%20Program.png"/>
</span>

3. In the Access Menu select the capture org units

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/OU%20Access%20-%20Assign.png"/>
</span>

[Back to top](#content)

## Sharings

All the packages are configured to have public access in the metadata but to be able to capture information:

1. Open maintenance app

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Sharings%20-%20Open%20App.png"/>
</span>

2. Open program and select the RDQA Program

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Sharings%20-%20Open%20Program.png"/>
</span>

3. Go to Access
4. In the `Roles and access` section click on the program's name

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Sharings%20-%20Click%20on%20program.png"/>
</span>

5. Click on `Public access` and change the `DATA` sharings to "can capture and view" or add the users/user groups and change the data sharings to them.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Sharings%20-%20change%20Access.png"/>
</span>

6. Click on "Apply" and then click on "Apply to selected stages" to copy the sharing settings to all the stages.

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Installation%20Manual/Sharings%20-%20Apply%20to%20stages.png"/>
</span>

7. Click on the Save button to finish the process

Instead of having all the metadata public, it is highly recommended to create two user groups: The `RDQA-Admin`, which should have access to change metadata and the `RDQA-User` group which will include all users that captures data.

To create a user group:
1. Open the user app
2. Select `User group` in the left side menu
3. Click in the "+" button
4. Write the name of the group and add all the users you need

[Back to top](#content)

# Data Capture 

## User roles
Now that you have installed the packages, it is time to test the program in Tracker Capture App and in the Android App. The following roles are necessary to capture data:

|Metadata|Apps|Tracker|Import-Export|System|
|--------|----|-------|-------------|------|
|<u>**Add/Update Public**</u> <br> Data Value|Browser Cache Cleaner app <br> Tracker Capture app |Update Tracked Entities <br>Search tracked entity instance across all organisation units <br> Delete enrollment and associated events* <br> Delete tracked entity instance and associated enrollments and events*|NA|NA|

*`Delete` roles can be omitted if the user should not have permissions to delete any data in the app.

[Back to top](#content)

## Recommended devices

If Android App or PSI App is going to be used, it is necessary to understand the minimum specifications for the devices to use. 

In [this link](https://docs.dhis2.org/en/implement/implementing-with-android/mobile-device-specifications.html) you can find extensive details about the minimum and recommended specifications for the following devices: mobile phones, tablets and Chromebooks. The main points are the following:
* The device must last more than 2 years.
* For the devices working with Android, the minimum version supported is Android 4.4 (which will be discontinued on April, 2022); while the minimum recommended version is Android 7.X. For the devices with Chrome OS, the operating system can be updated for at least 5 years after release.
* The minimum RAM capacity for mobile devices should be 1.0-1.5Gb while the recommended capacity should be +2.0Gb. In the case of Chromebooks the minimum is 4Gb and the recommended is 8Gb.
* Regarding storage, it is important to note that the DHIS 2 app does not require much storage space, but the user may need additional space for images or videos. Therefore the minimum capacity needed is 8Gb and the recommended capacity is +32Gb.
* Any device is required to have Bluetooth 4.0 or better and WiFi 2.4GHz & 5.0GHz. Additionally, for the mobile devices the 4G(LTE)/3G connectivity is recommended.

Please, be sure to check out the link mentioned above for further clarification on the recommended devices and their specifications.

[Back to top](#content)

## DHIS Android versions

In order to use the RDQA program in the DHIS2 Android app is necessary to keep in mind that the application is constantly evolving, incorporating new functionalities and discarting others. Be sure to check out the GitHub repository where the releases are up to date and available to download: [Link to the DHIS2 Android App GitHub Repository](https://github.com/psi-org/dhis2-android-fork/tree/main/APKs).

It is important to mention that the tested and recommended versions for the RDQA program are the following:
* Android Capture App for DHIS 2 (V2.3.2)
* Android Capture App for DHIS 2 (V2.4.0)
* Android Capture App for DHIS 2 (V2.4.1)
* Android Capture App for DHIS 2 (V2.4.2)

Those specific versions have been tested and validated to perform in accordance to quality assurance parameters.

[Back to top](#content)

## PSI Android

A customized DHIS2 version, known as PSI Android, is also available. To download this version of the app click [here](https://github.com/psi-mis/rdqa/tree/main/APK). The device specifications and user roles are the same as the mentioned above.

[Back to top](#content)

### Unique features

The PSI Android app has the `Feedback` module which is a summary of all the scores according to each dimension and allows the user to see more information about the dimension and also to share the assessment results through mail, WhatsApp or SMS.

[Back to top](#content)

# User/User group Management
DHIS2 instances support the creation of users in order to define individual roles and access to information. It is also possible to create user groups to facilitate the sharing of the different elements (programs, data elements, tracked entity attributes, etc.).
In the current metadata package, you'll find that all objects are public, which implies that each metadata object will be accessible to all users if they have the respective roles to change metadata. It is highly recommended, once you import the package, to create user groups to grant access only to the desired users.

The following table contains the main and recommended user groups to configure in your instance:

|**User group**|**Description**|**Sharing settings**|
|-----------|-----------|-----------|
|Admin| Users in this group are in charge of adding, updating and/or deleting the core elements of the system|Enable metadata permissions to the program, program stages, program indicators, data elements, tracked entity attributes, dashboards and indicators. Data permissions are not required but can be included as "view only" or "capture and view".|
|Data entry|Users in this group are able to enter data only|Enable data permissions to the program and program stages. Metadata access isn't required but can be included as view only|
 
## PSI user groups
For PSI servers, there are two main user groups:

|**User group**|**Permissions**|
|-----------|-----------|
|RDQA - Admins|Can capture and view data AND edit and view metadata of programs and program stages <br> Can edit and view metadata of data elemens <br> Can edit and view metadata of tracked entity attributes <br> Can edit and view metadata of option sets <br> Can view and edit metadata of dashboards and data visualizer charts  |
|RDQA - Users|Can capture and view data AND view only permissions of programs and program stages <br> Can view metadata of data elemens <br> Can view metadata of tracked entity attributes <br> Can view metadata of option sets <br> Can view metadata of dashboards and data visualizer charts|


[Back to top](#content)

# What's next?
Learn more on how to use the three apps to capture data using the following guides:

* [Tracker User Manual](https://github.com/psi-mis/rdqa/wiki/Tracker-User-Manual)
* [Android User Manual](https://github.com/psi-mis/rdqa/wiki/Android-User-Manual)
* [PSI Android unique features](https://github.com/psi-mis/rdqa/wiki/PSI-Android-unique-features)

You can also configure (edit and create) your metadata using the [Metadata management](https://github.com/psi-mis/rdqa/wiki/Metadata-management) guide

[Back to top](#content)