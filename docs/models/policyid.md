# PolicyID

The ID of the legacy policy, for example `illicit_alcohol`. Policies with an `upgradeTo` can be upgraded.

## Example Usage

```python
from moderation_api.models import PolicyID
value: PolicyID = "intent_to_share"
```


## Values

- `"intent_to_share"`
- `"illicit"`
- `"illicit_drugs"`
- `"illicit_alcohol"`
- `"illicit_firearms"`
- `"illicit_tobacco"`
- `"illicit_gambling"`
- `"adult"`
- `"self_promotion"`
