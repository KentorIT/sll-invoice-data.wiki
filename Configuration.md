## Configuration Properties
Tunable configuration settings

On start the Web application reads configuration data from the user home directory, i.e. the user executing the application. The stander spring context instruction `context:property-placeholder` is used to load the file: `${user.home}/.invoicedata-config.properties`

The application can be executed in either spring profile prod or test, and depending on the active profile different default settings exists.

Most of the parameters have default values, se further below for a description of all properties.

<table>
 <tr>
  <th>Property name</th>
  <th>Description</th>
  <th>Type</th>
  <th>Default Prod Value</th>
  <th>Default Test Value</th>
 </tr>
 <tr>
  <td>database.vendor</td>
  <td>Hibernate property for vendor</td>
  <td>String</td>
  <td>MYSQL</td>
  <td>H2</td>
 </tr>

 <tr>
  <td>database.dialect</td>
  <td>Hibernate property for dialect</td>
  <td>Class</td>
  <td>org.hibernate.dialect.MySQLDialect</td>
  <td>org.hibernate.dialect.H2Dialect</td>
 </tr>
 <tr>
  <td>database.driver</td>
  <td>Hibernate property for driver</td>
  <td>Class</td>
  <td>com.mysql.jdbc.Driver</td>
  <td>org.h2.Driver</td>
 </tr>
 <tr>
  <td>database.url</td>
  <td>Connect string</td>
  <td>URL</td>
  <td>jdbc:mysql://localhost:3306/vsfunderlag</td>
  <td>jdbc:h2:mem:invoice-data-test;MVCC=true</td>
 </tr>
 <tr>
  <td>database.connections</td>
  <td>Size of connection pool</td>
  <td>int</td>
  <td>10</td>
  <td>N/A</td>
 </tr>
 <tr>
  <td>database.connections</td>
  <td>Size of connection pool</td>
  <td>int</td>
  <td>10</td>
  <td>N/A</td>
 </tr>
 <tr>
  <td>database.username</td>
  <td>Username</td>
  <td>String</td>
  <td>vsfuAdmin</td>
  <td>sa</td>
 </tr>
 <tr>
  <td>database.username</td>
  <td>Username</td>
  <td>String</td>
  <td>vsfuAdmin</td>
  <td>sa</td>
 </tr>
 <tr>
  <td>database.password</td>
  <td>Password, has to be set locally</td>
  <td>String</td>
  <td>[TBD]</td>
  <td>N/A</td>
 </tr>
 <tr>
  <td>database.show-sql</td>
  <td>Log statements</td>
  <td>boolean</td>
  <td>false</td>
  <td>false</td>
 </tr>
 <tr>
  <td>database.format-sq</td>
  <td>Pretty print statements</td>
  <td>boolean</td>
  <td>false</td>
  <td>false</td>
 </tr>
 <tr>
  <td>database.updateStrategy</td>
  <td>Update database</td>
  <td>String</td>
  <td>validate</td>
  <td>create-drop</td></tr>
 <tr>
  <td>embedded-db.port</td>
  <td>Dev only: Port for embedded database Web app.</td>
  <td>int</td>
  <td>N/A</td>
  <td>8082/td></tr>
 <tr>
  <td>job.cron</td>
  <td>Cron/quartz expression to run batch jobs, i.e. delete old data</td>
  <td>crontab</td>
  <td>0 0 * * * ?</td>
  <td>0 0/1 * * * ?</td></tr>
 <tr> 
  <td>invoicedata.monthTTL</td>
  <td>Time to live in months for invoice data entities, zero means forever</td>
  <td>int</td>
  <td>0</td>
  <td>1</td>
 </tr>
 <tr>
  <td>security.acl</td>
  <td>Access list of x509 cert to allow (serialNumber field). Single wildcard (*) means all certificates.</td>
  <td>String</td>
  <td>*</td>
  <td>N/A</td>
 </tr>
</table>

_Note: Never checkin/configure #database.updateStrategy = create-drop in production code/environment. This is only to be used in test environmment since as it's name suggests creates and drop the database tables in the end of test!_

***

To activate prod profile use java option `-Dspring.profiles.active=prod`. In Tomcat environments this setting is typically added to ${tomcat.home}/bin/setenv.sh.

## Log Level
Configuration file is located under `${user.home}/sll-invoice-data/log4j.xml`

Configuration levels are described [here](http://www-01.ibm.com/support/knowledgecenter/SSTNLG_6.2.0.1/com.ibm.wbe.uihelp.doc/doc/log4jlogginglevels.html).

Sample .invoicedata-config.properties (copy and paste)
--------------------------------------------------------------------------------
#
database.vendor = MYSQL
database.dialect = org.hibernate.dialect.MySQLDialect
database.driver = com.mysql.jdbc.Driver
database.url = jdbc:mysql://localhost:3306/<database-name>
database.connections = 10

database.schema = <database-name>
database.username = <user>
database.password = <password>

#database.updateStrategy = create-drop
database.updateStrategy = validate

# max number of objects to read from database
event.maxFindResultSize = 25000

#application version
application.version = 2.1.0-SNAPSHOT-LOCAL Copy