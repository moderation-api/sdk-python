# UpdateChannelRuleEvaluationMode

`FIRST_MATCH`: the first matching rule, by priority, decides the action. `MOST_RESTRICTIVE`: every matching rule counts, and the strictest action wins.

## Example Usage

```python
from moderation_api.models import UpdateChannelRuleEvaluationMode
value: UpdateChannelRuleEvaluationMode = "MOST_RESTRICTIVE"
```


## Values

- `"MOST_RESTRICTIVE"`
- `"FIRST_MATCH"`
