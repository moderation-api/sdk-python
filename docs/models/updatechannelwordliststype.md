# UpdateChannelWordlistsType

`BLOCK_LIST` flags content that matches. `REQUIRE_LIST` flags content that does not match. `PASS_LIST` never flags, but still returns matches and masks them.

## Example Usage

```python
from moderation_api.models import UpdateChannelWordlistsType
value: UpdateChannelWordlistsType = "BLOCK_LIST"
```


## Values

- `"BLOCK_LIST"`
- `"REQUIRE_LIST"`
- `"PASS_LIST"`
