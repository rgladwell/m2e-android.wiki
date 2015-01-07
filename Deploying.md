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

    git checkout -b release-<version>
    mvn -Dtycho.mode=maven org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=<version>

Check the release passes its test:

    mvn clean verify

Then tag the release:

    git commit -am "Release <version>"
    git tag -a <version> -m "Release <version>"
    git push origin master --tags

Wait for the [master/snapshot CI job](http://ci.dahanne.net/job/m2e-android) to complete, then run:

    mvn clean install
    mvn -pl me.gladwell.eclipse.m2e.android.update com.github.github:site-maven-plugin:site -P release

Once this has completed you are ready to switch the trunk to the new SNAPSHOT version:

    mvn -Dtycho.mode=maven org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=<new version>-SNAPSHOT`

Please note: sometimes the Tycho "set-version" Maven goal doesn't update all the versions in your source code so you you should search for occurrences of the old release version number and manually replace them.

Run a test build and push the updated code to the master repo:

    mvn clean verify
    git commit -am "Candidate <new version>-SNAPSHOT"`
    git checkout master
    git merge release-<version>
    git push origin master
    git branch -d release-<version>

### Post Deployment

1. Update M2E Catalog: update the iuVersion in the catalog.xml [m2e Discovery Catalog](https://github.com/tesla/m2e-discovery-catalog) descriptor in-line with the new release version.

2. Update the [Eclipse Marketplace](https://marketplace.eclipse.org/content/android-maven-eclipse/edit) version.