## Introduction

Account Manager 5 includes two types Authorization Service: The internal _Effective Authorization Service_ and the external _Authorization as a Service_, exposed through the Policy Service layer.

### Effective Authorization Service Overview

The Effective Authorization Service is used for *internal* authorization evaluations. Internal evaluations are those that apply to Account Manager data and operations.

The Effective Authorization Service evaluates entity level and role-hierarchy permission assignments and caches those results into a series of fact tables.  A set of views are provided that return authorized views of data and groups by role, user, and account.  The caches are rebuilt for specific entities when role and group membership or permission assignments change.

### Authorization as a Service (Azaas) Overview

Authorization as a Service (Azaas) is a service able to correlate identity, context and operational facts with a rule-driven policy, and produce a decision for an authorized claimant.  The service is exposed as a simple API to assert authorization, and optionally export entitlement and authorization policies back to identity and enforcement systems. Authorization as a Service is comprised of a lightweight rules engine, and simplified policy discovery and evaluation.  Because the Account Manager data structure is pan-organization, the factory layers are designed to not cross organization boundaries, and the policy structure is normalized, the authorization service can cater to multiple organizations without cross-organization data contamination.

The ability to push authorization policies to other enterprise systems, such as XACML policies to an ESB, is supported but not implemented/exposed.

## Using the Effective Authorization Service

The Effective Authorization Service includes a number of protected methods which are exposed through the AccountManagerDataAccess AuthorizationService class.  The latter includes additional business logic for determining whether and when to consult the EffectiveAuthorizationService class.

The following is an example of the business logic used to evaluate whether an authenticated user is authorized to view a group.

1. Does the user own the group?
2. Is the group a DATA or BUCKET group and is the user a data administrator in their organization?
3. Is the group a ACCOUNT group and is the user an account administrator in their organization?
4. Is the user in the GroupReaderRole in their organization?
5. Is the user Effectively Authorized with the ViewGroup permission for the specified group in their organization?  The ViewGroup permission may have been directly for the user on the specified group, or the user may be in a role directly or indirectly affected by the ViewGroup permission for the specified group.

In most cases, the AuthorizationService should be used instead of directly using the EffectiveAuthorizationService.  However, if it's deemed necessary to rebuild the authorization caches, this can be done with the EffectiveAuthorizationService.