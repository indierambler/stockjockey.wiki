SQLite (for now)

### user
- id
- username
- password
- email
- permission (future)
- flagged (future)
- created
- updated
- deleted
### user_insight
- user_id
- session_count (future)
- asset_queries (future)
- created
- updated
- deleted

### asset
- id
- name
- ticker
- created
- updated
- deleted
### asset_metric
- asset_id
- type
- year
- quarter
- value
- created
- updated
- deleted
### asset_meta
- asset_id
- exchange
- sector
- created
- updated
- deleted

### user_asset_relation
- id (for normalization)
- user_id
- asset_id
- created
- updated
- deleted

### resource (track api call counts)
- name
- count
- limit