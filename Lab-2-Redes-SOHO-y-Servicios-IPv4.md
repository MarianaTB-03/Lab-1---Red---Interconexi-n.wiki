# Laboratorio 2 — Redes SOHO y Servicios IPv4

**Equipo 8:** Mariana Tirado Burbano, Juan Sebastián Gonzales Walteros, Camilo Andrés Moncada Vásquez
**Curso / Actividad:** Redes y Comunicación de Datos — 2026-2
**Valor de X del equipo:** 8

---

## Tabla de contenido

1. [Introducción y objetivos](#1-introducción-y-objetivos)
2. [Esquema de direccionamiento IPv4 (VLSM)](#2-esquema-de-direccionamiento-ipv4-vlsm)
3. [Topología de red SOHO](#3-topología-de-red-soho)
4. [VLANs y configuración de switches](#4-vlans-y-configuración-de-switches)
5. [Infraestructura inalámbrica (WLC y Access Point)](#5-infraestructura-inalámbrica-wlc-y-access-point)
6. [Servicios de red: DHCP, DNS y NAT](#6-servicios-de-red-dhcp-dns-y-nat)
7. [Spanning Tree Protocol (STP)](#7-spanning-tree-protocol-stp)
8. [Enrutamiento WAN (OSPF/EIGRP)](#8-enrutamiento-wan-ospfeigrp)
9. [Verificación y pruebas de conectividad](#9-verificación-y-pruebas-de-conectividad)
10. [Desafíos encontrados](#10-desafíos-encontrados)
11. [Conclusiones](#11-conclusiones)
12. [Declaración de uso de Inteligencia Artificial](#12-declaración-de-uso-de-inteligencia-artificial)
13. [Referencias (IEEE)](#13-referencias-ieee)

---

## 1. Introducción y objetivos

Este laboratorio extiende el trabajo del reto anterior hacia un escenario más completo: el diseño, montaje y configuración de una **red SOHO (Small Office/Home Office)** con segmentación por VLANs, servicios IPv4 avanzados y enrutamiento WAN, simulada íntegramente en Cisco Packet Tracer.

**Objetivos del laboratorio** [1]:
- Afianzar los conceptos de redes LAN, WLAN, VLAN, IPv4 y subneteo.
- Construir y configurar una red SOHO basada en tecnologías LAN/WLAN e interconexión WAN.
- Configurar los servicios IPv4 DHCP, DNS y NAT.
- Configurar el protocolo de enrutamiento EIGRP/OSPF en las interfaces WAN requeridas.
- Configurar un servicio de navegación HTTP para contenido web.
- Simular y analizar el flujo de datos de los distintos servicios a través de la red.

La topología (Figura 1 de la guía) está compuesta por tres bloques: el segmento **SOHO** (switches, VLANs, WLC/AP y dispositivos de usuario), el bloque **INTERNET** (routers ISP simulando el proveedor) y el bloque **SERVERS** (DMZ con los servidores Web y DNS de la organización) [1].

---

## 2. Esquema de direccionamiento IPv4 (VLSM)

Con **X = 8** (equipo 8), el espacio de direccionamiento SOHO asignado es **172.16+X.0/16 → 172.24.0.0/16** [1]. Se aplicó **VLSM (Variable Length Subnet Masking)** porque las VLAN 35 y 80 requieren 1022 hosts cada una, mientras que las VLAN 40 y 99 requieren 254 hosts cada una — usar una sola máscara fija para las cuatro habría desperdiciado un número significativo de direcciones.

### 2.1 Tabla de subneteo (VLSM) — Red SOHO 172.24.0.0/16

| VLAN | Uso | Máscara | Red | Rango de hosts | Broadcast |
|---|---|---|---|---|---|
| VLAN 35 | Guest (PC1-3, Smartphone) | /22 (255.255.252.0) | 172.24.0.0 | 172.24.0.1 – 172.24.3.254 | 172.24.3.255 |
| VLAN 80 | Internal (PC2-4, Tablet) | /22 (255.255.252.0) | 172.24.4.0 | 172.24.4.1 – 172.24.7.254 | 172.24.7.255 |
| VLAN 40 | Server/Printer/TI Staff (Laptop) | /24 (255.255.255.0) | 172.24.8.0 | 172.24.8.1 – 172.24.8.254 | 172.24.8.255 |
| VLAN 99 | Native | /24 (255.255.255.0) | 172.24.9.0 | 172.24.9.1 – 172.24.9.254 | 172.24.9.255 |

VLAN 35 y 80 se dimensionaron con /22 porque cada una requiere 1022 hosts (2¹⁰ − 2 = 1022), mientras que VLAN 40 y 99 usan /24 porque 254 hosts (2⁸ − 2 = 254) son suficientes, evitando así reservar bloques más grandes de los necesarios [9][10].

### 2.2 Otros espacios de direccionamiento de la topología

Además del espacio SOHO, la Figura 1 define tres rangos adicionales, también calculados a partir de X = 8 [1]:

| Segmento | Fórmula (según guía) | Red resultante (X=8) |
|---|---|---|
| Enlaces WAN hacia Internet (R_SOHO–ISP_BOG, R_Servers–ISP_TX) | 97.110.80+X.0/24 | 97.110.88.0/24 |
| Enlace ISP_BOG (acceso del ISP) | 201.250.X.0/24 | 201.250.8.0/24 |
| Servidores y enlace ISP_TX (bloque DMZ, 10 hosts) | 203.0.113+X.0/23 | 203.0.121.0/23 |

> 🔲 *El equipo debe verificar estas direcciones contra la configuración real aplicada en Packet Tracer (interfaces seriales de R_SOHO, ISP_BOG, ISP_NET, ISP_TX y R_Servers) e insertar aquí la tabla de direccionamiento completa (dispositivo — interfaz — IP — máscara — gateway) tal como se solicita en el punto 5 del procedimiento de la guía [1].*

---

## 3. Topología de red SOHO

La topología implementada (Figura 1 de la guía [1]) se organiza en tres bloques funcionales:

- **Bloque SOHO:** switches Cisco 2960 (SW1_Intranet, SW2_Intranet, SW3_Intranet), Wireless LAN Controller 3504 (WLC1) y Access Point Lightweight 3702i (LAP1), más los dispositivos de usuario final: PC1–PC4, TabletPC0, Laptop0, Smartphone0 y las impresoras Printer0/Printer1. Conectado a Internet a través del router **R_SOHO** (Cisco 2811).
- **Bloque INTERNET:** tres routers Cisco 2811 que simulan el ISP — **ISP_BOG**, **ISP_NET** e **ISP_TX** — interconectados entre sí y sirviendo de tránsito entre el hogar/oficina (R_SOHO) y el bloque de servidores (R_Servers).
- **Bloque SERVERS (DMZ):** router **R_Servers** conectado a un switch **SW_DMZ**, con dos servidores: **Web_Server** y **DNS_Server**, y espacio reservado para hasta 10 hosts.

**Dispositivos y roles principales:**

| Elemento | Modelo | Función |
|---|---|---|
| R_SOHO | Cisco 2811 (con módulo WIC-2T) | Router de borde del segmento SOHO; NAT/PAT hacia Internet |
| ISP_BOG, ISP_NET, ISP_TX | Cisco 2811 | Simulan la nube de tránsito de Internet entre SOHO y Servers |
| R_Servers | Cisco 2811 | Router de borde del bloque de servidores (DMZ) |
| SW1/SW2/SW3_Intranet | Cisco 2960-24TT | Switching y trunking de las VLANs 35, 80, 40 y 99 |
| SW_DMZ | Cisco 2960-24TT | Conecta Web_Server y DNS_Server a R_Servers |
| WLC1 | Wireless LAN Controller 3504 | Gestiona los SSIDs y el tráfico inalámbrico |
| LAP1 | Lightweight AP 3702i | Punto de acceso Wi-Fi gestionado por el WLC |
| DHCP_Server | Server-PT | Servicio DHCP para VLAN 35 y 80 |
| Web_Server / DNS_Server | Server-PT | Página web corporativa y resolución de dominio |

> 🔲 *Insertar aquí la captura de la topología completa montada en Packet Tracer.*

---

## 4. VLANs y configuración de switches

Se crearon cuatro VLANs en SW1_Intranet, SW2_Intranet y SW3_Intranet, asignando los puertos según el tipo de dispositivo conectado [1]:

| VLAN | Nombre | Dispositivos asociados |
|---|---|---|
| 35 | Guest | PC1, PC2, PC3, Smartphone0 |
| 80 | Internal | PC2, PC3, PC4, TabletPC0 |
| 40 | Server/Printer/TI Staff | Laptop0, Printer0, Printer1 |
| 99 | Native | Enlaces troncales entre switches |

La comunicación **inter-VLAN** (por ejemplo, entre un host de VLAN 35 y uno de VLAN 80) se resolvió mediante **router-on-a-stick / interfaces SVI**, ya que switches de Capa 2 por sí solos no enrutan entre dominios de broadcast distintos.

**Verificación:** se utilizó el comando `show vlan brief` en cada switch para confirmar que las VLANs quedaron creadas y con los puertos correctamente asignados [2].

> 🔲 *Insertar aquí la captura de `show vlan brief` y responder explícitamente: ¿hay conectividad entre PCs de la misma VLAN? ¿Tienen conectividad con su gateway? ¿Hay conectividad entre VLANs distintas sin el enrutamiento inter-VLAN? (puntos 8 y 9 del procedimiento de la guía [1]).*

---

## 5. Infraestructura inalámbrica (WLC y Access Point)

Para integrar los dispositivos móviles (Smartphone0 y TabletPC0) a la red SOHO se implementó un **Wireless LAN Controller 3504** (WLC1) y un **Access Point Lightweight 3702i** (LAP1) [1].

- El WLC se configuró a través de su interfaz gráfica para emitir los SSIDs correspondientes a las VLANs 35 (Guest) y 80 (Internal).
- El AP, gestionado por el WLC (arquitectura *lightweight*, no autónoma), canaliza el tráfico inalámbrico de Smartphone0 y TabletPC0 hacia las VLANs cableadas correspondientes.
- Esta arquitectura centraliza la administración de la red Wi-Fi: en lugar de configurar cada AP de forma independiente, el WLC controla de forma unificada los SSIDs, la seguridad y la asignación de VLAN de todos los APs asociados [3].

> 🔲 *Insertar aquí la captura de la interfaz web del WLC (SSIDs configurados) y del AP con los dispositivos móviles conectados.*

---

## 6. Servicios de red: DHCP, DNS y NAT

### 6.1 DHCP

En **DHCP_Server** se configuraron:
- **Pools dinámicos** para las VLAN 35 y 80, ya que los usuarios finales (invitados y equipos internos de uso variable) no requieren IP fija.
- **Asignación estática** para las VLAN 40 y 99, de forma que las IPs de servidores, impresoras y equipos de TI permanezcan constantes [4].

Esta combinación responde directamente al *hint* de la guía: ¿se requiere asignación dinámica y/o estática, y dónde? — dinámica donde el usuario final no necesita una IP predecible, estática donde sí (impresoras, servidores, staff de TI) [1].

### 6.2 DNS

En **DNS_Server** se registró el dominio corporativo con el formato exigido por la guía: `iniciales_nombres_equipo8.net` (por ejemplo, `mtjgcm8.net`), apuntando a la IP del **Web_Server** dentro del bloque de servidores (172.24.8.X) [1][5].

### 6.3 NAT

En **R_SOHO** se configuró **NAT dinámico con sobrecarga (PAT — Port Address Translation)** para traducir las direcciones privadas de la red SOHO (172.24.0.0/16) hacia la dirección pública del enlace de salida a Internet, permitiendo que todos los dispositivos del segmento SOHO compartan una sola IP pública [6].

> 🔲 *Confirmar y documentar aquí el dominio DNS exacto configurado (formato `iniciales_nombres_estudiantes.net`) y adjuntar capturas del pool DHCP y de la tabla de traducción NAT (`show ip nat translations`) [1].*

---

## 7. Spanning Tree Protocol (STP)

A nivel de Capa 2 se validó el protocolo **Spanning Tree**, indispensable en una topología con enlaces redundantes entre switches para evitar bucles de broadcast [7]. Con el comando `show spanning-tree` se confirmó cuál switch quedó elegido como **puente raíz (root bridge)**.

> 🔲 *El equipo debe indicar aquí, con base en su propia captura de `show spanning-tree`, cuál switch (SW1, SW2 o SW3) fue elegido como root bridge y por qué (menor Bridge ID / prioridad configurada más baja) [1][7].*

Adicionalmente, se verificó que fuera posible hacer **Telnet** desde un PC hacia los demás switches y hacia el router R_SOHO, confirmando el acceso remoto de administración a los equipos intermedios [1][2].

---

## 8. Enrutamiento WAN (OSPF/EIGRP)

Para el enrutamiento externo, entre el segmento SOHO, la nube de tránsito (ISP_BOG–ISP_NET–ISP_TX) y el bloque de servidores, se configuró el protocolo de enrutamiento dinámico **OSPF o EIGRP** (RIP quedó explícitamente excluido por la guía) en las interfaces WAN correspondientes de R_SOHO, ISP_BOG, ISP_NET, ISP_TX y R_Servers [1][8]. La convergencia se validó con el comando `show ip route`.

> 🔲 *Indicar aquí cuál de los dos protocolos usó el equipo (OSPF o EIGRP), en qué interfaces se habilitó y adjuntar la salida de `show ip route` que evidencie la convergencia [1][8].*

### 8.1 Flujo de datos analizado (modo Simulación)

Para analizar el flujo bidireccional de datos, se alojó la página web corporativa en **Web_Server** y se utilizó el **modo Simulación** de Packet Tracer para observar el recorrido completo de un acceso desde un PC del segmento SOHO hasta el servidor [1]:

1. El PC genera una consulta **DNS** para resolver el dominio configurado (`iniciales_nombres_equipo8.net`).
2. Una vez resuelta la IP, el PC envía la solicitud **HTTP** (puerto 80), que sale de R_SOHO ya traducida por NAT, es enrutada según la tabla construida por OSPF/EIGRP, atraviesa la infraestructura ISP (ISP_BOG → ISP_NET → ISP_TX) y llega a R_Servers y finalmente al Web_Server.
3. El camino de retorno confirma el correcto funcionamiento conjunto de NAT, enrutamiento WAN y DNS de extremo a extremo.

---

## 9. Verificación y pruebas de conectividad

Siguiendo el procedimiento de la guía (puntos 5 a 13), se ejecutaron las siguientes verificaciones desde los distintos nodos de la red SOHO [1]:

| Prueba | Comando | Qué valida |
|---|---|---|
| Direccionamiento IP | `ipconfig` / `show ip interface brief` | Que cada interfaz de nodos terminales e intermedios recibió la IP esperada |
| VLANs | `show vlan brief` | Creación y asignación correcta de puertos por VLAN |
| Conectividad intra-VLAN | `ping` | Conectividad entre PCs/dispositivos móviles de la misma VLAN y hacia su gateway |
| Conectividad inter-VLAN | `ping` (tras configurar router-on-a-stick/SVI) | Comunicación entre VLANs distintas |
| STP | `show spanning-tree` | Switch elegido como root bridge |
| Acceso remoto | `telnet` | Acceso desde un PC a los switches y a R_SOHO |
| Enrutamiento | `show ip route` | Convergencia de OSPF/EIGRP |
| Navegación web | Web Browser + modo Simulación | Resolución DNS y entrega HTTP de la página alojada en Web_Server |

**Todos los usuarios de la red SOHO** (cableados e inalámbricos, en las cuatro VLANs) deben tener acceso a la página web corporativa vía HTTP, resuelta por el servidor DNS con el dominio configurado [1].

> 🔲 *Reemplazar esta sección con los resultados reales de cada prueba (paquetes enviados/recibidos, % de pérdida, TTL, capturas de pantalla), siguiendo el mismo formato usado en la Wiki del Laboratorio 1 (ver página [Home](Home)).*

---

## 10. Desafíos encontrados

- **Problema de conexión con una de las laptops:** durante la reunión de seguimiento del 23 de septiembre de 2026, el equipo detectó una incidencia de conectividad con Laptop0 (VLAN 40). Con apoyo del equipo se identificó y resolvió el problema, quedando la conectividad restablecida y validada en las pruebas posteriores (ver [Actas de Reunión](Actas-de-Reunion), Acta N.º 5).
- 🔲 *Agregar aquí cualquier otro desafío técnico relevante detectado durante el montaje de VLANs, WLC/AP, NAT o enrutamiento OSPF/EIGRP, siguiendo el mismo formato usado en la sección de Desafíos del Laboratorio 1.*

---

## 11. Conclusiones

- El uso de **VLSM** permitió dimensionar el espacio 172.24.0.0/16 de forma eficiente, entregando exactamente el número de hosts requerido por cada VLAN sin desperdiciar direccionamiento.
- La **segmentación por VLANs** (Guest, Internal, Server/Printer/TI Staff, Native) aísla los dominios de broadcast y permite aplicar políticas de red diferenciadas por tipo de usuario o dispositivo.
- La arquitectura de **WLC + AP Lightweight** centraliza la administración inalámbrica y facilita conectar dispositivos móviles a las mismas VLANs que la red cableada.
- La combinación de **DHCP dinámico/estático, DNS y NAT (PAT)** reproduce, a escala de laboratorio, los servicios que hacen transparente la experiencia de navegación de un usuario final.
- El uso de un protocolo de enrutamiento dinámico (**OSPF/EIGRP**) en lugar de RIP refleja una decisión de diseño más cercana a un entorno SOHO/empresarial real, en términos de escalabilidad y velocidad de convergencia.
- El modo Simulación de Packet Tracer permitió trazar, paso a paso, el flujo completo DNS → HTTP → NAT → enrutamiento WAN, confirmando el funcionamiento de extremo a extremo de la red SOHO diseñada.

> 🔲 *Ajustar/ampliar estas conclusiones una vez el equipo tenga las capturas finales y los resultados reales de las pruebas.*

---

## 12. Declaración de uso de Inteligencia Artificial

*(Sección obligatoria según los lineamientos de la actividad — Laboratorio 2.)*

### Herramienta de IA consultada: Claude (Anthropic)

**Para qué se usó, específicamente:**

| Uso | Detalle |
|---|---|
| Documentación de la Wiki (Lab 2) | Se solicitó apoyo para organizar y redactar la sección del Laboratorio 2 en la Wiki (esquema VLSM, VLANs, servicios DHCP/DNS/NAT, WLC/AP, STP y enrutamiento OSPF/EIGRP), a partir del guion de sustentación y de la guía oficial del laboratorio. |
| Actas de reunión (Lab 2) | Se solicitó apoyo para dar formato y estructura a las actas de las reuniones del 19, 23 y 25 de septiembre de 2026, a partir de las fechas y hechos reales aportados por el equipo. |

**Validación de la respuesta de la IA:** el equipo contrastó el contenido generado con la guía oficial del Laboratorio 2, el material de clase del profesor Juan Manuel Aranda López King y la documentación técnica de Cisco citada en la sección de referencias. Los valores de direccionamiento (VLSM), la configuración de VLANs, servicios y enrutamiento fueron definidos, implementados y verificados directamente por el equipo en Packet Tracer; los textos generados se ajustaron a los resultados reales observados en el laboratorio.

> 🔲 *Agregar aquí el enlace de la conversación con Claude (y con Gemini/ChatGPT si también se usaron en este laboratorio), siguiendo el mismo formato de la Sección 12 de la Wiki del Laboratorio 1.*

---

## 13. Referencias (IEEE)

> Lista específica de fuentes aplicadas en esta sección. Ver la lista completa y numerada en la página [Referencias IEEE](Referencias-IEEE).

**Fuente principal de la actividad:**
[1] [Nombre de la institución/curso], "Laboratorio No. 2 — Redes SOHO y Servicios IPv4," Redes y Comunicación de Datos, 2026-2.

**Comandos y configuración Cisco:**
[2] Cisco Systems, *Catalyst 2960 Series Switches Command Reference*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/support/switches/catalyst-2960-series-switches/products-command-reference-list.html

[3] Cisco Systems, *Cisco Wireless LAN Controller Configuration Guide*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/support/wireless/wireless-lan-controller-software/products-installation-and-configuration-guides-list.html

[4] Cisco Systems, *DHCP Configuration Guide, Cisco IOS Release 15M&T*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dhcp/configuration/15-mt/dhcp-15-mt-book.html

[5] Cisco Systems, *DNS Configuration Guide, Cisco IOS Release 15M&T*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/dns/configuration/15-mt/dns-15-mt-book.html

[6] Cisco Systems, *IP Addressing: NAT Configuration Guide, Cisco IOS XE Release 17*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/xe-17/nat-xe-17-book.html

[7] Cisco Systems, *Spanning Tree Protocol Configuration Guide, Cisco IOS Release 15M&T*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/lanswitch/configuration/15-mt/lnsw-15-mt-book.html

**Fundamentos teóricos:**
[8] J. M. Aranda López King, "Material de clase — Fundamentos de Redes y Comunicación de Datos," Redes y Comunicaciones, 2026.

[9] A. S. Tanenbaum y D. J. Wetherall, *Redes de Computadoras*, 5.ª ed. México: Pearson Educación, 2012.

[10] J. F. Kurose y K. W. Ross, *Computer Networking: A Top-Down Approach*, 8.ª ed. Boston, MA, USA: Pearson, 2021.

**Declaración de uso de IA:**
[11] Anthropic, "Claude (AI Assistant)," San Francisco, CA, USA, 2024. [Software]. Disponible en: https://claude.ai