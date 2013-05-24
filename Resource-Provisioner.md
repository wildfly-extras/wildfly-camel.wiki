The ResourceProvisioner is a service available in WildFly that ties the Resolver, Environment and Repository together. 

#### Environment

The Environment hold the runtime state of installed Resources. A Resource has associated Capabilities and Requirements. Capabilities and Requirements are namespace qualified and can have associated attributes and directives.

#### Resolver

The Resolver is a stateless component that can find a consistent wiring solution for given set of Resources with their associated Capabilities and Requirements.

#### Repository

The Repository holds the complete set of Resources that can be installed into the Environment. A Repository can delegate to other Repositories. For a given set of Requirements, the Repository returns the Capabilities that potentially qualify for a wiring solution.

#### ResourceProvisioner

For a given a set of Requirements the ResourceProvisioner first checks if the Environment already contains Capabilities that match. For the remaining set of Requirements if obtains the Resources that can provide matching Capabilities from the Repository. It installs these Resources into a copy of the Environment and lets the Resolver find a wiring solution. Installed Resource might come with additional Requirements that must also be satisfied. The ResourceProvisioner processes these Requirements recursively like above until there are no unsatisfied requirements left.

The result of this no-impact analysis is a set the Resources that need to get installed into the runtime to provide the capabilities originally asked for.

### Standard APIs

The [OSGi R5 Specification](https://www.osgi.org/members/svn/documents/trunk/project/r5/osgi.core-5.0.0.pdf) defines APIs for [Resources](http://www.osgi.org/javadoc/r5/core/org/osgi/resource/package-summary.html), [Resolver](http://www.osgi.org/javadoc/r5/enterprise/org/osgi/service/resolver/package-summary.html) and [Repository](http://www.osgi.org/javadoc/r5/enterprise/org/osgi/service/repository/package-summary.html). The ResourceProvisioner is not part of the standard (yet).

The Resource API is sufficiently abstract that it can be used independent of OSGi. 

### WildFly Camel Features

An abstract feature is a set of entries in the Repository. Here is an example of the [camel-jms](http://camel.apache.org/jms.html) feature   


    <repository xmlns="http://www.osgi.org/xmlns/repository/v1.0.0" name="PersistentRepository">
      <!-- 
        camel.jms.feature 
      -->
      <resource>
        <capability namespace="module.identity">
          <attribute name="module.identity" value="camel.jms.feature" />
          <attribute name="type" value="abstract" />
        </capability>
        <requirement namespace="module.identity">
          <attribute name="module.identity" value="org.apache.camel.component.jms" />
        </requirement>
      </resource>
      <resource>
        <capability namespace="module.identity">
          <attribute name="module.identity" value="org.apache.camel.component.jms" />
          <attribute name="type" value="abstract" />
        </capability>
        <requirement namespace="maven.identity">
          <attribute name="maven.identity" value="org.apache.camel:camel-jms:jar:2.11.0" />
        </requirement>
      </resource>
    </repository>

### Feature Provisioning

The provisioning subsystem in WildFly does not yet have a management API. Therefore we currently do the provisioning on-demand from our integration test cases.

All camel components are distributed as OSGi bundles. Initially, we don't want to introduce a dependency on OSGi however. Therefore we provision these components as WildFly modules rather than OSGi bundles.

#### The human wiring dilemma

The camel-jms component has a number of dependencies that are expressed according to the OSGi standard in the manifest. WildFly works with named dependencies to modules. It is therefore necessary to do a mapping from OSGi metadata to WildFly module identities. How this mapping can get done reliably and automatically is currently unknown. 

We therefore use an additional jboss-deployment-structure.xml descriptor that provides the missing dependency metadata

    <jboss-deployment-structure xmlns="urn:jboss:deployment-structure:1.2">
        <deployment>
            <resources>
                <resource-root path="camel-jms.jar" use-physical-code-source="true"/>
            </resources>
            <dependencies>
                <module name="javax.api"/>
                <module name="javax.jms.api"/>
                <module name="org.apache.camel.core"/>
                <module name="org.springframework.beans"/>
                <module name="org.springframework.context"/>
                <module name="org.springframework.core"/>
                <module name="org.springframework.jms"/>
                <module name="org.springframework.transaction"/>
                <module name="org.slf4j"/>
            </dependencies>
            <module-alias name="org.apache.camel.component.jms"/>
        </deployment>
    </jboss-deployment-structure>
    
It is worth mentioning that these module dependencies have been defined manually and there is no guarantee that this is the complete set. It is feasible that there is a code path in camel-jms that causes a class load from a package that is not part of the set above. 