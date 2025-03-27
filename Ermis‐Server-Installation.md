Ermis-Server is currently available exclusively for Linux distributions - and more specifically Debian-based distros - and this is unlikely to change in the near future.

# Debian-based Linux distributions

## System Requirements

* PostgreSQL (compatibility tested on version 14)
* JREv17+

## Setup Instructions

To get the server running, follow these steps:

1. **Generate an SSL Certificate**
    - I highly recommend this guide on generating SSL certificates: [_Getting Started with SSL certificates_](https://www.youtube.com/watch?v=VH4gXcvkmOY)
2. **Configure Database:**
    1. Install PostgreSQL.
       ```bash
       sudo apt install postgresql-14
       ```
    2. Access the PostgreSQL shell:
       ```bash
       sudo -u postgres psql
       ```
    3. Create a new user and database:
       ```sql
       CREATE USER ermis_admin WITH PASSWORD 'ermis_password';
       CREATE DATABASE ermis_database;
       GRANT ALL PRIVILEGES ON DATABASE ermis_database to ermis_admin;
       CREATE SCHEMA public;
       GRANT ALL ON SCHEMA public TO ermis_admin;
       \c ermis_database;
       SET search_path TO public;
       ALTER ROLE ermis_admin SET search_path TO public;
       ```
    4. Access the PostgreSQL database:
       ```bash
       psql -h 127.0.0.1 -U ermis_admin -d ermis_database
       ```

    The rest of the database will be automatically configured once the server runs.
3. **Edit Configuration Files:**
    - Navigate to `ermis-server/configs/`.
    - You will be faced with a wide variety of configurations that can model the server as well as the database however you desire. However, I recommend you don't touch anything - only specify the required fields for the server to run properly. For the most part, everything has already been established and optimized (though don't take my word for it). Nevertheless, you are free to tinker with the settings however you like.
    - Inside `/server-settings/` folder you can modify all the settings related to the server - such as IP address, port, backlog, the number of virtual threads handling user interaction, the email users will be sent when creating an account or logging in and so forth.
    - Inside `/logger-settings/` folder you can configure the logging of the server - the logging style, the logger output etc.
    - Inside `/emailer-settings/` folder you are required to specify essential information for the emailer to operate as intended - username, password. Additionally, you are free to change the SMTP server and port.
    - Inside `/donation-settings/` folder you can place your donation page HTML or redirect clients to another website. There is already a very simply donation page integrated (it does not work all too well though).
    - Lastly `/database-settings/` folder you can determine all kinds of settings related to the database and its connection with the server - e.g driver settings, pooling settings, hashing options and so forth. The setup of the database has already been discussed/addressed. In addition, you are required to enter databases credenetials (username, password, address port) on the settings.
4. **Start the Server:**
	- Once configured, **use the provided scripts** to run the application directly through the terminal:
               1. `sudo systemctl enable ermis-server.service`
               2. `sudo systemctl start ermis-server.service` or `./srv/Ermis-Server/Ermis-Server.sh`