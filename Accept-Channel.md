# Accept Channel

With information retrieved from a share code, the user may decide to accept the invitation.  To do this, an **accept** request is made using REST services. 

This will look like this:

```
POST /d/services
{
  "identity": {
    "info": {
      "address": "R3QBbsMOdpx+weiaG9Gqx9cDViE=",
      "account": "0x4774016ec30e769c7ec1e89a1bd1aac7d7035621",
      "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADDgr01UHiADd1H80+A2RkHRmngv35OxMB\nygq2n0VhtTQ=\n-----END PUBLIC KEY-----",
      "signedAt": 1498504760340,
      "name": "Ted"
    },
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiUjNRQmJzTU9kcHgrd2VpYUc5R3F4OWNEVmlFPSIsImFjY291bnQiOiIweDQ3NzQwMTZlYzMwZTc2OWM3ZWMxZTg5YTFiZDFhYWM3ZDcwMzU2MjEiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUREZ3IwMVVIaUFEZDFIODArQTJSa0hSbW5ndjM1T3hNQlxueWdxMm4wVmh0VFE9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODUwNDc2MDM0MCwibmFtZSI6InRlZCJ9.MEYCIQCxdMH24t2Vx4bcKYxgSQcbxzcpUlQF5bRCSpN-M1ysPwIhAJh5n5PnSyVSe9Z_6mMypC9HDcbUwlxXPntspHASDJxG"
  },
  "type": "accept",
  "details": {
    "invitationId": "pg2QfM",
    "memberContract": {
      "notificationType": "none"
    }
  }
}

200 OK
{
  "channelAddress": "2UCjrRQQIuNKhjhb18HkfNsh7lQ=",
  "transportUrl": "wss://example.org/transport/s1",
  "contract": {
    "package": "https://channelelements.com/contracts/channel/standard",
    "serviceContract": {
      "options": {
        "history": true,
        "topology": "many-to-many",
        "priority": false,
        "maxDataRate": 65535,
        "maxHistoryCount": 1000,
        "maxHistorySeconds": 7776000000,
        "maxMessageRate": 100,
        "maxParticipants": 1000,
        "maxPayloadSize": 65535
      },
      "extensions": {}
    },
    "participationContract": {
      "type": "https://channelelements.com/contracts/channel/standard",
      "extensions": {}
    }
  },
  "isCreator": false,
  "memberCount": 2,
  "members": [
    {
      "identity": {
        "info": {
          "address": "R3QBbsMOdpx+weiaG9Gqx9cDViE=",
          "account": "0x4774016ec30e769c7ec1e89a1bd1aac7d7035621",
          "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADDgr01UHiADd1H80+A2RkHRmngv35OxMB\nygq2n0VhtTQ=\n-----END PUBLIC KEY-----",
          "signedAt": 1498504760340,
          "name": "Ted"
        },
        "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiUjNRQmJzTU9kcHgrd2VpYUc5R3F4OWNEVmlFPSIsImFjY291bnQiOiIweDQ3NzQwMTZlYzMwZTc2OWM3ZWMxZTg5YTFiZDFhYWM3ZDcwMzU2MjEiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUREZ3IwMVVIaUFEZDFIODArQTJSa0hSbW5ndjM1T3hNQlxueWdxMm4wVmh0VFE9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODUwNDc2MDM0MCwibmFtZSI6InRlZCJ9.MEYCIQCxdMH24t2Vx4bcKYxgSQcbxzcpUlQF5bRCSpN-M1ysPwIhAJh5n5PnSyVSe9Z_6mMypC9HDcbUwlxXPntspHASDJxG"
      },
      "isCreator": false,
      "memberSince": 1498504802514,
      "lastActive": 1498504802514
    },
    {
      "identity": {
        "info": {
          "address": "S0pUH5onNZ+d0W/en9SugOQ414Y=",
          "account": "0x4b4a541f9a27359f9dd16fde9fd4ae80e438d786",
          "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgAD5bTI5z0qL3ukk9hfPiOAJok9EG0HCC/C\nIl0J78cbHMI=\n-----END PUBLIC KEY-----",
          "signedAt": 1498504752529,
          "name": "Bob"
        },
        "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiUzBwVUg1b25OWitkMFcvZW45U3VnT1E0MTRZPSIsImFjY291bnQiOiIweDRiNGE1NDFmOWEyNzM1OWY5ZGQxNmZkZTlmZDRhZTgwZTQzOGQ3ODYiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUQ1YlRJNXowcUwzdWtrOWhmUGlPQUpvazlFRzBIQ0MvQ1xuSWwwSjc4Y2JITUk9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODUwNDc1MjUyOSwibmFtZSI6ImJvYiJ9.MEUCIQDASU1dThwAr_S9DYN1FejyOutXhpsS9UhfKwdVtKJZmQIgGCMO8EIJCr6vpIOZtrXPNbF_Hsif28DEREbH8WOdIjQ"
      },
      "isCreator": true,
      "memberSince": 1498504752576,
      "lastActive": 1498504753293
    }
  ],
  "created": 1498504752572,
  "lastUpdated": 1498504752572
}
```