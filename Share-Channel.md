When a member of a channel wants to invite someone else to the channel, it needs to generate a share code.  This is done by making a REST request.  For example,

```json
POST /d/services
{
  "type": "share",
  "identity": {
    "address": "uAzLqrVmwzbe7vnx3B4vns8YdpM=",
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoidUF6THFyVm13emJlN3ZueDNCNHZuczhZZHBNPSIsInNpZ25lZEF0IjoxNDk4NjgyNTIzNTc1fQ.MEUCICfJDkuyPSfDGERitQovq5DqZ6C-zK8fsA70C2aLGdAjAiEA5S3ufWlsBLSvTMvFHHRmXMS1No8sg4A9VXLDUMzPTWk"
  },
  "details": {
    "channel": "8m3ZlK7q3CU+wdNqXrNy0kwmnL4=",
    "extensions": {
      "description": "You'll find this conversation exciting!"
    }
  }
}

200 OK
{
  "shareCodeUrl": "https://example.org/i/zAvROS"
}
```
