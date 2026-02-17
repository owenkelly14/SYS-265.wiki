# Multi-Container Docker Application
## Flask Web App + PostgreSQL Database
Ubuntu 24.04 | Docker | Docker Compose | Proxmox VM

---

## Overview

This project demonstrates deployment of a multi-container Dockerized application using Docker Compose on Ubuntu 24.04.

The application consists of:

- A custom-built Flask web application container
- A PostgreSQL database container
- A persistent Docker volume
- A custom bridge network
- Environment variable configuration
- Port mapping for external access

Deployment Environment:

- **VM:** docker01  
- **OS:** Ubuntu 24.04.2 LTS  
- **IP Address:** 10.0.5.12  
- **Platform:** Proxmox  

Application URL:

http://10.0.5.12:8080

---

## Architecture Overview

```
Client (wks01 browser)
        ↓
http://10.0.5.12:8080
        ↓
Flask Container (flask-web)
        ↓
Docker Bridge Network (app-network)
        ↓
PostgreSQL Container (postgres-db)
        ↓
Docker Volume (postgres-data)
```

---

## Phase 1 — System Preparation

### Update System

```
sudo apt update
sudo apt upgrade -y
```

---

## Phase 2 — Install Docker

### Install Prerequisites

```
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
```

### Add Docker GPG Key

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

### Add Docker Repository

```
echo \
"deb [arch=$(dpkg --print-architecture) \
signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Install Docker Engine and Compose Plugin

```
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## Phase 3 — Configure Non-Root Docker Access

```
sudo usermod -aG docker owen
```

Logout and log back in.

Verify:

```
docker --version
docker compose version
docker ps
```

---

## Phase 4 — Create Project Structure

```
mkdir ~/docker-project
cd ~/docker-project
mkdir app
cd app
```

Verify:

```
pwd
tree
```

Expected structure:

```
docker-project/
└── app/
    ├── app.py
    ├── Dockerfile
    └── requirements.txt
```

---

## Phase 5 — Create Flask Application

### Create app.py

```
nano app.py
```

Final Code:

```python
from flask import Flask
import psycopg2
import os

app = Flask(__name__)

def get_db_connection():
    conn = psycopg2.connect(
        host="db",
        database=os.environ.get("POSTGRES_DB"),
        user=os.environ.get("POSTGRES_USER"),
        password=os.environ.get("POSTGRES_PASSWORD")
    )
    return conn

@app.route("/")
def hello():
    conn = get_db_connection()
    cur = conn.cursor()
    cur.execute("SELECT version();")
    db_version = cur.fetchone()
    cur.close()
    conn.close()
    return f"<h1>Docker Flask App Connected!</h1><p>Database Version: {db_version}</p>"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

---

### Create requirements.txt

```
nano requirements.txt
```

Contents:

```
flask
psycopg2-binary
```

---

### Create Dockerfile

```
nano Dockerfile
```

Contents:

```
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

---

## Phase 6 — Create docker-compose.yml

```
cd ~/docker-project
nano docker-compose.yml
```

Final Configuration:

```yaml
services:
  web:
    build: ./app
    container_name: flask-web
    ports:
      - "8080:5000"
    environment:
      POSTGRES_DB: mydatabase
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: postgres:15
    container_name: postgres-db
    restart: always
    environment:
      POSTGRES_DB: mydatabase
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network

volumes:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

---

## Phase 7 — Build and Deploy

```
docker compose up --build -d
```

Verify:

```
docker ps
```

---

## Phase 8 — Database Persistence Testing

Enter PostgreSQL:

```
docker exec -it postgres-db psql -U myuser -d mydatabase
```

Create table:

```sql
CREATE TABLE testdata (
    id SERIAL PRIMARY KEY,
    message TEXT
);
```

Insert record:

```sql
INSERT INTO testdata (message) VALUES ('Persistence works!');
```

Verify:

```sql
SELECT * FROM testdata;
```

Exit:

```
\q
```

Stop containers:

```
docker compose down
```

Restart:

```
docker compose up -d
```

Verify persistence:

```
docker exec -it postgres-db psql -U myuser -d mydatabase
SELECT * FROM testdata;
```

---

## Docker Commands Used

```
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl gnupg
sudo usermod -aG docker owen
docker --version
docker compose version
docker ps
docker compose up --build -d
docker compose down
docker exec -it postgres-db psql -U myuser -d mydatabase
```

---

## References

- https://docs.docker.com/engine/install/ubuntu/
- https://docs.docker.com/compose/
- https://hub.docker.com/_/postgres
- https://hub.docker.com/_/python
- https://flask.palletsprojects.com/
- https://www.psycopg.org/docs/
