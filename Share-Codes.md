# Share Codes

A Channels share code is a URL.  There is not one unique URL for a channel.  A channel member can [request a share code](./Share-Channel.md) from the service provider and will get back the share code URL.

A share code can be exchanged with others through a variety of means.  If the channel is to remain secure, then the share code should be exchanged securely.  If it is a public channel, the share code can be posted on a web page.  Or it can be texted or emailed.

As a URL, a user can paste it into a browser address bar.  In this case, the provider should respond with an HTML web page that explains that this is a Channels share code and is intended to be used in a Channels-compatible client.  The provider is free to offer a specific client or a list of clients.  But the user should understand that they can use any Channels-compatible client.

When the user gives a client the share code, the client will fetch the same URL, but will include an Accepts header to indicate that it wants JSON-encoded information about the invitation.

```
GET https://example.org/i/7FU7f3A
Accept: application/json

200 OK
{
  "protocol": "https://channelelements.com/protocols/client-server/0.2.0",
  "invitationId": "cb9d7880-06ad-49ee-ba3e-743acc20a29f",
  "channelInfo": {
    "channelAddress": "TuW79gocDNPxISkVKHGk3uD3GQc=",
    "contract": {
      "package": "https://github.com/ChannelElements/channels-standard-contract",
      "serviceContract": {
        "options": {
          "history": true,
          "maxHistoryCount": 1000
          "priority": false,
          "topology": "many-to-many"
        },
        "extensions": {}
      },
      "participationContract": {
        "type": "https://channelelements.com/protocols/card-exchange/0.1.0",
        "extensions": {}
      }
    },
    "memberCount": 3,
    "created": 1498499524000
  }.
  "serviceEndpoints": {
    "descriptionUrl": "https://example.org/channel-elements.json",
    "homeUrl": "https://example.org/channelElementsServices.html",
    "serviceUrl": "https://example.org/d/services"
  },
  "extensions": {}
}
```

### protocol
This indicates the protocol supported by the server that is hosting this channel.  It is the same **protocol** returned in a [discovery](./Discovery.md) response for that provider.

### invitationId
This will be needed if the user chooses to [accept](./Accept-Channel.md) the invitation.

### channelInfo
This includes a subset of the information about the channel -- sufficient for a user to decide whether they want to accept the invitation.  (Full information is available only to channel members using [get](./Get-Channel.md).)

### serviceEndpoints
This is the same information returned during [discovery](./Discovery.md).  Of particular note is the **serviceUrl** which is the URL where REST services will be accessed if the user chooses to accept.

### extensions
When sharing the channel, the user/client may choose to include additional information that may be relevant to other users but is not relevant to the service provider.  The extensions object is for such information and its structure is not specified.