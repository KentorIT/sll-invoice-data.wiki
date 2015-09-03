# Introduction
Public Services are following the national health care standard RIV-TA, which basically is standard SOAP Web Services. For more details regarding public Web Services please read the service contract description Swedish.

There also exist a couple of internal RESTful services to administer price lists, i.e. master data for price lists are maintained by the business organization in an Excel sheet.

## Public Web Services
The path indicated below is from the application base URL and forward, out-of-the-box the application URI is `/invoicedata-web-app`

<table>
 <tr>
  <th>Name</th>
  <th>Path</th>
  <th>Description</th>
 </tr>
 <tr>
  <td>RegisterInvoiceData</td>
  <td>/ws/registerInvoiceData/v1</td>
  <td></td>
  <td></td>
  <td></td>
	Registers business events, receipts of a performed care service
CreateInvoiceData	/ws/createInvoiceData/v1	Creates an Invoice Data with assigned events.
ViewInvoiceData	/ws/viewInvoiceData/v1	Returns a particular Invoice Data by the reference returned when using CreateInvoiceData?
ListInvoiceData	/ws/listInvoiceData/v1	Lists existing Invocie Data objects.
GetInvoiceData	/ws/getInvoiceData/v1	Returns unassigned events.
PingForConfiguration	/ws/pingForConfiguration/v1	Checks if the component health is good, according to the RIV-TA specifikation
Internal RESTful Services
Name	Path	Description
PriceLists	/admin/pricelists	GET, PUT Price Lists (array) in JSON format
PriceList	/admin/pricelists/{id}	DELETE and GET a specifik price list in JSON format
Schematic example of a Price List JSON object:

                    {
                        supplierId: "999999-ORG1",
                        serviceCode: "01",
                        supplierName: "Tolkförmedling X"
                        validFrom: "2013-01-01",
                        prices: [
                                 {
                                     itemId: "463cf338-d6ec-402a-8f00-55fa5595e6e1",
                                     price: 435.00
                                 },
                                 {
                                     itemId: "f895d394-acb1-43e3-a18c-dd82a7af1482",
                                     price: 445.00
                                 }
                        ]
                    }
Updating Price
In order to update price in the database you need to create a json object as described above (with a supplier and valid from date)

The valid from date can be in the future or just greater than the current valid from date for the corresponding supplier

Example of curl command to upload new or update price lists:

$ curl -v -i -k -H "Accept: application/json" -H "Content-Type: application/json" --cert chain.pem:password --key vsfunderlag.key -d @[JSON-pricelist-filenamn] https://vsfunderlag.sll.se/invoicedata-web-app/admin/pricelists

JMX Services
2 different JMX Beans exists:

se.sll.invoicedata.StatusBean
se.sll.invoicedata.TestBean (only when spring profile test is active)
The StatusBean instruments main interfaces and different database operations. typical samples are number of requests, execution times, errors etc for a given history of requests (default is the last 1000).

It also contains a healthCheck operation which tests database connectivity, memory allocation and logging features.