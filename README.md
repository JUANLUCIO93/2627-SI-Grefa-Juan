# Guía de Prácticas de Seguridad Informática

Proyecto para la asignatura **Seguridad Informática** de la Universidad Estatal Amazónica (UEA), código UEA-L-UFPTI-015. Este README resume y organiza la Guía de Prácticas #01: diseño, análisis y evaluación de un esquema integral de seguridad para sistemas web, bases de datos y redes LAN e inalámbricas.

La guía original está disponible en [guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf](<guia/guia_practica_UEA-L-UFPTI-015_1_Seguridad Informática.pdf>).

## Estado del proyecto

- **Organización de trabajo:** pendiente. Aún no se ha definido si será real o ficticia; tampoco se ha seleccionado su sector.
- **Ejecución de actividades:** no iniciada. Este README contiene únicamente el análisis de la guía y una hoja de ruta; no documenta pruebas, simulaciones ni hallazgos realizados.
- **Modalidad indicada por la guía:** práctica experimental de escritorio, con una duración total de referencia de 32 horas.
- **Equipo permitido:** trabajo individual o grupal, con un máximo de tres integrantes.
- **Entrega indicada:** las actividades se desarrollan durante las semanas 1 a 15; el informe y el video se presentan al finalizar la semana 16.

## Propósito y alcance

La práctica integra seguridad informática general, seguridad web, protección de bases de datos y seguridad de redes LAN e inalámbricas. El trabajo final debe partir de un entorno organizacional definido, identificar sus activos y riesgos, proponer controles proporcionados y justificar cómo estos protegen la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios.

El alcance es académico y controlado. Cualquier revisión técnica, captura o prueba deberá limitarse a sistemas propios, simuladores, laboratorios de práctica o sistemas con autorización expresa. No se deben escanear, intervenir ni probar sistemas reales sin autorización.

## Análisis de las actividades

| Etapa | Trabajo solicitado | Productos esperados |
|---|---|---|
| 1. Entorno y activos | Elegir una organización realista; describir su actividad, usuarios, áreas, servicios, sistemas, conectividad y necesidades de protección. Inventariar y clasificar equipos, servidores, datos, aplicaciones, autenticación, redes, móviles y servicios en la nube según confidencialidad, integridad y disponibilidad. | Perfil del escenario, inventario y clasificación de activos, diagrama general con usuarios, áreas, LAN, Wi-Fi, servicios, Internet y controles. |
| 2. Fundamentos y controles | Aplicar confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad al escenario. Relacionarlo con ISO/IEC 27001, ISO/IEC 27002, el Marco de Ciberseguridad NIST y políticas internas. Identificar controles físicos y lógicos. | Explicación contextual, tabla activo-amenaza-vulnerabilidad-impacto-control y justificación de los marcos seleccionados. |
| 3. Riesgos | Identificar amenazas internas y externas y perfiles de posibles atacantes. Valorar probabilidad e impacto, asignar un nivel de riesgo y priorizar el tratamiento preventivo, correctivo o de monitoreo. | Matriz con activo, amenaza, vulnerabilidad, probabilidad, impacto, nivel y tratamiento recomendado; criterios de valoración y prioridades justificadas. |
| 4. Aplicación web | Definir una aplicación pertinente y describir cliente, servidores, base de datos, autenticación, sesiones, API, HTTPS y roles. Revisar la superficie de ataque y riesgos de referencia OWASP. Si se realiza revisión técnica, emplear solo laboratorios controlados y autorizados. | Diagrama o descripción de arquitectura, análisis de riesgos web, controles de desarrollo seguro y, si se ejecuta una revisión, evidencias explicadas y acotadas al laboratorio. |
| 5. Base de datos | Definir los datos y riesgos asociados; diseñar roles de administración, operación y consulta con mínimo privilegio. Describir o aplicar controles disponibles para cuentas, privilegios, contraseñas, respaldos, restauración y auditoría. Explicar preventivamente la inyección SQL y sus mitigaciones. | Esquema de acceso, tabla de riesgos y controles, estrategia de respaldo/recuperación y medidas de cifrado, auditoría, monitoreo y hardening. |
| 6. LAN e inalámbrica | Diseñar o simular una topología con los componentes pertinentes: router, switch, equipos, servidor, punto de acceso, segmentos, VLAN, filtrado e Internet simulado. Analizar amenazas LAN y comparar configuraciones Wi-Fi inseguras y seguras. | Diagrama/topología, propuesta de segmentación y filtrado, controles de puertos y administración, y diseño Wi-Fi con autenticación, WPA2/WPA3 y red de invitados. |
| 7. Tráfico y evidencias | Observar tráfico en una red propia, simulada o autorizada; interpretar protocolos como ARP, ICMP, DNS, HTTP/HTTPS-TLS y DHCP. Cuando sea posible, revisar registros del sistema, servidor, base de datos o una herramienta de monitoreo. | Capturas legibles y explicación de origen, destino, protocolo, paquete, puerto, riesgo posible y recomendación. |
| 8. Propuesta integral | Integrar el escenario, los activos, los riesgos y los controles físicos, lógicos, web, de base de datos, LAN y Wi-Fi. Incorporar políticas, monitoreo, respaldos, recuperación y respuesta ante incidentes. | Propuesta priorizada, diagrama final y justificación de su aporte a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad. |
| 9. Presentación | Preparar el informe en el formato de la UEA y una exposición o video de 10 a 15 minutos que sintetice el proyecto y sus evidencias. | Informe final, video/exposición y anexos con diagramas, matrices, tablas y capturas; incluir el enlace al video con permisos de acceso habilitados. |

