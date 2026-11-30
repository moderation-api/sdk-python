# SimulateRulesResponse

Simulation finished


## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `actual`                                                                    | [models.Actual](../models/actual.md)                                        | :heavy_check_mark:                                                          | What the sample got from the rules the channel ran at the time.             |
| `simulated`                                                                 | [models.Simulated](../models/simulated.md)                                  | :heavy_check_mark:                                                          | What the sample would get from the rules you sent.                          |
| `sample_size`                                                               | *int*                                                                       | :heavy_check_mark:                                                          | How many of the channel's recent requests were checked. 0 when it has none. |
| `time_range`                                                                | [Nullable[models.TimeRange]](../models/timerange.md)                        | :heavy_check_mark:                                                          | When the sampled requests were made.                                        |