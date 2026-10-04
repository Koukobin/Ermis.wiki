WORK IN PROGRESS

Anyone experienced in the realm of programming knows that, migrating to Docker from a system-wide install can pose several difficulties.
The following guide attempts to facilitate this process.

Firstly, setup ermis-server docker normally.

# Import db info

1. sudo -u postgres pg_dumpall > /tmp/full_backup.sql
2. docker compose exec -T postgres psql -U ermis_admin -d postgres < /tmp/full_backup.sql

# Import web assets

1. cp /var/ermis-server/ web_assets/

# Import data from /var/lib/ermis-server

