The Merritt Cloud API ([mrt-cloud](https://github.com/CDLUC3/mrt-cloud))
abstracts away the differences between [Amazon S3](https://aws.amazon.com/s3/)
and the OpenStack [Swift](https://wiki.openstack.org/wiki/Swift) object store,
allowing Merritt's Replication, Audit, and Storage services to operate against
a unified API. 

In addition, it can present this same network API atop disk storage that
uses the [Pairtree](https://pypi.python.org/pypi/Pairtree) filesystem
hierarchy, allowing Merritt to treat traditional storage as if it were a
cloud object store.

## Diagram

(click image to view [full size](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-cloud-api-1440.png); or download [PDF](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/Merritt-Cloud-API.pdf))

[![Merritt Cloud-Api](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-cloud-api-1440.png)](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-cloud-api-1440.png)

