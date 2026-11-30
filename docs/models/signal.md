# Signal

## Example Usage

```python
from moderation_api.models import Signal

# Open enum: unrecognized values are captured as UnrecognizedStr
value: Signal = "off_purpose"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"off_purpose"`
- `"sender_missing"`
- `"sender_similar"`
- `"sender_mismatch"`
- `"url_not_declared"`
- `"url_mismatch"`
