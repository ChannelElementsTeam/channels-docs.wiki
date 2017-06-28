After joining a channel, clients will typically want to be able to show users what has been happening on the channel recently.  To do this, the client sends a 'history' control channel message as shown in the example below.  Note that the client can effective "page" history by using the **before** and **maxCount** fields in the request.  After receiving one page of history, it can then fetch the next page using a new **before** value based on the last history-message received.  The client can also include an **after** field if the client knows that it is not interested in messages before a certain time.

```json
{
  "requestId": "2",
  "type": "history",
  "details": {
    "channelAddress": "KkinGmWM3ZfbPV3rGKcDeWEcJfY=",
    "before": 1498687756307,
    "maxCount": 10
  }
}
```

The server will respond with a 'history-reply' telling the client how much history, if any, the server has for the requested channel.

```json
{
  "requestId": "2",
  "type": "history-reply",
  "details": {
    "count": 2,
    "total": 2
  }
}
```

Immediately after sending the history-reply, the server will then begin spooling a history-message control channel message to the client for each of the requested messages as shown below.  You'll notice that the history-message doesn't appear to contain the actual message.  That is because the message is attached as the binary portion of the history-message.  That binary portion will be identical to the original binary contents of the message, so the client can use standard parsing routines to get the details.

```json
{
  "type": "history-message",
  "details": {
    "timestamp": 1498687744267,
    "channelAddress": "KkinGmWM3ZfbPV3rGKcDeWEcJfY=",
    "senderAddress": "VVTHbskGQfb3JnwP/hOPbE1hWng="
  }
}
```