# Channels

## Introduction

Channels is a new distributed open-source communication network concept.  Think about it as a successor to email and chat, but it goes much further than that.  It is deeply integrated with a new crypto-currency called ChannelCoin powering new possibilities for personal and business communications, and giving a way for developers to get paid.

## Motivation

Our motivation as developers is to re-introduce innovation into internet communications -- leading to a natural open platform replacement for email and chat, with no corporation in control.  [read more](./Motivation)

## How It Looks to an End User

This is a bit like an anonymous email/chat system.  Each "channel" created can have any number of people and can be shared using a share code.  The channel keeps its "history" to help those arriving late.  Instead of sending a message, you send a "card" -- a pair of [web components](https://www.webcomponents.org/introduction) used for composing, viewing, and interacting with content.  Cards can be simple or complex -- including interactive "apps" right in the channel.

## Core Concepts

A channel is for a conversation between two or more people made up of "cards".  Cards are discovered and deemed trustworthy by card registries.  Cards are exchanged over "channels" which are multiplexed onto websockets.  Users are identified to the network using their public key.  Contracts define how a channel is used.  Virtual banks are used for making micro-payments, backed by ChannelCoin crypto-currency. A "mint" provides a way for end-users to mine new coins. [read more](./Core-Concepts)

## Architecture

Users choose a client, configure the contract for the channel they want, choose a switch to host it, create the channel, open a socket to join it, grab a share code and send or post it.  Another user with the share code chooses their own client, accepts the invitation, and opens a socket.  Clients exchange interactive "cards" built using web components, and selected from card registries. Payments are made using virtual banks.  And new coins are mined using a mint.  [read more](./Architecture)

## Cards

A "card" is a pair of web components that conform to a certain API.  It is how content is exchanged between users in a channel.  Cards make it possible for developers to create new ways to communicate and collaborate; and they allow a contract to be enforced, constraining how people are expected or allowed to communicate.  Cards may also be intertwined with payments.  [read me](./Card-Protocol)

## Switching

A client needs a domain name or URL to "discover" a switch.  REST services are used to create a channel, get a share code, and accept an invitation.  Channels are multiplexed over a websocket.  Control channel messages are used to join and leave channels and for presence (and other) notifications.  [read more](./Switching-Protocol)

## Banking

Most entities in the Channels network make and/or accept payments.  These payments are made through a banking system that is part of the network.  Each bank offers "accounts" to anyone that are ultimately backed by a ChannelCoin account in the blockchain.  Account holders can request transfers, withdrawals and deposits.  [details](./Banking-Protocol)

## Card Registries

Users can choose a card registry to help find cards that may be useful to them.  The card registry may also provide a way for users to know which cards they can and cannot trust.  [details](./Card-Registry-Protocol)

## Mining

End users are able to "mine" new ChannelCoins when they are active on the network.  They register with the "mint" and periodically describe what they are doing.  The mint helps them to mine the coins, that will be deposited into their designated bank account.

## Channel Contracts

To create a channel, you define a contract using a template.  Each template is a GitHub project that includes a web component that creates the data to be sent to the service provider to create the channel, and shared with others defining what they can and can't do, and what, if anything, anyone needs to pay.
