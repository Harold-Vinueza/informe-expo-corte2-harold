# Informe de las Exposiciones — II Corte
## Aplicaciones Distribuidas (ISR-701)

**Estudiante:** Vinueza Sánchez Harold Nicolás
**Docente:** Ing. Gleiston Cicerón Guerrero Ulloa
**Fecha:** 28 de julio de 2026

---

## Equipo ACC — Sistema de Soporte Técnico ISP

El equipo presentó el avance de un sistema de gestión de tickets de soporte técnico para un proveedor de Internet, apoyado en CockroachDB, Kafka y un pipeline de procesamiento con Spark. La exposición estuvo bien repartida entre los cuatro integrantes y mantuvo un hilo conductor claro de principio a fin.

**Cristhian Pacheco (50% del tiempo expuesto).** Fue quien más tiempo ocupó y se notó: llevó el peso de la exposición al desarrollar el planteamiento del problema, sustentar las decisiones técnicas más fuertes del proyecto (la fragmentación por fecha de apertura y la ubicación del sistema dentro del esquema CAP/PACELC) y cerrar con los resultados del pipeline de Spark sobre seiscientas mil incidencias. Su forma de hablar fue clara y se entendía sin esfuerzo, con una coherencia notable entre lo que mostraba en pantalla y lo que explicaba. Amplió bastante más allá de lo escrito en las diapositivas, sobre todo al justificar por qué se descartó la fragmentación por zona. Sí abordó directamente la implementación, mostrando código SQL real y resultados medidos, no solo teoría.

**Carlos Carpio (25% del tiempo expuesto).** Abrió la presentación con el objetivo y la hoja de ruta, y más adelante retomó el micrófono para mostrar la evidencia del repositorio y conducir la demo en vivo del flujo de creación de tickets. Se expresó con soltura y su participación fue coherente con el rol de "cara visible" del equipo. Amplió el contenido especialmente en la demo, donde no se limitó a leer la diapositiva sino que fue explicando cada paso del curl mientras ocurría. Su aporte estuvo centrado en la implementación funcionando, que es justamente lo más valioso de una demo en vivo.

**Robinson Cando (20% del tiempo expuesto).** Se encargó de comparar lo planificado contra lo realmente construido, presentar las métricas de Prometheus como evidencia y cerrar con los riesgos y el plan hacia la siguiente entrega. Su exposición fue clara aunque algo más técnica y menos narrativa que la de sus compañeros, lo cual no le resta coherencia. Sí amplió el contenido al explicar el significado de las métricas más allá de lo que aparecía en la captura de pantalla, y su parte también tocó la implementación real del sistema al mostrar el comando de verificación ejecutado.

**Jeremy Álvarez (5% del tiempo expuesto).** Su participación fue la más breve del equipo: presentó la arquitectura de contenedores en notación C4 y cerró con las conclusiones del grupo. A pesar del poco tiempo, lo que dijo fue claro y coherente con el resto de la exposición. No amplió demasiado el contenido de las diapositivas, quedándose bastante apegado a lo escrito, y su parte fue más conceptual que de implementación directa.

---

## Equipo SGA — Sistema de Gestión Académica (Escuela "Provincias Unidas")

Este equipo mostró un sistema de gestión escolar dividido en cuatro microservicios comunicados por gRPC y REST, con autenticación JWT compartida entre todos los módulos.

**Bedón — Microservicio Docente + App Móvil (40% del tiempo expuesto).** Fue quien más tiempo tomó, cubriendo tanto el módulo docente como el estado de la app Android, que según explicó todavía no arranca su desarrollo. Se expresó con claridad y mantuvo la coherencia al reconocer abiertamente qué partes ya funcionan y cuáles siguen pendientes, lo cual habla bien de la honestidad de la exposición. Amplió el contenido al detallar la fórmula de cálculo del promedio trimestral, algo que no estaba desarrollado a fondo en la diapositiva. Sí tocó la implementación, mostrando el archivo .proto y explicando cómo funciona el contrato compartido entre Java y Python.

**Castro López, Pedro Leonardo — SGA Principal (30% del tiempo expuesto).** Presentó la arquitectura general y la decisión de usar gRPC junto con JWT firmado por el módulo principal. Habló con seguridad y su exposición fue coherente con su rol de responsable de la arquitectura general del sistema. Amplió el contenido al justificar por qué se optó por un HMAC-SHA256 en lugar de otro esquema de firma. Su parte estuvo centrada en decisiones de diseño más que en mostrar código corriendo, aunque sí hizo referencia a la implementación del backend en Java.

