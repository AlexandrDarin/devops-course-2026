# DevOps monitoring

Run on the dedicated Linux VM: docker compose config -q; docker compose up -d. All monitoring listeners bind to 127.0.0.1. Reach Grafana and Prometheus with SSH local forwarding. Set a new Grafana administrator password at first login; it must not be committed. Import dashboard.json if required. docker compose down retains named volumes.
