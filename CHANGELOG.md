# Changelog

## 2.8.0 (2026-12-17)

Full Changelog: [v2.7.0...v2.8.0](https://github.com/moderation-api/sdk-python/compare/v2.7.0...v2.8.0)

### API changes

- `GET /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `GET /webhooks`: added the new `CONTENT_REJECTED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- webhook `content.allowed` added
- webhook `content.rejected` added
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`

## 2.7.0 (2026-12-14)

Full Changelog: [v2.6.0...v2.7.0](https://github.com/moderation-api/sdk-python/compare/v2.6.0...v2.7.0)

### API changes

- webhook `queue_item.new` added
- `POST webhook:author.action`: added the new required request property `data/object/moderator`
- `POST webhook:author.blocked`: added the new required request property `data/object/moderator`
- `POST webhook:author.suspended`: added the new required request property `data/object/moderator`
- `POST webhook:author.unblocked`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.action`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.action`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new optional request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new required request property `data/object/item/severity`

## 2.6.0 (2026-12-02)

Full Changelog: [v2.5.0...v2.6.0](https://github.com/moderation-api/sdk-python/compare/v2.5.0...v2.6.0)

### ⚠ Breaking changes

- `POST webhook:campaign.new_brand_name`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.new_website`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.paused`: added the new required request property `data/object/useCases`
- `POST webhook:campaign.resumed`: added the new required request property `data/object/useCases`
- `POST webhook:campaign_cluster.allowed`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.new`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.rejected`: added the new required request property `data/object/campaign/useCases`

### API changes

- `POST webhook:campaign.new_brand_name`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.new_website`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.paused`: removed the request property `data/object/useCase`
- `POST webhook:campaign.resumed`: removed the request property `data/object/useCase`
- `POST webhook:campaign_cluster.allowed`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.new`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.rejected`: removed the request property `data/object/campaign/useCase`
- a breaking change was detected but the version is still `1.1.0`
- `GET /brands`: endpoint added
- `POST /brands`: endpoint added
- `DELETE /brands/{id}`: endpoint added
- `GET /brands/{id}`: endpoint added
- `PUT /brands/{id}`: endpoint added
- `GET /campaigns`: endpoint added
- `POST /campaigns`: endpoint added
- `DELETE /campaigns/{id}`: endpoint added
- `GET /campaigns/{id}`: endpoint added
- `PUT /campaigns/{id}`: endpoint added

## 2.5.0 (2026-11-30)

Full Changelog: [v2.4.0...v2.5.0](https://github.com/moderation-api/sdk-python/compare/v2.4.0...v2.5.0)

### API changes

- `GET /webhooks`: added the new `BRAND_BLOCKED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `BRAND_ENABLED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- a breaking change was detected but the version is still `1.1.0`
- webhook `brand.blocked` added
- webhook `brand.enabled` added
- webhook `campaign.new_brand_name` added
- webhook `campaign.new_website` added
- webhook `campaign.paused` added
- webhook `campaign.resumed` added
- webhook `campaign_cluster.allowed` added
- webhook `campaign_cluster.new` added
- webhook `campaign_cluster.rejected` added
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`

## 2.4.0 (2026-11-30)

Full Changelog: [v2.3.0...v2.4.0](https://github.com/moderation-api/sdk-python/compare/v2.3.0...v2.4.0)

### API changes

- `GET /actions`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/automation`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/automation`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/policies`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/policies`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/summary`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/summary`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/volumes`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/volumes`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/block`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/suspend`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/unblock`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /channels/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/allow`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/reject`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /feedback`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate`: added the new `brand_block` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_drift` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_paused` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/image`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/text`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /projects/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/api-keys`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/api-keys`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{projectId}/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/items`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/stats`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- a breaking change was detected but the version is still `1.1.0`
- `GET /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `GET /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the new optional request property `casebookRuleEnabled`
- `PUT /channels/{id}`: added the new optional request property `casebookRulePosition`
- `PUT /channels/{id}`: added the new optional request property `ruleDefaultAction`
- `PUT /channels/{id}`: added the new optional request property `ruleEvaluationMode`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdBlock`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdReview`
- `PUT /channels/{id}`: added the new optional request property `severityTriageEnabled`
- `PUT /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /channels/{id}/guidelines`: endpoint added
- `PATCH /channels/{id}/guidelines`: endpoint added
- `GET /channels/{id}/policies`: endpoint added
- `PATCH /channels/{id}/policies`: endpoint added
- `POST /channels/{id}/policies/{policyId}/upgrade`: endpoint added
- `GET /channels/{id}/rules`: endpoint added
- `POST /channels/{id}/rules`: endpoint added
- `GET /channels/{id}/rules/fields`: endpoint added
- `POST /channels/{id}/rules/simulate`: endpoint added
- `GET /channels/{id}/wordlists`: endpoint added
- `PATCH /channels/{id}/wordlists`: endpoint added
- `POST /moderate`: added the new optional request property `campaign`
- `POST /moderate`: added the new `hidden_lookalike` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `POST /moderate`: added the new `leetspeak` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `POST /moderate`: added the optional property `campaign` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRuleEnabled` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRulePosition` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleDefaultAction` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleEvaluationMode` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdBlock` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdReview` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityTriageEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /queue/{id}/items`: added the new enum value `ROBOCALL_DESC` to the `query` request parameter `sort`
- `DELETE /rules/{id}`: endpoint added
- `GET /rules/{id}`: endpoint added
- `PUT /rules/{id}`: endpoint added
- `DELETE /wordlist/{id}`: endpoint added

## 2.3.0 (2026-10-28)

Full Changelog: [v2.2.0...v2.3.0](https://github.com/moderation-api/sdk-python/compare/v2.2.0...v2.3.0)

### API changes

- `POST /actions/execute`: added the new optional request property `createCasebookCase`
- `POST /actions/execute`: added the new optional request property `moderator`
- `POST /authors/{id}/block`: endpoint added
- `POST /authors/{id}/suspend`: endpoint added
- `POST /authors/{id}/unblock`: endpoint added
- `POST /content/{id}/allow`: endpoint added
- `POST /content/{id}/reject`: endpoint added

## 2.2.0 (2026-10-26)

Full Changelog: [v2.1.1...v2.2.0](https://github.com/moderation-api/sdk-python/compare/v2.1.1...v2.2.0)

### ⚠ Breaking changes

- `GET /authors`: removed the enum value `reportCount` from the `query` request parameter `sortBy`
- `GET /queue/{id}`: the response property `queue/description` became nullable for the status `200`
- `GET /queue/{id}`: removed the required property `queue/filter` from the response with the `200` status
- `GET /queue/{id}/items`: added `subschema #1, subschema #2` to the `data/items/content` response property `anyOf` list for the response status `200`
- `GET /queue/{id}/items`: the response property `data/items/authorId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/labels/items/flagged` became optional for the status `200`
- `GET /queue/{id}/items`: the `data/items/content` response's property `type` changed from `string` to `any` for status `200`
- `POST /queue/{id}/items/{itemId}/resolve`: removed the request body
- `POST /queue/{id}/items/{itemId}/unresolve`: removed the request body
- `GET /queue/{id}/stats`: the response property `topReviewers/items/name` became nullable for the status `200`
- `GET /queue/{id}/stats`: the response property `topReviewers/items/userId` became nullable for the status `200`
- `GET /queue/{id}/stats`: removed the required property `actionStats` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `reviewStats/averageTimeToReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/averageTimePerReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/topActions` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `trends/flaggedContentTrends` from the response with the `200` status

### API changes

- `GET /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /moderate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: deleted the `query` request parameter `contentTypes`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortDirection`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortField`
- a breaking change was detected but the version is still `1.1.0`
- `GET /analytics/authors`: endpoint added
- `GET /analytics/automation`: endpoint added
- `GET /analytics/channels`: endpoint added
- `GET /analytics/policies`: endpoint added
- `GET /analytics/summary`: endpoint added
- `GET /analytics/volumes`: endpoint added
- `POST /feedback`: endpoint added
- `POST /projects/{id}/api-keys`: endpoint added
- `GET /queue`: endpoint added
- `GET /queue/{id}`: the `queue/resolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/totalItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/unresolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: added the required property `queue/isDefault` to the response with the `200` status
- `GET /queue/{id}/items`: added the new optional `query` request parameter `sort`
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/manual` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/matches` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/shadow_flagged` to the response with the `200` status
- `GET /queue/{id}/items`: removed the optional property `data/items/actions` from the response with the `200` status
- `GET /queue/{id}/items`: the response property `data/items/authorId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became required for the status `200`
- `GET /queue/{id}/items`: added the required property `data/items/contentId` to the response with the `200` status
- `GET /queue/{id}/items`: added the required property `data/items/severity` to the response with the `200` status
- `POST /queue/{id}/items/resolve`: endpoint added
- `POST /queue/{id}/items/{itemId}/resolve`: removed the optional property `comment` from the response with the `200` status
- `POST /queue/{id}/items/{itemId}/unresolve`: the `status` response property for the response status `200` was restricted to a list of enum values
- `GET /queue/{id}/stats`: removed the optional property `topReviewers/items/accuracyScore` from the response with the `200` status
- `GET /queue/{id}/stats`: the `reviewStats/totalPending` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `reviewStats/totalReviewed` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `topReviewers/items/reviewCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `trends/dailyReviewCounts/items/count` response's property `type` was narrowed from `number` to `integer` for status `200`
- `POST /wordlist`: endpoint added

## 2.1.1 (2026-10-22)

Full Changelog: [v2.1.0...v2.1.1](https://github.com/moderation-api/sdk-python/compare/v2.1.0...v2.1.1)

### Chores

- Update the generated code.

## 2.1.0 (2026-10-22)

Full Changelog: [v2.0.0...v2.1.0](https://github.com/moderation-api/sdk-python/compare/v2.0.0...v2.1.0)

### API changes

- Update to the latest API spec.

## 2.0.0 (2026-10-22)

A new major version of the Python SDK. Read the breaking changes before you upgrade.

```bash
pip install --upgrade "moderation_api>=2,<3"
```

### Python-specific changes

- Requires Python 3.10 or later (was 3.9).
- Use the client as a context manager: `with ModerationAPI() as client:`. Every method has an `_async` version, for example `await client.content.submit_async(...)`.
- Methods take keyword arguments in snake_case, for example `client.content.submit(content={...}, author_id="user-123")`.
- Verify webhooks with `moderation_api.webhook_signature.construct_event(payload, signature)`.
### What's new

- **Covers the whole API**, including the management API (`projects`, `channels`), wordlists and the review queue.
- **Automatic pagination.** List methods return an iterator that fetches the next page for you.
- **Clear errors.** One error class per HTTP status (`BadRequestError`, `NotFoundError`, `RateLimitError`, ...). Every error has a specific `code` (for example `invalid_api_key`, `quota_exceeded` or `author_not_found`), a `request_id` and a `doc_url`. See [Errors](https://docs.moderationapi.com/api-reference/errors).
- **Retries** with exponential backoff on `429` and `5xx`, and timeouts per client or per request.
- **Webhook verification** that reads the secret from `MODAPI_WEBHOOK_SECRET`.

### Breaking changes

The SDK is now generated from our OpenAPI spec with a new generator. Most calls keep their names, but check these:

- **List responses** are `{ data, pagination }` instead of a plain array or a resource-specific shape, and list methods take `page` and `pageSize`.
- **Errors** have a new body: `code` is the specific error code, not the HTTP category. The old `data` field is gone.
- **Renamed:** `account.list` is now `account.retrieve`, and `actions.execute.execute` is now `actions.execute`.
- **Removed:** `actions.execute.executeByID` (use `actions.execute` with `actionId` or `actionKey`), `auth.*`, and `content.stream` (see [Real-time voice](https://docs.moderationapi.com/content-moderation/real-time-voice)).
- **Organization keys** work only with `projects` and `channels`; project keys work with everything else. Use one client per key. See the README.

The license is unchanged: Apache-2.0.

## 1.42.0 (2026-09-14)

Full Changelog: [v1.41.0...v1.42.0](https://github.com/moderation-api/sdk-python/compare/v1.41.0...v1.42.0)

### Features

* **api:** api update ([98f74e1](https://github.com/moderation-api/sdk-python/commit/98f74e1336d204eb9a939cbeb2dfed01bb633300))
* **api:** api update ([f4cb41b](https://github.com/moderation-api/sdk-python/commit/f4cb41b2b35942e6dee0c9701a2498f845876eaf))

## 1.41.0 (2026-08-28)

Full Changelog: [v1.40.0...v1.41.0](https://github.com/moderation-api/sdk-python/compare/v1.40.0...v1.41.0)

### Features

* **api:** api update ([11d5dda](https://github.com/moderation-api/sdk-python/commit/11d5ddabeceefa2a22ec92147ab8f7b24fd56421))

## 1.40.0 (2026-08-27)

Full Changelog: [v1.39.0...v1.40.0](https://github.com/moderation-api/sdk-python/compare/v1.39.0...v1.40.0)

### Features

* **api:** api update ([8e6de0f](https://github.com/moderation-api/sdk-python/commit/8e6de0f4a6f3368945b1796b9d393af0e1c0f41d))

## 1.39.0 (2026-08-27)

Full Changelog: [v1.38.0...v1.39.0](https://github.com/moderation-api/sdk-python/compare/v1.38.0...v1.39.0)

### Features

* **api:** api update ([a2ca9aa](https://github.com/moderation-api/sdk-python/commit/a2ca9aa9b45f23b615fd389dbc21fbd4d218301d))

## 1.38.0 (2026-08-26)

Full Changelog: [v1.37.0...v1.38.0](https://github.com/moderation-api/sdk-python/compare/v1.37.0...v1.38.0)

### Features

* **api:** api update ([cb314e2](https://github.com/moderation-api/sdk-python/commit/cb314e2a1038446d24860b377b85044379dcffc2))

## 1.37.0 (2026-08-24)

Full Changelog: [v1.36.0...v1.37.0](https://github.com/moderation-api/sdk-python/compare/v1.36.0...v1.37.0)

### Features

* **api:** api update ([deba161](https://github.com/moderation-api/sdk-python/commit/deba1618164fa4d7fbe0f4b9766580729f0fe5ea))

## 1.36.0 (2026-08-21)

Full Changelog: [v1.35.0...v1.36.0](https://github.com/moderation-api/sdk-python/compare/v1.35.0...v1.36.0)

### Features

* **api:** api update ([f3e8b80](https://github.com/moderation-api/sdk-python/commit/f3e8b80f6b3cdf30307a9cd77c4fa84c647864a5))

## 1.35.0 (2026-08-20)

Full Changelog: [v1.34.0...v1.35.0](https://github.com/moderation-api/sdk-python/compare/v1.34.0...v1.35.0)

### Features

* **api:** webhooks and stream ([4f4bf9f](https://github.com/moderation-api/sdk-python/commit/4f4bf9f2d1e2b6c5ddea270e16fd4d8f10600618))

## 1.34.0 (2026-08-14)

Full Changelog: [v1.33.0...v1.34.0](https://github.com/moderation-api/sdk-python/compare/v1.33.0...v1.34.0)

### Features

* **api:** api update ([af6464a](https://github.com/moderation-api/sdk-python/commit/af6464aa721bec6118317135f724c8b4c3bdc223))

## 1.33.0 (2026-08-13)

Full Changelog: [v1.32.0...v1.33.0](https://github.com/moderation-api/sdk-python/compare/v1.32.0...v1.33.0)

### Features

* **api:** api update ([0f7cf55](https://github.com/moderation-api/sdk-python/commit/0f7cf559673e1f417c6ae96df0ec7f02393abe16))

## 1.32.0 (2026-08-07)

Full Changelog: [v1.31.0...v1.32.0](https://github.com/moderation-api/sdk-python/compare/v1.31.0...v1.32.0)

### Features

* **api:** api update ([6ab0767](https://github.com/moderation-api/sdk-python/commit/6ab07671e80d76d4905fcf5be8e80baf32413d4b))

## 1.31.0 (2026-08-04)

Full Changelog: [v1.30.0...v1.31.0](https://github.com/moderation-api/sdk-python/compare/v1.30.0...v1.31.0)

### Features

* **api:** api update ([ee03a0d](https://github.com/moderation-api/sdk-python/commit/ee03a0d70404398f985d9c39fb48e9d59039c0cc))

## 1.30.0 (2026-07-23)

Full Changelog: [v1.29.0...v1.30.0](https://github.com/moderation-api/sdk-python/compare/v1.29.0...v1.30.0)

### Features

* **api:** api update ([3e2b5f0](https://github.com/moderation-api/sdk-python/commit/3e2b5f0b1b6836c1eb56c26d96e0b6f041fc0f9c))

## 1.29.0 (2026-07-20)

Full Changelog: [v1.28.0...v1.29.0](https://github.com/moderation-api/sdk-python/compare/v1.28.0...v1.29.0)

### Features

* **api:** api update ([cd1f8cf](https://github.com/moderation-api/sdk-python/commit/cd1f8cf693ed5ec668b5373c1ae4659471cf1ef2))

## 1.28.0 (2026-07-20)

Full Changelog: [v1.27.0...v1.28.0](https://github.com/moderation-api/sdk-python/compare/v1.27.0...v1.28.0)

### Features

* **api:** api update ([77a8686](https://github.com/moderation-api/sdk-python/commit/77a8686c1461002f41c2243b26626d6605fdc1ae))

## 1.27.0 (2026-07-20)

Full Changelog: [v1.26.0...v1.27.0](https://github.com/moderation-api/sdk-python/compare/v1.26.0...v1.27.0)

### Features

* **api:** api update ([04095f7](https://github.com/moderation-api/sdk-python/commit/04095f7afab929c3acc2506b7c3b933f2e71a46a))

## 1.26.0 (2026-07-18)

Full Changelog: [v1.25.2...v1.26.0](https://github.com/moderation-api/sdk-python/compare/v1.25.2...v1.26.0)

### Features

* **stlc:** configurable CI runner and private-production-repo support in workflow templates ([67a1e27](https://github.com/moderation-api/sdk-python/commit/67a1e272016a55c60b9c8a275f82ca02c190d393))

## 1.25.2 (2026-07-14)

Full Changelog: [v1.25.1...v1.25.2](https://github.com/moderation-api/sdk-python/compare/v1.25.1...v1.25.2)

### Bug Fixes

* **internal:** resolve build failures ([d95b314](https://github.com/moderation-api/sdk-python/commit/d95b3140b5bbef7ae2422adfc1e1c56bb1cf87da))

## 1.25.1 (2026-06-30)

Full Changelog: [v1.25.0...v1.25.1](https://github.com/moderation-api/sdk-python/compare/v1.25.0...v1.25.1)

### Bug Fixes

* **types:** avoid type-checker errors on params with additional properties ([348fae3](https://github.com/moderation-api/sdk-python/commit/348fae3cbebd21db329ad5eaed0d8222a1275911))

## 1.25.0 (2026-06-18)

Full Changelog: [v1.24.0...v1.25.0](https://github.com/moderation-api/sdk-python/compare/v1.24.0...v1.25.0)

### Features

* **api:** api update ([99f9085](https://github.com/moderation-api/sdk-python/commit/99f9085f211b55811acc687d41c5df778f822d4c))

## 1.24.0 (2026-06-02)

Full Changelog: [v1.23.0...v1.24.0](https://github.com/moderation-api/sdk-python/compare/v1.23.0...v1.24.0)

### Features

* **api:** api update ([45d1814](https://github.com/moderation-api/sdk-python/commit/45d18143451c84ec01a86e55178901674b5bb5e3))

## 1.23.0 (2026-06-01)

Full Changelog: [v1.22.0...v1.23.0](https://github.com/moderation-api/sdk-python/compare/v1.22.0...v1.23.0)

### Features

* **api:** api update ([37cd030](https://github.com/moderation-api/sdk-python/commit/37cd03077140bb42a1b16062cc8d08d5e9fe0a2f))

## 1.22.0 (2026-06-01)

Full Changelog: [v1.21.0...v1.22.0](https://github.com/moderation-api/sdk-python/compare/v1.21.0...v1.22.0)

### Features

* **api:** api update ([1680525](https://github.com/moderation-api/sdk-python/commit/16805259b2c36c455e512af21103074829dbe15f))

## 1.21.0 (2026-05-19)

Full Changelog: [v1.20.0...v1.21.0](https://github.com/moderation-api/sdk-python/compare/v1.20.0...v1.21.0)

### Features

* **api:** api update ([e49c52c](https://github.com/moderation-api/sdk-python/commit/e49c52c10ea8c965578db59e6e4c28e6ff5fbc58))

## 1.20.0 (2026-05-12)

Full Changelog: [v1.19.1...v1.20.0](https://github.com/moderation-api/sdk-python/compare/v1.19.1...v1.20.0)

### Features

* **internal/types:** support eagerly validating pydantic iterators ([e65aa41](https://github.com/moderation-api/sdk-python/commit/e65aa410448a7803beab60f1f918ec08dcd711fc))

## 1.19.1 (2026-05-09)

Full Changelog: [v1.19.0...v1.19.1](https://github.com/moderation-api/sdk-python/compare/v1.19.0...v1.19.1)

### Bug Fixes

* **client:** add missing f-string prefix in file type error message ([3d020a4](https://github.com/moderation-api/sdk-python/commit/3d020a47af6b2155a6d09e4015b1e8da2c45c13d))

## 1.19.0 (2026-05-08)

Full Changelog: [v1.18.0...v1.19.0](https://github.com/moderation-api/sdk-python/compare/v1.18.0...v1.19.0)

### Features

* **api:** api update ([e5278b0](https://github.com/moderation-api/sdk-python/commit/e5278b0a492caa4ae55e5005cd7fd820abd2a952))
* **api:** manual updates ([9ddd936](https://github.com/moderation-api/sdk-python/commit/9ddd936295338e01483354cb11986bdcf81350ba))

## 1.18.0 (2026-05-06)

Full Changelog: [v1.17.0...v1.18.0](https://github.com/moderation-api/sdk-python/compare/v1.17.0...v1.18.0)

### Features

* **api:** api update ([9f119a9](https://github.com/moderation-api/sdk-python/commit/9f119a9f2586fd0454a0c37b0d2673840d5a4b34))


### Chores

* **internal:** reformat pyproject.toml ([d2e57b3](https://github.com/moderation-api/sdk-python/commit/d2e57b30bb588d023745bd0250e91846b609bf0a))

## 1.17.0 (2026-04-29)

Full Changelog: [v1.16.0...v1.17.0](https://github.com/moderation-api/sdk-python/compare/v1.16.0...v1.17.0)

### Features

* **api:** api update ([20a861b](https://github.com/moderation-api/sdk-python/commit/20a861b7b3eb2befcba207af0ae424e050a6643f))

## 1.16.0 (2026-04-28)

Full Changelog: [v1.15.0...v1.16.0](https://github.com/moderation-api/sdk-python/compare/v1.15.0...v1.16.0)

### Features

* support setting headers via env ([d420ac7](https://github.com/moderation-api/sdk-python/commit/d420ac7cbc82e47de5068c93117a89431b31e219))


### Bug Fixes

* use correct field name format for multipart file arrays ([24c5513](https://github.com/moderation-api/sdk-python/commit/24c551349a951f1d57e1c5e06179aa6a0f7df7ba))

## 1.15.0 (2026-04-24)

Full Changelog: [v1.14.2...v1.15.0](https://github.com/moderation-api/sdk-python/compare/v1.14.2...v1.15.0)

### Features

* **api:** api update ([427f2f7](https://github.com/moderation-api/sdk-python/commit/427f2f7b4b34e5a3c659247da17dd2f2bfb4b8d2))


### Performance Improvements

* **client:** optimize file structure copying in multipart requests ([2faff3e](https://github.com/moderation-api/sdk-python/commit/2faff3eea5e706eaa238b9db26a35617b2b8e8fd))


### Chores

* **internal:** more robust bootstrap script ([b13f27f](https://github.com/moderation-api/sdk-python/commit/b13f27f8fd5673b841bca8796a767a8218db497a))

## 1.14.2 (2026-04-11)

Full Changelog: [v1.14.1...v1.14.2](https://github.com/moderation-api/sdk-python/compare/v1.14.1...v1.14.2)

### Bug Fixes

* ensure file data are only sent as 1 parameter ([26a0985](https://github.com/moderation-api/sdk-python/commit/26a09855dbf310295c1c53f273ae8aec71870bf6))

## 1.14.1 (2026-04-08)

Full Changelog: [v1.14.0...v1.14.1](https://github.com/moderation-api/sdk-python/compare/v1.14.0...v1.14.1)

### Bug Fixes

* **client:** preserve hardcoded query params when merging with user params ([b7b9011](https://github.com/moderation-api/sdk-python/commit/b7b90113856681532a7c9122705e8f5f9ec80d93))

## 1.14.0 (2026-03-31)

Full Changelog: [v1.13.0...v1.14.0](https://github.com/moderation-api/sdk-python/compare/v1.13.0...v1.14.0)

### Features

* **api:** api update ([bea4412](https://github.com/moderation-api/sdk-python/commit/bea4412d4d8fe9007be97a2e83a8c7758b068005))

## 1.13.0 (2026-03-27)

Full Changelog: [v1.12.3...v1.13.0](https://github.com/moderation-api/sdk-python/compare/v1.12.3...v1.13.0)

### Features

* **internal:** implement indices array format for query and form serialization ([69c6284](https://github.com/moderation-api/sdk-python/commit/69c62848a38686b3aa04f9dc5917546d1020f719))


### Chores

* **ci:** skip lint on metadata-only changes ([4266432](https://github.com/moderation-api/sdk-python/commit/42664327600ba3569c0d3285f6e0679e5242c2e9))
* **internal:** update gitignore ([7c14aa9](https://github.com/moderation-api/sdk-python/commit/7c14aa94c384e89db9870c0a9825bb98cbd889d6))

## 1.12.3 (2026-03-20)

Full Changelog: [v1.12.2...v1.12.3](https://github.com/moderation-api/sdk-python/compare/v1.12.2...v1.12.3)

### Bug Fixes

* sanitize endpoint path params ([82ab871](https://github.com/moderation-api/sdk-python/commit/82ab8719733bad759fc3e7dc199da0eaa76aca47))


### Chores

* **internal:** tweak CI branches ([405d710](https://github.com/moderation-api/sdk-python/commit/405d7101d6e0490e1a101d185450a2fa46ebd0d6))

## 1.12.2 (2026-03-17)

Full Changelog: [v1.12.1...v1.12.2](https://github.com/moderation-api/sdk-python/compare/v1.12.1...v1.12.2)

### Bug Fixes

* **deps:** bump minimum typing-extensions version ([e38b349](https://github.com/moderation-api/sdk-python/commit/e38b349ffa696a9cf939a7a9ca9d8faf2a82ff89))

## 1.12.1 (2026-03-17)

Full Changelog: [v1.12.0...v1.12.1](https://github.com/moderation-api/sdk-python/compare/v1.12.0...v1.12.1)

### Bug Fixes

* **pydantic:** do not pass `by_alias` unless set ([1cadcd9](https://github.com/moderation-api/sdk-python/commit/1cadcd9418281d551a5285454256c87601826354))

## 1.12.0 (2026-03-16)

Full Changelog: [v1.11.0...v1.12.0](https://github.com/moderation-api/sdk-python/compare/v1.11.0...v1.12.0)

### Features

* **api:** api update ([6907711](https://github.com/moderation-api/sdk-python/commit/6907711c4c3e30391b867862e55fc349a3c2fb09))


### Chores

* **ci:** skip uploading artifacts on stainless-internal branches ([e610021](https://github.com/moderation-api/sdk-python/commit/e6100213a30c4915355288c031b412f945479bc8))


### Refactors

* **types:** use `extra_items` from PEP 728 ([430bfe0](https://github.com/moderation-api/sdk-python/commit/430bfe06ab9314f3f3013bf6928d47a9a450109e))

## 1.11.0 (2026-03-03)

Full Changelog: [v1.10.0...v1.11.0](https://github.com/moderation-api/sdk-python/compare/v1.10.0...v1.11.0)

### Features

* **api:** api update ([bf7013d](https://github.com/moderation-api/sdk-python/commit/bf7013d41dd8bd6fcd346164c751ce25f55f48a8))


### Chores

* **ci:** bump uv version ([c3a8d9d](https://github.com/moderation-api/sdk-python/commit/c3a8d9da2923fc83b47193fa421fa5f377843869))
* **internal:** add request options to SSE classes ([ca09e91](https://github.com/moderation-api/sdk-python/commit/ca09e915f0d2ae9ba8852514563fd9ff76cd2afe))
* **internal:** make `test_proxy_environment_variables` more resilient ([f75a80e](https://github.com/moderation-api/sdk-python/commit/f75a80efb34c4845c555dd883211805b7a4ebe16))
* **internal:** make `test_proxy_environment_variables` more resilient to env ([2b5aaa4](https://github.com/moderation-api/sdk-python/commit/2b5aaa4f2c2a33bf102344d0e843ffa770d8faff))

## 1.10.0 (2026-02-23)

Full Changelog: [v1.9.1...v1.10.0](https://github.com/moderation-api/sdk-python/compare/v1.9.1...v1.10.0)

### Features

* **api:** api update ([cb8b6ab](https://github.com/moderation-api/sdk-python/commit/cb8b6ab428c44825924ae368c8cfea983357b785))

## 1.9.1 (2026-02-20)

Full Changelog: [v1.9.0...v1.9.1](https://github.com/moderation-api/sdk-python/compare/v1.9.0...v1.9.1)

### Chores

* update mock server docs ([1967778](https://github.com/moderation-api/sdk-python/commit/1967778c317634f98c29d59b547fd530d347340d))

## 1.9.0 (2026-02-20)

Full Changelog: [v1.8.0...v1.9.0](https://github.com/moderation-api/sdk-python/compare/v1.8.0...v1.9.0)

### Features

* **api:** api update ([3e62dda](https://github.com/moderation-api/sdk-python/commit/3e62dda30d79c73a9b4fa3b7a202f2d2a518a260))


### Chores

* format all `api.md` files ([5a7c325](https://github.com/moderation-api/sdk-python/commit/5a7c325071957fec9830ac78ca74942fc869ec58))
* **internal:** bump dependencies ([1f203f8](https://github.com/moderation-api/sdk-python/commit/1f203f8daf18535d007d7c3f1246672ab8fea1a9))
* **internal:** fix lint error on Python 3.14 ([784cacf](https://github.com/moderation-api/sdk-python/commit/784cacf3ebe73f8e83bc3e091d1d5ba385a907a7))
* **internal:** remove mock server code ([4e8ce8c](https://github.com/moderation-api/sdk-python/commit/4e8ce8c633cefb04e03fd11e9705517556d00398))

## 1.8.0 (2026-02-06)

Full Changelog: [v1.7.0...v1.8.0](https://github.com/moderation-api/sdk-python/compare/v1.7.0...v1.8.0)

### Features

* **api:** api update ([75cdb26](https://github.com/moderation-api/sdk-python/commit/75cdb2662e2bd833ef4edad65da9d4f06c8e2473))

## 1.7.0 (2026-01-30)

Full Changelog: [v1.6.0...v1.7.0](https://github.com/moderation-api/sdk-python/compare/v1.6.0...v1.7.0)

### Features

* **client:** add custom JSON encoder for extended type support ([1e50ad0](https://github.com/moderation-api/sdk-python/commit/1e50ad07fe7df9764d1718fcec4daea811ccf45e))

## 1.6.0 (2026-01-28)

Full Changelog: [v1.5.0...v1.6.0](https://github.com/moderation-api/sdk-python/compare/v1.5.0...v1.6.0)

### Features

* **api:** api update ([5a4b3f8](https://github.com/moderation-api/sdk-python/commit/5a4b3f8e67363ef200fd2013f49b655a0ba6a864))

## 1.5.0 (2026-01-28)

Full Changelog: [v1.4.0...v1.5.0](https://github.com/moderation-api/sdk-python/compare/v1.4.0...v1.5.0)

### Features

* **api:** api update ([f169692](https://github.com/moderation-api/sdk-python/commit/f1696924142a6c6ab846a6d2186986000e767f16))


### Chores

* **ci:** upgrade `actions/github-script` ([2b6a3c8](https://github.com/moderation-api/sdk-python/commit/2b6a3c800e24d79e9e33856f7c30131d7c6b43f6))
* **internal:** update `actions/checkout` version ([bb501b1](https://github.com/moderation-api/sdk-python/commit/bb501b1f60a8a374c8357993e67251e436c161fa))

## 1.4.0 (2026-01-14)

Full Changelog: [v1.3.0...v1.4.0](https://github.com/moderation-api/sdk-python/compare/v1.3.0...v1.4.0)

### Features

* **client:** add support for binary request streaming ([38dd553](https://github.com/moderation-api/sdk-python/commit/38dd55321d26a3cdb65918e3eb56dbeeafbe5dde))

## 1.3.0 (2026-01-10)

Full Changelog: [v1.2.0...v1.3.0](https://github.com/moderation-api/sdk-python/compare/v1.2.0...v1.3.0)

### Features

* **api:** api update ([d5460a2](https://github.com/moderation-api/sdk-python/commit/d5460a20acbde158441a86bd68d89816f11ae30b))

## 1.2.0 (2026-01-02)

Full Changelog: [v1.1.0...v1.2.0](https://github.com/moderation-api/sdk-python/compare/v1.1.0...v1.2.0)

### Features

* **api:** api update ([15074fd](https://github.com/moderation-api/sdk-python/commit/15074fd461baf06418a47910229566c2064c7e11))


### Chores

* **internal:** add `--fix` argument to lint script ([893326c](https://github.com/moderation-api/sdk-python/commit/893326cd41958716559755c3da9a967a453db4b9))

## 1.1.0 (2025-12-18)

Full Changelog: [v1.0.2...v1.1.0](https://github.com/moderation-api/sdk-python/compare/v1.0.2...v1.1.0)

### Features

* **api:** api update ([6c44a32](https://github.com/moderation-api/sdk-python/commit/6c44a32976994920a0caceca0c77e59b8aca5219))


### Bug Fixes

* use async_to_httpx_files in patch method ([e533ec4](https://github.com/moderation-api/sdk-python/commit/e533ec49c12007c031a7660997d6b23658dd6cc5))


### Chores

* **internal:** add missing files argument to base client ([0b9d250](https://github.com/moderation-api/sdk-python/commit/0b9d250739e8d607cc70e1aba126f46ef830d23b))
* speedup initial import ([5ff9c69](https://github.com/moderation-api/sdk-python/commit/5ff9c698d4acb2c3c312711ef11632bc3ad754d7))


### Refactors

* **internal:** switch from rye to uv ([4f4101f](https://github.com/moderation-api/sdk-python/commit/4f4101fd1680a9e9929821fa50242bfe871b6bd9))

## 1.0.2 (2025-12-09)

Full Changelog: [v1.0.1...v1.0.2](https://github.com/moderation-api/sdk-python/compare/v1.0.1...v1.0.2)

### Chores

* add missing docstrings ([02bdf8f](https://github.com/moderation-api/sdk-python/commit/02bdf8ffdef877fdb38df5c8215f241c0af2936e))

## 1.0.1 (2025-12-09)

Full Changelog: [v1.0.0...v1.0.1](https://github.com/moderation-api/sdk-python/compare/v1.0.0...v1.0.1)

### Bug Fixes

* **types:** allow pyright to infer TypedDict types within SequenceNotStr ([36ea40a](https://github.com/moderation-api/sdk-python/commit/36ea40ac2b242cd53c8cd915befe809b65a13215))


### Chores

* update SDK settings ([1876999](https://github.com/moderation-api/sdk-python/commit/18769999773649b22146674569e8ba3ddf88f876))

## 1.0.0 (2025-12-06)

Full Changelog: [v0.0.1...v1.0.0](https://github.com/moderation-api/sdk-python/compare/v0.0.1...v1.0.0)

### Features

* **api:** api update ([bc91d96](https://github.com/moderation-api/sdk-python/commit/bc91d96e25700bf7c01fa62b7f22fa11880313dc))
* **api:** api update ([a9968a7](https://github.com/moderation-api/sdk-python/commit/a9968a7a8e5ff58d2fd87633b4afff658523cf5a))
* **api:** api update ([4823b5e](https://github.com/moderation-api/sdk-python/commit/4823b5e2fbd811e2f4eb08e3181d4674d03a59b3))
* **api:** api update ([ad12a65](https://github.com/moderation-api/sdk-python/commit/ad12a65a09be5b7eaf14f770c1c4edb321db6640))
* **api:** manual updates ([50ee715](https://github.com/moderation-api/sdk-python/commit/50ee7151e5ae1e22a2d8017e3f32a7816145a1ac))
* **api:** manual updates ([c8e371a](https://github.com/moderation-api/sdk-python/commit/c8e371ae1be439008fbfb10cfe65d7798aef5eb6))
* **api:** manual updates ([f017cbc](https://github.com/moderation-api/sdk-python/commit/f017cbcec45065e9e6a2f2bfa66cd1e5fa22b851))
* **api:** manual updates ([c49725c](https://github.com/moderation-api/sdk-python/commit/c49725cb034edec7411733f2f63a688940573cac))
* **api:** manual updates ([fa2efc8](https://github.com/moderation-api/sdk-python/commit/fa2efc8b09c8da26be5ec99c97f6ed11bdfc727b))
* **api:** manual updates ([2957153](https://github.com/moderation-api/sdk-python/commit/29571536bb27811f9bd573829884bc36beb8a61b))
* **api:** manual updates ([3ad868f](https://github.com/moderation-api/sdk-python/commit/3ad868f45c737db62e7486299e07027b608047d1))
* **api:** manual updates ([75eae97](https://github.com/moderation-api/sdk-python/commit/75eae9712e59c4a7e8554f83f3ec2a4a55b10e46))
* **api:** manual updates ([2ea195a](https://github.com/moderation-api/sdk-python/commit/2ea195a89e76808ba1957802a6394ea4bf20b039))
* **api:** removed deprecated moderate endpoints ([6c5dd93](https://github.com/moderation-api/sdk-python/commit/6c5dd93fbe80619e6e4b270dfd4624b713ba9c15))


### Bug Fixes

* ensure streams are always closed ([b4d4449](https://github.com/moderation-api/sdk-python/commit/b4d44494343f4925353071967649a414c05ae369))


### Chores

* configure new SDK language ([74c5185](https://github.com/moderation-api/sdk-python/commit/74c5185ae751945b7b24839e406f7c371c8d0b34))
* **deps:** mypy 1.18.1 has a regression, pin to 1.17 ([bbf694f](https://github.com/moderation-api/sdk-python/commit/bbf694f626644c1349960516a152a46bd8af1489))
* **docs:** use environment variables for authentication in code snippets ([166f1cf](https://github.com/moderation-api/sdk-python/commit/166f1cf82be98f8fe92607b3983144af07788da9))
* update lockfile ([ba4d9b9](https://github.com/moderation-api/sdk-python/commit/ba4d9b97fdc0d4a6a34058edc9d0b8dde4c8d5ba))
* update SDK settings ([60af1e1](https://github.com/moderation-api/sdk-python/commit/60af1e123350c2cbacd9f05320048539d28b2cc4))
