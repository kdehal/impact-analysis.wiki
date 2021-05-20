Once you've verified the default services are working, you can configure them for your environment

1. update **credentials.txt**  
this file contains the username and password used to connect to the mongo database, and the username and password used to connect to the Windchill server.  
For the Mongo username and password, I recommend you change the default values, and create a new username and password.  
For the Windchill username and password, you'll need to use an existing account that has read access to most wtparts and wtdocuments.  
for example:  
```
MongoUsername=mongo_admin
MongoPassword=super!random*password&@Qb&SWCgeeTL7EX5zAvtx5%Kks89LcjzyKqX4dd*f7Es
WindchillUsername=impact_admin
WindchillPassword=very$random#password)SYR3Die46fcMUmJt!Lv95UyWxaEPCeSz&Ao*r$!@6NDk
```
once credentials.txt has been updated, you'll need to save it again as a docker secret:
```
sudo docker secret create credentials credentials.txt
```

2.update **docker-compose-swarm.yml**  
you'll need to update the mongo username and password  
for example:  
```
mongo:
      image: mongo
      ports:
        - "27017:27017"
      environment:
        MONGO_INITDB_ROOT_USERNAME: "mongo_admin"
        MONGO_INITDB_ROOT_PASSWORD: "super!random*password&@Qb&SWCgeeTL7EX5zAvtx5%Kks89LcjzyKqX4dd*f7Es"
```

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







