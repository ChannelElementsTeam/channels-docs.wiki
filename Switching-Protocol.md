## Discovery

A Channels-compatible client needs to be able to interoperate with multiple Channel servers concurrently.  To create a channel, the client needs to know which service to use.  Each service is discoverable fetching JSON from a URL.  With only the domain name of a service provider, a client should assume the service information can be fetched from /channel-elements.json.  [details](./Discovery)

## Share Codes

A user may receive a share code from a channel member.  Using whatever client they prefer they can use this share code to view the invitation before accepting it.  A share code is a URL that returns JSON-encoded information about the channel.  [details](./Share-Codes)

## Identity

To participate, a user must have an identity (or multiple) that is based on a public/private keypair.  It is up to the client to maintain a secure keystore.  Users identify themselves using their public key and a 160-bit "address" that is derivable from that key.  Requests to the server are signed using the private key so that the server (and other channel members) can verify the identity of the sender.  Users are free to attach as much or as little additional identification information about themselves as they want along with their public key (such as name, photo URL, etc.)  [details](./Identities)

## REST Services

There is no sign-in process between client and server.  A client uses REST services to request actions from the server and each request includes a signed identity.  For a given service provider, the discovery and share code responses include a URL to access the REST services.  All requests are made to the same URL.  All requests are POSTs and contains a JSON-encoded body.  All responses are JSON-encoded.  All strings are UTF-8 encoded.

Supported requests include:

* [register-user](./Register-User)
* [create](./Create-Channel)
* [accept](./Accept-Channel)
* [share](./Share-Channel)
* [delete](./Delete-Channel)
* [get](./Get-Channel)
* [list](./List-Channels)

## Channel Contract

When creating a channel, the client includes a "contract" that defines how each party (members and switch) must behave.  The contract can even define pricing and other related information.  The client proposes the contract to the server when creating the channel.  The server can accept or reject the proposed contract.  If rejected, the server can provide a revised contract that would be acceptable. The contract is also available in information returned in the [invitation](./Share-Codes) so that other users can decide before accepting that invitation.

## Membership Contract

When creating a channel or accepting an invitation, the user provides the membership contract to the server.  The server can accept or reject the request if that contract is unacceptable.  This is a contract between the client and server and is not visible to anyone else.

## Channel Sockets

The information about a channel returned from [create](./Create-Channel) or from a [share code](./Share-Codes) includes a **transportUrl**.  If the client doesn't already have a websocket open to that URL, it will open one and use it to communicate on and about that channel.  Typically after leaving the last channel open on a websocket, the client will close that socket again.

Multiple channels are multiplexed onto the same websocket based on a channel number in the message header.  Channel zero is the control channel, for the client to communicate to the server.  Other channel numbers are used to deliver messages to other channel members. [details](./Channel-Sockets)

## Channel Messages

All messages exchanged over the channel socket use a consistent binary structure that includes a timestamp, channel code, sender code, behavior bits, and payload.  [details](./Channel-Messages)

## Control Channel Messages

Messages on the control channel (channel number zero) carry messages between client and server that have a specific structure containing a JSON-encoded payload followed by a binary portion in some cases.  [structure details](./Control-Channel-Messages)

Control messages sent from the client to server include:

* [join](./Join-Channel)
* [leave](./Leave-Channel)
* [history](./Channel-History)
* [ping-reply](./Control-Channel-Ping)

Control messages sent from the server to client include:

* [join-reply](./Join-Channel)
* [leave-reply](./Leave-Reply)
* [history-reply](./Channel-History)
* [history-message](./Channel-History)
* [ping](./Control-Channel-Ping)
* [notify-join](./Join-Notification)
* [notify-leave](./Leave-Notification)
* [notify-channel-delete](./Channel-Deleted-Notification)

## Putting it all together

Starting from scratch, here is how it all fits together to create a new channel and use it:

1. The client establishes an [identity](./Identities) for the user based on a private key
1. A user [chooses a service provider](./Discovery) to host a new channel
1. The user [registers](./Register-User) with the service provider
1. The client asks the service provider to [create a new channel](./Create-Channel)
1. The client [opens a websocket](./Channel-Sockets) to the transportUrl in the resulting channel information
1. The client sends a [join](./Join-Channel) control channel message on the socket and waits for the corresponding join-reply.
1. Using a REST service, the client makes a [share](./Share-Channel) request and gives it to someone else
1. The invited user pastes the [share code](./Share-Codes) into their client and that client fetches it
1. The user decides to accept and that client sends an [accept](./Accept-Channel) REST request to the serviceUrl in the invitation response
1. That client [opens a websocket](./Channel-Sockets) to the transportUrl in the accept response
1. That client sends a [join](./Join-Channel) control channel message on the socket using the channel address returned in the accept response.
1. Either client can now send messages using their assigned channel and sender codes.
1. When members join the channel, other participants will receive a [join-notification](./Join-Notification) and when they leave others will receive a [leave-notification](./Leave-Notification).