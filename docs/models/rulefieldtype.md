# RuleFieldType

The kind of value. Numbers are 0 to 1 scores unless `format` is `integer`.

## Example Usage

```python
from moderation_api.models import RuleFieldType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: RuleFieldType = "boolean"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"boolean"`
- `"number"`
- `"string"`
- `"enum"`
- `"ordinal_enum"`
