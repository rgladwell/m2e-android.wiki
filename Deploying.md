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
    </activeProfiles>

To deploy the p2 repository to the update site, from the com.*.update site execute:

  `mvn com.github.github:site-maven-plugin:site`

## Releasing

To release a new version execute the following commands:

    mvn -Dtycho.mode=maven org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=<version>
    git commit -am "Release <version>"
    git tag -a <version> -m "Release <version>"
    git push origin master

Wait for the master/snapshot CI job to complete, then run the [m2e-android Release CI job.](http://ci.dahanne.net/job/m2e-android_master_release/).

Once this has completed you are ready to switch the trunk to the new SNAPSHOT version:

    mvn -Dtycho.mode=maven org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=<new version>-SNAPSHOT`

Please note: sometimes the Tycho "set-version" Maven goal doesn't update all the versions in your sourec code so you you should search for occurrences of the old release version number and manually replace them.

Run a test build and push the updated code to the master repo:

    mvn clean integration-test
    git commit -am "Candidate <new version>-SNAPSHOT"`
    git push origin master`

Finally, the m2e Marketplace discovery catalogue needs to be updated with the new m2e-android version. You need to raise a bug request here:

https://bugs.eclipse.org/bugs/enter_bug.cgi?product=m2e&format=guided

See this [example bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=363574) for more information.