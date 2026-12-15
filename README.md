# Flask + PostgreSQL with Docker Compose

A multi-container web application that runs a Flask app connected to a PostgreSQL database, deployed on AWS EC2 using **Docker Compose**, a **multi-stage Dockerfile**, and **persistent volume storage**.

The app is a simple visit counter: every page load is stored as a row in PostgreSQL, and the total survives container restarts and removals.

Built as the final project of my Cloud & DevOps hands-on practice (Class 5: Docker Volumes, Multi-Stage Builds & Docker Compose).

---
**LinkedIn Post** [Here](https://lnkd.in/p/dD6hf46Z)

## Architecture

```mermaid
flowchart LR
    U[🌐 Browser] -- "port 5000" --> W
    subgraph EC2["AWS EC2 (Ubuntu)"]
        subgraph N["Compose network"]
            W["web<br/>Flask app<br/>(multi-stage image)"] -- "host: db<br/>port 5432" --> D["db<br/>PostgreSQL 16"]
        end
        D --- V[("pgdata<br/>named volume")]
    end
```

- **web**: Flask app built from a multi-stage Dockerfile, exposed on port 5000
- **db**: official PostgreSQL 16 image, reachable from `web` by its service name `db`
- **pgdata**: named volume that keeps the database data outside the container

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.12 + Flask 3.0.3 | Web application |
| psycopg2 | Python driver for PostgreSQL |
| PostgreSQL 16 | Database |
| Docker (multi-stage build) | Small, secure app image |
| Docker Compose | Multi-container orchestration |
| Docker Volumes | Data persistence |
| AWS EC2 (Ubuntu 24.04) | Cloud host |

## 📁 Project Structure

```
flask-postgres/
├── app.py            # Flask visit-counter app
├── requirements.txt  # Python dependencies
├── Dockerfile        # Multi-stage build
├── compose.yaml      # Defines web + db services and the volume
├── .env.example      # Template for environment variables
├── .gitignore        # Keeps the real .env out of Git
├── screenshots/
└── README.md
```

## ✨ Key Concepts Demonstrated

### 1. Multi-stage build
```dockerfile
FROM python:3.12 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```
Dependencies are installed in the full `python:3.12` image, and only the installed packages are copied into the lightweight `python:3.12-slim` image. Build tools never reach the final image, which keeps it small and reduces the attack surface.

### 2. Docker Compose
One `compose.yaml` defines both services, their environment variables, ports, the shared network, and the volume. A single `docker compose up` starts everything.

### 3. Health checks and startup order
```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
depends_on:
  db:
    condition: service_healthy
```
Flask waits until PostgreSQL is actually accepting connections, not just started, which prevents connection errors on startup.

### 4. Persistent storage
```yaml
volumes:
  - pgdata:/var/lib/postgresql/data
```
The database files live in a named volume, so data survives `docker compose down` and container re-creation.

### 5. Configuration through environment variables
Credentials are stored in a `.env` file that Compose reads automatically. The real `.env` is excluded from Git, and `.env.example` documents which variables are needed.

## 🚀 How to Run

### Prerequisites
- Ubuntu machine (e.g. AWS EC2) with Docker and the Docker Compose plugin
- Port 5000 open in the security group (for EC2)

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2 git -y
sudo usermod -aG docker $USER && newgrp docker
```

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/flask-postgres.git
cd flask-postgres
```

### 2. Create your `.env` file
```bash
cp .env.example .env
nano .env        # set your own password
```

### 3. Build and start
```bash
docker compose up -d --build
docker compose ps
```

### 4. Open the app
```
http://<EC2-public-IP>:5000
```
Each refresh increases the visit count.

## 📸 Screenshots

### Both services running (`docker compose ps`)

<img width="1920" height="979" alt="dokcer compose ps" src="https://github.com/user-attachments/assets/027bb0f7-6629-47c6-b06b-b04861f5f647" />



### App running in the browser
<img width="1920" height="979" alt="Flask app in browser" src="https://github.com/user-attachments/assets/aeee2606-735d-4838-8002-cf5ba0a9e5c4" />



## 🧪 Testing Data Persistence

```bash
docker compose down        # removes containers, keeps the volume
docker compose up -d
curl http://localhost:5000 # count continues from before ✅

docker compose down -v     # also removes the volume
docker compose up -d
curl http://localhost:5000 # count resets to 1
```

Query the database directly:
```bash
docker compose exec db psql -U flaskuser -d flaskdb -c "SELECT * FROM visits;"
```

## 📋 Useful Commands

| Command | Description |
|---------|-------------|
| `docker compose up -d --build` | Build images and start all services |
| `docker compose ps` | Show service status |
| `docker compose logs -f web` | Follow the Flask logs |
| `docker compose down` | Stop and remove containers (data kept) |
| `docker compose down -v` | Also delete volumes (data lost) |
| `docker compose config` | Validate `compose.yaml` and show the final config |

## 🧰 Troubleshooting

| Problem | Fix |
|---------|-----|
| `web` keeps exiting | Check `docker compose logs web` |
| Password authentication failed | Postgres only reads credentials on first start; run `docker compose down -v` and start again |
| Browser times out | Open port 5000 in the security group |
| Code changes not showing | Rebuild with `docker compose up -d --build` |
| No space left on device | Run `docker system prune -a` |

## 💡 Key Learnings

- Container data is temporary by default; **volumes** make it persistent.
- **Volumes** suit database and app data, while **bind mounts** suit source code and config files.
- **Multi-stage builds** keep compilers and build tools out of the final image.
- In Compose, services reach each other **by service name** through Docker's built-in DNS.
- `depends_on` alone only controls start order; combined with a **healthcheck**, it waits for real readiness.
- `docker compose down -v` deletes volumes, so use it only when you want to wipe data.

## 🙏 Acknowledgments

Thanks to **Pak-Japan Centre**, **Plus W**, and my instructors for the hands-on Cloud & DevOps training.
