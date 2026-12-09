***Español** · English below*

# Novedades de SubnetScope

## v1.8 — 9 de diciembre de 2026

- Lista para InfraScope, la versión de escritorio: dentro de ella los datos se guardan en un archivo de tu equipo. En la web todo sigue igual.

## v1.7 — 27 de noviembre de 2026

Pedido en la issue [#2](https://github.com/marcosblg/subnetscope/issues/2): subredes mayores de /16.

- **Subredes de /8 a /15** (antes el mínimo era /16). No se dibujan millones de casillas: se ven en **bloques /16 plegables**, cada uno con su recuento y su barra de uso, y dentro de cada uno sus bloques /24. Buscar una IP o «Siguiente IP libre» abren el bloque que toca.
- El CSV neutraliza también los textos que empiezan por `＝`, `＋`, `－` o `＠` de ancho completo.

## v1.6 — 16 de octubre de 2026

- **Inglés**: la aplicación sale en inglés si el navegador está en inglés, y con el botón EN / ES se cambia cuando quieras. Los datos que escribes no se tocan; los de ejemplo, sí.

## v1.5 — 15 de octubre de 2026

- **Licencia**: pasa de MIT a AGPL-3.0. Las versiones anteriores siguen bajo MIT.

## v1.4 — 14 de octubre de 2026

- **Deshacer y rehacer** con Ctrl+Z / Ctrl+Y, o con ↶ ↷ en la barra.
- **Zoom** escribiendo el porcentaje.
- Corregido: el orden de VLANs por carga se perdía al volver a abrir.

## v1.3 — 14 de octubre de 2026

Pedido en los comentarios: que las IPs reservadas en el DHCP salgan con su dueño aunque no estén en uso, y saber qué está dentro y fuera del pool.

- **Reservas del DHCP**: las IPs estáticas del servidor (MikroTik, Windows, pfSense/ISC, Kea) salen como «Reserva del DHCP» con su dueño y su MAC, estén en uso o no. «Siguiente IP libre» se las salta y se avisa si chocan con una IP fija documentada para otro equipo.
- **Pool del servidor**: al importar se leen también los rangos (`/ip pool`, ámbitos de Windows, `range` de `dhcpd.conf`, `pools` de Kea) y se propone ponerlos como rango DHCP de cada subred, enseñando antes la diferencia.
- **MikroTik de una vez**: con el `/export` del router salen pool, concesiones y reservas. También entiende `print detail` con comentarios y líneas partidas.
- Corregido: las estáticas de MikroTik entraban como concesiones normales y las reservas inactivas de Windows se descartaban.

## v1.2 — 13 de octubre de 2026

Pedido en los comentarios: ver qué IPs están prestadas de verdad y qué VLAN va más cargada.

- **Concesiones DHCP**: importa las que exportes de tu servidor (Windows Server con `Export-Csv`, pfSense o Linux con `dhcpd.leases`, MikroTik, Kea o un CSV genérico). Las IPs prestadas se ven en la cuadrícula con su equipo, MAC y caducidad, aparecen en el buscador y en el CSV, y "Siguiente IP libre" se las salta. No se conecta al servidor.
- Avisa si el DHCP ha prestado una IP documentada como fija para otro equipo (posible conflicto) y si las concesiones llevan más de un día sin actualizarse.
- **Carga por VLAN**: porcentaje de IPs ocupadas de cada VLAN, con orden de más a menos cargada y aviso a partir del 80 %.
- Corregida una errata en el contador de direcciones IPv6.

## v1.1 — 11 de octubre de 2026

Lo más pedido en los comentarios del lanzamiento. ¡Gracias!

- **IPv6 en doble pila**: cada subred puede llevar su prefijo IPv6 y su puerta de enlace, con una lista de direcciones IPv6 fijas (equipo, tipo, MAC y nota). La ficha de una IPv4 muestra también las IPv6 del mismo equipo.
- **Plan IPv6**: a partir del /48 o /56 del operador se propone un /64 para cada subred, usando el ID de VLAN cuando se puede. Sirve también de calculadora de prefijos.
- **Reglas NAT documentadas**: IP y puerto públicos → IP interna, con protocolo y descripción. Las IPs publicadas llevan una marca en la cuadrícula, su ficha muestra sus reglas y se avisa si dos reglas usan el mismo puerto público o si una apunta a una IP sin documentar.
- El buscador, el CSV y el PDF incluyen las direcciones IPv6 y las reglas NAT, que tienen además su propio CSV.

Los datos de la v1.0 se cargan tal cual.

## v1.0 — 9 de octubre de 2026

Primera versión pública.

- Sedes o redes independientes, VLANs con ID, nombre, color y descripción, y subredes CIDR de /16 a /30 con validación y aviso de solapes.
- Una casilla por IP con su estado (libre, asignada, reservada, DHCP, puerta de enlace, red y broadcast); las subredes mayores de /24, en bloques /24 plegables.
- Ficha por IP con equipo, tipo, MAC, nota e historial; se arrastra si tapa algo.
- Contador por subred, siguiente IP libre, buscador por IP, nombre o MAC y selección múltiple para reservar o liberar rangos.
- Dividir subredes, con vista previa que hace de calculadora.
- Importa los equipos de RackScope y le devuelve las IPs.
- Exportación a CSV, PDF, PNG y JSON, y guardado automático en un archivo vinculado.
- Red de ejemplo y demo guiada de 30 segundos.

---

# What's new in SubnetScope

## v1.8 — December 9, 2026

- Ready for InfraScope, the desktop version: inside it your data is saved to a file on your computer. On the web nothing changes.

## v1.7 — November 27, 2026

Requested in issue [#2](https://github.com/marcosblg/subnetscope/issues/2): subnets larger than /16.

- **Subnets from /8 to /15** (the minimum used to be /16). No millions of cells: they show as **collapsible /16 blocks**, each with its own count and usage bar, holding its /24 blocks. Searching an IP or "Next free IP" opens the right block.
- The CSV also neutralizes text starting with full-width `＝`, `＋`, `－` or `＠`.

## v1.6 — October 16, 2026

- **English**: the app shows in English if your browser is in English, and the EN / ES button switches language whenever you like. Your own data is never touched; the sample data is translated.

## v1.5 — October 15, 2026

- **License**: changes from MIT to AGPL-3.0. Earlier versions remain under MIT.

## v1.4 — October 14, 2026

- **Undo and redo** with Ctrl+Z / Ctrl+Y, or with ↶ ↷ in the toolbar.
- **Zoom** by typing the percentage.
- Fixed: sorting VLANs by load was forgotten on reopening.

## v1.3 — October 14, 2026

Requested in the comments: show DHCP reservations with their owner even when unused, and know what is inside and outside the pool.

- **DHCP reservations**: static IPs from the server (MikroTik, Windows, pfSense/ISC, Kea) show as "Reserva del DHCP" with owner and MAC, in use or not. "Next free IP" skips them and conflicts with documented static IPs are flagged.
- **Server pool**: importing also reads the ranges (`/ip pool`, Windows scopes, `dhcpd.conf` `range`, Kea `pools`) and offers them as each subnet's DHCP range, showing the difference first.
- **MikroTik in one go**: the router's `/export` brings pool, leases and reservations. `print detail` with comments and wrapped lines also works.
- Fixed: MikroTik static leases were imported as regular leases and inactive Windows reservations were dropped.

## v1.2 — October 13, 2026

Requested in the comments: see which IPs are really handed out and which VLAN is busiest.

- **DHCP leases**: import them from your server's export (Windows Server `Export-Csv`, pfSense or Linux `dhcpd.leases`, MikroTik, Kea or a generic CSV). Leased IPs show on the grid with device, MAC and expiry, appear in search and CSV, and "next free IP" skips them. It never connects to the server.
- Warns when DHCP has leased an IP documented as static for another device (possible conflict) and when the leases are more than a day old.
- **VLAN load**: percentage of used IPs per VLAN, sortable from most to least loaded, with a warning from 80 %.

## v1.1 — October 11, 2026

The most requested features from the launch comments. Thank you!

- **Dual-stack IPv6**: every subnet can carry its IPv6 prefix and gateway, with a list of static IPv6 addresses (device, type, MAC and note). An IPv4 card also shows the same device's IPv6 addresses.
- **IPv6 plan**: from your ISP's /48 or /56 it proposes a /64 for each subnet, using the VLAN ID where possible. It doubles as a prefix calculator.
- **Documented NAT rules**: public IP and port → internal IP, with protocol and description. Published IPs get a mark on the grid, their card lists their rules, and you are warned when two rules share a public port or one points to an undocumented IP.
- Search, CSV and PDF include IPv6 addresses and NAT rules, which also get their own CSV.

Data from v1.0 loads as is.

## v1.0 — October 9, 2026

First public release.

- Independent sites or networks, VLANs with ID, name, color and description, and CIDR subnets from /16 to /30 with validation and overlap warnings.
- One cell per IP with its state (free, assigned, reserved, DHCP, gateway, network and broadcast); subnets larger than /24 split into collapsible /24 blocks.
- Per-IP card with device, type, MAC, note and history; drag it aside if it covers something.
- Per-subnet counter, next free IP, search by IP, name or MAC, and multi-select to reserve or release ranges.
- Subnet splitting, with a preview that doubles as a calculator.
- Imports devices from RackScope and sends the IPs back.
- Export to CSV, PDF, PNG and JSON, plus automatic saving to a linked file.
- Sample network and 30-second guided demo.
