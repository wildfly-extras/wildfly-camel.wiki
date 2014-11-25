In this guide we demonstrate how to run a set of WildFly Camel servers on [OpenShift V3](https://github.com/openshift/origin) running on [Fedora](http://fedoraproject.org/). When done, we have a set of portable [Docker](https://www.docker.io/) containers that can be deployed onto the production platform.

![](images/architecture.png)

The example architecture consists of a set of three high available (HA) servers running REST endpoints. Each of them connects to a backend server running a JPA data base. Because this is an example about WildFly Camel, we use Camel routes from the REST endpoints to connect to the JPA backend.

### Installing Docker

To install Docker on Fedora, follow this [installation guide](https://docs.docker.com/installation/fedora/). 

### Starting OpenShift Origin

Now we can start OpenShift Origin as a Docker container

```
$ docker run -e KUBERNETES_MASTER=http://172.17.42.1:8080 -v /var/run/docker.sock:/var/run/docker.sock --net=host --privileged openshift/origin start
```

and verify the OpenShift version 

```
$ docker run -i --net=host openshift/origin version
openshift version 0.1, build 725d9ca
kubernetes v0.4-dev
```

### Starting the camel-jaxrs example application

With OpenShift started we can now ask Kubernetes to create a pod containing three camel-jaxrs Wildfly app server instances. The Kubernetes JSON configuration can be found [here](http://git.io/xxWK2g).

```
docker run --rm -i --net=host openshift/origin kube apply -c http://git.io/xxWK2g
```

If you get bored of repeatedly typing the 'docker run' statements, you can simply things by:

```
KUBE="docker run --rm -i --net=host openshift/origin kube"
$KUBE apply -c http://git.io/xxWK2g
```
