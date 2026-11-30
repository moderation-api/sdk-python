# Channels.Policies

## Overview

### Available Operations

* [retrieve](#retrieve) - Get channel policies
* [update](#update) - Update channel policies
* [upgrade](#upgrade) - Upgrade a channel policy

## retrieve

List every policy the channel can use, on and off, with its settings. Call this first: each policy's `key` is what Update channel policies takes, and `available` says whether the plan and channel let it be turned on. `enabled` means the channel runs the policy; `flag` means its result can flag content (when false it only scores). Guidelines and wordlists have their own endpoints. Needs the `channels:read` permission.

### Example Usage

<!-- UsageSnippet language="python" operationID="getChannelPolicies" method="get" path="/channels/{id}/policies" -->
```python
from moderation_api import ModerationAPI
import os


with ModerationAPI(
    secret_key=os.getenv("MODAPI_SECRET_KEY", ""),
) as ma_client:

    res = ma_client.channels.policies.retrieve(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The ID of the channel.                                              |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.GetChannelPoliciesResponse](../../models/getchannelpoliciesresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| errors.AuthenticationError       | 401                              | application/json                 |
| errors.PermissionDeniedError     | 403                              | application/json                 |
| errors.NotFoundError             | 404                              | application/json                 |
| errors.RateLimitError            | 429                              | application/json                 |
| errors.ModerationAPIDefaultError | 4XX, 5XX                         | \*/\*                            |

## update

Turn policies on or off and change their flag, threshold and settings, by `key` from Get channel policies. Only the policies you send change; settings you leave out keep their value. All changes are saved together, or none when one fails. To make a channel run only a custom guideline, turn the other policies off here and add the guideline with Update channel guidelines. Returns the full list as Get channel policies does. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateChannelPolicies" method="patch" path="/channels/{id}/policies" -->
```python
from moderation_api import ModerationAPI
import os


with ModerationAPI(
    secret_key=os.getenv("MODAPI_SECRET_KEY", ""),
) as ma_client:

    res = ma_client.channels.policies.update(id="<id>", policies=[
        {
            "key": "toxicity",
            "enabled": True,
            "flag": True,
            "threshold": 0.8,
        },
        {
            "key": "spam",
            "enabled": True,
        },
        {
            "key": "profanity",
            "enabled": False,
        },
        {
            "key": "sentiment",
            "enabled": True,
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                                     | *str*                                                                                                                    | :heavy_check_mark:                                                                                                       | The ID of the channel.                                                                                                   |
| `policies`                                                                                                               | List[[models.UpdateChannelPoliciesPolicy](../../models/updatechannelpoliciespolicy.md)]                                  | :heavy_check_mark:                                                                                                       | The policies to change. Policies you leave out keep their state. All changes are saved together, or none when one fails. |
| `retries`                                                                                                                | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                         | :heavy_minus_sign:                                                                                                       | Configuration to override the default retry behavior of the client.                                                      |

### Response

**[models.UpdateChannelPoliciesResponse](../../models/updatechannelpoliciesresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| errors.BadRequestError           | 400                              | application/json                 |
| errors.AuthenticationError       | 401                              | application/json                 |
| errors.PermissionDeniedError     | 403                              | application/json                 |
| errors.NotFoundError             | 404                              | application/json                 |
| errors.RateLimitError            | 429                              | application/json                 |
| errors.ModerationAPIDefaultError | 4XX, 5XX                         | \*/\*                            |

## upgrade

Move the channel off a legacy policy onto the policy that replaces it (`upgradeTo` in Get channel policies). The new policy keeps the settings, scores the same, and the channel's rules read the new policy. Needs the `channels:write` permission.

### Example Usage

<!-- UsageSnippet language="python" operationID="upgradeChannelPolicy" method="post" path="/channels/{id}/policies/{policyId}/upgrade" -->
```python
from moderation_api import ModerationAPI
import os


with ModerationAPI(
    secret_key=os.getenv("MODAPI_SECRET_KEY", ""),
) as ma_client:

    res = ma_client.channels.policies.upgrade(id="<id>", policy_id="illicit")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                      | *str*                                                                                                     | :heavy_check_mark:                                                                                        | The ID of the channel.                                                                                    |
| `policy_id`                                                                                               | [models.PolicyID](../../models/policyid.md)                                                               | :heavy_check_mark:                                                                                        | The ID of the legacy policy, for example `illicit_alcohol`. Policies with an `upgradeTo` can be upgraded. |
| `retries`                                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                          | :heavy_minus_sign:                                                                                        | Configuration to override the default retry behavior of the client.                                       |

### Response

**[models.UpgradeChannelPolicyResponse](../../models/upgradechannelpolicyresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| errors.BadRequestError           | 400                              | application/json                 |
| errors.AuthenticationError       | 401                              | application/json                 |
| errors.PermissionDeniedError     | 403                              | application/json                 |
| errors.NotFoundError             | 404                              | application/json                 |
| errors.RateLimitError            | 429                              | application/json                 |
| errors.ModerationAPIDefaultError | 4XX, 5XX                         | \*/\*                            |