## WildFly Camel Roadmap (Draft)

[Milestone 2.2.0](https://github.com/wildflyext/wildfly-camel/milestones/2.2.0)

This is going to be the next release of the Camel subsystem for WildFly-8.x. 

The focus for this release is on integrating the remaining set of camel components that are also supported by [SwitchYard](http://switchyard.jboss.org) and a thorough security review for all camel components that work with WildFly managed endpoints (i.e. ws, rest, mail, jms)

* Roadmap planning ends 16-Feb-2015
* Expected release date is **01-Apr-2015**. 

### Components

* [#32](../issues/32) Provide camel-quartz integration
* [#33](../issues/33) Provide camel-rss integration
* [#34](../issues/34) Provide camel-saxon integration
* [#35](../issues/35) Provide camel-script integration
* [#36](../issues/36) Provide camel-soap integration
* [#37](../issues/37) Provide camel-sql integration
* [#157](../issues/157) Provide camel-servlet integration
* [#158](../issues/157) Provide camel-http4 integration
* [#159](../issues/159) Provide camel-restlet integration
* [#161](../issues/161) Provide camel-ejb integration
* [#162](../issues/162) Provide camel-dozer integration
* [#237](../issues/237) Provide camel-rest integration
* [#245](../issues/245) Provide camel-file integration

### Features

* [#199](../issues/199) Make set of wired camel components configurable
* [#206](../issues/206) Provide multiple Camel config files per deployment
* [#233](../issues/233) Make deployed camel context CDI injectable
* [#234](../issues/234) Add support for camel datamapper
* [#238](../issues/238) Add support for spring boot annotation processing

### Tasks

* [#248](../issues/248) Review and improve JAX-WS example
* [#249](../issues/249) Review and improve JAX-RS example
* [#250](../issues/250) Review and improve ActiveMQ/JMS example
* [#251](../issues/251) Provide comprehensive mail example

Please also have a look at the [whish list](Whishlist), perhaps there is something on it that you would like to see in this release.
