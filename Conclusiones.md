# Aprendizajes y Reflexiones

El desarrollo del proyecto permitió comprender de manera práctica la complejidad de diseñar sistemas IoT para **monitoreo y alerta temprana de taludes**. Se evidenció que contar con sensores no garantiza información confiable: la **integración de dispositivos, sincronización de lecturas y gestión de datos en tiempo real** son factores críticos para generar alertas precisas y oportunas. Cada sensor posee limitaciones inherentes —ruido, drift, rango operativo— que requieren mitigación mediante fusión y filtrado de datos.

Un aprendizaje central fue la **aplicación de FreeRTOS** en el ESP32 para implementar multitarea. Se definieron tres tareas principales:

* `sensorTask`: adquisición periódica de MPU6050, humedad y lluvia.
* `processingTask`: cálculo de métricas, fusión de señales y evaluación de alertas.
* `webTask`: servidor web embebido para dashboard local con histórico y exportación CSV.

Esta arquitectura permitió que la lectura de sensores ocurriera de forma **continua y precisa**, sin verse afectada por la actualización de la interfaz web ni por la activación de alertas físicas. La correcta asignación de prioridades y distribución en cores distintos garantizó **fluidez y concurrencia segura**, evitando bloqueos y pérdida de datos críticos.

El uso de **mutex para proteger variables compartidas** como ángulos, humedad, lluvia y puntaje de fusión fue clave para prevenir condiciones de carrera y asegurar consistencia en las lecturas concurrentes.

La implementación de **buffers circulares y un filtro complementario** para el MPU6050 permitió suavizar el ruido y compensar drift, mejorando la estabilidad de los ángulos de inclinación y la confiabilidad de la información. La experiencia demostró que la fusión ponderada de sensores —movimiento, inclinación, humedad y lluvia— es más robusta que depender de lecturas individuales, y que un mecanismo de **override** mejora la seguridad activando alertas críticas cuando múltiples sensores exceden límites simultáneamente.

El **dashboard web local** facilitó la visualización inmediata de datos en tiempo real y acceso al histórico, sin comprometer la prioridad de lectura de sensores ni la activación de alertas físicas. Esto reforzó la comprensión de cómo gestionar múltiples flujos de información en un sistema IoT crítico.

Otros aprendizajes incluyeron la **importancia de la calibración inicial** de sensores y la definición de umbrales diferenciados para alertas preventivas y de emergencia. La programación de temporizaciones con `millis()` permitió controlar LEDs y buzzer sin afectar la precisión de las tareas críticas.

Finalmente, la integración de **hardware, software y conectividad** demostró que un sistema IoT confiable depende de la correcta coordinación de todos sus componentes. La experiencia confirmó que, con calibración, lógica de fusión, multitarea y notificación web local, es posible construir un sistema de monitoreo **robusto, escalable y confiable**, capaz de servir como herramienta de prevención y protección en situaciones críticas.