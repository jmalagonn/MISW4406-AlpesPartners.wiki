## Escenario de Disponibilidad (Mariana Díaz)

<img width="1382" height="825" alt="image" src="https://github.com/user-attachments/assets/1dacd120-f6ca-48bd-824a-b48a6c222bd8" />

## Ejecución de una interacción para probar la HA

Revisar la siguiente sección donde se referencia detalladamente como realizar una interacción al servicio 

[Paso a Paso Ejecución](https://github.com/jmalagonn/MISW4406-AlpesPartners/wiki/Escenario-Escalabilidad#paso-a-paso-para-ejecutar-el-escenario-de-cqrs-en-tracking-creaci%C3%B3n-de-interacci%C3%B3n)

## Decisiones Arquitecturales

### Kubernetes con Autoescalado Horizontal (HPA)

* Configurado con minReplicas: 2, maxReplicas: 10.
* Escalado basado en CPU > 70% y Memoria > 70%.
* Permite escalado automático y auto-healing, aunque introduce overhead de orquestación y se debe considerar el tiempo de warm-up de los pods.
* Riesgo: una configuración inadecuada puede causar escalado excesivo y desperdicio de recursos.


### Health Checks y Graceful Shutdown
* Configurados con un periodo de gracia de 30 segundos.
* Ante SIGTERM o SIGINT, los contenedores:
     1. Dejan de recibir nuevos mensajes.
     2. Procesan los mensajes actuales.
     3. Cierran la conexión con Pulsar.
     4. Terminan de forma segura, evitando pérdida de eventos.
     5. Garantizan resiliencia y reinicios seguros, aunque un mal ajuste podría generar overhead o falsos positivos en la detección de fallos.


### Workers resilientes con Pulsar KeyShared
* Configuración: consumer_type=pulsar.ConsumerType.KeyShared.
* Permite que múltiples workers procesen eventos en paralelo de forma balanceada, manteniendo entrega ordenada por clave.
* Asegura que no haya duplicación de eventos y que se mantenga continuidad durante fallos o escalados.
* Riesgo: una mala configuración puede derivar en pérdida o duplicación de mensajes.


## Justificación

Estas decisiones garantizan que el servicio de tracking pueda mantener una disponibilidad mayor a 99.99% en escenarios de alta demanda.

* El HPA permite absorber picos de tráfico con escalado automático.
* Los health checks y graceful shutdown aseguran resiliencia y reinicios sin interrupciones.
* La configuración de los workers con KeyShared mantiene continuidad en el consumo de eventos sin pérdidas durante fallos o escalados.
