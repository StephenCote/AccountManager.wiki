## Overview

Authorization as a Service (Azaas) is an Account Manager service able to correlate identity, access, context, and operational facts with a rule-driven policy to produce a decision for an authorized claimant.  The service is available through the _Policy Service_ as a REST API to assert authorization and export entitlement and authorization policies to identity and enforcement systems. Authorization as a Service is comprised of a lightweight rules engine and a simplified policy discovery and evaluation.  Because the Account Manager data structure is pan-organization, the factory layers are designed to not cross organization boundaries, and the policy structure is normalized, the authorization service can cater to multiple organizations without cross-organization data contamination.

This service adds Policy-Based and Attribute-Based Access Control (PBAC and ABAC respectively) to the existing [Participation Access Control](https://github.com/StephenCote/AccountManager/wiki/Participation-Access-Control) which includes Discretionary Access Control (DAC), Access Control List (ACL), and Role-Based Access Control (RBAC) capabilities, and exposes these as a service.

**Note** The ability to push authorization policies to other enterprise systems, such as XACML policies to an ESB, is supported but not implemented/exposed.

## Using Authorization as a Service (Azaas)

Authorization as a Service is relatively straightforward to configure.  And, because Account Manager includes bulk import capabilities, it is possible to push in large volumes of identity management identities and access, services, entitlements, accounts for evaluation, and correlate these with a variety of supplemental data structures.  The capabilities included with Account Manager provide the foundation.  The _Rocket_ system is used for enhanced enterprise and community-oriented capabilities.

### Features

The Azaas service supports authorization assertions including _effective_ role membership by account or an identity's account, direct permission assertions, attribute assertions, and custom functions and operations.

### Example Client API

An example API is included in the AccountManagerExample web application.  To use the examples, configure the example web application, authenticate, and then open up either the Active Source viewer or your preferred browser JavaScript console.  Instructions are included on the Account Manager Example wiki page.

### Uniform Resource Name (URN)

Authorization objects use Uniform Resource Names, or URNs, for reference.  In the original version, the URNs were created manually or automatically through the client script. In the current version, URNs are created automatically at the data level and cannot be overwritten with a custom value.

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

A policy request identifies the _urn_ of a policy (auto-generated, unique to an organization Account Manager), the policy organization path, and any values for the supplied fact stubs.  Policy requests can be crafted with information described by a policy definition.

#### Policy Definition Example

The following example shows how to request a policy definition.

    /// Obtain the policy definition.
    /// This is the meta data made available for authorization clients
    ///
    var oPolicyDefinition = accountManagerRule.define(azn.policy("IPFactTest").getPolicy());

Introspecting the definition will reveal the meta information.

    parameters = (object) [object Object]
    urn = (string, auto-generated) urn:am5.steve.policies.ipfacttest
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
    urn = (string, auto-generated) urn:am5.steve.policies.ipfacttest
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

### Rocket Library ###

The [Rocket Library](https://github.com/StephenCote/Rocket) extends Account Manager with an object-oriented PDLC infrastructure including pre-configuration for multi-user and multi-environment organizations.  Identity and Access Management (IAM) entity and attribute data can be imported into the _Rocket_ library without having to hand-write the authorization checks or manage data separation.
 
_Rocket_ makes the Account Manager Azaas capabilities better suited for large enterprises with multiple environments and a need for different data dimensions, and/or to support multiple enterprises side-by-side in the same deployment.

## IBM Security Identity Manager Integration

The IBM ISIM ETL code was written for a work related engagement, and as such is proprietary.  For more information, contact Prolifics.