[technical doc](https://docs.google.com/document/d/1y4CQukf1wknLOFw4uxELIvqnms9nMHq7yKUczzfp_dQ/edit#heading=h.tu5dttrwibh5)

# Technical documentation

## RDQA Excel Templates 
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

|**Name**|**Value type**|**Options**|**Code per option**|
|------------|-----------|-----------|-----------|
|RDQA - Health Areas|Text|FP<br>HIV<br>Hypertension<br>IMCI<br>Malaria<br>Sanitation<br>Safe Motherhood<br>TB|FP<br>HIV<br>HT<br>IMCI<br>MAL<br>S<br>SM<br>TB|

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

|**Name**|**Options**|**Code per option**|**Type**|
|------------|-----------|-----------|-----------|
|RDQA - Indicators|FP Services - # receiving oral contraceptive pills - POP<br>FP Services - # receiving oral contraceptive pills - COC<br>FP Services - # receiving emergency contraceptive pills - ECP<br>FP Services - # receiving injectable (IM)<br>FP Services - # receiving injectable (SC)<br>FP Services - # receiving male condoms<br>FP Services - # receiving female condoms<br>FP Services - # receiving Natural FP<br>FP Services - # receiving implants<br>FP Services - # receiving IUCD<br>FP Services - # receiving BTL<br>FP Services - # receiving Vasectomy<br>FP Services - # adolescents receiving services<br>FP Services - # 15-19 married adolescents counseled<br>FP Services - # of FP adopters<br>FP - Demand Creation - # CHWs/ IPC Agents creating demand for FP<br>FP - Demand Creation - #  referrals issued<br>FP - Demand Creation - # effective referrals<br>FP - Outreach - # visits to mobile outreach teams by clients <15 years<br>FP - Outreach - # visits to mobile outreach teams by clients  15 - 19 years<br>FP - Outreach - # visits to mobile outreach teams by clients > 19 years<br>FP - # of integrated outreach clinics conducted<br>FP - Other<br>HIV - HTS - # tested  (HTS TST)<br>HIV - PMTCT - # with known HIV status (PMTCT STAT)<br>HIV - PMTCT - # with known HIV+ status (PMTCT STAT POS)<br>HIV - PMTCT - # HIV+ pregnant women receiving ART (PMTCT ART)<br>HIV - PMTCT - # infants receiving a virologic test (EID)<br>HIV - ART - # newly enrolled on ART (TX NEW)<br>HIV - ART - # currently receiving ART (TX CURR)<br>HIV - ART - # restarted on ART (TX RTT)<br>HIV - ART - # ART clients lost to follow up (TX ML)<br>HIV - ART - # ART clients with a suppressed viral load result (TX PVLS)<br>HIV - ART - # starting TB Treatment (TX TB)<br>HIV - HTS  - # tested positive<br>HIV - ART - # with a Viral Load Result within the past 12 months (TX VL)<br>HIV - VMMC - # males circumcised (VMMC CIRC)<br>HIV - PrEP - # recieving oral PrEP (PrEP_CURR)<br>HIV - PrEP - # newly enrolled on oral PrEP (PrEP NEW)<br>HIV - PREV - # Priority populations reached (PP PREV)<br>HIV - PREV - # Key Populations Reached (KP PREV)<br>HIV - PREV - # recieving Gender Based Violence care (GEND GBV)<br>HIV - OVC - # OVC Served (OVC SERV)<br>HIV - TB - # TB patients newly initiated on ART (TB ART)<br>HIV - TB - # completing TB Preventative Treatment (TB PREV)<br>HIV - HTS  - # newly diagnosed HIV positive (HTS RECENT)<br>HIV - TB  - # TB cases with documented HIV test results (TB STAT)<br>HIV - PREV - # AGYW who have started the primary DREAMS package (AGWY PREV)<br>HIV - PREV - # AGYW completing the primary DREAMS package (AGWY PREV)<br>HIV - CXCA - # HIV+ women on ART screened for cervical cancer (CXCA SCRN)<br>HIV - CXCA - # HIV+ women (15+) on ART (CXCA SCRN)<br>HIV - CXCA - # cervical cancer screen positive women receiving cervical cancer treatment (CXCA TX)<br>HIV - CXCA - # cervical cancer screen positive women eligible for cervical cancer treatment (CXCA TX)<br>HIV - HTS  -  # clients with confirmed ART initiation (LINK)<br>HIV - HTS  - # index testing contacts elicited<br>HIV - HTS  - # offered Index Testing Services<br>HIV - HTS  - # tested using Index testing services<br>HIV - HTS - # tested positive using Index testing services<br>HIV - HTS - # Self-Test kits distributed (HTS SELF)<br>HIV - Other<br>Hypertension - # new individuals screened for hypertension<br>Hypertension - # with raised blood pressure<br>Hypertension - # diagnosed and enrolled to hypertension care<br>Hypertension - # with controlled blood pressure at 6 months<br>Hypertension - Other<br>IMCI - # treated for Malaria<br>IMCI - # treated for Pneumonia<br>IMCI - # treated for Diarrhoea<br>IMCI - # treated for Diarrhoea with ORS/Zinc<br>IMCI - # treated for Diarrhoea with ORS only<br>IMCI - Other<br>Malaria - Case Management - # confirmed malaria cases that received first-line antimalarial treatment at a private health facility (CM2c)<br>Malaria - Case Management - # confirmed malaria cases at a public health facility (CM2c)<br>Malaria - LLIN - # distributed to Pregnant Women<br>Malaria - LLIN - # distributed to Under 1's<br>Malaria - RDT - # testing negative<br>|FP43<br>FP44<br>FP45<br>FP46<br>FP47<br>FP48<br>FP49<br>FP50<br>FP51<br>FP52<br>FP53<br>FP54<br>FP55<br>FP56<br>FP57<br>FP58<br>FP59<br>FP60<br>FP61<br>FP62<br>FP63<br>FP80<br>FPOth<br>HIV1<br>HIV10<br>HIV11<br>HIV12<br>HIV13<br>HIV14<br>HIV15<br>HIV16<br>HIV17<br>HIV18<br>HIV19<br>HIV2<br>HIV20<br>HIV21<br>HIV22<br>HIV23<br>HIV24<br>HIV25<br>HIV26<br>HIV27<br>HIV28<br>HIV29<br>HIV3<br>HIV30<br>HIV31<br>HIV32<br>HIV33<br>HIV34<br>HIV35<br>HIV36<br>HIV4<br>HIV5<br>HIV6<br>HIV7<br>HIV8<br>HIV9<br>HIVOth<br>HTS76<br>HTS77<br>HTS78<br>HTS79<br>HTSOth<br>IMCI64<br>IMCI65<br>IMCI66<br>IMCI67<br>IMCI68<br>IMCIOth<br>MAL100<br>MAL101<br>MAL102<br>MAL103<br>MAL81<br>|Text|


### Option set v 2.0

> The following table has the same information but it is much easier to determine what code goes with each name. 

#### RDQA - Indicators

Value type: Text

|**Option**|**Code**|
|------------|-----------|
|FP Services - # receiving oral contraceptive pills - POP|FP43|
|FP Services - # receiving oral contraceptive pills - COC|FP44|
|FP Services - # receiving emergency contraceptive pills - ECP|FP45|
|FP Services - # receiving injectable (IM)|FP46|
|FP Services - # receiving injectable (SC)|FP47|
|FP Services - # receiving male condoms|FP48|
|FP Services - # receiving female condoms|FP49|
|FP Services - # receiving Natural FP|FP50|
|FP Services - # receiving implants|FP51|
|FP Services - # receiving IUCD|FP52|
|FP Services - # receiving BTL|FP53|
|FP Services - # receiving Vasectomy|FP54|
|FP Services - # adolescents receiving services|FP55|
|FP Services - # 15-19 married adolescents counseled|FP56|
|FP Services - # of FP adopters|FP57|
|FP - Demand Creation - # CHWs/ IPC Agents creating demand for FP|FP58|
|FP - Demand Creation - # referrals issued|FP59|
|FP - Demand Creation - # effective referrals|FP60|
|FP - Outreach - # visits to mobile outreach teams by clients <15 years|FP61|
|FP - Outreach - # visits to mobile outreach teams by clients 15 - 19 years|FP62|
|FP - Outreach - # visits to mobile outreach teams by clients > 19 years|FP63|
|FP - # of integrated outreach clinics conducted|FP80|
|FP - Other|FPOth|
|HIV - HTS - # tested (HTS TST)|HIV1|
|HIV - PMTCT - # with known HIV status (PMTCT STAT)|HIV10|
|HIV - PMTCT - # with known HIV+ status (PMTCT STAT POS)|HIV11|
|HIV - PMTCT - # HIV+ pregnant women receiving ART (PMTCT ART)|HIV12|
|HIV - PMTCT - # infants receiving a virologic test (EID)|HIV13|
|HIV - ART - # newly enrolled on ART (TX NEW)|HIV14|
|HIV - ART - # currently receiving ART (TX CURR)|HIV15|
|HIV - ART - # restarted on ART (TX RTT)|HIV16|
|HIV - ART - # ART clients lost to follow up (TX ML)|HIV17|
|HIV - ART - # ART clients with a suppressed viral load result (TX PVLS)|HIV18|
|HIV - ART - # starting TB Treatment (TX TB)|HIV19|
|HIV - HTS - # tested positive|HIV2|
|HIV - ART - # with a Viral Load Result within the past 12 months (TX VL)|HIV20|
|HIV - VMMC - # males circumcised (VMMC CIRC)|HIV21|
|HIV - PrEP - # recieving oral PrEP (PrEP_CURR)|HIV22|
|HIV - PrEP - # newly enrolled on oral PrEP (PrEP NEW)|HIV23|
|HIV - PREV - # Priority populations reached (PP PREV)|HIV24|
|HIV - PREV - # Key Populations Reached (KP PREV)|HIV25|
|HIV - PREV - # recieving Gender Based Violence care (GEND GBV)|HIV26|
|HIV - OVC - # OVC Served (OVC SERV)|HIV27|
|HIV - TB - # TB patients newly initiated on ART (TB ART)|HIV28|
|HIV - TB - # completing TB Preventative Treatment (TB PREV)|HIV29|
|HIV - HTS - # newly diagnosed HIV positive (HTS RECENT)|HIV3|
|HIV - TB - # TB cases with documented HIV test results (TB STAT)|HIV30|
|HIV - PREV - # AGYW who have started the primary DREAMS package (AGWY PREV)|HIV31|
|HIV - PREV - # AGYW completing the primary DREAMS package (AGWY PREV)|HIV32|
|HIV - CXCA - # HIV+ women on ART screened for cervical cancer (CXCA SCRN)|HIV33|
|HIV - CXCA - # HIV+ women (15+) on ART (CXCA SCRN)|HIV34|
|HIV - CXCA - # cervical cancer screen positive women receiving cervical cancer treatment (CXCA TX)|HIV35|
|HIV - CXCA - # cervical cancer screen positive women eligible for cervical cancer treatment (CXCA TX)|HIV36|
|HIV - HTS - # clients with confirmed ART initiation (LINK)|HIV4|
|HIV - HTS - # index testing contacts elicited|HIV5|
|HIV - HTS - # offered Index Testing Services|HIV6|
|HIV - HTS - # tested using Index testing services|HIV7|

Left on IkWO3lAgLbA

### Stage Data Elements

>Before moving forward, we recommend reviewing the [Configuration Manual](https://github.com/psi-mis/rdqa/wiki/Configuration-Manual) article for insights about data element configuration. 

|**Name**|**FormName**|**Value Type**|**Mandatory**|**Option Set**|**Display**|**Section**|
|------------|-----------|-----------|-----------|-----------|-----------|-----------|
|RDQA - Indicator - Indicator 2|Select Indicator|Text|No|RDQA - Indicators|No|Indicator|
|RDQA - Indicator - Other FP|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other HIV|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other Hypertension|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other IMCI|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other Malaria|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other Safe Motherhood|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other Sanitation|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Indicator - Other TB|If other, specify:|Text|No|-|No|Indicator|
|RDQA - Donor List 2 |Select Donor|Text|No|RDQA - Donor List|No|Indicator|
|RDQA - Donor List - Other|Specify Donor:|Text|No|-|No|Indicator|
|RDQA - Project|Select Project|Text|No|RDQA - Project List|No|Indicator|
|RDQA - Project - Other|Select project:|Text|No|-|No|Indicator|
|RDQA - Previous Information|Do you want to copy previous 'Data Verification' information?|Yes/No|No|-|No|Indicator|
|RDQA - Availability - % of available docs|% of available source documents|NUMBER|No|-|No|Availability and Completeness|
|RDQA - Availability - Docs available|Enter number of source documents available:|INTEGER|No|-|No|Availability and Completeness|
|RDQA - Availability - Docs expected|Enter number of expected source documents:|INTEGER|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 2|Attach an image of source documents: Image 1|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 21|Attach an image of source documents: Image 2|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 23|Attach an image of source documents: Image 3|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 24|Attach an image of source documents: Image 4|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Pict 25|Attach an image of source documents: Image 5|IMAGE|No|-|No|Availability and Completeness|
|RDQA - Summary Report Picture|How many images would you like to attach?|TEXT|Yes|RDQA - Images|No|Availability and Completeness|
|RDQA - Completeness - % of completed docs|Attach an image of source documents:|NUMBER|No|-|No|Availability and Completeness|
|RDQA - Completeness - Records complete|Enter number of source documents that have the relevant sections completely filled in:|INTEGER|No|-|No|Availability and Completeness|
|RDQA - Accuracy - Add period 1|Would like to add another period?|BOOLEAN|Yes|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - End of Reporting Period1|End of Reporting Period|Date|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - Start of Reporting Period1|Start of Reporting Period|DATE|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - period1Docs 2|Period 1- Recount from source document|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - period1Platform 2|Period 1- Reported in platform MIS or DHIS2|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - period1Reports 2|Period 1- Reported in Summary report|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 1|
|RDQA - Accuracy - Add period 2|Would like to add another period?|BOOLEAN|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - End of Reporting Period2|End of Reporting Period|Date|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - Start of Reporting Period2|Start of Reporting Period|DATE|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - period2Docs 2|Period 2- Recount from source document|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - period2Platform 2|Period 2- Reported in platform MIS or DHIS2|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - period2Reports 2|Period 2- Reported in Summary report|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 2|
|RDQA - Accuracy - End of Reporting Period3|End of Reporting Period|Date|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - Start of Reporting Period3|Start of Reporting Period|DATE|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - period3Docs 2|Period 3- Recount from source document|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - period3Platform 2|Period 3- Reported in platform MIS or DHIS2|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - period3Reports 2|Period 3- Reported in Summary report|NUMBER|No|-|No|DATA ENTRY - Accuracy - Period 3|
|RDQA - Accuracy - Accuracy|Accuracy|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - DocsvsMISPlatform - Variation 2|Source vs. Donor or MIS (%variation)|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - DocsvsMISPlatform 2|Source vs. Donor or MIS|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - DocsvsSummaryReport - variation 2|Source vs. Summary (%variation)|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - DocsvsSummaryReport 2|Source vs. Summary|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - RecountMISPlatform 2|Numbers reported to Donor or MIS|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - RecountSourceDocs 2|Numbers reported in source document|NUMBER|No|-|No|CALCULATIONS - Accuracy|
|RDQA - Accuracy - RecountSummaryReport 2|Numbers reported in summary report|NUMBER|No|-|No|CALCULATIONS – Accuracy|
|RDQA - Accuracy - SummaryReportsvsMISPlatform - Variation 2|Summary Report vs. Donor or MIS (%variation)|NUMBER|No|-|No|CALCULATIONS – Accuracy|
|RDQA - Accuracy - SummaryReportsvsMISPlatform 2|Summary Report vs. Donor or MIS|NUMBER|No|-|No|CALCULATIONS – Accuracy|
|RDQA - Timeliness - ExpectedSummaryReports 2|Number of expected summary reports|NUMBER|No|-|No|Timeliness|
|RDQA - Timeliness - ReceivedSummaryReports 2|Number reports on time|NUMBER|No|-|No|Timeliness|
|RDQA - Timeliness - ReportsOnTime 2|% of reports received on time. |NUMBER|No|-|No|Timeliness|
|RDQA - Integrity - Data 2|Integrity: Are there unauthorised changes?|NUMBER|No|RDQA - Integrity Checks|No|Integrity, Confidentiality and Precision|
|RDQA - Confidentiality - Data 2|Confidentiality: Client data is protected|NUMBER|No|RDQA - Confidentiality/Precision Checks|No|Integrity, Confidentiality and Precision|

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

### Stage Data Elements
|**Name**|**FormName**|**Value Type**|**Mandatory**|**Option Set**|**Display**|**Section**|
|------------|-----------|-----------|-----------|-----------|-----------|-----------|
|RDQA - Assessment - Assessed Staff|Assessed Staff|LONG_TEXT|No|-|No|Assessment (1/2)|
|RDQA - Assessment - Assessment Team|Assessment Team|LONG_TEXT|No|-|No|Assessment (1/2)|
|RDQA - Assessment - instructions1 2|INSTRUCTIONS TO THE QUALITY OFFICER|LONG_TEXT|No|-|No|Assessment (1/2)|
|RDQA - Assessment - Explain data usage 2|1.9 Staff explain data use correctly|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - Explain indicators 2|1.1 Staff explained indicator correctly|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - Standard tools for services 2|1.2 Standard reporting tools for services|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - Standard tools for stock 2|1.3 Standard reporting tools for stock|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - adequate storage 2|1.12 Adequate and sufficient filing system|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - routine data checks 2|1.6 Staff explains data checks correctly|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - clear instructions 2|1.4 Tool guidance available|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - data handling guide 2|1.10 Documented data handling guidance|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - feedback 2|1.8 Documented feedback to site of reports|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|||| No|RDQA- Assessment||
|RDQA - Assessment - written guidlines 2|1.7 Documented reporting guidelines|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - periodic reports 2|1.5 Documented review of site level reports|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - quality controls 2|1.11 Documented quality controls in place|NUMBER|No|RDQA- Assessment|No|Assessment (1/2)|
|RDQA - Assessment - quality controls database 2|2.3 Passwords in place|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - instructions2 2|INSTRUCTIONS TO THE QUALITY OFFICER|LONG_TEXT|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - quality controls electronic 2|2.2 Digital 1st data entry quality control|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - quality controls paper 2|2.1 Paper to digital entry quality control|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - back-up files 2|2.4 Systems back ups in place|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|
|RDQA - Assessment - written guidance copy 2|2.5 Documented stock management guidance|NUMBER|No|RDQA- Assessment|No|Assessment (2/2)|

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

### Stage Data Elements
|**Name**|**FormName**|**Value Type**|**Mandatory**|**Option Set**|**Display**|**Section**|
|------------|-----------|-----------|-----------|-----------|-----------|-----------|
|RDQA - ActionPlan - ActionPoint 2|Action Point|LONG_TEXT|No||No|-|
|RDQA - ActionPlan - Priority 2|Priority level|TEXT|No|RDQA - Priority level|No|-|
|RDQA - ActionPlan - Status 2|Status|TEXT|No|RDQA – Status|No|-|
|RDQA - ActionPlan - Timeline 2|Timeline|DATE|No||No|-|
|RDQA - ActionPlan - keyIssue 2|Action Item|LONG_TEXT|No||No|-|
|RDQA - ActionPlan - responsible 2|Person(s) responsible|TEXT|No||No|-|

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


### Program Rules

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

