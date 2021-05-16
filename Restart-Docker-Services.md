Once you've made your system configuration changes, you'll need to restart your docker services for them to take effect.  
To do that, run the following commands:  

Remove the existing services (note, this will remove any data in your database):  
```
sudo docker stack rm impact
```

To create new services:  
```
sudo docker stack deploy --compose-file docker-compose-swarm.yml impact
```

If you want to keep your database intact, but just update your frontend/backend services, use the following commands:  
```
sudo docker service scale impact_backend=0
sudo docker service scale impact_backend=1
sudo docker service scale impact_frontend=0
sudo docker service scale impact_frontend=1
```