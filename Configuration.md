# Configuration Properties
Tunable properties

On start the Web application reads configuration data from the user home directory, i.e. the user executing the application. The stander spring context instruction context:property-placeholder is used to load the file: `${user.home}/.invoicedata-config.properties`

The application can be executed in either spring profile prod or test, and depending on the active profile different default settings exists.

Most of the parameters have default values, se further below for a description of all properties.

| Property name	| Description	| Type	| Default Prod Value	| Default Test Value   |  
| --------------|:-------------:|:-----:|:---------------------:|:--------------------:| 
| database.vendor | Hibernate property for vendor | String | MYSQL | H2 | 
| database.dialect | Hibernate property for dialect | Class | org.hibernate.dialect.MySQLDialect	org.hibernate.dialect.H2Dialect | 
| database.driver | Hibernate property for driver | Class | com.mysql.jdbc.Driver | org.h2.Driver
| database.url | Connect string	| URL | jdbc:mysql://localhost:3306/vsfunderlag	| jdbc:h2:mem:invoice-data-test;MVCC=true | 
| database.connections | Size of connection pool | int	| 10 | N/A | 
| database.username | Username | String | vsfuAdmin | sa | 
| database.username | Username | String | vsfuAdmin | sa | 
| database.password | Password, has to be set locally | String | [TBD] | N/A | 
| database.show-sql | Log statements | 	boolean | false	| false | 
| database.format-sq | Pretty print statements | boolean | false | false | 
| database.updateStrategy | Update database | String | validate	| create-drop | 
| embedded-db.port | Dev only: Port for embedded database Web app. | int | N/A	| 8082 |
| job.cron | Cron/quartz expression to run batch jobs, i.e. delete old data | crontab | 0 0 * * * ? | 0 0/1 * * * ?| 
| invoicedata.monthTTL | Time to live in months for invoice data entities, zero means forever | int | 0 | 1 |
| security.acl | Access list of x509 cert to allow (serialNumber field). Single wildcard (*) means all certificates. | String | * | N/A |
| event.maxFindResultSize | Maximum size of event query results. To avoid out of memory situations. If a GetInvoiceData query exceeds this limit an error is returned, and the request fails entirely. | int | 30000 | 100 | 

_Note: Never checkin/configure #database.updateStrategy = create-drop in production code/environment. This is only to be used in test environmment since as it's name suggests creates and drop the database tables in the end of test!_

To activate prod profile use java option -Dspring.profiles.active=prod. In Tomcat environments this setting is typically added to ${tomcat.home}/bin/setenv.sh.

## Log Level
Configuration file is located under ${user.home}/sll-invoice-data/log4j.xml

Configuration levels are described [here](http://www-01.ibm.com/support/knowledgecenter/SSTNLG_6.2.0.1/com.ibm.wbe.uihelp.doc/doc/log4jlogginglevels.html).