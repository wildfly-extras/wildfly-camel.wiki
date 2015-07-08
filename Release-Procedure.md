# Release Procedure

We do a minor release approximately every eight weeks.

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

1. Remove -SNAPSHOT from the version number on the [documentation frontpage](https://github.com/wildfly-extras/wildfly-camel-book/blob/master/README.md)
2. Add the version to the compatibility matrix 
3. Replace source references to the book branch with the tag
4. Build the final GitBook and draft a [book release](https://github.com/wildfly-extras/wildfly-camel-book/releases)
5. Attach the final binaries and publish the book release
6. Create the next book branch
7. Set the new book version to that branch by modifying [book.json](https://github.com/wildfly-extras/wildfly-camel-book/blob/master/book.json)

## Release the binaries

1. Close the issue [milestone](https://github.com/wildfly-extras/wildfly-camel/milestones)
2. Prepend relevant changes to the [changelog](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/Changelog.md)
3. Write the [release notes](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/ReleaseNotes.md)
4. Add the documentation PDF to the [wildfly patch](https://github.com/wildfly-extras/wildfly-camel/blob/master/patch/etc/wildfly/docs)
5. Prepare the maven release `mvn release:prepare -Dts.all`
6. Perform the maven release `mvn release:perform -Dts.all`
7. Release the artefacts in the [Nexus Repository](https://repository.jboss.org/nexus)
8. Draft a [new release](https://github.com/wildfly-extras/wildfly-camel/releases) in GitHub
9. Add release notes to the GitHub release
10. Attach the wildfly-camel-patch to the GitHub release
11. Publish the GitHub release

## Publish the docker images

The Maven build docker profile (activated with -Ddocker) will produce images for:

```
wildflyext/wildfly-camel:latest
wildflyext/wildfly-camel:[version]
wildflyext/example-camel-rest:latest
```

To push these images (or a selection of them) run the following commands from within the project root directory:

```
docker tag -f wildflyext/wildfly-camel:2.3.0 wildflyext/wildfly-camel:latest
docker/etc/publish-docker-images.sh
```

Then follow the prompts to select the image(s) you wish to push to Docker Hub. Once complete, you can verify that everything is as expected by visiting the [wildflyext profile page](https://registry.hub.docker.com/repos/wildflyext/).

## Release the EAP binaries

1. Rebase the EAP branch on top of the tag
2. Set the next EAP version (e.g `2.1.0-redhat-640001-SNAPSHOT`)

Release tags are done by perfectus

## Announce the release

1. Post a message to thecore@redhat.com
2. Post a message to fuse-engineering@redhat.com
3. Post a message to wildfly-dev@lists.jboss.org
4. Post a message to users@camel.apache.org
5. Post a message to dev@camel.apache.org
6. Post a message to https://developer.jboss.org/en/products/fuse
7. Post a message to https://developer.jboss.org/en/wildfly
8. Go and have a celebration