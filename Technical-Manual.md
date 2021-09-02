[technical doc](https://docs.google.com/document/d/1y4CQukf1wknLOFw4uxELIvqnms9nMHq7yKUczzfp_dQ/edit#heading=h.tu5dttrwibh5)

# Technical documentation

## RDQA Excel Templates (NOT NEEDED)
The RDQA configuration excel file is available in 4 languages: 

* [English](https://teams.microsoft.com/l/file/1A0B4D31-EEAF-471F-BF5D-AA329A4C2208?tenantId=cd9cb8ec-e621-472a-979a-549ab5ba2470&fileType=xlsx&objectUrl=https%3A%2F%2Fpsiorg.sharepoint.com%2Fsites%2FRDQAApp%2FShared%20Documents%2FRDQA%20feedback%2FRDQA%20Tool_template_v1.xlsx&baseUrl=https%3A%2F%2Fpsiorg.sharepoint.com%2Fsites%2FRDQAApp&serviceName=teams&threadId=19:e382845f2f9f46d6a397b90701cede90@thread.skype&groupId=919ab59d-4aec-426a-8b9d-9a1c6925429b)
* [Spanish](https://teams.microsoft.com/l/file/C1D8EB2F-0505-4FD1-A11D-306A350D9BFD?tenantId=cd9cb8ec-e621-472a-979a-549ab5ba2470&fileType=xlsx&objectUrl=https%3A%2F%2Fpsiorg.sharepoint.com%2Fsites%2FRDQAApp%2FShared%20Documents%2FRDQA%20prototype%2FTranslations%2FHerramienta%20RDQA%20Formato%20en%20espa%C3%B1ol.xlsx&baseUrl=https%3A%2F%2Fpsiorg.sharepoint.com%2Fsites%2FRDQAApp&serviceName=teams&threadId=19:23723806ac994a1884b42a0b86f060e3@thread.skype&groupId=919ab59d-4aec-426a-8b9d-9a1c6925429b)
* [French]
* [Portuguese]

# Metadata Management 

RDQA is a tracker program with three stages:

1. Data Verification
2. M&E Assessment 
3. Action Plan

This technical guide provides the configuration required to re-create the default version of the app. To know more about how to make additional changes, please refer to [Configuration Manual](https://github.com/psi-mis/rdqa/wiki/Configuration-Manual). 

## Program

The next tables show the configuration required to set up the base program within DHIS2. For more information about how to create a program please refer to [Missing this but will add as soon as other guides are available, do not click this link unless you want to know more about type of cheeses](https://en.wikipedia.org/wiki/List_of_cheeses)

### Program details

|**Program details**|**Value**|
|------------|-----------|
|Name|RDQA Program|
|Short name|RDQA|
|Code|-|
|Color|#00ACC1|
|Icon|Custom icon|
|Description|-|
|Tracked Entity Type|Assessment|
|Category Combination|None|
|Display front page list|Yes|
|First front page list|No|
|Access level|Open|
|Completed events expiry days|0|
|Expiry period type|NA|
|Expiry days|0|
|Minimum number of attributes required to search|1|
|Maximum number of tracked entity instances to return in search|0|

### Enrollment Details

|**Enrollment Details**|**Value**|
|------------|-----------|
|Allow future enrollment dates|No|
|Allow future incident dates|No|
|Only enroll once (per tracked entity instance lifetime)|No|
|Show incident date|No|
|Description of incident date|NA|
|Description of Enrollment date|-|
|Ignore overdue events|No|
|Feature type|NA|
|Related Program|-|

### Option set

<details>
<summary>RDQA - Health Areas</summary>

Value type: Text

|**Name**|**Code**|
|------------|-----------|
|Health Area 1|HA1|
|Health Area 2|HA2|
|Health Area 3|HA3|
|Health Area 4|HA4|
|Health Area 5|HA5|
|Health Area 6|HA6|
|Health Area 7|HA7|
|Health Area 8|HA8|

</details>

### Tracked Entity Attributes

|**Name**|**Value**|**Display in list**|**Mandatory**|**Option set**|**Searchable**|
|------------|-----------|-----------|-----------|-----------|-----------|
|RDQA - Health Area|Text|Yes|Yes|RDQA - Health Areas|Yes|
|RDQA - OrgUnit|Text|Yes|No|-|No|
|RDQA - Reporting Period Start|Date|No|Yes|-|No|
|RDQA - Reporting Period End|Date|No|Yes|-|No|
|RDQA - Reporting Period (Concatenate)|Date|Yes|No|-|No|

### Program Attributes
#### PRG Program Type

|**Attribute Details**|**Value**|**Notes**|
|------------|-----------|-----------|
|Code|PROGRAM_TYPE|This code syntax is for backwards compatibility with HNQIS 1.X|
|Options|HNQIS/RDQA|HNQIS: For TEI landing page, it shows Feedback tab, feedback is based on the key event. <br> RDQA:  For TEI landing page, it shows Feedback tab, and feedback handles multi events.| 

## Stage: Data Verification
> I do not have access to the indicators, donors, projects xlsx file
### Stage Details
|**Program stage settings**|**Value**|
|------------|-----------|
|Name|Data Verification|
|Color|#CFD8DC|
|Icon|Default|
|Description|-|
|Scheduled days from start|0|
|Repeatable|Yes|
|Period Type|-|
|Display Generate event box when completed?|No|
|Standard intervals days|-|
|Auto-generated event|No|
|Block data entry form after completed|No|
|Ask user to complete program when stage is complete|No|
|Ask user to create new event when stage is complete|No|
|Generate events based on enrolment date|No|
|Hide due date|No|
|Feature Type|None|
|Description of report date|-|
|Description of due date|-|

> **I think it is a good idea to delete rows such as "Description" since changing them do not affect the program at all**
> Before moving forward to the Stage Data Elements we should include the Option Set, since you must create them first before assigning them to a data element. 

### Option set

<details>
<summary>RDQA - Indicators</summary>

Value type: Text

> This has been changed as per the new JSON filed provided by Mario, will leave this for now just as an example, but will modify to the updated names soon after 

|**Option**|**Code**|
|------------|-----------|
|Health Area 1 - Indicator 1|HA143|
|Health Area 1 - Indicator 2|HA144|
|Health Area 1 - Indicator 3|HA145|
|Health Area 1 - Indicator 4|HA146|
|Health Area 1 - Indicator 5|HA147|
|Health Area 1 - Indicator 6|HA148|
|Health Area 1 - Indicator 7|HA149|
|Health Area 1 - Indicator 8|HA150|
|Health Area 1 - Indicator 9|HA151|
|Health Area 1 - Indicator 10|HA152|
|Health Area 1 - Indicator 11|HA153|
|Health Area 1 - Indicator 12|HA154|
|Health Area 1 - Indicator 13|HA155|
|Health Area 1 - Indicator 14|HA156|
|Health Area 1 - Indicator 15|HA157|
|Health Area 1 - Indicator 16|HA158|
|Health Area 1 - Indicator 17|HA159|
|Health Area 1 - Indicator 18|HA160|
|Health Area 1 - Indicator 19|HA161|
|Health Area 1 - Indicator 20|HA162|
|Health Area 1 - Indicator 21|HA163|
|Health Area 1 - Indicator 22|HA180|
|Health Area 1 - Other|HA1Oth|
|Health Area 2 - Indicator 1|HA21|
|Health Area 2 - Indicator 2|HA210|
|Health Area 2 - Indicator 3|HA211|
|Health Area 2 - Indicator 4|HA212|
|Health Area 2 - Indicator 5|HA213|
|Health Area 2 - Indicator 6|HA214|
|Health Area 2 - Indicator 7|HA215|
|Health Area 2 - Indicator 8|HA216|
|Health Area 2 - Indicator 9|HA217|
|Health Area 2 - Indicator 10|HA218|
|Health Area 2 - Indicator 11|HA219|
|Health Area 2 - Indicator 12|HA22|
|Health Area 2 - Indicator 13|HA220|
|Health Area 2 - Indicator 14|HA221|
|Health Area 2 - Indicator 15|HA222|
|Health Area 2 - Indicator 16|HA223|
|Health Area 2 - Indicator 17|HA224|
|Health Area 2 - Indicator 18|HA225|
|Health Area 2 - Indicator 19|HA226|
|Health Area 2 - Indicator 20|HA227|
|Health Area 2 - Indicator 21|HA228|
|Health Area 2 - Indicator 22|HA229|
|Health Area 2 - Indicator 23|HA23|
|Health Area 2 - Indicator 24|HA230|
|Health Area 2 - Indicator 25|HA231|
|Health Area 2 - Indicator 26|HA232|
|Health Area 2 - Indicator 27|HA233|
|Health Area 2 - Indicator 28|HA234|
|Health Area 2 - Indicator 29|HA235|
|Health Area 2 - Indicator 30|HA236|
|Health Area 2 - Indicator 31|HA24|
|Health Area 2 - Indicator 32|HA25|
|Health Area 2 - Indicator 33|HA26|
|Health Area 2 - Indicator 34|HA27|
|Health Area 2 - Indicator 35|HA28|
|Health Area 2 - Indicator 36|HA29|
|Health Area 2 - Other|HA2Oth|
|Health Area 3 - Indicator 1|HA376|
|Health Area 3 - Indicator 2|HA377|
|Health Area 3 - Indicator 3|HA378|
|Health Area 3 - Indicator 4|HA379|
|Health Area 3 - Other|HA3Oth|
|Health Area 4 - Indicator 1|HA464|
|Health Area 4 - Indicator 2|HA465|
|Health Area 4 - Indicator 3|HA466|
|Health Area 4 - Indicator 4|HA467|
|Health Area 4 - Indicator 5|HA468|
|Health Area 4 - Other|HA4Oth|
|Health Area 5 - Indicator 1|HA5100|
|Health Area 5 - Indicator 2|HA5101|
|Health Area 5 - Indicator 3|HA5102|
|Health Area 5 - Indicator 4|HA5103|
|Health Area 5 - Indicator 5|HA581|
|Health Area 5 - Indicator 6|HA582|
|Health Area 5 - Indicator 7|HA583|
|Health Area 5 - Indicator 8|HA584|
|Health Area 5 - Indicator 9|HA585|
|Health Area 5 - Indicator 10|HA586|
|Health Area 5 - Indicator 11|HA587|
|Health Area 5 - Indicator 12|HA588|
|Health Area 5 - Indicator 13|HA589|
|Health Area 5 - Indicator 14|HA590|
|Health Area 5 - Indicator 15|HA591|
|Health Area 5 - Indicator 16|HA592|
|Health Area 5 - Indicator 17|HA593|
|Health Area 5 - Indicator 18|HA594|
|Health Area 5 - Indicator 19|HA595|
|Health Area 5 - Indicator 20|HA596|
|Health Area 5 - Indicator 21|HA597|
|Health Area 5 - Indicator 22|HA598|
|Health Area 5 - Indicator 23|HA599|
|Health Area 5 - Other|HA5Oth|
|Health Area 6 - Indicator 1|HA669|
|Health Area 6 - Indicator 2|HA670|
|Health Area 6 - Indicator 3|HA671|
|Health Area 6 - Indicator 4|HA672|
|Health Area 6 - Other|HA6Oth|
|Health Area 7 - Indicator 1|HA773|
|Health Area 7 - Indicator 2|HA774|
|Health Area 7 - Indicator 3|HA775|
|Health Area 7 - Other|HA7Oth|
|Health Area 8 - Indicator 1|HA837|
|Health Area 8 - Indicator 2|HA838|
|Health Area 8 - Indicator 3|HA839|
|Health Area 8 - Indicator 4|HA840|
|Health Area 8 - Indicator 5|HA841|
|Health Area 8 - Indicator 6|HA842|
|Health Area 8 - Other|HA8Oth|

</details>

<details>
<summary>RDQA - Donor List</summary>

Value type: Text
|**Option**|**Code**|
|------------|-----------|
|Donor 1|Donor 1|
|Donor 2|Donor 2|
|Donor 3|Donor 3|
|Donor 4|Donor 4|
|Donor 5|Donor 5|
|Donor 6|Donor 6|
|Donor 7|Donor 7|
|Donor 8|Donor 8|
|Donor 9|Donor 9|
|Donor 10|Donor 10|
|Donor 11|Donor 11|
|Donor 12|Donor 12|
|Donor 13|Donor 13|
|Donor 14|Donor 14|
|Donor 15|Donor 15|
|Donor 16|Donor 16|
|Donor 17|Donor 17|
|Donor 18|Donor 18|
|Donor 19|Donor 19|
|No Specific Donor |no|
|Other|other|

</details>

<details>
<summary>RDQA - Project List</summary>

Value type: Text

|**Option**|**Code**|
|------------|-----------|
|Project 1|Project 1|
|Project 2|Project 2|
|Project 3|Project 3|
|Project 4|Project 4|
|Project 5|Project 5|
|Project 6|Project 6|
|Project 7|Project 7|
|Project 8|Project 8|
|Other|other|

</details>

<details>
<summary>RDQA - Images</summary>

Value type: Text

|**Option**|**Code**|
|------------|-----------|
|None|none|
|1|one |
|2|two|
|3|three|
|4|four|
|5|five|
|6|six|

</details>

<details>
<summary>RDQA - Integrity Checks</summary>

Value type: Number

|**Option**|**Code**|
|------------|-----------|
|No indication|1|
|Possible indication|0.5|
|Strong indication|0|

</details>

<details>
<summary>RDQA - Confidentiality/Precision Checks</summary>

Value type: Number

|**Option**|**Code**|
|------------|-----------|
|Yes - completely|1|
|Partly|0.5|
|No - not at all|0|

</details>

### Stage Data Elements

>Before moving forward, we recommend reviewing the [Configuration Manual](https://github.com/psi-mis/rdqa/wiki/Configuration-Manual) article for insights about data element configuration. 

|**Name**|**FormName**|**Value Type**|**Mandatory**|**Option Set**|**Display**|**Section**|
|------------|-----------|-----------|-----------|-----------|-----------|-----------|
|RDQA - Indicator - Indicator|Select Indicator|Text|No|RDQA - Indicators|No|Indicator|
|RDQA - Indicator - Other HA1|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other HA2|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other HA3|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other HA4|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other HA5|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other HA6|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other HA7|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other HA8|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Donor List|Select Donor|Text|No|RDQA - Donor List|No|Indicator|
|RDQA - Donor List - Other|Specify Donor:|Text|No|-|No|Indicator|
|RDQA - Project|Select Project|Text|No|RDQA - Project List|No|Indicator|
|RDQA - Project - Other|Select project:|Text|No|-|No|Indicator|
|RDQA - Previous Information|Do you want to copy previous 'Data Verification' information?|Yes/No|No|-|No|Indicator|
|RDQA - Availability - % of available docs|% of available source documents|NUMBER|No|-|No|Availability and Completeness|
|RDQA - Availability - Docs available|Enter number of source documents available:|INTEGER|No|-|No|Availability and Completeness|
|RDQA - Availability - Docs expected|Enter number of expected source documents:|INTEGER|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 1|Attach an image of source documents: Image 1|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 2|Attach an image of source documents: Image 2|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 3|Attach an image of source documents: Image 3|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 4|Attach an image of source documents: Image 4|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 5|Attach an image of source documents: Image 5|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Picture|How many images would you like to attach?|TEXT|Yes|RDQA - Images|No|Availability and Completeness|
|RDQA - Summary Report Pict 6|Attach an image of source documents: Image 6|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Completeness - % of completed docs|Attach an image of source documents:|NUMBER|No|-|No|Availability and Completeness|
|RDQA - Completeness - Records complete|Enter number of source documents that have the relevant sections completely filled in:|INTEGER|No|-|No|Availability and Completeness|
|RDQA - Accuracy - Add period 1|Would like to add another period?|BOOLEAN|Yes|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - End of Reporting Period1|End of Reporting Period|Date|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - Start of Reporting Period1|Start of Reporting Period|DATE|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - period1Docs|Period 1- Recount from source document|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - period1Platform|Period 1- Reported in platform MIS or DHIS2|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - period1Reports|Period 1- Reported in Summary report|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - Add period 2|Would like to add another period?|BOOLEAN|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - End of Reporting Period2|End of Reporting Period|Date|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - Start of Reporting Period2|Start of Reporting Period|DATE|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - Reporting Period2|Reporting Period|TEXT|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - period2Docs|Period 2- Recount from source document|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - period2Platform|Period 2- Reported in platform MIS or DHIS2|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - period2Reports|Period 2- Reported in Summary report|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - End of Reporting Period3|End of Reporting Period|Date|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - Start of Reporting Period3|Start of Reporting Period|DATE|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - Reporting Period3|Reporting Period|TEXT|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - period3Docs|Period 3- Recount from source document|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - period3Platform|Period 3- Reported in platform MIS or DHIS2|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - period3Reports|Period 3- Reported in Summary report|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - Accuracy|Accuracy|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - DocsvsMISPlatform - Variation|Source vs. Donor or MIS (%variation)|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - DocsvsMISPlatform|Source vs. Donor or MIS|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - DocsvsSummaryReport - variation|Source vs. Summary (%variation)|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - DocsvsSummaryReport|Source vs. Summary|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - RecountMISPlatform|Numbers reported to Donor or MIS|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - RecountSourceDocs|Numbers reported in source document|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - RecountSummaryReport|Numbers reported in summary report|NUMBER|No|-|No|CALCULATIONS – Accuracy|
|RDQA - Accuracy - SummaryReportsvsMISPlatform - Variation|Summary Report vs. Donor or MIS (%variation)|NUMBER|No|-|No|CALCULATIONS – Accuracy|
|RDQA - Accuracy - SummaryReportsvsMISPlatform|Summary Report vs. Donor or MIS|NUMBER|No|-|No|CALCULATIONS – Accuracy|
|RDQA - Timeliness - ExpectedSummaryReports|Number of expected summary reports|NUMBER|No|-|No|Timeliness|
|RDQA - Timeliness - ReceivedSummaryReports|Number reports on time|NUMBER|No|-|No|Timeliness|
|RDQA - Timeliness - ReportsOnTime|% of reports received on time. |NUMBER|No|-|No|Timeliness|
|RDQA - Integrity - Data|Integrity: Are there unauthorised changes?|NUMBER|No|RDQA - Integrity Checks|No|Integrity, Confidentiality and Precision|
|RDQA - Confidentiality - Data|Confidentiality: Client data is protected|NUMBER|No|RDQA - Confidentiality/Precision Checks|No|Integrity, Confidentiality and Precision|
|RDQA - Precision - Data|Precision: Data has sufficient detail.|NUMBER|No|RDQA - Confidentiality/Precision Checks|No|Integrity, Confidentiality and Precision|

> I may suggest removing the entire Option Set column, there are only 7 data elements that have an option set. This should save some space and to cover it up, advice from the beginning of the section that bold data elements have an option set and to look for the option set section. 

### Stage Attributes

#### HeaderTitle
|**Attribute Details**||**Notes**|
|------------|-----------|-----------|
|Code|HeaderTitle||
|Expected Value|Possible values:<br>1. {{DEid.displayName}<br>2. {{DEid.name}}<br>3. {{DEid.code}}<br>Example: {{o2rsyUSwyCX.displayName}}|Controls the text to render in the program stage name.<br>1. DisplayName = option name (according to language)<br>2. name = option name (ignore translations)<br>3. code = option code|
|Value in program stage|{{o2rsyUSwyCX.displayName}}||

## Stage: M&E System Assessment
### Stage Details
|**Program stage settings**|**Value**|
|------------|-----------|
|Name|M&E System Assessment|
|Color|#B0BEC5|
|Icon|magnifying glass positive|
|Description|-|
|Scheduled days from start|0|
|Repeatable|No|
|Period Type|-|
|Display Generate event box when completed?|No|
|Standard intervals days|-|
|Auto-generated event|Yes|
|Open data entry form after enrollment|Yes|
|Report data to use|Enrollment Date|
|Block data entry form after completed|No|
|Ask user to complete program when stage is complete|No|
|Ask user to create new event when stage is complete|No|
|Generate events based on enrolment date|No|
|Hide due date|No|
|Feature Type|None|
|Description of report date|-|
|Description of due date|-|

### Option set

<details>
<summary>RDQA- Assessment</summary>

Value type: Number

|**Option**|**Code**|
|------------|-----------|
|Yes - completely|1|
|Partly|0.5|
|No - not at all|0|
|N/A - not applicable|-1|

</details>

### Stage Data Elements
|**Name**|**FormName**|**Value Type**|**Mandatory**|**Option Set**|**Display**|**Section**|
|------------|-----------|-----------|-----------|-----------|-----------|-----------|
|RDQA - Assessment - Assessed Staff|Assessed Staff|LONG_TEXT|No|-|No|Assessment (1/2)|
|RDQA - Assessment - Assessment Team|Assessment Team|LONG_TEXT|No|-|No|Assessment (1/2)|
|RDQA - Assessment - instructions1|INSTRUCTIONS TO THE QUALITY OFFICER|LONG_TEXT|No|-|No|Assessment (1/2)|
|RDQA - Assessment - Explain data usage|1.9 Staff explain data use correctly|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - Explain indicators|1.1 Staff explained indicator correctly|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - Standard tools for services|1.2 Standard reporting tools for services|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - Standard tools for stock|1.3 Standard reporting tools for stock|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - adequate storage|1.12 Adequate and sufficient filing system|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - routine data checks|1.6 Staff explains data checks correctly|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - clear instructions|1.4 Tool guidance available|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - data handling guide|1.10 Documented data handling guidance|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - feedback|1.8 Documented feedback to site of reports|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - written guidlines|1.7 Documented reporting guidelines|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - periodic reports|1.5 Documented review of site level reports|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - quality controls|1.11 Documented quality controls in place|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - quality controls database|2.3 Passwords in place|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - instructions2|INSTRUCTIONS TO THE QUALITY OFFICER|LONG_TEXT|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - quality controls electronic|2.2 Digital 1st data entry quality control|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - quality controls paper|2.1 Paper to digital entry quality control|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - back-up files|2.4 Systems back ups in place|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - written guidance copy|2.5 Documented stock management guidance|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|

## Stage: Action Plan
### Stage Details
|**Program stage settings**|**Value**|
|------------|-----------|
|Name|Action Plan|
|Color|#607D8B|
|Icon|Edit clinical file|
|Description|-|
|Scheduled days from start|0|
|Repeatable|Yes|
|Period Type|-|
|Display Generate event box when completed?|No|
|Standard intervals days|-|
|Auto-generated event|Yes|
|Open data entry form after enorllment|Yes|
|Report date to use|Enrollment Date|
|Block data entry form after completed|No|
|Ask user to complete program when stage is complete|No|
|Ask user to create new event when stage is complete|No|
|Generate events based on enrolment date|No|
|Hide due date|No|
|Feature Type|None|
|Description of report date|-|
|Description of due date|-|

### Option set

<details>
<summary>RDQA - Priority level</summary>

Value type: Text

|**Option**|**Code**|
|------------|-----------|
|High|high|
|Medium|medium|
|Low|low|

</details>

<details>
<summary>RDQA - Status</summary>

Value type: Text

|**Option**|**Code**|
|------------|-----------|
|On-going|ontrack|
|Not started|notstarted|
|Complete|complete|

</details>

### Stage Data Elements
|**Name**|**FormName**|**Value Type**|**Mandatory**|**Option Set**|**Display**|**Section**|
|------------|-----------|-----------|-----------|-----------|-----------|-----------|
|RDQA - ActionPlan - ActionPoint|Action Point|LONG_TEXT|No||No|-|
|RDQA - ActionPlan - Priority|Priority level|TEXT|No|RDQA - Priority level|No|-|
|RDQA - ActionPlan - Status|Status|TEXT|No|RDQA – Status|No|-|
|RDQA - ActionPlan - Timeline|Timeline|DATE|No||No|-|
|RDQA - ActionPlan - keyIssue|Action Item|LONG_TEXT|No||No|-|
|RDQA - ActionPlan - responsible|Person(s) responsible|TEXT|No||No|-|

### Stage Attributes

#### HeaderTitle
|**Attribute Details**||**Notes**|
|------------|-----------|-----------|
|Code|HeaderTitle||
|Expected Value|Possible values:<br>1. {{DEid.displayName}<br>2. {{DEid.name}}<br>3. {{DEid.code}}<br>Example: {{o2rsyUSwyCX.displayName}}|Controls the text to render in the program stage name.<br>1. DisplayName = option name (according to language)<br>2. name = option name (ignore translations)<br>3. code = option code|
|Value in program stage|{{VPtL2UuAxwm}}||

## Attributes
|**Object**|**Attribute name**|**Attribute code**|**Description**|**Value**|
|------------|-----------|-----------|-----------|-----------|
|Program|PRG Program Type|PROGRAM_TYPE|For TEI landing page, it shows Feedback tab, and feedback handles multi events|RDQA|
|Program Stage|HeaderTitle|HeaderTitle|Controls the text to render in the program stage name.<br>1. DisplayName = option name (according to language)<br>2. name = option name (ignore translations)<br>3. code = option code|Possible values:<br>1. {{DEid.displayName}<br>2. {{DEid.name}}<br>3. {{DEid.code}}<br>Example: {{o2rsyUSwyCX.displayName}}|
|Data Element|FeedbackText|FeedbackText|Controls the text displayed in the feedback tab|Markdown text<br>Accepts bolds, italics and hyperlinks|
|Data Element|FeedbackOrder|FeedbackOrder|Controls the order and indenting, as well as hide/ show (hides if null/ blank)|1<br>1.1<br>1.2..|

## Translations

>Working on it

## Program Rules

### Program Rule Variables

Version 1.0

> Before moving forward, please consider that "True" indicates that you must check the "Use code for option set" checkbox, while "False" indicates otherwise
> As a friendly reminder, depending on your Source type you will be asked for either a Tracked Entity Attribute or a Data element.

|**Name**|**Use code for option set**|**Source type**|**Data element**|
|------------|-----------|-----------|-----------|
|periodEnd|False|Tracked entity attribute|RDQA - Reporting Period End|
|periodStart|False|Tracked entity attribute|RDQA - Reporting Period Start|
|P1 Docs|False|Data element in current event|RDQA - Accuracy - period1Docs|
|P2 Docs|False|Data element in current event|RDQA - Accuracy - period2Docs|
|P3 Docs|False|Data element in current event|RDQA - Accuracy - period3Docs|
|RecountSourceDocs|False|Data element in current event|RDQA - Accuracy - RecountSourceDocs|
|RecountMISPlatform|False|Data element in current event|RDQA - Accuracy - RecountMISPlatform|
|healthArea|True|Tracked entity type|RDQA - Health Area|
|indicatorOPT|True|Data element in current event|RDQA - Indicator - Indicator|
|RecountSummaryReport|False|Data element in current event|RDQA - Accuracy - RecountSummaryReport|
|images|True|Data element in current event|RDQA - Summary Report Picture|

Version 2.0

<details>
<summary>Tracked Entity Attribute</summary>

|**Name**|**Use code for option set**|**Tracked entity attribute**|
|------------|-----------|-----------|
|periodEnd|False|RDQA - Reporting Period End|
|periodStart|False|RDQA - Reporting Period Start|
|healthArea|False|RDQA - Health Area|

</details>

<details>
<summary>Data Elements</summary>

|**Name**|**Use code for option set**|**Source type**|**Data element**|
|------------|-----------|-----------|-----------|
|assessmentQ1|False|Data element from the newest event in the current program|RDQA - Assessment - Explain indicators|
|indicator|False|Data element from the newest event in the current program|RDQA - Indicator - Indicator|
|DisplayInfo|False|Data element in current event|RDQA - Previous Information|
|DocvsPlatformVAR|False|Data element in current event|RDQA - Accuracy - DocsvsMISPlatform - Variation|
|DocvsSumVAR|False|Data element in current event|RDQA - Accuracy - DocsvsSummaryReport - variation|
|ExpectedReports|False|Data element in current event|RDQA - Timeliness -  ExpectedSummaryReports|
|P1 Docs|False|Data element in current event|RDQA - Accuracy - period1Docs|
|P1 Platform|False|Data element in current event|RDQA - Accuracy - period1Platform|
|P1 Reports|False|Data element in current event|RDQA - Accuracy - period1Reports|

</details>

### Program Rules

> To check with Rodolfo and Nancy on tomorrow meeting to determine if any of the following formats is okay to present the information before moving forward. 

|**Name**|**Condition**|**Action**|
|------------|-----------|-----------|
|PR30- Display Reporting Period|`d2:hasValue('periodEnd')`<br>`d2:hasValue('periodStart')`|`Assign value: d2:concatenate( A{periodStart}, ' - ',A{periodEnd})`<br>`to field RDQA - Reporting Period (Concatenate)`|
|PR27 - Recount Doc Source|`d2:hasValue('P1 Docs')`<br>`d2:hasValue('P2 Docs')`<br>`d2:hasValue('P3 Docs')`|`Assign value: #{P1 Docs} + #{P2 Docs} + #{P3 Docs}`<br>`to field RDQA - Accuracy - RecountSourceDocs 2`|
|PR04 - case1 - Source document vs. [PSI DHIS2 or in-platform MIS or donor reports]|`d2:hasValue('RecountSourceDocs')`<br>` && d2:hasValue('RecountMISPlatform')`<br>` && #{RecountSourceDocs} == 0 && #{RecountMISPlatform} > 0`|`Assign value: #{RecountMISPlatform} * 100`<br>` to field RDQA - Accuracy - DocsvsMISPlatform 2`|
|PR18 - case3 - Source document vs. [PSI DHIS2 or in-platform MIS or donor reports] (%variation)|`d2:hasValue('RecountSourceDocs')`<br>`&& d2:hasValue('RecountMISPlatform')`<br>`&& #{RecountSourceDocs} > 0 `<br>`&& (#{RecountSourceDocs} < #{RecountMISPlatform})`<br>`&& ((#{RecountMISPlatform} /#{RecountSourceDocs}) < 2)`|`Assign value: 200-((#{RecountMISPlatform}*100) /#{RecountSourceDocs})`<br>`to field RDQA - Accuracy - DocsvsMISPlatform - Variation 2`|
|PR41 - Health Area 'MAL'|`A{healthArea} == 'MAL'`|`Show option group: RDQA- Malaria on RDQA - Indicator - Indicator 2`|
|PR46 - Hide DE Other FP|`#{indicatorOPT} != 'FPOth'`|`Hide field: RDQA - Indicator - Other FP`|
|PR31- Display OU|`true`|`Assign value: V{orgunit_code} to field RDQA - OrgUnit`|
|PR09 - case3 - Source document vs. [PSI DHIS2 or in-platform MIS or donor reports]|`(d2:hasValue('RecountSummaryReport')`<br>`&& d2:hasValue('RecountMISPlatform'))`<br>`&& #{RecountSummaryReport} > 0`<br>`&& #{RecountMISPlatform} >= 0`|`Assign value: (#{RecountMISPlatform} /#{RecountSummaryReport}) *100`<br>`to field RDQA - Accuracy - SummaryReportsvsMISPlatform 2`|
|PR38 - Health Area 'SM'|`A{healthArea} == 'SM'`|`Show option group:`<br>`RDQA- Safe Motherhood on RDQA - Indicator - Indicator 2`|
|PR25 - case5 - Summary sheet vs. [PSI DHIS2 or in-platform MIS or donor reports] (%variation)|`d2:hasValue('RecountSummaryReport')`<br>`&& d2:hasValue('RecountMISPlatform')`<br>`&& #{RecountSummaryReport} > 0`<br>`&& (#{RecountSummaryReport} < #{RecountMISPlatform})`<br>`&& ((#{RecountMISPlatform} /#{RecountSummaryReport}) >= 2)`|`Assign value: 0 to field`<br>`RDQA - Accuracy - SummaryReportsvsMISPlatform - Variation 2`|
|PR62 - Hide images if 'five'|`#{images} == 'five'`|`Hide field: RDQA - Summary Report Pict 25`|
|PR58 - Hide images if 'one'|`#{images} == 'one'`|`Hide field: RDQA - Summary Report Pict 21`<br>`Hide field: RDQA - Summary Report Pict 23`<br>`Hide field: RDQA - Summary Report Pict 25`<br>`Hide field: RDQA - Summary Report Pict 24`<br>`Hide field: RDQA - Summary Report Pict 22`|
|PR20 - case5 - Source document vs. [PSI DHIS2 or in-platform MIS or donor reports] (%variation)|`d2:hasValue('RecountSourceDocs')`<br>`&& d2:hasValue('RecountMISPlatform')`<br>`&& #{RecountSourceDocs} > 0`<br>`&& (#{RecountSourceDocs} < #{RecountMISPlatform})`<br>`&& ((#{RecountMISPlatform} /#{RecountSourceDocs}) >= 2)`|`Assign value: 0 to field`<br>`RDQA - Accuracy - DocsvsMISPlatform - Variation 2`|

>Will remove the || sign from the condition on PR30 and PR27 but will ask later for it.

## Analytics 
### Program Indicators

In the following section, you will find the 

#### Analytic type: Event
|**Name**|**Aggregation Type**|**Expression**|**Filter**|
|------------|-----------|-----------|-----------|
|PI4.8 Malaria Overall Data Verification Score|AVERAGE|`( ( (#{vKV40XCuno0.SZ2OrnqWHRl} + `<br>`#{vKV40XCuno0.RLZAabjkJuH} + `<br>`#{vKV40XCuno0.LMeJ75Bjffa}) /3)+ `<br>`(#{vKV40XCuno0.QHms8PT9aH6}) + `<br>`(#{vKV40XCuno0.sOi40s2JqKB}) + `<br>`(#{vKV40XCuno0.Sg6B9cSGTfO}*100) + `<br>`(#{vKV40XCuno0.jJcDCaPqZwH}*100) + `<br>`(#{vKV40XCuno0.CzfIL9uW9EH}*100) + `<br>`#{vKV40XCuno0.jWWgAo2rkHo} )/7`|`A{FHZRRuX1lyN} == 'MAL'`|
|PI4.7 Hypertension Overall Data Verification Score|AVERAGE|`( ( (#{vKV40XCuno0.SZ2OrnqWHRl} + `<br>`#{vKV40XCuno0.RLZAabjkJuH} + `<br>`#{vKV40XCuno0.LMeJ75Bjffa}) /3)+ `<br>`(#{vKV40XCuno0.QHms8PT9aH6}) + `<br>`(#{vKV40XCuno0.sOi40s2JqKB}) + `<br>`(#{vKV40XCuno0.Sg6B9cSGTfO}*100) + `<br>`(#{vKV40XCuno0.jJcDCaPqZwH}*100) + `<br>`(#{vKV40XCuno0.CzfIL9uW9EH}*100) + `<br>`#{vKV40XCuno0.jWWgAo2rkHo} )/7`|`A{FHZRRuX1lyN} == 'HT'`|
|PI4.6 Sanitation Overall Data Verification Score|AVERAGE|`( ( (#{vKV40XCuno0.SZ2OrnqWHRl} + `<br>`#{vKV40XCuno0.RLZAabjkJuH} + `<br>`#{vKV40XCuno0.LMeJ75Bjffa}) /3)+ `<br>`(#{vKV40XCuno0.QHms8PT9aH6}) + `<br>`(#{vKV40XCuno0.sOi40s2JqKB}) + `<br>`(#{vKV40XCuno0.Sg6B9cSGTfO}*100) + `<br>`(#{vKV40XCuno0.jJcDCaPqZwH}*100) + `<br>`(#{vKV40XCuno0.CzfIL9uW9EH}*100) + `<br>`#{vKV40XCuno0.jWWgAo2rkHo} )/7`|`A{FHZRRuX1lyN} == 'S'`|

> Expression for Data Verification Score

|**Name**|**Filter**|**Expression**|**Aggregation Type**|
|------------|-----------|-----------|-----------|
|PI4.8 Malaria Overall Data Verification Score<br>PI4.7 Hypertension Overall Data Verification Score<br>PI4.6 Sanitation Overall Data Verification Score|`A{FHZRRuX1lyN} == 'MAL'`<br>`A{FHZRRuX1lyN} == 'HT'`<br>`A{FHZRRuX1lyN} == 'S'`|`( ( (#{vKV40XCuno0.SZ2OrnqWHRl} + `<br>`#{vKV40XCuno0.RLZAabjkJuH} + `<br>`#{vKV40XCuno0.LMeJ75Bjffa}) /3)+ `<br>`(#{vKV40XCuno0.QHms8PT9aH6}) + `<br>`(#{vKV40XCuno0.sOi40s2JqKB}) + `<br>`(#{vKV40XCuno0.Sg6B9cSGTfO}*100) + `<br>`(#{vKV40XCuno0.jJcDCaPqZwH}*100) + `<br>`(#{vKV40XCuno0.CzfIL9uW9EH}*100) + `<br>`#{vKV40XCuno0.jWWgAo2rkHo} )/7`|AVERAGE|




#### Analytic type: Enrollment

|**Name**|**Aggregation Type**|**Expression**|**Filter**|
|------------|-----------|-----------|-----------|


> Suggestion: Create tables equal to the amount of analytic types, instead of adding the column. This should lead us to the creation of table 1 for EVENT and table 2 for ENROLLMENT 

> Suggestion two: Expressions are the same every now and then depending on the criteria getting qualified. 

### Dashboards
#### RDQA Dashboard
#### RDQA Data Quality Score

