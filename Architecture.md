# Architecture

## Elements

A ChannelElements network consists of multiple service providers, multiple clients, multiple contracts, and multiple components.  Anyone can develop a compliant service provider.  Anyone can operate their own service provider.  Anyone can develop a compliant client, contract, and/or component.  Any client will interoperate with multiple service providers concurrently.  Service providers do not need to know about each other.  Clients using different implementations can interoperate and use different ways to present the same conversation to the user.

## Service Providers

A service provider has an internet host that handles channel manager, and one or more transport switches that are also internet hosts.  Clients interact with service providers using REST services to perform certain control functions and using websockets to the transport switches for exchanging messages.  A client will typically have at most one websocket open to a given transport switch.

## Channels

End-to-end communication in a ChannelElements network takes place over _channels_.  A channel is a conceptual association between a set of members.  Each channel member may be active or inactive at any given time on a given channel.  A member that joins a channel becomes an active _participant_ in that channel and can then send and receive messages with other active participants.  A channel may also have history -- in which case a participant can send a message knowing that another member that becomes an active participant later will be able to fetch previous messages from the transport switch.  So channels can be valuable even when there are never two participants active at the same time.

## Channel Sockets

Channels are multiplexed together on a _channel socket_ between a client and the transport switch that is hosting that channel.  If all participants drop off of a channel, then the conceptual channel continues to exist, but when clients wish to rejoin that channel, they may find that it has been moved to a new transport switch.   In this way, the same channels can potentially last for years.  Or a channel may be created, joined by two or more participants, and then closed within seconds.  Channels can carry just about any content imaginable -- from simple text messages to real-time streaming media content.

## Putting it together

Let's start from a new ChannelElements client that has no prior association to any specific service provider, and see what it takes to get a channel up and running.  The client proceeds as follows, using input from the user when necessary:

1. [select a channel contract](./Channel-Contracts)
2. [select a service provider](./Selecting-a-service-provider)
3. [create a channel](./Creating-a-channel)
4. [open a socket](./Channel-Sockets)
5. [join the channel](./Joining-a-channel)

When the channel is to be shared with someone else:

1. [get a sharing code](./Sharing-a-channel)
2. make that share code available to one or more other people (through any means of communicating a URL, including a different channel)

Someone with the share code gives it to their client which will:

1. [fetch information about the share code](./Using-a-share-code)
2. [accept the invitation](./Accept-an-invitation)
3. [open a socket](./Channel-Sockets)
4. [join the channel](./Joining-a-channel)
5. [fetch history](./Channel-History)

When anyone joins or leaves a channel, the channel server will deliver in-band control notifications telling other active participants about that change.  In this way, each client can keep track of presence of members in each channel.

## Client-to-Client protocols

Once a channel is established, the provider exchanges messages between the participants according to its role in the channel contract.  The message contents being exchanged are "opaque" to the provider.  But to enable multiple client implementations to interoperate, we define client-to-client protocols.

## Card Exchange Protocol

The first client-to-client protocol is called the _card exchange protocol_.  The concept here is that messages on the channel are used to send _cards_.  A card is a channel component -- essentially a web component that presents a specific interface (API) to the host app in the browser.  To communicate in a channel, a client selects a component that they suits their need (and is compatible with the channel contract), uses the component to "compose" the card, and uses a message to send that card to other participants.  The message provides a reference to the type of channel component to be used, and the data needed to initialize it.

Other clients load the corresponding component (which can be hosted at GitHub or elsewhere online), initialize it, and this provides the UI surface on which this piece of communication happens.  Cards need not be static.  Cards can be as simple as a string of text, but can be as complex as a whole collaborative "applet".  The card exchange protocol allows cards to exchange messages with their counterparts among all participants.  This enables a vast array of possibilities for how communications can happen.

Channel contracts can optionally limit what components can be used in the channel, and can even define differential pricing based on the type of component.
