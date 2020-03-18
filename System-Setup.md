# System Setup

1. Java

You need Java installed on your system. Project jar has been compiled with java 11. You can change Java version in pom file, and recompile the project with maven (mvn). This project works with Java 8 as well, as it is my Raspberry pi 3 Java version. 
Check Java version of your system with:

##### java -version

To recompile and build snapshot jar without running tests, copy the project source, change to project directory and:

##### mvn package -Dmaven.test.skip  

Install maven, if needed.

Getting help, change to place where you downloaded jar, and run in terminal window:

##### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -help

Replace ? with jar version.

2. BlueIris (BI) System

You need to have http access to BI security system. In BI, you have to go to Settings and you need to configure Web server. Make sure that you record your user name and password. You need following parameters to connect to BI:

##### java -jar target/blueiriscmdj-1.1.50_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password -lp

The -lp option will list all BI profiles. The default log level is info. You can change that using -ll option.
