All WildFly Camel integration tests are based on [Arquillian](http://arquillian.org). 

The integration tests are best executed against a [running server](./Building-the-Server#running-the-server).


	[tdiesler@localhost wildfly-camel]$ cd itests
	[tdiesler@localhost itests]$ mvn clean install
	
	-------------------------------------------------------
	 T E S T S
	-------------------------------------------------------
	Running org.wildfly.camel.test.jms.MessagingTestCase
	Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.11 sec
	Running org.wildfly.camel.test.provision.FeatureProvisionTestCase
	Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.291 sec
	Running org.wildfly.camel.test.smoke.BeanTransformTestCase
	Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.201 sec
	Running org.wildfly.camel.test.smoke.SimpleTransformTestCase
	Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.171 sec
	Running org.wildfly.camel.test.smoke.SpringBeanDeploymentTestCase
	Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.713 sec
	Running org.wildfly.camel.test.smoke.SpringBeanTransformTestCase
	Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.451 sec
	Running org.wildfly.camel.test.smoke.SpringContextDeploymentTestCase
	Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.404 sec
	Running org.wildfly.camel.test.smoke.SpringContextTestCase
	Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.327 sec
	Running org.wildfly.camel.test.smoke.SystemContextTestCase
	Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.09 sec
	
	Results :
	
	Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
	
	[INFO] ------------------------------------------------------------------------
	[INFO] BUILD SUCCESS
	[INFO] ------------------------------------------------------------------------
	[INFO] Total time: 16.168s
	[INFO] Finished at: Fri May 24 14:47:16 CEST 2013
	[INFO] Final Memory: 60M/229M
	[INFO] ------------------------------------------------------------------------

### Running individual tests

We support execution of single tests like this

    [tdiesler@localhost itests]$ mvn -Dtest=MessagingTestCase test

### Running tests from the IDE

To run the tests from the IDE you need to set these [system properties](https://github.com/tdiesler/wildfly-camel/blob/master/itests/pom.xml#L12)

      -Djava.util.logging.manager=org.jboss.logmanager.LogManager
      -Dwildfly.camel.home=${workspace_loc:wildfly-camel-build}/target/wildfly-camel-1.0.0-SNAPSHOT

### Debugging the running Server

Remote debugging can be enabled in [bin/standalone.conf](https://github.com/wildfly/wildfly/blob/master/build/src/main/resources/bin/standalone.conf)