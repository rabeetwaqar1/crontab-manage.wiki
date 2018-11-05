Welcome to the crontab-manage wiki!

**Project structure**

* app.js is the main file will be present on root, this file will run all the other files
* routes.js consist of all the api and view routes present at root of the folder
* all the controllers are present in controllers folder
* ansible playbooks, scripts and data are present inside controllers folder with respect to the controllers name
* views are present at root folder
* public folder is present at the root folder
* after deployment your scripts and text file will be present inside /opt folder at server
* your logs will be written on /var/log folder for ubuntu and /etc/httpd/logs
* make your ansible hosts file written which will be present inside /etc/ansible/hosts

**Configuration**


# note
**Cron watcher which will be deployed to servers is written in php and will expect `PHP` and `CURL` to be installed on servers**


# setup
$ `npm install`  
$ `npm install -g pm2`  
$ `apt install ansible`

# generate ssh-key
Generate ssh-key which will be placed to servers for accessing
  
$ `ssh-keygen`

By default it will create id_rsa.pub inside ~/.ssh/ folder

# config
Change your domain name inside **scripts** folder
cron_watcher.php
replace **mydomain.com** to your domain name where your app will be hosted

**All the global constants are placed in app.js file, change them as you desired**

# run server
pm2 start app.js



