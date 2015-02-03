# WildFly-Camel Cloud Strategy 

> 04-Feb-2015 (Draft)

In this working document we consider various topics related to WildFly-Camel in a cloud environment. It is assumed that we deploy the WildFly-Camel runtime as a [Docker Container](https://docs.docker.com/userguide/usingdocker) in container enabled cloud environments. Although [OpenShift Origin](https://www.openshift.com/products/origin) would be the preferred target environment, the solution should not preclude the usage of other container enabled cloud environments.

1. [Build Process](./Cloud-Strategy#build-process)
2. [Patching](./Cloud-Strategy#patching)
3. [Clustering](./Cloud-Strategy#clustering)
4. [Manageability](./Cloud-Strategy#manageability)

## Build Process

Currently we use a tagged version of [jboss/wildfly](https://registry.hub.docker.com/u/jboss/wildfly) as a base image and apply a rather [large patch](https://github.com/wildfly-extras/wildfly-camel/releases) to it. 

This results in a WildFly container with 

* an additional Camel subsystem
* a large set of additional modules
* dedicated server configurations that include Camel
* a replacement startup script for user creation

The resulting container can be bootstrapped like this

```
docker run --rm -ti -p 8080:8080 -p 9990:9990 -e WILDFLY_MANAGEMENT_USER=admin -e WILDFLY_MANAGEMENT_PASSWORD=admin wildflyext/wildfly-camel
```

In the context of layered products, but also when building customised production servers, this is approach has a number of issues

1. approach not portable across WildFly versions
2. forces use of default configuration plus Camel subsystem
3. specific use of add-user hardcoded 

### Build Process Requirements 

**BUILD-REQ-001:** Allow Camel to be added to an existing configuration

It should be possible to add the Camel Subsystem to an existing server configuration.

**BUILD-REQ-002:** Allow arbitrary management operations at build time

It should be possible to execute arbitrary management operations that affect the server configuration at build time. (e.g. message destinations, data sources, jca adapters, network/subsystem configurations, deployments, etc)

**BUILD-REQ-003:** Allow application/management user setup at build time

It should be possible to setup application and management users at build time

**BUILD-REQ-004:** Allow automated container builds through [Maven](http://maven.apache.org)

It should be possible to build a customised WildFly-Camel container through Maven 

**BUILD-REQ-005:** Allow comprehensive server configuration from Dockerfile

It should be possible to comprehensively configure a server (including adding a subsystem) through `docker build` using a Dockerfile

## Patching

It is assumed that the release delivery is a tagged Docker image that is ready to run. In the case of WildFly-Camel that would be an image available through [wildflyext/wildfly-camel](https://registry.hub.docker.com/u/wildflyext/wildfly-camel/tags/manage). It is further assumed that users pick up the release delivery as base image and build their solution on top of it.

A common model for patching is that cumulative patches can be applied to production systems. It needs to be shown how a patch system would work with Docker images. 

There are various more or less valid options

* Cumulative patch results in a new delivery as tagged Docker image
* Cumulative patch updates the latest delivery image
* Cumulative patch is applied to running containers

> [TODO] Describe the target patch process 

### Patch System Requirements 

> [TODO] Define requirements for the patch system

## Clustering

The term clustering is used to mean various forms of server-to-server communication for state replication, master selection, load balancing, etc. Currently this is independent of the WildFly Domain mode and equally applies to multiple WildFly servers running in Standalone mode.

It is assumed that load balancing is handled by the cloud environment and does therefore not need to be considered here.

> [TODO] Point out how this is relevant for WildFly-Camel

> [TODO] Name the subsystems that use clustering

### Clustering Requirements

**CLTR-REQ-001:** Allow clustering to work for all subsystems in Docker/Kubernetes

## Manageability

Moving to a cloud environment may come with challenges for manageability of servers and server groups. An easy approach would be to only talk about immutable containers that cannot be accessed directly. Instead, the system is accessed through publicly exposed services that are unrelated to server management. Containers have a notion of lifeness and get replaced when they become unresponsive or otherwise unusable.

This approach is expected to work for customers that already work with immutable servers in their production environment. 

In the context of this discussion however we do not preclude manageability. Instead, we focus on additional benefits that a move to a cloud environment would bring.

Retaining access to WildFly management (i.e. console, cli, http) in a Docker/Kubernetes environment would require to run in domain mode. The domain controller would be exposed as a single entry point for the management of individual server groups. It is assumed that we run a Server per Kubernetes Pod.

### Management Requirements

**MGMT-REQ-001:** Allow standalone/domain mode to run

The release deliverable should be able to run both in Standalone and in Domain mode

**MGMT-REQ-002:** Disable management operations that do not apply

The management API should not allow access to operations or subtrees of the management model that do not apply to managed cloud environments (i.e. network configuration, adding servers, etc)

**MGMT-REQ-003:** Allow persisted domain configuration

The domain controller should not be a single point of failure. If it gets replaced persisted configuration should still be available.