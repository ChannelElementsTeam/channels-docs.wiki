If a client closes the websocket, they are implicitly leaving all channels that had been joined over that socket.  If a client wants to explicitly leave a specific channel without closing the socket, it can do this by sending a 'leave' control channel message as shown below.

```json
{
  "requestId": "3",
  "type": "leave",
  "details": {
    "channelAddress": "vOb0iZhNF3if+kzA7o7cBpoFgtc=",
    "permanently": false
  }
}
```

The server will respond with a 'leave-reply' with a matching requestId as shown below.  Other channel participants will be notified accordingly.

```json
{
  "requestId": "3",
  "type": "leave-reply",
  "details": {}
}
```