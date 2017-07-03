When someone asks a service provider to create a channel, they propose a "contract" for that channel which the server can accept or reject.  The contract outlines the behavior expected of the service provider and also describes the behavior expected of others who will join that channel.

Each contract is based on a "package" which can be thought of as the "template" for the contract.  It is called a package because contracts are web components that know how to present a user interface for configuring them and then can emit a contract structure.  By declaring the package for the contract, others (notably people who have been invited to join a channel) can use a nice viewer for a contract before deciding whether to accept the invitation.

The contract package emits two parts:  a **serviceContract** and a **participationContract**.   The former defines the expected behavior of the service provider.  The latter defines the expected behavior of each participant.

The **serviceContract** consists of a set of **options**:

* topology: {'many-to-many'|'many-to-one'|'one-to-many'}: defining how messages will be delivered by the server for this channel [details](./Channel-Topologies)
* history: a flag indicating whether the server will retain a history of messages sent on the channel
* maxHistoryCount: the maximum number of messages to be retained, discarding oldest ones when the limit is reached
* maxHistorySeconds: the maximum time that history messages are retained
* priority: a flag indicating whether the server will be expected to handle priority queuing for some of the messages on this channel
* maxParticipants: the maximum number of concurrent active participants that need to be supported by the server on this channel
* maxPayloadSize: the maximum size of the payload (in bytes excluding the header) that the server must be able to handle for messages to be delivered on this channel
* maxMessageRate: the maximum aggregate burst message rate (messages per second), averaged over 15 seconds, of messages being sent onto this channel (by all participants combined)
* maxDataRate: the maximum aggregate data rate (bits per second), averages over 15 seconds, of messages being sent on this channel (by all participants combined)

The **participationContract** describes how participants must act and what they can expect on this channel.