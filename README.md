# Cheque Management Full Stack App

A small full stack application for trying out OpenTelemetry. It is a plain, uninstrumented app: the last two sections show how to add telemetry to it without changing any code.

| Part | Folder | Tech | Port |
|---|---|---|---|
| Frontend | `frontend/` | Python, Flask | 5000 |
| Backend | `backend/` | Java 21, Spring Boot | 8080 |
| Database | not in this repo | PostgreSQL | 5432 |
| Mock data generator | `initMockData/` | Bash, curl | none |

The frontend is a web page for adding and clearing cheques. It calls the backend, and the backend stores the cheques in PostgreSQL. The mock data generator adds a random cheque through the backend every 60 seconds, so there is always some traffic.

`docker-compose.yml` and the `Dockerfile` in each folder show how the parts fit together as containers. The steps below run the app directly on a machine instead.

## Prerequisites

The commands are written for Ubuntu or Debian.

```
sudo apt-get update
sudo apt-get install -y openjdk-21-jdk maven python3 python3-pip python3-venv postgresql postgresql-contrib curl
```

Clone the repository and move into it. Every step below starts from this folder.

```
git clone https://github.com/Harshita-Joshi/Cheque-Mgmt-Full-Stack-App.git
cd Cheque-Mgmt-Full-Stack-App
```

## Start the application

Start the parts in this order. The backend and the frontend each keep their terminal busy, so open a new terminal for every step and `cd` into the repository folder first.

### 1. Database

Start PostgreSQL, then create the user and the database the backend expects. The create commands are needed only the first time.

```
sudo service postgresql start
sudo -u postgres psql --command "CREATE USER username WITH SUPERUSER PASSWORD 'kkpass123';"
sudo -u postgres createdb -O username mydb
```

### 2. Backend

The backend looks for the database on a host named `postgresdb`, which is its name in Docker Compose. Set `POSTGRES_HOST` to point it at the local database.

```
cd backend
export POSTGRES_HOST=localhost
mvn clean install -DskipTests
JAR_FILE=$(find target -name "*.jar" | head -n 1)
java -jar "$JAR_FILE"
```

Check it from another terminal:

```
curl http://localhost:8080/welcome
curl http://localhost:8080/cheques/list
```

### 3. Frontend

```
python3 -m venv venv
source venv/bin/activate
cd frontend
pip install -r requirements.txt
python3 app.py
```

Open http://localhost:5000 in a browser. The page lets you add a cheque and clear the ones that are listed.

### 4. Mock data generator

Start this last, once the backend answers. The script calls the backend by its Docker Compose name, `app-backend`, so the command below swaps that for `localhost` as it runs the script.

```
cd initMockData
sed 's/app-backend/localhost/' generate_mock.sh | bash
```

It adds one random cheque every 60 seconds until you stop it with `Ctrl+C`.

## Python no-code instrumentation (frontend)

This adds traces and metrics to the Flask frontend without editing `app.py`. Telemetry is sent over OTLP to `localhost:4317`, so have an OpenTelemetry Collector or Jaeger listening there if you want to see the traces in a UI. The same data is also printed to the terminal.

Stop the frontend if it is running (`Ctrl+C`), and use the same virtual environment as before.

```
source venv/bin/activate
cd frontend
pip install -r requirements.txt
```

Install the OpenTelemetry packages:

```
pip install \
  opentelemetry-api \
  opentelemetry-sdk \
  opentelemetry-exporter-otlp \
  opentelemetry-instrumentation-flask \
  opentelemetry-instrumentation-requests \
  opentelemetry-distro
```

Let OpenTelemetry scan the installed packages and install the matching instrumentation libraries. This app uses two libraries that support instrumentation: Flask and requests.

```
opentelemetry-bootstrap -a install
```

Set the environment variables:

```
export OTEL_PYTHON_AUTO_INSTRUMENTATION_ENABLED=true
export OTEL_EXPORTER_OTLP_INSECURE=true
export OTEL_TRACES_SAMPLER=always_on
```

Start the frontend through `opentelemetry-instrument`:

```
opentelemetry-instrument \
  --traces_exporter console,otlp \
  --metrics_exporter console \
  --exporter_otlp_endpoint=localhost:4317 \
  --service_name=frontend-service \
  python3 app.py
```

Use the page at http://localhost:5000 a few times: add a cheque, clear a few, refresh. The traces appear under the service name `frontend-service`.

## Java no-code instrumentation (backend)

This adds telemetry to the Spring Boot backend with the OpenTelemetry Java agent, again without editing any code. It also sends to `localhost:4317`.

Stop the backend if it is running (`Ctrl+C`). In the `backend` folder, download the agent:

```
cd backend
wget https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar
```

Start the backend with the agent attached:

```
export POSTGRES_HOST=localhost
JAR_FILE=$(find target -name "*.jar" | head -n 1)
java -javaagent:./opentelemetry-javaagent.jar \
  -Dotel.service.name=cheque-backend \
  -Dotel.exporter.otlp.endpoint=http://localhost:4317 \
  -Dotel.exporter.otlp.protocol=grpc \
  -jar "$JAR_FILE"
```

The traces appear under the service name `cheque-backend`. With both the frontend and the backend instrumented, one click in the web page produces a single trace that runs through both services.
