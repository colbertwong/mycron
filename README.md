# mycron
mycron


### supabase侧追加function
create or replace function check_ping()
returns int
language sql
as $$
  select 1;
$$;

### actions 侧访问
curl -X POST "https://<PROJECT_REF>.supabase.co/rest/v1/rpc/check_ping" \
-H "apikey: <ANON_KEY>" \
-H "Authorization: Bearer <ANON_KEY>" \
-H "Content-Type: application/json"
