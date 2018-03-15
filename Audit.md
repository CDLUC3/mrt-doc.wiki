The Merritt Audit service
([mrt-audit](https://github.com/CDLUC3/mrt-audit)) manages the ongoing bit-level verification if digital content. The Audit service scans the Inventory database continually, searching for:

- new content that has never had fixity checks
- content least recently checked

The service verifies each replicated copy of each file, downloading each
copy via the [Cloud API](Cloud-API) and checking its size and checksum
against the expected values stored in the database. Any failures are
reported for investigation by Merritt administrators.

## Diagram

(click image to view [full size](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-audit-1440.png); or download [PDF](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/Merritt-Audit.pdf))

[![Merritt Audit](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-audit-1440.png)](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-audit-1440.png)

