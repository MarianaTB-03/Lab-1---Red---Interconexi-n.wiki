---

# Actas de Reunión — Laboratorio 2: Redes SOHO y Servicios IPv4

**Equipo 8:**
- Mariana Tirado Burbano — ID: 0000343783
- Juan Sebastián Gonzales Walteros — ID: 0000342821
- Camilo Andrés Moncada Vásquez — ID: 0000343553

**Proyecto:** Diseño, configuración y validación de una red SOHO con VLANs, servicios IPv4 (DHCP, DNS, NAT) y enrutamiento WAN, en Cisco Packet Tracer
**Fuente de la actividad:** [1] Laboratorio No. 2 — Redes SOHO y Servicios IPv4, Redes y Comunicación de Datos, 2026-2

---

## ACTA N.º 4 — REUNIÓN DE INICIO (KICK-OFF, LAB. 2)

### 4.1 Datos generales

| Campo | Detalle |
|---|---|
| N.º de acta | 04 |
| Fecha | Sábado 19 de septiembre de 2026 |
| Modalidad / lugar | Virtual – Google Meet |
| Moderador de la reunión | El equipo (moderación conjunta) |
| Encargado del acta | Camilo Andrés Moncada Vásquez |

### 4.2 Asistencia

| Integrante | Asistió |
|---|---|
| Mariana Tirado Burbano | Sí |
| Juan Sebastián Gonzales Walteros | Sí |
| Camilo Andrés Moncada Vásquez | Sí |

### 4.3 Objetivo de la reunión
Dar inicio al desarrollo del Laboratorio 2 (Redes SOHO y Servicios IPv4): revisar en conjunto la documentación oficial del laboratorio y repartir los roles y responsabilidades del equipo para esta nueva entrega.

### 4.4 Agenda / desarrollo de la reunión

| # | Tema tratado | Detalle |
|---|---|---|
| 1 | Revisión de la documentación del laboratorio | Se revisó en conjunto la guía oficial del Laboratorio 2 (objetivos, procedimiento, entregables) y el material de apoyo sobre VLANs, VLSM, servicios IPv4 y enrutamiento. |
| 2 | Cálculo preliminar del esquema de direccionamiento | Se identificó el valor de X = 8 asignado al equipo y se revisaron los requerimientos de hosts por VLAN (1022 para VLAN 35 y 80; 254 para VLAN 40 y 99) para el diseño VLSM. |
| 3 | Repartición de roles | Se distribuyeron las responsabilidades del equipo para el desarrollo del laboratorio. |

### 4.5 Distribución de roles (acuerdo formal)

| Integrante | Responsabilidad principal |
|---|---|
| Juan Sebastián Gonzales Walteros | Diseño del esquema de direccionamiento VLSM, montaje de la topología SOHO en Packet Tracer y configuración de switches, WLC/AP y enrutamiento WAN |
| Mariana Tirado Burbano | Ejecución de las pruebas de validación de la red (conectividad intra/inter-VLAN, STP, Telnet, navegación web) y edición del video de sustentación |
| Camilo Andrés Moncada Vásquez | Elaboración y actualización de la Wiki, las actas de reunión y la bibliografía IEEE correspondientes al Laboratorio 2 |

### 4.6 Decisiones tomadas
- Se confirma el uso de **Cisco Packet Tracer** como herramienta de simulación para el Laboratorio 2.
- Se acuerda aplicar **VLSM** sobre el bloque 172.24.0.0/16 para el diseño de las cuatro VLANs de la red SOHO.
- Se ratifica la distribución de roles descrita en el numeral 4.5.
- Se acuerda calendarizar una reunión de seguimiento para revisar avances de la implementación.

### 4.7 Acuerdos y tareas asignadas

| Tarea | Responsable | Fecha compromiso | Estado |
|---|---|---|---|
| Calcular el esquema de direccionamiento VLSM para las 4 VLANs | Juan Sebastián Gonzales Walteros | 23/09/2026 | Completada |
| Montar la topología SOHO base en Packet Tracer (switches, routers, WLC/AP) | Juan Sebastián Gonzales Walteros | 23/09/2026 | Completada |
| Preparar el plan de pruebas de conectividad para la red SOHO | Mariana Tirado Burbano | 23/09/2026 | Completada |
| Actualizar la estructura de la Wiki con la sección del Laboratorio 2 | Camilo Andrés Moncada Vásquez | 23/09/2026 | Completada |

