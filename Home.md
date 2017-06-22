# Channels

## TLDR;

Use it because:
* It replaces email, chat, ..., but way better!
* Messages are cool interactive collaborative "cards"
* Crypto-currency powers what **isn't** in your face

Develop on it because:
* No corporate control: open-source, distributed, and competitive
* No app store:  clone, tweak, share
* You can charge for your work if you want to

## The Full Story

### Introduction

Channel Elements (or just "Channels") is a new distributed open-source communication network concept.  Think about it as a successor to email and chat, but it goes much further than that.  It is deeply integrated with a new crypto-currency called ChannelCoin powering new possibilities for personal and business communications.

### Motivation
Our motivation as developers is to re-introduce innovation into internet communications -- leading to a natural open platform replacement for email and chat, with no corporation in control.  [read more](./Motification.md)

### Core Concepts
A channel is for a conversation between two or more people made up of messages.  Channels are multiplexed onto websockets.  Users are identified to the network using only their public key.  Contracts define how a channel is used.  A new currency, ChannelCoin, is a lightweight way for anyone, including end users to price the value they are offering.  And components make the experience better, while enforcing what users do and don't want to see.  [read more](././Core-Concepts.md)

### Architecture
Users choose a client, choose the type (contract) for the channel they want, choose a service provider (switch) to host it, create the channel, open a socket to join it, grab a share code and send or post it.  Another user with the share code chooses their own client, accepts the invitation, opens a socket, and sends messages.  Clients exchange interactive "cards" built using web components. [read more](./Architecture.md)

### Channel Services
Service providers play an important but limited role in the network.  Anyone can host their own service provider, interoperable with all clients.  Their job is to host channels, managing membership, delivering messages, and storing history.  [read more](./Channel-Services-Platform.md)

### Client Platform
Anyone can build an interoperable client.  Each client may present conversations in a unique way.  Conversations themselves are containers for "cards" composed and sent by you and other participants -- simple or fully interactive web components.  These "channel components" can be loaded from GitHub directly into the client. [read more](./Client-Platform.md)

### Channel Contracts
To create a channel, you define a contract using a template.  Each template is a GitHub project that includes a web component that creates the data to be sent to the service provider to create the channel, and shared with others defining what they can and can't do, and what, if anything, anyone needs to pay.  [read more](./Channel-Contracts.md)

### Channel Components
A channel component is a special web component that conforms to an API we define.  It is how content is exchanged between users in a channel.  Channel components are crucial:  they allow innovative new ways to communicate and collaborate; and they allow the contract to be enforced, constraining how people are expected or allowed to communicate.  [read more](./Channel-Components.md)
