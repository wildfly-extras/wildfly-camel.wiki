# Release Procedure

We do a release cycle of approximately eight weeks per minor release.
 
To improve the predictability of releases we follow these rules:

## The release cycle

```
---------------------------------
W1
W2 Define set of issues
----------------------------------
W3
W4
W5
W6 Work on issues
----------------------------------
W7
W8 QA, Docs, Packaging
----------------------------------
```

At the end of W2 there are no more issues added to a release. Development continues in master until we reach code freeze at the end of W6. At the end of W6 there should only be stability or documentation related issues left unresolved. Work unrelated to the release must happen in another branch. Finally we do a maven release from master.

## Release the documentation

1. Align the version on the [documentation frontpage](https://github.com/wildfly-extras/wildfly-camel-book/blob/master/README.md)
2. Add the version to the compatibility matrix 
3. Build the final GitBook and draft a [book release](https://github.com/wildfly-extras/wildfly-camel-book/releases)
4. Attach the final binaries and publish the book release
5. Create the next book branch
6. Set the new book version that branch
7. Replace references to the old branch with the next branch (i.e. `git grep "/2.1/"`)

## Release the binaries

1. Close the issue [milestone](https://github.com/wildfly-extras/wildfly-camel/milestones)
2. Prepend relevant changes to the [changelog](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/Changelog.md)
3. Add the documentation PDF to the patch docs folder
4. Prepare the maven release `mvn release:prepare -Dts.all`
5. Perform the maven release `mvn release:perform -Dts.all -Ddocker.push -Ddocker.username=docker-hub-user -Ddocker.password=docker-hub-password`
6. Release the artefacts in the [Nexus Repository](https://repository.jboss.org/nexus)
7. Draft a [new release](https://github.com/wildfly-extras/wildfly-camel/releases) in github
8. Add release notes to the github release
9. Attach the wildfly-camel-patch to the github release
10. Publish the github release

## Release the EAP binaries

1. Rebase the EAP branch on top of the tag
2. Set the next EAP version (e.g `2.1.0-redhat-640001-SNAPSHOT`)
3. Prepare the EAP maven release `mvn release:prepare -Dts.all`
4. Perform the EAP maven release `mvn release:perform -Dts.all`
5. Promote (instead of release) the artefacts in Nexus
6. Draft a [new release](https://github.com/jboss-fuse/wildfly-camel/releases) in github
7. Reference the release note from the public release
8. Attach the wildfly-camel-patch to the github release
9. Publish the github release

## Publish the docker images

This is handled by the `docker-maven-plugin` when the `docker.push` profile is activated. A username and password for the [Docker Hub public registry](https://hub.docker.com/) is required for this to be successful. For example, you would pass arguments to Maven as follows:
```
-Ddocker.push -Ddocker.username=my-docker-hub-username -Ddocker.password=my-docker-hub-password
```

## Announce the release

1. Post a message to thecore@redhat.com
2. Post a message to fuse-engineering@redhat.com
3. Post a message to https://developer.jboss.org/en/products/fuse
4. Post a message to https://developer.jboss.org/en/wildfly
5. Post a message to wildfly-dev@lists.jboss.org
6. Post a message to users@camel.apache.org
7. Post a message to dev@camel.apache.org
8. Go and have a celebration