# Identities

## Motivation
A great thing about email is your email address -- a globally unique identifier for you.  But the email address is also at the core of many of its problems.  With your email address, anyone can send you a message and you are at the mercy of spam filters and "smart" filters to try to deal with the deluge.  It also means that you are tied to the service provider that controls the domain contained in your email address (like gmail, yahoo, or your employer's domain). 

## Concept 
Channel's equivalent of an email address is a public key -- essentially just a large random number.  Anyone can generate their own public/private key pair and so you have complete control and as much anonymity as you want.  You keep your private key private and announce your public key wherever you want.  Encryption technology is used to sign requests with your private key knowing that others can use your public key and a signature on any information your provide to prove that you provided that information and, therefore, control the matching private key.

But unlike an email address, you can't use a public key to send a message to anyone in channels.  You need to be invited into a channel and will introduce yourself with your public key (and any other identification informaion you choose) in that channel.  So message exchange is always in the context of a channel, and membership is by invitation only.

## Addresses
A public key is a long binary sequence and for this reason is inconvenient and inefficient to refer to.  An "address" is a shorter unique representation of a public key.  If you have a public key, you can verify that an address is a match for that public key.  When public keys are exchanged in Channels, we use [pem](https://support.quovadisglobal.com/kb/a37/what-is-pem-format.aspx) and looks something like this:

```
-----BEGIN PUBLIC KEY-----
MDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADgToVwc/vznMhnKhup617AhOW/VElES/S\nqCTm0ETzIeM=
-----END PUBLIC KEY-----
```

An address is a string representation of a 160-bit number that is like a "fingerprint" of the public key based on the [Ethereum address generation technique](https://ethereum.stackexchange.com/questions/3542/how-are-ethereum-addresses-generated).  When exchanged in Channels messages, addresses are base64-encoded.  So they look something like:

```
TuW79gocDNPxISkVKHGk3uD3GQc=
```

In Channels, not only users have identities.  A channel has an identity, and therefore an address.  And other entities may have addresses as well.  Backing all of these identities is a private key and its corresponding public key, even if those keys are never explicitly exchanged.

## Signing
Many requests and messages in Channels are signed.  That means that someone else who has the public key for the originator can verify that that request or message came from the owner of the associated public key.  The public key may be contained in the message itself, or may be referenced indirectly because the message contains the address, and the recipient already has access to the associated public key.

Channels uses a variant of [JSON Web Signatures (JWS)](https://tools.ietf.org/html/rfc7515) for signing requests and messages.  All requests and messages are JSON-encoded.  One member of the JSON object is called **identity** and consists of two parts:  **info** and **signature**.  The **info** contains an **address** and may contain a **publicKey**, and possibly additional extended identification information.  

The **info** also contains a **signedAt** field containing a timestamp (milliseconds since Jan. 1, 1970 UTC) when the block was signed.  When being verified, this timestamp should be compared against the time when the recipient infers that it should have been signed to avoid "replay" security attacks.  Depending on the scenario, that may be the current time, or the time when the member joined the channel.

The **signature** portion is a base64-encoded result of encoding the complete identity object according to JWS.

For example, a **create** request to a server includes an identity portion that looks like this:

```
...
"identity": {
  "info": {
    "address": "za3ag6fCwkJCWdDE63zCmCx1mSk=",
    "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADzSOLeQ7TyKPqmXo8EHCsttppiwbmY6Z0\n252jimRiMF8=\n-----END PUBLIC KEY-----",
    "account": "0xcdadda83a7c2c2424259d0c4eb7cc2982c759929",
    "name": "Bob Hamilton",
    "imageUrl": "https://example.org/photos/bob_hamilton.png",
    "contactMeShareCode": "https://example.org/i/77Wf3G",
    "extensions": {
      "almaMater": "Stanford University"
    },
    "signedAt": 1498502533605
  },
  "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiemEzYWc2ZkN3a0pDV2RERTYzekNtQ3gxbVNrPSIsImFjY291bnQiOiIweGNkYWRkYTgzYTdjMmMyNDI0MjU5ZDBjNGViN2NjMjk4MmM3NTk5MjkiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUR6U09MZVE3VHlLUHFtWG84RUhDc3R0cHBpd2JtWTZaMFxuMjUyamltUmlNRjg9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODUwMjUzMzYwNSwibmFtZSI6ImJvYiJ9.MEUCIQCuGJHCcFXbig5G3squYng1geWHH-nety-1f7Qawn7Y_gIgH6Pqk80eIbVn64CWwWSHyDocsysK5_u2bSpNYnji9GM"
},
...
```

In this example, the **info** contains the address and signedAt which will always be present.  In the case of a **create** request, a publicKey is also required.  The **account** is an Ethereum-compatible address that is used for a ChannelCoin account and will be used for any transactions related to this channel.  The additional information is optional.  

Of particular note is the **contactMeShareCode** which is a share code for a different channel where this user can be reached directly.  You can think of this a little like an email address -- in the sense that, if provided, members can use this as a way to send a message that will be received only by the creator of that channel.

## Key Identity
For certain requests, the requester must provide their public key as well as their address.  These are the cases where the recipient has no way to know the public key _a priori_ for the address.

## Extended Identity
As far as the service provider is concerned, the only identification needed for a user is their public key (and, by extension, their address).  However, in practice, users will often want to exchange additional identification information about themselves so that others will know who they are in a given channel.  The server hosts this additional identification information as a service to channel members.  It is up to channel members to trust this information only insofar as it can be verified by other means.  

The example shown above includes extended identity information.  But note that it is optional.  Others invited to join the channel can choose to leave the channel if they don't choose to accept the identities provided by other members.
