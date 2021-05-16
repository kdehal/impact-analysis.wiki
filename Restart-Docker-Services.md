Once you've made your system configuration changes, you'll need to restart your docker services for them to take effect.  
To do that, run the following commands:  

Remove the existing services:  
`sudo docker stack rm impact`

To create new services:  
`sudo docker stack deploy --compose-file docker-compose-swarm.yml impact`