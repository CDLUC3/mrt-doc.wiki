## Table of Contents

- [Primary microservices](#primary-microservices)
- [Off-the-shelf components](#off-the-shelf-components)
- [Secondary services](#secondary-services)
- [External systems](#external-systems)
- [Remote storage](#remote-storage)
- [Diagram](#diagram)

Merritt's architecture consists of several primary microservices, as well
as various off-the-shelf components, secondary services, and external
systems, in addition to multiple remote storage providers. An [architecture
diagram](#diagram) is provided at the end of this document.

## Primary microservices

Merritt consists of five **primary microservices**: Ingest, Storage, Inventory,
Replication, and Audit.

- The **Ingest** service manages the acquisition of new digital content.
- The **Storage** service manages the secure and persistent storage of digital content.
- The **Inventory** service provides a comprehensive catalog of information known about digital objects, versions, collections, and owners.
- The **Replication** service manages the synchronization of content replicas across redundant storage locations.
- The **Audit** service manages the ongoing bit-level verification of digital content.

Each service is deployed on multiple servers for performance and fault-tolerance.

> **🔰Note:** For an overview of how the different services work together to
> ingest, store, replicate and audit content, see the [Ingest
> Process](Ingest-Process) and [Dataflow](Dataflow) pages.

## Off-the-shelf components

Merritt uses several **off-the-shelf components** to support, coordinate,
and share data among the various primary services. These include an
[OpenDJ](https://github.com/ForgeRock/opendj-community-edition) LDAP server
for authentication and authorization, a
[ZooKeeper](http://zookeeper.apache.org/) queue for processing ingested
content into the Inventory service, and a [MySQL](https://www.mysql.com/)
database maintaining inventory, audit, and replication information.

In addition, an Apache web server (not shown in the diagram) acts as
front end and load balancer for the UI. Internal HTTP requests among the
various services are load-balanced via either the same Apache server, or
an Amazon [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) (ALB).
We are in the process of moving all internal services off Apache and
onto Amazon ALBs.

## Secondary services

Several **secondary services** facilitate access to the digital content
stored in Merritt, including the Local ID service, SWORD server, OAI-PMH
server, UI, and Merritt Express.

- The **Local ID** maps external secondary ("local") identifiers such as
  [DOIs](http://www.doi.org/) to the [ARKs](https://confluence.ucop.edu/display/Curation/ARK)
  used as Merritt primary identifiers.
- The **SWORD** server implements a subset of the [SWORD 2.0](https://swordapp.github.io/SWORDv2-Profile/SWORDProfile.html)
  deposit specification, and is used to accept deposits from external systems such
  as [Dash](http://dash.ucop.edu/).
- The **OAI-PMH** server provides an [OAI-PMH](https://www.openarchives.org/pmh/) feed
  allowing external systems to harvest metadata from Merritt collections.
- The **UI** is a [Ruby on Rails](http://rubyonrails.org/) application that provides
  the primary user interface to Merritt.
- **Merritt Express** is a lightweight, high-performance, file-level
  download service based on the Apache web server and various Apache
  modules, used primarily by [eScholarship](https://escholarship.org/).

## External systems

Merritt is a [DataONE](https://www.dataone.org/) [Member
Node](https://www.dataone.org/benefits-becoming-member-node), and publishes
metadata to DataONE using an installation of the DataONE [Generic Member
Node](http://dataone-python.readthedocs.io/en/latest/gmn/index.html)
software package.

## Remote storage

All digital content deposited in Merritt is written to remote external
storage for preservation, either in [Amazon
S3](https://aws.amazon.com/s3/), at the [San Diego Supercomputer
Center](http://www.sdsc.edu/), or (for DataONE) at the University of New
Mexico. The primary copies are then replicated to secondary storage locations
for redundancy.

(Content in S3 and at SDSC is transparently replicated on multiple servers,
providing additional redundancy.)

## Diagram

(click image to view [full size](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-architecture-1440.png); or download [PDF](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/Merritt-Architecture.pdf))

[![Merritt Architecture](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-architecture-1440.png)](https://github.com/CDLUC3/mrt-doc/raw/master/img/diagrams/merritt-architecture-1440.png)



