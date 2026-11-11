# Proyecto Final — Diseño e Implementación de una Red Empresarial

**Equipo 8:** Mariana Tirado Burbano, Juan Sebastián Gonzales Walteros, Camilo Andrés Moncada Vásquez
**Curso / Actividad:** Redes y Comunicación de Datos — 2026-2
**Valor de X del equipo:** 8

---

## Tabla de contenido

1. [Introducción y objetivos](#1-introducción-y-objetivos)
2. [Esquema de direccionamiento IPv4 e IPv6](#2-esquema-de-direccionamiento-ipv4-e-ipv6)
3. [Topología de red empresarial](#3-topología-de-red-empresarial)
4. [VLANs, trunks y Multilayer Switch](#4-vlans-trunks-y-multilayer-switch)
5. [Servicios de red: DHCP/DHCPv6, DNS y HTTP](#5-servicios-de-red-dhcpdhcpv6-dns-y-http)
6. [Filtros de paquetes (ACLs)](#6-filtros-de-paquetes-acls)
7. [Enrutamiento: OSPFv2, EIGRP y redistribución](#7-enrutamiento-ospfv2-eigrp-y-redistribución)
8. [Migración IPv6 y VPN IPsec](#8-migración-ipv6-y-vpn-ipsec)
9. [Gestión de red con SNMP](#9-gestión-de-red-con-snmp)
10. [Solución Employee Tracker](#10-solución-employee-tracker)
11. [Servicios adicionales](#11-servicios-adicionales)
12. [Verificación y resultados](#12-verificación-y-resultados)
13. [Retos encontrados](#13-retos-encontrados)
14. [Conclusiones y recomendaciones](#14-conclusiones-y-recomendaciones)
15. [Roles y contribuciones por integrante](#15-roles-y-contribuciones-por-integrante)
16. [Declaración de uso de Inteligencia Artificial](#16-declaración-de-uso-de-inteligencia-artificial)
17. [Referencias (IEEE)](#17-referencias-ieee)

---

## 1. Introducción y objetivos

Este proyecto integra lo aprendido en los laboratorios anteriores en una **red empresarial** con dos sedes (**Intranet Bogotá** y **Intranet Madrid**), una **DMZ IPv6** con servidores y una **INTERNET** implementada completamente en IPv4 con routers ISP (ISP_BOG, ISP_NET, ISP_FL, ISP_ESP), simulada en Cisco Packet Tracer [1][7].

**Objetivos** [1]:
- Diseñar un esquema de direccionamiento IPv4 e IPv6 para la topología.
- Configurar servicios (DHCP/DHCPv6, DNS, HTTP/HTTPS), ACLs, enrutamiento (OSPF/EIGRP) y redistribución.
- Implementar migración IPv6 sobre INTERNET IPv4 y VPN IPsec entre las intranets.
- Configurar SNMP y desarrollar la solución **Employee Tracker** con sockets TCP.
- Evaluar los resultados y documentar el proceso.

---

## 2. Esquema de direccionamiento IPv4 e IPv6

La tabla de direccionamiento se llenó de manera comunitaria entre los tres integrantes. Con **X = 8**, los espacios asignados por la guía son [1]:

| Segmento | Fórmula (guía) | Resultado (X=8) |
|---|---|---|
| INTERNET (IPv4) | 86.106.76+X.0/24 | 86.106.84.0/24 |
| Intranet BOG (IPv6) | 2001:1200:EA1X::/48 | 2001:1200:EA18::/48 |
| DMZ y enlaces ISP_BOG (IPv6) | 2001:1200:EC1X::/48 | 2001:1200:EC18::/48 |
| Loopback (IPv6) | 2001:1200:ED1X::/48 | 2001:1200:ED18::/48 |
| Intranet MAD (IPv6) | 2001:1200:EB2X::/48 | 2001:1200:EB28::/48 |
| Enlace ISP_ESP (IPv6) | 2001:1200:ED2X::/48 | 2001:1200:ED28::/48 |

### 2.1 Criterio de subneteo

**Criterio aplicado:** cada VLAN recibe un prefijo /64 dentro del /48 de su intranet, y el **ID de la VLAN se usa como cuarto bloque** de la dirección (VLAN 10 → `:10::/64`, VLAN 20 → `:20::/64`, VLAN 30 → `:30::/64`, VLAN 99 → `:99::/64`). Así el número de VLAN se identifica a simple vista en cualquier dirección.

### 2.2 Tablas de direccionamiento

#### Intranet Bogotá (2001:1200:EA18::/48)

| Subred / VLAN | ID VLAN | Prefijo | Rango asignable | Dispositivos |
|---|---|---|---|---|
| Guest | 10 | 2001:1200:EA18:10::/64 | ::1 – ::FFFF | PC1, PC3 |
| Internal | 20 | 2001:1200:EA18:20::/64 | ::1 – ::FFFF | PC2, PC4 |
| Server & Printers | 30 | 2001:1200:EA18:30::/64 | ::1 – ::FFFF | DHCP_Server, Printer0, Printer1 |
| Native | 99 | 2001:1200:EA18:99::/64 | ::1 – ::FFFF | SW1_Intranet, SW2_Intranet, SW3_Intranet |

#### Intranet Madrid (2001:1200:EB28::/48)

| Subred / VLAN | ID VLAN | Prefijo | Rango asignable | Dispositivos |
|---|---|---|---|---|
| Guest | 10 | 2001:1200:EB28:10::/64 | ::1 – ::FFFF | PC5, PC8 |
| Internal | 20 | 2001:1200:EB28:20::/64 | ::1 – ::FFFF | PC6, PC7 (Tracker Dashboard) |
| Server & Printers | 30 | 2001:1200:EB28:30::/64 | ::1 – ::FFFF | Printer2, Printer3 |
| Native | 99 | 2001:1200:EB28:99::/64 | ::1 – ::FFFF | MLS_MAD (Multilayer Switch 3650-24PS), SW4_Intranet, SW5_Intranet |
| Enlace R2_ESP ↔ MLS_MAD | N/A (L3) | 2001:1200:ED28::/48 (interfaces /64) | ::1 – ::FFFF | R2_ESP Fa0/0 (2001:1200:ED28::1/64) y MLS_MAD Fa0/1 (2001:1200:ED28::2/64) |

#### DMZ IPv6 (2001:1200:EC18:1::/64)

| Dispositivo | Dirección |
|---|---|
| R1_BOG Fa0/0 (gateway de la DMZ) | 2001:1200:EC18:1::1/64 |
| DNS_Server | 2001:1200:EC18:1::2/64 |
| WEB_Server | 2001:1200:EC18:1::3/64 |
| Tracker_Server (Tracker Relay) | 2001:1200:EC18:1::4/64 |

#### INTERNET IPv4 (86.106.84.0/24, enlaces punto a punto /30)

| Extremo A | Cable | Extremo B | Subred | IP extremo A | IP extremo B |
|---|---|---|---|---|---|
| R1_BOG | Se0/2/0 ↔ Se0/2/1 | ISP_BOG | 86.106.84.0/30 | 86.106.84.1 | 86.106.84.2 |
| ISP_BOG | Se0/2/0 ↔ Se0/2/0 | ISP_NET | 86.106.84.4/30 | 86.106.84.5 | 86.106.84.6 |
| ISP_NET | Se0/0/0 ↔ Se0/2/0 | ISP_ESP | 86.106.84.8/30 | 86.106.84.9 | 86.106.84.10 |
| ISP_NET | Se0/2/1 ↔ Se0/2/0 | ISP_FL | 86.106.84.12/30 | 86.106.84.13 | 86.106.84.14 |
| ISP_BOG | Se0/0/0 ↔ Se0/2/1 | ISP_FL | 86.106.84.16/30 | 86.106.84.17 | 86.106.84.18 |
| ISP_FL | Se0/0/0 ↔ Se0/2/1 | ISP_ESP | 86.106.84.20/30 | 86.106.84.21 | 86.106.84.22 |
| ISP_ESP | Se0/0/0 ↔ Se0/2/0 | R2_ESP | 86.106.84.24/30 | 86.106.84.25 | 86.106.84.26 |

Se usaron máscaras /30 porque cada enlace serial necesita solo 2 direcciones útiles (2² − 2 = 2), lo que evita desperdiciar espacio del /24 asignado [9][10].

#### Gateways por VLAN
Como gateway de cada VLAN se usó la primera dirección del rango asignable (`::1`) de su prefijo. En Bogotá lo presta **R1_BOG** (subinterfaces Fa0/1.10, Fa0/1.20 y Fa0/1.30) y en Madrid el **Multilayer Switch 3650, MLS_MAD** (SVI de cada VLAN).

| Intranet | VLAN | Gateway | Dispositivo que lo presta |
|---|---|---|---|
| Bogotá | 10 (Guest) | 2001:1200:EA18:10::1 | R1_BOG (Fa0/1.10) |
| Bogotá | 20 (Internal) | 2001:1200:EA18:20::1 | R1_BOG (Fa0/1.20) |
| Bogotá | 30 (Server & Printers) | 2001:1200:EA18:30::1 | R1_BOG (Fa0/1.30) |
| Madrid | 10 (Guest) | 2001:1200:EB28:10::1 | MLS_MAD (Multilayer Switch 3650) |
| Madrid | 20 (Internal) | 2001:1200:EB28:20::1 | MLS_MAD (Multilayer Switch 3650) |
| Madrid | 30 (Server & Printers) | 2001:1200:EB28:30::1 | MLS_MAD (Multilayer Switch 3650) |
| DMZ | — | 2001:1200:EC18:1::1 | R1_BOG (Fa0/0) |

La VLAN 99 (Native) solo transporta tráfico nativo y de administración de los switches, por lo que no necesita gateway de usuarios.

#### Configuración de los PCs de Madrid (IPv6 y DNS)

| PC | VLAN | IPv6 | Gateway IPv6 | DNS IPv6 |
|---|---|---|---|---|
| PC5 | 10 (Guest) | configuración original | — | 2001:1200:EC18:1::2 |
| PC6 | 20 (Internal) | 2001:1200:EB28:20::11 | 2001:1200:EB28:20::1 | 2001:1200:EC18:1::2 |
| PC7 | 20 (Internal) | configuración original | — | 2001:1200:EC18:1::2 |
| PC8 | 10 (Guest) | 2001:1200:EB28:10::11 | 2001:1200:EB28:10::1 | 2001:1200:EC18:1::2 |

#### IPv4 de gestión (SNMP)
Para la gestión SNMP, cada VLAN de usuarios tiene además una red IPv4 de gestión, con el gateway en `.1`:

| Intranet | VLAN | Red IPv4 de gestión | Gateway (dispositivo) | PCs |
|---|---|---|---|---|
| Bogotá | 10 (Guest) | 192.168.10.0/24 | 192.168.10.1 (R1_BOG, Fa0/1.10) | PC1: 192.168.10.10 |
| Bogotá | 20 (Internal) | 192.168.20.0/24 | 192.168.20.1 (R1_BOG, Fa0/1.20) | PC4: 192.168.20.10 |
| Madrid | 10 (Guest) | 192.168.31.0/24 | 192.168.31.1 (MLS_MAD, Vlan10) | PC5: 192.168.31.10; PC8: 192.168.31.11 |
| Madrid | 20 (Internal) | 192.168.30.0/24 | 192.168.30.1 (MLS_MAD, Vlan20) | PC7: 192.168.30.10; PC6: 192.168.30.11 |

---

## 3. Topología de red empresarial

| Bloque | Dispositivos |
|---|---|
| Intranet BOG | R1_BOG (borde), SW1_Intranet, SW2_Intranet, SW3_Intranet (2960), DHCP_Server, PC1–PC4, Printer0/1, Beacon Employee (Tracker App en PC4) |
| DMZ (IPv6) | SW_DMZ, WEB_Server, DNS_Server, Tracker_Server (Tracker Relay) |
| INTERNET (IPv4) | ISP_BOG, ISP_NET, ISP_FL, ISP_ESP (2811); EIGRP en un tramo y OSPFv2 en otro, según la Figura 1 |
| Intranet MAD | R2_ESP (2811, borde), Multilayer Switch 3650-24PS (MLS_MAD), SW4/SW5_Intranet (2960), PC5–PC8 (Tracker Dashboard en PC7), Printer2/3 |

Se usaron routers **2811**, switches **2960** y **Multilayer Switch 3650** en Madrid [1].

Esquema simplificado de la Figura 1 (línea continua = enlace; línea punteada = enlace redundante entre switches):

```mermaid
graph TB
  subgraph BOG["Intranet Bogotá (IPv6)"]
    SW1_Intranet --- SW2_Intranet
    SW1_Intranet --- SW3_Intranet
    SW2_Intranet -.- SW3_Intranet
  end
  subgraph DMZ["DMZ (IPv6)"]
    SW_DMZ --- WEB_Server
    SW_DMZ --- DNS_Server
    SW_DMZ --- Tracker_Server
  end
  subgraph INET["INTERNET (IPv4)"]
    ISP_BOG --- ISP_NET
    ISP_NET --- ISP_ESP
    ISP_NET --- ISP_FL
    ISP_BOG --- ISP_FL
    ISP_FL --- ISP_ESP
  end
  subgraph MAD["Intranet Madrid (IPv6)"]
    MLSW["MLS_MAD (Multilayer Switch 3650)"] --- SW4_Intranet
    MLSW --- SW5_Intranet
    SW4_Intranet -.- SW5_Intranet
  end
  SW1_Intranet --- R1_BOG
  R1_BOG --- SW_DMZ
  R1_BOG --- ISP_BOG
  ISP_ESP --- R2_ESP
  R2_ESP --- MLSW
```

---

## 4. VLANs, trunks y Multilayer Switch

- VLANs en ambas intranets: **10 (Guest), 20 (Internal), 30 (Server & Printers) y 99 (Native)**.
- Enlaces **trunk IEEE 802.1Q** entre switches, con VLAN nativa 99 [2].
- En Madrid, el **Multilayer Switch (L3)** realiza el enrutamiento inter-VLAN mediante SVIs, con `ip routing` e `ipv6 unicast-routing`: cada SVI es el gateway de su VLAN (ver 2.2). Un switch de capa 3 enruta entre VLANs sin necesidad de un router externo [8].
- En Bogotá, los switches SW1/SW2/SW3_Intranet son 2960 (capa 2) y no enrutan entre VLANs; por eso el inter-VLAN lo resuelve **R1_BOG** con subinterfaces 802.1Q (Fa0/1.10, Fa0/1.20 y Fa0/1.30, una por VLAN) en la interfaz conectada a SW1_Intranet (*router-on-a-stick*).

**Verificación:** `show vlan brief`, `show interfaces trunk`.

---

## 5. Servicios de red: DHCP/DHCPv6, DNS y HTTP

- **Método de asignación:** dinámico para las VLAN 10 (Guest) y 20 (Internal), porque los usuarios finales no necesitan una dirección predecible; estático para la VLAN 30 (Server & Printers) y la VLAN 99 (equipos de red), donde la dirección debe ser fija para que los servicios y la administración siempre las encuentren [3].
- **IPv6:** las intranets son solo IPv6, así que la asignación dinámica se apoya en el DHCP_Server (DHCPv6). R1_BOG usa `ipv6 nd other-config-flag` (agregado en la subinterfaz Fa0/1.30), que indica a los hosts que obtengan la configuración adicional (por ejemplo, el DNS) por DHCPv6 sin estado (*stateless*).
- **Dónde:** el servidor **DHCP_Server** está en la VLAN 30 de Bogotá. La topología no tiene un servidor DHCP en Madrid: PC6 y PC8 se configuraron con IPv6 estática (ver 2.2) y PC5 y PC7 conservan su configuración original.
- **DNS:** dominio `jmc.net` en DNS_Server (2001:1200:EC18:1::2), con un registro AAAA que apunta al WEB_Server (2001:1200:EC18:1::3) [4]. Los PCs de Madrid tienen configurado ese DNS IPv6.
- **HTTP/HTTPS:** WEB_Server aloja una página web personalizada en versión compacta (≈ 1 KB), para que atraviese el túnel sin problemas; la página original se conservó como `index_original_backup.html`.

---

## 6. Filtros de paquetes (ACLs)

Requerimientos del enunciado [1], aplicados a los dispositivos de nuestra topología:

| Origen | Dispositivos | Acceso permitido al WEB_Server |
|---|---|---|
| Bogotá – usuarios de la empresa (VLAN 20) | PC2, PC4 | Solo HTTPS (443) |
| Bogotá – invitados (VLAN 10) | PC1, PC3 | HTTP (80) |
| Madrid – invitados (VLAN 10) | PC5, PC8 | HTTP (80); HTTPS (443) restringido |
| Madrid – usuarios de la empresa (VLAN 20) | PC6, PC7 | Solo HTTPS (443) |

**Servicio:** Access Control Lists (ACL extendidas para IPv6) [5][6].

**Ubicación:** cerca del origen del tráfico y en sentido de entrada (*in*), para descartar lo no permitido antes de que avance por la red. Las reglas filtran por puerto TCP de destino sobre cualquier destino (`any`); el servidor web de interés es WEB_Server (2001:1200:EC18:1::3).
- **Madrid:** ACL `ACL_MAD_WEB_FILTER` en R2_ESP, interfaz Fa0/0 (entrada): los invitados salen solo por el puerto 80 y los usuarios internos solo por el 443.
- **Bogotá:** ACL IPv6 `ACL_BOG_WEB_FILTER` en R1_BOG, aplicada en sentido de entrada (*in*) en las subinterfaces de usuarios (Fa0/1.10, Fa0/1.20 y Fa0/1.30), con el mismo criterio que en Madrid (filtrar cerca del origen): los invitados (VLAN 10) pasan por el puerto 80 y se les deniega el 443; los usuarios internos (VLAN 20) y los de servidores (VLAN 30) pasan por el 443 y se les deniega el 80.

| VLAN de origen | Prefijo | Permitir | Denegar |
|---|---|---|---|
| BOG – Guest (10) | 2001:1200:EA18:10::/64 | TCP 80 | TCP 443 |
| BOG – Internal (20) | 2001:1200:EA18:20::/64 | TCP 443 | TCP 80 |
| BOG – Server & Printers (30) | 2001:1200:EA18:30::/64 | TCP 443 | TCP 80 |
| MAD – Guest (10) | 2001:1200:EB28:10::/64 | TCP 80 | TCP 443 |
| MAD – Internal (20) | 2001:1200:EB28:20::/64 | TCP 443 | TCP 80 |

**Reglas adicionales necesarias** (por la denegación implícita al final de toda ACL):
- **DNS:** permitir UDP 53 hacia DNS_Server (2001:1200:EC18:1::2), porque sin resolución de nombres los usuarios no llegan al dominio de la página.
- **Employee Tracker:** las VLAN 20 deben permitir los puertos TCP del Tracker (5000 hacia Tracker_Server, 2001:1200:EC18:1::4, y 5001 hacia PC7) y su tráfico de retorno; de lo contrario la regla "solo HTTPS" bloquearía la aplicación.
- **SNMP:** la gestión usa las redes IPv4 de gestión y se filtra con ACL propias (ver sección 9).

En Bogotá, `ACL_BOG_WEB_FILTER` cierra con `permit ipv6 any any`, por lo que no bloquea el DNS, el Employee Tracker ni el resto del tráfico.

**ACL de acceso web en R1_BOG** (salida de `show access-lists`, sin contadores):

```
IPv6 access list ACL_BOG_WEB_FILTER
    permit tcp 2001:1200:EA18:10::/64 any eq www
    deny tcp 2001:1200:EA18:10::/64 any eq 443
    permit tcp 2001:1200:EA18:20::/64 any eq 443
    deny tcp 2001:1200:EA18:20::/64 any eq www
    permit tcp 2001:1200:EA18:30::/64 any eq 443
    deny tcp 2001:1200:EA18:30::/64 any eq www
    permit ipv6 any any
```

Los contadores de la prueba muestran que la VLAN de invitados pasó por el puerto 80 (10 coincidencias) y que sus intentos por el 443 se denegaron (204 coincidencias). Las demás ACLs quedan documentadas en los archivos de configuración exportados (sección 12.4).

---

## 7. Enrutamiento: OSPFv2, EIGRP y redistribución

- La Figura 1 divide INTERNET en un tramo con **EIGRP** y otro con **OSPFv2**; RIP/RIPng quedan excluidos [1].
- **Implementación (INTERNET, IPv4):** **EIGRP AS 8** y **OSPFv2 proceso 1, área 0**. ISP_NET corre solo EIGRP, ISP_FL solo OSPF, e ISP_BOG e ISP_ESP corren ambos, por lo que quedan sobre la línea que divide los dos dominios en la Figura 1.

| Router | EIGRP AS 8 (redes 86.106.84.x) | OSPF 1, área 0 (redes 86.106.84.x) | Router-id OSPF |
|---|---|---|---|
| ISP_BOG | 0/30 y 4/30 | 16/30 | 10.0.0.1 |
| ISP_NET | 4/30, 8/30 y 12/30 | — | — |
| ISP_FL | — | 12/30, 16/30 y 20/30 | 10.0.0.3 |
| ISP_ESP | 8/30 y 24/30 | 20/30 | 10.0.0.4 |

- **Rutas por defecto:** R1_BOG hacia 86.106.84.2 (ISP_BOG) y R2_ESP hacia 86.106.84.25 (ISP_ESP).
- Se configuró **redistribución mutua** entre EIGRP y OSPFv2 en **ISP_BOG** e **ISP_ESP**, los routers que pertenecen a ambos dominios, para que todas las redes de INTERNET sean alcanzables desde cualquier router. Sin redistribución, cada dominio solo conocería sus propias rutas.
- **Enrutamiento IPv6:** el enunciado exige OSPFv3 o EIGRPv6, no RIPng [1]. Se usó **OSPFv3 proceso 1, área 0**, que incluye la interfaz `Tunnel0` en R1_BOG (router-id 4.4.4.4) y en R2_ESP (router-id 3.3.3.3); así las rutas IPv6 de cada intranet se intercambian por el túnel.

**Verificación:** `show ip route`, `show ipv6 route`, `show ip ospf neighbor`, `show ip eigrp neighbors`.

---

## 8. Migración IPv6 y VPN IPsec

- **Problema:** la DMZ y las intranets usan IPv6, pero INTERNET es solo IPv4, así que el tráfico IPv6 no puede cruzarla directamente.
- **Migración:** túnel IPv6 sobre IPv4 (`Tunnel0`, modo **ipv6ip**, es decir, protocolo/transporte IPv6/IP) entre R1_BOG y R2_ESP. En ambos routers el origen del túnel es `Serial0/2/0`, con extremos IPv4 86.106.84.1 (R1_BOG) y 86.106.84.26 (R2_ESP), de modo que el tráfico IPv6 atraviesa INTERNET encapsulado dentro de paquetes IPv4 [5][6]. En R1_BOG, `show interfaces tunnel 0` muestra el túnel *up/up*, con origen 86.106.84.1, destino 86.106.84.26, TTL 255 y MTU de transporte de 1476 bytes.
- **Seguridad:** **VPN IPsec** entre R1_BOG y R2_ESP, para proteger el tráfico que viaja entre las intranets por INTERNET [5][6]. En R2_ESP, el peer es R1_BOG (86.106.84.1) con su clave ISAKMP, y el tráfico a proteger se define con la `ACL 100`, en un solo sentido: de 86.106.84.26 hacia 86.106.84.1; en R1_BOG, la `ACL 100` define el sentido contrario (de 86.106.84.1 hacia 86.106.84.26). Los parámetros de IKE (fase 1) y del transform-set (fase 2) están en los archivos de configuración exportados.

La configuración de los túneles y de IPsec queda documentada en los archivos de configuración exportados de R1_BOG y R2_ESP (sección 12.4), y su funcionamiento se muestra en el video demostrativo.

---

## 9. Gestión de red con SNMP

- SNMP (get/set) habilitado en ambas intranets, para que cada una gestione sus propios equipos [1]. Solo los PCs de la VLAN Internal pueden gestionar: **PC2 y PC4 en Bogotá, PC6 y PC7 en Madrid**.
- La gestión usa las redes IPv4 de gestión de la sección 2.2.
- **Agentes y comunidades:**

| Intranet | Agente | IPv4 de gestión | Comunidades |
|---|---|---|---|
| Bogotá | R1_BOG | 192.168.10.1 (Fa0/1.10) y 192.168.20.1 (Fa0/1.20) | ComiteBOG-RO (lectura), ComiteBOG-RW (escritura) |
| Madrid | MLS_MAD | 192.168.31.1 (Vlan10) y 192.168.30.1 (Vlan20) | ComiteMAD-RO (lectura), ComiteMAD-RW (escritura) |

- **Restricción por ACL en la comunidad:** cada comunidad lleva una ACL que limita los orígenes permitidos: `snmp-server community ComiteBOG-RO RO 10` y `snmp-server community ComiteBOG-RW RW 10` en Bogotá; `snmp-server community ComiteMAD-RO RO 20` y `snmp-server community ComiteMAD-RW RW 20` en Madrid [5][6].
- **Denegación a las demás VLANs:** la VLAN de invitados no puede gestionar. En Bogotá lo hace la `ACL 110` (`deny udp 192.168.10.0 0.0.0.255 any eq snmp` y `permit ip any any`), aplicada de entrada en Fa0/1.10 de R1_BOG; en Madrid, la `ACL 120`, aplicada de entrada en Vlan10 de MLS_MAD. Ambas bloquean SNMP desde la VLAN de invitados [5][6].

---

## 10. Solución Employee Tracker

Arquitectura de sockets TCP [1]:

1. **Tracker App (PC4, Intranet BOG, VLAN 20):** detecta el beacon, genera el ID, una posición simulada (X, Y entre 0 y 100 m) y un estado aleatorio ("En reposo", "En movimiento", "Alta actividad"), y envía un paquete cada segundo.
2. **Tracker Relay (Tracker_Server, DMZ, 2001:1200:EC18:1::4):** recibe los paquetes de la Tracker App y los reenvía.
3. **Tracker Dashboard (PC7, Intranet MAD, VLAN 20):** muestra en tiempo real la ubicación y el nivel de actividad; genera alertas si un empleado permanece más de 60 s en una zona restringida o si hay un cambio brusco de reposo a alta actividad.

**Implementación:** los tres componentes se desarrollaron en **Python**, como proyectos de la pestaña *Programming* de Packet Tracer: `TrackerApp` en PC4, `TrackerRelay` en Tracker_Server y `TrackerDashboard` en PC7. El Tracker Relay escucha en el **puerto TCP 5000** (recibe de la Tracker App) y reenvía a PC7 por el **puerto 5001**.

**Visualización:** el Tracker Dashboard no tiene interfaz gráfica; se ejecuta y se consulta desde la consola de PC7, donde se muestran la ubicación (X, Y), el estado de actividad de cada empleado y las alertas.

**Alertas:** el Dashboard recibe un dato por segundo y evalúa las dos condiciones del enunciado, mostrando un mensaje de alerta en la consola cuando se cumplen [1]:
1. **Zona restringida:** si la posición simulada del empleado permanece dentro de la zona restringida (la esquina con X > 80 y Y > 80) durante más de 60 segundos (60 datos consecutivos), se genera la alerta.
2. **Actividad física anormal:** si el estado cambia de forma repentina de "En reposo" a "Alta actividad" entre dos datos consecutivos, se genera la alerta.

### 10.1 Cómo funciona un beacon Bluetooth real

En el proyecto el beacon está simulado dentro del código de PC4: no hay un dispositivo BLE real en la topología, y el enunciado lo permite ("beacon BLE simulado") [1]. Un beacon real funciona así:

1. **Emisión:** un beacon es un transmisor Bluetooth Low Energy alimentado con pila. No se conecta a nadie: solo emite un paquete de anuncio (*advertising*) cada 100 ms a 1 s.
2. **Contenido del paquete:** lleva un identificador y la potencia de referencia. En formato iBeacon son UUID + Major + Minor + TxPower (la potencia medida a 1 m); en Eddystone, un Namespace + una Instance.
3. **Recepción:** el receptor (aquí, PC4 con su interfaz Bluetooth) escanea esos anuncios y mide el **RSSI**, la potencia con que llegó cada paquete, en dBm.
4. **Distancia:** con el RSSI se estima la distancia usando el modelo de pérdida por trayecto:

   ```
   d = 10 ^ ((TxPower − RSSI) / (10 · n))
   ```

   donde *n* es el factor del entorno: 2 en espacio libre y entre 2,5 y 4 en interiores con paredes. Ejemplo: con TxPower = −59 dBm, RSSI = −75 dBm y n = 2, d ≈ 6,3 m.
5. **Posición:** con la distancia a tres o más receptores en posiciones conocidas se calcula la posición (X, Y) por **trilateración**. Por eso el sistema reporta coordenadas de 0 a 100 m.
6. **Ruido:** el RSSI es ruidoso (reflejos, cuerpos, interferencia en 2,4 GHz), así que en la práctica se promedia o se filtra (media móvil, filtro de Kalman). La precisión típica es de 1 a 3 m.

### 10.2 Cómo se simula en Packet Tracer

`TrackerApp` en PC4 hace el papel del receptor más el beacon:
- Genera el ID BLE `BLE-EMP001`, una posición que se mueve al azar entre 0 y 100 m y un estado de actividad al azar ("En reposo", "En movimiento" o "Alta actividad").
- Cada segundo arma el mensaje `ID=...;SEQ=...;X=...;Y=...;ESTADO=...` y lo envía por TCP al puerto 5000 del Tracker_Server.
- La posición deriva hacia la esquina X > 80, Y > 80 para que se dispare la alerta de zona restringida, y cada 150 mensajes vuelve al centro.

El tramo Bluetooth (beacon → PC4) es el único simulado. Todo lo demás (App → Relay → Dashboard) es tráfico TCP real dentro de la red y se puede observar en el modo Simulación. Se simuló el anuncio en código, en lugar de usar un dispositivo Bluetooth de Packet Tracer, porque lo que pide el enunciado es el flujo de sockets TCP por la red, y así la prueba es repetible [1].

---

## 11. Servicios adicionales

- **NAT:** no se requirió. Las intranets y la DMZ usan direcciones IPv6 globales y el tráfico cruza INTERNET (IPv4) encapsulado en el túnel, por lo que no hay traducción de direcciones.
- **Acceso remoto y contraseñas:** la configuración de contraseñas y de acceso remoto de cada equipo, si se aplicó, queda en los archivos de configuración exportados (sección 12.4).

---

## 12. Verificación y resultados

| Prueba | Comando / herramienta | Resultado |
|---|---|---|
| Direccionamiento | `ipconfig`, `show ip interface brief`, `show ipv6 interface brief` | Dentro de los parámetros esperados |
| VLANs y trunks | `show vlan brief`, `show interfaces trunk` | Dentro de los parámetros esperados |
| Enrutamiento | `show ip route`, `show ipv6 route` | Dentro de los parámetros esperados |
| Navegación web / ACLs | Web Browser, modo Simulación | Dentro de los parámetros esperados |
| Túneles y VPN | `show crypto ipsec sa` | Dentro de los parámetros esperados |
| SNMP get/set | modo Simulación + filtros | Dentro de los parámetros esperados |
| Employee Tracker | Tracker App → Relay → Dashboard | Dentro de los parámetros esperados |

Las capturas de estas pruebas se muestran en el video demostrativo y en la sustentación.

### 12.1 Flujo del Employee Tracker (análisis requerido)
**Recorrido esperado:**
1. PC4 (Tracker App, VLAN 20 de Bogotá) envía por TCP los datos del beacon al puerto 5000 de Tracker_Server (2001:1200:EC18:1::4). Como la DMZ cuelga directamente de R1_BOG (Fa0/0, 2001:1200:EC18:1::1), este tramo no cruza INTERNET.
2. El Tracker Relay reenvía los datos al puerto 5001 de PC7. Este tramo sí atraviesa R1_BOG → túnel sobre INTERNET (routers ISP) → R2_ESP → MLS_MAD → PC7 (Tracker Dashboard, VLAN 20 de Madrid).
3. El flujo es bidireccional: el establecimiento de la conexión TCP (SYN, SYN-ACK, ACK) y las confirmaciones regresan por el mismo camino.

El análisis con capturas en modo Simulación (filtros TCP de cada tramo) se presenta en el video demostrativo y en la sustentación.

### 12.2 Flujo bidireccional SNMP (análisis requerido)
**Recorrido esperado:** cada intranet gestiona sus propios equipos, y el tráfico SNMP viaja por UDP 161 sobre las redes IPv4 de gestión:
- **Bogotá:** un PC de la VLAN Internal (PC4, 192.168.20.10) envía una solicitud *get* (leer, comunidad ComiteBOG-RO) o *set* (modificar, comunidad ComiteBOG-RW) al agente R1_BOG (192.168.20.1). El agente responde por el mismo camino.
- **Madrid:** un PC de la VLAN Internal (PC7, 192.168.30.10, o PC6, 192.168.30.11) hace lo mismo con el agente MLS_MAD (192.168.30.1, comunidades ComiteMAD-RO y ComiteMAD-RW).
- **Denegación:** una solicitud desde la VLAN de invitados (por ejemplo PC1, 192.168.10.10) es descartada por la ACL 110 en Bogotá; en Madrid, desde PC5 o PC8 (192.168.31.x), por la ACL 120.

El análisis con capturas en modo Simulación (filtros SNMP) se presenta en el video demostrativo y en la sustentación.

### 12.3 Pruebas realizadas

Algunas de las pruebas realizadas quedaron guardadas en este enlace: https://drive.google.com/drive/folders/1vknuTx7q308E7LYYQvU7F24GFvFnEyhH?usp=sharing

### 12.4 Archivos de configuración exportados
Se exportó `show running-config` de los routers y switches a archivos .txt, entregados en una entrada separada en MS Teams, como pide el enunciado [1]:

| Zona | Archivos |
|---|---|
| Intranet Bogotá | R1_BOG.txt, SW1_Intranet.txt, SW2_Intranet.txt, SW3_Intranet.txt |
| Intranet Madrid | R2_ESP.txt, MLS_MAD.txt, SW4_Intranet.txt, SW5_Intranet.txt |
| DMZ e INTERNET | SW_DMZ.txt, ISP_BOG.txt, ISP_NET.txt, ISP_FL.txt, ISP_ESP.txt |

La configuración de los servidores (DHCP_Server, DNS_Server, WEB_Server y Tracker_Server) se entrega junto a estos archivos.

---

## 13. Retos encontrados

- **Problemas de conexión hacia INTERNET:** durante la reunión de seguimiento del 7 de noviembre de 2026, el equipo detectó problemas al conectar la red hacia INTERNET (ver [Actas de Reunión](Actas-de-Reunion), Proyecto Final, Acta N.º 2). Se resolvieron con el apoyo de las herramientas de IA declaradas en la sección 16; tras la corrección, las pruebas de funcionamiento del 10 de noviembre se lograron dentro de los parámetros esperados (Proyecto Final, Acta N.º 3).
- **Unificación de las zonas al final del proyecto:** el trabajo se distribuyó por zonas (Intranet Bogotá, Intranet Madrid y resto de la topología) y cada integrante configuró la suya de forma individual, sobre un archivo compartido con control de versiones en GitHub. Las zonas solo se unieron al final, y el lunes 9 y el martes 10 de noviembre aparecieron problemas al unificar todo: envíos de archivos, conexiones entre zonas y similares. Este fue uno de los retos más grandes del proyecto. Se resolvieron durante esos dos días, hasta que las pruebas de funcionamiento se lograron dentro de los parámetros esperados.
- **Ajustes de configuración al unificar las zonas:** entre otros, se corrigió el *router-id* de OSPFv3, que era el mismo (1.1.1.1) en R1_BOG y en R2_ESP y quedó en 4.4.4.4 y 3.3.3.3; en R2_ESP, el peer de la VPN apuntaba a sí mismo (86.106.84.26), la ACL de IPsec se rehízo en un solo sentido y la IPv6 de Fa0/0 (2001:1200:EB28:FE::2) se cambió a 2001:1200:ED28::1/64; en los seriales se retiró un `ip mtu 1400`; en R1_BOG se quitó una dirección IPv6 sobrante en Fa0/0 y un `router rip` vacío; y la página web se redujo a ≈ 1 KB para que atravesara el túnel.

---

## 14. Conclusiones y recomendaciones

- El **direccionamiento estructurado** con X = 8 organizó IPv4 e IPv6 de forma escalable: prefijos /64 por VLAN con el ID de VLAN visible en la dirección y enlaces /30 para los seriales.
- La **segmentación en VLANs** (Guest, Internal, Server & Printers, Native) permite aplicar ACLs y SNMP según el perfil del usuario.
- Los **túneles y la VPN IPsec** permiten transportar IPv6 de forma segura sobre una INTERNET IPv4.
- **SNMP** restringido a la VLAN Internal reduce la superficie de ataque de la gestión de red.
- **Employee Tracker** demuestra la integración de aplicaciones sobre sockets TCP en una red LAN-WAN.
- **Recomendaciones:** integrar y probar las zonas de forma incremental desde el inicio, en lugar de unirlas hasta el final, para detectar antes los problemas de conexión entre ellas. Además, exportar el `show running-config` de cada equipo desde el inicio permite comparar y restaurar cada zona al unificarlas, y acordar la tabla de direccionamiento antes de configurar evita inconsistencias entre zonas.

---

## 15. Roles y contribuciones por integrante

| Integrante | Rol | Contribuciones específicas y verificables |
|---|---|---|
| Mariana Tirado Burbano | Wiki, actas e Intranet Madrid | Configuró la Intranet Madrid. **MLS_MAD:** hostname, Fa0/1 con 2001:1200:ED28::2/64 (enlace hacia R2_ESP), SNMP (IPv4 de gestión en Vlan10 y Vlan20, comunidades ComiteMAD-RO y ComiteMAD-RW) y ACL 120. **R2_ESP:** Serial0/2/0 con 86.106.84.26/30, ruta por defecto, `Tunnel0`, OSPFv3 (router-id 3.3.3.3), corrección de la VPN IPsec, Fa0/0 con 2001:1200:ED28::1/64 y la ACL `ACL_MAD_WEB_FILTER`. **Switches y PCs:** SW4 (Fa0/3, PC6, VLAN 20) y SW5 (Fa0/5, PC8, VLAN 10); IPv6, DNS e IPv4 de gestión de PC5–PC8; `TrackerDashboard` en PC7. Usó Gemini como apoyo para la configuración y los gateways. Elaboró la Wiki y las actas 1, 2 y 3 del Proyecto Final, y realizó la entrega en MS Teams. |
| Juan Sebastián Gonzales Walteros | Intranet Bogotá | Configuró la Intranet Bogotá. **R1_BOG:** Serial0/2/0 con 86.106.84.1/30, ruta por defecto hacia 86.106.84.2, `Tunnel0`, OSPFv3 (router-id 4.4.4.4), Fa0/0 hacia la DMZ (2001:1200:EC18:1::1/64), subinterfaces Fa0/1.10, .20 y .30 (con `ipv6 nd other-config-flag` en la .30), SNMP (IPv4 de gestión, comunidades ComiteBOG-RO y ComiteBOG-RW), ACL 110 y la ACL IPv6 `ACL_BOG_WEB_FILTER`. **Switches y PCs:** SW1, SW2 y SW3_Intranet; DHCP_Server en la VLAN 30; PC1 y PC4, con `TrackerApp` en PC4. Usó Gemini como guía para la configuración de Bogotá. |
| Camilo Andrés Moncada Vásquez | Resto de la topología (DMZ e INTERNET) | Configuró **INTERNET:** ISP_BOG, ISP_NET, ISP_FL e ISP_ESP con los enlaces /30, EIGRP AS 8, OSPFv2 proceso 1 área 0 y la redistribución mutua en ISP_BOG e ISP_ESP. **DMZ:** SW_DMZ; DNS_Server (dominio `jmc.net` con registro AAAA hacia 2001:1200:EC18:1::3); WEB_Server (página compacta); y Tracker_Server con el proyecto Python `TrackerRelay` (escucha en el puerto 5000 y reenvía a PC7 por el 5001). Usó Gemini como apoyo técnico. |

**Trabajo conjunto:** los tres integrantes llenaron de manera comunitaria la tabla de direccionamiento, unificaron las zonas el 9 y 10 de noviembre y ejecutaron las pruebas de funcionamiento del 10 de noviembre.

---

## 16. Declaración de uso de Inteligencia Artificial

### Herramienta de IA consultada: Gemini (Google)

**Enlace de la conversación:** https://share.gemini.google/wjcNFrwYub06 [11]

**Enlace adicional:** https://gemini.google.com/app/4fa721e5c71d43cd

| Uso | Detalle |
|---|---|
| Configuración de la Intranet Madrid | Se consultó para guiar la configuración de los equipos de la Intranet Madrid y la configuración de los gateways. |

### Herramienta de IA consultada: Gemini (Google) — segunda sesión

**Enlace de la conversación:** https://share.gemini.google/lMZLmu6r62Y4 [12]

| Uso | Detalle |
|---|---|
| Guía para la configuración de Bogotá | Juan Sebastián Gonzales Walteros usó Gemini como guía para la configuración de la Intranet Bogotá y para todo lo que esta necesitara. |

### Herramienta de IA consultada: Gemini (Google) — tercera sesión

**Enlace de la conversación:** https://share.gemini.google/O4wvTmRguzFs [13]

| Uso | Detalle |
|---|---|
| Apoyo técnico durante el proyecto | Camilo Andrés Moncada Vásquez usó Gemini como apoyo técnico para el desarrollo del proyecto en su zona (DMZ e INTERNET). |

### Herramienta de IA consultada: Claude (Anthropic) [14]

**Enlace de la conversación:** https://claude.ai/share/cdbbf109-4f26-40bb-b7f4-77168735a486

| Uso | Detalle |
|---|---|
| Wiki y actas | Apoyo para estructurar la página de la Wiki y las actas, a partir de los datos reales aportados por el equipo (tabla de direccionamiento, roles, fechas de reunión y porcentajes de avance). |

**Validación de la respuesta de la IA:** el equipo contrastó las respuestas de las herramientas de IA con el enunciado del proyecto [1], el material de clase del profesor Juan Manuel Aranda López King [8] y los cursos de Cisco Networking Academy [5][6]. Las configuraciones (direccionamiento, VLANs, servicios, enrutamiento, túneles, ACLs, SNMP y Tracker) fueron definidas, implementadas y verificadas directamente por el equipo en Cisco Packet Tracer, con los comandos `show` y el modo Simulación descritos en la sección 12; los textos y pasos sugeridos por la IA se ajustaron a los resultados reales observados.

---

## 17. Referencias (IEEE)

**Fuente principal de la actividad:**
[1] Universidad de La Sabana / Redes y Comunicación de Datos, "Proyecto Final — Diseño e Implementación de una Red Empresarial," Redes y Comunicación de Datos, 2026-2.

**Comandos y configuración Cisco:**
[2] Cisco Systems, *Catalyst 2960 Series Switches Command Reference*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/support/switches/catalyst-2960-series-switches/products-command-reference-list.html

[3] Cisco Systems, *DHCP Configuration Guide, Cisco IOS Release 15M&T*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dhcp/configuration/15-mt/dhcp-15-mt-book.html

[4] Cisco Systems, *DNS Configuration Guide, Cisco IOS Release 15M&T*. San Jose, CA, USA, 2024. [En línea]. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/dns/configuration/15-mt/dns-15-mt-book.html

**Cursos de Cisco Networking Academy:**
[5] Cisco Networking Academy (NetAcad), "Network Support and Security," Cisco Systems, Inc., San Jose, CA, USA. [En línea]. Disponible en: https://www.netacad.com/courses/network-support-security?courseLang=en-US&instance_id=d8f2b0f6-d2c7-4c14-bcff-f186edc2f77c&classId=c6e095fc-d98e-4615-8814-e6323b4594d8 (acceso: 10 nov. 2026).

[6] Cisco Networking Academy (NetAcad), "Network Defense," Cisco Systems, Inc., San Jose, CA, USA. [En línea]. Disponible en: https://www.netacad.com/courses/network-defense?courseLang=en-US&instance_id=0ea1d7e1-d1ce-471a-b10a-1656c7851324&classId=c6e095fc-d98e-4615-8814-e6323b4594d8&assignmentId=afe5e102-a8a2-44f6-9ae8-2a70d18b0b12&submissionId=2f06b6fe-d662-a589-0712-a1bc3b617ea9 (acceso: 10 nov. 2026).

[7] Cisco Systems, *Cisco Packet Tracer* (versión 8.2.2). San Jose, CA, USA, 2024. [Software]. Disponible en: https://www.netacad.com/courses/packet-tracer

**Fundamentos teóricos:**
[8] J. M. Aranda López King, "Material de clase — Fundamentos de Redes y Comunicación de Datos," Redes y Comunicaciones, 2026.

[9] A. S. Tanenbaum y D. J. Wetherall, *Redes de Computadoras*, 5.ª ed. México: Pearson Educación, 2012.

[10] J. F. Kurose y K. W. Ross, *Computer Networking: A Top-Down Approach*, 8.ª ed. Boston, MA, USA: Pearson, 2021.

**Declaración de uso de IA:**
[11] Google, "Gemini (AI Assistant) — Sesión de consulta sobre la configuración de la Intranet Madrid," Mountain View, CA, USA, 2026. [Software]. Disponible en: https://share.gemini.google/wjcNFrwYub06 (sesión adicional: https://gemini.google.com/app/4fa721e5c71d43cd)

[12] Google, "Gemini (AI Assistant) — Sesión de consulta como guía para la configuración de la Intranet Bogotá," Mountain View, CA, USA, 2026. [Software]. Disponible en: https://share.gemini.google/lMZLmu6r62Y4

[13] Google, "Gemini (AI Assistant) — Sesión de consulta de apoyo técnico para el Proyecto Final (DMZ e INTERNET)," Mountain View, CA, USA, 2026. [Software]. Disponible en: https://share.gemini.google/O4wvTmRguzFs

[14] Anthropic, "Claude (AI Assistant)," San Francisco, CA, USA, 2026. [Software]. Disponible en: https://claude.ai/share/cdbbf109-4f26-40bb-b7f4-77168735a486