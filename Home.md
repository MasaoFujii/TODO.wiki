### Replication & Recovery
* Reduce the number of WAL flush in standby
* Merge recovery.conf into postgresql.conf
* pg_xlog_replay_resume_until()
* Parallel recovery

### Performance
* Alleviate ACCESS EXCLUSIVE lock related to NOTIFY
* Improve performance of one TX with many updates

### Monitoring
* pg_stat_walwriter
* Expose the time to request lock in pg_locks

### Client
* Incremental backup in pg_basebackup
* [Parallel pg_dump on standby](http://www.postgresql.org/message-id/CAHGQGwEtJCeHUB6KzaiJ6ndvx6EFsidTGnuLwJ1itwVH0EJTOA@mail.gmail.com)
* Allow users to specify the schema to restore to in pg_dump or pg_restore
* pg_dumpall --encoding

### Maintenance
* REINDEX CONCURRENTLY

### Miscellaneous
* Allow us to specify "million" and "billion" as the unit in GUC setting value
  * Or something like "1,000,000" should be allowed as the setting value

### Security & Audit
* Per-table audit
