# Wiki del Proyecto: Navegación en Red para la Familia Smith

**Equipo:** Mariana Tirado Burbano, Juan Sebastián Gonzales Walteros, Camilo Andrés Moncada Vásquez
**Curso / Actividad:** Redes y Comunicaciones
**Fecha de entrega:** 14/08/2026
**Repositorio:** https://github.com/MarianaTB-03/Lab-1---Red---Interconexi-n.git

---

## Laboratorios del curso

- **Laboratorio 1 — Navegación en Red para la Familia Smith:** documentado en esta misma página (ver Tabla de contenido abajo).
- **Laboratorio 2 — Redes SOHO y Servicios IPv4:** ver la página dedicada **[Laboratorio 2 — Redes SOHO y Servicios IPv4](Lab-2-Redes-SOHO-y-Servicios-IPv4)**.
- **Proyecto Final — Diseño e Implementación de una Red Empresarial:** ver la página dedicada **[Proyecto Final — Red Empresarial](Lab-3-Proyecto-Final-Red-Empresarial)**.

---


## Tabla de contenido (Laboratorio 1)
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
| PC de escritorio (PC-PT, "PC0") | Nodo final cableado de la familia Smith | Red LAN doméstica |
| Smartphone (SMARTPHONE-PT, "Smartphone0") | Nodo final inalámbrico de la familia Smith | Red WLAN doméstica |
| Router / Access Point doméstico (HomeRouter-PT-AC, "Wireless Router0") | Switch para el segmento cableado + punto de acceso Wi-Fi + puerta de enlace hacia Internet | Centro de la topología en estrella del hogar |
| Cable Modem (Cable-Modem-PT, "Cable Modem0") | Dispositivo de acceso HFC/DOCSIS que conecta el router doméstico con la red del proveedor de servicios | Entre el router doméstico y la nube (Cloud-PT) |
| Cloud-PT ("Cloud 1") | Simula el proveedor de servicios de Internet (ISP) y el enrutamiento entre redes distintas | Enlace entre el hogar y el data center |
| Router de borde de Netflix (Router 2911, "Router 12") | Punto de entrada/salida de la red del proveedor de contenido | Frontera del data center de Netflix |
| Servidor DNS y Web (Server-PT, "Netflix server") | Resuelve nombres de dominio a direcciones IP y atiende las solicitudes del navegador de los Smith | Data center de Netflix |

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
                          >--- [Router/AP doméstico] ---(HFC)--- [Cable Modem] ---(WAN)--- [Cloud-PT] ---(WAN)--- [Router 12 / borde Netflix] --- [Servidor DNS/Web Netflix]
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
- Rango de direcciones: pool dentro de 192.168.0.0/24 — direcciones observadas asignadas: PC0 = 192.168.0.101, Smartphone0 = 192.168.0.100 (confirmado en las ventanas "IP Configuration" de ambos dispositivos)
- Gateway: 192.168.0.1
- DNS: 172.16.0.10

### DNS (Domain Name System)
Cuando el navegador del PC o del celular solicita "netflix.com", ese nombre debe traducirse a una dirección IP para que el enrutamiento sea posible. El servidor DNS configurado en la topología resuelve ese nombre hacia la IP del servidor Netflix simulado [6].

**Registro DNS configurado:**
- Dominio: netflix.com
- IP asociada: 172.16.0.10 (confirmado mediante `nslookup www.netflix.com` desde PC0, ver Evidencia 6)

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
- Router/AP doméstico: HomeRouter-PT-AC ("Wireless Router0")
- PC de escritorio: PC-PT ("PC0")
- Smartphone: SMARTPHONE-PT ("Smartphone0")
- Cable Modem: Cable-Modem-PT ("Cable Modem0")
- 1 objeto Cloud-PT ("Cloud 1")
- Router de borde Netflix: Router 2911 ("Router 12")
- Servidor DNS y Web Netflix: Server-PT ("Netflix server")

**Direccionamiento IP:**

| Dispositivo | Dirección IP | Máscara | Gateway |
|---|---|---|---|
| PC Smith (PC0) | 192.168.0.101 (DHCP) | 255.255.255.0 | 192.168.0.1 |
| Smartphone Smith (Smartphone0) | 192.168.0.100 (DHCP, interfaz Wireless0) | 255.255.255.0 | 192.168.0.1 |
| Router doméstico (interfaz LAN/WLAN) | 192.168.0.1 | 255.255.255.0 | — |
| Cable Modem0 | Dispositivo de capa de acceso (bridge HFC, sin IP configurable) | — | — |
| Router 12 / borde Netflix (Router 2911) | 200.10.10.1 | 255.255.255.0 | — |
| Servidor DNS / Web Netflix (Server-PT) | 172.16.0.10 | 255.255.0.0 | 200.10.10.1 |

