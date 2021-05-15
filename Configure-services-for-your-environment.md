Once you've verified the default services are working, you can configure them for your environment

1. update credentials.txt
this file contains the username and password used to connect to the mongo database, and the username and password used to connect to the Windchill server.
For the Mongo username and password, I recommend you change the default values, and create a new username and password
For the Windchill username and password, you'll need to use an existing account that has read access to 
for example:  
`MongoUsername=mongo_admin
MongoPassword=super!random*password&@Qb&SWCgeeTL7EX5zAvtx5%Kks89LcjzyKqX4dd*f7Es
WindchillUsername=wcadmin
WindchillPassword=wcadmin

update docker-compose-swarm.yml

update systemConfig.json:
	update Windchill serverAddress
	update Windchill PartView
	


update revisionIndex.txt
update stateIndex.txt
update extractionTemplate.json


