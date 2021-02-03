Encryption is used to ensure that only recipients of a message can read a message. Now it becomes a bit more complex.

Encryption algorithms can be categorized in two classes: Symmetric and asymmetric algorithms. Both have their cons and pros. Symmetric algorithms are faster. Unfortunately, there is only one key – for encryption and decryption which means: Your application has to find a way to transmit this only key to the other side _in a save way_. Save always means at least: It must not be the same way as the data flow. 

Asymmetric algorithms work with two keys: The public key is used for encryption, the private key for decryption. Public key dissemination is made by means of a PKI. Luckily, this library is a PKI. Unfortunately, those algorithms are very slowly and produce a quite large result.

Fortunately, there is useful combination of both. A sender creates a symmetric key (often called _session key_). We encrypt our messages with the session key. The session key itself is encrypted with receivers’ public key. All parts have to be transmitted to a recipient: 1) encrypted message, 2) encrypted session key, 3) recipient id.

We call it [EncryptedMessagePackage](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/crypto/ASAPCryptoAlgorithms.EncryptedMessagePackage.html)

# End-to-End encryption (and trusted peers)
That is E2E encryption: Sender can encrypt messages in a way that only recipients can decrypt those messages. Code examples follow a few lines below. 

E2E encryption allows routing message even with less or not trustworthy peers. That is state of the art in Internet security. One point has to be stressed. The first router is aware of both: sender and recipient of a message. Those meta information are usually sufficient to make what we call social network analysis: Not the actual content but the fact the certain people communicate is exploited.

There are a few systems dealing with this problem: ASAP is one beside e.g. the TOR network. ASAP can be used to setup a network of trusted peers by [defining trustworthy recipients](https://github.com/SharedKnowledge/ASAPJava/wiki/Implement-an-ASAP-application#asap-peer). ASAP can be configured to perform not only Point-to-point encryption but also to avoid routing messages over unknown peers at all.

It requires some management effort but it would finally lead to system with E2E encryption but also well-known peers. There would not be any unknown element any longer in the system which has two implications:

* outsiders would not even be aware of the fact that such a communication system even exists
* there is very good chance to find information leaks

Always assumed that the security systems is not corrupted. There is hardly a more secure messaging system thinkable - beside quantum encryption. That is not topic of this chapter but end-to-end-security is.

(code how to set up aliceComponent and bobComponent is [here](./usage))
## sender encrypts
Alice wants to encrypt a message in that way. Her peer requires just a single line of code.
```java
String messageString = "From Alice, encrypted for Bob";
// produce bytes
byte[] messageBytes = messageString.getBytes();
// produce encryption package
byte[] encryptedMessagePackage = 
    ASAPCryptoAlgorithms.produceEncryptedMessagePackage(messageBytes, BOB_NAME, aliceComponent);
```
There is no way to encrypt a message without recipients public key. This method call fails if Alice has not yet received Bobs' certificate which includes its public key. This encrypted message can only be encrypted by the recipient, the owner of the fitting private key.

## receiver decrypts
Any recipient can try to decrypt such an encrypted package but only the receiver (owner of the fitting private key) will succeed.

```java
// receiver creates package from byte[] - will fail if we are not recipient
ASAPCryptoAlgorithms.EncryptedMessagePackage receivedEncryptedPackage =
    ASAPCryptoAlgorithms.parseEncryptedMessagePackage(encryptedMessagePackage);

// decrypt message
byte[] receivedMessageBytes = 
    ASAPCryptoAlgorithms.decryptPackage(receivedEncryptedPackage, bobComponent);
```
## Examples
* [Crypto examples in ASAPJava](https://github.com/SharedKnowledge/ASAPJava/blob/master/test/net/sharksystem/asap/crypto/CryptoUsage.java)
* [Crypto examples in this library](https://github.com/SharedKnowledge/ASAPCertificateExchange/blob/master/test/net/sharksystem/SharkComponentUsageTests.java). They are nearly the same. The only difference is the keystore. ASAPJava offers just a very rudimentary implementation. This library is a full PKI.
