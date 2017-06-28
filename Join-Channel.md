With a socket open, a client can join a channel by sending a 'join' control channel message as shown below.

Note that this control message is not sent as a string over the websocket.  It is UTF-8 encoded and carried within the **JSON message** field int the [control channel message](./Control-Channel-Messages).

```json
{
  "requestId": "1",
  "type": "join",
  "details": {
    "channelAddress": "3cnP/IO25jdvcEF4/dCEhoHBUrE=",
    "memberIdentity": {
      "address": "h2h9JjJRpa1slRIhL1u2SB2x4hQ=",
      "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiaDJoOUpqSlJwYTFzbFJJaEwxdTJTQjJ4NGhRPSIsInNpZ25lZEF0IjoxNDk4Njg2NjI2MzUyfQ.MEUCIQCWvVDOmNLR6FyPQRiHVOR7ICAokAGVJppv0SOCFylM9gIgeOZJ32UtZ37KnMN1YADXWV7_uH12LbNGFMD99xJSwg8"
    },
    "participantIdentityDetails": {}
  }
}
```

If everything is correct, the server will respond with a 'join-reply' whose requestId matches whatever was in the corresponding 'join' message, as shown below.  Other channel participants will be notified that there is a new participant on the channel.

```json
{
  "requestId": "1",
  "type": "join-reply",
  "details": {
    "channelAddress": "3cnP/IO25jdvcEF4/dCEhoHBUrE=",
    "channelCode": 1,
    "participantCode": 1,
    "participants": [
      {
        "code": 1,
        "participantIdentity": {
          "signedIdentity": {
            "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgAC7mXycI//wIvKdKXrnmBEkFIqrs5oLYHC\n4VSeF0s/Zzo=\n-----END PUBLIC KEY-----",
            "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiaDJoOUpqSlJwYTFzbFJJaEwxdTJTQjJ4NGhRPSIsImFjY291bnQiOiIweDg3Njg3ZDI2MzI1MWE1YWQ2Yzk1MTIyMTJmNWJiNjQ4MWRiMWUyMTQiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUM3bVh5Y0kvL3dJdktkS1hybm1CRWtGSXFyczVvTFlIQ1xuNFZTZUYwcy9aem89XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODY4NjYyNjM1MSwibmFtZSI6IkJvYiIsImltYWdlVXJsIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9waWN0dXJlcy9Cb2IucG5nIiwiY29udGFjdE1lU2hhcmVDb2RlIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9pLzVoR3hVSiIsImV4dGVuc2lvbnMiOnt9fQ.MEUCIQCw05VlCNXVDypIkNIwvB8Ak7RpdFQzbXrACpwiVLlIzgIgZ50HlgQe-1xIhz8ih_FFZGvLm26lmfqdlRMun9gjJpw"
          },
          "participantDetails": {}
        },
        "isCreator": true,
        "isYou": true,
        "memberSince": 1498686626392,
        "lastActive": 1498686757947
      }
    ]
  }
}
```