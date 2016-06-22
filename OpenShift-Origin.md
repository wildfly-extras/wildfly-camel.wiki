### Install OpenShift 

Follow the instructions on [Try Origin](https://www.openshift.org). We use the [all-in-one VM](https://www.openshift.org/vm/) approach through a Vagrant VirtualBox VM

After you have installed Vagrant and VirtualBox, run:

```
$ vagrant init thesteve0/openshift-origin
$ vagrant up
```

This should now allow you to ssh into the VM

```
$ vagrant ssh
Last login: Mon Feb  8 09:06:26 2016 from 10.0.2.2
```
and use the OpenShift cmd line client

```
$ oc login
Authentication required for https://localhost:8443 (openshift)
Username: admin
Password: admin
Login successful.

You have access to the following projects and can switch between them with 'oc project <projectname>':

  * default (current)
  * openshift
  * openshift-infra
  * sample

Using project "default".
```

The OpenShift Web Console should be available on: https://10.2.2.2:8443/console

### Docker access 

The docker deamon running in the Vagrant VM needs be exposed on the network. The Vagrant shell provisioner automatically adds a few deamon options to the original OpenShift environment

```
[vagrant@origin ~]$ cat /etc/sysconfig/docker
# Additional startup options for the Docker daemon
OPTIONS="-H tcp://127.0.0.1:2375 -H unix:///var/run/docker.sock"
```

On you local machine, setup route to the Vagrant VM

```
$ sudo cat /etc/hosts
10.2.2.2    vagrant.origin
```

and a few Docker related environment variables for the project maven build

```
export DOCKER_HOST=tcp://vagrant.origin:2375
export DOCKER_IP=vagrant.origin
```

Port forwarding must be enabled in the generated [Vagrantfile](../blob/master/Vagrantfile)

```
  config.vm.network "forwarded_port", guest: 8080, host: 8080
  config.vm.network "forwarded_port", guest: 8443, host: 8443
  config.vm.network "forwarded_port", guest: 2375, host: 2375
```