## What Is Account Manager?

Account Manager is a multi-organization and multi-user data management library. It defines its own user directory, security model, authorization service, and data organization. A broad methodology is used to define groups, tags, permissions, and roles. AccountManager is in its fifth version. It was written to address a need for a lightweight service that could store variant data (a la a CRM) with different levels of permissions and encryption applied, and to support complex permission relationships.

## Why Not Use An LDAP?

Account Manager is built to support a number of operations and structures that are better expressed in a relational database than in a directory.

## Why Not Use a NoSQL DB?

The Account Manager schema and factory layers has been evolving over twelve years, before NoSQL was available.  It will certainly be considered in the future.

## Why Not Use X Framework For The UI?

Custom UIs can be written using any preferred framework.

The example UIs are abstracted using a concept I call Unified Web Model (UWM). The current backing framework is Hemi. The Hemi JavaScript Framework does what I want from a UI framework (service and object management), the way I want it done, and has been doing it a long time before other frameworks were around.  That said, other frameworks are better at the UI widgets and can interoperate just fine with Hemi's Template features.

### Versions
#### Current Version
The current version is Account Manager 5, and is written in Java.  Key project dependencies include Bouncy Castle crypto libraries, JBoss 7.x application server, and PostgreSQL 9.x database.

#### Previous Version
The previous version, Account Manager 4, is written in C# for both ASP.NET and Mono and SQL Server 2005 and later.  

#### Even Older Versions
Account Manager 3 was written in both Java and .NET, and though a big hairy mess was the point at which the security model began to evolve.  Account Manager 2 was written in Java and relied on a very proprietary data structure that is not worth going into much detail about.

#### The Really Old Version
Account Manager 1 was written in Java and relied on a lot of serialized objects and XML.  It made the next big hairy mess look relatively clean.

## Schema

There is a fair amount of repetition to the schema fields, stemming from the common root of _NameIdType_ values: id (long), name (string), ownerid (long), parentid (long).  The following schema highlight some key entities.

### Base Schema

* Organizations are top level descriptors in which everything is created.
* Groups define hierarchical collections for use with various entity types.  For example, directory groups are used to create a data hierarchy similar to a filesystem.  Most Account Manager entities are being migrated to use the group hierarchy for lineage.  Some entities support both groups and parents, while a few of the original entities such as Roles continue to use just the parent.
* Accounts are aggregates of users and contact information.  Accounts are unique by name and group.
* Persons are aggregates of accounts, users, and contact information.  Persons are unique by name and group.
* Users are discreet system actors. Users are unique by name and organization.  Only users may be entity owners, and authenticate to and be authorized by Account Manager.
* Data is a generic schema describing binary data by name and group, with deterministic compression, and optional multi-layered encryption.  Data is unique by name and group.
* Roles define hierarchical collections for use with Accounts, Users, and Groups, and may be affected with permissions applied towards Groups and Data
* Permissions define entities for use with Accounts, Data, Groups, and Roles. Permission relationships are created as Effects between two or more entities.
* Tags define collections for use with Accounts, Users, and Data.

### Attribute Schema
* Attributes may be stored for any _NameIdType_ factory type.

### Participation Schema
* Normalized relationships are stored in participation tables.

### Authorization Schema
* Policies aggregate rules.  Policies are unique by name and group.
* Rules aggregate rules and patterns.  Rules are unique by name and group.
* Patterns relate two facts with a comparator.  Patterns are unique by name and group.
* Facts define or describe discovery of some type of data. Facts are unique by name and group.
* Operations are predefined processes that operate on facts.  Operations are unique by name and group.  Operations may require custom development.
* _Functions_ and _FunctionFacts_ are predefined procedures and service requests.  Functions are unique by name and group.  Function Facts describe a logical order of facts to function arguments.  *This feature is still in progress.*

### Views
* A number of views are defined to return data, group, role, and user information augmented or filtered for effective authorization data.