A digital signature is used to ensure the identity of a sender. A sender signs its message with its private key. The message is not encrypted. Anybody with senders' public key can verify authorship. This library disseminates certificates in peer system. A certificate is a signed public key.

The following code creates a signature for a short message. Note: Creating a signature requires a private key. Only the alice peer can make the signing (code how to set up aliceComponent and bobComponent is [here](./usage)):

```java
byte[] message = "From Alice and signed".getBytes();
// alice peer (component) creates the signatur
byte[] signature = ASAPCryptoAlgorithms.sign(message, aliceComponent);
```
Signed data and data should be transmitted together. Now, any other peer could read Alice' greetings and anybody with her public key could verify her authorship.

```java
boolean verified = ASAPCryptoAlgorithms.verify(message, signedMessage, ALICE_ID, bobComponent);
```
Any peer (Bob in this examples) can verify. Verification would fail if a) Bob has not got a certificate from Alice or b) Alice has not signed the message with the corresponding private key.

## Examples
* [Crypto examples in ASAPJava](https://github.com/SharedKnowledge/ASAPJava/blob/master/test/net/sharksystem/asap/crypto/CryptoUsage.java)
* [Crypto examples in this library](https://github.com/SharedKnowledge/ASAPCertificateExchange/blob/master/test/net/sharksystem/SharkComponentUsageTests.java). They are nearly the same. The only difference is the keystore. ASAPJava offers just a very rudimentary implementation. This library is a full PKI.

