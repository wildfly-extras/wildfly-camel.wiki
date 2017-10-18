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

## Verify WildFly-Camel Examples

Verify that the examples work with the latest snapshot

```
cd ../wildfly-camel-examples

vi pom.xml
     <version.wildfly.camel>4.8.0-SNAPSHOT</version.wildfly.camel>

mvn clean install
```

## Verify WildFly-Swarm

Verify that WildFly-Swarm works with the latest snapshot

```
cp swarm/target/wildfly-camel-swarm-*.tar.gz ../wildfly-swarm/fractions/camel
cd ../wildfly-swarm/fractions/camel
tar xzf wildfly-camel-swarm-*.tar.gz

vi pom.xml
     <!-- keep in sync -->
     <version.wildfly.camel>4.8.0-SNAPSHOT</version.wildfly.camel>
     <version.apache.camel>2.19.2</version.apache.camel>

cd ../..
mvn clean install -DskipTests
mvn clean install -Punsupported -pl testsuite/testsuite-camel-cdi,testsuite/testsuite-camel-core,testsuite/testsuite-camel-cxf,testsuite/testsuite-camel-ejb,testsuite/testsuite-camel-jms,testsuite/testsuite-camel-jmx,testsuite/testsuite-camel-jpa,testsuite/testsuite-camel-ognl
```

## Release the binaries

1. Close the issue [milestone](https://github.com/wildfly-extras/wildfly-camel/milestones)
2. Prepend relevant changes to the [changelog](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/Changelog.md)
3. Write the [release notes](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/ReleaseNotes.md)
4. Add the release to the [compatibility matrix](https://github.com/wildfly-extras/wildfly-camel/blob/master/docs/guide/start/compatibility.adoc) in the user guide
5. Verify that all new features are cover in the user guide
6. Prepare the release 
`mvn release:prepare -Ddocker -Dts.all`
7. Perform the release 
`mvn release:perform -Ddocker -Dts.all`
8. Prepare/Release the wildfly-camel-examples
9. Release the artefacts in the [Nexus Repository](https://repository.jboss.org/nexus)
10. Draft a [new release](https://github.com/wildfly-extras/wildfly-camel/releases) in GitHub
11. Add release notes to the GitHub release
12. Attach the wildfly-camel-patch to the GitHub release
13. Attach the wildfly-camel-docs-userguide to the GitHub release
14. Publish the GitHub release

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

1. Post a message to thecore@redhat.com
2. Post a message to fuse-engineering@redhat.com
3. Post a message to wildfly-dev@lists.jboss.org
4. Post a message to users@camel.apache.org
5. Post a message to dev@camel.apache.org
6. Go and have a celebration

__Note:__ Post individual messages.