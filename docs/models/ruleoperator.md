# RuleOperator

## Example Usage

```python
from moderation_api.models import RuleOperator

# Open enum: unrecognized values are captured as UnrecognizedStr
value: RuleOperator = "eq"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"eq"`
- `"neq"`
- `"gt"`
- `"gte"`
- `"lt"`
- `"lte"`
- `"in"`
- `"not_in"`
- `"exists"`
