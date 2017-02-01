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

## Release the binaries

1. Close the issue [milestone](https://github.com/wildfly-extras/wildfly-camel/milestones)
2. Prepend relevant changes to the [changelog](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/Changelog.md)
3. Write the [release notes](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/ReleaseNotes.md)
camel/blob/master/patch/etc/wildfly/docs)
4. Add the release to the [compatibility matrix](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/guide/start/compatibility.adoc) in the user guide
5. Verify that all new features are cover in the user guide
6. Prepare the release 
`mvn clean install release:prepare -Ddocker -Dts.all`
7. Perform the release 
`mvn clean release:perform -Ddocker -Dts.all`
8. Release the artefacts in the [Nexus Repository](https://repository.jboss.org/nexus)
9. Draft a [new release](https://github.com/wildfly-extras/wildfly-camel/releases) in GitHub
10. Add release notes to the GitHub release
11. Attach the wildfly-camel-patch to the GitHub release
12. Attach the wildfly-camel-docs-userguide to the GitHub release
13. Publish the GitHub release

## Update the project documentation

1. Regenerate the documentation from the release tag
`asciidoctor -a version=4.5.0 docs/guide/index.adoc`
2. Sync the generated `docs/guide/index.html` file over to the `gh-pages` branch along with the `images` and `sources` directories
3. Update `sources/wildfly-camel-imagestream.json` with the new release number
`sed -i 's/4.4.0/4.5.0/g' sources/wildfly-camel-imagestream.json`
4. Commit and push changes

## Publish the docker images

The Maven build docker profile (activated with -Ddocker) will produce images for:

```
wildflyext/wildfly-camel:latest
wildflyext/wildfly-camel:[version]
```

To push these images (or a selection of them) run the following command from within the project root directory:

```
docker/scripts/publish-docker-images.sh
```

Then follow the prompts to select the image(s) you wish to push to Docker Hub. Once complete, you can verify that everything is as expected by visiting the [wildflyext profile page](https://registry.hub.docker.com/repos/wildflyext/).

## Announce the release

1. Post a message to thecore@redhat.com
2. Post a message to fuse-engineering@redhat.com
3. Post a message to wildfly-dev@lists.jboss.org
4. Post a message to users@camel.apache.org
5. Post a message to dev@camel.apache.org
6. Post a message to wildfly-swarm@googlegroups.com
7. Go and have a celebration

__Note:__ Post individual messages.