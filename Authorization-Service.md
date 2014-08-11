## Introduction

Account Manager 5 includes several types of Authorization Service: The _Internal Authorization Service_, _Effective Authorization Service_ , and external facing _Authorization as a Service_.

### Internal Authorization Service Overview

The Internal Authorization Service is used for making internal evaluations, such as assertions against predefined roles and permissions.  Predefined roles include administrators and service users who require specific capabilities, such as creating certain types of objects in certain locations.

This service includes utilities for switching permission assignments, and asserting CRUD operations (the affects) against Group, Data, and Role types (the participations) for Users, Accounts, Persons, and Roles (the participants).

### Effective Authorization Service Overview

The Effective Authorization Service is used for asserting entitlements against hierarchical or linked entities.

The Effective Authorization Service evaluates entity level and role-hierarchy permission assignments and caches those results into a series of fact tables.  A set of views are provided that return authorized views of data and groups by role, user, and account.  The caches are rebuilt for specific entities when role and group membership or permission assignments change.

### Authorization as a Service (Azaas) Overview

Authorization as a Service (Azaas) is a service able to correlate identity, context and operational facts with a rule-driven policy, and produce a decision for an authorized claimant.  The service is exposed through the _Policy Service_ as a simple API to assert authorization, and optionally export entitlement and authorization policies back to identity and enforcement systems. Authorization as a Service is comprised of a lightweight rules engine, and simplified policy discovery and evaluation.  Because the Account Manager data structure is pan-organization, the factory layers are designed to not cross organization boundaries, and the policy structure is normalized, the authorization service can cater to multiple organizations without cross-organization data contamination.

The ability to push authorization policies to other enterprise systems, such as XACML policies to an ESB, is supported but not implemented/exposed.

## Using the Internal Authorization Service

The Internal Authorization Service is fairly straightforward to use.  Most methods are strongly typed and can be used to check specific access.

The following is an example of how the service is used.

1. Given some UserType userA,
2. And, given some DirectoryGroupType directoryA,
3. Check to see if userA can view directoryA:
    boolean canView = AuthorizationService.canViewGroup(userA, directoryA);

Within the service, the logic pattern used by canViewGroup is consistent across most of the predefined CRUD operation checks:

1. Does userA own directoryA?
2. Is directoryA a DATA or BUCKET group and is userA a data administrator in directoryA's organization?
3. Is directoryA a ACCOUNT group and is userA an account administrator in directoryA's organization?
4. Is the user in the GroupReaderRole in directoryA's organization?
5. Is the user Effectively Authorized with the ViewGroup permission for directoryA in directoryA's organization?  The ViewGroup permission may have been directly assigned to userA on directoryA, or userA may be in a role directly or indirectly affected by the ViewGroup permission for directoryA.

Except in some holdover cases, the Internal Authorizaton Service should not be querying for participations (refer to the Account Manager Participation Access Control page).

## Using the Effective Authorization Service

The Effective Authorization Service includes a number of public and protected methods which are used to build entitlement caches, and make and cache entitlement assertions.  Where the Internal Authorization Service is specific to Account Manager operations and, in most cases, predefined roles and permissions, the Effective Authorization Service can be used for generic entitlement assertions.

The Effective Authorization Service makes heavy use of a set of database views, tables, and functions that are coded to particular entity types.  In the original version of Account Manager, all participation information was stored in a single table, but this was later extruded into entity specific tables for a variety of reasons.  While this doesn't make it easier to add new entity types to the evaluation process, it does keep all of the participation data separate.

The following example shows how the Effective Authorization Service is used to determine if some UserType userA has some BasePermissionType permissionA on some DirectoryGroupType directoryA.

     EffectiveAuthorizationService.getGroupAuthorization(userA, directoryA, new BasePermissionType[] { permissionA } );

And, the following example shows how to determine if some UserType userA has some BaseRoleType roleA.

     EffectiveAuthorizationService.getIsUserInEffectiveRole(roleA, userA);

