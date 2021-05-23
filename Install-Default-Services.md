0. Supported OS: Ubuntu  
  
1. Get a server, it could be a physical machine, or a virtual machine.
_I have been testing with aws EC2 instances_

1a. configure the hostname of the server:(for the rest of the guide, I'll be using impact.affinityplm.com)  
```
sudo hostnamectl set-hostname impact.affinityplm.com
```
  
2. Download installation and configuration files:  
`git clone https://github.com/kdehal/impact-analysis.git`

3. Allow the script to execute  
```
cd impact-analysis
chmod +x install.sh
```

4. update the database-credentials.txt file with username and password you want to use with your MongoDatabase  
update the windchill-credentials.txt file with the username and password of the account you want to use to connect to the Windchill Application.    
update the systemConfig.json with the windchill server address, and the default view for WTParts.    

5. Run the installer  
```
./install.sh
```

6. After a few minutes test if the installation was successful, go to:  
frontend service: http://impact.affinityplm.com:3000  (TODO add picture)  
backend service: http://impact.affinityplm.com:8000  (TODO add picture)  