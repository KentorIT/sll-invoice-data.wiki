## Main Components
There are four main components:

* **TD_MONITORING_1_0_0_R** - Standard RIV-TA PingForConfiguration service contract schemas, all service producers are required to realize a PingForConfiguration service.
* **invoice-data-core** - The core service layer (business logic) and database model layer (persistence)
* **invoice-data-app** - The Web application with Web Services (API)
* **invoice-data-schemas** - The RIV-TA Web Service definitions (contracts) in this service domain. RIV-TA applies the specification first pattern, i.e. the Java code is generated from WSDL, and the service domain is expected to be packaged according to a common convention.

## Tech. Stack
The technology stack is based on

* Java 1.7
* Spring Framework 3.1
* Apache CXF 2.5
* Spring data (JPA) 1.2 and Hibernate 3.6

## Component Structure
An annotation driven approach has been selected over XML configuration files. Spring profiles are used to control settings for different purposes. At the time 3 spring profiles are in use:` prod, test, db-embedded`

## Business logic
Business logic belongs to the module invoice-data-core and service interfaces are located in the package `se.sll.invoicedata.core.service` with implementations loaded from `se.sll.invoicedata.core.service.impl`.

Services carrying out transactions are supposed to be annotated as `@Transactional`. Also service implementations shall be annotated as `@Service`

Business logic is applied directly on Entity Beans, and due to the fact that Web Services only are exposed a simplistic approach utilizing plain JAXB (XML) Beans as data transfer objects has been applied. JAXB Beans are transformed directly to Entity Beans prior to activate the business logic layer (core). A specific helper to copy state between JAXB and Entity Beans and then handle typical data type transformations is used. See `se.sll.invoicedata.app.AppUtil.copyProperties`. In order to be copied field names must be identical between source and target, and also corresponding public setter and getter methods must exists.

_Please note: This helper might have to be updated if new datatypes are introduced._

## Persistence
Standard spring JPA repositories are used, i.e. just an interface definition for each persistent entity bean. Repositories are loaded from the package `se.sll.invoicedata.core.model.repository`.

Entity beans are JPA annotated and can be found in the package `se.sll.invoicedata.core.model.entity`

Please note: each persistent entity bean has to be registered in the `invoice-data-core` configuration file `src/main/resources/META-INF/persistence.xml`

![PersistentModel](/docs/images/PersistentModel_Version_1.4.png)
## Web Services (API)
Web Services Java interfaces are generated from WSDL files using Apache CXF and maven. Implementations are located in the the invoice-data-app module and Java package se.sll.invoicedata.app.ws. Currently are all mappings from JAXB XML Beans to JPA Entity Beans carried out programmatically (plain java code) before invoking core services.

There also exists a couple of internal RESTful services to administrate price lists, see package `se.sll.invoicedata.app.rs`.

Please note: Web Service endpoints have to be registered in the invoice-data-app module and the configuration file `src/main/webapp/WEB-INF/spring/cxf/cxf-services-config.xml`

## Application Errors
Application errors (expected exceptions) are defined in module core, see class se.sll.invoicedata.core.service.InvoiceDataErrorCodeEnum for error codes. All application errors are returned at the application level, i.e. not as SOAPFault, and the description/message should make sense to an end-user.

## Instrumentation
A JMX bean is used to instrument/monitor interfaces and perform health check operations. See package `se.sll.invoicedata.core.jmx.`

The main bean is named StatusBean and there also exists a TestBean which only is accessible when running the test profile. The TestBean is typically used to scratch database and generation of test-data.

## Security

Spring security is used to control access. When profile prod is active the serialNumber of the x509 certificate is extracted and checked against a whitelist, see configuration property security.acl. Upon failed authorization, i..e. client cert is missing or the serialNumber is not configured then _"HTTP 403 Access Denied"_ is returned.

See security configuration in `invoicedata-app/src/main/resources.`