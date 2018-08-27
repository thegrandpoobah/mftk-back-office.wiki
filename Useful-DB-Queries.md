# Demo Team Parents and Students List

Retrieve a list of e-mail addresses for members of the Demo Team and their Parents (based on Account Contacts)

```sql
select contacts."firstName" || ' ' || contacts."lastName" || ' <' || UNNEST(contacts.emails) || '>' from (
select distinct c.id
from students s
inner join contacts c
on s."accountId" = c."accountId"
where 'Demo Team' = ANY(s.roles) and s.active = true
) q
inner join contacts
on q.id = contacts.id;
```

# All active members

Retrieve a list of e-mail address for all Members and their parents (based on Account Contacts)

```sql
select contacts."firstName" || ' ' || contacts."lastName" || ' <' || UNNEST(contacts.emails) || '>' from (
select distinct c.id
from students s
inner join contacts c
on s."accountId" = c."accountId"
where s.active = true
) q
inner join contacts
on q.id = contacts.id;
``` 