## Overview

The Account Manager services project (./src/AccountManagerWeb) defines a set of REST JSON-RPC end-points.  The following service end points are provided:

* Schema: This service provides the entity schema for use by the Hemi.json.rpc service.
* Crypto: This is a cryptography service for serving up by-session cryptographic keyrings.
* Data: Full data CRUD and pagination capabilities.
* Group: Full group CRUD and pagination capabilities, including user and role authorization configuration.
* Organization: Limited to read operations.
* Role: Full role CRUD and pagination capabilities, including user authorization configuration.
* Session: Limited to reading the custom Account Manager session object for the context user.
* User: Full user CRUD, registration, and authentication capabilities.
* Account: Full account CRUD and pagination capabilities.
* Person: Full person CRUD and pagination capabilities
* Contact: Full contact CRUD and pagination capabilities
* Address: Full address CRUD and pagination capabilities
* Policy: Full policy CRUD and pagination capabilities, including policy definition discovery and policy evaluation end point.
* Rule: Full rule CRUD and pagination capabilities.
* Pattern: Full pattern CRUD and pagination capabilities.
* Fact: Full fact CRUD and pagination capabilities.

## Configuration

### Pre-requisite Configuration

Before using or configuring this Web application, the following activities must completed:

1. Create a new database (currently Postgre).
2. Apply and configure the Account Manager schema. Refer to the Account Manager Console documentation for configuring the schema.

### Example Configuration for JBoss 7.x

Account Manager uses Bouncy Castle as the crypto provider, and as such both Bouncy Castle and the JDBC driver used for any pooled connections must be setup as modules. The Account Manager services application supports switching between single connections and using pooled connections, so the JDBC driver config may be skipped if the web.xml file is set for SINGLE connections.  Otherwise, the following example configuration shows how to setup the pooled connection.

AccountManagerWeb/src/main/webapp/WEB-INF/web.xml

    <context-param>
      <description>Database Connection Type</description>
      <param-name>database.conntype</param-name>
      <param-value>jndi</param-value>
    </context-param>
    <context-param>
      <description>Database Connection Type</description>
      <param-name>database.dsname</param-name>
      <param-value>jboss/datasources/postgresDS</param-value>
    </context-param>
    <context-param>
      <description>Database Driver</description>
      <param-name>database.driver</param-name>
      <param-value>org.postgresql.Driver</param-value>
    </context-param>
    <context-param>
      <description>Database Driver</description>
      <param-name>database.drivercheck</param-name>
      <param-value>true</param-value>
    </context-param>

$JBOSS_HOME/standalone/configuration/standalone.xml

                <datasource jta="true" jndi-name="java:jboss/datasources/postgresDS" pool-name="postgresDS" enabled="true" use-java-context="true" use-ccm="true">
                    <connection-url>jdbc:postgresql://127.0.0.1:5432/devdb</connection-url>
                    <driver-class>org.postgresql.Driver</driver-class>
                    <driver>postgresql</driver>
                    <pool>
                        <min-pool-size>1</min-pool-size>
                        <max-pool-size>50</max-pool-size>
                        <use-strict-min>true</use-strict-min>
                    </pool>
                    <security>
                        <user-name>devuser</user-name>
                        <password>Password1</password>
                    </security>
                    <validation>
                        <check-valid-connection-sql>select 1</check-valid-connection-sql>
                        <validate-on-match>false</validate-on-match>
                        <background-validation>false</background-validation>
                        <background-validation-millis>100</background-validation-millis>
                    </validation>
                    <timeout>
                        <idle-timeout-minutes>60000</idle-timeout-minutes>
                    </timeout>
                    <statement>
                        <prepared-statement-cache-size>0</prepared-statement-cache-size>
                        <share-prepared-statements>false</share-prepared-statements>
                    </statement>
                </datasource>

