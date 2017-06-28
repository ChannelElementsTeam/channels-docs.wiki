When a participant leaves a channel -- either because their socket was closed or because they explicity issued a `leave` request, other active participants will be notified accordingly as shown here:

```json
{
  "type": "leave-notification",
  "details": {
    "channelAddress": "aaJZ+7ekEyBP1tVPaq1UAWh3H8M=",
    "participantAddress": "jGiTJzW26nSKs5QUTqzB4LFIRKo=",
    "participantCode": 2,
    "permanently": false
  }
}
```

Note that after this point, this **participantCode** is no longer valid and could later be reused for a new participant joining who is not the same member.