### 4.8 Próxima reunión
Miércoles 23 de septiembre de 2026 — Reunión de seguimiento, para revisar avances de la implementación en Packet Tracer.


---

## ACTA N.º 5 — REUNIÓN DE SEGUIMIENTO (LAB. 2)

### 5.1 Datos generales

| Campo | Detalle |
|---|---|
| N.º de acta | 05 |
| Fecha | Miércoles 23 de septiembre de 2026 |
| Modalidad / lugar | Virtual – Google Meet |
| Moderador de la reunión | El equipo (moderación conjunta) |
| Encargado del acta | Camilo Andrés Moncada Vásquez |

### 5.2 Asistencia

| Integrante | Asistió |
|---|---|
| Mariana Tirado Burbano | Sí |
| Juan Sebastián Gonzales Walteros | Sí |
| Camilo Andrés Moncada Vásquez | Sí |

### 5.3 Objetivo de la reunión
Revisar el avance de la implementación técnica de la red SOHO en Cisco Packet Tracer y resolver de forma conjunta las incidencias de conectividad detectadas.

### 5.4 Revisión de tareas de la reunión anterior (Acta 04)

| Tarea | Responsable | Estado |
|---|---|---|
| Calcular el esquema de direccionamiento VLSM para las 4 VLANs | Juan Sebastián Gonzales Walteros | Completada |
| Montar la topología SOHO base en Packet Tracer | Juan Sebastián Gonzales Walteros | Completada |
| Preparar el plan de pruebas de conectividad | Mariana Tirado Burbano | Completada |
| Actualizar la estructura de la Wiki con la sección del Laboratorio 2 | Camilo Andrés Moncada Vásquez | Completada |

### 5.5 Agenda / desarrollo de la reunión

| # | Tema tratado | Detalle |
|---|---|---|
| 1 | Avance de la configuración de VLANs y servicios | Se revisó el estado de la configuración de VLANs, DHCP, DNS y NAT sobre la topología SOHO montada por Juan Sebastián Gonzales Walteros. |
| 2 | **Incidencia técnica detectada: problema de conexión con una laptop** | Durante las pruebas de conectividad se detectó que Laptop0 (asociada a la VLAN 40) no lograba establecer conectividad correcta dentro de la red. |
| 3 | **Resolución de la incidencia** | Con apoyo de todo el equipo se revisó la configuración de puerto/VLAN y de direccionamiento del equipo afectado, identificando y corrigiendo la causa del problema; tras el ajuste, la laptop quedó conectada y con conectividad validada. |
| 4 | Revisión de avance de la Wiki | Estado de las secciones ya redactadas por Camilo Andrés Moncada Vásquez para el Laboratorio 2 frente a las pendientes. |

### 5.6 Decisiones tomadas
- Se documenta en la Wiki, en la sección de Desafíos del Laboratorio 2, la incidencia de conectividad de la laptop y su solución.
- Se acuerda continuar con las pruebas de STP, enrutamiento WAN (OSPF/EIGRP) y navegación web en los días siguientes.
- Se acuerda avanzar en paralelo con la redacción final de la Wiki y con la organización del video de sustentación.

### 5.7 Incidencias registradas

| Incidencia | Detectada por | Resuelta por | Resultado |
|---|---|---|---|
| Problema de conexión con Laptop0 (VLAN 40) | Mariana Tirado Burbano (durante las pruebas) | El equipo en conjunto | Corregido; la laptop quedó con conectividad validada en las pruebas posteriores |

### 5.8 Acuerdos y tareas asignadas

| Tarea | Responsable | Fecha compromiso | Estado |
|---|---|---|---|
| Completar la validación de STP, enrutamiento WAN y navegación web | Mariana Tirado Burbano | 25/09/2026 | Completada |
| Documentar en la Wiki la incidencia de la laptop y su solución | Camilo Andrés Moncada Vásquez | 25/09/2026 | Completada |
| Organizar la grabación del video de sustentación | Los tres integrantes | 25/09/2026 | Completada |

### 5.9 Próxima reunión
Viernes 25 de septiembre de 2026 — Reunión de cierre, para organizar el video de sustentación y actualizar la Wiki.


---

## ACTA N.º 6 — REUNIÓN DE CIERRE (LAB. 2)

