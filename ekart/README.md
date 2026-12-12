# eKart --- Run on Another Laptop

A step-by-step guide to run the eKart application on a **Windows laptop
using Docker Desktop**.

The backend, frontend, database, cache, and messaging services run in
Docker containers. You do not need to install Java, Maven, Node.js,
MySQL, Redis, or Kafka separately.

> **Scope:** This guide uses the existing eKart Docker setup. Kafka
> listener configuration is intentionally not covered here; use the same
> working Kafka configuration already established for this project.

------------------------------------------------------------------------

## 1. Prerequisites

Install and start:

-   [Git](https://git-scm.com/downloads)
-   [Docker Desktop](https://www.docker.com/products/docker-desktop/)

Wait until Docker Desktop reports that Docker is running.

------------------------------------------------------------------------

## 2. Clone the repository

Open **PowerShell** and run:

``` powershell
git clone https://github.com/taniya-arshad/ekart.git
cd ekart
cd ekart
```

The project files are inside the inner `ekart` directory. After these
commands, your terminal must be in the directory containing
`docker-compose.yml`, `Dockerfile`, `README.md`, and `Dump20261129.sql`.

You can confirm the location with:

``` powershell
dir
```

------------------------------------------------------------------------

## 3. Create the local environment file

The Compose file reads the MySQL password from `.env`.

Create the file:

``` powershell
notepad .env
```

Add a password of your choice:

``` env
MYSQL_ROOT_PASSWORD=ChooseYourOwnStrongPassword
```

Save and close the file.

-   Use this same password when initializing MySQL.
-   Keep `.env` private. It is ignored by Git and should not be
    committed.
-   Do not copy a real password from someone else's machine.

------------------------------------------------------------------------

## 4. Create the Docker network

The Compose file expects an external Docker network named
`ekart-network`.

``` powershell
docker network create ekart-network
```

If Docker reports that the network already exists, continue to the next
step.

------------------------------------------------------------------------

## 5. Start MySQL

Create a persistent volume:

``` powershell
docker volume create ekart-mysql-data
```

Start the MySQL container:

``` powershell
docker run -d `
  --name ekart-mysql `
  --network ekart-network `
  -p 3307:3306 `
  --env-file .env `
  -e MYSQL_DATABASE=ekart `
  -v ekart-mysql-data:/var/lib/mysql `
  mysql:8.0
```

Wait until MySQL has initialized. Check its logs:

``` powershell
docker logs ekart-mysql
```

Continue when MySQL reports that it is ready for connections.

### Import the database

The repository contains `Dump20261129.sql`.

For a safer password prompt without putting the password in the command,
use MySQL Workbench:

1.  Connect to MySQL at `127.0.0.1`, port `3307`, username `root`.
2.  Enter the password you created in `.env`.
3.  Open **Server → Data Import**.
4.  Select **Import from Self-Contained File** and choose
    `Dump20261129.sql`.
5.  Select the `ekart` schema as the target, then start the import.

If MySQL Workbench is not installed, it is optional; it is only one way
to import the supplied SQL dump.

> Import the dump only when setting up a fresh database. Do not import
> it every time you start the application.

------------------------------------------------------------------------

## 6. Start Redis

``` powershell
docker run -d `
  --name ekart-redis `
  --network ekart-network `
  -p 6379:6379 `
  redis
```

------------------------------------------------------------------------

## 7. Start Kafka

The backend is configured to connect to Kafka using:

``` text
ekart-kafka:9092
```

Start Kafka using the **same working Kafka container configuration
already used by this project**.

This guide deliberately does not provide or change Kafka listener
settings. The Kafka container must be attached to `ekart-network` and
must be reachable by the backend at `ekart-kafka:9092`.

After starting Kafka, make sure the `order-events` topic exists. The
topic can be created from inside the Kafka container if it has not
already been created.

------------------------------------------------------------------------

## 8. Build and start the application

Before running Compose, make sure MySQL, Redis, and Kafka are running
and ready.

From the directory containing `docker-compose.yml`, run:

``` powershell
docker compose up --build -d
```

This builds and starts:

Application service   Container          Address
  --------------------- ------------------ -------------------------
Backend               `ekart-backend`    `http://localhost:8081`
Frontend              `ekart-frontend`   `http://localhost:3000`

The Compose file starts the backend and frontend. MySQL, Redis, and
Kafka are started separately in the previous steps.

Check all running containers:

``` powershell
docker ps
```

You should see these five containers:

-   `ekart-mysql`
-   `ekart-redis`
-   `ekart-kafka`
-   `ekart-backend`
-   `ekart-frontend`

------------------------------------------------------------------------

## 9. Open eKart

Open the frontend:

**http://localhost:3000/login**

Backend base address:

**http://localhost:8081**

------------------------------------------------------------------------

## 10. Starting eKart on future days

After the containers have been created once, you do not need to create
them again.

Start Docker Desktop, then run:

``` powershell
docker start ekart-mysql ekart-redis ekart-kafka
```

From the project directory, start the backend and frontend:

``` powershell
docker compose up -d
```

Check the containers:

``` powershell
docker ps
```

If you have changed backend or frontend code and want those changes
included in the Docker images, rebuild:

``` powershell
docker compose up --build -d
```

------------------------------------------------------------------------

## 11. Stop eKart

To stop the backend and frontend:

``` powershell
docker compose stop
```

To stop the database, cache, and Kafka containers:

``` powershell
docker stop ekart-mysql ekart-redis ekart-kafka
```

To stop and remove the backend and frontend containers (without deleting
database volumes):

``` powershell
docker compose down
```

Do **not** use `docker compose down -v` or remove `ekart-mysql-data`
unless you intentionally want to delete persisted database data.

------------------------------------------------------------------------

## 12. Container and port reference

  -----------------------------------------------------------------------------------------
Service      Container name     Image                          Host port   Container port
  ------------ ------------------ ----------------------- ---------------- ----------------
MySQL        `ekart-mysql`      `mysql:8.0`                         3307             3306

Redis        `ekart-redis`      `redis`                             6379             6379

Kafka        `ekart-kafka`      `apache/kafka:4.1.2`                9092   9094 (external
mapping)

Backend      `ekart-backend`    Built from `Dockerfile`             8081             8081

Frontend     `ekart-frontend`   Built from                          3000               80
`frontend/Dockerfile`
  -----------------------------------------------------------------------------------------

All five containers must be attached to the Docker network
`ekart-network` so they can communicate using their container names.

------------------------------------------------------------------------

## Important notes

-   Import `Dump20261129.sql` only when initializing a fresh database.
-   The `.env` password must match the password used when the MySQL data
    volume was first initialized. Changing `.env` later does not change
    the password inside an existing database volume.
-   If a container already exists, start it rather than creating a
    second container with the same name.
-   `docker compose up -d` starts the backend and frontend services
    defined in Compose. It does not start MySQL, Redis, or Kafka.
-   Start MySQL, Redis, and Kafka before starting the backend. Compose
    does not wait for those external containers to become ready.
-   Keep credentials private. Do not commit `.env` or publish real
    database passwords.
-   Kafka listener setup is intentionally left to the existing working
    configuration and is not reconfigured by this guide.
