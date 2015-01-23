It's always desirable to use an embedded DB for unit/integration
testing your application. Alfresco 
[doesn't ship with](https://issues.alfresco.com/jira/browse/ALF-3537)
any support for such databases by default, but it's still possible to
leverage H2 
[compatibility mode](http://www.h2database.com/html/features.html#compatibility)
along with the standard PostgreSQL database configuration to enable
such a useful feature.

Current limitations
-------------------

Upgrade scripts are not provided, you will have to recreate the database from scratch when upgrading your Alfresco version.

Alfresco Enterprise Support
---------------------------

Depending on the version of Alfresco you're targeting, you should use
different versions of the H2 support module. The following are the currently
tested versions of Alfresco Enterprise and the correspondent module versions. Alfresco Community is not officially supported, although there are high chances to find a `h2-support` version that works with your Alfresco Community edition (see below).

Since Alfresco 4.2.0, the intention is to keep the `h2-support` version in step with the Alfresco version.

<table>
  <thead>
    <tr>
      <th>Alfresco</th>
      <th>H2 support module</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>v5.0</td>
      <td>v5.0</td>
    </tr>
    <tr>
      <td>v4.2.1</td>
      <td>v4.2.1</td>
    </tr>
    <tr>
      <td>v4.2.0</td>
      <td>v4.2.0</td>
    </tr>
    <tr>
      <td>v4.1.6</td>
      <td>v1.8</td>
    </tr>
    <tr>
      <td>v4.1.5</td>
      <td>v1.7</td>
    </tr>
    <tr>
      <td>v4.1.4</td>
      <td>v1.6</td>
    </tr>
    <tr>
      <td>v4.1.1</td>
      <td>v1.5</td>
    </tr>
    <tr>
      <td>v4.0.2</td>
      <td>v1.4</td>
    </tr>
    <tr>
      <td>v4.0.1</td>
      <td>v1.3</td>
    </tr>
    <tr>
      <td>v4.0.0</td>
      <td>v1.2</td>
    </tr>
    <tr>
      <td>v3.4.12</td>
      <td>v1.1.1</td>
    </tr>
    <tr>
      <td>v3.4.0</td>
      <td>v1.1</td>
    </tr>
  </tbody>
</table>

Alfresco community support
--------------------------

Although not officially supported, the following H2 Support and Alfresco Community versions are reported to be compatible

<table>
  <thead>
    <tr>
      <th>Alfresco</th>
      <th>H2 support module</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>v4.2.b</td>
      <td>v1.5</td>
    </tr>
    <tr>
      <td>v4.0.d</td>
      <td>v1.2</td>
    </tr>
    <tr>
      <td>v4.0.b</td>
      <td>v1.2</td>
    </tr>
  </tbody>
</table>

Usage scenario
--------------

If you have a custom AMP project created using the [Maven Alfresco Archetypes](http://code.google.com/p/maven-alfresco-archetypes/) it will directly use this module when running e.g. `mvn integration-test -Pwebapp`.

If you have a custom Alfresco WAR project, and you want to start it on a Jetty and make use of H2, you will need to:

 * add the following `jetty-env.xml` file to `src/test/webapp`:

        <?xml version="1.0"?>
        <!DOCTYPE Configure PUBLIC "-//Mort Bay Consulting//DTD Configure//EN" "http://jetty.mortbay.org/configure.dtd">

        <Configure class="org.mortbay.jetty.webapp.WebAppContext">

            <New id="myDataSource"
                 class="org.mortbay.jetty.plus.naming.Resource">
                <Arg>jdbc/dataSource</Arg>
                <Arg>
                    <New class="org.h2.jdbcx.JdbcDataSource">
                        <Set name="URL">jdbc:h2:${alfresco.data.location}/h2_data/${alfresco.db.name};MVCC=true</Set>
                        <Set name="User">${alfresco.db.username}</Set>
                        <Set name="Password">${alfresco.db.password}</Set>
                    </New>
                </Arg>
            </New>

        </Configure>


* add the following snippet to your POM to start a jetty instance as part of the `integration test` phase on port 9090:

                    <plugin>
                        <groupId>org.mortbay.jetty</groupId>
                        <artifactId>maven-jetty-plugin</artifactId>
                        <version>6.1.26</version>
                        <executions>
                            <!-- Runs jetty when 'integration-test' phase is called -->
                            <execution>
                                <id>it</id>
                                <phase>integration-test</phase>
                                <goals>
                                    <goal>run-exploded</goal>
                                </goals>
                                <configuration>
                                    <contextPath>/${webapp.name}</contextPath>
                                    <webApp>${project.build.directory}/${webapp.name}</webApp>
                                    <scanIntervalSeconds>10</scanIntervalSeconds>
                                    <connectors>
                                        <connector implementation="org.mortbay.jetty.nio.SelectChannelConnector">
                                            <port>9090</port>
                                            <maxIdleTime>60000</maxIdleTime>
                                        </connector>
                                    </connectors>
                                </configuration>
                            </execution>
                        </executions>
                        <dependencies>
                            <dependency>
                                <groupId>tk.skuro.alfresco</groupId>
                                <artifactId>h2-support</artifactId>
                                <version>1.1</version>
                            </dependency>
                            <dependency>
                                <groupId>com.h2database</groupId>
                                <artifactId>h2</artifactId>
                                <version>1.3.158</version>
                            </dependency>
                        </dependencies>
                    </plugin>