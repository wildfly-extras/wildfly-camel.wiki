The WildFly Camel Server is built using the [modular build](https://github.com/wildfly/wildfly/blob/master/build-modular/README.md) functionality to define the minimum set of subsystems and to reduce the set of binaries that are reachable. 

Currently we include and integrate with these subsystems

* logging
* camel
* deployment-scanner
* jmx
* messaging
* naming
* provision
* remoting
* security

As part of the build, we also generate automatically run the [installer](./wiki/Running-the-Installer) on the virgin wildfly server. This approach ensures that all integration tests can actually be run when installing Camel on the WildFly Application Server.