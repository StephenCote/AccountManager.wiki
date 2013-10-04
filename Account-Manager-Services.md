## Overview

## Configuration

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