## Hoja de ruta propuesta

Esta secuencia organiza el trabajo solicitado; no significa que las actividades ya se hayan ejecutado.

1. **Definir el escenario.** Elegir la organización real o ficticia y documentar sus características, usuarios, áreas y servicios. Esta decisión es el punto de partida pendiente del proyecto.
2. **Delimitar activos y alcance.** Identificar qué información, sistemas y conexiones se incluirán; asignar clasificación CIA y acordar límites de autorización para cualquier actividad técnica.
3. **Establecer el análisis de riesgos.** Acordar una escala sencilla y consistente de probabilidad e impacto, completar la matriz y justificar el orden de atención.
4. **Diseñar las soluciones.** Proponer arquitectura web y de datos, segmentación LAN/Wi-Fi, controles y políticas en coherencia con los riesgos del escenario.
5. **Preparar el entorno controlado.** Seleccionar solo las herramientas necesarias y disponibles (por ejemplo, Draw.io, Packet Tracer, Wireshark, OWASP ZAP o un laboratorio web local). Registrar el alcance autorizado antes de cualquier prueba.
6. **Desarrollar y documentar la práctica.** Realizar las actividades pertinentes en el entorno acordado, conservar evidencias claras y anotar procedimientos, resultados y limitaciones.
7. **Integrar resultados y propuesta.** Vincular cada riesgo importante con su tratamiento, responsable sugerido y evidencia; revisar que el diagrama final represente los controles propuestos.
8. **Redactar y presentar.** Completar el informe, las conclusiones, las referencias APA 7 y los anexos; preparar el video/exposición de 10 a 15 minutos.

## Estructura requerida del informe

- **Introducción:** fundamentación conceptual, antecedentes y justificación. La guía pide citas de autores publicadas dentro de los cinco años previos al trabajo; priorizar fuentes recientes y confiables.
- **Desarrollo:** actividades realizadas, escenario y ubicación o entorno de trabajo, herramientas, procedimientos y alcance autorizado.
- **Resultados:** hallazgos y productos obtenidos, organizados según las actividades de la guía.
- **Conclusiones:** hallazgos principales, redactados con precisión y relacionados con el objetivo.
- **Bibliografía:** referencias en formato APA 7.ª edición; evitar fuentes de más de cinco años salvo casos excepcionales.
- **Anexos:** evidencias necesarias, como diagramas, capturas, matrices, tablas, evidencias de simulación y enlace al video.

## Criterios para completar el trabajo

- Mantener un mismo escenario organizacional en todas las secciones y evitar inventar hallazgos: diferenciar con claridad lo diseñado, lo simulado y lo efectivamente observado.
- Relacionar los controles con riesgos identificados y explicar qué propiedad o servicio protegen.
- Presentar evidencias legibles, pertinentes y con una breve interpretación técnica; no incluir datos personales o credenciales reales.
- Distinguir las propuestas de los controles implementados y declarar las limitaciones del entorno o de las herramientas.
- Usar fuentes actuales para la fundamentación y normalizar las referencias según APA 7.ª edición.
- Mantener todas las actividades técnicas dentro de laboratorios, simuladores, sistemas propios o entornos expresamente autorizados.

## Organización de las entregas

El trabajo se organizará en cuatro entregas parciales e incrementales. Cada etapa tiene espacios para el informe de avance en formato UEA, diapositivas, guion cronometrado y evidencias. Por ahora solo están creadas las carpetas y sus documentos de alcance; no se ha generado contenido técnico.

| Entrega | Bloques de la guía | Alcance | Carpeta |
|---|---|---|---|
| 1. Fundamentos y riesgos | Actividades 1–3 | Entorno y activos, fundamentos/estándares, amenazas y matriz de riesgos. | [entrega-01-fundamentos-riesgos](entregas/entrega-01-fundamentos-riesgos/README.md) |
| 2. Seguridad web | Actividad 4 | Arquitectura, superficie de ataque, riesgos y controles de seguridad web. | [entrega-02-seguridad-web](entregas/entrega-02-seguridad-web/README.md) |
| 3. Bases de datos | Actividad 5 | Activos, acceso, privilegios, riesgos y controles de protección de bases de datos. | [entrega-03-bases-datos](entregas/entrega-03-bases-datos/README.md) |
| 4. Redes y propuesta final | Actividades 6–9 | LAN/Wi-Fi, tráfico y monitoreo, propuesta integral, informe y presentación final. | [entrega-04-redes-propuesta-final](entregas/entrega-04-redes-propuesta-final/README.md) |

En cada entrega, los archivos deberán guardarse en las subcarpetas `documento/`, `presentacion/`, `guion-video/` y `evidencias/`. Las carpetas se conservan en Git mediante archivos `.gitkeep` mientras estén vacías.

## Pendientes antes de iniciar

- Definir la organización real o ficticia y su actividad principal.
- Confirmar el alcance del escenario y qué información será ficticia o anonimizada.
- Determinar si el trabajo será individual o en equipo (máximo tres personas).
- Confirmar herramientas disponibles y elegir laboratorios autorizados para las actividades técnicas que se decida realizar.
- Registrar las fechas y requisitos de entrega del curso para planificar las 32 horas de trabajo.

**Fuente de análisis:** Guía de Prácticas del Componente Práctico-Experimental, asignatura Seguridad Informática, práctica 1, código UEA-L-UFPTI-015, adjunta en `guia/`.