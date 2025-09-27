# Monitor IoT de Taludes – Wiki

Bienvenido a la documentación del **Proyecto Monitor IoT de Taludes**, desarrollado en el marco del **Challenge IoT 2025-2** de la Universidad de La Sabana. Este proyecto responde a la necesidad crítica de monitoreo temprano de deslizamientos de tierra en la región **Sabana Centro-Cundinamarca**, específicamente en zonas de alto riesgo como Tabio, Cajicá y La Alquería, donde fuertes precipitaciones han generado múltiples deslizamientos con impacto directo en viviendas y vías locales:contentReference[oaicite:0]{index=0}.

El sistema propuesto combina **sensado en tiempo real**, **lógica de fusión de múltiples variables** y **alertas inmediatas** para proteger a las comunidades y permitir la intervención temprana de las autoridades locales. Entre sus características principales se incluyen:

- **Sensado ambiental y estructural**: medición de inclinación del talud, vibraciones (MPU6050), humedad del suelo y precipitación de lluvia.
- **Lógica de fusión ponderada**: combina al menos tres señales independientes para generar alertas válidas y diferenciadas (preventiva o de emergencia).
- **Alarmas locales**: LEDs, buzzer y pantalla LCD para notificación inmediata “in situ”.
- **Dashboard web local**: servidor embebido en el ESP32 con autenticación, visualización de estado en tiempo real, histórico de mediciones y exportación a CSV, accesible solo desde la WLAN de la Alcaldía.
- **Arquitectura multitarea con FreeRTOS**: tres tareas dedicadas a sensado, procesamiento de datos y servicio web, asegurando precisión y eficiencia en la adquisición y procesamiento de señales críticas.
- **Protección de variables compartidas**: uso de mutex para evitar conflictos de acceso en tareas concurrentes del ESP32.

Esta wiki describe en detalle la **motivación**, la **arquitectura del sistema**, el **desarrollo del prototipo**, la **configuración experimental**, los **resultados obtenidos**, y provee **código fuente documentado** junto con los diagramas de hardware y software. El objetivo es ofrecer una guía completa para la implementación, validación y escalamiento de sistemas IoT de monitoreo de taludes en entornos de alto riesgo.



# Referencias

> [1] Normas y estándares de cableado estructurado.

> [2] IEEE Std 1100, "Recommended Practice for Powering and Grounding Electronic Equipment," IEEE, 2005.  

> [3] L. Bohórquez, S. Martínez, and H. A. Gallego, "Diseño y construcción de un prototipo autónomo para la práctica experimental de laboratorios de física," *Scientia et Technica*, vol. 17, no. 52, pp. 155–164, 2012.  

> [4] IPC-2221, "Generic Standard on Printed Board Design," IPC, 2012.  

> [5] J. A. Lozano Ruiz, *Lineamientos de documentación de código para proyectos de software*, Universidad Distrital, 2022.  

> [6] D. Narváez-Narváez, "Deuda de la documentación en el desarrollo ágil de software," SciELO, 2023.  

> [7] ISO/IEC/IEEE 24765:2017, *Systems and software engineering — Vocabulary*, ISO/IEC/IEEE, 2017.  

> [8] IEEE 829, "Standard for Software Test Documentation," IEEE, 2008.  

> [9] G. Galeano, *Programación de sistemas embebidos en C*.  

> [10] B. A. Torres, "Deslizamientos en taludes inducidos por altas precipitaciones en vías intermunicipales en Colombia," 2012. [Online]. Available: Recuperado de 198441822.  

> [11] T. P. Gosteva and M. A. G. Moreno, "Análisis de variables físicas relacionadas con taludes de tierra," *Desarrollo e Innovación en Ingeniería*, no. 109, 2021.  

> [12] E. Serna, *Desarrollo e innovación en ingeniería*, Antioquia: Instituto Antioqueño de Investigación, 2021.  

