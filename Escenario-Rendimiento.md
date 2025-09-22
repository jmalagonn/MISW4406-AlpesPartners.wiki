## Escenario de rendimiento — Tracking
<img alt="image" src="https://github.com/user-attachments/assets/d4279077-a863-49f2-aeb8-707c10c54a85" />


**Flujo:** Pulsar (comandos) - Worker de tracking - DB propia - API `/tracking/stats/daily`.

### Paso a paso para ejecutar el escenario de rendimiento en Tracking

1. **Levantar los servicios necesarios**  
   Asegúrate de tener Pulsar, la base de datos, el servicio de tracking y el worker de tracking corriendo:  
   ```bash
   docker compose up -d tracking_db pulsar tracking tracking_worker

2. **Verificar la salud del servicio de tracking**
   Comprueba que el servicio responde correctamente:
     ```bash
     curl -s http://localhost:8010/tracking/health

3. **Smoke test (opcional en local)**
Publica un par de mensajes de prueba y valida que la proyección se actualiza:
     ```bash
     docker compose exec pulsar bin/pulsar-client produce -m '{"type":"create_interaction","user_id":1111,"interaction":"like","timestamp":"2025-06 01T21:00:00Z"}' -n 2 -k test commands.tracking

4. Consultar la API de CQRS para verificar la interacción
     ```bash
     curl -s http://localhost:8010/tracking/interactions