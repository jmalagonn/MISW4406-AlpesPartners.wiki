# Reporte de Pruebas de Escalado – AlpesPartners

## Resultados Pruebas de Rendimiento (Tracking)

| Prueba | Tasa Objetivo (TPM) | Pods Iniciales | Pods Finales | Throughput (req/min) | % Éxito (aprox) | Observaciones |
|--------|----------------------|----------------|--------------|-----------------|-----------------|---------------|
| **Prueba 1** | **100 TPM** | 2 | 2 | 336/min  | ~100% | Sistema estable, sin errores visibles. |
| **Prueba 2** | **200 TPM** | 2 | 3 | 264/min | ~100% | Primer escalado exitoso, respuesta dentro del tiempo esperado. |
| **Prueba 3** | **400 TPM** | 2 | 5 | 198/min | ~65% | Escalado consistente, pequeños retrasos en respuestas. |
| **Prueba 4** | **500 TPM** | 2 | 5 | 102/min | ~38% | Último escalado visible, sistema mantiene carga pero con ligera degradación. |

---

## Resumen de Resultados

- El sistema alcanzó un **máximo de 5 pods** con la configuración actual.  
- El **throughput sostenido** el sistema no logo estabilizar las transacciones por minuto.  
- El **autoscaling reaccionó**, pero de forma más lenta de lo esperado bajo cargas súbitas.  
- El porcentaje de éxito fue alto en escenarios pequeños, pero cayó conforme aumentaba la carga (de 100% → 85%).  

---

## Configuración HPA y Recursos

### HPA
| Parámetro | Valor |
|-----------|-------|
| **Mínimo de Pods** | 2 |
| **Máximo de Pods** | 10 |
| **Umbral CPU** | 70% |
| **Umbral Memoria** | 70% |
| **Política de Escalado** | 200% cada 15s |
| **Política de Reducción** | 50% cada 30s |

### Recursos por Pod
| Recurso | Request | Limit |
|---------|---------|-------|
| **CPU** | 250m | 500m |
| **Memoria** | 256Mi | 512Mi |

---

## Conclusiones

1. **El objetivo inicial de alcanzar 400 TPM no se cumplió.** El sistema solo logró sostener ~336 TPM antes de degradarse.  
2. Aunque el HPA reaccionó y escaló hasta 5 pods, la respuesta fue más lenta de lo esperado y nunca alcanzó el máximo de 10 pods configurados.  
3. El cuello de botella parece estar en la **capacidad de cada pod** y en la **latencia de escalado automático**, más que en la lógica de Pulsar.  
4. El porcentaje de éxito fue alto en escenarios bajos (100–200 TPM), pero se redujo considerablemente en pruebas con 400 y 500 TPM.  
5. Estos resultados muestran que la arquitectura actual es funcional en cargas moderadas, pero necesita optimización para acercarse al rendimiento esperado.  

---

## Oportunidades de Mejora

- **Recursos por pod:** aumentar CPU y memoria asignada para que cada instancia procese más eventos sin caer en saturación.  
- **Ajustes en el HPA:** hacer que el escalado sea más agresivo y con menor tiempo de reacción frente a picos.  
- **Optimización de Pulsar:** revisar distribución de mensajes y garantizar que los pods nuevos procesen eventos previos al escalado.  
- **Patrones de resiliencia:** aplicar mecanismos como *circuit breaker* o *retry controlado* para mantener estabilidad bajo alta demanda.  

En conjunto, estas mejoras permitirían que el sistema sea más consistente y tenga más posibilidades de acercarse a los **400–800 TPM** planteados en el objetivo.


---

## Evidencia

### Escenario 1 - 100 TPM
| Pods finales | Dashboard consumo | JMeter |
|--------------|-------------------|--------|
| <img alt="image" src="https://github.com/user-attachments/assets/48fe0f0c-f102-4b83-8fa7-232d1b515472" /> | <img alt="image" src="https://github.com/user-attachments/assets/b1831fbc-717f-4bf4-b02f-91327055d48e" /> | <img alt="image" src="https://github.com/user-attachments/assets/b07d4951-ec9c-4356-a2cb-856f483db519" /> |

### Escenario 2 - 200 TPM
| Pods finales | Dashboard consumo | JMeter |
|--------------|-------------------|--------|
| <img alt="image" src="https://github.com/user-attachments/assets/b711d506-5a1f-4ca8-977b-a59b206222e4" /> | <img alt="image" src="https://github.com/user-attachments/assets/cc811555-907a-48aa-8109-eee848a588e9" /> | <img alt="image" src="https://github.com/user-attachments/assets/54e786d1-29cd-483a-b18b-c88f601f3182" /> |

### Escenario 3 - 400 TPM
| Pods finales | Dashboard consumo | JMeter |
|--------------|-------------------|--------|
|<img alt="image" src="https://github.com/user-attachments/assets/928bee65-2196-4319-9934-0764218876e6" />| <img alt="image" src="https://github.com/user-attachments/assets/8d5cf949-86f4-4f64-a1c4-ec7cf7d3f063" /> | <img alt="image" src="https://github.com/user-attachments/assets/4343c489-d48f-445f-bbc4-5a3b8c3b6d48" /> |

### Escenario 4 - 500 TPM
| Pods finales | Dashboard consumo | JMeter |
|--------------|-------------------|--------|
| <img alt="image" src="https://github.com/user-attachments/assets/36bc2c36-936c-4e55-933a-615d06ffb2b9" /> | <img alt="image" src="https://github.com/user-attachments/assets/3f1eef2f-a043-4d57-8624-58482efa5eb0" /> | <img alt="image" src="https://github.com/user-attachments/assets/cf0e5a44-6aae-4739-8072-6685f1d9a83b" /> |