# Security

The following WildFly / Camel security concerns need to be thought about:

## Route Security

How do we secure access to and from Routes. The Camel documentation cites [Spring Security](http://camel.apache.org/spring-security.html) as a current means of achieving this. How would we do something similar with WildFly?

## Payload security

How do we support encrypting / decrypting message payloads or sections of a message payloads? At present, Camel provides the following components to help with this:

* [XML Security Data Format](http://camel.apache.org/xmlsecurity-dataformat.html)
* [XML Secirty Component](http://camel.apache.org/xml-security-component.html)
* [Crypto Data Format](http://camel.apache.org/crypto.html)
* [Crypto Component](http://camel.apache.org/crypto-digital-signatures.html)   

How can WildFly provide this capability?

## Endpoint security

Some Camel components provide mechanisms to secure their endpoints to ensure that message payloads are encrypted.

For example the following currently supported WildFly / Camel components provide SSL / TLS configuration options:

* netty4
* ActiveMQ
* FTP
* JMS
* MQTT

How do we wish to support this within WildFly?

HTTP endpoint security for JAX-RS and JAX-WS is handled easily enough using standard WildFly / JEE security configuration.