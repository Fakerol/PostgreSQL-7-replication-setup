# PostgreSQL 17 Replication Setup

This guide provides step-by-step instructions to set up replication between a PostgreSQL 17 master and slave server. The setup includes both asynchronous and synchronous replication configurations, with verification steps and use case recommendations.

## Overview

- **Master Server**: `192.168.1.100`
- **Slave Server**: `192.168.1.101`
- **PostgreSQL Version**: 17
- **Replication User**: `repl_user`
- **Data Directory**: `/var/lib/pgsql/17/data`
- **Password**: Use `secure_password_123` for demonstration purposes (replace with a secure password in production).

**Prerequisites**:
- PostgreSQL 17 installed on both servers.
- Network connectivity between master and slave.
- Root or sudo access on both servers.
- The `postgres` user owns the data directory.

---

## Master Server Configuration

### 1. Configure `postgresql.conf`
Edit the PostgreSQL configuration file to enable replication.

```bash
sudo nano /var/lib/pgsql/17/data/postgresql.conf
```

Set the following parameters:
```
listen_addresses = '*'
wal_level = replica
max_wal_senders = 10
wal_keep_size = 128MB
hot_standby = on
```

### 2. Update `pg_hba.conf`
Allow the slave server to connect for replication.

```bash
sudo nano /var/lib/pgsql/17/data/pg_hba.conf
```

Add the following line at the bottom:
```
# Allow replication user from slave
host    replication     repl_user      192.168.1.101/32         md5
```

### 3. Create Replication User
If a replication user does not exist, create one.

Log in to the PostgreSQL database:
```bash
sudo -u postgres psql
```

Check for existing replication users:
```sql
\du
```

If no user has the `REPLICATION` attribute, create one:
```sql
CREATE ROLE repl_user WITH REPLICATION LOGIN PASSWORD 'secure_password_123';
```

### 4. Restart PostgreSQL
Apply the changes by restarting the PostgreSQL service:
```bash
sudo systemctl restart postgresql-17
```

---

## Slave Server Configuration

### 1. Stop PostgreSQL
Stop the PostgreSQL service on the slave server:
```bash
sudo systemctl stop postgresql-17
```

### 2. Clear Data Directory
Remove existing data to prepare for replication:
```bash
sudo rm -rf /var/lib/pgsql/17/data/*
```

### 3. Perform Base Backup
Copy the master's data to the slave using `pg_basebackup`:
```bash
sudo -u postgres pg_basebackup -h 192.168.1.100 -D /var/lib/pgsql/17/data -U repl_user -Fp -Xs -P
```

Ensure the data directory is owned by the `postgres` user:
```bash
sudo chown -R postgres:postgres /var/lib/pgsql/17/data
```

### 4. Create `standby.signal`
Create a file to indicate this is a standby server:
```bash
sudo touch /var/lib/pgsql/17/data/standby.signal
```

### 5. Configure `postgresql.auto.conf`
Set up the connection to the master server:
```bash
sudo nano /var/lib/pgsql/17/data/postgresql.auto.conf
```

Add the following:
```
primary_conninfo = 'host=192.168.1.100 port=5432 user=repl_user password=secure_password_123'
```

### 6. Start PostgreSQL
Start the PostgreSQL service on the slave:
```bash
sudo systemctl start postgresql-17
```

Check replication logs:
```bash
sudo journalctl -u postgresql
```

---

## Verify Replication

### On Master Server
Check the replication status:
```bash
sudo -u postgres psql -c "SELECT client_addr, state, sync_state FROM pg_stat_replication;"
```

Expected output:
```
 client_addr   |   state   | sync_state
---------------+-----------+------------
 192.168.1.101 | streaming | async
```

Monitor detailed replication status:
```sql
SELECT pid, client_addr, state, sync_state, write_lag, flush_lag, replay_lag
FROM pg_stat_replication;
```

### Test Data Replication
On the master, create a test table and insert data:
```sql
CREATE TABLE test_replication (id INT);
INSERT INTO test_replication VALUES (1);
```

On the slave (read-only), verify the data:
```sql
SELECT * FROM test_replication;
```

Expected output:
```
 id
----
 1
(1 row)
```

### Failover (Optional)
To promote the slave to a master (e.g., for failover):
```bash
sudo -u postgres pg_ctl promote -D /var/lib/pgsql/17/data
```

---

## Enable Synchronous Replication (Optional)

For critical systems requiring zero data loss, configure synchronous replication.

### On Master Server
Edit `postgresql.conf`:
```bash
sudo nano /var/lib/pgsql/17/data/postgresql.conf
```

Add or update:
```
synchronous_standby_names = '1 (standby1)'
```

Restart PostgreSQL:
```bash
sudo systemctl restart postgresql-17
```

### On Slave Server
Update `postgresql.auto.conf` to include the application name:
```bash
sudo nano /var/lib/pgsql/17/data/postgresql.auto.conf
```

Modify `primary_conninfo`:
```
primary_conninfo = 'host=192.168.1.100 port=5432 user=repl_user password=secure_password_123 application_name=standby1'
```

Restart PostgreSQL:
```bash
sudo systemctl restart postgresql-17
```

### Verify Synchronous Replication
On the master, check the replication status:
```sql
SELECT application_name, sync_state FROM pg_stat_replication;
```

Expected output:
```
 application_name | sync_state
------------------+------------
 standby1         | sync
```

---

## Use Case Recommendations

| **Use Case**                         | **Recommended Replication**               |
|--------------------------------------|-------------------------------------------|
| General use, better performance      | Asynchronous (default setup)              |
| Financial / critical systems         | Synchronous                               |
| Large read-only scaling              | Asynchronous with multiple replicas       |
| High availability with auto-failover | Synchronous + `repmgr` or `Patroni`       |

---

## Notes
- Replace `secure_password_123` with a strong, unique password in production.
- Ensure firewalls allow traffic on port `5432` between the master (`192.168.1.100`) and slave (`192.168.1.101`).
- Regularly monitor replication lag to ensure the slave is keeping up with the master.
- For production, consider tools like `repmgr` or `Patroni` for automated failover and management.