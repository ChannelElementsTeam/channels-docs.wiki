A micro-payment system is woven into the Channels network.  Since direct transactions on the blockchain are slow and transaction costs are too high to support micro-payments, Channels has its own banking system that handles off-chain transfers between account holders.

## Distributed Banking Network

Like banking in the real world, Channels banking is also distributed -- i.e., there can be many different banks.  Each stakeholder (users, component developers, switches, etc.) establishes an account at any bank they choose.  The bank holds a balance for each account holder measured in ChannelCoin.

## Banking Functions

Anyone can create an account at any bank.  Users are free to create accounts at multiple banks if they like.  Having created an account, a user can request their account information (containing their balance) at any time.

A deposit to a Channel bank means that ChannelCoin are transferred from a user's ChannelCoin account on the blockchain into the bank's account on the blockchain.  This is mirrored by a corresponding increase in the balance in the user's bank account.  Similarly, a withdrawal corresponds to a transfer a ChannelCoin from the bank to the user's account on the blockchain.

## Transfers

The most important part of Channels banking is the transfer.  Any entity with an account can request a transfer from their account to another account.  This off-network transfer can happen quickly and inexpensively because it does not result in any blockchain transaction.  If both parties involved have accounts at the same bank, then the transaction is simple.  The bank credits one account, debits the other, and returns a signed proof-of-transfer ("receipt").

## Bank-to-Bank Transfers

Just like in the real banking world, when the recipient does not use the same bank as the sender, the sender's bank does the work to contact the recipient's bank to complete the transfer.  This is handled using a bilateral arrangement between banks.  Essentially each bank has its own account at other banks.  To complete the transfer, the sender's bank asks the recipient's bank to complete a transfer from its account into the recipient's account.  Since both banks have accounts with the other, it is only the net balance between the banks that may eventually need to be resolved on the blockchain.

There is no guarantee that every bank has a relationship with every other bank.  Some banks may accept a bank-to-bank relationship only if the other bank is willing to establish an adequate balance to cover transfers from that bank.

Anyone is free to create their own bank.  The establishment of bank-to-bank relationships is automatic if one bank is willing to establish a sufficient balance with the other bank to cover all transfers requested of that bank.  Otherwise, bank-to-bank relationships may have to be negotiated manually.  (Eventually, Channels may need to establish the equivalent of a central bank to avoid these problems.)

If a sender asks their bank to make a transfer to another account at a bank that the sender's bank does not have a relationship with, the bank may refuse the transfer request.  The sender may have to resort to creating a new account at another bank -- perhaps the recipient's bank.  But obviously this is preferably avoided.

## Bank Fees

Each bank is free to charge any fees they want as long as these fees are fully disclosed.  There is no enforcement mechanism for misbehaving banks, so users must be careful when choosing a banker, and should be cautious about maintaining a large balance at a bank.  In most cases, a user with a large balance is advised to withdraw some of that balance into their ChannelCoin account on the blockchain where it is fully secured.

## Banking Protocol

The banking protocol is based on REST services.

### Identification

The identification mechanisms for banking follow exactly the same as for channel services.  Each user has an address that is tied to a public/private key pair.  This address matches their ChannelCoin account on the blockchain.  This address is used to open an account at a bank.

Each bank is unique identified by its bank description URL.  So the combination of a bank URL and an address identifies a bank account.

### Bank Description

The Bank Description provides information about a bank.  If you know the domain associated with a bank, the recommended URL for the bank description is `/channel-bank.json'.  A GET request to this URL does not require any authentication and returns a JSON-encoded description of the banking services offered, including fees.

```json
GET /channel-bank.json
{
  "protocol": "https://channelelements.com/protocols/banking/0.1.0",
  "bank": {
    "name": "Channel Elements Bank",
    "logo": "https://example.org/s/logo.png",
    "homepage": "https://example.org",
    "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgACgcc+kl9BCV4mzBrdjqCjLc5YCEbU3XfL\nupAxf78nX50=\n-----END PUBLIC KEY-----",
    "details": {}
  },
  "implementation": {
    "name": "Channel Elements Reference Bank",
    "logo": "https://example.org/s/logo.png",
    "homepage": "https://github.com/ChannelElementsTeam/channel-server",
    "version": "0.1.0",
    "extensions": {}
  },
  "serviceEndpoints": {
    "descriptionUrl": "https://example.org/channel-bank.json",
    "homeUrl": "https://example.org",
    "restServiceUrl": "https://example.org/d/bank"
  }
}
```

### Banking REST Requests

Aside from the Bank Description, all REST requests to banking services are POSTs to the restServiceUrl for that bank (which is identified in the serviceEndpoints portion of the bank description).

All of these POST bodies are JSON-encoded and follow a similar structure:

``` json
{
  type: string;
  identity: SignedKeyIdentity | SignedAddressIdentity;
  details: any;  // type-dependent
}
```

The **type** field indicates what action is requested.  The **identity** field provides signed identification information about the user.  To open an account, this identity must include the user's public key and address.  Otherwise, it includes the user's address.  The **details** field contains additional information depending on the **type**.

### Open Account

Before doing anything else with a bank, a user must open an account.  This is done by sending a request with the type set to  `open-account`, and with a full signed identity (including public key and address).  If successful, the new account information will be returned.

```json
POST /d/bank
{
  "type": "open-account",
  "identity": {
    "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADyKtT1cQ86J8uhMPeD/IVi8zAxqJimCxc\nN0NbmgEJapE=\n-----END PUBLIC KEY-----",
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiNHJweUt1S1hSYS9PbloyeFdMUldsKzN4OTh3PSIsImFjY291bnQiOiIweGUyYmE3MjJhZTI5NzQ1YWZjZTlkOWRiMTU4YjQ1Njk3ZWRmMWY3Y2MiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUR5S3RUMWNRODZKOHVoTVBlRC9JVmk4ekF4cUppbUN4Y1xuTjBOYm1nRUphcEU9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5OTEwNjE5MDE3OSwibmFtZSI6InRlZCIsImltYWdlVXJsIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9waWN0dXJlcy90ZWQucG5nIiwiY29udGFjdE1lU2hhcmVDb2RlIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9pL1I3S2pqWiIsImV4dGVuc2lvbnMiOnt9fQ.MEYCIQCmEjpnQcNImxHFdqfFzDS_rAcrhZLEr9HQSTpYMxBNgQIhAOGJA7Q0x0d9fdnCVhLUaaVTQHfAW4QhBPPcy5MErbaV"
  },
  "details": {}
}

