# Concept
This library provides a public key infrastructure (PKI). It is based on [ASAP](https://github.com/SharedKnowledge/ASAPJava/wiki), a routing protocol specialized decentralized networks, especially ad-hoc networks.

The concept is very close to PGP but easier to integrate into a ASAP environment. The library allows

* creating RSA keys
* create certificates
* exchange certificate in a pure decentralized system
* calculate a probability of correctness of a certificate

# Certificates
The very core of each certificate is a public key of a user, lets say A(lice). A public key can be used by others to a) encrypt data to be sent to the user and b) to verify a digital signature.

A PKI is as save as the relation between a real person and its public available key can be guaranteed. 

Attackers try to impersonate others. An attacker, lets call him Mallory, would another person (e.g. Bob) that he is actually Alice. Each good PKI should give Bob to verify issuers claim. That's not an issue of computer science - it is about real world. 

Receivers of a public key must ensure that this key belongs to the person (technical term: _subject_). Mallory will always try to trick others. He is to blame. But receives are even more to blame if they neglect to perform a reasonable checking. Bob should look at Mallory, ask for an ID or something like that and realize that he is not Alice.

## Signing
Receivers can create a certificate if they are convinced of _subjects'_ identity. Alice met Bob for instance. Bob is convinced that he really met Alice. He would take the public key, add the name Alice (and a view other parameters) and sign it. Bob becomes _issuer_ of a certificate.

A certificate is a proclamation of the _issuer_: 

_I, the __issuer__ (Bob), herewith proclaim, that this public key belongs to the __subject__ (Alice). I sign it._

A certificate contains at least: Subject (name, id or both), issuer (name, id or both), subjects' public key. There is usually a valid since and until timestamp.
