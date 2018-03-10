In Merritt's primary ingest workflow, a curator logs into the Merritt UI,
is authenticated via LDAP, and submits a file, container, or manifest. The
payload is staged initially in local storage attached the the UI server,
which submits a job to the Ingest service. 

If the payload is a container, the Ingest service will unpack it. If the
payload is a manifest rather than a container or individual file, the
Ingest service will read the manifest and download the files listed there.
The Ingest service calculates SHA-256 digest values for each file in the
payload and compares them with any supplied with the payload.

The Ingest service queries the Local ID service for any local IDs given
to the payload. If the local ID is not found, Ingest requests a new ARK
from EZID.

When the object is assembled, Ingest pushes a manifest to the Storage
service. Based on the manifest, the Storage service retrieves the object
files from the Ingest service and stages them in its own attached local
storage. The files are characterized using Apache Tika, and a storage
manifest is created. The content and storage manifest are then uploaded to
the primary storage node and verified. Large files are split into 1 GB
chunks, with each chunk stored as a separate bitstream.

After the content has been successfully stored, the Ingest service adds a
job to the Inventory service queue, giving the URL for the storage
manifest. The Inventory service then retrieves the storage manifest
and uses it to populate the inventory database. 

The Replication service reads from the inventory database, scanning for
objects requiring replication, and assigning them as necessary a secondary
storage node based on the collection profile. Content is downloaded from
the primary storage node to the Replication server, and then uploaded to
the secondary node.