When determining access for internal objects and operations, use the Internal Authorization Service, which will invoke the Effective Authorization Service as needed.  When determining access for custom entitlements, use the Effective Authorization Service.

The Effective Authorization Service correlates entitlement information into detailed entitlement facts across a role hierarchy.  The correlated information is exposed through a set of views, backed by the precomputed cache tables, that the Effective Authorization Service uses to  make entitlement assertions.  For example, the _dataAccountRights_ view would show a correlated relationship of AccountType accountA having BasePermissionType permissionA for DataType dataA, even though there may be several indirect levels of reference to the relationship.

## Using Authorization as a Service (Azaas)

Authorization as a Service is relatively straightforward to configure.  And, because Account Manager includes bulk import capabilities, it is possible to push in large volumes of identity management identities, services, entitlements, and accounts for evaluation.  The capabilities included with Account Manager provide the foundation.  The _Rocket_ system is used for enhanced enterprise capabilities.

### Features

The Azaas service supports authorization assertions including _effective_ role membership by account or an identity's account, direct permission assertions, attribute assertions, and custom functions and operations.

### Example Client API

An example API is included in the AccountManagerExample web application.  To use the examples, configure the example web application, authenticate, and then open up either the Active Source viewer or your preferred browser JavaScript console.  Instructions are included on the Account Manager Example wiki page.

### Creating Policies

A policy is described by a persistent **policy** object, a dynamic **policy definition** suitable for public consumption, and **policy request** and **policy response** objects used to send and receive decision information.

A **policy definition** describes *policy* meta data and required configuration for making authorization decisions.  If a policy changes, a client can dynamically adjust to add/remove requested information. A policy definition is an **non-persisted** representation of a policy type and it's normalized facts and rules, including: If a policy is enabled, when it was created, when it was modified, when it expires, and how long a policy decision (in milliseconds) the decision may be cached.

A **policy request** is a container for submitting a set of facts to a named policy, optionally including a subject and credential. A policy request can be used to authenticate a session, or retrieve a long term token for subsequent policy evaluations.

A **policy response** returns the result of a **policy request**, including a expiration date representing how long the decision may be cached.

A *policy* defines one or more rules.  Policy rule evaluation can be simple agreement, where all rules succeed or fail based on their PERMIT or DENY configuration, or as a cumulative score calculation. A policy by itself only defines meta data.  The policy request plus the meta data, particularly the rules, and the related facts, are what yields an actionably response.

#### Policy Example

The following javascript demonstrates how a policy is created and modified.

    /// Example policy to test for an invalid IP address
    /// The azn API is provided by the AccountManagerExample application
    ///
     
    /// Create or retrieve a policy.  The default group is ~/Policies.
    /// Note: azn.policy returns a wrapper, not return the base policy object
    ///
    var oPolicy = azn.policy("IPFactTest").modify({decisionAge:360000});

### Creating Rules

A rule defines one or more sub-rules, one or more patterns, the relation condition (ANY, ALL, NONE), and the evaluation type (PERMIT, DENY).

The combination of the condition and evaluation type determines how the patterns will be processed.  Once a successful state is achieved based on the condition and evaluation type, then processing will end for that rule.

#### Rule Example

The following example shows how a rule is created for the policy, and then modified to change the type of the rule to DENY.

    azn.policy("IPFactTest").rule("IPRestrict").modify({ruleType:"DENY"});

### Creating Patterns

A pattern defines a pair of facts, a comparator, and a type that determines how the facts are compared.  A pattern can be an expression, which compares reconstituted fact values; an operation, which is custom code or an external decision point, that evaluates the facts; or a function, which is custom script.

Patterns can have the following type, which determines how the pattern is processed.

* FUNCTION.  A function will be invoked.
* OPERATION.  A predefined operation will be invoked.
* EXPRESSION.  A value comparison will be made.
* AUTHORIZATION.  An authorization check will be performed.

