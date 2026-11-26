# Elastic Dashboard

A dashboard table that tracks users added to or removed from the local **Administrators** group on Windows hosts, built in Kibana (Elastic).

## Steps

1. **Set the index pattern** to `windows*`.
2. **Add filters:**
   - `event.code` is `4732` (member added) or `4733` (member removed)
   - `group.name` is `Administrators`
3. **Check the field.** Search for `user.name.keyword` to confirm it exists in the data.
4. **Pick the chart type.** Change it from *Bar vertical stacked* to **Table**.
5. **Rows:** add these fields:
   - `user.name.keyword`: who made the change
   - `winlog.event_data.MemberSid.keyword`: the user who was added or removed
   - `group.name.keyword`: the group (should be Administrators)
   - `event.action.keyword`: whether it was an add or a removal
   - `host.name.keyword`: the machine it happened on
6. **Metrics:** set to **Count**.
7. **Save and return.** The table is added to the dashboard.
8. **Set the time range** from **March 5, 2023** to now.
9. **Click Save** so your changes are kept.

## Event IDs

| ID   | Meaning |
|------|---------|
| 4732 | A member was added to a security-enabled local group |
| 4733 | A member was removed from a security-enabled local group |