**Luna, Ernesto — Microservicio Secretaría (20% del tiempo expuesto).** Expuso el estado del módulo de secretaría, señalando que el backend y la importación de más de seiscientos estudiantes desde Excel ya están operativos, pero que los reportes en PDF y varias pantallas siguen pendientes. Su exposición fue clara y ordenada, aunque se mantuvo bastante apegada al contenido de la diapositiva sin ampliar mucho más allá de lo escrito. Sí abordó la implementación al mencionar la importación real de datos ya probada.

**Emanuel Pino, Juliana Romina — Microservicio Soporte Técnico (10% del tiempo expuesto).** Fue la participación más corta del equipo, enfocada en el módulo de soporte técnico, donde explicó que el CRUD de tickets y el frontend base ya están listos, pero la bitácora y las notificaciones aún no. A pesar de lo breve, se entendió con claridad lo que estaba terminado y lo que faltaba. No amplió mucho el contenido de la diapositiva, y su exposición fue más un reporte de estado que un desarrollo técnico profundo, aunque sí mencionó la implementación del CRUD ya funcional.

---

## Equipo TiendaTech — Defensa del avance E3

El equipo presentó una tienda de componentes tecnológicos construida sobre seis microservicios backend y un frontend, todos desplegados con Docker Compose y compartiendo una única base PostgreSQL.

**Jhinson Aucatoma — Arquitectura (30% del tiempo expuesto).** Abrió la exposición con el objetivo, desarrolló el problema y el alcance del sistema, y presentó la arquitectura vigente junto con el avance real frente a lo planificado. Habló con claridad y mantuvo una coherencia sólida entre las cuatro diapositivas que le correspondieron, construyendo bien el contexto para el resto del equipo. Amplió el contenido al explicar por qué los módulos deben poder fallar de forma aislada, una idea que en la diapositiva aparecía solo como una línea. Su parte fue más conceptual y de contexto que de implementación directa.

**José Lozano — Documentación (30% del tiempo expuesto).** Presentó las decisiones técnicas del equipo, la evidencia de implementación en el repositorio, los servicios ya desplegados y la medición de los ochenta y cuatro endpoints declarados. Se expresó con soltura y su exposición fue coherente, mostrando capturas reales del despliegue con los siete contenedores corriendo. Amplió el contenido al comentar por qué se decidió reutilizar el sistema monolítico existente en lugar de reescribirlo desde cero. Sí abordó la implementación de forma concreta, con evidencia visual del despliegue funcionando.

**Jeremy Gaibor — Desarrollo (20% del tiempo expuesto).** Se encargó de mostrar el fragmento de código donde la venta confirma la factura antes de descontar el inventario, además de conducir la demo en vivo y explicar el plan de contingencia por si esta fallaba. Habló con claridad técnica y su exposición fue coherente con su rol de desarrollador. Amplió el contenido al explicar la validación que ocurre antes del cambio de estado en el código, algo que no se leía directamente en la diapositiva. Fue quien más directamente abordó la implementación del equipo, mostrando código real y una demo funcional.

**Andy Sanchez — Calidad (20% del tiempo expuesto).** Cerró la parte técnica presentando qué quedó validado y qué no tras la demo, los riesgos que el equipo debe atacar en la siguiente entrega y las conclusiones generales. Su exposición fue clara y ordenada, con una separación honesta entre lo comprobado y lo pendiente. Amplió el contenido al matizar que la integración quedó validada pero la resiliencia del sistema todavía no, una distinción que enriqueció lo que decía la diapositiva. Su parte fue más de análisis crítico que de implementación en sí, aunque se apoyó en evidencia real del sistema desplegado.

---

## Resumen general

Los tres equipos mostraron avances funcionales verificables, no solo teoría de arquitectura. En general, las diapositivas se acercaron bastante a los lineamientos de la guía: se presentó arquitectura, decisiones justificadas, evidencia y demo en vivo, aunque el nivel de profundidad varió según el integrante y el tiempo que cada uno tomó. Las exposiciones más sólidas fueron aquellas donde quien hablaba se apoyaba en evidencia concreta del repositorio (métricas, capturas de despliegue, código) en lugar de quedarse solo en lo escrito en la diapositiva.
