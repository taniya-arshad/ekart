# eKart – Run on Another Laptop

This guide explains how to run the eKart application on another Windows laptop using Docker. Java, Maven, Node.js, MySQL, Redis, and Kafka do not need to be installed separately; Docker runs the required containers.

## 1. Prerequisites

Install:

- [Git](https://git-scm.com/downloads)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

Start Docker Desktop and wait until it is running.

## 2. Clone the repository

Open PowerShell:

```powershell
git clone https://github.com/taniya-arshad/ekart.git
cd ekart
```

The commands below assume that `docker-compose.yml`, `Dockerfile`, `.env`, and the SQL dump are in the repository root, as in the project structure shared for this guide.

## 3. Create your local `.env` file

The repository's `.env` file contains the MySQL password variable used by Docker Compose. Do not commit a real `.env` file or share passwords publicly.

If the repository does not contain a local `.env` file, create one in the project root:

```powershell
notepad .env
```

Add the following line, replacing the example with a password you choose:

```env
MYSQL_ROOT_PASSWORD=ChooseYourOwnStrongPassword
```

Save the file. Use this same password for the MySQL container and the backend connection. The `.env` file should remain local and be ignored by Git.

> If `.env` already exists after cloning, check that it contains the variable above. Replace any example value with your own password. Do not overwrite other required variables if the file contains them.

## 4. Create the Docker network

The supplied Compose configuration declares `ekart-network` as an external network, so create it before starting the application:

```powershell
docker network create ekart-network
```

If Docker says that the network already exists, continue.

## 5. Start MySQL

Create a persistent Docker volume and start MySQL:

```powershell
docker volume create ekart-mysql-data

docker run -d `
  --name ekart-mysql `
  --network ekart-network `
  -p 3307:3306 `
  --env-file .env `
  -e MYSQL_DATABASE=ekart `
  -v ekart-mysql-data:/var/lib/mysql `
  mysql:8.0
```

Wait for MySQL to finish initializing before importing the database. You can check its startup logs with:

```powershell
docker logs ekart-mysql
```

Look for the message indicating that MySQL is ready for connections.

### Import the existing database dump

The repository includes the SQL dump `Dump20261129.sql`. From the project root, run this in **Command Prompt (cmd.exe)**:

```cmd
docker exec -i ekart-mysql mysql -uroot -pYOUR_MYSQL_PASSWORD ekart < Dump20261129.sql
```

Replace `YOUR_MYSQL_PASSWORD` with the value you set in `.env` (do not include angle brackets). This command imports the dump into the `ekart` database.

If the SQL dump has a different filename in the cloned repository, use that exact filename instead.

## 6. Start Redis

```powershell
docker run -d `
  --name ekart-redis `
  --network ekart-network `
  -p 6379:6379 `
  redis
```

## 7. Start Kafka

The application connects to Kafka at `ekart-kafka:9092`. The existing setup uses the `apache/kafka:4.1.2` image, container name `ekart-kafka`, persistent volume `ekart-kafka-data`, and maps host port `9092` to container port `9094`.

Kafka also needs its internal Docker listener on port `9092` so the backend can connect using `ekart-kafka:9092`. Configure the broker's internal and external listeners accordingly when creating the container. The previously shared container inspection file contains the backend and frontend details, but does **not** include Kafka's environment variables; therefore, verify the Kafka listener settings against the working Kafka setup before using a Kafka `docker run` command.

After Kafka is running, ensure the topic `order-events` exists. If it does not, create it from inside the Kafka container:

```powershell
docker exec ekart-kafka /opt/kafka/bin/kafka-topics.sh --create --if-not-exists --topic order-events --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

## 8. Build and start the backend and frontend

The root `docker-compose.yml` already defines both application services:

- Backend: `ekart-backend:latest`, container `ekart-backend`, port `8081:8081`
- Frontend: `ekart-frontend:latest`, container `ekart-frontend`, port `3000:80`

It also passes `MYSQL_ROOT_PASSWORD` from `.env` to the backend as `SPRING_DATASOURCE_PASSWORD`.

Once MySQL, Redis, and Kafka are running and ready, build and start the two application services from the repository root:

```powershell
docker compose up --build -d
```

Check the running containers:

```powershell
docker ps
```

Check backend logs if needed:

```powershell
docker logs ekart-backend
```

## 9. Open eKart

Open your browser:

```text
http://localhost:3000/login
```

The backend API is available locally at:

```text
http://localhost:8081
```

## 10. Starting and stopping the project later

To start the application containers after they have been created:

```powershell
docker compose start
docker start ekart-mysql ekart-redis ekart-kafka
```

To stop the application containers:

```powershell
docker compose stop
docker stop ekart-mysql ekart-redis ekart-kafka
```

To stop and remove only the frontend and backend containers created by Compose:

```powershell
docker compose down
```

This does not delete the MySQL or Kafka data volumes. Do not run `docker volume rm` unless you intentionally want to delete stored data.

## Container and port reference

| Service | Container name | Image | Host port | Container port |
|---|---|---|---:|---:|
| MySQL | `ekart-mysql` | `mysql:8.0` | 3307 | 3306 |
| Redis | `ekart-redis` | `redis` | 6379 | 6379 |
| Kafka | `ekart-kafka` | `apache/kafka:4.1.2` | 9092 | 9094 (external listener) |
| Backend | `ekart-backend` | Built from the root `Dockerfile` | 8081 | 8081 |
| Frontend | `ekart-frontend` | Built from `frontend/Dockerfile` | 3000 | 80 |

All containers must be attached to the Docker network `ekart-network` so they can resolve one another by container name.

## Important notes

- Import the SQL dump into MySQL before starting the backend.
- The MySQL password in `.env` must match the password used to initialize the MySQL container. The Compose file passes the same variable to Spring Boot.
- MySQL's `MYSQL_ROOT_PASSWORD` initialization variable is applied when the MySQL data directory is first initialized. Changing `.env` later does not change the password in an already-initialized database volume.
- Keep `.env` private. Commit an `.env.example` with placeholder values instead, if you want to document the required variable.
- Do not expose database, Redis, or Kafka ports publicly on an internet-facing server.
- `docker compose up --build -d` starts only the backend and frontend defined in the supplied Compose file. MySQL, Redis, and Kafka are started separately in the steps above.
- The Compose file uses `depends_on` for frontend/backend only; it does not wait for MySQL, Redis, or Kafka to become ready. Start those services first and allow them to initialize.
- The Kafka listener configuration must match the working setup. Confirm it before relying on the Kafka step on a new machine.
