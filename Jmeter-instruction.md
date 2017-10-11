# Step by step installation Apache JMeter
### Installing Java
The installation of JMeter on Ubuntu requires prior installation of JAVA.  
 
### Installing Apache JMeter.
After ensuring the presence of Java in your system, download the latest stable version of Apache JMeter from Apache JMeter download page. 

`wget http://redrockdigimark.com/apachemirror//jmeter/binaries/apache-jmeter-3.3.tgz`

Now, use the following command to extract the downloaded JMeter file. 

`tar -xf apache-jmeter-3.3.tgz`

Once it is downloaded, change its directory to apache-jmeter-3.3 > bin

`cd apache-jmeter-3.3/bin/`

### Jmeter Client instructions

**Settings before running**
1. Open jmeter.properties file in a text editor
2. Edit the line “#remote_hosts=127.0.0.1”
3. Add the IP address. For example, if I have jmeter server running on 192.168.0.10, 11, 12 and 13 the entry would like like this: remote_hosts=192.168.0.10,192.168.0.11,192.168.0.12,192.168.0.13

**Running Jmeter(client side)**

Go to jmeter/bin directory and run:

`./jmeter -Djava.rmi.server.hostname={client's IP}`

For example, if client machine have 10.20.10.104 IP, for running jmeter you should follow this:

`./jmeter -Djava.rmi.server.hostname=10.20.10.104`


### Jmeter Server instructions

**Settings before running**
1. Open jmeter.server file in a text editor
2. Add 
`RMI_HOST_DEF=-Djava.rmi.server.hostname=10.20.10.80`

after line:

`#RMI_HOST_DEF=-Djava.rmi.server.hostname=xxx.xxx.xxx.xxx`


**Running Jmeter(server side)**

Go to jmeter/bin directory and run:

`./jmeter-server `