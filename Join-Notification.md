When a new participant joins a channel (using the websocket), all other active participants are sent a notification as shown below:

```json
{
  "type": "join-notification",
  "details": {
    "channelAddress": "aaJZ+7ekEyBP1tVPaq1UAWh3H8M=",
    "memberIdentity": {
      "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADC8k2h+V7qLDvxeVZ+1tocaO9BSnTuttn\nnUSzJjmiUVQ=\n-----END PUBLIC KEY-----",
      "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiakdpVEp6VzI2blNLczVRVVRxekI0TEZJUktvPSIsImFjY291bnQiOiIweDhjNjg5MzI3MzViNmVhNzQ4YWIzOTQxNDRlYWNjMWUwYjE0ODQ0YWEiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQURDOGsyaCtWN3FMRHZ4ZVZaKzF0b2NhTzlCU25UdXR0blxublVTekpqbWlVVlE9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODY4ODg4ODY1NiwibmFtZSI6InRlZCIsImltYWdlVXJsIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9waWN0dXJlcy90ZWQucG5nIiwiY29udGFjdE1lU2hhcmVDb2RlIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9pL3pSdnZqUyIsImV4dGVuc2lvbnMiOnt9fQ.MEUCIFVlVKGLQtbuMojyXDWj2tvdEX-E3NPZIM4V5J_J1J0MAiEAr8BL-qbjywtsV3RtaO0OJrsFeg68RublonK-n-tgYHM"
    },
    "participantCode": 2,
    "participantDetails": {}
  }
}
```

It is up to the recipient to validate the **signature** within the **memberIdentity** in order to get the full identification information about the member that has joined.

Messages received on the websocket for this channel that carry a sender code matching the **participantCode** shown here were sent from the participant referenced in this message.
