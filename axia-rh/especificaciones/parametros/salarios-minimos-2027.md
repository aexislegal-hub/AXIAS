# Salarios mínimos 2027: carga de la tabla global `SALARIO_MINIMO`

Cerebro de Axia RH · 07/12/2026 · Fuente: tabla oficial de la CONASAMI «Salarios mínimos vigentes a partir del 1º de enero de 2027», entregada por el usuario el 07/12/2026. Carga aprobada por el usuario. Al publicarse la resolución en el DOF, el administrador de AEXIS coteja las cifras (alerta 5.3 del módulo 4) y, si difieren, corrige la versión antes del 01/01/2027.

**Cotejado con el DOF (25/12/2026).** La resolución se publicó el 21/12/2026 (SIDOF, nota 5808309). Coinciden los salarios generales de las dos zonas y los 61 profesionales; no hay nada que corregir.

## 1. Salarios mínimos generales (pesos diarios)

| Zona | 2026 | Monto Independiente de Recuperación | Aumento por fijación | 2027 | Incremento total |
| --- | --- | --- | --- | --- | --- |
| Zona del Salario Mínimo General (ZSMG) | $315.04 | $11.83 | 6.5 % | **$348.12** | 10.5 % |
| Zona Libre de la Frontera Norte (ZLFN) | $440.87 | $0.00 | 5.0 % | **$462.91** | 5.0 % |

Vigencia: desde el 01/01/2027. La versión de 2026 queda como anterior.

## 2. Salarios mínimos profesionales 2027 (pesos diarios)

Se cargan como tabla `SALARIO_MINIMO_PROFESIONAL` (año, número, oficio, ZLFN, ZSMG). Valida el salario de los puestos que tengan oficio en `PUESTO_OFICIO_CONASAMI` (decisión del usuario del 07/12/2026; corrida 4, sección 2, y paquete, cambio 18).

