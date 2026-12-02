# CreateCampaignStatus

Whether the campaign is paused.

## Example Usage

```python
from moderation_api.models import CreateCampaignStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: CreateCampaignStatus = "active"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"active"`
- `"paused"`
