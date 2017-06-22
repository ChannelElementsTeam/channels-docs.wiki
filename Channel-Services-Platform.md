# Channel Services Platform

In some sense, Channels is a peer-to-peer network.  Clients connect to each other over the internet and exchange messages.  Many or most channels will have more than two members and the internet provides the "mesh" that interconnects them.  Most P2P networks also depend on a server for traffic delivery and other services.

In Channels, we chose to make the service provider a full part of the protocol, rather than an afterthought.  We limit the role of the service provider, and we ensure that there can be as many providers as possible, based on, perhaps, several competing implementations.  But we recognize the importance of this part of the overall solution -- and we also recognize that there will be more innovation and competition when there is an economic driver available.

## Service Provider

The service provider job is to host channels:

* manage the membership of the channel (i.e., the public keys of those permitted to access the channel along with whatever supplementary identification information about the users that is provided), 
* accept websocket connections from members that wish to participate in channels hosted by that provider, and
* provide switching services -- delivering messages between participants

Providers may optionall offer additional services on a per-channel basis:

* history: allowing participants to ask for messages previously exchanged on the channel, and
* selective priority queuing: enabling high-quality real-time media exchanges over channels co-existing with conventional messaging

A client will propose a channel contract to a provider.  They may reject it, accept it, or propose specific changes to it that would allow them to accept it.  These changes typically define  pricing terms (if any) and establish specific constraints that they may enforce -- such as on total participant counts, data rates, etc.

## Client-Provider Protocol

Clients interact with service providers using REST APIs over https and, later, using websockets.  

Review each of the following parts of this protocol:

[Discovery](./Discovery.md)

[Channel Creation](./Channel-Creation.md)

[Channel Sharing](./Channel-Sharing.md)

[Channel Socket](./Channel-Socket.md)

[Channel Participation](./Channel-Participation.md)

[Message Delivery](./Message-Delivery.md)
