## System Requirements

* PostgreSQLv14+
* JREv17+

## Setup Instructions

To get the server running, follow these steps:

1. **Generate an SSL Certificate:** Ensure secure data transfer between clients and the server.
2. **Configure Database:**
    1. Install PostgreSQL.
    2. Switch to the PostgreSQL user:
       ```bash
       sudo -i -u postgres
       ```
    3. Access the PostgreSQL shell:
       ```bash
       psql -h 127.0.0.1 -U chatapp_admin -d chatapp_database
       ```
    4. Create a new user and database:
       ```sql
       CREATE USER chatapp_admin WITH PASSWORD 'password';
       CREATEDB chatapp_database;
       ```

    The rest of the database will be automatically configured once the server runs.
3. **Edit Configuration Files:**
    - Navigate to `ChatApp-Server/configs/`.
    - Fill in the required fields such as database credentials, SSL details, and port numbers.
4. **Start the Server:**
	- Once configured, **use the provided scripts** to run the application directly through the terminal: