## New developer? How to start

## Introduction
* [Application Architecture](Application-Architecture)
* [Services](Services)

## Building and running application locally
### Required technologies:
* Latest java version 7
* Maven
* Tomcat
* Eclipse
* MySQL
* Git

***

## Details

### Installations

Before we start let's configure the downloaded Eclipse with Maven and Java.

* Install Java
* Configure JAVA_HOME (Environment Variables --> System variables --> Create JAVA_HOME
* Install Maven
* Install Tomcat
* Open Eclipse
* Open Window --> Preferences --> Maven --> Installations. Configure the maven that you have installed on your system.
* Then Open Window --> Preferences --> Java --> Installed JRE's --> Configure Java that you have installed. And switch your Installed JRE's to the JDK that you have pointed out.
* Under Servers, click link --> Apache --> Tomcat v7.0. Configure the rest

***

## Checkout and Run Tests

* There exists two branches master and develop. It is recommended to checkout only develop and commits to master branch is only entertained when doing a release. We don't need to go in that detail now. By running the following command in the command prompt we trigger a checkout of the code from develop branch locally:
`git clone -b develop https://github.com/KentorIT/sll-invoice-data.git`

* Switch your directory to sll-invoice-data/ in the command prompt and run maven command
`mvn clean install`

* ERROR/FAIL 
  * Problem building then make sure that no other instance of tomcat is running on port 8080. In most cases it is due to the address already being bound to some other server instance. Rerun the previous step!
  * license header missing
  `mvn license:format`

***

## Import Project into Eclipse

* Now in any case build pass or fail we need to open the project in eclipse. For that we need to run.
`mvn clean eclipse:eclipse`
* The web project still needs to have some other configurations file created. 
So switch to cd invoice-data-app/ run 
`mvn clean eclipse:eclipse -Dwtpversion=2.0`
* Now your project is ready to be imported in Eclipse. Go in Eclipse, right click on the empty space under Projects select Import --> Import --> Maven --> Existing Maven Projects (Browse and select the project). Wait for the process to complete.
* It is expected to report a Problem, 'Importing Maven Projects' has encountered a problem. Just click 'Ok' in the box. Under markers go to the Maven Problems, select all of them and delete them. This is due to the mismatch between maven and eclipse and there is no good solution yet.
Now your project is clean without problems.
* Right click on project invoice-data-core and run JUnit Test and if the test fails then you need to checkout master branch and compare what has changed and fix it. Master branch always has passing tests (ideally and as per our branching strategy). Read more [Branching and Merging](Branching-and-Merging)

***

## Running application on Tomcat with in-memory database
* Right click on project invoicedata-web-app select Properties then _Deployment Assembly --> Add --> Java Build Path Entries --> Ctrl + A (Select All) --> Finish --> Apply --> OK (Now the project is equipped with all the necessary libraries in the runtime)_
* Right click on Tomcat link under "Servers" then Add/Remove projects. Add invoicedata-web-app
* Configure catalina.properties under project Servers localhost-config. In the end of the line add
`spring.profiles.active=test (for local deployment)`
* Start the server and go on
`http://localhost:8080/invoicedata-web-app/`

## Advanced Configuration
* Use `.invoicedata_config.properties` under `C:/Users/<your account>/` to configure database properties and other configurations. With this you can run application on a MySQL server, use the rest of the configuration from the previous step