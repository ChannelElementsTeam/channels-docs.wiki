Any channel member can fetch the latest information about a channel using a REST call as shown below.  The response is not shown here, but has the same structure as the response to `create` and `accept`.

```json
POST /d/services
{
  "type": "get",
  "identity": {
    "address": "wq5DmWY4XCqUrMwOtGkPv3tn8yo=",
    "signature": "eyJhbGciOiJSUzI1NiJ9.eyJhZGRyZXNzIjoid3E1RG1XWTRYQ3FVck13T3RHa1B2M3RuOHlvPSIsInNpZ25lZEF0IjoxNDk4Njg0OTA0MTAwfQ.MEUCIQCYVLRfdm36nLGWQ0StWP45WgOxp5AV65J31SPstABksAIgXFmfp6kzJ61LBkCIZNFCZ7tu7BTTGregcLfWrZ24CfM"
  },
  "details": {
    "channel": "liXyyE6Uyqnj2ff/xmQ+fESTJdI="
  }
}

200 OK
{...}
```
