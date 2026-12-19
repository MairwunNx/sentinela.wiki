# Database

Sentinela keeps its modes, the journal, the events, and the incidents in a database. SQLite needs nothing from you: a file on the server's own disk. If you already run PostgreSQL or MySQL, Sentinela can use that instead.

## SQLite

Without `database.url`, the database is `sentinela.db` in `storage.data_dir`, which is `/data` in the image. Mount a volume there, as `deploy/compose.yaml` does, so the database outlives the container:

```yaml
services:
  sentinela:
    volumes:
      - sentinela-data:/data
volumes:
  sentinela-data:
```

Keep that volume on a local disk. SQLite relies on file locks that NFS, SMB, and S3 mounts such as s3fs or rclone don't hold: there the database corrupts. The bucket gets snapshots instead, below.

Sentinela runs SQLite in WAL mode, so next to `sentinela.db` you see `sentinela.db-wal` and `sentinela.db-shm`. They belong to the database: copy all three, or none.

## PostgreSQL or MySQL

Point `database.url` at the database, and keep its password in `DATABASE_PASSWORD`:

```toml
[database]
url = "postgres://sentinela@db.example.com:5432/sentinela"   # or mysql://sentinela@db.example.com:3306/sentinela
```

```sh
DATABASE_PASSWORD=…
```

`DATABASE_URL` sets the URL from the environment too. Create an empty database and a user who may create tables in it: Sentinela creates its own tables at the first start. Tested with PostgreSQL 19 and MySQL 9.7.

These databases keep their own backups, so Sentinela takes no snapshots of them.

## Updates and rollbacks

Every database gets the same schema and the same migrations, applied at start. A release only adds tables and columns, and a later one drops only what nobody reads anymore. So when you roll back to the previous release, it still opens the database and leaves the newer additions untouched: the log says “A newer version ran on this database”.

## Snapshots of SQLite

When `[storage]` names a bucket, Sentinela copies the SQLite database there every `snapshot_hours` (6 by default) and keeps the newest `snapshot_keep` (28, a week). The copies land under `snapshots/`, named by the time in UTC: `snapshots/sentinela-20261219T230000Z.db`. A restart takes no extra snapshot: Sentinela looks at the newest one in the bucket first.

```toml
[database]
snapshot_hours = 6   # 0 turns snapshots off
snapshot_keep = 28
```

The copy is consistent even while the guard runs. It holds no video: the recordings live in the bucket already.

## Restore from a snapshot

You lost the server's disk, or the database broke. With the bucket's keys and any S3 client, here the AWS CLI:

1. Stop Sentinela: `docker compose stop sentinela`.
2. Find the newest snapshot:
   ```sh
   aws --endpoint-url https://<account>.r2.cloudflarestorage.com s3 ls s3://sentinela-video/snapshots/
   ```
3. Download it over the database, and remove the old WAL files, which belong to the broken database:
   ```sh
   aws --endpoint-url https://<account>.r2.cloudflarestorage.com s3 cp \
     s3://sentinela-video/snapshots/sentinela-20261219T230000Z.db ./sentinela.db
   docker compose run --rm --no-deps -v "$PWD:/restore" --entrypoint sh sentinela -c \
     'cp /restore/sentinela.db /data/sentinela.db && rm -f /data/sentinela.db-wal /data/sentinela.db-shm'
   ```
4. Start it: `docker compose start sentinela`. The log shows `Guard resumed` with the mode the snapshot held.

The snapshot was taken while the service ran, so the first start after a restore says “The last run didn't stop cleanly”: that's expected. Whatever happened after the snapshot is gone, so check the mode in the bot or with `docker exec sentinela curl -s localhost:8080/local/mode` and arm again if you need to.

## Check it on your machine

`scripts/db-smoke.sh` runs the guard's core against a database and checks what it wrote: the migrations, the modes, the journal, the events, and a restart in `ARMED`. CI runs it on all three:

```sh
cargo build
scripts/db-smoke.sh target/debug/sentinela 'sqlite3 -tabs "$SMOKE_DATA/sentinela.db"'
DATABASE_URL=postgres://sentinela@127.0.0.1:5432/sentinela DATABASE_PASSWORD=… PGPASSWORD=… \
  scripts/db-smoke.sh target/debug/sentinela 'psql -h 127.0.0.1 -U sentinela -d sentinela -tA -F "$(printf "\t")"'
```
