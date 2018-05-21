Written by Nathan Ankomah-Mensah

# Intro 
The main objective of the SmartGlove is to improve the lives of Parkinson’s patients through Wearable Technology. One of the biggest issues of the disease is the patient's’ relationships with their doctors’, including their difficulties in commuting to and from appointments. The lab is developing a glove that uses the IoT to track data from the comfort of patients’ homes while sending data to a fog for their doctor to monitor. “Kaya” is our fog, and is where we focused on making sure the collected data from the glove reaches the doctor while giving the doctor easy access to that said data. To do this we need software and hardware that will able to support the requirements of smart gloves so that it processes data quickly and accurately. It would also need to be easy to duplicate so it can be deployed on others computers. Lastly, it would need to be secure in order to protect information about the patient. 
Operating System 
For demos of the SmartGlove we use a Dell tower called dpt, that has Intel Xeon E5 Processor operating at a clock of 100MHz. The computer specs allow, trial and errors as we continue to learn about how we should go about our networking setup. For the operating system, we chose Ubuntu 16.04 over other Linux distribution like CentOS is because it’s rich documentation, active community and tutorials available online that will make it easier for someone to pick up the work that someone may leave off. The OS firewall allows only port 1194 for our VPN at the moment.  

# Container 
Within our lab computer, we have created a “container”, a container is image or copy of an operating system that can store various software like a standard operating system, however, can be used to quickly deploy copies of itself. Within that container that we have named “squirrel” is the start of our software setup which will include a LAMP stack, with Spark that has a Zinc dependency to improve runtime, all within Maven server. The LAMP stack is a group of open source software that is installed together to allow a server to host web application. Maven is used to on top of Apache in order to keep track of our dependency. Spark is used to process our data that coming from the smart glove.

# VPN
Within the container, we will be storing all the information that the smart glove app is sending, however, there is still a risk of unwanted third party peering into the data that’s being steam in our host server. This risk would not only reveal information about the patient but could ruin patient to doctor relationship. To prevent this issue we use OpenVPN, an open-source software application that implements a virtual private network (VPN). This will allow a secure point-to-point or in our case a patient-to-doctor connection for data to steam. OpenVPN gives us the option of choosing between UDP and TCP on the transport layer of our setup, we ultimately have chosen TCP. The reason we chose TCP over UDP is because to send data to an application using TCP, you have to first establish a connection between the host and the client rather than UDP that has no connection, this prevents the loss of packets or data between the client and host, which invaluable as we need data integrity. OpenVPN is the only application allow through our firewall. 

***

# Appendix

***

## Container Guide
The first is to give yourself rights to access the container management task by adding yourself to the lxd group 

host `$ sudo usermod --append --groups lxd nathan`

Next to install the container 

host `$ sudo apt-get update`
host `$ sudo apt-get install zfsutils-linux`

After the install is done, initialization the LXD process 

host `sudo lxd init` 

Go through the option by clicking enter, to go through the process until you to the Package configuration. Accept the default values and select yes until you’re asked about IPv6, that’s when you want to select No. 

To create an container use this command 

host `$ lxc launch ubuntu:x webserver`


Ubuntu:x is a synonymous to Ubuntu: 16.04, webserver is the name of the container. 
This command will give you a list of all containers running, you should see web server running.  

host `$ lxc list`

To access an container use this command 

host `$ lxc exec webserver -- sudo --login --user ubuntu`
ubuntu@webserver `$` 

To stop or “turn off” a container use this command 

host `$ lxc stop webserver`

Once the container is stopped you may delete it 
host `$ lxc delete web server`

If you have two device with lxd installed you can access a container from another computer is you set your computer  “listening” in order for it to receive a container 

foo `$ lxc config set core.https_address [::]:8443`
foo `$ lxc config set core.trust_password something-secure`
bar `$ lxc config set core.https_address [::]:8443`
bar `$ lxc remote add foo 1.2.3.4`


You can also copy container between hosts using this command

bar `$ lxc copy foo:c1 c2`


***

## Stack Guide 

First step is to install maven

host `$ sudo apt-get update`
host `$ cd /opt/`
host `$ wget http://www-eu.apache.org/dist/maven/maven-3/3.5.2/binaries/apache-maven-3.5.2-bin.tar.gz`
host `$ sudo tar -xvzf apache-maven-3.5.2-bin.tar.gz`
host `$ sudo mv apache-maven-3.5.2 maven`

