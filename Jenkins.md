### **Installation**

https://www.jenkins.io/doc/book/installing/linux/

### **Unlock Jenkins:**

Browse to http://localhost:8080
From the Jenkins console log output, copy the automatically-generated alphanumeric password
By command:
`sudo cat /var/lib/jenkins/secrets/initialAdminPassword `

### **Publish localnet by using Nginx Reverse Proxy**
* **Set up**: https://www.keycdn.com/support/nginx-reverse-proxy

Command:
`apt-get update`
`apt-get install nginx`

* Once Nginx has been installed, the next step is to disable the default virtual host.
Command: 
`unlink /etc/nginx/sites-enabled/default`

* Create file "reverse-proxy.conf" within the "/etc/nginx/sites-avalable" directory. Set sever name and the port


`server {`
    `access_log /var/log/nginx/reverse-access.log;`
    `error_log /var/log/nginx/reverse-error.log;`
    `server_name jenkins.dfir.vn;`
    `location / {`
        `proxy_pass http://127.0.0.1:8080;`
    `}`
`}`




* Once you've added the appropriate directives to your .conf file, activate it by linking to /sites-enabled/ using the following command.
Command:
`ln -s /etc/nginx/sites-available/reverse-proxy.conf /etc/nginx/sites-enabled/reverse-proxy.conf`

* Lastly, run an Nginx configuration test and restart Nginx
Command:
`service nginx configtest`
`service nginx restart`

### **SSL on the jenking server by using certbot**

https://certbot.eff.org/lets-encrypt/ubuntufocal-nginx.html

### **Install some plug-in**
Install Basic plugs and :
* Amazon ECR plugin
* Amazon Web Services SDK
* Role-based Authorization Strategy (optional)

### **Change Jenkins_home**
* Before changing anything

`sudo service jenkins stop`

* Create a new directory

`mkdir /data/jenkins_home`

* We need to change the ownership of a created directory by using the chown command to change the user and group ownership of the created directory

`sudo chown jenkins:jenkins /data/jenkins_home`

* Copy the content from old Jenkins home directory, /var/lib/jenkins , to the new Jenkins home

`sudo cp -prv /var/lib/jenkins /data/jenkins_home`

* change the Jenkins user home by using the following command.

`sudo usermod -d /data/jenkins_home jenkins`

* Update the new Jenkins home directory path in /etc/default/jenkins

`sudo nano /etc/default/jenkins`

* Scroll down to the **Jenkins home** location and update the new home directory path

* Start the Jenkins service by using the following command.

`sudo service jenkins start`

* Then we need to update the admin password that can be found in a new Jenkins home directory.

`cat /data/jenkins_home/secrets/initialAdminPasword`

* Get the key and insert in login Jenkins server






