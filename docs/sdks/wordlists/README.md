# Channels.Wordlists

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel wordlists
* [update](#update) - Update channel wordlists

## retrieve

List every wordlist in the organization, with whether the channel uses it and how it matches. To create a wordlist or add and remove its words, use the wordlist endpoints; then turn it on for the channel with Update channel wordlists. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="python" operationID="getChannelWordlists" method="get" path="/channels/{id}/wordlists" -->
```python
from moderation_api import ModerationAPI
import os


with ModerationAPI(
    secret_key=os.getenv("MODAPI_SECRET_KEY", ""),
) as ma_client:

    res = ma_client.channels.wordlists.retrieve(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The ID of the channel.                                              |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.GetChannelWordlistsResponse](../../models/getchannelwordlistsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| errors.AuthenticationError       | 401                              | application/json                 |
| errors.PermissionDeniedError     | 403                              | application/json                 |
| errors.NotFoundError             | 404                              | application/json                 |
| errors.RateLimitError            | 429                              | application/json                 |
| errors.ModerationAPIDefaultError | 4XX, 5XX                         | \*/\*                            |

## update

Make the channel use wordlists or stop using them, and set how each one matches. Only the wordlists you send change. All changes are saved together, or none when one fails. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateChannelWordlists" method="patch" path="/channels/{id}/wordlists" -->
```python
from moderation_api import ModerationAPI
import os


with ModerationAPI(
    secret_key=os.getenv("MODAPI_SECRET_KEY", ""),
) as ma_client:

    res = ma_client.channels.wordlists.update(id="<id>", wordlists=[
        {
            "wordlist_id": "clx8k2v0e000308l4b1yq9n2c",
            "enabled": True,
            "type": "BLOCK_LIST",
            "mask": "***",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                  | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                       | *str*                                                                                                                      | :heavy_check_mark:                                                                                                         | The ID of the channel.                                                                                                     |
| `wordlists`                                                                                                                | List[[models.UpdateChannelWordlistsWordlist](../../models/updatechannelwordlistswordlist.md)]                              | :heavy_check_mark:                                                                                                         | The wordlists to change. Wordlists you leave out keep their state. All changes are saved together, or none when one fails. |
| `retries`                                                                                                                  | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                           | :heavy_minus_sign:                                                                                                         | Configuration to override the default retry behavior of the client.                                                        |

### Response

**[models.UpdateChannelWordlistsResponse](../../models/updatechannelwordlistsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| errors.BadRequestError           | 400                              | application/json                 |
| errors.AuthenticationError       | 401                              | application/json                 |
| errors.PermissionDeniedError     | 403                              | application/json                 |
| errors.NotFoundError             | 404                              | application/json                 |
| errors.RateLimitError            | 429                              | application/json                 |
| errors.ModerationAPIDefaultError | 4XX, 5XX                         | \*/\*                            |