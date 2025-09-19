# Reporte de Pruebas de Escalado - AlpesPartners

## Tabla Comparativa de Pruebas de Escalado

| Prueba | Eventos Enviados | Tasa (events/sec) | Duración | Pods Iniciales | Pods Finales | Escalado Máximo | Interacciones Procesadas | % Eventos Recibidos | CPU Promedio | Memoria Promedio |
|--------|------------------|-------------------|----------|----------------|--------------|-----------------|---------------------------|---------------------|--------------|------------------|
| **Prueba 1** | **20** | **1.0** | **~20 seg** | **1** | **10** | **10 pods** | **10** | **50.0%** | **1%** | **75%** |
| **Prueba 2** | **40** | **2.0** | **~20 seg** | **10** | **10** | **10 pods** | **21** | **27.5%** | **3%** | **74%** |
| **Prueba 3** | **60** | **3.0** | **~20 seg** | **10** | **10** | **10 pods** | **43** | **36.7%** | **3%** | **75%** |
| **Prueba 4** | **80** | **4.0** | **~20 seg** | **10** | **10** | **10 pods** | **73** | **37.5%** | **2%** | **75%** |
| **Prueba 5** | **100** | **5.0** | **~20 seg** | **10** | **10** | **10 pods** | **112** | **39.0%** | **1%** | **75%** |

## Resumen de Resultados

### 📊 **Datos Clave Obtenidos:**
- **Total de eventos enviados**: 300 (20+40+60+80+100)
- **Total de interacciones procesadas**: 112
- **Tasa de éxito promedio**: ~37% (112/300)
- **Escalado máximo**: 10 pods (límite configurado)
- **CPU promedio**: 1-3% (muy eficiente)
- **Memoria promedio**: 75% (factor limitante)
- **Porcentaje de eventos recibidos**: 50.0% → 27.5% → 39.0% (caída inicial, luego estabilización baja)


### **Análisis del Escalado:**
- **Umbral de activación**: Muy sensible (20 eventos activan escalado completo)
- **Factor limitante**: Memoria (75% vs 60% umbral)
- **Estabilidad**: Sistema mantiene escala sin problemas


## Configuración del HPA

| Parámetro | Valor |
|-----------|-------|
| **Mínimo de Pods** | 1 |
| **Máximo de Pods** | 10 |
| **Umbral CPU** | 50% |
| **Umbral Memoria** | 60% |
| **Política de Escalado** | Agresiva (200% cada 15s) |
| **Política de Reducción** | Moderada (50% cada 30s) |

## Configuración de Recursos

| Recurso | Request | Limit |
|---------|---------|-------|
| **CPU** | 50m | 100m |
| **Memoria** | 64Mi | 128Mi |


## Conclusiones

1. La hipótesis del experimento no se cumple dado que aplicando los patrones planteados inicialmente (Auto escalado, CQRS, Event sourcing) no se garantiza que el sistema sea capaz de capturar el 99,9% de los eventos bajo alta demanda. Se necesitan aplicar otros patrones y/o tácticas que, si lo garanticen, algunos de ellos pueden ser: 
- Punto de control o Checkpointing: Configurar los consumidores para que no solo tomen los mensajes nuevos desde su creación sino incluso los que no han sido procesados. Actualmente la aplicación cuando escala pierde mensajes porque los pods nuevos no toman los mensajes que llegaron antes de su creación. 
- Circuit Breaker: Agregar un componente que bloquee nuevas solicitudes cuando el sistema no este respondiendo correctamente. 
- Outbox Pattern: Almacenar los eventos en una tabla y un publicador toma los registros y publica en un event bus, de esta manera no hay perdida de eventos y se mantiene almacenado el estado de los servicios.

2. El escalado de nuevas instancias funciona correctamente, la configuración del despliegue hizo que fuera muy sensible.

3. CQRS con una base de datos hibrida (2 schemas en una mismo BD) puede escalar verticalmente y pueden hacerse configuraciones para que su respuesta este optimizada para escritura o lectura, sin embargo, tener dos bases de datos da más flexibilidad para escalar y puede garantizar disponibilidad.

4. Event sourcing funcionó correctamente en la sincronización de la tabla de lectura y escritura, es agnóstico a si están separadas en esquemas o bases de datos su funcionamiento debe ser el mismo. La información se mantuvo consistente para todos los eventos recibidos.


### Evidencia
<img width="438" height="207" alt="image" src="https://github.com/user-attachments/assets/ba6e98d2-579c-42e8-bcce-b30d7dd97b70" />
<img width="880" height="407" alt="image" src="https://github.com/user-attachments/assets/361777ec-22f5-4322-b9c6-c163876d340b" />
<img width="547" height="747" alt="image" src="https://github.com/user-attachments/assets/dff38f2e-7b82-4300-9e2d-5fbe9cf3cb02" />
<img width="623" height="64" alt="image" src="https://github.com/user-attachments/assets/ec40c56e-07db-4fee-866e-2614678b0037" />

