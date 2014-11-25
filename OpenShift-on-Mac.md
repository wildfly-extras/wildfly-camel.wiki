* auto-gen TOC:
{:toc}

In this guide we show how to run a set of WildFly Camel servers on [OpenShift V3](https://github.com/openshift/origin). The initial target platform is iOS which many developers have. When done, we have a set of portable [Docker](https://www.docker.io/) containers that can be deployed onto a production platform.

![](images/architecture.png)

The example architecture consists of a set of three high available (HA) servers running REST endpoints. For server replication and failover we use [Kubernetes](http://kubernetes.io). Each server runs in a dedicated [Pod](https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/pods.md) that we access via [Services](https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/services.md).

### Installing Docker

On non-linux platforms like iOS or Windows we need to install a Docker enabled VM. [Boot2docker](http://boot2docker.io) is a lightweight Linux distribution based on [Tiny Core Linux](http://tinycorelinux.net/) made specifically to run [Docker](https://www.docker.io/) containers.

After you installed [boot2docker](http://boot2docker.io) you can start the Docker VM like this

```
$ boot2docker up
```

To work with docker in other terminal sessions we need to set a few environment variables. This can be done via `vi ~/.profile`

```
export DOCKER_TLS_VERIFY=1
export DOCKER_IP=`boot2docker ip 2> /dev/null`
export DOCKER_HOST=tcp://$DOCKER_IP:2376
export DOCKER_CERT_PATH=~/.boot2docker/certs/boot2docker-vm
```

After you set those environment variables, you can run `docker info` to verify your Docker installation.

### Running the example Container

Part of the WildFly-Camel project build is a [camel-rest](https://github.com/wildflyext/wildfly-camel/tree/master/examples/camel-rest) example that is also published as a [wildflyext/example-camel-rest](https://registry.hub.docker.com/u/wildflyext/example-camel-rest/) image.

You can run this container like this

```
docker run --rm -ti --name rest-example -p 8080:8080 wildflyext/example-camel-rest
```

and access the REST endpoint on [http://192.168.59.103:8080/example-camel-rest/rest/greet/hello/Kermit]

> Note, the IP is the network address of the boot2docker VM. It is returned by `boot2docker ip`  

### Starting OpenShift Origin

Now we can start OpenShift Origin as a Docker container

```
$ docker run -v /var/run/docker.sock:/var/run/docker.sock --net=host --privileged openshift/origin start
```

and verify the OpenShift version 

```
$ docker run -i --net=host openshift/origin version
openshift version 0.1, build 725d9ca
kubernetes v0.4-dev
```