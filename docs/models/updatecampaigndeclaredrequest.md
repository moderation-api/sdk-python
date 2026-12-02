# UpdateCampaignDeclaredRequest

What the registration declared about the content. Use `null` for a value that you do not know.


## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `links`                               | *OptionalNullable[bool]*              | :heavy_minus_sign:                    | The campaign sends links.             |
| `phone_numbers`                       | *OptionalNullable[bool]*              | :heavy_minus_sign:                    | The campaign sends phone numbers.     |
| `lending`                             | *OptionalNullable[bool]*              | :heavy_minus_sign:                    | The campaign sends loan offers.       |
| `age_gated`                           | *OptionalNullable[bool]*              | :heavy_minus_sign:                    | The campaign sends age-gated content. |