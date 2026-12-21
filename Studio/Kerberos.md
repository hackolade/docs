---
description: Kerberos authentication to MongoDB Enterprise from Hackolade Studio, deprecated as of v8.1.5.
seoTitle: MongoDB Kerberos authentication (deprecated)
image: lib/Kerberos connection settings.png
---
# Kerberos

**This feature has been deprecated as of v8.1.5** -- contact helpdesk@hackolade.com if needed

MongoDB Enterprise provides support for Kerberos authentication of MongoDB clients. Kerberos is an industry standard authentication protocol for large client/server systems. Kerberos allows MongoDB and applications to take advantage of existing authentication infrastructure and processes.

For more info on how to setup Kerberos in MongoDB, please consult the [MongoDB documentation on Kerberos authentication](<http://docs.mongodb.com/manual/core/kerberos> "target=\"_blank\"").

The Kerberos parameters are maintained in Hackolade as follows:

![MongoDB Kerberos connection settings](<lib/Kerberos connection settings.png>)

A Kerberos principal is a unique identity to which Kerberos can assign tickets.

Principals can have an arbitrary number of components. Each component is separated by a component separator, generally /. The last component is the realm, separated from the rest of the principal by the realm separator, generally @.

An example for a Kerberos Principal is: primary/instance@REALM.

A Kerberos Service Name is the name by which a client uniquely identifies an instance of a service.

Typically, the service name for a MongoDB instance is named mongodb. Provide another name here if your MongoDB instance was set up with a different service name.
