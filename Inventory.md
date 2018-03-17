The Merritt inventory service provides a comprehensive catalog of
information known about digital objects, versions, collections, and owners.
Given the storage URL for an object manifest, the Inventory service pulls
first the manifest, and then (based on the manifest) the object's
system metadata (the files in the object's `system` directory, as well as
various files in the `producer` directory with the `mrt-` prefix, if
present). The information in these files is used to populate the Inventory
database.

(click image to view [full size](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-inventory-build-1440.png); or download [PDF](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/Merritt-Inventory-Build.pdf))

[![Merritt Inventory Build](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-inventory-build-1440.png)](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-inventory-build-1440.png)

## Relationships

The relationships managed in the Inventory database are illustrated below. 
For each object, the database keeps track of:

- its parent collection
- its owner
- any secondary ("local") identifiers, such as [DOIs](http://www.doi.org/)
- Dublin Core metadata for the object
- user-supplied metadata (e.g. DataCite) for the object
- embargo information, if any
- all versions of the object
- all files in each version
- all replicas of each file
- audit information for each replica

Note that the Dublin Core and user metadata are stored as system files with
the object along with its data files, but they are also cached in the database
for quick access.

(click image to view [full size](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-inventory-relationships-1440.png); or download [PDF](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/Merritt-Inventory-Relationships.pdf))

[![Merritt Inventory Relationships](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-inventory-relationships-1440.png)](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-inventory-relationships-1440.png)


