These are common error messages and likely solutions in case of difficulty running EML-CTS.

## Windows Users receiving LmmSocketClient.java error


![Screenshot 2024-09-27 131644](https://github.com/user-attachments/assets/56967f06-b4aa-46f0-9e3b-95925119ef58)


### Cause
* Your program tried to establish a connection to a server, but the connection was refused. 
* This happens when the server is not accessible to other devices on the same network. Linux/Max users apparently have less restrictions. They handle their network traffic more gracefullly.

### Solution
* Edit the client and system configuration files. Change the binding from 127.0.0.1 to 192.168.x.x (your network IP)  which opens communication to the entire local network, allowing other devices or services to connect, thereby solving your connectivity issue. You *must* do this for both configuration files. 

1. In system, There are 2 objects called market-data and market-report. Each object has 2 variables called multicast-interface and request-address. 
2. In client, There is a object called order entry. There is a variable called address. 

* Change the variable values and bind them from 127.0.0.1 to 192.168.x.x (your network IP).



***


* **java.net.ConnectionException** in LmmSocketClient.java is due to the socket server inside parity-client not responding. Usually this is due to parity-client.jar not starting before eml-cts but might be due to a wrong IP address for binding.

*Solution*: 
Run order is
1. parity-system.jar (with proper config file)
2. parity-client.jar (with proper and coordinated config file; IP address for LMM in some branches)
3. eml-cts.jar (no command line parameters at this time)

In some branches, an explicit IP address for the LMM (or the docker containing it) is on the command line for parity-client. Ensure that the address is correct.

If you have just built parity-client.jar, make sure you're on the dev branch. The master branch of parity-cts DOES NOT CREATE A SOCKET for eml-cts to bind with. *Solution* git checkout dev in your local git repository.

* **Problems builiding parity in Spring Tool Suite 4** usually with a message such as "prerequisites need to be built first", those prerequisites being the **net** and **util** libraries in parity-cts/libraries. This seems to go on indefinitely - you clean only net or util, build, and then try again with the same error.

*Solution*:

We've had some difficulty with this build; the problems may be related to Spring Tool Suite's treatment of Maven POM.xml files. Parity-cts has a top level POM.xml and one for each folder in applications and libraries.

First, [make certain that Maven is properly installed](https://github.com/EnergyMashupLab/eml-cts/wiki/Dependencies-and-Prerequisites). To make sure, try the *mvn* command and if you get not found, ensure that it's in your path.

In a development branch, cd in a shell/terminal window to parity-cts and execute the command
```
mvn package
```
This should properly build all of parity-cts without repeated attempts to build net and util.

* **You see a message that jdbc cannot connect or access**
This takes several forms, but comes when JDBC tries to connect or gain access.  See [how to configure MySQL](https://github.com/EnergyMashupLab/eml-cts/wiki/Running-EML-CTS) in Step 10.

*Solution*

Ensure that your MySQL server is running and is properly configured.

JDBC cannot connect errors are due to the MySQL server not running.

```
Java.sql.SQLException: Access denied for user 'eml'@'localhost' (using password: YES)
```
*Solution*:
Need to set a password for eml@localhost externally from the MYSQL Workbench. The command to do so is as follow:
SET PASSWORD FOR 'eml'@'localhost' = 'capstone@123';

Shows the user, host, and password attempted. Make sure resources/application.properties has the correct user and password and it matches what's been set in the MySQL server. 

One problem (on Windows development systems only) relates to Windows making localhost (the IETF standard) hard to use. One workaround is to got into MySQL Workbench > Administration > User Permissions and change the permissions for user eml to allow connection from any node on your local network. Since most gateway/rounters use Name-Address Translation (NAT) with address of the form 192.168.1.* you can use the MySQL wild card to allow access for user 'eml' from **192.168.1.%**. This also works for typical Docker IP address assignments which are in the same subnet.

* **You see a message including java.lang.NoSuchMethodError: java.nio.ByteBuffer.clear()**
See [Docker Background](https://github.com/EnergyMashupLab/eml-cts/wiki/Docker-Background:-Docker-Configure-and-Run) for details on the
problem and its solution.

*Solution*
Summarized, you're running on a Java 8 Runtime Environment (JVM) but built on a later version. Use appropriate Maven dependencies and/or compiler flags to ensure that you build for Java 8.


* **You see an error including java.net.BindException**
*Solution*:
As with other socket binding issues, verify that the socket IP and Port are correct. Certain versions of parity-client (for docker, but will be part of the main version at some point) take a second parameter, the IP address for eml-cts. For example, with the test Collections
```
java -jar parity-client.jar 127.0.0.1 etc/client0620.conf
```
communicates the IP address for LmeSocketServer for the parity CtsSocketClient to bind


* **Can't find org.agrona**  Due to agrona dependency not found in pom.xml file.

*Solution*:

1. Verify agrona version is compatible with sbe-tool version.
2. select agrona version which is compatible with sbe-tool. we have used agrona version 1.9.0 and sbe-tool version 1.20.4. 
3. Added dependencies in pom.xml file. 
4. Pass valid xml schema. 
5. Try to build project, after build successful, you can see all encoders and decoders generated by sbe-tool jar.

<dependency>
        <groupId>org.agrona</groupId>
 	<artifactId>agrona</artifactId>
 	<version>1.9.0</version>
</dependency>


Below is the link to add sbe-tool mvn dependency

https://github.com/real-logic/simple-binary-encoding/wiki/Sbe-Tool-Maven

* **Tenders are not appearing in parity-client when you type "orders"**
*Solution*:
Ensure that your setup and configuration files are correct and consistent between the parity client and system.

It is **always** an error to use the example.conf files from Parity, as these do not define the instruments that eml-cts uses.

Typical test runs would use client0620.conf and system0620.conf respectively for parity-client and parity-system. The location of those conf files are on the respective
 command lines. If you are using our standard run configuration with June 20 hourly instruments the respective commands are
```
java -jar parity-client.jar 127.0.0.1 etc/client0620.conf
java -jar parity-system.jar etc/system0620.conf
```
The instrument generator script that creates the respective conf files is (presently) in the dev branch at parity-cts/applications/cts-create-instruments/

* **Docker interferes with Wifi not letting user to access the internet**

*Solution*:

A temporary fix was to use the following command to delete the ctsnet network that was created using 
```
docker network rm ctsnet
```
Eventually we will need to use ctsnet as it is used to communicate with the containers created to run eml-cts using Docker. A workaround that was used it to use a personal hotspot or a different network if it affects your wifi.

* **Docker Throws Permissions Error When Trying to Run Docker Commands**
![Docker_Permission_Error](https://user-images.githubusercontent.com/54914479/140587251-03016089-2012-4d01-ae1b-5ddbc7a445df.JPG)

*Solution*:

`sudo <docker_command>`

* **MySQL Fails to Start Using Docker**
![sql-error](https://user-images.githubusercontent.com/54914479/140588263-3cea68ec-afe2-4391-8e41-cee8b086803d.JPG)

*Solution*:

`sudo service mysql stop` then re-run

* **Docker Fails to Build With Java 11**
![Docker_Java11_Error](https://user-images.githubusercontent.com/54914479/140589278-22dbb71b-9f60-4169-b7c8-7217523e761e.JPG)

*Solution*:

Change FROM java:11 to FROM openjdk:11 in Dockerfile and re-run

* **No Route To Host Exception While Running Client with Docker**
![Client_Exception](https://user-images.githubusercontent.com/54914479/141599216-5ff125fb-7bd2-4f6b-9947-c389105ae3bd.JPG)

*Solution*:
This is a timing issue. In order to solve it, ensure that the LMA container is started within 20 seconds after starting the Client container. The best order to run the docker containers is as follows:
1) System Container
2) SQL Container
3) TEUA Container
4) Client Container
5) LMA Container


