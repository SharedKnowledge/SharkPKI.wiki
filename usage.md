* [Setup Component](#asapcertificateexchange-shark-component)
* [Access certificates](#access-certificates)
* [Certificate creation](#certificate-creation)

# ASAPCertificateExchange Shark Component
This library follows the [Shark component concept](https://github.com/SharedKnowledge/SharkPeer/wiki).

Have a look at the javadoc of our component interface: [SharkPKIComponent](http://sharksystem.net/asap/javadocASAPCertificates/net/sharksystem/pki/SharkPKIComponent.html). Sourcecode is in the pki package: [SharkPKIComponent](https://github.com/SharedKnowledge/SharkPKI/blob/master/src/net/sharksystem/pki/SharkPKIComponent.java)

More helpful is our [UsageTest](https://github.com/SharedKnowledge/SharkPKI/blob/master/test/net/sharksystem/pki/SharkComponentUsageTests.java) that illustrates how to set up the component and call a view methods.

This library exchanges certificates during an ASAP peer encounter. This feature is available as soon as you have made this component part of your application. 

```java
SharkPeer aliceSharkPeer = new SharkTestPeerFS(ALICE_NAME, ALICE_FOLDER);
// create a component factory
SharkPKIComponentFactory certificateComponentFactory = new SharkPKIComponentFactory();
// register this component with shark peer - note: we use interface SharkPeer
sharkPeer.addComponent(certificateComponentFactory, SharkPKIComponent.class);
// get component instance - example
SharkComponent component = sharkPeer.getComponent(SharkPKIComponent.class);
// project "clean code" :) better use interfaces - unfortunately casting is unavoidable
SharkPKIComponent sharkPKIComponent = (SharkPKIComponent) component;

// add you component here
...

// launch shark peer when ready
aliceSharkPeer.start();
```

We are going to discuss the component interface in some more details.

# Access certificates
Our understanding of a certificate is explained in chapter [concepts](./Home). This library stores and exchanges [ASAP certificates](http://sharksystem.net/asap/javadocASAPCertificates/net/sharksystem/asap/pki/ASAPCertificate.html). A certificate is issued by a peer (more precisely: by a person owing this hardware / software combination). This issuer claims that a public key belongs to another peer (subject). There are getter-methods for all those parts. Peers can have a name beside their id. Have a look in the [javadoc](http://sharksystem.net/asap/javadocASAPCertificates/index.html?net/sharksystem/SharkCertificateComponent.html).

This library allows looking for a specific isser/subject combination. It also allows to find all certificates issued by or for a peer.
Assumed, that Bob has signed (issued) a certificate for Alice. Alice would be _subject_ and Bob _issuer. All methods below would produce the same certificate:

```java
// get specific certificate issued by Bob for Alice
ASAPCertificate oneCertificate = aliceComponent.getCertificateByIssuerAndSubject(BOB_ID, ALICE_ID);

// get all certificates issued by Bob
Collection<ASAPCertificate> collectionOfCerts = aliceComponent.getCertificatesByIssuer(BOB_ID);

// get all certificates issued for Alice
collectionOfCerts = aliceComponent.getCertificatesBySubject(ALICE_ID);
```

Your applications do not necessarily create certificates even if they include this PKI component. Those applications would expect that another component (which is part of this application or not) already provided certificates. Can be a good assumption. 

In that case, the PKI component would still disseminate certificates during an peer encounter. It capability to issue certificates would not be used, though. You can ignore the following sections.

# Certificate creation
Creating a certificate is a [very crucial process](./Home#identity-assurance-and-signing-failure). A subject gives its public key and its id (and name) to another peer. We call it a [credential message](http://sharksystem.net/asap/javadocASAPCertificates/net/sharksystem/asap/persons/CredentialMessage.html).

The receiving peer can create a create a certificate. It is hardly possible to overestimate the importance of accurateness in this process. It is in your hands!

This library helps to create and send credential messages. Use this code:

```java
// send credential message whenever a new peer is encountered
aliceComponent.setBehaviour(SharkCertificateComponent.SEND_CREDENTIAL_FIRST_ENCOUNTER, true);
```

This code tells the component to send a credential message to any peer we have not met yet. It is a good idea to switch this behaviour on. It is off per default, though.

## Issue a certificate
Peers can receive credential messages by implementing a listener, the [SharkCredentialReceivedListener](http://sharksystem.net/asap/javadocASAPCertificates/net/sharksystem/SharkCredentialReceivedListener.html).

```java
class CredentialListenerExample implements SharkCredentialReceivedListener {
    private final SharkCertificateComponent sharkCertificateComponent;

    public CredentialListenerExample(SharkCertificateComponent sharkCertificateComponent) {
        this.sharkCertificateComponent = sharkCertificateComponent;
    }

    @Override
    public void credentialReceived(CredentialMessage credentialMessage) {
        ...
        /* here must be very code that make absolutely sure that the 
           other peer is really what their claims to be.
        */

        // you are convince - create a certificate
        this.sharkCertificateComponent.acceptAndSignCredential(credentialMessage);
        ...
    }
}
```
That's it. A new certificate is created and signed with your Shark peer. It is immediately transmitted to all peer to which a connection is established. Now, at least one peer (issuer), most probably two peers (issuer and subject) have got a new certificate. This certificate is provided to any peer during an encounter. Certificates are automatically removed when they become invalid (default: one year).

## Certificate management
[TODO]
