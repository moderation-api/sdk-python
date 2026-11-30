# NotFoundErrorCode

Exactly what went wrong. Stable; safe to branch on. New codes may be added.

- `resource_not_found`: The resource does not exist.
- `action_not_found`: The action does not exist.
- `author_not_found`: The author does not exist.
- `queue_not_found`: The review queue does not exist.
- `queue_item_not_found`: The queue item does not exist in the project.
- `wordlist_not_found`: The wordlist does not exist.
- `webhook_not_found`: The webhook does not exist.
- `rule_not_found`: The rule does not exist.
- `project_not_found`: The project does not exist.
- `channel_not_found`: The channel does not exist.
- `campaign_not_found`: The campaign does not exist.
- `brand_not_found`: The brand does not exist.

## Example Usage

```python
from moderation_api.models import NotFoundErrorCode

# Open enum: unrecognized values are captured as UnrecognizedStr
value: NotFoundErrorCode = "resource_not_found"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"resource_not_found"`
- `"action_not_found"`
- `"author_not_found"`
- `"queue_not_found"`
- `"queue_item_not_found"`
- `"wordlist_not_found"`
- `"webhook_not_found"`
- `"rule_not_found"`
- `"project_not_found"`
- `"channel_not_found"`
- `"campaign_not_found"`
- `"brand_not_found"`
