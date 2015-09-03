## Introduction
Initially there are some tasks to carry during initial operations and maintenance and the most importan are described below.

## Price List Updates
Price lists for service providers are maintained externally in an Excel sheet but might be needed to be installed. Each price list has a valid from date and the actual price list is automatically selected. The price list has to be converted from Excel to JSON representation, also see [Services](Services), and all price lists can be updated using a single RESTful request.

Since a valid client cert is required this task currently is performed on the server using the server certificate.

Price lists are typically updated on an annual basis.

## Adding new service consumers
Adding a new service consumer might need update of the certificate white list, see [Configuration](Configuration). This i probably not need very often, especially not when accessing through the regional service platform since RTjP is on the white list.

## Work around to fix invalid master data
The master data file Vardservice.xml currently is invalid with an incorrect identifier. A work-around has been carried out in `/usr/local/bin/get-ftp.data.sh` simply replacing the incorrect id with a correct one.

As soon as master data is correct this work-around can be removed.