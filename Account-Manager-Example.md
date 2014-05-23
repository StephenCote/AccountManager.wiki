## Overview

The Account Manager Example project is a client-side only Web application that uses the Account Manager services (./src/AccountManagerWeb).

## Prerequisites

The AccountManagerWeb project must be deployed, and the Account Manager database must be configured.  Use the Account Manager Console project to configure the database, initial administration passwords, and any initial users.

### AccountManagerWeb Configuration

The AccountManagerWeb project contains datasource configuration information, which is how the database connections are established and/or accessed via the application container.  In addition, the following configuration parameters are used to restrict login and registration.

1. registration.enabled - By default this is set to false.  When set to false, calls to the registration services will be rejected. Registration via the AccountManagerExample will show completion link to the end user without validating the email address.  While convenient for testing, this defeats the purpose of collecting the email address to prevent spamming new accounts.  To enable email validation, the code needs to be tweaked in the Registration form and in the RegistrationService to complete the email transmission.
2. ssl.login.required - By default this is set to true.  When set to true, login attempts that are not from a secure connection will be rejected.

The HemiFramework project must be deployed.

## Build Instructions

This example has no project dependencies, and can be packaged and deployed to a JBoss application server with the following command.

    mvn clean package jboss-as:deploy

## Using the Example

1. Access the example application at the following URL:

    http://localhost:8080/AccountManagerExample/

2. Login as the administrator for the public organization (starts out as the same password used to configure the database).

    Organization: Public
    User Name: Admin
    Password: ******

3. Open your preferred JavaScript console, or open the Framework Profiler tool by clicking on the top-left icon in the tool bar, and select the Active Source tab.

4. You can access any of the Account Manager services through the _accountManager_ object (refer to Scripts/accountManager.api.js).  For example, to add a new user (assuming you logged in as the administrator):

    accountManager.addUser("TestUser1","password","emailstub");

By default, the organization will be taken from the context user's organization.  If you want to cross organizations, you can lookup an alternate organization such as:

    var oOrg = accountManager.findOrganization("/Public");
    accountManager.addUser("TestUser1","password","emailstub",oOrg);

Note that the context user must have been given explicit rights in the organization, and cross-organization authorization is not fully implemented.

5.  After the user has been added, you can log in with it, or experiment with the other APIs such as trying to lookup groups, add data, etc.  Note that non-admin users only have read/write access to their own virtual area, so attempting to add a user as the newly created user will raise an audit failure in the server logs. 