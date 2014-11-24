In this guide we show how to run a set of WildFly Camel servers on [OpenShift V3](https://github.com/openshift/origin). The initial target platform is iOS which many developers have. When done, we have a set of portable [Docker](https://www.docker.io/) containers that can be deployed onto the production platform.

![](images/architecture.png)

The example architecture consists of a set of three high available (HA) servers running REST endpoints. Each of them connects to a backend server running a JPA data base. Because this is an example about WildFly Camel, we use Camel routes from the REST endpoints to connect to the JPA backend.

### Installing Docker

On non-linux platforms like iOS or Windows we need to install a Docker enabled VM. [Boot2docker](http://boot2docker.io) is a lightweight Linux distribution based on [Tiny Core Linux](http://tinycorelinux.net/) made specifically to run [Docker](https://www.docker.io/) containers.

After you installed [boot2docker](http://boot2docker.io) you can start it like this

```
$ boot2docker up
Waiting for VM and Docker daemon to start...
.o
Started.
Writing /Users/tdiesler/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/tdiesler/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/tdiesler/.boot2docker/certs/boot2docker-vm/key.pem

To connect the Docker client to the Docker daemon, please set:
    export DOCKER_HOST=tcp://192.168.59.103:2376
    export DOCKER_CERT_PATH=/Users/tdiesler/.boot2docker/certs/boot2docker-vm
    export DOCKER_TLS_VERIFY=1
```

and set the environment variables mentioned above

```
export DOCKER_HOST=tcp://192.168.59.103:2376
export DOCKER_CERT_PATH=/Users/tdiesler/.boot2docker/certs/boot2docker-vm
export DOCKER_TLS_VERIFY=1
```
