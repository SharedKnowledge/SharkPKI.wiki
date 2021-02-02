Encryption is used to ensure that only recipients of a message can read a message. Now it becomes a bit more complex.

Encryption algorithms can be categorized in two classes: Symmetric and asymmetric algorithms. Both have their cons and pros. Symmetric algorithms are faster. Unfortunately, there is only one key – for encryption and decryption which means: Your application has to find a way to transmit this only key to the other side _in a save way_. Save always means at least: It must not be the same way as the data flow. 

Asymmetric algorithms work with two keys: The public key is used for encryption, the private key for decryption. Public key dissemination is made by means of a PKI. Luckily, this library is a PKI. Unfortunately, those algorithms are very slowly and produce a quite large result.

Fortunately, there is useful combination of both. A sender creates a symmetric key (sometime called _session key_). This session key is used to encrypt the message. The session key itself is encrypted with receivers’ public key. All parts have to be transmitted to a recipient: 1) encrypted message, 2) encrypted session key, 3) recipient id.

We call it [EncryptedMessagePackage](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/crypto/ASAPCryptoAlgorithms.EncryptedMessagePackage.html)

Alice wants to encrypt a message in that way. Her peer requires just a single line of code.
```java
byte[] encryptedMessagePackage = 
    ASAPCryptoAlgorithms.produceEncryptedMessagePackage(message, BOB_NAME, aliceComponent);
```
This call fails of their is no certificate (no public key) for Bob. This message can only be decrypted from Bob. In other words, it can be sent with a network of independent peers until it reaches it recipient.

```java
[TODO]
```
