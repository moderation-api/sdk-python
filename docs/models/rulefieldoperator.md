# RuleFieldOperator

## Example Usage

```python
from moderation_api.models import RuleFieldOperator

# Open enum: unrecognized values are captured as UnrecognizedStr
value: RuleFieldOperator = "eq"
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
