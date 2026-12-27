---
title: Digital signatures and certificates
date: 2026-12-27 10:59:00 +0800
url: /internet/2026/12/27/digital-signatures-and-certificates/
categories:
- internet
---

We use a private key to sign a message and the corresponding public key to verify the signature.
How do we know the public key belongs to the sender?

<!--more-->

## Digital signature

The sender has a pair of keys and keeps the private key secret.
Here is how signing and verification work for a signature algorithm that takes a message digest as input.

To sign a message, the sender:

1. Calculates a message digest `MD1` using a hash function.
2. Signs `MD1` with the private key to get a digital signature `DS`.
3. Sends the message and `DS` to the receiver.

To check the signature, the receiver:

1. Calculates a digest `MD2` of the received message using the same hash function.
2. Uses the sender's public key to verify `DS` against `MD2`.

Note that the receiver does not need a separate copy of `MD1`.
If the message has changed, the signature will no longer verify against the new digest.
Many signing and verification APIs take the message directly and calculate the digest internally.

## Digital certificate

A digital certificate binds a public key to an identity.
For example, an HTTPS certificate contains the website's domain names, its public key, the issuer's name, and a validity period.
The issuer signs this information with its private key.

There are two public keys involved when a certificate authority (CA) issues a website certificate:

- We use the CA's public key to verify the signature on the certificate.
- In a TLS 1.3 handshake with certificate authentication, we use the website's public key to verify the server's signature on the handshake.

If the owner signs the certificate with the private key corresponding to the public key in it, the certificate is *self-signed*.
A root CA certificate is usually self-signed.

## Certificate authority (CA)

### Root and intermediate certificates

A root CA can sign website certificates directly.
To avoid using the root private key frequently, the CA usually keeps it offline and uses it to sign intermediate CA certificates.
Each intermediate CA has its own key pair and uses its private key to sign the certificates it issues.

### Website certificate

To get a domain-validated certificate, the site owner:

1. Generates a key pair and keeps the private key secret.
2. Sends the public key and the domain names to the CA in a certificate signing request.
3. Proves control of the domains by completing the CA's [challenges](https://letsencrypt.org/docs/challenge-types/).

The CA can then issue the website certificate, usually signed with an intermediate CA's private key.

Both the intermediate CA and the website have a private key.
What prevents the website from issuing certificates that other clients will trust?

The X.509 [Basic Constraints](https://www.rfc-editor.org/rfc/rfc5280#section-4.2.1.9) extension tells the client whether a certificate can be used as a CA certificate:

- An intermediate CA certificate has `CA:TRUE` and marks the extension as critical.
- An end-entity certificate, such as a website certificate, cannot act as a CA. In X.509, `CA:FALSE` and an absent Basic Constraints extension both have this effect.

The issuer's signature covers these constraints.
Changing `CA:FALSE` to `CA:TRUE` would invalidate the signature.
The website can sign another certificate, but a client validating the chain will reject the website certificate as an intermediate CA.

### Chain of trust

For example, an HTTPS server usually sends the website certificate and the intermediate certificates to the client.
With one intermediate CA, the chain looks like this:

```text
Root CA certificate         (trusted by the client)
    |
    +-- Intermediate CA certificate
            |
            +-- Website certificate
```

The client uses the root CA's public key to verify the intermediate certificate, and the intermediate CA's public key to verify the website certificate.
It also checks the validity periods, the constraints on the certificates, and whether the website certificate covers the requested domain name.

The root certificate is trusted because it is in the client's trust store, not because it is self-signed.
