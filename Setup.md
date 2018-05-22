# Dependent Services
## Database
* PostgreSQL 9.4 or later
## Application Container
* Tomcat 8 or later
* Note: JBoss/WildFly, Liberty, and other JEE container support is not presently maintained.  Account Manager will run on these containers, but special consideration is required for the database and bouncycastle libraries, connection pool configuration, and login configuration

# Service Configuration
## Database
Configure the database as desired for your environment and anticipated use.
### Required capabilities
* Service account must be able to authenticate to the database
* Service account must be able to create tables, views, and extensions
* Service account **does not** need to be able to create database roles, create database users, or change database credentials
### Default Configuration
* Database name: devdb
* Service account: devuser
## Container
### JAAS Configuration
Add a jaas.conf configuration file to the CATALINA_HOME/conf with the following contents:

`AccountManagerService {`

`    org.cote.jaas.AM5LoginModule required debug=true;`

`};`