| No. | Profesión, oficio o trabajo especial | ZLFN | ZSMG |
| --- | --- | --- | --- |
| 1 | Albañilería, oficial de | $462.91 | $401.60 |
| 2 | Boticas, farmacias y droguerías, dependiente(a) de mostrador en | $462.91 | $354.99 |
| 3 | Buldózer y/o traxcavo, operador(a) de | $462.91 | $420.72 |
| 4 | Cajero(a) de máquina registradora | $462.91 | $361.16 |
| 5 | Cantinero(a) preparador(a) de bebidas | $462.91 | $368.54 |
| 6 | Carpintero(a) de obra negra | $462.91 | $401.60 |
| 7 | Carpintero(a) en la fabricación y reparación de muebles, oficial | $462.91 | $394.98 |
| 8 | Cocinero(a), mayor(a) en restaurantes, fondas y demás establecimientos de preparación y venta de alimentos | $462.91 | $406.70 |
| 9 | Colchones, oficial en fabricación y reparación de | $462.91 | $372.20 |
| 10 | Colocador(a) de mosaicos y azulejos, oficial | $462.91 | $393.59 |
| 11 | Construcción de edificios y casas habitación, yesero(a) en | $462.91 | $374.82 |
| 12 | Cortador(a) en talleres y fábricas de manufactura de calzado, oficial | $462.91 | $364.99 |
| 13 | Costurero(a) en confección de ropa en talleres o fábricas | $462.91 | $360.65 |
| 14 | Costurero(a) en confección de ropa en trabajo a domicilio | $462.91 | $370.11 |
| 15 | Chofer acomodador(a) de automóviles en estacionamientos | $462.91 | $377.27 |
| 16 | Chofer de camión de carga en general | $462.91 | $409.84 |
| 17 | Chofer de camioneta de carga en general | $462.91 | $398.23 |
| 18 | Chofer operador(a) de vehículos con grúa | $462.91 | $383.07 |
| 19 | Draga, operador(a) de | $462.91 | $424.60 |
| 20 | Ebanista en fabricación y reparación de muebles, oficial | $462.91 | $400.68 |
| 21 | Electricista instalador(a) y reparador(a) de instalaciones eléctricas, oficial | $462.91 | $393.59 |
| 22 | Electricista en la reparación de automóviles y camiones, oficial | $462.91 | $397.39 |
| 23 | Electricista reparador(a) de motores y/o generadores en talleres de servicio, oficial | $462.91 | $383.07 |
| 24 | Empleado(a) de góndola, anaquel o sección en tienda de autoservicio | $462.91 | $353.95 |
| 25 | Encargado(a) de bodega y/o almacén | $462.91 | $366.59 |
| 26 | Ferreterías y tlapalerías, dependiente(a) de mostrador en | $462.91 | $373.91 |
| 27 | Fogonero(a) de calderas de vapor | $462.91 | $385.89 |
| 28 | Gasolinero(a), oficial | $462.91 | $360.65 |
| 29 | Herrería, oficial de | $462.91 | $388.51 |
| 30 | Hojalatero(a) en la reparación de automóviles y camiones, oficial | $462.91 | $394.98 |
| 31 | Jornalero(a) agrícola y/o trabajador(a) del campo | $462.91 | $393.56 |
| 32 | Lubricador(a) de automóviles, camiones y otros vehículos de motor | $462.91 | $363.36 |
| 33 | Manejador(a) en granja avícola | $462.91 | $350.12 |
| 34 | Maquinaria agrícola, operador(a) de | $462.91 | $403.59 |
| 35 | Máquinas para madera en general, oficial operador(a) de | $462.91 | $385.89 |
| 36 | Mecánico(a) en reparación de automóviles y camiones, oficial | $462.91 | $414.76 |
| 37 | Montador(a) en talleres y fábricas de calzado, oficial | $462.91 | $364.99 |
| 38 | Peluquero(a) y cultor(a) de belleza | $462.91 | $377.27 |
| 39 | Pintor(a) de automóviles y camiones, oficial | $462.91 | $388.51 |
| 40 | Pintor(a) de casas, edificios y construcciones en general, oficial | $462.91 | $385.89 |
| 41 | Planchador(a) a máquina en tintorerías, lavanderías y establecimientos similares | $462.91 | $361.16 |
| 42 | Plomero(a) en instalaciones sanitarias, oficial | $462.91 | $386.57 |
| 43 | Radiotécnico(a) reparador(a) de aparatos eléctricos y electrónicos, oficial | $462.91 | $400.68 |
| 44 | Recamarero(a) en hoteles, moteles y otros establecimientos de hospedaje | $462.91 | $353.95 |
| 45 | Refaccionarias de automóviles y camiones, dependiente(a) de mostrador en | $462.91 | $366.59 |
| 46 | Reparador(a) de aparatos eléctricos para el hogar, oficial | $462.91 | $381.62 |
| 47 | Reportero(a) en prensa diaria impresa | $779.53 | $779.53 |
| 48 | Reportero(a) gráfico(a) en prensa diaria impresa | $779.53 | $779.53 |
| 49 | Repostero(a) o pastelero(a) | $462.91 | $401.60 |
| 50 | Sastrería en trabajo a domicilio, oficial de | $462.91 | $403.59 |
| 51 | Secretario(a) auxiliar | $462.91 | $413.93 |
| 52 | Soldador(a) con soplete o con arco eléctrico | $462.91 | $397.39 |
| 53 | Tablajero(a) y/o carnicero(a) en mostrador | $462.91 | $377.27 |
| 54 | Tapicero(a) de vestiduras de automóviles, oficial | $462.91 | $383.07 |
| 55 | Tapicero(a) en reparación de muebles, oficial | $462.91 | $383.07 |
| 56 | Trabajador(a) del hogar | $462.91 | $378.43 |
| 57 | Trabajo social, técnico(a) en | $462.91 | $448.43 |
| 58 | Vaquero(a) ordeñador(a) a máquina | $462.91 | $353.95 |
| 59 | Velador(a) | $462.91 | $360.65 |
| 60 | Vendedor(a) de piso de aparatos de uso doméstico | $462.91 | $370.11 |
| 61 | Zapatero(a) en talleres de reparación de calzado, oficial | $462.91 | $364.99 |

## 3. Notas de la tabla oficial

- La ZLFN la integran los municipios fronterizos que lista la CONASAMI (Baja California, Sonora, Chihuahua, Coahuila, Nuevo León y Tamaulipas); el resto del país es la ZSMG. En el sistema, la zona sale de `CENTRO_ZONA_SM` o `CLIENTE_INSTALACION_ZONA_SM`.
- El salario mínimo no puede fraccionarse por hora para pagar jornadas inferiores a los máximos del art. 61 LFT: cuando el salario se fija por unidad de tiempo, nunca es inferior al de una jornada diaria (art. 83 LFT). El sistema ya valida el salario diario, no por hora.