#### Pattern Example

The following example shows how a pattern is created for the rule, and then modified to change the comparator.

    azn.policy("IPFactTest").rule("IPRestrict").pattern("BadPattern").modify({comparator:"LIKE"});

### Creating Facts

A fact is a direct or indirect statement of value.  Currently, the following fact types are supported.

* STATIC.  The fact describes a fixed string value.
* FACTORY. The fact refers to an Account Manager object.
* ATTRIBUTE. The fact refers to an Account Manager object attribute.
* OPERATION. The fact refers to a predefined operation.
* PARAMETER. The fact refers to a value that is expected to be provided.
* GROUP. The fact refers to a Group object, which may overlap with setting the .factoryType property to GROUP.
* PERMISSION. The fact refers to a permission.
* ROLE. The fact refers to a Role object, which may overlap with setting the .factoryType property to ROLE.

In addition, facts that refer directly or indirectly to Account Manager objects need to specify the factory type.

#### Fact Example

The following example shows how the two requisite facts are defined for a pattern.  One fact stipulates that a parameter is required, and the second fact stipulates the static matching value.

    var oPattern = azn.pattern("BadPattern");
    
    /// Define the left-hand fact and specify it will be satisfied by a parameter
    ///
    oPattern.fact("IPParameter").modify({factType:"PARAMETER"});
    
    /// Define the right-hand matching fact
    ///
    oPattern.match("IPMatch").modify({factData:"127.0.0.%"});

### Creating Policy Requests

A policy request identifies the _urn_ of a policy (unique to an organization Account Manager), the policy organization path, and any values for the supplied fact stubs.  Policy requests can be crafted with information described by a policy definition.

#### Policy Definition Example

The following example shows how to request a policy definition.

    /// Obtain the policy definition.
    /// This is the meta data made available for authorization clients
    ///
    var oPolicyDefinition = accountManagerRule.define(azn.policy("IPFactTest").getPolicy());

Introspecting the definition will reveal the meta information.

    parameters = (object) [object Object]
    urn = (string) urn:am5.steve.policies.ipfacttest
    expires = (number) 1405708906422
    decisionAge = (number) 10
    enabled = (boolean) true
    modified = (number) 1405708906500
    created = (number) 1405708906500

The _parameters_ array contains all referenced facts with a PARAMETER type.

#### Policy Request Example

The following example shows how a policy request can be created from the definition.

    /// Create a policy request from the definition
    ///
    var oPolicyRequest = azn.createPolicyRequest(oPolicyDefinition);

    /// Supply the needed parameter information
    ///
    oPolicyRequest.facts[0].factData = "10.0.2.1";

### Evaluating Policies

Policy evaluation is as simple as submitting the policy request to the policy service. **Note:** PolicyRequest authentication is still pending. Therefore, a valid Account Manager session must exist before submitting the policy request.

#### Policy Evaluation Example

The following example shows how a policy request is submitted for evaluation.  **Note:** client API wrapper still pending, so the slightly longer hand version is needed.

    var oPolicyResponse = uwmServices.getService("Policy").evaluate(pr);

Introspecting the response will reveal the meta information.

    patternChain = (object) urn:am5.steve.patterns.badpattern
    response = (string) PERMIT
    urn = (string) urn:am5.steve.policies.ipfacttest
    expires = (number) 1405717686558
    score = (number) 0

The response indicates PERMIT, DENY, or ERROR, and the patternChain is a chronological array of evaluated patterns.  The expiration indicates how long the decision should be cached, based on the policy decisionAge configuration.

**Note:** Score is still pending. If the policy type had been SCORE, then the response would be based on the score value and the configured policy threshold.

### Authorizing By Attribute

