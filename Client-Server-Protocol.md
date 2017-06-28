# Channels Client-Server Protocol

## Discovery
A Channels-compatible client needs to be able to interoperate with multiple Channel servers concurrently.  To create a channel, the client needs to know which service to use.  Each service is discoverable fetching JSON from a URL.  With only the domain name of a service provider, a client should assume the service information can be fetched from /channel-elements.json.  [details](./Discovery.md)

## Share Codes
A user may receive a share code from a channel member.  Using whatever client they prefer they can use this share code to view the invitation before accepting it.  A share code is a URL that returns JSON-encoded information about the channel.  [details](./Share-Codes.md)

## Identity
To participate, a user must have an identity (or multiple) that is based on a public/private keypair.  It is up to the client to maintain a secure keystore.  Users identify themselves using their public key and a 160-bit "address" that is derivable from that key.  Requests to the server are signed using the private key so that the server (and other channel members) can verify the identity of the sender.  Users are free to attach as much or as little additional identification information about themselves as they want along with their public key (such as name, photo URL, etc.)  [details](./Identities.md)

## REST Services
There is no sign-up, registration, or sign-in process between client and server.  A client uses REST services to request actions from the server and each request includes a signed identity.  For a given service provider, the discovery and share code responses include a URL to access the REST services.  All requests are made to the same URL.  All requests are POSTs and contains a JSON-encoded body.  All responses are JSON-encoded.  All strings are UTF-8 encoded.  

Supported requests include:
* [create](./Create-Channel.md)
* [accept](./Accept-Channel.md)
* [share](./Share-Channel.md)
* [delete](./Delete-Channel.md)
* [get](./Get-Channel.md)
* [list](./List-Channels.md)

## Channel Contract
When creating a channel, the client includes a "contract" that defines how each party (members and switch) must behave.  The contract can even define pricing and other related information.  The client proposes the contract to the server when creating the channel.  The server can accept or reject the proposed contract.  If rejected, the server can provide a revised contract that would be acceptable. The contract is also available in information returned in the [invitation](./Share-Codes.md) so that other users can decide before accepting that invitation. [details](./Channel-Contract.md)  

## Membership Contract
When creating a channel or accepting an invitation, the user provides the membership contract to the server.  The server can accept or reject the request if that contract is unacceptable.  This is a contract between the client and server and is not visible to anyone else.  [details](./Membership-Contract.md)

## Channel Sockets
The information about a channel returned from [create](./Create-Channel.md) or from a [share code](./Share-Codes.md) includes a **transportUrl**.  If the client doesn't already have a websocket open to that URL, it will open one and use it to communicate on and about that channel.  Typically after leaving the last channel open on a websocket, the client will close that socket again.  

Multiple channels are multiplexed onto the same websocket based on a channel number in the message header.  Channel zero is the control channel, for the client to communicate to the server.  Other channel numbers are used to deliver messages to other channel members.

## Channel Messages
All messages exchanged over the channel socket use a consistent binary structure that includes a timestamp, channel code, sender code, behavior bits, and payload.  [details](./Channel-Messages.md)

## Control Channel Messages
Messages on the control channel (channel number zero) carry messages between client and server that have a specific structure containing a JSON-encoded payload followed by a binary portion in some cases.  [structure details](./Control-Channel-Messages.md)

Control messages sent from the client to server include:
* [join](./Join-Channel.md)
* [leave](./Leave-Channel.md)
* [history](./Channel-History.md)
* [ping-reply](./Control-Channel-Ping.md)

Control messages sent from the server to client include:
* [join-reply](./Join-Channel.md)
* [leave-reply](./Leave-Reply.md)
* [history-reply](./Channel-History.md)
* [history-message](./Channel-History.md)
* [ping](./Control-Channel-Ping.md)
* [notify-join](./Join-Notification.md)
* [notify-leave](./Leave-Notification.md)
* [notify-channel-delete](./Channel-Deleted-Notification.md)

## Putting it all together
Starting from scratch, here is how it all fits together to create a new channel and use it:

1. The client establishes an [identity](./Identities.md) for the user based on a private key
2. A user [chooses a service provider](./Discovery.md) to host a new channel
3. The client asks the service provider to [create a new channel](./Create-Channel.md)
4. The client opens a websocket to the transportUrl in the resulting channel information
5. The client sends a [join](./Join-Channel.md) control channel message on the socket and waits for the corresponding join-reply.
6. Using a REST service, the client makes a [share](./Share-Channel.md) request and gives it to someone else
7. The invited user pastes the [share code](./Share-Codes.md) into their client and that client fetches it
8. The user decides to accept and that client sends an [accept](./Accept-Channel.md) REST request to the serviceUrl in the invitation response
9. That client opens a websocket to the transportUrl in the accept response
10. That client sends a [join](./Join-Channel.md) control channel message on the socket using the channel address returned in the accept response.
11. Either client can now send messages using their assigned channel and sender codes 