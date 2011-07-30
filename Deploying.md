To deploy the project to the snapshot repository simply execute:

  `mvn clean deploy`

## Update Site

To deploy the p2 repository to the update site from the com.*.update site execute:

  `mvn clean site-deploy`

You may need to add the following to your Maven `settings.xml` file:

`...
  <servers>
    ...
    <server>
      <id>github-project-site</id>
      <username>git</username>
    </server>
    ...
  </servers>
  ...`