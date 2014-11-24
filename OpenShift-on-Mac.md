In this guide we show how to run a set of WildFly Camel servers on [OpenShift V3](https://github.com/openshift/origin). The initial target platform is iOS which many developers have. When done, we have a set of portable [Docker](https://www.docker.io/) containers that can be deployed onto the production platform.

![](images/architecture.png)

The example architecture consists of a set of three high available (HA) servers running REST endpoints. Each of them connects to a backend server running a JPA data base. Because this is an example about WildFly Camel, we use Camel routes from the REST endpoints to connect to the JPA backend.

### Installing Docker

On non-linux platforms like iOS or Windows we need to install a Docker enabled VM. [Boot2docker](http://boot2docker.io) is a lightweight Linux distribution based on [Tiny Core Linux](http://tinycorelinux.net/) made specifically to run [Docker](https://www.docker.io/) containers.