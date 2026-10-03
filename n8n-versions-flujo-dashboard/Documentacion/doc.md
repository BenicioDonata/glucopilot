https://dashboard.glucopilot.net/
user => manuelcontrera@gmail.com
pass => Benicio@2012

url webhook => https://dashboard.glucopilot.net/webhook/analytics-event

host.docker.internal:5435

docker network connect glucopilot_shared glucopilot_db
docker network connect glucopilot_shared glucopilot
docker network connect glucopilot_shared glucopilot-grafana
docker network connect glucopilot_shared glucopilot_dashboard

Querys Grafana Test
----------------------

glucopilot
glucopilot
PostgreSQL 16.14 (Debian 16.14-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
