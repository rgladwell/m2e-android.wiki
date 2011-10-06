To deploy the project to the snapshot repository you need to modify your settings.xml with the additional fragment (update with your GitHub login name and password):

    <profiles>
     <profile>
      <id>github</id>
      <properties>
       <github.global.userName>user</github.global.userName>
       <github.global.password>password</github.global.password>
      </properties>
     </profile>
    </profiles>
    <activeProfiles>
     <activeProfile>github</activeProfile>
    </activeProfiles>`

To deploy the p2 repository to the update site, from the com.*.update site execute:

  `mvn com.github.github:site-maven-plugin:site`