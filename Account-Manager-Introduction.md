## About

Account Manager is a multi-organization and multi-user data management library. It defines its own user directory, security model, and data organization. A broad methodology is used to define groups, tags, permissions, and roles. AccountManager is in its fifth version. It was written to address a need for a lightweight service that could store variant data (a la a CRM) with different levels of permissions and encryption applied, and to support complex permission relationships.

### Versions
#### Current Version
The current version is Account Manager 5, and is written in Java.  Key project dependencies include Bouncy Castle crypto libraries, JBoss 7.x application server, and PostgreSQL 9.x database.

#### Previous Version
The previous version, Account Manager 4, is written C# for both ASP.NET and Mono.  

#### Even Older Versions
Account Manager 3 was written in both Java and .NET, and was a big hairy mess.  Account Manager 2 was written in Java and relied on a very proprietary data structure that is not worth going into much detail about.

## Schema

The following schema highlights describe key features:

* Organizations are top level descriptors in which everything is created.
* Accounts are aggregates of users and contact information.
* Persons are aggregates of accounts, users, and contact information.
* Users are discreet system actors. 
* Data is a generic schema describing binary data by name and group, with deterministic compression, and optional multi-layered encryption.
* Groups define collections for use with various entity types.  In particular, directory groups are used to create a data hierarchy similar to a filesystem.
* Roles define hierarchical collections for use with Accounts, Users, and Groups, and may be affected with permissions applied towards Groups and Data
* Tags define collections for use with Accounts, Users, and Data.
* Permissions define entities for use with Accounts, Data, Groups, and Roles. Permission relationships are created as Effects between two or more entities.
