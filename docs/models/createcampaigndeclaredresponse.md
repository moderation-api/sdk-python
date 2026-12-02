# CreateCampaignDeclaredResponse

What the registration declared about the content. `null` means not known.


## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `links`                               | *Nullable[bool]*                      | :heavy_check_mark:                    | The campaign sends links.             |
| `phone_numbers`                       | *Nullable[bool]*                      | :heavy_check_mark:                    | The campaign sends phone numbers.     |
| `lending`                             | *Nullable[bool]*                      | :heavy_check_mark:                    | The campaign sends loan offers.       |
| `age_gated`                           | *Nullable[bool]*                      | :heavy_check_mark:                    | The campaign sends age-gated content. |