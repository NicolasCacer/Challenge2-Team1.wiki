## Configuración Experimental

Para la implementación del sistema se utilizó un microcontrolador ESP32 Devkit V1 conectado a los siguientes componentes:

- Sensor de movimiento e inclinación MPU6050
- Sensor de humedad de suelo HW-080  
- Sensor de lluvia MH-RD  
- Pantalla LCD 16x2 para visualización de estados y alertas  
- LEDs indicadores para alertas preventivas y de emergencia  
- Buzzer piezoeléctrico  

El código fue desarrollado en Arduino IDE, organizando la ejecución en tres tareas principales mediante FreeRTOS: sensorTask para la lectura periódica de sensores, processingTask para el cálculo de métricas, fusión de señales y evaluación de alertas, y webTask para servir el dashboard local con histórico de datos y exportación a CSV. Esta arquitectura multitarea permitió que la adquisición de datos críticos se realizara de manera continua, sin interferencias por la actualización de la interfaz web ni por la activación de alertas físicas.

Se utilizó un filtro complementario para la fusión de acelerómetro y giroscopio, mejorando la estimación de los ángulos de inclinación y reduciendo el drift. Las lecturas se almacenaron en buffers circulares, permitiendo calcular promedios y suavizar el ruido natural del MPU6050. La calibración inicial promedió múltiples muestras en reposo para compensar offsets de aceleración y rotación, aumentando la precisión de las mediciones.

Se definieron umbrales diferenciados para alertas preventivas y de emergencia considerando inclinación, movimiento, humedad y lluvia. La activación de las alertas se realizó de forma simultánea en la pantalla LCD, el buzzer y los LEDs, diferenciando claramente entre riesgo moderado y emergencia. El MPU6050 presenta un margen de error típico de ±0.05 g en acelerómetro y ±0.5°/s en giroscopio, por lo que los umbrales se establecieron con un rango de tolerancia mayor para minimizar falsas alarmas. Asimismo, el sensor de humedad puede generar fluctuaciones por ruido eléctrico o cambios de temperatura, mitigadas mediante promedios de lectura y temporización controlada.

---

## Resultados y Análisis

El sistema logró detectar de manera confiable condiciones anómalas de inclinación, vibración, humedad y lluvia, cumpliendo con los objetivos de alerta temprana.

Durante pruebas en reposo, el error angular se mantuvo dentro de ±2°, consistente con las especificaciones del MPU6050. Ante movimientos bruscos, el filtro complementario permitió una recuperación rápida (aproximadamente 150 ms), garantizando que las lecturas utilizadas por el algoritmo de fusión se mantuvieran estables y confiables.

El sensor de humedad mostró un rango operativo estable, con lecturas mapeadas entre 0 y 100%, aunque se observaron fluctuaciones de ±3–5% por ruido eléctrico y resolución del ADC del ESP32. Estas variaciones se mitigaron mediante buffers circulares y promedios móviles, reduciendo la incidencia de falsas alertas.

La lógica de fusión ponderada permitió que las alertas preventivas se activaran cuando se superaban condiciones moderadas de inclinación, movimiento o humedad intermedia, mientras que las alertas de emergencia solo se disparaban cuando múltiples sensores excedían los límites críticos de manera simultánea. Esto confirmó que la combinación de señales y el mecanismo de override para alertas de emergencia funcionaban correctamente, aumentando la robustez del sistema frente a variaciones aisladas.

Se identificaron algunas limitaciones: vibraciones externas prolongadas pudieron generar falsas alertas preventivas en algunas pruebas, y el sensor de humedad mostró sensibilidad a cambios bruscos de temperatura ambiental, afectando la precisión en aproximadamente un 5%. Sin embargo, la arquitectura multitarea y la lógica de fusión minimizaron significativamente los efectos de estas interferencias, evitando activaciones incorrectas de alertas de emergencia.

En conclusión, el prototipo demostró desempeño confiable y estable en diferentes escenarios de prueba. El sistema cumple con los objetivos de detección temprana de condiciones de riesgo, ofreciendo integración efectiva de sensores, procesamiento concurrente con FreeRTOS y un dashboard web local para monitoreo en tiempo real. Futuras mejoras podrían incluir la implementación de filtros de Kalman para una fusión de datos más precisa, blindaje eléctrico para sensores de humedad y optimización del consumo energético del ESP32 para prolongar la autonomía.
