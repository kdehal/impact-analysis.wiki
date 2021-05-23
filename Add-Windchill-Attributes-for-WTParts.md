The next steps walk through the changes you can to make to Windchill's wtparts to help users find the related impact analysis.  

1. Pre-Configured Impact Analysis URL 
On WTParts, create a new calculated attribute with the following syntax:  
```
"http://192.168.1.14:3000/?direction=downstreamimpact&objectType=PART&number="+number+"&revision="+revision
```  

2. Create the Impact Template attribute
Create a reuseable string attribute called ImpactTemplate.  
Create an enumeration called ImpactTemplate, add an entry with an Internal Value of "EngineeringDesign" and Display Value of "Engineering Design".  
On WTParts, create a new global attribute called ImpactTemplate, and add the ImpactTemplate enumeration


