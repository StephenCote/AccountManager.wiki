## Overview

The Effective Authorization Service is used for asserting entitlements against hierarchical or linked entities.

The Effective Authorization Service evaluates entity level and role-hierarchy permission assignments, caching the results into a series of fact tables.  A set of database views are provided that return entitlement maps of data and groups by role, user, and account.  The caches may be rebuilt at an entity, organization, or global level.

## Using the Effective Authorization Service

The Effective Authorization Service includes a number of public and protected methods which are used to build entitlement caches, and make and cache entitlement assertions.  Where the Internal Authorization Service is specific to Account Manager operations and, in most cases, predefined roles and permissions, the Effective Authorization Service can be used for generic entitlement assertions.

The Effective Authorization Service makes heavy use of a set of database views, tables, and functions that are coded to particular entity types.  In the original version of Account Manager, all participation information was stored in a single table, but this was later extruded into entity specific tables for a variety of reasons.  While this doesn't make it easier to add new entity types to the evaluation process, it does keep all of the participation data separate.

The following example shows how the Effective Authorization Service is used to determine if some UserType userA has some BasePermissionType permissionA on some DirectoryGroupType directoryA.

     EffectiveAuthorizationService.getGroupAuthorization(userA, directoryA, new BasePermissionType[] { permissionA } );

And, the following example shows how to determine if some UserType userA has some BaseRoleType roleA.

     EffectiveAuthorizationService.getIsUserInEffectiveRole(roleA, userA);

When determining access for internal objects and operations, use the Internal Authorization Service, which will invoke the Effective Authorization Service as needed.  When determining access for custom entitlements, use the Effective Authorization Service.

The Effective Authorization Service correlates entitlement information into detailed entitlement facts across a role hierarchy.  The correlated information is exposed through a set of views, backed by the precomputed cache tables, that the Effective Authorization Service uses to  make entitlement assertions.  For example, the _dataAccountRights_ view would show a correlated relationship of AccountType accountA having BasePermissionType permissionA for DataType dataA, even though there may be several indirect levels of reference to the relationship.

## Managing The Authorization Cache

When _participations_ change for accounts, persons, users, data, groups, and any other participation table that makes use of _Effective Authorization_, the caches for the changed entities must be be rebuilt.  Changed objects can be added to a queue of changes by _pending_ the update.  For example, if the entitlements for a DataType entity change, the following code would pend the object for a cache rebuild.

    DataType data = ...;
    EffectiveAuthorizationService.pendDataUpdate(data);

Once all desired changes are made, rebuild the _pending_ cache:

    EffectiveAuthorizationService.rebuildPendingRoleCache();

Alternately, the cache for an entire organization can be rebuilt:

    OrganizationType org = ...;
    EffectiveAuthorizationService.rebuildRoleCache(org);

Or, the entire cache across all organizations can be rebuilt:

    EffectiveAuthorizationService.rebuildCache();