*Nota: el servidor DNS y el servidor Web de Netflix responden desde la misma IP (172.16.0.10) en esta implementación, confirmado por `nslookup` (Evidencia 6) y por el resultado del `ping` (Evidencia 3). El Router 12 (200.10.10.1, modelo Cisco 2911) es el router de borde de Netflix, confirmado por el equipo.*

**Pasos de configuración realizados:**
1. Se instaló el router doméstico y se habilitó el servicio DHCP con el rango de direcciones indicado.
2. Se configuró el Access Point / SSID Wi-Fi para el segmento WLAN.
3. Se conectó el router doméstico al objeto Cloud-PT mediante la interfaz WAN.
4. Del otro extremo de la nube se conectó el router de borde de Netflix.
5. Se instaló y configuró el servidor DNS con el registro `netflix.com` apuntando a la IP del servidor web.
6. Se instaló el servidor web/HTTP que representa el contenido de Netflix.
7. Se verificó que cada dispositivo recibiera su configuración IP correctamente vía DHCP.

*(Capturas de pantalla de la topología completa deben insertarse aquí en la Wiki final. Las evidencias de conectividad y funcionamiento de servicios ya se incluyen en la sección 9.)*

---

## 9. Evaluación de la comunicación

Se utilizaron tres herramientas de diagnóstico disponibles en Cisco Packet Tracer, ejecutadas desde PC0:

1. **Ping (ICMP):**
   - Hacia el gateway de la LAN (192.168.0.1): 4 paquetes enviados, 4 recibidos, 0% de pérdida, tiempos <1 ms, TTL=255 — conectividad local confirmada (Evidencia 1).
   - Hacia el Router 12 (200.10.10.1): 4 paquetes enviados, 3 recibidos, 1 perdido (25% de pérdida — la primera solicitud expiró por resolución ARP inicial, comportamiento esperado en Packet Tracer), tiempos entre 1 ms y 14 ms, TTL=254 — conectividad hacia la red intermedia confirmada (Evidencia 2).
   - Hacia el servidor de Netflix (172.16.0.10): 4 paquetes enviados, 3 recibidos, 1 perdido (25%, mismo comportamiento de ARP inicial), tiempos de 1 ms, TTL=126 — conectividad de extremo a extremo hasta el data center simulado de Netflix confirmada (Evidencia 3).
2. **Modo Simulación:** se rastreó el PDU generado por el navegador desde el PC, observando su encapsulamiento en cada capa (aplicación → transporte → red → enlace) y su desencapsulamiento en cada salto hasta llegar al servidor. Durante esta prueba se detectó y corrigió la incidencia del Router 12 documentada en el Acta 2.
3. **Web Browser:** se ingresó `www.netflix.com` en el navegador simulado del PC. La página cargó exitosamente mostrando el mensaje "Bienvenido a Netflix - Comunicación Exitosa" (Evidencia 4), confirmando la resolución DNS y la entrega del contenido HTTP. Adicionalmente se verificó la resolución DNS de forma explícita con `nslookup www.netflix.com` desde la línea de comandos de PC0, que devolvió correctamente la IP 172.16.0.10 (Evidencia 6).

**Resultado de la evaluación:** las tres pruebas confirman que la solución funciona correctamente de extremo a extremo: el Ping validó conectividad IP hacia cada segmento de la red (LAN, Router 12 y servidor Netflix), el modo Simulación permitió visualizar el encapsulamiento por capas y detectar/corregir la incidencia del Router 12, y el Web Browser junto con `nslookup` confirmaron que DHCP, DNS, enrutamiento IP y el servicio HTTP funcionan correctamente en la topología propuesta para la familia Smith.

### 9.1 Pruebas repetidas desde el Smartphone (validación del segmento inalámbrico)

Para confirmar que la conectividad no dependía únicamente del segmento cableado, las mismas pruebas se repitieron desde Smartphone0 (conectado por Wi-Fi al router doméstico, IP 192.168.0.100):

- **Ping hacia el gateway (192.168.0.1):** 4 enviados, 4 recibidos, 0% de pérdida, tiempos entre 7 ms y 22 ms (promedio 15 ms), TTL=255.
- **Ping hacia Router 12 (200.10.10.1):** 4 enviados, 3 recibidos, 1 perdido (25%, primera solicitud expiró por ARP), tiempos entre 16 ms y 20 ms (promedio 18 ms), TTL=254.
- **Ping hacia el servidor Netflix (172.16.0.10):** 4 enviados, 3 recibidos, 1 perdido (25%, mismo comportamiento de ARP inicial), tiempos entre 4 ms y 32 ms (promedio 19 ms), TTL=126.
- **Web Browser:** se ingresó `www.netflix.com` desde el navegador del smartphone y la página cargó exitosamente con el mismo mensaje "Bienvenido a Netflix - Comunicación Exitosa" obtenido en el PC.

