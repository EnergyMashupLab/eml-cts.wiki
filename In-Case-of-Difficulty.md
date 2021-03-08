These are common error messages and likely solutions in case of difficulty running EML-CTS.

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
Shows the user, host, and password attempted. Make sure resources/application.properties has the correct user and password and it matches what's been set in MySQL server. 

One problem (on Windows development systems only) relates to Windows making localhost (the IETF standard) hard to use. One workaround is to got into MySQL Workbench > Administration > User Permissions and change the permissions for user eml to allow connection from any node on your local network. Since most gateway/rounters use Name-Address Translation (NAT) with address of the form 192.168.1.* you can use the MySQL wild card to allow access for user 'eml' from **192.168.1.%**. This also works for typical Docker IP address assignments which are in the same subnet.

* **You see a message including java.lang.NoSuchMethodError: java.nio.ByteBuffer.clear()**
See [Docker Configure and Run](https://github.com/EnergyMashupLab/eml-cts/wiki/Docker-Configure-and-Run) for details on the
problem and its solution.

*Solution*
Summarized, you're running on a Java 8 Runtime Environment (JVM) but built on a later version. Use appropriate Maven dependencies and/or compiler flags to ensure that you build for Java 8.


* **You see an error including java.net.BindException**
*Solution*:
Pending

* **Can't find org.agrona**  Due to agrona dependency not found in pom.xml file. 

*Solution*:

select agrona version which is compatible with sbe-tool. we have used agrona version 1.9.0 and sbe-tool version 1.20.4. Added dependencies in pom.xml file. 

<!-- https://mvnrepository.com/artifact/org.agrona/agrona -->
<dependency>
        <groupId>org.agrona</groupId>
 	<artifactId>agrona</artifactId>
 	<version>1.9.0</version>
</dependency>

Below is the link to add sbe-tool mvn dependency

https://github.com/real-logic/simple-binary-encoding/wiki/Sbe-Tool-Maven






