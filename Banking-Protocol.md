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

### Get Account

At any time, the user can request their account information.  This is done by posting a request with type of `get-account`.  The identity information provided is a signed address.  The response provides information about the account.

### Transfer

To transfer funds, a user sends a request with type set to `transfer` and details that includes an arbitrary reference string (to associate this transfer with some payment or event), the amount to be transferred, and information about the bank account of the recipient, including the bankURL for the recipient's bank and their address (i.e., account).

If successful, the bank will return a receipt signed by the bank itself which can be used as proof-of-payment.  Since the bank description includes the bank's public key, anyone can verify that the signature in a receipt is valid.