### Bug

### SQL

### Replication & Recovery
* Reduce the number of WAL flush in standby
* pg_xlog_replay_resume_until()
* Parallel recovery
* Specify which standby server the primary sends WAL first
  * IOW, the primary sends WAL to non-prefered standby after the replay arrives from the prefered standby
* hot_standby_feedback doesn't handle CONFLICT_BUFFERPIN?
* pg_ctl promote -m fast should terminate any connections on standby immediately just before promoting the standby to master.
* pg_ctl promote -m immediate
  * https://postgr.es/m/CAHGQGwHtvyDqKZaYWYA9zyyLEcAKiF5P0KpcpuNE_tsrGTFtQw@mail.gmail.com

### Performance
* Alleviate ACCESS EXCLUSIVE lock related to NOTIFY
* Reduce the number of full scan of shared buffers
  * Fixed this issue partially for TRUNCATE, but it still has the similar issue and DROP DATABASE has, too.
* KEEP buffer
* synchronous_commit = off doesn't work with PREPARE TRANSACTION command?

### Monitoring
* pg_stat_walwriter
* Expose the time to request lock in pg_locks
* Monitor how much each backend consumes its own local memory, i.e., memory context.
* Monitor the number of parallel workers that were used by CREATE INDEX (i.e., parallel index build)
  * pg_stat_activity, trace_sort, ... other?

### Client
* Incremental backup in pg_basebackup
* Allow users to specify the schema to restore to in pg_dump or pg_restore
* Add support for -j option in pgbench -i, i.e., make pgbench -i generate data in parallel to shorten the initialization time
* alias support in psql
  * For example, alias \d='\d+'

### Maintenance
* Detach & Attach
* Parallel CREATE INDEX for GIN index
* Parallel VACUUM FULL
  * VACUUM FULL already supported parallel index build, but not for heap yet

### Miscellaneous
* Allow us to specify "million" and "billion" as the unit in GUC setting value
  * Or something like "1,000,000" should be allowed as the setting value
* When there are many backends waiting for one lock and they frequently repeat waking up and sleeping in very short period, users may think that they are waiting for the lock very long time. But log_lock_waits cannot detect that case.
* Investigate why ```make -j 12 or 16 -s check-world``` suspended and fix
* regression test to make sure that correct command tag is returned
* Make the result scale of a numeric division configurable
* pg_lsn + numeric
* pg_binary_file_write

### Security & Audit
* Per-table audit

### Refactoring
* Drop support for non-fast promotion

### Documentation

### pg_bigm & ludia_funcs

### pg_cheat_funcs

### Benchmark
* Benchmark how much CPU overhead a declative partitioning in v12 causes on simple query. That is, query accessing via parent table vs. query accessing to child table directly.

### Test & Play
* Check whether pg_repack can rebuild indexes in parallel and can be reported in pg_stat_progress_create_index
  * If pg_repack just uses PostgreSQL's internal functions to build indexes, the above may be possible

### Talk
* list of commands, functions, etc that only superusers are allowed to do
* TRUNCATE command and related things, e.g., full scan of shared buffers, in-place truncate
* REINDEX CONCURRENTLY, parallel REINDEX, pg_stat_progress_create_index

### Quiz
* SHOW log_min_duration_statement returns 0 when setting it to 0.5. But 2 is returned when 1.5 is set. The cause of this is that rint() is used to convert a floating point to integer.

### Done
* Update pg_cheat_funcs so that it can work with newest version of PostgreSQL
* Drop the support for pg_promote() and pg_lsn's min()/max() when using pg_cheat_funcs with newer PostgreSQL
* Add wait event for pg_stop_backup() waiting for WAL archive. Also add the wait event for call of restore_command in the startup process.
* Update pg_bigm and ludia_funcs so that they can work with newest version of PostgreSQL
* The doc says WAL files start at 000000010000000000000000. But they seem to really start at 000000010000000000000001. 
* The developer option like ignore_invalid_page_references would be useful? There may be the case where we want to ignore PANIC error "WAL contains references to invalid pages" and forcibly finish the recovery.
* Add SYNC option into COPY command so that it can fsync the copied file
* Even if users don't have privilege to access to the child table, users can access to it by issuing the query on its parent table. That is, query on parent table ignores the privileges on child tables.
* REINDEX CONCURRENTLY for GIN index
  * Confirmed that REINDEX CONCURRENTLY works for GIN index
* Monitor the transaction rollback caused by unexpected termination of connection from client
* If postmaster dies while pg_promote() is waiting for the promotion to finish, pg_promote() should bail out of that wait-loop immediately. But currently it does not...
* Parallel REINDX for btree
  * Parallel CREATE INDEX for btree has been already supported
  * Confirmed that not only CREATE INDEX but also REINDEX, CLUSTER and VACUUM FULL can build an index in parallel
* pg_stat_progress_create_index should monitor the progress of index rebuild by CLUSTER or VACUUM FULL?
  * Yes
* [Parallel pg_dump on standby](http://www.postgresql.org/message-id/CAHGQGwEtJCeHUB6KzaiJ6ndvx6EFsidTGnuLwJ1itwVH0EJTOA@mail.gmail.com)
* pg_dumpall --encoding
  * This feature was commit at 84be67181a
* When no dump file is specified, pg_restore will suspend
  * pg_restore waits for data to arrive from stdin if no dump file is specified, in v11 or before. So I observed the suspending of pg_restore. This behavior was changed at the commit 413ccaa74d
* How is sequence handled in the standby server?
  * "SELECT * FROM sequence" returns the last value that was replayed by WAL record
* Compile PostgreSQL with --with-llvm option
* Benchmark and compare the performance of make/make check, etc for PostgreSQL in old and new macbook
  * https://qiita.com/fujii_masao/items/af38d85b593e5c1fcded