Then setup environment variables 
host `$sudo nano /etc/profile.d/mavenenv.sh`

Add the following lines 

`export M2_HOME=/opt/maven`
`export PATH=${M2_HOME}/bin:${PATH}`

Then save and close the file and update its permissions, then load the environment variables 

host `$ sudo chmod +x /etc/profile.d/mavenenv.sh`
host `$ sudo source /etc/profile.d/mavenenv.sh`
Next is mySQL 

host `$ sudo apt-get install mysql-server`
host `$ mysql_secure_installation`

You will be given the option to set a password for your database 

Next is Scala

host `$ cd /opt/`
host `$ wget http://www.scala-lang.org/files/archive/scala-2.11.7.deb`
host `$ sudo dpkg -i scala-2.11.7.deb`
host `$ sudo apt-get update`
host `$ sudo apt-get install scala`

SBT is used to compile scala code 

host `$ echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list`
host `$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823`
host `$ sudo apt-get update`
host `$ sudo apt-get install sbt`

To test out scala we can use this command to make a hello world program

host `$ sbt new scala/hello-world.g8`

Once the program has been made you can add Zinc that will improve the compiler speed

host `$ Nano build.sbt`

`libraryDependencies += "org.scala-sbt" %% "zinc" % "1.0.0-X10"`

Finally Spark 

host `$ cd /opt/`
host `$ wget http://d3kbcqa49mib13.cloudfront.net/spark-1.2.0-bin-hadoop2.4.tgz`
host `$ tar -xzvf spark-1.2.0-bin-hadoop2.4.tgz`

Access the file spark folder that you downloaded, and run this command to run python script  

host `$ cd spark-1.2.0-bin-hadoop2.4/`
host `$ ./bin/pyspark foo.py `

***

# VPN Guide
OpenVPN uses a client-to-host where host must be defined then client, so the first step is to install the OpenVPN on the host. For our design, we used Ubuntu 16.04 as the Operating system. 

host `$ sudo apt-get update`
host `$ sudo apt-get install openvpn easy-rsa`

Once the software is on the host server we need to define our Certificate Authority (CA) this is how we make our key that the client will use to access the host server. 


host `$ make-cadir ~/openvpn-ca`
host `$ cd ~/openvpn-ca`
host `$ nano vars`

Within the vars fi,le you will see something like this 

`. . .`
`export KEY_COUNTRY="US"`
`export KEY_PROVINCE="CA"`
`export KEY_CITY="SanFrancisco"`
`export KEY_ORG="Fort-Funston"`
`export KEY_EMAIL="me@myhost.mydomain"`
`export KEY_OU="MyOrganizationalUnit"`
`. . .`

In our design we defined it as this, 

`. . .`
`export KEY_COUNTRY="US"`
`export KEY_PROVINCE="RI"`
`export KEY_CITY="Kingston"`
`export KEY_ORG="WBL"`
`export KEY_EMAIL="nathan_mensah@my.uri.edu"`
`export KEY_OU="WBL"`
`. . .`

After making the CA we need to build it

host `$ ./clean-all`
host `$ ./build-ca`

During the build, you can hit enter in order to confirm the CA details that were previously defined, once this is done we need to make keys for the host and the client.

host `$ ./build-key-server server`
 
You want to type “y” for yes to both questions. Then 

host `$ ./build-dh`
host `$ openvpn --genkey --secret keys/ta.key`

Next is the client key 

host `$ cd ~/openvpn-ca`
host `$ source vars`
host `$ ./build-key client1`

Next copy the files to the OpenVPN Directory 

host `$ cd ~/openvpn-ca/keys`
host `$ sudo cp ca.crt server.crt server.key ta.key dh2048.pem /etc/openvpn`
host `$ gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz | sudo tee /etc/openvpn/server.conf`

Then adjust the OpenVPN client key 

`key-direction 0`
`cipher AES-128-CBC`
`auth SHA256`
`user nobody`
`group nogroup`

Change the the protocol to tcp 
`proto tcp`

Next we want IP Forwarding 
host `$ sudo nano /etc/sysctl.conf`

Within the config file remove the “#” next to net.ipv4.ip.forward=1
`net.ipv4.ip.forward=1`

Then to read the file for the current session use this command
host `$ sudo sysctl -p`  

