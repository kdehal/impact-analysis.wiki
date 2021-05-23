Once you've verified the default services are working, you can configure them for your environment

3. update **configurations/systemConfig.json**  
In this file, you'll need to update the Windchill serverAddress, replace the existing URL with the URL for your server.  
Second, you'll need to provide the default View for your wtparts, for a fresh Windchill Installation, it is 'Design' but you might have changed it.  
for example:  
```"windchill":{
        "serverAddress":"http://windchill.mycompany.com/Windchill",
        "PartView":"Engineering"
    }
```
4. Update **revisionIndex.txt**  
	In this file, you'll need to list the available revisions for your wtparts and documents in sequential order. This is used to calculate the latest Released revision.

5. Update **stateIndex.txt**  
In this file, you'll need to list the internal names of the valid release states in sequential order. This is used to calculate the latestReleased revision.  

6.  Update **extractionTemplate.json**  
This file is used to automatically build impact records whenever a part or document gets released in your windchill system.
We will come back to this file in LIST GUIDE HERE







