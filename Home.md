# Wiki del Proyecto: Navegación en Red para la Familia Smith

**Equipo:** [Nombre integrante 1], [Nombre integrante 2], [Nombre integrante 3]
**Curso / Actividad:** [Nombre del curso]
**Fecha de entrega:** [dd/mm/aaaa]
**Repositorio:** [enlace al repositorio Bitbucket/GitHub]

---

## Tabla de contenido
1. [Introducción y planteamiento del reto](#1-introducción-y-planteamiento-del-reto)
2. [Elementos de red](#2-elementos-de-red)
3. [Tipos de redes](#3-tipos-de-redes)
4. [Topologías de red evaluadas](#4-topologías-de-red-evaluadas)
5. [Arquitectura de la solución](#5-arquitectura-de-la-solución)
6. [Servicios de red: DHCP y DNS](#6-servicios-de-red-dhcp-y-dns)
7. [Modelos y protocolos: OSI y TCP/IP](#7-modelos-y-protocolos-osi-y-tcpip)
8. [Implementación en Cisco Packet Tracer](#8-implementación-en-cisco-packet-tracer)
9. [Evaluación de la comunicación](#9-evaluación-de-la-comunicación)
10. [Desafíos encontrados](#10-desafíos-encontrados)
11. [Conclusiones](#11-conclusiones)
12. [Declaración de uso de Inteligencia Artificial](#12-declaración-de-uso-de-inteligencia-artificial)
13. [Referencias (IEEE)](#13-referencias-ieee)

---

## 1. Introducción y planteamiento del reto

Juanita Smith y su familia desean navegar el sitio web de Netflix desde distintos dispositivos —computador personal y teléfono celular— dentro de su hogar. El objetivo de este proyecto es responder, desde el rol de consultores en redes y comunicación de datos, la siguiente pregunta:

> ¿Cuál es la topología de red que permite integrar dispositivos con servicios en la nube, y cómo se demuestra técnicamente que la comunicación de datos entre ellos es exitosa, utilizando Cisco Packet Tracer?

Para resolverla, se diseñó una red doméstica LAN/WLAN, se simuló la conexión a Internet mediante el objeto Cloud-PT, y se representó el centro de datos de Netflix como servidor remoto. La solución se implementó y validó en Cisco Packet Tracer.

---

## 2. Elementos de red

| Elemento | Rol en la solución | Ubicación en la topología |
|---|---|---|
| PC de escritorio | Nodo final cableado de la familia Smith | Red LAN doméstica |
| Smartphone | Nodo final inalámbrico de la familia Smith | Red WLAN doméstica |
| Router / Access Point doméstico | Switch para el segmento cableado + punto de acceso Wi-Fi + puerta de enlace hacia Internet | Centro de la topología en estrella del hogar |
| Cloud-PT (nube) | Simula el proveedor de servicios de Internet (ISP) y el enrutamiento entre redes distintas | Enlace entre el hogar y el data center |
| Router de borde de Netflix | Punto de entrada/salida de la red del proveedor de contenido | Frontera del data center de Netflix |
| Servidor DNS | Resuelve nombres de dominio a direcciones IP | Infraestructura de servicios (puede estar en el ISP o en la red de Netflix, según el diseño) |
| Servidor Netflix (HTTP/Web) | Atiende las solicitudes del navegador de los Smith | Data center de Netflix |

Cada uno de estos elementos cumple una función distinta dentro del modelo cliente-servidor: los nodos finales generan las solicitudes, los dispositivos intermedios (router, AP) las encaminan, y los servidores (DNS, Web) las resuelven y responden [6].

---

## 3. Tipos de redes

- **LAN (Red de Área Local):** cubre el segmento cableado del hogar de los Smith —el PC conectado directamente al router—. Es una red de cobertura reducida y alta velocidad, propia de un solo hogar u oficina [6].
- **WLAN (Red de Área Local Inalámbrica):** cubre la conexión del smartphone al mismo router mediante conexión inalámbrica [6]. Comparte la misma red lógica que la LAN, pero usa un medio de transmisión distinto (radiofrecuencia en vez de cable).
- **WAN (Red de Área Amplia):** representa la conexión entre el hogar de los Smith e Internet, y de Internet hacia el data center remoto de Netflix, a través del acceso HFC/DOCSIS del proveedor [5]. En el laboratorio, esta WAN pública se simula con el objeto Cloud-PT de Packet Tracer [1][2], ya que modelar el Internet real no es el objetivo del ejercicio, sino representar su función de enrutamiento entre redes distantes.

**Justificación de la combinación elegida:** el escenario de los Smith es de acceso residencial a Internet, no una red corporativa privada. Por eso la solución combina LAN (para el PC), WLAN (para el celular) y una WAN pública simulada (Cloud-PT) para llegar hasta el servidor remoto de Netflix.

---

## 4. Topologías de red evaluadas

Se evaluaron cuatro topologías físicas candidatas para el segmento doméstico:

| Topología | Ventajas | Desventajas | ¿Aplica al caso? |
|---|---|---|---|
| Bus | Bajo costo de cableado | Un solo cable compartido es cuello de botella y punto único de falla para toda la red | No |
| Anillo | Tráfico predecible | La falla de un enlace o nodo puede interrumpir la comunicación de todos los demás | No |
| Malla | Máxima redundancia | Excesiva para 2-3 dispositivos domésticos; alto costo de cableado/configuración | No |
| **Estrella** | Escalable, aislamiento de fallas (un dispositivo caído no afecta a los demás), es el modelo real de una red Wi-Fi doméstica | Depende de la disponibilidad del nodo central | **Sí — seleccionada** |

**Topología seleccionada: Estrella.** El router/access point doméstico actúa como nodo central que conecta al PC (por cable) y al smartphone (por Wi-Fi). Esta topología es la que efectivamente usan los hogares con acceso residencial a Internet, y permite agregar nuevos dispositivos de la familia sin rediseñar la red [6].

---

## 5. Arquitectura de la solución

La arquitectura completa combina dos topologías conectadas mediante una red pública simulada:

```
[PC Smith] ---(cable)---\
                          >--- [Router/AP doméstico] ---(WAN)--- [Cloud-PT] ---(WAN)--- [Router borde Netflix] --- [Servidor DNS] / [Servidor Web Netflix]
[Smartphone Smith] --(Wi-Fi)--/
```

- **Segmento hogar (estrella):** PC y smartphone conectados al router/AP doméstico.
- **Segmento de interconexión (Cloud-PT):** representa el Internet público y el enrutamiento entre el hogar y el proveedor de contenido.
- **Segmento data center Netflix:** router de borde, servidor DNS y servidor web, atendiendo las solicitudes que llegan desde el hogar.

Esta arquitectura sigue un modelo **cliente-servidor**: los dispositivos de los Smith son clientes que solicitan contenido, y la infraestructura de Netflix actúa como servidor que lo entrega, mediado por los servicios DNS y por el enrutamiento IP a través de la nube [1][2].

### 5.1 Direccionamiento privado y NAT

Dentro del hogar, el PC y el smartphone reciben direcciones IP privadas dentro de los rangos reservados para redes internas. Estas direcciones no son enrutables directamente en Internet, por lo que el router doméstico realiza **Network Address Translation (NAT)**, traduciendo el direccionamiento privado de la LAN/WLAN a una dirección pública antes de enviar el tráfico hacia el proveedor de acceso, siguiendo la configuración de referencia de Cisco para NAT [4]. Este mecanismo es el que permite que múltiples dispositivos del hogar compartan una sola conexión pública hacia Internet y, finalmente, hacia el data center de Netflix.

---

## 6. Servicios de red: DHCP y DNS

### DHCP (Dynamic Host Configuration Protocol)
El router doméstico se configuró como servidor DHCP para asignar automáticamente a cada dispositivo que se conecta:
- Dirección IP
- Máscara de subred
- Puerta de enlace predeterminada (gateway)
- Dirección del servidor DNS

Esto elimina la necesidad de que Juanita Smith configure manualmente la red en cada dispositivo nuevo que se conecte al hogar, siguiendo la guía de configuración oficial de Cisco [3].

**Configuración usada en el laboratorio:**
- Rango de direcciones: [completar con el rango configurado en su .pkt, ej. 192.168.1.10 – 192.168.1.100]
- Gateway: [IP del router]
- DNS: [IP del servidor DNS]

### DNS (Domain Name System)
Cuando el navegador del PC o del celular solicita "netflix.com", ese nombre debe traducirse a una dirección IP para que el enrutamiento sea posible. El servidor DNS configurado en la topología resuelve ese nombre hacia la IP del servidor Netflix simulado [6].

**Registro DNS configurado:**
- Dominio: netflix.com
- IP asociada: [IP del servidor Netflix en su topología]

---

## 7. Modelos y protocolos: OSI y TCP/IP

El modelo OSI (Open Systems Interconnection) describe la comunicación de red en siete capas conceptuales, mientras que el conjunto de protocolos TCP/IP es su implementación práctica, organizada en cuatro capas (aplicación, transporte, Internet y acceso a la red) [6].

En el flujo de navegación de la familia Smith hacia Netflix:

| Capa (TCP/IP) | Capa equivalente (OSI) | Protocolo/función en este proyecto |
|---|---|---|
| Aplicación | Aplicación, Presentación, Sesión | HTTP/HTTPS (solicitud del navegador), DNS (resolución de nombre) |
| Transporte | Transporte | TCP — establece la conexión confiable entre el cliente y el servidor Netflix [6] |
| Internet | Red | IP — direccionamiento y enrutamiento de paquetes entre el hogar, la nube y el data center, sobre direccionamiento privado con NAT [4][6] |
| Acceso a la red | Enlace de datos, Física | Ethernet (segmento cableado) y enlace inalámbrico (segmento Wi-Fi), sobre el acceso HFC/DOCSIS del proveedor [5] |

Cada dispositivo intermedio (router doméstico, nube, router de borde) procesa la información hasta la capa de red para tomar decisiones de enrutamiento, mientras que los extremos (PC/celular y servidor) procesan hasta la capa de aplicación. Esta segmentación por capas es lo que Packet Tracer permite visualizar en modo Simulación, mostrando cómo se agregan y retiran encabezados en cada salto.

---

## 8. Implementación en Cisco Packet Tracer

**Dispositivos utilizados:**
- [Completar: modelo de router/AP usado, ej. Linksys-WRT300N o Router doméstico genérico]
- [Completar: modelo de PC/laptop]
- [Completar: modelo de smartphone]
- 1 objeto Cloud-PT
- [Completar: router de borde Netflix, ej. Router 2911]
- [Completar: servidor(es) — DNS y/o Web, ej. Server-PT]

**Direccionamiento IP:**

| Dispositivo | Dirección IP | Máscara | Gateway |
|---|---|---|---|
| PC Smith | [DHCP / IP asignada] | [máscara] | [gateway] |
| Smartphone Smith | [DHCP / IP asignada] | [máscara] | [gateway] |
| Router doméstico (interfaz LAN) | [IP] | [máscara] | — |
| Router doméstico (interfaz WAN) | [IP] | [máscara] | [siguiente salto] |
| Router borde Netflix | [IP] | [máscara] | — |
| Servidor DNS | [IP] | [máscara] | [gateway] |
| Servidor Web Netflix | [IP] | [máscara] | [gateway] |

**Pasos de configuración realizados:**
1. Se instaló el router doméstico y se habilitó el servicio DHCP con el rango de direcciones indicado.
2. Se configuró el Access Point / SSID Wi-Fi para el segmento WLAN.
3. Se conectó el router doméstico al objeto Cloud-PT mediante la interfaz WAN.
4. Del otro extremo de la nube se conectó el router de borde de Netflix.
5. Se instaló y configuró el servidor DNS con el registro `netflix.com` apuntando a la IP del servidor web.
6. Se instaló el servidor web/HTTP que representa el contenido de Netflix.
7. Se verificó que cada dispositivo recibiera su configuración IP correctamente vía DHCP.

*(Capturas de pantalla de la topología completa y de cada configuración deben insertarse aquí en la Wiki final.)*

---

## 9. Evaluación de la comunicación

Se utilizaron tres herramientas de diagnóstico disponibles en Cisco Packet Tracer:

1. **Ping (ICMP):** desde el PC y el smartphone de los Smith hacia la IP del servidor Netflix, confirmando conectividad de extremo a extremo a través de la LAN/WLAN, la nube y la red de Netflix. Resultado: [completar — ej. "4/4 paquetes recibidos, 0% de pérdida"].
2. **Modo Simulación:** se rastreó el PDU generado por el navegador desde el PC, observando su encapsulamiento en cada capa (aplicación → transporte → red → enlace) y su desencapsulamiento en cada salto hasta llegar al servidor.
3. **Web Browser:** se ingresó `netflix.com` en el navegador simulado del PC y del celular, confirmando la resolución DNS exitosa y la carga de la página servida por el servidor Netflix simulado.

**Resultado de la evaluación:** [completar con el resultado final obtenido, ej. "La página cargó exitosamente en ambos dispositivos, confirmando que DHCP, DNS, enrutamiento IP y el servicio HTTP funcionan correctamente en la topología propuesta."]

---

## 10. Desafíos encontrados

*(Sección a completar por el equipo con base en su experiencia real. Ejemplos de posibles desafíos a documentar:)*
- [ej. Configuración inicial del rango DHCP generaba conflictos de IP con el gateway.]
- [ej. El servidor DNS no resolvía correctamente hasta corregir el registro A del dominio.]
- [ej. Dificultad para visualizar el encapsulamiento completo en modo Simulación con múltiples dispositivos activos.]
- [ej. Coordinación de horarios del equipo para las sesiones de trabajo conjunto en Packet Tracer.]

---

## 11. Conclusiones

- La topología en estrella resultó la más adecuada para el escenario doméstico de los Smith, por su escalabilidad y tolerancia a fallas individuales de dispositivo.
- La combinación de LAN, WLAN y una WAN pública simulada (Cloud-PT) permite representar de forma realista cómo un hogar accede a servicios en la nube como Netflix.
- Los servicios DHCP y DNS son indispensables para que la experiencia del usuario final sea transparente: sin configuración manual y usando nombres de dominio en vez de direcciones IP.
- El modelo OSI/TCP-IP no es solo un marco teórico: Packet Tracer permitió comprobar, capa por capa, cómo viaja realmente la información desde el navegador del usuario hasta el servidor remoto.
- Las pruebas de Ping, el modo Simulación y el Web Browser, en conjunto, ofrecen una validación completa —conectividad, trazabilidad por capas, y funcionalidad de aplicación— de que la solución propuesta cumple el objetivo del reto.

---

## 12. Declaración de uso de Inteligencia Artificial

*(Sección obligatoria según los lineamientos de la actividad, dado que el equipo utilizó una herramienta de IA durante el desarrollo del reto.)*

### Herramienta de IA consultada: Claude (Anthropic)

**Enlace de la conversación:** [pegar aquí el enlace compartido de la conversación con Claude]

**Para qué se usó, específicamente:**
| Uso | Detalle |
|---|---|
| Guion del video de presentación | Se solicitó apoyo para estructurar el guion de 5 minutos en tres bloques (uno por integrante), asegurando que cubriera elementos de red, topología, arquitectura/servicios y evaluación técnica dentro del tiempo asignado. |
| Documentación de la Wiki | Se solicitó apoyo para organizar y redactar el borrador de las secciones de la Wiki (elementos de red, tipos de redes, topologías, arquitectura, servicios DHCP/DNS, modelo OSI/TCP-IP), a partir del enunciado oficial del reto. |
| Actas de reunión | Se solicitó apoyo para dar formato y estructura profesional a las actas de inicio, seguimiento y cierre, a partir de las fechas y hechos reales aportados por el equipo. |
| Depuración de bibliografía | Se solicitó apoyo para revisar la lista de referencias IEEE ya recopilada por el equipo, eliminar fuentes redundantes o no directamente aplicables, y verificar que las citas conservadas incluyeran enlace de acceso. |

**Validación de la respuesta de la IA:** el equipo contrastó las explicaciones técnicas generadas (elementos de red, topologías, DHCP, DNS, modelo OSI/TCP-IP) con el material de clase del profesor Juan Manuel Aranda López King, la documentación oficial de Cisco Networking Academy [1] y la bibliografía citada en la sección de referencias. La configuración final en Packet Tracer —direccionamiento IP, rangos DHCP, registros DNS y topología física— fue definida, implementada y verificada directamente por el equipo, ajustando los textos generados a los resultados reales observados en el laboratorio.

### Otras herramientas de IA
[Pendiente: si el equipo usó ChatGPT y/o Gemini en alguna parte del proceso, agregar aquí el mismo detalle — enlace/transcripción de la consulta, para qué se usó específicamente, y cómo se validó. Si no se usaron, no es necesario incluir esta subsección, conforme a la nota de la guía de la actividad.]

---

## 13. Referencias (IEEE)

> Lista depurada a las fuentes directamente aplicadas en esta Wiki. La lista completa y comentada, con enlace de acceso a cada fuente, está disponible en el archivo `Referencias_IEEE_Laboratorio_Redes.md` del repositorio.

**Fuente principal de la actividad:**
[1] Cisco Networking Academy (NetAcad), "Cisco Packet Tracer — Actividad de laboratorio asignada," Cisco Systems, Inc., San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.netacad.com/learning-collections/cisco-packet-tracer?courseLang=en-US&classId=c6e095fc-d98e-4615-8814-e6323b4594d8&assignmentId=c78b4224-ca69-4323-8e40-b5b5b42b6b90&submissionId=d07fde14-5860-306a-dce0-f3fd9defa75e

**Software y documentación técnica:**
[2] Cisco Systems, *Cisco Packet Tracer* (v8.2.2). San Jose, CA, USA, 2024. [Software]. Disponible en: https://www.netacad.com/courses/packet-tracer

[3] Cisco Systems, *DHCP Configuration Guide, Cisco IOS Release 15M&T*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dhcp/configuration/15-mt/dhcp-15-mt-book.html

[4] Cisco Systems, *IP Addressing: NAT Configuration Guide, Cisco IOS XE Release 17*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/xe-17/nat-xe-17-book.html

**Arquitectura de acceso HFC:**
[5] CableLabs, "DOCSIS 3.1 Technology," CableLabs Technical White Paper, Louisville, CO, USA, 2021. Disponible en: https://www.cablelabs.com/technologies/docsis

**Fundamentos teóricos:**
[6] J. M. Aranda López King, "Material de clase — Fundamentos de Redes y Comunicación de Datos," [nombre de la institución/curso], 2026; complementado con A. S. Tanenbaum y D. J. Wetherall, *Redes de Computadoras*, 5.ª ed. México: Pearson Educación, 2012.

**Declaración de uso de IA:**
[7] Anthropic, "Claude (AI Assistant)," San Francisco, CA, USA, 2024. [Software]. Disponible en: https://claude.ai

*(Ver la lista completa y numerada en `Referencias_IEEE_Laboratorio_Redes.md` para todas las fuentes citadas, incluyendo las de la sección de servicios, plataforma de trabajo y ética del uso de IA.)*
