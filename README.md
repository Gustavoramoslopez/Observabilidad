# 🔍 Mini Stack de Observabilidad - SRE

Stack mínimo de observabilidad con Prometheus + Grafana + Node Exporter.

## 📦 Servicios incluidos

| Servicio | Puerto | Función |
|----------|--------|---------|
| **Prometheus** | 9090 | Recolecta y almacena métricas |
| **Node Exporter** | 9100 | Expone métricas del host (CPU, RAM, disco, red) |
| **Grafana** | 3000 | Visualiza las métricas en dashboards |

## 🚀 Cómo levantarlo

Desde esta carpeta, ejecutá:

```bash
docker compose up -d
```

Esperá unos 10 segundos a que arranquen los contenedores.

## 🌐 Accesos

- **Grafana**: http://localhost:3000
  - Usuario: `admin`
  - Password: `admin`
  - El dashboard "SRE - Node Metrics" ya viene cargado
- **Prometheus**: http://localhost:9090
- **Node Exporter**: http://localhost:9100/metrics

## ✅ Cómo verificar que funciona

1. Abrí http://localhost:9090/targets — debería mostrar los 2 targets en estado **UP**
2. Abrí http://localhost:3000 → menú **Dashboards** → **SRE - Node Metrics**
3. Vas a ver: uso de CPU, memoria, red y disco en tiempo real

## 🧪 Ejercicios para practicar

1. **Estresá el CPU** y mirá el dashboard:
   ```bash
   docker run --rm -it alpine sh -c "apk add stress-ng && stress-ng --cpu 2 --timeout 30s"
   ```

2. **Explorá PromQL** en Prometheus (http://localhost:9090/graph):
   - `node_cpu_seconds_total` — todas las métricas de CPU
   - `rate(node_network_receive_bytes_total[1m])` — tráfico de red entrante
   - `node_memory_MemAvailable_bytes` — memoria disponible

3. **Creá tu propio panel** en Grafana con alguna métrica nueva

## 🛑 Cómo apagarlo

```bash
docker compose down
```

Para borrar también los datos persistentes:

```bash
docker compose down -v
```

## 📂 Estructura

```
observabilidad-mini/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml          # Config de scraping
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/        # Conecta Grafana → Prometheus automáticamente
│   │   └── dashboards/         # Auto-carga de dashboards
│   └── dashboards/
│       └── node-metrics.json   # Dashboard pre-armado
└── README.md
```
