### Comprehensive guide for installation of ermis-server.

This guide covers versions:
* _v2.0.0_

## MIGRATING FROM PREVIOUS VERSION
The migration to the new version is - for the most part - a seamless process. It is a good idea, however, to follow
the ensuing steps in order to ensure that no issues arise in clients:
1. Convert all profile photos to JPEG
     ```bash
     sudo apt-get install imagemagick
     magick mogrify -format jpg /var/lib/ermis-server/profile-photos/*
     ```

# Docker Install

## Prerequisites

- Ensure you have [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) installed on your server.

     > 
     > ```bash
     > #!/bin/sh
     >
     > set -o errexit
     > set -o nounset
     >
     > IFS=$(printf '\n\t')
     >
     > # Docker
     > sudo apt remove --yes docker docker-engine docker.io containerd runc || true
     > sudo apt update
     > sudo apt --yes --no-install-recommends install apt-transport-https ca-certificates
     > wget --quiet --output-document=- https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
     > sudo add-apt-repository --yes "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/ubuntu $(lsb_release --codename -- short) stable"
     > sudo apt update
     > sudo apt --yes --no-install-recommends install docker-ce docker-ce-cli containerd.io
     > sudo usermod --append --groups docker "$USER"
     > sudo systemctl enable docker
     > printf '\nDocker installed successfully\n\n'
     >
     > printf 'Waiting for Docker to start...\n\n'
     > sleep 5
     >
     > # Docker Compose
     > sudo wget --output-document=/usr/local/bin/docker-compose "https://github.com/docker/compose/releases/download/$(wget --quiet --output-document=- https://api.github.com/repos/docker/compose/releases/latest | grep --perl-regexp --only-matching '"tag_name": "\K.*?(?=")')/run.sh"
     > sudo chmod +x /usr/local/bin/docker-compose
     > sudo wget --output-document=/etc/bash_completion.d/docker-compose "https://raw.githubusercontent.com/docker/compose/$(docker-compose version --short)/contrib/completion/bash/docker-compose"
     > printf '\nDocker Compose installed successfully\n\n'
     > ```

- SMTP credentials (Gmail, ProtonMail, private Stalwart SMTP server, etc.)

> [!IMPORTANT]
>
> If you are migrating from a previous version (e.g `v1.4.0-rc7`), you will have to purge your `ermis-configs` directory and re-execute `setup_configs.sh`.

## Deployment

1. **Create dedicated directory:**
   ```bash
   mkdir -p ~/docker/ermis-server
   cd ~/docker/ermis-server
   ```
