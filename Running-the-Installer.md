To run the Project Distribution installer execute the following command

    [tdiesler@localhost wildfly-camel]$ cd build
    [tdiesler@localhost build]$ java -jar target/wildfly-camel-installer-1.0.0-SNAPSHOT.jar 

This should produce a welcome screen like this

<img src="images/welcome.jpg" alt="Welcome Screen" width="400px"/>

On the following screens you'll be asked to select the wildfly distro that is used to install the [Camel Subsystem](https://github.com/tdiesler/wildfly-camel/tree/master/subsystem). If you're curious checkout the [install-definition.xml](https://github.com/tdiesler/wildfly-camel/blob/master/build/src/main/resources/installer/install-definition.xml) file to see what is actually being written.
