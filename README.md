# Observabilidade com Docker Compose

Stack de monitoramento pronta para subir com um comando: Prometheus coleta métricas, Node Exporter expõe métricas do host Linux e o Grafana já sobe com o datasource provisionado.

## Uso
```bash
docker compose up -d
# Grafana: http://localhost:3000 (admin/admin)
# Prometheus: http://localhost:9090
```

## Tecnologias
Docker, Docker Compose, Prometheus, Grafana, Node Exporter, monitoramento e observabilidade.
