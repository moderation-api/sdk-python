# RuleDefaultAction

The action when no rule matches.

## Example Usage

```python
from moderation_api.models import RuleDefaultAction

# Open enum: unrecognized values are captured as UnrecognizedStr
value: RuleDefaultAction = "review"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"review"`
- `"allow"`
- `"reject"`
