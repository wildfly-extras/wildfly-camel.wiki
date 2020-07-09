# Release Procedure

## Verify WildFly-Camel Examples

Verify that the examples work with the latest snapshot

```
cd ../wildfly-camel-examples

vi pom.xml
     <version.wildfly.camel>4.8.0-SNAPSHOT</version.wildfly.camel>

mvn clean install
```
## Release the binaries

1. Close the issue [milestone](https://github.com/wildfly-extras/wildfly-camel/milestones)
2. Generate the [changelog](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/Changelog.md) `mvn clean install -f docs -Drelease`
3. Write the [release notes](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/ReleaseNotes.md)
4. Add the release to the [compatibility matrix](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/guide/start/compatibility.adoc) in the user guide
5. Verify that the examples work with the latest snapshot
6. Verify that all new features are covered in the user guide
7. Prepare the release 
`mvn release:prepare -Ddocker -Dts.all -DdevelopmentVersion=...`
8. Perform the release 
`mvn release:perform -Ddocker -Dts.all`
9. Prepare/Release the wildfly-camel-examples
10. Release the artefacts in the [Nexus Repository](https://repository.jboss.org/nexus)
11. Draft a [new release](https://github.com/wildfly-extras/wildfly-camel/releases) in GitHub
12. Add release notes to the GitHub release
13. Attach the wildfly-camel-patch to the GitHub release
14. Attach the wildfly-camel-docs-userguide to the GitHub release
15. Publish the GitHub release

## Update the project documentation

2. Sync the wildfly-camel-docs-userguide with the [gh-pages](https://github.com/wildfly-extras/wildfly-camel/tree/gh-pages) branch
4. Commit and push changes

## Publish the docker images

The Maven build docker profile (activated with -Ddocker) will produce a number of images. To push these images (or a selection of them) run the following command from within the project root directory:

```
docker/scripts/publish-docker-images.sh
```

Then follow the prompts to select the image(s) you wish to push to Docker Hub. Once complete, you can verify that everything is as expected by visiting the [wildflyext profile page](https://registry.hub.docker.com/repos/wildflyext/).

**NOTE:** The `example-camel-rest` docker image referenced from the OpenShift documentation is produced by the [camel-cxf-jaxrs](https://github.com/wildfly-extras/wildfly-camel-examples/tree/master/camel-cxf-jaxrs) example project.

## Announce the release

1. Post a message to fuse-engineering@redhat.com
2. Post a message to wildfly-dev@lists.jboss.org
3. Post a message to users@camel.apache.org
4. Post a message to dev@camel.apache.org
5. Go and have a celebration

__Note:__ Post individual messages.