Adjust the UFW Rules to allow connection through the firewall. 
host `$ iproute | grep default` 

The output should look 

`default via 203.0.113.1 dev wlp11s0  proto static  metric 600`

Our output looked like this 

`default via 131.128.51.245 dev enp0s25` 

Then

host `$ sudo nano /etc/ufw/before.rules`

And add 

`# START OPENVPN RULES`
`# NAT table rules`
`*nat`
`:POSTROUTING ACCEPT [0:0] `
`# Allow traffic from OpenVPN client to wlp11s0 (change to the interface you discovered!)`
`-A POSTROUTING -s 10.8.0.0/8 -o wlp11s0 -j MASQUERADE`
`COMMIT`
`# END OPENVPN RULES`

In our case it look like this 

`# START OPENVPN RULES`
`# NAT table rules`
`*nat`
`:POSTROUTING ACCEPT [0:0] `
`# Allow traffic from OpenVPN client to wlp11s0 (change to the interface you discovered!)`
`-A POSTROUTING -s 10.8.0.0/8 -o enp0s25 -j MASQUERADE`
`COMMIT`
`# END OPENVPN RULES`

Next run this command and update the following policy

host `$ sudo nano /etc/default/ufw`

`DEFAULT_FORWARD_POLICY="ACCEPT"`

`Now to open the port on your firewall`

`host$ sudo ufw allow 1194/tcp`
`host$ sudo ufw allow OpenSSH`
`host$ sudo ufw disable`
`host$ sudo ufw enable`

Now that the set up is done, we’re now able to start up our vpn. 

host `$ sudo systemctl start openvpn@server`
host `$ sudo systemctl status openvpn@server`

You should see the Active status is running. Now we can run this command so it runs on startup.

host `$ sudo systemctl enable openvpn@server`

Now we have to finish our client configuration
 
host `$ mkdir  -p ~/client-configs/files`
host `$ chmod 700 ~/client-configs/files`
host `$ cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf ~/client-configs/base.conf`
host `$ nano ~/client-configs/base.conf`

Within the base configuration file replace the server_IP_address with the ip of the server and uncomment ca ca.crt, cert client.crt, key client.key and add the other red text

`remote server_IP_address 1194`
`proto tcp `
`user nobody`
`group nogroup`
`ca ca.crt`
`cert client.crt`
`key client.key`
`cipher AES-128-CBC`
`auth SHA256`
`key-direction 1`
`# script-security 2`
`# up /etc/openvpn/update-resolv-conf`
`# down /etc/openvpn/update-resolv-conf`

Then make a configuration paste the following script

host `$ nano ~/client-configs/make_config.sh`

`#!/bin/bash`

`# First argument: Client identifier`

`KEY_DIR=~/openvpn-ca/keys`
`OUTPUT_DIR=~/client-configs/files`
`BASE_CONFIG=~/client-configs/base.conf`

`cat ${BASE_CONFIG} \`
    `<(echo -e '<ca>') \`
    `${KEY_DIR}/ca.crt \`
    `<(echo -e '</ca>\n<cert>') \`
    `${KEY_DIR}/${1}.crt \`
    `<(echo -e '</cert>\n<key>') \`
    `${KEY_DIR}/${1}.key \`
    `<(echo -e '</key>\n<tls-auth>') \`
    `${KEY_DIR}/ta.key \`
    `<(echo -e '</tls-auth>') \`
    `> ${OUTPUT_DIR}/${1}.ovpn`

Close then make executable 
host `$ chmod 700 ~/client-configs/make_config.sh`

Generate Client Configuration 
host `$ cd ~/client-configs`
host `$ ./make_config.sh client1`

Install the openvpn for the client (container) 

client `$ sudo apt-get update`
client `$ sudo apt-get install openvpn`

Copy the .ovpn file from host to client 

client `$ scp host@host_ip:~/client-configs/files/client1.ovpn ~/`

Edits the .ovpn file on the client side and uncomment the following lines 

`script-security 2`
`up /etc/openvpn/update-resolv-conf`
`down /etc/openvpn/update-resolv-conf`

Save then run 
client `$ sudo openvpn --config client1.ovpn`


System Requirements
* JDK  1.7 (Maven) 
* 8 GB RAM (Spark) 
* 8 CPU Cores (Spark)
* 10 Gigabit Network (Spark) 