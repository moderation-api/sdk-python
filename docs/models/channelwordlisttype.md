# ChannelWordlistType

`BLOCK_LIST` flags content that matches. `REQUIRE_LIST` flags content that does not match. `PASS_LIST` never flags, but still returns matches and masks them.

## Example Usage

```python
from moderation_api.models import ChannelWordlistType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ChannelWordlistType = "BLOCK_LIST"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"BLOCK_LIST"`
- `"REQUIRE_LIST"`
- `"PASS_LIST"`
