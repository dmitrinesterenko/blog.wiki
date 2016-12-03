```sql
SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'phoenix_blog'
  AND pid <> pg_backend_pid();
```
BE aware that GenServer will restart the connections as soon as you terminate them, so if you want a clean slate you have to stop the Elixir app.
