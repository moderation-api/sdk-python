# RuleAction

What content gets when the rule matches: `allow`, `review` or `reject`.

## Example Usage

```python
from moderation_api.models import RuleAction

# Open enum: unrecognized values are captured as UnrecognizedStr
value: RuleAction = "review"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"review"`
- `"allow"`
- `"reject"`
