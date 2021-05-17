The next steps walk through the changes you can to make to Windchill's wtparts and wtdocuments to help users find the related impact analysis.  

1. Pre-Configured Impact Analysis URL (optional)  
On WTParts, create a new calculated attribute with the following syntax:  
```
"http://192.168.1.14:3000/?direction=downstreamimpact&objectType=PART&number="+number+"&revision="+revision
```  
On WTDocuments, create a new calculated attribute with the following syntax:  
```
"http://192.168.1.14:3000/?direction=upstreamimpact&objectType=DOCUMENT&number="+number+"&revision="+revision
```  

2. Create the Impact Template attribute (required)  
Create a reuseable string attribute called ImpactTemplate.  
Create an enumeration called ImpactTemplate, add "ManufacturingObjects" and "EngineeringDesign".  
On WTParts, create a new reuseable attribute called ImpactTemplate, and add the ImpactTemplate enumeration
On WTDocuments, create a new reuseable attribute called ImpactTemplate, and add the ImpactTemplate enumeration

3.  Create the Required Part BOMs, Required Parts, and Required Documents attributes.(required)  
Create a reuseable attribute called RequiredPartBOMs.  
Create a reuseable attribute called RequiredParts.  
Create a reuseable attribute called RequiredDocuments.  
On WTParts create new reuseable attributes called RequiredPartBOMs, RequiredParts, RequiredDocuments, and disable the Single value criteria.
On WTDocuments create new reuseable attributes called RequiredPartBOMs, RequiredParts, RequiredDocuments, and disable the Single value criteria.


