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
KUBE="docker run --rm -i --net=host openshift/origin kube"
$KUBE apply -c http://git.io/xxWK2g
```

In order to test out the application, we need the IP address of the pod containing our three Wildfly app servers. To get the IP run:

```
$KUBE list services
```

You should see some output on the console like the following:

```
Name                    Labels              Selector                                  IP                  Port
----------              ----------          ----------                                ----------          ----------
kubernetes                                  component=apiserver,provider=kubernetes   172.121.17.2        443
kubernetes-ro                               component=apiserver,provider=kubernetes   172.121.17.1        80
wildfly-camel-service                       name=wildfly-camel-rest-pod               172.121.17.3        8081
```

The last entry in the list named 'wildfly-camel-service' is our pod running the camel-rest demo. The IP address is 172.121.17.3 and the host port is 8081. With this information, you can open a browser and hit the Camel REST endpoint URL:

http://172.121.17.3:8081/example-camel-rest/rest/greet/hello/kermit

You should see a greeting displayed in the browser of 'Hello kermit'.