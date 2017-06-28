If the channel creator deletes the channel (using a REST request), if there are any active participants on that channel, they will be notified shortly thereafter as shown below:

```json
{
  "type": "channel-deleted",
  "details": {
    "channelAddress": "aaJZ+7ekEyBP1tVPaq1UAWh3H8M="
  }
}
```

After this point, the corresponding channel code will be invalid, and messages sent using that code will not be delivered.
