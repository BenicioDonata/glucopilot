hostname LOCAL: grafana-local.glucopilot.net 
hostname PROD: grafana.glucopilot.net 

    service: http://localhost:3000

    user => admin
    pass => Benicio@2012


    ----
    ingress:
  - hostname: n8n.glucopilot.net
    service: http://localhost:5680
  - hostname: claude.glucopilot.net
    service: http://localhost:5689
  - hostname: automation.glucopilot.net
    service: http://localhost:5690 
  - hostname: autworkbot.glucopilot.net
    service: http://localhost:5693 
  - hostname: jobemailtelegram.glucopilot.net
    service: http://localhost:5694 
  - hostname: kiroteams.glucopilot.net
    service: http://localhost:5695
  - hostname: dashboard.glucopilot.net
    service: http://localhost:5696
 - hostname: grafana.glucopilot.net
    service: http://localhost:3000
  - service: http_status:404