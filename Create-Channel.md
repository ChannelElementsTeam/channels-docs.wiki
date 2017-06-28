<!-- markdownlint-disable MD041 -->
To create a channel, a client issues a REST request to a service provider containing the information needed to establish that channel.  If the provider returns a 200 success code, the channel has been created and is available for use.

For example, imagine a user, Bob, who wants to create a channel.  He provides his identification information and his private key to his client who generates the following identification information:

```json
{
  "address": "KgHh7b/nohPh2hUt8AtPEg/FqkE=",
  "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgACc+tS8NMsSNzkCKpkFqUe9m6k2xAabDCd\nVTHdWQFDvx0=\n-----END PUBLIC KEY-----",
  "account": "0x2a01e1edbfe7a213e1da152df00b4f120fc5aa41",
  "name": "bob",
  "imageUrl": "https://example.org/pictures/bob.png",
  "contactMeShareCode": "https://example.org/i/31VFUm",
  "extensions": {}
  "signedAt": 1498516556691,
}
```

The client send uses JWS to sign this identification information and is ready to make a REST request to create a channel.  

Notice that the identity field in the request includes both Bob's public key (since the server does not know him yet) and the base64-encoded signature.  When decoded using the public key, the server (and other members) will have the full set of identification as well as assurance that whoever has the associated private key has signed it.

```json
POST /d/services
{
  "type": "create",
  "identity": {
    "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgACc+tS8NMsSNzkCKpkFqUe9m6k2xAabDCd\nVTHdWQFDvx0=\n-----END PUBLIC KEY-----",
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiS2dIaDdiL25vaFBoMmhVdDhBdFBFZy9GcWtFPSIsImFjY291bnQiOiIweDJhMDFlMWVkYmZlN2EyMTNlMWRhMTUyZGYwMGI0ZjEyMGZjNWFhNDEiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUNjK3RTOE5Nc1NOemtDS3BrRnFVZTltNmsyeEFhYkRDZFxuVlRIZFdRRkR2eDA9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODUxNjU1NjY5MSwibmFtZSI6ImJvYiIsImltYWdlVXJsIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9waWN0dXJlcy9ib2IucG5nIiwiY29udGFjdE1lU2hhcmVDb2RlIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9pLzMxVkZVbSIsImV4dGVuc2lvbnMiOnt9fQ.MEYCIQCbFO6XsjmE8_Q7wI7EPBgh7_Kz2lscNiej-0VcTNCXBwIhAM9tQhHJNu_3HV7nDa9FJLAmXIVkzhWpWxHXhUEwb_9H"
  },
  "details": {
    "channelContract": {
      "package": "https://github.com/ChannelsTeam/contract-standard",
      "serviceContract": {
        "options": {
          "history": true,
          "topology": "many-to-many"
        },
        "extensions": {}
      },
      "participationContract": {
        "type": "https://channelelements.com/contracts/participation/standard",
        "extensions": {}
      }
    },
    "memberContract": {
      "notificationType": "none"
    }
  }
}

200 OK
  "channelAddress": "8YxT+llgukGNiYlOq8Wz/KU2soU=",
  "transportUrl": "ws://localhost:31111/transport/s1",
  "contract": {
    "package": "https://github.com/ChannelsTeam/contract-standard",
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
      "type": "https://channelelements.com/contracts/participation/standard",
      "extensions": {}
    }
  },
  "isCreator": true,
  "memberCount": 1,
  "members": [
    {
      "identity": {
        "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgACc+tS8NMsSNzkCKpkFqUe9m6k2xAabDCd\nVTHdWQFDvx0=\n-----END PUBLIC KEY-----",
        "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoiS2dIaDdiL25vaFBoMmhVdDhBdFBFZy9GcWtFPSIsImFjY291bnQiOiIweDJhMDFlMWVkYmZlN2EyMTNlMWRhMTUyZGYwMGI0ZjEyMGZjNWFhNDEiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUNjK3RTOE5Nc1NOemtDS3BrRnFVZTltNmsyeEFhYkRDZFxuVlRIZFdRRkR2eDA9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODUxNjU1NjY5MSwibmFtZSI6ImJvYiIsImltYWdlVXJsIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9waWN0dXJlcy9ib2IucG5nIiwiY29udGFjdE1lU2hhcmVDb2RlIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9pLzMxVkZVbSIsImV4dGVuc2lvbnMiOnt9fQ.MEYCIQCbFO6XsjmE8_Q7wI7EPBgh7_Kz2lscNiej-0VcTNCXBwIhAM9tQhHJNu_3HV7nDa9FJLAmXIVkzhWpWxHXhUEwb_9H"
      },
      "isCreator": true,
      "memberSince": 1498516556737,
      "lastActive": 1498516556737
    }
  ],
  "created": 1498516556733,
  "lastUpdated": 1498516556733
}
```
