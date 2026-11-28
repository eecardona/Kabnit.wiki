# PostgreSQL: Download, Install, and Host

This guide covers installing PostgreSQL on Linux, macOS, or Windows, running it locally, and optionally allowing connections from another device.

> **Hosting note:** A local installation is useful for development and learning. For a database that needs to be available continuously, use a secured, maintained server or managed database service. Do not expose PostgreSQL directly to the public internet.

## Requirements

- Administrator access to install software and manage services.
- A supported version of Linux, macOS, or Windows.
- Disk space for the database and backups.
- For remote connections: a stable network address and permission to configure the server’s firewall.

## Download PostgreSQL

Choose your operating system on the [official PostgreSQL downloads page](https://www.postgresql.org/download/). It links to packages and installers for Linux, macOS, and Windows.

## Install on Linux

Use your distribution’s package manager. Package names and setup steps can vary by distribution; check the official downloads page if these examples do not match your system.

### Ubuntu or Debian

```bash
sudo apt update
sudo apt install postgresql
```

### Fedora

```bash
sudo dnf install postgresql-server
```

### Arch

```bash
sudo pacman -S postgresql
```
## Now start postgres
>[!WARNING]
>Some distributions require initializing the database before starting PostgreSQL. Follow your distribution’s package instructions, then check the service:

```bash
sudo systemctl start postgresql
```

## Install on macOS

The official downloads page lists several options, including Postgres.app, Homebrew, and the EDB installer. Choose one and follow its setup instructions.

### Homebrew

```bash
brew install postgresql
```

Check available services:

```bash
brew services list
```

Alternatively, install [Postgres.app](https://postgresapp.com/) and follow its setup instructions.

## Install on Windows

Download the Windows installer from the [official PostgreSQL downloads page](https://www.postgresql.org/download/windows/). Follow the installer prompts. You can choose to install pgAdmin and command-line tools such as `psql`.

The installer asks you to set a password for the `postgres` database superuser. Save it securely. The default PostgreSQL port is `5432`.

## Verify the installation

If `psql` is available, connect to the local server:

```bash
psql -h localhost -p 5432 -U postgres -d postgres
```

Enter your password when prompted. At the `psql` prompt, check the server version:

```sql
SELECT version();
```

Exit `psql` with:

```text
\q
```

If the connection fails, confirm that PostgreSQL is running and that you are using the correct port and password.

## Create an application database and user

Avoid using the `postgres` superuser for routine application connections. Create a separate role and database:

```sql
CREATE ROLE app_user WITH LOGIN PASSWORD 'replace-with-a-strong-unique-password';
CREATE DATABASE app_db OWNER app_user;
```

Test the new account:

```bash
psql -h localhost -p 5432 -U app_user -d app_db
```

Store credentials in a password manager or secret store. Do not commit passwords, connection strings containing passwords, or sensitive database backups to GitHub.


## Allow connections from another device

By default, PostgreSQL listens for connections on the local machine. Remote connections require a suitable `listen_addresses` setting, an authentication rule in `pg_hba.conf`, and firewall access.

1. Find the active configuration files by connecting locally with `psql` and running:

   ```sql
   SHOW config_file;
   SHOW hba_file;
   ```

2. In `postgresql.conf`, set `listen_addresses` to the server’s private network address. For example:

   ```conf
   listen_addresses = 'localhost,10.0.0.10'
   ```

   Replace `10.0.0.10` with the server’s private address. Changing this setting requires restarting PostgreSQL.

3. Add a narrowly scoped rule to `pg_hba.conf`. This example allows one client address to connect to one database as one role:

   ```conf
   host    app_db    app_user    10.0.0.25/32    scram-sha-256
   ```

   Replace `10.0.0.25` with the client’s address. Keep specific rules before broader rules. Avoid rules that allow connections from every address, such as `0.0.0.0/0` or `::/0`.

4. Configure the server or cloud firewall to allow TCP port `5432` only from the trusted client address or network. Do not open the port to the whole internet.

5. Restart PostgreSQL if you changed `listen_addresses`, then test from the client:

   ```bash
   
   psql -h 10.0.0.10 -p 5432 -U app_user -d app_db
   ```

For connections across untrusted networks, configure TLS and require encrypted connections. See the PostgreSQL documentation for [connection settings](https://www.postgresql.org/docs/current/runtime-config-connection.html) and [client authentication rules](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html).

## Back up the database

Create a logical backup of one database with `pg_dump`:

```bash
pg_dump -h localhost -U app_user -d app_db -F c -f app_db.backup
```

Restore a custom-format backup with `pg_restore`:

```bash
pg_restore -h localhost -U postgres -d app_db app_db.backup
```

Keep backups separate from the machine hosting PostgreSQL, protect them as sensitive data, and test restores periodically.

## Troubleshooting

- **Connection refused:** Check that the PostgreSQL service is running and listening on the expected address and port.
- **Password authentication failed:** Check the role name, password, and matching `pg_hba.conf` rule.
- **Remote connection times out:** Check `listen_addresses`, the client address in `pg_hba.conf`, and firewall rules.
- **`psql` command not found:** Install the PostgreSQL command-line tools or add their installation directory to your `PATH`.

## Official references

- [PostgreSQL downloads](https://www.postgresql.org/download/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/current/)
- [Connection settings](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [Client authentication configuration](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
