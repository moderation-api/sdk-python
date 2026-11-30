# Channels.Guidelines

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel guidelines
* [update](#update) - Update channel guidelines

## retrieve

List the channel's guidelines. A guideline is a custom policy written in plain words: an AI model checks each message against its instructions and flags it when it matches. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="python" operationID="getChannelGuidelines" method="get" path="/channels/{id}/guidelines" -->
```python
from moderation_api import ModerationAPI
import os


with ModerationAPI(
    secret_key=os.getenv("MODAPI_SECRET_KEY", ""),
) as ma_client:

    res = ma_client.channels.guidelines.retrieve(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The ID of the channel.                                              |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.GetChannelGuidelinesResponse](../../models/getchannelguidelinesresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| errors.AuthenticationError       | 401                              | application/json                 |
| errors.PermissionDeniedError     | 403                              | application/json                 |
| errors.NotFoundError             | 404                              | application/json                 |
| errors.RateLimitError            | 429                              | application/json                 |
| errors.ModerationAPIDefaultError | 4XX, 5XX                         | \*/\*                            |

## update

Add, change or delete guidelines by key. A new key adds a guideline and needs `instructions`; an existing key changes it; `enabled: false` deletes it with its instructions. Write instructions as one or two plain sentences that say what to flag. The key shows in results and rules, so use a short name such as `sales_pitch`. Only the guidelines you send change. All changes are saved together, or none when one fails. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateChannelGuidelines" method="patch" path="/channels/{id}/guidelines" -->
```python
from moderation_api import ModerationAPI
import os


with ModerationAPI(
    secret_key=os.getenv("MODAPI_SECRET_KEY", ""),
) as ma_client:

    res = ma_client.channels.guidelines.update(id="<id>", guidelines=[
        {
            "key": "sales_pitch",
            "enabled": True,
            "instructions": "Flag messages that try to sell a product or service, or ask people to contact the sender to buy something.",
        },
        {
            "key": "old_rule",
            "enabled": False,
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                   | Type                                                                                                                                        | Required                                                                                                                                    | Description                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                        | *str*                                                                                                                                       | :heavy_check_mark:                                                                                                                          | The ID of the channel.                                                                                                                      |
| `guidelines`                                                                                                                                | List[[models.UpdateChannelGuidelinesGuideline](../../models/updatechannelguidelinesguideline.md)]                                           | :heavy_check_mark:                                                                                                                          | The guidelines to add, change or delete. Guidelines you leave out stay as they are. All changes are saved together, or none when one fails. |
| `retries`                                                                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                            | :heavy_minus_sign:                                                                                                                          | Configuration to override the default retry behavior of the client.                                                                         |

### Response

**[models.UpdateChannelGuidelinesResponse](../../models/updatechannelguidelinesresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| errors.BadRequestError           | 400                              | application/json                 |
| errors.AuthenticationError       | 401                              | application/json                 |
| errors.PermissionDeniedError     | 403                              | application/json                 |
| errors.NotFoundError             | 404                              | application/json                 |
| errors.RateLimitError            | 429                              | application/json                 |
| errors.ModerationAPIDefaultError | 4XX, 5XX                         | \*/\*                            |