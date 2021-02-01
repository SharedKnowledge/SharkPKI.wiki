# Concept
A digital signature is used to ensure the identity of a sender. A sender signs its message with its private key. The message is not encrypted. Anybody with senders' public key can verify authorship. This library disseminates certificates in peer system. A certificate is a signed public key.

The following code creates a signature for a short message. 
```java
byte[] message = "From Alice and signed".getBytes();
byte[] signature = ASAPCryptoAlgorithms.sign(message, aliceComponent);
```
Signed data and data should be transmitted together. Now, any other peer could read Alice' greatings and anybody with her public key could verify her authorship.

