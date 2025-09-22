## Escenario de rendimiento — Tracking
<img alt="image" src="https://github.com/user-attachments/assets/82a38f9c-4758-4bd2-ade0-699e4f24e38d" />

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

### Modelo de Datos

En este escenario de rendimiento implementamos un modelo **basado en Event Sourcing** en la capa de datos.  
Esto significa que, en lugar de almacenar únicamente el estado actual de las entidades, se registra cada interacción como un **evento inmutable** en un log de eventos.  

Por ejemplo, en el servicio de **tracking**, cada transacción o interacción del usuario (clic, view, compra, scroll, etc.) se guarda como un evento independiente.  
Posteriormente, estos eventos pueden ser consultados o proyectados para reconstruir estadísticas agregadas (ej: transacciones procesadas por minuto, throughput diario).  

Este enfoque permite:  
- Auditar fácilmente todas las acciones ejecutadas.  
- Garantizar resiliencia y consistencia ante picos de carga.  
- Facilitar la integración con otros sistemas mediante la publicación de eventos.  

---

### Tipos de Eventos Utilizados

#### **Eventos de Rendimiento (`TrackingEvent`)**
El servicio de tracking utiliza eventos de carga de estado, justificados por:

- **Simplicidad del dominio**: las transacciones son atómicas y no requieren transiciones complejas.  
- **Auditabilidad completa**: trazabilidad de cada interacción registrada.  
- **Performance**: optimizados para escritura masiva bajo cargas de hasta cientos de TPM.  
- **Autocontenidos**: cada evento incluye toda la información necesaria (usuario, campaña, timestamp, metadata).  

---

### Evolución del Esquema

- **Compatibilidad hacia atrás (Backward Compatibility)**: los nuevos campos se añaden como opcionales.  
- **Versionado controlado**: se versiona el esquema para cambios futuros sin afectar la trazabilidad.  
- **Migración gradual**: soporta coexistencia de versiones anteriores durante despliegues o pruebas de escalado.  

---

### Beneficios de la Implementación

1. **Simplicidad** → Modelo claro y eventos autocontenidos.  
2. **Auditabilidad** → Cada transacción queda registrada y puede validarse en cualquier momento.  
3. **Escalabilidad** → Proyecciones optimizadas permiten responder rápido incluso bajo carga.  
4. **Mantenibilidad** → Esquemas definidos y versionados facilitan cambios sin riesgos.  
5. **Flexibilidad** → Evolución del dominio de tracking sin impactar la base de eventos existente.  
