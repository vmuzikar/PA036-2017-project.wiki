# Policies
**Author** (Gabriel Babcan)

## What it is
Pretty new feature that allows to filter rows shown to users by their 'privileges'.

## Implementation
To turn on row level security(RLS) for desired table, you need to turn it on by ALTER TABLE table_name ENABLE ROW LEVEL SECURITY. Also you have to specify GRANT options for users accessing the table. 
To create policy, you use CREATE POLICY policy_name ON user_role .... more on [How to create policies](https://www.postgresql.org/docs/9.5/static/sql-createpolicy.html)
. When no policies are specified and row level security is enables, default deny policy is applied.
Superusers and user with BYPASSRLS attribute always bypass the RLS.
Table owner bypass RLS on default (when there is no force turned on). When table owner wants to be also targeted by RLS, he can use ALTER TABLE ... FORCE ROW LEVEL SECURITY. 

## Security
Possible security issues on inserts to table with unique attribute. When try to insert unique value (eg. some primary key) that already exists, error is shown - "duplicate key value violates unique constraint"

## Performance
More can be seen in results.

## Links
[PostgreSQL documentation - row security policies](https://www.postgresql.org/docs/9.5/static/ddl-rowsecurity.html)
