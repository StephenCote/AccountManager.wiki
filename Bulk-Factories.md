## Overview

Account Manager includes a set of factories for bulk loading entities, including entity relationships.  This capability supports large sets of new data and their dependencies to be quickly imported.  

### Limitations

Some factories support bulk insert operations that use a different implementation than the Bulk Factory capability.  In particular, the Attribute, Audit, Message, and Session factories use a different style and don't participate in the Bulk Factory capabilities.  At some point in the future, the AttributeFactory will be refactored to support the Bulk Factory style.  In the meantime, it is necessary to follow up a successful bulk write operation with a call to the Attribute factory to update any custom attributes.

Data level transactions are not yet implemented in the Bulk Factory operations, so an error on one insert operation may create a corrupted dataset.  However, because most data can be segmented by group, parent, and organization, then recovery and reloading is straightforward.

## Approach

Bulk operations are made by creating a bulk session, creating new Account Manager objects, and then creating a bulk entry for those objects in the Bulk Factory for the established session.  When a bulk entry is created, objects are assigned a temporary negative identifier scoped to the session, and the corresponding factory cache is updated with the volatile object reference.  This allows direct factory requests for individual objects by name or temporary id reference which will be satisfied by the cache reference.  Once all desired bulk entries are created, the session is written.  The session write operation persists the bulk entries.

During the session write operation, three passes are made across the bulk entries.  First, a block of identifiers is requested from the database and swapped out with the temporary identifiers.  Second, references to the temporary identifiers are updated.  Third, the objects are written to their corresponding bulk factories.  Object creation activities that generate participations result in a _dirty write_ operation, where an object was added to the underlying bulk spool but was not created as a bulk entry.  These _dirty write_ objects are detected and persisted.  Finally, a check is made to see if any new bulk entries were added, usually from participations.  If additional bulk entries were added to the session, then a recursive call is made to the write operation to pick up the changes.  The calls will recurse as needed up to a maximum limit.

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

## Bulk Authorization

When bulk loading entities that include are should be affected by authorization configuration, it is necessary to instruct the Effective Authorization Service that changes are pending, or that changes have been made.

1. Pend the update. Use the _pend_ methods to instruct the Effective Authorization Service that a particular object needs to be rebuilt.  After the bulk operation is written, invoke the _rebuildPendingRoleCache_ to process all of the pended entries.

2. Rebuild a particular role cache for a specified organization by invoking corresponding rebuildCache method, such as _rebuildGroupRoleCache_ for the Public organization.

3. Rebuild the entire role cache by invoking _rebuildCache_.  This is the most expensive option, but will rebuild all of the cache tables.

## Example

The following example shows how a set of groups, roles, and authorization information can be written in bulk using the Bulk Factory capability.

    /// Given some test users
    UserType testUser = ...;
    UserType testUser2 = ...;
    
    /// Populate tesUser so the home directory is set
    Factories.getUserFactory().populate(testUser);
    
    /// Create a dummy role to hold the bulk roles
    UserRoleType baseRole = Factories.getRoleFactory().getCreateUserRole(testUser, "BulkRoleParent", null);
    
    /// Create a group off the home directory to hold the bulk groups
    DirectoryGroupType dir = Factories.getGroupFactory().getCreateDirectory(testUser, "BulkGroup", testUser.getHomeDirectory(), testUser.getOrganization());
    
    /// Start a new bulk session
    String sessionId = BulkFactories.getBulkFactory().newBulkSession();
    
    /// Make 10 new roles
    List<String> debugRoles = new ArrayList<String>();
    for(int i = 0; i < 10;i++){
        String name = UUID.randomUUID().toString();
        UserRoleType role = Factories.getRoleFactory().newUserRole(testUser, name,baseRole);
        BulkFactories.getBulkFactory().createBulkEntry(sessionId, FactoryEnumType.ROLE, role);
        debugRoles.add(name);
        /// Note: because the role has a bulk id, the Role Participation Factory will perform a _dirty write_ on the participation, which spools the entry into the bulk factory.
        RoleService.addUserToRole(testUser, role);
        RoleService.addUserToRole(testUser2, role);
    }

    /// Create 10 bulk directories
    Map<String,Long> bulkNameId = new HashMap<String,Long>();
    for(int i = 0; i < 10; i++){
        DirectoryGroupType group = Factories.getGroupFactory().newDirectoryGroup(testUser,UUID.randomUUID().toString(), dir, testUser.getOrganization());
        BulkFactories.getBulkFactory().createBulkEntry(sessionId, FactoryEnumType.GROUP, group);
    /// Give testUser2 permission on the new group
        AuthorizationService.switchGroup(testUser,testUser2,group,AuthorizationService.getViewDataPermission(testUser.getOrganization()),true);
        for(int r = 0; r < debugRoles.size();r++){
            /// Give the role access to the group
            AuthorizationService.switchGroup(testUser,(UserRoleType)Factories.getRoleFactory().getUserRoleByName(debugRoles.get(r),baseRole,baseRole.getOrganization()),group,AuthorizationService.getViewDataPermission(testUser.getOrganization()),true);
        }
    }
    
    /// Write the session
    BulkFactories.getBulkFactory().write(sessionId);
    /// Close the session to cleanup the internal caches and hashes
    BulkFactories.getBulkFactory().close(sessionId);