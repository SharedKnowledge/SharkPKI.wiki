* [Setup Component](#asapcertificateexchange-shark-component)
* [Access certificates](#access-certificates)
* [Certificate creation](#certificate-creation)

# ASAPCertificateExchange Shark Component
This library follows the [component concept of Shark](https://github.com/SharedKnowledge/ASAPJava/wiki/SharkComponent).

[SharkCertificateComponent (javadoc)](http://sharksystem.net/asap/javadocASAPCertificates/net/sharksystem/SharkCertificateComponent.html) is the component interface. Have also a look in the [source code](https://github.com/SharedKnowledge/ASAPCertificateExchange/blob/master/src/net/sharksystem/SharkCertificateComponent.java). (Example code)[https://github.com/SharedKnowledge/ASAPCertificateExchange/blob/master/test/net/sharksystem/SharkComponentUsageTests.java] comes with the source code.

This library exchanges certificates during an ASAP peer encounter. This feature is available as soon as you have made this component part of your application. Here is an example (taken from the (example code)[https://github.com/SharedKnowledge/ASAPCertificateExchange/blob/master/test/net/sharksystem/SharkComponentUsageTests.java]):

```java
SharkPeer aliceSharkPeer = new SharkTestPeerFS(ALICE_NAME, ALICE_FOLDER);
// create a component factory
SharkCertificateComponentFactory certificateComponentFactory = new SharkCertificateComponentFactory();
// register this component with shark peer - note: we use interface SharkPeer
sharkPeer.addComponent(certificateComponentFactory, SharkCertificateComponent.class);
// get component instance - example
SharkComponent component = sharkPeer.getComponent(SharkCertificateComponent.class);
// project "clean code" :) better use interfaces - unfortunately casting is unavoidable
SharkCertificateComponent sharkCertificateComponent = (SharkCertificateComponent) component;

// add you component here
...

// launch shark peer when ready
aliceSharkPeer.start();
```

We are going to discuss the component interface in some more details.

# Access certificates
Our understanding of a certificate is explained in chapter [concepts](./Home). This library stores and exchanges [ASAP certificates](http://sharksystem.net/asap/javadocASAPCertificates/index.html?net/sharksystem/SharkCertificateComponent.html). A certificate is issued by a peer (more precisely: by a person owing this hardware / software combination). This issuer claims that a public key belongs to another peer (subject). There are getter-methods for all those parts. Peers can have a name beside their id. Have a look in the [javadoc](http://sharksystem.net/asap/javadocASAPCertificates/index.html?net/sharksystem/SharkCertificateComponent.html).

This library allows looking for a specific isser/subject combination. It also allows to find all certificates issued by or for a peer.
Assumed, that Bob has signed (issued) a certificate for Alice. Alice would be _subject_ and Bob _issuer. All methods below would produce the same certificate:

```java
// get specific certificate issued by Bob fpr Alice
ASAPCertificate oneCertificate = aliceComponent.getCertificateByIssuerAndSubject(BOB_ID, ALICE_ID);

// get all certificates issued by Bob
Collection<ASAPCertificate> collectionOfCerts = aliceComponent.getCertificatesByIssuer(BOB_ID);

// get all certificates issued for Alice
collectionOfCerts = aliceComponent.getCertificatesBySubject(ALICE_ID);

```

# Certificate creation
