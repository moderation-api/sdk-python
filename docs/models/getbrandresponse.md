# GetBrandResponse

Brand retrieved successfully


## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `id`                                                 | *str*                                                | :heavy_check_mark:                                   | Your ID for the brand.                               |
| `name`                                               | *Nullable[str]*                                      | :heavy_check_mark:                                   | The name of the brand.                               |
| `status`                                             | [models.GetBrandStatus](../models/getbrandstatus.md) | :heavy_check_mark:                                   | Whether the brand is blocked.                        |
| `created_at`                                         | *str*                                                | :heavy_check_mark:                                   | When the brand was created.                          |
| `updated_at`                                         | *str*                                                | :heavy_check_mark:                                   | When the brand was last changed.                     |