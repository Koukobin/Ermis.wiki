# Home

**Ermis-Server** is an open-source, Java-based backend application that handles everything related to the server-side for the Ermis platform, — including communication, message routing, and data sync —, designed with scalability and security in mind.


Ermis-Server is primarily built in **Java**. It uses [Netty](https://netty.io/),a non-blocking I/O client-server framework, that facilitates network communication in Java. Netty is trusted by several major tech companies due to its performance and scalability in handling high-throughput and low-latency applications. Some notable examples include: **_Twitter_**, **_Apple_**, **_Google_**, **_Amazon_**, **_WhatsApp_** and **_Spotify_**. All the aforementioned companies and apps differ radically on their services, yet, there is one common framework that they share which brings them to life: _**Netty**_. 

For data management, Ermis-Server uses **PostgreSQL** as its database. After extensive trial and error, I settled with PostgreSQL due to a wide array of reasons, with its advanced indexing capabilities being the primary factor. By contrast, other relational databases like MySQL posed significant constraints in the database's structure, making PostgreSQL the most pragmatic solution for the application's needs.

# Set up Project Locally

In order to set up Ermis-Server locally, and tailor it to your liking — follow the steps below:

1. Clone repository ([How to clone GitHub repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository))
2. Install JDK (**Version 17** or above)
3. Install Maven ([How to setup Maven](https://www.geeksforgeeks.org/devops/how-to-install-maven-on-linux/))
4. Execute `build.sh` on your terminal from the root directory of the source tree
```bash
chmod +x build.sh
./build.sh
```
5. Enter `Ermis-Server` folder. You can then run:

> [!NOTE]
> When running normally, you must specify `/etc/ermis-server/configs/dev.conf`.  
> Either install ermis-server system-wide, or simply copy the config file:
> ```bash
> sudo mkdir -p /etc/ermis-server/
> sudo cp Installers/Unix/DEB/ermis-server-installer_all/etc/ermis-server/configs/dev.conf /etc/ermis-server/dev.conf
> ```

```bash
mvn exec:java
```

> [!NOTE]
> You don't need to specify an emailer in dev mode.

## Running using Docker
To run using Docker:

1. Copy bootstrap scripts:
```bash
cp Docker/bootstrap/*.sh .
```
2. Follow the Docker [setup guide](https://github.com/Koukobin/Ermis/wiki/Ermis%E2%80%90Server-Installation) for the appropriate version.
3. Add `.env` file specifying server version:
``` bash
echo "SERVER_VERSION=stable" > .env
```
4. Initialize compose:
```bash
docker compose -f docker.compose.dev.yml up --build
```

# Running Integration Tests

To run integration tests, you'll need Docker installed. On **Debian Linux**:
```bash
sudo apt update && sudo apt install -y docker.io docker-compose
sudo groupadd -f docker
sudo gpasswd -a $USER docker
sudo service docker restart
```