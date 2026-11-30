# CampaignClusterStatus

baseline: what the campaign is expected to send. pending: a new group that no person decided yet. allowed: a person allowed it. rejected: a person rejected it, and its messages are rejected.

## Example Usage

```python
from moderation_api.models import CampaignClusterStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: CampaignClusterStatus = "baseline"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"baseline"`
- `"pending"`
- `"allowed"`
- `"rejected"`
