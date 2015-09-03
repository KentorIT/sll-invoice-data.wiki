## Install
First checkout:

`$ git clone https://github.com/KentorIT/sll-invoice-data.git`

Then run from from top directory (sll-invoice-data).

`$ mvn [clean] install`

Run embedded container and database from invoice-data/invoice-data-app

`$ mvn tomcat7:run`

## List Web Services
Open a browser and navigate to:

`http://localhost:8080/invoicedata-web-app`

## Browse database
Open a browser and navigate to:

`http://localhost:8082`

## Format source file headers
In order to succeed with a build all source files must have an appropriate file header (see `/LICENSE.txt`), and there's a plugin to fix this automatically. from directory `~/sll-invocie-data/invoice-data` run

`$ mvn license:format`