H2 Database support for Alfresco
--------------------------------

It's always desirable to use an embedded DB for unit/integration
testing your application. Alfresco 
[doesn't ship with](https://issues.alfresco.com/jira/browse/ALF-3537)
any support for such databases by default, but it's still possible to
leverage H2 
[compatibility mode](http://www.h2database.com/html/features.html#compatibility)
along with the standard PostgreSQL database configuration to enable
such a useful feature.

Compatibility with Alfresco
---------------------------

Depending on the version of Alfresco you're targeting, you should use
different versions of the H2 support module. These are the currently
tested versions of Alfresco and the correspondent module versions:

<table>
  <thead>
    <tr>
      <th>Alfresco</th>
      <th>H2 support module</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>v3.4.x</td>
      <td>v1.1</td>
    </tr>
    <tr>
      <td>v4.0.x</td>
      <td>v1.2</td>
    </tr>
  </tbody>
</table>
