# KQL Queries

Queries and fields used across the tasks in this module (Kibana / Elastic).

## Event IDs

| ID   | Meaning |
|------|---------|
| 4624 | Successful login |
| 4625 | Failed login |
| 4732 | A member was added to a security-enabled local group |
| 4733 | A member was removed from a security-enabled local group |

## Queries

### Failed logins

| Query | Description |
|-------|-------------|
| `event.code:4625` | Failed login attempts |
| `event.code:4625 AND winlog.event_data.SubStatus:0xC0000072` | Failed logins against disabled accounts |
| `event.code:4625 AND user.name: admin*` | Failed logins where the username starts with "admin" |
| `event.code:4625 AND winlog.event_data.SubStatus:0xC0000072 AND @timestamp >= "2023-03-03T00:00:00.000Z" AND @timestamp <= "2023-03-06T23:59:59.999Z"` | Failed logins against disabled accounts between March 3 and 6, 2023 |

### Successful logins

| Query | Description |
|-------|-------------|
| `event.code:4624` | Successful logins |
| `NOT user.name: *$` | Exclude computer accounts (names ending in `$`) |
| `NOT user.name: *$ AND winlog.channel.keyword: Security` | Exclude computer accounts and keep only Security channel logs |

### Group changes

| Query | Description |
|-------|-------------|
| `event.code:4732` | Users added to a local group |
| `event.code:4733` | Users removed from a local group |
| `event.code:4732 OR event.code:4733` | Additions and removals |
| `(event.code:4732 OR event.code:4733) AND group.name:administrators` | Additions and removals for the local Administrators group |

### Service accounts

| Query | Description |
|-------|-------------|
| `user.name: svc-*` | All service accounts (starting with "svc-") |
| `"svc-sql1"` | Free-text search across all fields for "svc-sql1" |

### Suspicious processes

| Query | Description |
|-------|-------------|
| `process.name:MSBuild.exe` | MSBuild.exe process runs |
| `process.name:MSBuild.exe AND process.parent.name:(excel.exe OR winword.exe)` | MSBuild started by Excel or Word (possible living-off-the-land abuse) |

## Fields

| Field | What it is |
|-------|------------|
| `@timestamp` | Time from the original event |
| `event.created` | Time the event was created in Elasticsearch |
| `event.code` | Event ID (ECS standard field) |
| `winlog.event_id` | Windows event ID (Winlogbeat field) |
| `event.action` | Action that happened |
| `user.name` | Username |
| `group.name` | Group name |
| `host.name` | Host name |
| `host.hostname` | Hostname of the machine that sent the log |
| `related.ip` | IP addresses related to the event |
| `process.name` | Process name |
| `process.parent.name` | Parent process name |
| `winlog.channel` | Windows log channel (e.g. Security) |
| `winlog.logon.type` | Windows logon type |
| `winlog.event_data.SubStatus` | Substatus code (`0xC0000072` = disabled account) |
| `winlog.event_data.MemberSid` | Security Identifier (SID) of the group member |

## Tips

- **`.keyword` vs no `.keyword`:** use `field.keyword` (e.g. `user.name.keyword`) for tables, aggregations and exact matches. Use the plain field (e.g. `user.name`) for wildcard searches in KQL.
- **Accounts ending in `$`** are computer accounts, not people.
