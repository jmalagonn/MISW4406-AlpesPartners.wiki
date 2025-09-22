# Reporte de Pruebas de Disponibilidad - AlpesPartners

## Resultados Pruebas de Carga

| Prueba | Eventos Enviados | Ramp-up (s) | % Error (JMeter) | Throughput (req/s) | Pods Iniciales | Pods finales | Escalado Máximo | 
|--------|------------------|-------------------|----------|----------------|--------------|-----------------|---------------|
| **Prueba 1** | **10** | **10** | **0** | **1.1** | **2** | **4** | **4** | 
| **Prueba 2** | **50** | **20** | **0** | **2.5** | **2** | **6** | **6** |
| **Prueba 3** | **100** | **20** | **10** | **3.5** | **2** | **10** | **10** |
| **Prueba 4** | **1000** | **20** | **90** | **20.0** | **2** | **10** | **10** |

## Resultados clave:

* Escalado dinámico: el HPA reaccionó en todas las pruebas, escalando desde los 2 pods iniciales hasta el máximo (10).
* Disponibilidad alta en cargas bajas: con 10 y 50 eventos no hubo errores y el throughput fue estable.
* Degradación con cargas medias: a 100 eventos apareció un 10% de errores, pese al escalado completo.
* Colapso con carga máxima: a 1000 eventos el error subió al 90%, mostrando que el sistema no pudo sostener la demanda aunque escalara a 10 pods.


## **Análisis de la implementación:**

### Escalado del HPA

* El escalado fue rápido y efectivo: en todas las pruebas el sistema alcanzó el máximo de pods (10).
* Sin embargo, el escalado no fue suficiente para garantizar disponibilidad a 100 y 1000 eventos, es decir que hay un límite en recursos o diseño de la aplicación

### Throughput
* Escala con la carga: 1.1 → 2.5 → 3.5 → 20 req/s.
* Pero en la prueba de 1000 eventos el throughput aunque es mayor, está acompañado de un 90% de errores, lo que significa que solo una fracción mínima fue realmente exitosa.


## Configuración del HPA

| Parámetro | Valor |
|-----------|-------|
| **Mínimo de Pods** | 2 |
| **Máximo de Pods** | 10 |
| **Umbral CPU** | 70% |
| **Umbral Memoria** | 70% |
| **Política de Escalado** | (100% cada 30s) |
| **Política de Reducción** | (30% cada 60s) |

## Configuración de Workers

| Componente | Configuración |
|---------|---------|
| **Tipo de consumo Pulsar** | KeyShared |
| **Resiliencia** | Balanceo por clave, evitando duplicados y pérdida de mensajes |
| **Graceful Shutdown** | SIGTERM/SIGINT → no acepta nuevos mensajes → procesa pendientes → cierra conexión con Pulsar → termina de forma segura |


## Conclusiones

* El HPA cumple su función: escala hasta el máximo configurado (10 pods).
* La disponibilidad es aceptable hasta 50 eventos concurrentes, pero empieza a degradarse desde 100.
* A cargas masivas (1000), el sistema no garantiza resiliencia ni alta disponibilidad, puede ser que exista un cuello de botella interno que no depende solo de escalar pods.
* La memoria sigue siendo un posible limitante (en pruebas previas se vio que los pods operaban cerca del 75% de uso de memoria).

## Oportunidades de Mejora

### Optimización del backend

* Revisar queries, consumo de CPU/memoria y manejo de concurrencia.
* Identificar si existe bloqueos internos donde los workers no están escalando como se esperaría

### Patrones a considerar

* Pub/Sub o cola de entrada: Desacoplar recepción de eventos del procesamiento, asi no se pierden interacciones bajo carga alta.
* Circuit Breaker: evitar que nuevas solicitudes lleguen cuando el sistema está al borde del fallo.

### Ajuste del HPA y recursos

* Revisar los límites de CPU/memoria de los pods, quizás se necesita aumentar requests y limits.
* Probar con un maxReplicas mayor a 10 para ver si se sostiene mejor con más capacidad. (Esto se limitó a 10 por los creditos que teníamos disponibles para la implementación)

### Monitoreo adicional

* Incorporar métricas de latencia, consumo de memoria detallado y errores por pod.
* Medir cuántos eventos realmente llegan a persistirse en la BD (no solo throughput en JMeter).


## Evidencia

### Escenario 1

| Pods finales | Dashboard consumo | JMeter | 
|----|---|---|
|<img width="468" height="102" alt="image" src="https://github.com/user-attachments/assets/23c13be6-a522-40e7-961a-5c14f8c07446" /> | <img width="468" height="162" alt="image" src="https://github.com/user-attachments/assets/aae845d3-963a-4cca-9048-1dd8c33f7579" /> | <img width="468" height="114" alt="image" src="https://github.com/user-attachments/assets/5e48887e-fb4c-4fba-8528-88cac6a1cef9" /> |

### Escenario 2

| Pods finales | Dashboard consumo | JMeter | 
|----|---|---|
| <img width="468" height="138" alt="image" src="https://github.com/user-attachments/assets/5293a49d-3a25-4d18-853e-d3aa48a3eff1" /> | <img width="468" height="167" alt="image" src="https://github.com/user-attachments/assets/0059b1f4-b970-4cd5-b101-f0ca9ef13431" /> | <img width="468" height="116" alt="image" src="https://github.com/user-attachments/assets/fb8a1046-59a1-4ddd-887d-24b4a7c3e619" /> |

### Escenario 3

| Pods finales | Dashboard consumo | JMeter | 
|----|---|---|
| <img width="468" height="177" alt="image" src="https://github.com/user-attachments/assets/ae34a8e9-2cbf-47cd-987c-03d7dfc33ef4" /> | <img width="468" height="170" alt="image" src="https://github.com/user-attachments/assets/dc553a09-9583-47a3-a8ed-c6cc572022bc" />| <img width="468" height="108" alt="image" src="https://github.com/user-attachments/assets/f1e0b0f9-38a6-466a-a806-5ee840172f51" /> |

### Escenario 4

| Pods finales | Dashboard consumo | JMeter | 
|----|---|---|
| <img width="468" height="195" alt="image" src="https://github.com/user-attachments/assets/beb923e3-9e97-4224-a7f0-560b95d8886d" /> | <img width="468" height="163" alt="image" src="https://github.com/user-attachments/assets/cbad35de-7e89-40a9-9b0a-9ab818086a1d" /> | <img width="468" height="102" alt="image" src="https://github.com/user-attachments/assets/11b8d6ca-7fc3-4344-b15a-2c83c86882e9" /> |

