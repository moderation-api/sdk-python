# SubmitContentValue

## Example Usage

```python
from moderation_api.models import SubmitContentValue

# Open enum: unrecognized values are captured as UnrecognizedStr
value: SubmitContentValue = "positive"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"positive"`
- `"neutral"`
- `"negative"`
