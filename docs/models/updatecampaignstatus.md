# UpdateCampaignStatus

Whether the campaign is paused.

## Example Usage

```python
from moderation_api.models import UpdateCampaignStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: UpdateCampaignStatus = "active"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"active"`
- `"paused"`
