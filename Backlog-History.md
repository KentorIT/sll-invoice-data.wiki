## Prior to Release Prod Apps
1. CodeServer master-data, which file(s) shall be used?
* Vardservice.xml still is not correctly updated, id shall be 0001, Eskil investigates with Roger
* Workaround applied in /usr/local/bin/get-ftp-data.sh
2. Adjust log-levels log4j.xml
* info is maximum
3. Check price lists (test database)
4. Clean database
5. Configure Cert. white-list
* Prod Certs RTjP, Tolkportalen and vsfunderlag has been authorized
6. Install production releases of applications
7. Document release process
8. Document administrative tasks