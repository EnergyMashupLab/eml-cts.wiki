### Summary of Prerequisites: 
* [Java 8 JDK](#java-jdk)
* [Spring Tools 4](#spring-tools-4)
* [MySQL Server 5.1 or later](#mysql)
* [MySQL Workbench](#mysql)
* [Apache Tomcat 9 \(optional\)](#apache-tomcat)


<a id="java-jdk"></a>Java 8 JDK 
--------------------
Download the appropriate installer for your operating system from the [Java 8 download page.](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)

**NOTE: Java 8 is end-of-life and requires an Oracle account login to download. We plan to move to Java 11 by early 2021.**

### Windows Installation 

The preferred Windows installer is **jdk-8u251-windows-x64_bin.exe**.

#### Creating PATH Environment Variable 

1. Go to the **Control Panel** and then **System**.

2. Enter **Advanced** and then **Environment Variables**.

3. Add the location of the bin folder to the **PATH** variable in **System Variables**. This location will typically look like this:
```
C:\Program Files\Java\jdk1.8.0_251\bin
```

### Linux installation (Debian/Ubuntu)

The preferred Linux archive is **jdk-8u271-linux-x64.tar.gz**

Unpack .tar.gz file in desired directory. The recommended location is `/usr/lib/jvm/`

#### Set JAVA_HOME and PATH

1. Set your JAVA_HOME variable with the following command:

`export JAVA_HOME=/usr/lib/jvm/[java folder here]`

Then test with `echo $JAVA_HOME` to ensure the correct path was inserted.

2. Edit the PATH variable with the command:

`export PATH=$PATH:$JAVA_HOME/bin`

Test with `echo $PATH` and you should see multiple directory locations separated by a ":", with one of them now being the Java bin directory.

<a id="spring-tools-4"></a>Spring Tools 4
--------------------
We recommend using the Spring Tools 4 Suite with Eclipse integration.

You can download the appropriate installer for your operating system from [spring.io/tools](https://spring.io/tools).

Once installed, go to [start.spring.io](https://start.spring.io/) and generate a Spring Boot Setup with the following configuration:

![Spring Boot Setup Configuration](pictures/SpringBootSetup20191210.png)

Importing the generated folder into Spring Tools 4 will give you the proper configuration for this project.

<a id="mysql"></a>MySQL Server and MySQL Workbench
---------------------
This project requires **MySQL 5.1 or later**. 

You can download the appropriate installer for your operating system from [mysql.com/downloads](https://dev.mysql.com/downloads/installer/). There are two installers on the download page. For this project it is recommended you download **mysql-installer-community-8.0.19.0**.

You will need to login to an Oracle account or create a new Oracle account to begin the download. 

### Windows Installation 
After running the installer you will be prompted to select which MySQL products to install. Select MySQL Server and MySQL Workbench. 

![MySQL Installation Product Selection](pictures/mysql_installation.PNG)

Once MySQL Server and MySQL Workbench have been installed, you will be prompted to configure the products. It is recommended to use the default configuration settings. 

When creating the MySQL database, the user is **root@localhost** and the password can found in **src/main/resources/application.properties**.

### MacOS Installation

MySQL Workbench may require a MacOS system update.

### Linux Installation (Debian/Ubuntu)

For Linux, it is recommended you install through the MySQL APT Repository. You can learn how to use the repository [HERE](https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/) if needed.

<a id="apache-tomcat"></a>Apache Tomcat 9
----------------------
**If you are using Spring Tools 4 with Maven you do not need to download Apache Tomcat 9.** 
Only download Apache Tomcat 9 if you're are using the regular Eclipse IDE for development.

You can download Apache Tomcat 9 at [https://tomcat.apache.org/download-90.cgi](https://tomcat.apache.org/download-90.cgi).

It is recommended to download one of the Core packages under the Binary Distributions section. 

### Windows Installation 
Download the Tomcat 64-bit-Windows.zip Binary Distribution and extract the contents to your preferred destination. 

See **RUNNING.txt** within the extracted **apache-tomcat-9.0.30** folder for instructions on how to setup Apache Tomcat 9. 