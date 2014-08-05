## Overview

Account Manager includes a set of factories for bulk loading entities, including entity relationships.  This capability supports large sets of new data and their dependencies to be quickly imported.  

Some factories support bulk insert operations that use a different implementation than the Bulk Factory capability.  While that data may be inserted in bulk, it would not participate in the other capabilities.

## Bulk Factories

The following entity factories include bulk factory capabilities.

* Account
* Address
* Contact
* ContactInformation and ContactInformationParticipation
* Data and DataParticipation
* Fact
* Function and FunctionParticipation
* FunctionFact
* Group and GroupParticipation
* Operation
* Pattern
* Permission
* Person and PersonParticipation
* Policy and PolicyParticipation
* Role and RoleParticipation
* Rule and RuleParticipation
* Statistics
* Tag
* TagParticipation
* User

## Recovering From Errors

Data level transactions are not yet implemented in the Bulk Factory operations, so an error on one insert operation may create a corrupted dataset.  However, because most data can be segmented by group, parent, and organization, then recovery and reloading is straightforward.