This section demonstrates how to configure policies for attribute-level comparisons.  Consider a complex IAM infrastructure in which fine-grain entitlements need to authorize access based on a number of criteria, including attribute information about a person, their account, or some other arbitrary value.  Account Manager is capable of storing compartmentalized views of this information, similar to how most rules systems work.  Several differences include Account Manager's delineating identity constructs (person vs. account vs. group, etc), and its ability to replicate entitlement evaluation against those constructs within a given compartment or organization.  From an end-user point of view, though, it's pretty straightforward.

The following example script shows how a group and account object are created using the example script API.

    /// Make an account group to put some accounts in
    ///
    var oGroup = accountManager.getCreatePath("~/Accounts");
    accountManager.addAccount("Bob Loblaw","DEVELOPMENT","NORMAL",oGroup);
    accountManager.addAccount("Hope Loblaw","DEVELOPMENT","NORMAL",oGroup);
    
    /// Give these accounts an attribute
    ///
    var oAccount1 = accountManager.getAccount("Bob Loblaw",oGroup);
    accountManager.addAttribute(oAccount1,"MustHaveAttribute","12");
    accountManager.updateAccount(oAccount1);
    
    var oAccount2 = accountManager.getAccount("Hope Loblaw",oGroup);
    accountManager.addAttribute(oAccount2,"MustHaveAttribute","20");
    accountManager.updateAccount(oAccount2);

The next example shows how to create a policy that will check for accounts with the _MustHaveAttribute_ values.

    /// Create the policy, rule, and pattern
    ///
    var oPattern = azn.policy("AttributeTest").rule("AttributeTest").pattern("AttributeEquality");
    /// Modify the pattern comparator
    /// 
    oPattern.modify({comparator:"GREATER_THAN_OR_EQUALS"});
    /// Add a parameter fact that needs to identify an account
    ///
    oPattern.fact("AccountParameter").modify({factType:"PARAMETER",factoryType:"ACCOUNT"});
    /// Add a match fact that identifies the attribute name and the comparison value (17)
    ///
    oPattern.match("AccountAttribute").modify({factType:"ATTRIBUTE",factoryType:"ACCOUNT",sourceUrn:"MustHaveAttribute",factData:"17"});

Now, the policy is ready to be used.  As before, access the definition for convenience of generating the request, specify the fact data to identify the account, and then evaluate the request.

    /// Specify where the account is located
    ///
    var oGroup = accountManager.getCreatePath("~/Accounts");
    var oPolicyDefinition = accountManagerRule.define(azn.policy("AttributeTest").getPolicy());
    var oPolicyRequest = azn.createPolicyRequest(oPolicyDefinition);
    oPolicyRequest.facts[0].sourceUrl = oGroup.path;
    oPolicyRequest.facts[0].sourceUrn = "Bob Loblaw";
    /// Evaluate the policy
    ///
    var oPolicyResponse = uwmServices.getService("Policy").evaluate(oPolicyRequest);

The policy request for Bob Loblaw fails because bob's account's MustHaveAttribute value is 12. The fact is defined at 17, and the pattern is to compare for greater than or equal to the fact.  If you change the sourceUrn to "Hope Loplaw", the policy request will succeed because hope's MustHaveAttribute value is 20.

One part of the previous example that may seem uncertain is the value of the sourceUrl.  How could a service client ever know where the accounts are located in Account Manager, and should they even care?  That is where the _Rocket System_ comes into play.

### Rocket System ###

The Rocket System extends Account Manager with an object-oriented PDLC infrastructure including pre-configuration for multi-user and multi-environment organizations.  Identity and Access Management (IAM) entity and attribute data can be imported into the _Rocket_ system without having to hand-write the authorization checks or manage data separation.
 
_Rocket_ makes the Account Manager Azaas capabilities better suited for large enterprises with multiple environments and a need for different data dimensions, and/or to support multiple enterprises side-by-side in the same deployment.

## IBM Security Identity Manager Integration

The IBM ISIM ETL code was written for a work related engagement, and as such is proprietary.  For more information, contact Prolifics.