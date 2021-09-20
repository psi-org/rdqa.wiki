# Content

* [Program indicators](#program-indicators)
* [Dashboards](#dashboards)
    * [RDQA - Health Area Scores](#rdqa---health-area-scores)
    * [Health Area Data Verification Score by indicator](#health-area-data-verification-score-by-indicator)
* [Can I modify something?](#can-i-modify-something)
* [What's next?](#whats-next)

# Analytics

This is the last part of the technical manual of the RDQA Program. You will find all program indicators in this manual plus a general overview of the tables that you can create using this program. 

## Program indicators

Program indicators allow to generate calculated fields which can then be used to visualize data within DHIS2 using tables. We do not suggest you to modify program indicators to ensure the program operability, however, if are in need of adding new health areas, please ensure that you also add its respective program indicator. 

<details>
<summary>Program indicators</summary>

|**Name**|**Aggregation Type/**<br>**Analytic Type**|**Expression**|**Filter**|
|-----------|-----------|-----------|-----------|
|1. Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+`<br>`(#{vKV40XCuno0.QHms8PT9aH6}) + (#{vKV40XCuno0.sOi40s2JqKB}) + (#{vKV40XCuno0.Sg6B9cSGTfO}*100) +`<br>`(#{vKV40XCuno0.jJcDCaPqZwH}*100) + (#{vKV40XCuno0.CzfIL9uW9EH}*100) +`<br>`#{vKV40XCuno0.jWWgAo2rkHo})/7)`<br>` +((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))`<br>`+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))`<br>`+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))`<br>`+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))`<br>`+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))`<br>`+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))`<br>`+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))`<br>`+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))`<br>`+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))`<br>`+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))`<br>`+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))`<br>`/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},`<br>`#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},`<br>`#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},`<br>`#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},`<br>`#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`||
|2. System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))`<br>`/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`||
|3. Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7`||
|3.1 Availability|Average/Event|`#{vKV40XCuno0.QHms8PT9aH6}`||
|3.2 Completeness|Average/Event|`#{vKV40XCuno0.sOi40s2JqKB}`||
|3.3 Timeliness|Average/Event|`#{vKV40XCuno0.jWWgAo2rkHo}`||
|3.4 Integrity|Average/Event|`#{vKV40XCuno0.jJcDCaPqZwH} * 100`||
|3.5 Confidentiality|Average/Event|`#{vKV40XCuno0.Sg6B9cSGTfO}*100`||
|3.6 Precision|Average/Event|`#{vKV40XCuno0.CzfIL9uW9EH} * 100`||
|3.7 Accuracy|Average/Event|`(#{vKV40XCuno0.RLZAabjkJuH}+#{vKV40XCuno0.SZ2OrnqWHRl}+#{vKV40XCuno0.LMeJ75Bjffa}) / V{value_count}`||
|3.7.1 Source vs. Summary|Average/Event|`#{vKV40XCuno0.RLZAabjkJuH}`||
|3.7.2 Source vs. MIS or donor|Average/Event|`#{vKV40XCuno0.SZ2OrnqWHRl}`||
|3.7.3 Summary vs. MIS or donor|Average/Event|`#{vKV40XCuno0.LMeJ75Bjffa}`||
|PI 1- Number of Assessments conducted|Count/Enrollment|`V{enrollment_count}`||
|PI1.1- Number of Assessments conducted HA2|Count/Enrollment|`V{enrollment_count}`|`A{FHZRRuX1lyN} == 'HA2'`|
|PI1.2- Number of Assessments conducted HA8|Count/Enrollment|`V{enrollment_count}`|`A{FHZRRuX1lyN} == 'HA8'`|
|PI1.3- Number of Assessments conducted HA1|Count/Enrollment|`V{enrollment_count}`|`A{FHZRRuX1lyN} == 'HA1'`|
|PI1.4- Number of Assessments conducted HA4|Count/Enrollment|`V{enrollment_count}`|`A{FHZRRuX1lyN} == 'HA4'`|
|PI1.5- Number of Assessments conducted HA6|Count/Enrollment|`V{enrollment_count}`|`A{FHZRRuX1lyN} == 'HA6'`|
|PI1.6- Number of Assessments conducted HA7|Count/Enrollment|`V{enrollment_count}`|`A{FHZRRuX1lyN} == 'HA7'`|
|PI1.7- Number of Assessments conducted HA3|Count/Enrollment|`V{enrollment_count}`|`A{FHZRRuX1lyN} == 'HA3'`|
|PI1.8- Number of Assessments conducted HA5|Count/Enrollment|`V{enrollment_count}`|`A{FHZRRuX1lyN} == 'HA8'`|
|PI2.1 HA2 Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7) + ((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`|`A{FHZRRuX1lyN} == 'HA2'`|
|PI2.2 HA8 Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7) + ((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`|`A{FHZRRuX1lyN} == 'HA8'`|
|PI2.3 HA1 Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7) + ((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`|`A{FHZRRuX1lyN} == 'HA1'`|
|PI2.4 HA4 Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7) + ((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`|`A{FHZRRuX1lyN} == 'HA4'`|
|PI2.5 HA6 Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7) + ((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`|`A{FHZRRuX1lyN} == 'HA6'`|
|PI2.6 HA7 Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7) + ((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`|`A{FHZRRuX1lyN} == 'HA7'`|
|PI2.7 HA3 Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7) + ((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`|`A{FHZRRuX1lyN} == 'HA3'`|
|PI2.8 HA5 Overall Data Quality Score|Average/Event|`(((((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH} + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6}) +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100) +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100) +#{vKV40XCuno0.jWWgAo2rkHo})/7) + ((((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100))/2`|`A{FHZRRuX1lyN} == 'HA5'`|
|PI3.1 HA2 System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`|`A{FHZRRuX1lyN} == 'HA2'`|
|PI3.2 HA8 System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`|`A{FHZRRuX1lyN} == 'HA8'`|
|PI3.3 HA1 System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`|`A{FHZRRuX1lyN} == 'HA1'`|
|PI3.4 HA4 System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`|`A{FHZRRuX1lyN} == 'HA4'`|
|PI3.5 HA6 System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`|`A{FHZRRuX1lyN} == 'HA6'`|
|PI3.6 HA7 System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`|`A{FHZRRuX1lyN} == 'HA7'`|
|PI3.7 HA3 System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`|`A{FHZRRuX1lyN} == 'HA3'`|
|PI3.8 HA5 System Assessment Score|Average/Event|`(((d2:zing(#{NzAJsKJKDhU.oBxLFCHv7lZ}))+(d2:zing(#{NzAJsKJKDhU.vb1ihS1Gqki}))+(d2:zing(#{NzAJsKJKDhU.a2gNg7bAdHP}))+(d2:zing(#{NzAJsKJKDhU.kVsZd50zVxT}))+(d2:zing(#{NzAJsKJKDhU.RHueZwfjJcq}))+(d2:zing(#{NzAJsKJKDhU.RdgEJJ99xlV}))+(d2:zing(#{NzAJsKJKDhU.tpVfAOmf1fw}))+(d2:zing(#{NzAJsKJKDhU.jVMJnEvKBed}))+(d2:zing(#{NzAJsKJKDhU.H6AQcCopXSx}))+(d2:zing(#{NzAJsKJKDhU.ChO5Q7SxRV9}))+(d2:zing(#{NzAJsKJKDhU.zumApDhgflJ}))+(d2:zing(#{NzAJsKJKDhU.IaMtr6EhTt5}))+(d2:zing(#{NzAJsKJKDhU.AGG1bjLUfaF}))+(d2:zing(#{NzAJsKJKDhU.yPrkCOwPN34}))+(d2:zing(#{NzAJsKJKDhU.mfdzfMjp5qK}))+(d2:zing(#{NzAJsKJKDhU.T5nBUYHFjdK}))+(d2:zing(#{NzAJsKJKDhU.aTc2qJNg9Ln})))/(d2:zpvc(#{NzAJsKJKDhU.oBxLFCHv7lZ},#{NzAJsKJKDhU.vb1ihS1Gqki},#{NzAJsKJKDhU.a2gNg7bAdHP},#{NzAJsKJKDhU.kVsZd50zVxT},#{NzAJsKJKDhU.RHueZwfjJcq},#{NzAJsKJKDhU.RdgEJJ99xlV},#{NzAJsKJKDhU.tpVfAOmf1fw},#{NzAJsKJKDhU.jVMJnEvKBed},#{NzAJsKJKDhU.H6AQcCopXSx},#{NzAJsKJKDhU.ChO5Q7SxRV9},#{NzAJsKJKDhU.zumApDhgflJ},#{NzAJsKJKDhU.IaMtr6EhTt5},#{NzAJsKJKDhU.AGG1bjLUfaF},#{NzAJsKJKDhU.yPrkCOwPN34},#{NzAJsKJKDhU.mfdzfMjp5qK},#{NzAJsKJKDhU.T5nBUYHFjdK},#{NzAJsKJKDhU.aTc2qJNg9Ln})))*100`|`A{FHZRRuX1lyN} == 'HA7'`|
|PI4.1 HA2 Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH}`<br>` + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6})`<br>` +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100)`<br>` +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100)`<br>` +#{vKV40XCuno0.jWWgAo2rkHo})/7`|`A{FHZRRuX1lyN} == 'HA2'`|
|PI4.2 HA8 Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH}`<br>` + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6})`<br>` +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100)`<br>` +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100)`<br>` +#{vKV40XCuno0.jWWgAo2rkHo})/7`|`A{FHZRRuX1lyN} == 'HA8'`|
|PI4.3 HA1 Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH}`<br>` + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6})`<br>` +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100)`<br>` +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100)`<br>` +#{vKV40XCuno0.jWWgAo2rkHo})/7`|`A{FHZRRuX1lyN} == 'HA1'`|
|PI4.4 HA4 Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH}`<br>` + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6})`<br>` +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100)`<br>` +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100)`<br>` +#{vKV40XCuno0.jWWgAo2rkHo})/7`|`A{FHZRRuX1lyN} == 'HA4'`|
|PI4.5 HA6 Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH}`<br>` + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6})`<br>` +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100)`<br>` +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100)`<br>` +#{vKV40XCuno0.jWWgAo2rkHo})/7`|`A{FHZRRuX1lyN} == 'HA6'`|
|PI4.6 HA7 Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH}`<br>` + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6})`<br>` +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100)`<br>` +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100)`<br>` +#{vKV40XCuno0.jWWgAo2rkHo})/7`|`A{FHZRRuX1lyN} == 'HA7'`|
|PI4.7 HA3 Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH}`<br>` + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6})`<br>` +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100)`<br>` +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100)`<br>` +#{vKV40XCuno0.jWWgAo2rkHo})/7`|`A{FHZRRuX1lyN} == 'HA3'`|
|PI4.8 HA5 Overall Data Verification Score|Average/Event|`(((#{vKV40XCuno0.SZ2OrnqWHRl} + #{vKV40XCuno0.RLZAabjkJuH}`<br>` + #{vKV40XCuno0.LMeJ75Bjffa})/3)+(#{vKV40XCuno0.QHms8PT9aH6})`<br>` +(#{vKV40XCuno0.sOi40s2JqKB}) +(#{vKV40XCuno0.Sg6B9cSGTfO}*100)`<br>` +(#{vKV40XCuno0.jJcDCaPqZwH}*100) +(#{vKV40XCuno0.CzfIL9uW9EH}*100)`<br>` +#{vKV40XCuno0.jWWgAo2rkHo})/7`|`A{FHZRRuX1lyN} == 'HA5'`|

</details>

[Back to the top](#content)

# Dashboards

This section includes pivot tables that you need to create your own dashboard. To perform these dashboards we created new organisation units intended to work as examples, for real projects, please use your own organisation units.

## RDQA Dashboard

Within this RDQA Dashboard section, you will find a quick overview of the number of assessments performed during a time period, disaggregated by location, health area, projects and donors. The following pivot tables were constructed using the Events Reports App and The Data Visualizer App within DHIS2. We will indicate which one was used. 

Also, it is worth to mention that the periods are modified depending on the period the data was acquired, on this technical manual, we have included randomized data during the periods of June and July of 2021. Also, organisation units were created along the way to serve as examples, please consider using your own organisation units to ensure data appears within DHIS2 accordingly. 

### RDQA - Number of assessments conducted per country

<details>
<summary> Configuration </summary>

This is performed through the Events Reports App. 

Table style: Pivot table

Output type: Event

Table Layout
|**Reporter Filter**|**Column dimensions**|**Row dimensions**|**Value**|
|---------|---------|---------|---------|
|None|Periods|Organisation units|**Aggregation:** Number of events<br>**Time field:** Event date<br>**Org unit field:** Event org unit|

Results: 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/AssessmentCountryLevelV1.png"/>
</span>

> It is worth to mention that no Data Elements, Indicators or Program Indicators are used to set this table. 

</details>

### RDQA - Number of assessments conducted per health area

<details>
<summary> Configuration </summary>

This is performed through the Events Reports App. 

Table style: Pivot table

Output type: Enrollment

Table Layout
|**Reporter Filter**|**Column dimensions**|**Row dimensions**|**Value**|
|---------|---------|---------|---------|
|Organisation units|Periods|[PA] RDQA - Health Area|**Aggregation:** Number of events<br>**Time field:** Event date<br>**Org unit field:** Event org unit|

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/AssessmentHealthAreaV1.png"/>
</span>

</details>

### RDQA - Overall Data Quality, Data Verification & System Assessment Score

<details>
<summary> Configuration </summary>

This is performed through the Data Visualizer App. 

Table Layout
|**Columns**|**Rows**|**Filter**|
|----------|----------|----------|
|Data|Period|Organisation Unit|

Data elements/Program indicators

|**Element**|**Type**|
|----------|----------|
|1. Overall Data Quality Score|Program indicator|
|2. System Assessment Score|Program indicator|
|3. Overall Data Verification Score|Program indicator|

Results: 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/SystemAssessmentScoreV1.png"/>
</span>

</details>

### RDQA - Overall Data quality score per health area

<details>
<summary> Configuration </summary>

This is performed through the Events Reports App. 

Table style: Line List

Output type: Enrollment

Table Layout
|**Excluded dimensiones**|**Column dimensions**| 
|---------|---------|
|Longitude<br>Latitude|Event date<br>Organisation unit<br>[PA] RDQA - Health Area<br>[PI] 1. Overall Data Quality Score<br>[PI] 2. System Assessment Score<br> [PI] 3. Overall Data Verification Score| 

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/OverallDataQualityHealthAreaV1.png"/>
</span>

</details>

### RDQA - Data verification score per Indicator & Donor

<details>
<summary> Configuration </summary>

This is performed through the Events Reports App. 

Table style: Line List

Output type: Enrollment

Table Layout
|**Excluded dimensiones**|**Column dimensions**| 
|---------|---------|
|Longitude<br>Latitude|Event date<br>Organisation unit<br>[DE] RDQA - Accuracy - Accuracy<br>[DE] RDQA - Availability - % of available docs<br>[DE] RDQA - Completeness - % of completed docs<br>[DE] RDQA - Timeliness - ReportsOnTime<br>[DE] RDQA - Integrity - Data<br>[DE] RDQA - Confidentiality - Data<br>[DE] RDQA - Precision - Data<br>[DE] RDQA - Precision - Data<br>[DE] RDQA - Indicator - Indicator<br>[DE] RDQA - Donor List|

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/DataVerificationScoreDonorIndicatorV1.png"/>
</span>

</details>

[Back to the top](#content)

## RDQA Data Quality Score, Data Verification & M&E Systems Assessment

The Data Visualizer App within DHIS2 is utilized to create the following tables.

## RDQA - Health Area Scores

The Health Area Scores provide a quick overview of the data quality, system assessment and data verification score calculated within the RDQA Program while capturing the data and completing each event. 

### RDQA - Health Area 1 Scores

<details>

<summary>Configuration</summary>


Table configuration

|**Columns**|**Rows**|**Filter**|
|----------|----------|----------|
|Data|Organisation Unit|Period|

Data elements/Program indicators

|**Element**|**Type**|
|----------|----------|
|HA1 Overall Data Quality Score|Indicator|
|PI3.3 HA1 System Assessment Score|Program indicator|
|PI4.3 HA1 Overall Data Verification Score|Program indicator|

Results: 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/HA1%20DQS.png"/>
</span>

</details>

### RDQA - Health Area 2 Scores

<details>

<summary>Configuration</summary>


Table configuration

|**Columns**|**Rows**|**Filter**|
|----------|----------|----------|
|Data|Organisation Unit|Period|

Data elements/Program indicators

|**Element**|**Type**|
|----------|----------|
|HA2 Overall Data Quality Score|Indicator|
|PI3.1 HA2 System Assessment Score|Program indicator|
|PI4.1 HA2 Overall Data Verification Score|Program indicator|

Results: 

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/HA2%20DQS.png"/>
</span>

</details>

All other Health Area Score are built using the same configuration, however, it is important to change the Element based in the Health Area you are going to work with. 

[Back to the top](#content)

## Health Area Data Verification Score by indicator

In this section of the RDQA Dashboard, you find the verification score divided on all the areas the RDQA program grades. This includes accuracy, availability, completeness and other of the data within your organisation. 

As oppose to the Health Area Scores which utilize the Data Visualizer App, the verification score by indicator utilizes the Event Reports. For projects of your own, modify your Organisation Units and Health Areas based on your needs. 

### RDQA - Accuracy by indicator

<details>
<summary>Breakdown</summary>

Table Style: Pivot table

Output type: Event

Layout
|**Column dimensions**|**Row dimensions**|**Value**|**Aggregation type**|
|---------|---------|---------|---------|
|Organisation units/<br>Periods|[DE] RDQA - Indicator - Indicator|Aggregation:<br>[DE] RDQA - Accuracy - Accuracy|Average|  

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/Accuracy%20v1.png"/>
</span>

</details>

### RDQA - Availability  by indicator

<details>
<summary>Breakdown</summary>


Table Style: Pivot table

Output type: Event

Layout
|**Column dimensions**|**Row dimensions**|**Value**|**Aggregation type**|
|---------|---------|---------|---------|
|Organisation units/<br>Periods|[DE] RDQA - Indicator - Indicator|Aggregation:<br>[DE]RDQA - Availability - % of available|Average|

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/Availability%20v1.png"/>
</span>

</details>

### RDQA - Completeness by indicator

<details>
<summary>Breakdown</summary>


Table Style: Pivot table

Output type: Event

Layout
|**Column dimensions**|**Row dimensions**|**Value**|**Aggregation type**|
|---------|---------|---------|---------|
|Organisation units/<br>Periods|[DE] RDQA - Indicator - Indicator|Aggregation:<br>[DE]RDQA - Completeness - % of completed docs|Average|    

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/Completeness%20v1.png"/>
</span>

</details>

### RDQA - Timeliness by indicator

<details>
<summary>Breakdown</summary>


Table Style: Pivot table

Output type: Event

Layout
|**Column dimensions**|**Row dimensions**|**Value**|**Aggregation type**|
|---------|---------|---------|---------|
|Organisation units/<br>Periods|[DE] RDQA - Indicator - Indicator|Aggregation:<br>[DE]RDQA - Timeliness - ReportsOnTime|Average|

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/Timeliness%20v1.png"/>
</span>

</details>

### RDQA - Precision by indicator

<details>
<summary>Breakdown</summary>


Table Style: Pivot table

Output type: Event

Layout
|**Column dimensions**|**Row dimensions**|**Value**|**Aggregation type**|
|---------|---------|---------|---------|
|Organisation units/<br>Periods|[DE] RDQA - Indicator - Indicator|Aggregation:<br>[DE]RDQA - Precision - Data|Average|

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/Precision%20v1.png"/>
</span>

</details>

### RDQA - Integrity by indicator

<details>
<summary>Breakdown</summary>


Table Style: Pivot table

Output type: Event

Layout
|**Column dimensions**|**Row dimensions**|**Value**|**Aggregation type**|
|---------|---------|---------|---------|
|Organisation units/<br>Periods|[DE] RDQA - Indicator - Indicator|Aggregation:<br>[DE]RDQA - Integrity - Data|Average|

Results:

<span style="clear: both;width: 100%;box-sizing: border-box;">
    <!-- Your image -->
    <img src="https://github.com/psi-mis/rdqa/blob/main/Images/Technical%20Manual/Integrity%20v1.png"/>
</span>

</details>

[Back to the top](#content)

# Can I modify something?

We provide the basic on how to set up the RDQA Program, for changes we suggest you to check the following insights:

1. If you decide to change the name of any Health Area (coded "HA"), as long as you keep the same code, the program will work as intended. 
2. If you add a new Health Area, thus a new code, please ensure to add its respective program rule and program indicator.  You can always visit our [Metadata management](https://github.com/psi-mis/rdqa/wiki/Metadata-management) guide for instructions. 

[Back to the top](#content)

# What's next?

Now that you are done with the technical manual all that is left is to modify the program in order to meets all of your requirements. To learn more please visit our [Metadata management](https://github.com/psi-mis/rdqa/wiki/Metadata-management).

Also, to learn how to install the program successfully, please look at our [Installation manual](https://github.com/psi-mis/rdqa/wiki/Installation-Manual).

[Back to the top](#content)