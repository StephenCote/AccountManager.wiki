## Examples

Run _mvn package_ from ./src/AccountManagerConsole to create the AccountManagerConsole.jar file and stage the dependent libraries in the target directory.  A manifest is generated for the jar so it is not necessary to manually specify everything in the class path.

### Rebuild the database schema

Run the following command to rebuild the database schema and populate the default entities.

    java -jar AccountManagerConsole.jar -setup -rootPassword password -schema /Users/Steve/Projects/Source/db/AM4_PG9_Schema.txt

This will raise a warning message that the _-confirm_ parameter is needed.  This step was added for sanity checking.

    java -jar AccountManagerConsole.jar -setup -rootPassword password -schema /Users/Steve/Projects/Source/db/AM4_PG9_Schema.txt -confirm

A number of warnings will be issued from the EffectiveAuthorizationService because role participation is checked and the result is a negative value.  This is expected on setup.

### Create a new Organization

Run the following command to add a new organization.  Note: It is not possible to add a new organization off of the root organization (/) using this utility because no administrative account is created in that domain.  To add a new organization off of the root, obtain a reference to the root organization object, create a new organization with the root as the parent, and then configure the organization with the administration credentials.

Otherwise, to add an organization using the console utility, use either Public (/Public), Developement (/Development), or System (/System).

    java -jar AccountManagerConsole.jar -addOrganization -name NewOrg -organization /Development -adminPassword devOrgAdminPassword -password newOrgPassword

To add an organization to the previously created organization, include the new organization in the organization path, and update the passwords as needed.

    java -jar AccountManagerConsole.jar -addOrganization -name NewChildOrg -organization /Development/NewOrg -adminPassword newOrgPassword -password newChildOrgPassword