Estos resultados confirman que tanto el dispositivo cableado (PC0) como el dispositivo inalámbrico (Smartphone0) de la familia Smith logran comunicación exitosa de extremo a extremo con el servicio de Netflix, cumpliendo así el objetivo planteado en la pregunta guía del reto (ver sección 1).

---

## 10. Desafíos encontrados

- **Fallo del Router 12 durante el modo Simulación:** al ejecutar las pruebas en modo Simulación, se detectó un fallo en la configuración del Router 12 de la topología. Mariana Tirado Burbano identificó la incidencia durante la ejecución de las pruebas de validación; Juan Sebastián Gonzales Walteros determinó la causa y aplicó el ajuste de configuración correspondiente. Tras la corrección, la red funcionó correctamente en todas las pruebas posteriores (Ping, modo Simulación y Web Browser), como se documenta en el Acta N.º 2.
- **Pérdida de paquetes en la primera solicitud de Ping hacia cada nuevo destino:** al hacer ping por primera vez hacia el Router 12 (200.10.10.1) y hacia el servidor de Netflix (172.16.0.10), la primera solicitud expiró ("Request timed out") antes de recibir respuesta en los envíos siguientes. Esto corresponde al tiempo que toma la resolución de direcciones (ARP) la primera vez que un dispositivo se comunica con un destino nuevo, y es un comportamiento esperado en Cisco Packet Tracer, no una falla de configuración.
- Fuera de la incidencia del Router 12 y el comportamiento esperado de ARP en el primer ping, el equipo no reportó otros desafíos técnicos relevantes durante el desarrollo del reto.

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

**Enlace de la conversación:** https://claude.ai/share/87648611-adcd-420e-82d4-b014160177c4

**Para qué se usó, específicamente:**
| Uso | Detalle |
|---|---|
| Guion del video de presentación | Se solicitó apoyo para estructurar el guion de 5 minutos en tres bloques (uno por integrante), asegurando que cubriera elementos de red, topología, arquitectura/servicios y evaluación técnica dentro del tiempo asignado. |
| Documentación de la Wiki | Se solicitó apoyo para organizar y redactar el borrador de las secciones de la Wiki (elementos de red, tipos de redes, topologías, arquitectura, servicios DHCP/DNS, modelo OSI/TCP-IP), a partir del enunciado oficial del reto. |
| Actas de reunión | Se solicitó apoyo para dar formato y estructura profesional a las actas de inicio, seguimiento y cierre, a partir de las fechas y hechos reales aportados por el equipo. |
| Depuración de bibliografía | Se solicitó apoyo para revisar la lista de referencias IEEE ya recopilada por el equipo, eliminar fuentes redundantes o no directamente aplicables, y verificar que las citas conservadas incluyeran enlace de acceso. |

**Validación de la respuesta de la IA:** el equipo contrastó las explicaciones técnicas generadas (elementos de red, topologías, DHCP, DNS, modelo OSI/TCP-IP) con el material de clase del profesor Juan Manuel Aranda López King, la documentación oficial de Cisco Networking Academy [1] y la bibliografía citada en la sección de referencias. La configuración final en Packet Tracer —direccionamiento IP, rangos DHCP, registros DNS y topología física— fue definida, implementada y verificada directamente por el equipo, ajustando los textos generados a los resultados reales observados en el laboratorio.

### Otras herramientas de IA

**Gemini (Google):** *Usado para: consultar si era correcto usar un router directamente en el escenario simulado, o cómo se maneja en la vida real la conexión entre los routers de un hogar y un servidor.*

**ChatGPT (OpenAI):** *Usado para: lograr un mejor entendimiento de la actividad asignada y apoyar la organización adecuada del trabajo del equipo.*

*(El equipo debe agregar aquí el enlace o transcripción de las consultas realizadas a Gemini y ChatGPT, si la guía de la actividad lo exige, siguiendo el mismo formato usado para Claude.)*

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
[6] J. M. Aranda López King, "Material de clase — Fundamentos de Redes y Comunicación de Datos," Redes y Comunicaciones, 2026; complementado con A. S. Tanenbaum y D. J. Wetherall, *Redes de Computadoras*, 5.ª ed. México: Pearson Educación, 2012.

**Declaración de uso de IA:**
[7] Anthropic, "Claude (AI Assistant)," San Francisco, CA, USA, 2024. [Software]. Disponible en: https://claude.ai

*(Ver la lista completa y numerada en `Referencias_IEEE_Laboratorio_Redes.md` para todas las fuentes citadas, incluyendo las de la sección de servicios, plataforma de trabajo y ética del uso de IA.)*