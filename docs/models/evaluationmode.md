# EvaluationMode

How the rules combine. Defaults to the channel's `ruleEvaluationMode`.

## Example Usage

```python
from moderation_api.models import EvaluationMode
value: EvaluationMode = "MOST_RESTRICTIVE"
```


## Values

- `"MOST_RESTRICTIVE"`
- `"FIRST_MATCH"`
