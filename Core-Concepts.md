## Distributed

Channels is a distributed network that enables distributed communication apps.  When we use the term "distributed" here, we mean that there is no central authority.  Anyone is free to implement any part of the system, and all implementations that follow our specifications will interoperate.  Everyone is free to compete in offering products, services, and components.

The Channels network is made up of six different types of entities:  clients, switches, cards, card registries, banks, and a mint.  Anyone is free to create their own implementations of any of these entities.  As long as the implementation conforms to the protocols described here, they should be interoperable with other implementations.  And anyone is free to offer one or more of these services using any implementation they want to use and can charge any amount they want for using that service.

## Channel

The central concept in this network is a **channel**.  A channel is a way for users to exchange information -- offline (like email), online (like chat), or real-time (like video conferencing).  A channel has a set of _members_.  We call members that are currently active on the channel _participants_.  There can be one, two, or any number of members and/or participants.  Anyone can create a channel if they can find a switch that will host it.  The switch is responsible for delivering _messages_ between participants.  On some channels, the switch may be able to provide a full or partial history of messages to members that join (or rejoin) a channel.

## Cards

The second unique concept in Channels is based on web components.  In a distributed network, a classic problem is the "lowest common denominator" effect.  That is, if 10 users are trying to have a conversation, you need to limit communication based on the abilities of the least-able client.  For example, if we are using a distributed group chat application -- some may be using a client with a nifty feature that enables screen sharing, for example.  But that can't happen if one of the participants is using a client that doesn't support that feature.

We solve this problem using _dynamic web components_.  Instead of just communicating the _data_ when sending a message, you also communicate the _card_ you need to view (or even interact) with that data.  Web components is a browser technology that is now standardized and enables new components to be dynamically introduced into a web page.  Even if you're using a native client, you can use a browser component in the UI to take advantage of this.

## Open

Channels is a set of protocols governing how clients talk to service providers, how certain service providers talk to each other, how channels are negotiated, how components are exchanged, and more.  But in order to foster development we are also building full open-source reference implementations of the various pieces -- each separately.  Our goal is to encourage a community of like-minded developers to work together to establish a strong footing.

## Simple and Secure

Wherever possible, we're building on tried and true existing protocols and maximizing simplicity.  That means using HTTPS, web sockets, JSON, public key encryption, blockchain, as well as many other standards or pseudo-standards.

We want the system to be as secure as needed, while not making anything more complex than it needs to be.  End-to-end encryption is possible, but not mandatory.  But identity is tightly regulated.

## Identity

Unlike most communication networks today, the idea of identity is very simple in Channels.  You have as many identities as you want -- and each is represented by a public key.  The network ensures that if you claim an identity based on a public key, you can prove that you hold the corresponding private key.

So in Channels, the only equivalent of an email address or a twitter handle or a facebook name is a public key -- a "random" string of bytes.  It is up to the client applications to exchange additional identification if and when desired.  But the network itself needs nothing else.

The obvious question is, "Then how do I contact someone?"  The answer is easy.  You don't.  In Channels, you never contact a user.  You connect to a channel.  To do that, you need a sharecode for the channel.  A sharecode is just a URL that you give to any Channels-compatible client and you will be able to connect to that channel.  Depending on the situation, sharecodes can be carefully guarded or posted on a public website.  Almost anything is possible.

If you want a way for anyone to contact you, you are free to create a many-to-one channel just for that purpose.  Then you can hand out (or post) a sharecode to that channel so that anyone can reach you.

## Contracts

The two most important new concepts unique to Channels are _contracts_ and _cards_ and these are deeply intertwined.

When someone creates a channel, they enter into a contract with a provider.  That contract governs what both sides can expect for services on that channel:  performance, capacity, latency, features, storage, etc.  And pricing.  We're used to "free" internet services.  But they're not really free, are they?  So the user and provider agree on how much the user will have to pay for those services.  The channel creator is responsible for the full cost of the contract.

Remember, of course, that the user and provider may agree on a price of zero.  But they don't have to.  Providers can compete based on any number of different factors.  We anticipate that many providers will use a "freemium" model -- giving some services away for free and charging for value-added services.

Even more radical is that all members of a channel enter into a contract as well.  Channels for communicating with your friends may be "free".  But imagine the possibilities when, for example, you can use a channel carrying valuable content where the recipients pay for that content.  Or a "promtions" channel where recipients actually get paid to receive (and engage) with content.  Or perhaps you simply want to charge someone new if they want to reach out to you -- as a way to inhibit unsolicited marketing.

## Currency

As soon as one talks about pricing and contracts, one immediately faces the issue of payments and currency.  Channels is built on top of a new crypto-currency called ChanneCoin.  ChannelCoin is built on top of the popular Ethereum blockchain network.  This means that if and when you enter into a channel contract with others where there is an exchange of value, there needs to be a way to pay for that value.  Using ChannelCoin is how that is done.

We need a new currency because of the nature of this network and how exchanges are made.  In this network there may be thousands of "transactions" per second.  (Consider a contract where someone has to pay 1/1000th of a coin to send a message, or is paid 1/5000th of a coin to receive one.)  Using conventional blockchain transactions would not work.

Also, we want to create the right conditions for this network to flourish, and requiring everyone on the network to maintain blockchain currency accounts from the beginning would be a prohibitive barrier to new users.  This is another way in which ChannelCoin is critical.
