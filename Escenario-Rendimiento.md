## Escenario de rendimiento — Tracking
<img width="1737" height="1058" alt="image" src="https://github.com/user-attachments/assets/3239ae13-09c6-4811-8f57-45c6657cf1f6" />

**Flujo:** Pulsar (comandos) - Worker de tracking - DB propia - API `/tracking/stats/daily`.

### Paso a paso para ejecutar el escenario de rendimiento en Tracking

1. **Levantar los servicios necesarios**  
   Asegúrate de tener Pulsar, la base de datos, el servicio de tracking y el worker de tracking corriendo:  
   ```bash
   docker compose up -d tracking_db pulsar tracking tracking_worker```

2. **Verificar la salud del servicio de tracking**
   Comprueba que el servicio responde correctamente:
     ```bash
     curl -s http://34.8.61.71/api/v1/tracking/health```

3. **Smoke test (opcional en local)**
Publica un par de mensajes de prueba y valida que la proyección se actualiza:

```bash
# publicar 2 mensajes de prueba
docker compose exec pulsar bin/pulsar-client produce -m '{"demo":true}' -n 2 -k test commands.tracking

# vista materializada (esperado: incremento de count en el día actual)
curl -s http://34.8.61.71/api/v1/tracking/stats/daily
```

3. **Prueba de capacidad (≥80k/min)**
Configura paralelismo y ejecuta carga sostenida:
```bash
# (una sola vez) retención infinita
docker compose exec pulsar bin/pulsar-admin namespaces set-retention public/default --size -1 --time -1

# crear tópico particionado (si ya existe, ignorar)
docker compose exec pulsar bin/pulsar-admin topics create-partitioned-topic commands.tracking --partitions 8 || true

# escalar consumidores en paralelo
docker compose up -d --scale tracking_worker=6

# enviar 90k mensajes/min (~1500 msg/s por 60s)
docker compose exec pulsar bin/pulsar-perf produce \
  -r 1500 -time 60 \
  persistent://public/default/commands.tracking
```

4. **Validación final**
Consulta la proyección para confirmar que el contador refleja la carga procesada:
```bash
curl -s http://34.8.61.71/api/v1/tracking/stats/daily
```