200 OK
{
  "accountAddress": "4rpyKuKXRa/OnZ2xWLRWl+3x98w=",
  "balance": 0,
  "lastTransaction": 0
}
```

### Transfer

To transfer funds, a user sends a request with type set to `transfer` and details that includes an arbitrary reference string (to associate this transfer with some payment or event), the amount to be transferred, and information about the bank account of the recipient, including the bankURL for the recipient's bank and their address (i.e., account).

If successful, the bank will return a receipt signed by the bank itself which can be used as proof-of-payment.  Since the bank description includes the bank's public key, anyone can verify that the signature in a receipt is valid.

```json
POST /d/bank
{
  "type": "transfer",
  "identity": {
    "address": "FreACdTXNodbHGodqI17ZJ7/opk=",
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiRnJlQUNkVFhOb2RiSEdvZHFJMTdaSjcvb3BrPSIsInNpZ25lZEF0IjoxNDk5MTA2MTg2MzQzfQ.MEUCIQCVp8t85Wn7GILA1i6QfD3f0HxP2LaQ0DqdMG2uplSQwAIgHyazNQCFZznTkTPRgbWmLxHFO84I5cVrD-UxaJax3Oo"
  },
  "details": {
    "amount": 4,
    "to": {
      "bankUrl": "https://example.org/channel-elements.json",
      "accountAddress": "4rpyKuKXRa/OnZ2xWLRWl+3x98w="
    },
    "requestReference": "ref1"
  }
}

200 OK
{
  "signedReceipts": [
    {
      "bankUrl": "https://example.org/channel-elements.json",
      "signedReceipt": "eyJhbGciOiJSUzI1NiJ9.eyJyZXF1ZXN0UmVmZXJlbmNlIjoicmVmMSIsImJhbmtSZWZlcmVuY2UiOiI5MjBmZWNkNi1kYjE3LTQ5MzUtOWY1My0wNjQxYTZiMzRjMmQiLCJhbW91bnQiOjQsInRpbWVzdGFtcCI6MTQ5OTEwNjE5OTQzNCwiZnJvbSI6eyJhY2NvdW50QWRkcmVzcyI6IkZyZUFDZFRYTm9kYkhHb2RxSTE3Wko3L29waz0iLCJiYW5rVXJsIjoiaHR0cDovL2xvY2FsaG9zdDozMTExMS9jaGFubmVsLWVsZW1lbnRzLmpzb24ifSwidG8iOnsiYmFua1VybCI6Imh0dHA6Ly9sb2NhbGhvc3Q6MzExMTEvY2hhbm5lbC1lbGVtZW50cy5qc29uIiwiYWNjb3VudEFkZHJlc3MiOiI0cnB5S3VLWFJhL09uWjJ4V0xSV2wrM3g5OHc9In0sInNpZ25lZEF0IjoxNDk5MTA2MTk5NDM4fQ.MEYCIQD8w_cEiztzOqezgkwdVliKQSEm7PfVjTx1doMBiSGltgIhAMcUYLro1E-NfD7tN3A_dx5ZMnAGWKvxW0p4GkMM9ehB"
    }
  ]
}
```

and if the signed receipt is decoded from its signature using the bank's public key:

```json
{
  "requestReference": "ref1",
  "bankReference": "920fecd6-db17-4935-9f53-0641a6b34c2d",
  "amount": 4,
  "timestamp": 1499106199434,
  "from": {
    "accountAddress": "FreACdTXNodbHGodqI17ZJ7/opk=",
    "bankUrl": "https://example.org/channel-elements.json"
  },
  "to": {
    "bankUrl": "https://example.org/channel-elements.json",
    "accountAddress": "4rpyKuKXRa/OnZ2xWLRWl+3x98w="
  },
  "signedAt": 1499106199438
}
```

### Get Account

At any time, the user can request their account information.  This is done by posting a request with type of `get-account`.  The identity information provided is a signed address.  The response provides information about the account.

```json
POST /d/bank
{
  "type": "get-account",
  "identity": {
    "address": "FreACdTXNodbHGodqI17ZJ7/opk=",
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiRnJlQUNkVFhOb2RiSEdvZHFJMTdaSjcvb3BrPSIsInNpZ25lZEF0IjoxNDk5MTA2MTg2MzQzfQ.MEUCIQCVp8t85Wn7GILA1i6QfD3f0HxP2LaQ0DqdMG2uplSQwAIgHyazNQCFZznTkTPRgbWmLxHFO84I5cVrD-UxaJax3Oo"
  },
  "details": {}
}

200 OK
{
  "accountAddress": "FreACdTXNodbHGodqI17ZJ7/opk=",
  "balance": -4,
  "lastTransaction": 0
}
```
