### Install OpenShift 

Follow the instructions on [Try Origin](https://www.openshift.org). We use the [all-in-one VM](https://www.openshift.org/vm/) approach through a Vagrant VirtualBox VM

After you have installed Vagrant and VirtualBox, run:

```
$ vagrant init thesteve0/openshift-origin
```

```
$ vagrant up
```

```
$ vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Clearing any previously set forwarded ports...
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
    default: Adapter 2: hostonly
==> default: Forwarding ports...
    default: 8080 (guest) => 8080 (host) (adapter 1)
    default: 8443 (guest) => 8443 (host) (adapter 1)
    default: 22 (guest) => 2222 (host) (adapter 1)
==> default: Running 'pre-boot' VM customizations...
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2222
    default: SSH username: vagrant
    default: SSH auth method: private key
==> default: Machine booted and ready!
==> default: Checking for guest additions in VM...
    default: No guest additions were detected on the base box for this VM! Guest
    default: additions are required for forwarded ports, shared folders, host only
    default: networking, and more. If SSH fails on this machine, please install
    default: the guest additions and repackage the box to continue.
    default: 
    default: This is not an error message; everything may continue to work properly,
    default: in which case you may ignore this message.
==> default: Setting hostname...
==> default: Configuring and enabling network interfaces...
==> default: Machine already provisioned. Run `vagrant provision` or use the `--provision`
==> default: flag to force provisioning. Provisioners marked to run always will still run.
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