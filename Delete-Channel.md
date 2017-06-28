There is not necessarily any need to delete channels.  However, if needed, the channel can be deleted by making a REST call.  Note that only the channel creator is allowed to delete it.

```json
POST /d/services
{
  "type": "delete",
  "identity": {
    "address": "pGMqwe1ZV8bJMU64gZ6RfLvMY0c=",
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoicEdNcXdlMVpWOGJKTVU2NGdaNlJmTHZNWTBjPSIsInNpZ25lZEF0IjoxNDk4NjgzMjE0MjQ3fQ.MEUCIQC52P_RXlQIJkWG2UM1l7ZU1lrv8YiOXVmvyH3qZVSrYwIgJ403UwQiaez0hy30Ms0WuhdDlkeJQ3oGZ8IRcEAo9gI"
  },
  "details": {
    "channel": "B0xIp/EyJSfk0NkxiywVPwZcqYI="
  }
}

200 OK
{}
```

If the channel is active (i.e., has active participants), they will receive a `notify-channel-deleted` notification after which messages to that channel will not be accepted for delivery.