2. **Download and extract `ermis-docker.tar.gz`. You can easily obtain the latest version from [GitHub Releases](https://github.com/Koukobin/Ermis/releases):**
   ```bash
   wget https://github.com/Koukobin/Ermis/releases/download/server-vX.Y.Z/ermis-docker-X.Y.Z.tar.gz
   tar -xf ermis-docker-X.Y.Z.tar.gz
   ```
3. **Setup**
   ```bash
   chmod +x setup_configs.sh
   ./setup_configs.sh
   ```
4. **Define Secrets**
   ```bash
   chmod +x set_secret.sh
   ./set_secret.sh
   ```
5. **Generate SSL Certificate**
   ```bash
   chmod +x gen_certs.sh
   ./gen_certs.sh
   ```
6. **Run Docker**
   ```bash
   docker compose up
   ```
   If compose runs _successfully with no errors_, you can run Docker in detached mode using the -d flag:
   ```bash
   docker compose up -d
   ```

> [!TIP]
> You can read docker logs via
> ```docker compose logs -f ermis-server```

> [!NOTE]
> **Once a db user is configured** - with a db password defined in
> docker secrets -, **his credentials are immutable**, meaning that if the db password is subsequently
> changed using `./set_secret.sh`, that change won't be reflected in the actual db user.
>
> Consequently, you have to manually update the db users' password:
> ```bash
> docker exec -it ermis-server bash
> psql -U postgres
> ALTER USER ermis_admin WITH PASSWORD 'your_new_password'; # Don't forget semicolon
> \q
> exit
> ```

---

# Debian-based Linux distributions

## Prerequisites

- SMTP credentials (Gmail, ProtonMail, private Stalwart SMTP server, etc.)

## System Requirements

1. **Install Nginx:**
    ```bash
    sudo add-apt-repository ppa:ondrej/nginx # Ensure correct PPA exists (Depending on your distribution and version this may be redundant)
    sudo apt update
    sudo apt install nginx-full
    ```
2. **Install JREv17+**
    ```bash
    sudo apt install openjdk-21-jre-headless # Not necessary to use OpenJDK or version 21 specifically
    ```
3. **Install Database Management System:**
    ```bash
    sudo apt install postgresql-14
    ```
4. **Install Coturn:**
    ```bash
    sudo apt install coturn
    ```

## Setup Instructions

Firstly, you will have to obtain and execute the appropriate server installer **- only via the terminal using `sudo dpkg -i ermis-server.deb` -** for your individual platform; you can acquire the latest Ermis-Server installer easily from [GitHub Releases](https://github.com/Koukobin/Ermis/releases?q=Server&expanded=true).

To get the server running, follow these steps:

1. **Generate an SSL Certificate**  
   - I highly recommend this guide on generating SSL certificates: [_Getting Started with SSL certificates_](https://www.youtube.com/watch?v=VH4gXcvkmOY)
> [!IMPORTANT]
> SSL CERTS ARE LOCATED UNDER `/etc/ermis-server/certs`
>
> By default, server configs point to `keystore.jks` `server_full.pem` `server.key` (which live under `/etc/ermis-server/certs`)
>

> [!TIP]
> Alternatively, you can use the OpenSSL certificate generator located under `/etc/ermis-server/certs` or follow this [basic guide](https://github.com/Koukobin/Ermis/wiki/Certificate-Generation) I constructed/assembled to generate certificates through the terminal.
>
> Or even more simply:
>
> ```bash
> # First switch to `ermis` user
> su ermis
>
> # Create `certs` directory
> cd /etc/ermis-server/
> mkdir certs
> cd certs
>
> # CHANGE TO SOMETHING UNIQUE
> ALIAS=MY_ALIAS
> PASS=CHANGE_ME
> SUBJ="/C=US/ST=State/L=City/O=Organization/OU=Unit/CN=example.com"
> 
> openssl req -x509 -days 3650 -newkey rsa:4096 -nodes \
>   -keyout selfsigned.key -out selfsigned.crt \
>   -subj "$SUBJ"
> 
> openssl pkcs12 -export \
>   -in selfsigned.crt \
>   -inkey selfsigned.key \
>   -name "$ALIAS" \
>   -out selfsigned.p12 \
>   -passout pass:"$PASS"
>
> keytool -importkeystore \
>   -deststorepass "$PASS" \
>   -destkeypass "$PASS" \
>   -destkeystore selfsigned.jks \
>   -srckeystore selfsigned.p12 \
>   -srcstoretype PKCS12 \
>   -srcstorepass "$PASS" \
>   -alias "$ALIAS"
> ```
>

2. **Access the PostgreSQL shell and ensure you can access the ermis_database via ermis_admin user created during the installation process:**
   ```bash
   psql -h 127.0.0.1 -U ermis_admin -d ermis_database
   ```
> [!NOTE]
> If this fails, create database manually: 
> 1. Access the PostgreSQL shell
>    ```bash
>    sudo -u postgres psql
>    ```
> 2. Create a new user and database:
>    ```sql
>    CREATE USER ermis_admin WITH PASSWORD 'ermis_password'; -- CHANGE PASSWORD TO SOMETHING UNIQUE
>    CREATE DATABASE ermis_database;
>    GRANT ALL PRIVILEGES ON DATABASE ermis_database to ermis_admin;
>    CREATE SCHEMA public;
>    GRANT ALL ON SCHEMA public TO ermis_admin;
>    \c ermis_database;
>    SET search_path TO public;
>    ALTER ROLE ermis_admin SET search_path TO public;
>    ALTER SCHEMA public OWNER TO ermis_admin;
>    exit
>    ```
> 3. Ensure you can access the PostgreSQL database:
>    ```bash
>    psql -h 127.0.0.1 -U ermis_admin -d ermis_database
>    ```

    The rest of the database will be automatically configured once the server runs.
3. Change into `ermis` user:
    ```bash
    su ermis
    ```
4. **Edit Configuration Files:**  
Navigate to `/etc/ermis-server/configs/`. There, you will be faced with a wide variety of configurations that can tailor the server as well as the database however you desire. However, I recommend you don't touch anything - only specify the required fields for the server to run properly. For the most part, everything is already optimized and configured for maximum security (I explicitly declare here, though, that I won't be liable if this turns out not to be the case). Nevertheless, you are free to tinker with the settings and modify them however you like.
    - Inside `/server-settings/` folder you have to specify settings related to the server - such as IP address, port, backlog, the number of threads handling user interaction, and even the encryption protocols, key exchange algorithms and cipher-suites used.
         * Specify **IP address in `general-settings`**
    - Inside `/logger-settings/` folder you can configure the logging of the server - the logging style, the logger output etc.
    - Inside `/emailer-settings/` folder you are required to specify essential information for the emailer to operate as intended - i.e. the username and password. Additionally, you are free to change the SMTP server and port.
         * Specify **SMTP username in `general-settings`**
    - Inside `/email-templates/` folder you can customize the UI of emails sent to users, including the verification code UI.
    - Inside `/donation-settings/` folder you can place your donation page HTML or redirect clients to another website. There is already a very basic and rudimental donation page integrated (it does not work all too well though).
    - Lastly `/database-settings/` folder you can modify all kinds of settings related to the database and its connection with the server - e.g driver settings, pooling settings, hashing options and so forth. The setup of the database has already been discussed/addressed. In addition, you are required to enter databases credentials (username, password, address port) on the settings.
5. **Configure systemd credentials:**
    - Refer to `/usr/share/doc/ermis-server/README.Debian`

> [!NOTE]
>
> You can configure systemd passwords only as root.

6. **Start the Server:**
    - Once configured, **use the provided scripts** to run the application directly through the terminal:
        1. `sudo systemctl enable ermis-server.service`
        2. `sudo systemctl start ermis-server.service` or `cd /opt/ermis-server/ && ./ermis-server.sh`
        3. `sudo systemctl start nginx && sudo systemctl restart nginx`
    - You can, in addition, view systemd logs using journalctl:
        ```bash
        journalctl -u ermis-server.service -e
        ```
7. **Open UDP/TCP ports - if firewall is enabled:**
   ```bash
   sudo ufw allow 80   # Required for Nginx server
   sudo ufw allow 443  # Required for Nginx server
   sudo ufw allow 9999 # Required for WebRTC signalling server
   sudo ufw allow 5439 # Optional for WebRTC STUN/TURN  server (Will default to a public STUN/TURN server if not available)
   sudo ufw allow 5440 # Optional for WebRTC STUN/TURN  server (Will default to a public STUN/TURN server if not available)
   sudo ufw allow 5551 # Required for primary messaging server
   ```

> [!IMPORTANT]
> If you want to open the server to the globe, you will also have to port forward all the aforementioned ports.
>
> [How to port forward](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide)
