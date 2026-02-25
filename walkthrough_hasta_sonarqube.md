# Guía Completa de Configuración: Monitoreo y Calidad de Código (hasta SonarQube)

Esta guía documenta paso a paso todo lo que se ha configurado hasta llegar a la integración de SonarQube. Siguiendo estos pasos, cualquier usuario podrá levantar el mismo stack de monitoreo (Prometheus, Grafana, Loki, Promtail) y de calidad de código (SonarQube) mediante Docker Compose.

## 1. Requisitos Previos
- Docker y Docker Compose instalados en la máquina (Ubuntu/Linux).
- Jenkins u otra aplicación generando logs en `/var/lib/jenkins/jobs` (si es aplicable, ya que Promtail está configurado para leer directamente de esa ruta).
- El puerto `8080` (Jenkins) y `8090` (Django API) en ejecución en el host u otra ubicación accesible, para que Prometheus pueda recolectar métricas.

## 2. Estructura del Proyecto
Crea un directorio para alojar los archivos de configuración (por ejemplo, `monitoring`) y navega hasta él:

```bash
mkdir -p ~/monitoring
cd ~/monitoring
```

## 3. Archivos de Configuración

Dentro de este directorio, se deben crear los siguientes archivos:

### 3.1 `prometheus.yml`
Archivo de configuración para Prometheus. Define los jobs o aplicaciones de las que Prometheus recolectará métricas mediante polling.

Crea el archivo `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'jenkins'
    metrics_path: '/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
  - job_name: 'django-api'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['host.docker.internal:8090']
```

### 3.2 `promtail-config.yml`
Archivo de configuración para Promtail. Este agente enviará los logs que recolecte hacia Loki.

Crea el archivo `promtail-config.yml`:

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: jenkins_logs
    static_configs:
      - targets:
          - localhost
        labels:
          job: jenkins
          __path__: /var/log/jenkins/jobs/**/*.log # Escanea todos los logs de los builds
```

### 3.3 `docker-compose.yml`
Este es el archivo principal de orquestación para integrar contenedores, volúmenes de persistencia y puertos.

Crea el archivo `docker-compose.yml`:

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    extra_hosts:
      - "host.docker.internal:host-gateway"

  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml
    restart: unless-stopped

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - /var/lib/jenkins/jobs:/var/log/jenkins/jobs:ro # Mapeo de logs de Jenkins
      - ./promtail-config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    depends_on:
      - prometheus
      - loki

  sonarqube:
    image: sonarqube:lts-community
    container_name: sonarqube
    restart: unless-stopped
    depends_on:
      - db
    ports:
      - "9000:9000"
    environment:
      - SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar
      - SONAR_JDBC_USERNAME=sonar
      - SONAR_JDBC_PASSWORD=sonar
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs

  db:
    image: postgres:15
    container_name: postgres
    restart: unless-stopped
    environment:
      - POSTGRES_USER=sonar
      - POSTGRES_PASSWORD=sonar
      - POSTGRES_DB=sonar
    volumes:
      - postgresql_data:/var/lib/postgresql/data

volumes:
  prometheus_data:
  grafana_data:
  postgresql_data:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
```

## 4. Despliegue del Stack

Una vez guardados los tres archivos anteriores en el mismo directorio, ejecuta el siguiente comando:

```bash
docker-compose up -d
```

Este comando descargará las imágenes de Docker necesarias y arrancará los contenedores en segundo plano (`-d`).

## 5. Verificación de los Servicios

Una vez que el proceso culmine con éxito, los siguientes servicios estarán accesibles:

- **Prometheus** (Plataforma de métricas): `http://localhost:9090`
- **Grafana** (Visualizaciones y Dashboards): `http://localhost:3000`
  - Usuario: `admin`
  - Contraseña inicial: `admin` (pedirá cambiarla)
- **SonarQube** (Calidad de Código): `http://localhost:9000`
  - Credenciales iniciales: `admin` / `admin` (pedirá cambiarla al primer inicio)
- **Loki** (Motor de Logs): Puerto `3100` (Recibe tráfico interno del stack).

### Qué se ha logrado hasta este punto:
1. **Recolección de Métricas**: Prometheus está habilitado para consumir datos de métricas de Jenkins y de una app externa (Django API). Al usar `host.docker.internal`, logra contactar con las aplicaciones que corren localmente en la máquina host.
2. **Centralización de Logs**: Mediante Promtail lograste leer archivos directamente del sistema host en `/var/lib/jenkins/jobs` para derivarlos de manera segura a la base de datos de Loki.
3. **Observabilidad**: La interfaz de Grafana está habilitada para agregar posteriormente Prometheus y Loki como fuentes de datos (*Data Sources*).
4. **Análisis Estático de Código**: Se ha añadido un servidor de SonarQube persistido con una base de datos PostgreSQL de fondo. Todos los datos, métricas y reglas permanecerán intactos aunque se reinicien o actualicen los contenedores, gracias a la declaración de volúmenes de Docker en el archivo `docker-compose.yml`.
