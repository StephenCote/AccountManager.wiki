## Examples

Run _mvn package_ from ./src/AccountManagerConsole to create the AccountManagerConsole.jar file and stage the dependent libraries in the target directory.  A manifest is generated for the jar so it is not necessary to manually specify everything in the class path.

### Rebuild the database schema

Run the following command to rebuild the database schema and populate the default entities.

    java -jar AccountManagerConsole.jar -setup -rootPassword password -schema /Users/Steve/Projects/Source/db/AM4_PG9_Schema.txt

This will raise a warning message that the _-confirm_ parameter is needed.  This step was added for sanity checking.

    java -jar AccountManagerConsole.jar -setup -rootPassword password -schema /Users/Steve/Projects/Source/db/AM4_PG9_Schema.txt -confirm

A number of warnings will be issued from the EffectiveAuthorizationService because role participation is checked and the result is a negative value.  This is expected on setup.