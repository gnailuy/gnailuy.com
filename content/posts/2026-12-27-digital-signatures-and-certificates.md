---
title: Digital signatures and certificates
date: 2026-12-27 10:59:00 +0800
url: /internet/2026/12/27/digital-signatures-and-certificates/
categories:
- internet
---

We use a private key to sign a message and the corresponding public key to verify the signature.
A digital certificate contains the owner's public key and other information about the owner.

<!--more-->

## Digital signature

The message owner has an asymmetric key pair: a private key and a public key.
The following steps apply to a signature algorithm that takes a message digest as input.

### Sign the message

1. Use a hash algorithm to calculate the message digest `MD1`.
2. Sign `MD1` with the message owner's private key to get a digital signature `DS`.

### Check the digital signature

1. Use the same hash algorithm to calculate the digest `MD2` of the received message.
2. Use the message owner's public key to verify `DS` against `MD2` to check the integrity of the message.

## Digital certificate

A signed certificate contains the owner's public key, information about the owner, and a digital signature.

- When a certificate authority (CA) issues a certificate, the CA signs it with its private key.
- When the owner signs the certificate with the private key corresponding to the public key in the certificate, it is a *self-signed certificate*.

## Certificate authority (CA)

A CA verifies the identity of a website when the site owner requests a certificate.
For a domain-validated certificate, the CA checks that the site owner controls the domain.

### Root and intermediate certificates

A root CA has a private key and a public key.
It keeps the private key secret and includes the public key in its root certificate.
The root CA signs its own certificate with its private key.

To avoid using the root private key frequently, the root CA typically uses it to sign intermediate CA certificates.
The intermediate CAs use their own private keys to sign certificates for websites.

An intermediate CA certificate has a critical X.509 v3 Basic Constraints extension with `CA:TRUE`.
This allows clients to use the public key in the certificate to verify signatures on other certificates.

### Website certificate

To get a website certificate, the site owner:

1. Proves control of the domain by completing the CA's [challenges](https://letsencrypt.org/docs/challenge-types/).
2. Provides the website information and a public key.
3. Gets a certificate signed with the private key of an intermediate CA.

The website certificate typically has `CA:FALSE`, so clients will not accept it as a CA certificate.

In both cases, the constraint is part of the certificate signed by the issuer.
It cannot be changed without invalidating the signature.

### Chain of trust

The client trusts the root CA certificate installed in its local trust store.
For an HTTPS website with one intermediate CA, the client uses:

- The root CA's public key to verify the signature on the intermediate CA certificate.
- The intermediate CA's public key to verify the signature on the website certificate.

The client trusts the root certificate and validates the intermediate and website certificates.
This is often referred to as a *chain of trust*.
