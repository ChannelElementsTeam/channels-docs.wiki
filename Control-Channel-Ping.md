This protocol requires that clients respond to `ping` control channel messages sent by the server over the websocket as shown below.

The server will send a `ping` request in the control channel periodically.  The **interval** field tells the client how frequently the server will be sending these pings.  This is important because the client can use this as a way to determine if the socket is not functioning.  If the client doesn't receive another ping within a reasonable timeout after the interval has expired after the last ping, the client can assume that the socket is no longer connected to the server.

```json
{
  "requestId": "p4",
  "type": "ping",
  "details": {
    "interval": 15000
  },
}
```

The client must respond promptly with a `ping-reply` message in the control channel with a matching **requestId**.

```json
{
  "requestId": "p4",
  "type": "ping-reply",
  "details": {}
}

