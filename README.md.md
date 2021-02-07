**This calculator is a Maven Project, before build it, please make sure you have [Maven3.6](https://maven.apache.org/download.cgi) and [JDK1.7+](https://www.oracle.com/de/java/technologies/javase-downloads.html) installed, and set the corresponding environment varibles([JDK](https://confluence.atlassian.com/doc/setting-the-java_home-variable-in-windows-8895.html), [Maven](https://www.tutorialspoint.com/maven/maven_environment_setup.htm))**

1.Build Project
* Firstly, Unzip the file and open project path using Gitbash or CMD, e.g. `cd C:\workspace\calculator`
* Then, run command: `mvn install`

2.Run Project
* Firstly, open path using Gitbash or CMD, e.g. `cd C:\workspace\calculator\target`
* Secondly, modify the OpenRoute API-KEY in file api.properties, e.g. `ORS_TOKEN = 5b3ce3597851110001cf6248ac6eff3a8d5f4d678d451bbe3ba6e10b`
* Then, run command: `java -jar calculator-0.0.1-SNAPSHOT-jar-with-dependencies.jar -Dlog4j.configuration=log4j.xml`, the project is up to test