### 6.1 Datos generales

| Campo | Detalle |
|---|---|
| N.º de acta | 06 |
| Fecha | Viernes 25 de septiembre de 2026 |
| Modalidad / lugar | Virtual – Google Meet |
| Moderador de la reunión | El equipo (moderación conjunta) |
| Encargado del acta | Camilo Andrés Moncada Vásquez |

### 6.2 Asistencia

| Integrante | Asistió |
|---|---|
| Mariana Tirado Burbano | Sí |
| Juan Sebastián Gonzales Walteros | Sí |
| Camilo Andrés Moncada Vásquez | Sí |

### 6.3 Objetivo de la reunión
Organizar la grabación del video de sustentación del Laboratorio 2 y actualizar la Wiki con la documentación final del laboratorio.

### 6.4 Revisión de tareas de la reunión anterior (Acta 05)

| Tarea | Responsable | Estado |
|---|---|---|
| Completar la validación de STP, enrutamiento WAN y navegación web | Mariana Tirado Burbano | Completada |
| Documentar en la Wiki la incidencia de la laptop y su solución | Camilo Andrés Moncada Vásquez | Completada |
| Organizar la grabación del video de sustentación | Los tres integrantes | Completada |

### 6.5 Agenda / desarrollo de la reunión

| # | Tema tratado | Detalle |
|---|---|---|
| 1 | Organización del video de sustentación | Se revisó el guion definitivo del video (5 minutos, tres bloques: Mariana, Juan y Camilo) y se organizó la logística de grabación de cada segmento. |
| 2 | Actualización de la Wiki | Se actualizó la Wiki del repositorio con la nueva sección del Laboratorio 2 (esquema VLSM, VLANs, servicios, STP, enrutamiento WAN, pruebas y desafíos), y se añadieron las actas 04, 05 y 06. |
| 3 | Verificación de entregables | Se revisó que el video, la Wiki actualizada y las actas quedaran listos para su envío según lo exigido por la guía del laboratorio. |

### 6.6 Decisiones tomadas
- Se aprueba el guion definitivo del video de sustentación del Laboratorio 2.
- Se aprueba la actualización de la Wiki con la sección del Laboratorio 2 y sus referencias IEEE correspondientes.
- Se confirma que la entrega del Laboratorio 2 seguirá el mismo esquema de una sola entrega por equipo.

### 6.7 Estado final de entregables (Laboratorio 2)

| Entregable | Estado | Responsable |
|---|---|---|
| Video de sustentación (5 min) | Organizado, pendiente de grabación/edición final | Mariana Tirado Burbano |
| Wiki (sección Laboratorio 2) | Actualizada | Camilo Andrés Moncada Vásquez |
| Actas de reunión (04, 05 y 06) | Completas | Camilo Andrés Moncada Vásquez |

### 6.8 Acuerdos y tareas asignadas

| Tarea | Responsable | Fecha compromiso | Estado |
|---|---|---|---|
| Grabar y editar el video de sustentación final | Los tres integrantes / Mariana Tirado Burbano (edición) | 26/09/2026 | Pendiente |
| Publicar la versión final de la Wiki actualizada en GitHub | Camilo Andrés Moncada Vásquez | 25/09/2026 | Completada |
| Subir el enlace del repositorio, el video y las actas en la actividad designada | Camilo Andrés Moncada Vásquez | 26/09/2026 | Pendiente |

### 6.9 Conclusión de la reunión
El equipo confirma que el Laboratorio 2 fue resuelto satisfactoriamente: se diseñó el esquema de direccionamiento VLSM sobre el bloque 172.24.0.0/16, se implementó la topología SOHO con VLANs, WLC/AP, servicios DHCP/DNS/NAT y enrutamiento WAN en Cisco Packet Tracer, y se resolvió la incidencia de conectividad presentada con una de las laptops del equipo. Se organizó la grabación del video de sustentación siguiendo el guion acordado y se actualizó la Wiki con toda la documentación correspondiente al Laboratorio 2. Cabe señalar que, al momento de realizar la grabación, debido a la alta carga de procesamiento por lo "pesado" de la simulación, Cisco Packet Tracer presentó problemas de rendimiento e inestabilidad, por lo cual no fue posible llevar a cabo la presentación fluida de las simulaciones de conectividad no locales durante el video.

