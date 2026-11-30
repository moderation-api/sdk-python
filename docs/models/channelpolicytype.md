# ChannelPolicyType

`classifier` scores content and can flag it. `insight` only reports (sentiment, language, tone). `entity` finds and masks entities (PII, URLs). `custom_model` and `ai_agent` are models made for the organization.

## Example Usage

```python
from moderation_api.models import ChannelPolicyType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ChannelPolicyType = "classifier"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"classifier"`
- `"insight"`
- `"entity"`
- `"custom_model"`
- `"ai_agent"`
