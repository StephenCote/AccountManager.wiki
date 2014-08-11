## Authorization Introduction

Account Manager 5 supports several authorization models, principally list-, role- and attribute-based access controls.  At the atomic level, entitlements are stored and managed using the [Participation Access Control](https://github.com/StephenCote/AccountManager/wiki/Participation-Access-Control) model.

Account Manager 5 authorization capabilities established by _Participation-Based Access_ is exposed through the following services:

1. _Internal Authorization Service_ follows internal business logic checks, may or may not make direct _Participation Access_ checks, and then relies on the _Effective Authorization Service_.  Use the _Internal Authorization Service_ when using factory services to assert whether or not a _User_ is authorized to perform an activity on an Account Manager entity.
2. _Effective Authorization Service_  uses a set of database views and functions to access a role and entitlement mapping permissions to actors to entities.  When entitlements, groups, or roles change, the service rebuilds the corresponding caches for the corresponding entities.  Use the _Effective Authorization Service_ when working with custom permissions, groups, and roles, preferably where those permissions *are not* default permissions.
3. _Base Authorization Service_ is an abstract service class that translates JEE servlet requests into _auditable_ requests.  Use the _Base Authorization Service_ as an entry point for public or Web-based requests into Account Manager operations.
4. _Authorization as a Service_ (Azaas) is a service able to correlate identity, application, attribute, context and operational facts with a rule-driven policy, and produce a decision for an authorized claimant. 