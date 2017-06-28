A client is able to ask a service provider to list channels hosted by that provider in which the client's identity is a member.  The server provides a total count, and then returns a truncated list of channels sorted in reverse chronological order based on last activity on the channel.

The client can page results by adding a  `lastActiveBefore` timestamp and `limit` fields in the details.

```json
POST /d/services
{
  "type": "list",
  "identity": {
    "address": "v/KXJxQfu/WRYyUxj8IKqXBYNzg=",
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoidi9LWEp4UWZ1L1dSWXlVeGo4SUtxWEJZTnpnPSIsInNpZ25lZEF0IjoxNDk4Njg1MDE2NTA1fQ.MEQCIBpbhmTD6naootgvVSZVqj7oryvbPWJnltGM1z0MA7I8AiAYcARA9qJgpwhuuxkyIyxBFRnSqdj6dGimWU-RdhmZNg"
  },
  "details": {}
}

200 OK
{
  "total": 1,
  "channels": [
    {
      "channelAddress": "j6o7Uq70SIrHtV8KZn2JVFz2Pl4=",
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
      "isCreator": false,
      "memberCount": 2,
      "members": [
        {
          "identity": {
            "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADzJCQ15EbxhoqDxqm3glr1Fjp2c+4CnFC\narnTDJHTL0Y=\n-----END PUBLIC KEY-----",
            "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoidi9LWEp4UWZ1L1dSWXlVeGo4SUtxWEJZTnpnPSIsImFjY291bnQiOiIweGJmZjI5NzI3MTQxZmJiZjU5MTYzMjUzMThmYzIwYWE5NzA1ODM3MzgiLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQUR6SkNRMTVFYnhob3FEeHFtM2dscjFGanAyYys0Q25GQ1xuYXJuVERKSFRMMFk9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODY4NTAxNjUwNCwibmFtZSI6InRlZCIsImltYWdlVXJsIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9waWN0dXJlcy90ZWQucG5nIiwiY29udGFjdE1lU2hhcmVDb2RlIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9pL3VaZlAzQyIsImV4dGVuc2lvbnMiOnt9fQ.MEUCIQCLLZRudlnT_rzG3JO23vAHdSDuBxrzQUwmnZWUVkGuJAIgUXvz-OtNEGgOZ0f3k6DxNU9FgXdg8RDAeOGZHIS4n_E"
          },
          "isCreator": false,
          "memberSince": 1498685016523,
          "lastActive": 1498685016523
        },
        {
          "identity": {
            "publicKey": "-----BEGIN PUBLIC KEY-----\nMDYwEAYHKoZIzj0CAQYFK4EEAAoDIgADjGEIwwDP1f7thBGjguvb/JMYM/3Oomel\n/NJSFS1VVoQ=\n-----END PUBLIC KEY-----",
            "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoickhaU3lSenNqblBpTmJGNUNVTHdHdmhjQStjPSIsImFjY291bnQiOiIweGFjNzY1MmM5MWNlYzhlNzNlMjM1YjE3OTA5NDJmMDFhZjg1YzAzZTciLCJwdWJsaWNLZXkiOiItLS0tLUJFR0lOIFBVQkxJQyBLRVktLS0tLVxuTURZd0VBWUhLb1pJemowQ0FRWUZLNEVFQUFvRElnQURqR0VJd3dEUDFmN3RoQkdqZ3V2Yi9KTVlNLzNPb21lbFxuL05KU0ZTMVZWb1E9XG4tLS0tLUVORCBQVUJMSUMgS0VZLS0tLS0iLCJzaWduZWRBdCI6MTQ5ODY4NTAxMzc1NywibmFtZSI6IkJvYiIsImltYWdlVXJsIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9waWN0dXJlcy9Cb2IucG5nIiwiY29udGFjdE1lU2hhcmVDb2RlIjoiaHR0cHM6Ly9leGFtcGxlLm9yZy9pL1NUNXNiUiIsImV4dGVuc2lvbnMiOnt9fQ.MEUCIQCV6q2NK4ueCrA0xiCY-MNBdbYzURWQ_-jh0KT_YWfMEwIgK01T6PNelmLssvgXnrYbo9EvlVkaqiekO0s6oepThOs"
          },
          "isCreator": true,
          "memberSince": 1498685013800,
          "lastActive": 1498685013800
        }
      ],
      "created": 1498685013798,
      "lastUpdated": 1498685013798
    }
  ]
}
```