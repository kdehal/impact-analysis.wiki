0. Supported OS: Ubuntu  
  
1. Get a server, it could be a physical machine, or a virtual machine.
_I have been testing with aws EC2 instances_

1a. configure the hostname of the server:  
```
sudo hostnamectl set-hostname newNameHere
```
  
2. Download installation and configuration files:  
`git clone https://github.com/kdehal/impact-analysis.git`

3. Allow the script to execute  
```
cd impact-analysis
chmod +x install.sh
```

4. (TODO) update the credentials.txt file with windchill account and database account  
update the systemConfig.json with the windchill server address  

5. Run the installer with the IP Address or Hostname of your server  
`./install.sh 555.55.55.5555`
or
`./install.sh impact.affinityplm.com`

6. After a few minutes test if the installation was successful, go to:  
frontend service: http://555.55.55.5555:3000  (TODO add picture)  
backend service: http://555.55.55.5555:8000  (TODO add picture)  