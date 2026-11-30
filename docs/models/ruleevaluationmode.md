# RuleEvaluationMode

`FIRST_MATCH`: the first matching rule, by priority, decides the action. `MOST_RESTRICTIVE`: every matching rule counts, and the strictest action wins.

## Example Usage

```python
from moderation_api.models import RuleEvaluationMode

# Open enum: unrecognized values are captured as UnrecognizedStr
value: RuleEvaluationMode = "MOST_RESTRICTIVE"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"MOST_RESTRICTIVE"`
- `"FIRST_MATCH"`
