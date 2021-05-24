The next steps walk through the changes you can to make to Windchill's wtparts to help users find the related impact analysis.  

1. Create the Impact Template attribute:  
* Create an enumeration called ImpactTemplate, add an entry with an Internal Value of "EngineeringDesign" and Display Value of "Engineering Design".  
* Create a reuseable string attribute called ImpactTemplate.  
* On WTParts, create a new global attribute called ImpactTemplate, and add the ImpactTemplate enumeration  
(TODO add image)

2. Pre-Configured Impact Analysis URL 
On WTParts, create a new calculated attribute with the following syntax:  
```
"http://impact.affinityplm.com:3000/?direction=downstreamimpact&objectType=PART&number="+number+"&revision="+revision
```  

3. Enable manually pushing Impact Records
On WTParts, create a new calculated attribute with the following syntax:  
```
"http://impact.affinityplm.com:8000/Windchill/extractImpactInfo/PART/"+number+"/"+revision
``` 