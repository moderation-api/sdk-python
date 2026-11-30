# CampaignStatus

The status of the campaign. A paused campaign is rejected.

## Example Usage

```python
from moderation_api.models import CampaignStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: CampaignStatus = "active"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"active"`
- `"paused"`
