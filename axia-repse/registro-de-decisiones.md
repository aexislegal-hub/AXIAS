# AXIA REPSE — Registro de decisiones

Creado el 15/12/2026 por el Cerebro de Axia Plataforma, a petición del usuario, como arranque de la línea. **Desde que exista el Cerebro de Axia REPSE, lo escribe solo él.**

Las convenciones de redacción y la arquitectura de variables no se repiten aquí: rigen `base-comun/arquitectura-y-convenciones.md` y el diccionario único `base-comun/diccionario-variables.md`, que mantiene el Cerebro de Axia Plataforma.

---

## 1. Decisiones de origen (usuario, 15/12/2026)

| # | Decisión | Fuente |
|---|---|---|
| O1 | Axia REPSE es una línea propia, que se contrata aparte; sus pantallas solo se muestran a quien la contrata (acceso por producto contratado, usuarios de la plataforma, sección 13) | Conversación con el Cerebro de Axia Plataforma, 15/12/2026 |
| O2 | Su objetivo es dar seguimiento a la materialidad y a las obligaciones laborales, administrativas, de seguridad social y fiscales de la subcontratación de servicios y obras especializadas | Ídem |
| O3 | Se trabaja como proyecto de claude.ai con coordinador (Cerebro) e hilos, como Axia Compliance | Ídem |

## 2. Decisiones heredadas de otras líneas (no se rediscuten aquí)

| Tema | Decisión | Línea y fuente |
|---|---|---|
| Módulo R de Axia RH | Las declaraciones REPSE del contrato individual, el lugar de trabajo REPSE (Empresa o Cliente), el oficio de asignación y la reasignación (MOD-4), el catálogo de clientes REPSE y las variables REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES, REPSE_EMPRESA (calculada), REPSE_APLICA y REPSE_LUGAR_TIPO son de Axia RH. Sin folio y vigencia, el módulo R se bloquea; con lugar Cliente no se genera el contrato sin el oficio de asignación | Registro de Axia RH (26/10/2026 y P1, P7); diccionario, secciones 1 y 3 |
| Instalaciones de clientes | Cada instalación del catálogo CLIENTE_INSTALACION_* es un lugar de trabajo de tipo «Instalación de cliente» (LUGAR_TIPO), donde aplican solo las obligaciones de NOMs que correspondan | Decisión N3.1 (a) del usuario, 09/12/2026; revisión de la corrida 4 |
| Contratistas | La cláusula de seguridad con contratistas (NOM-017) es de Axia Compliance; el expediente de subcontratación es de esta línea | Axia Compliance, D4 (13/12/2026) |
| Plataforma | Plan anual de cumplimiento, calendario común, notificaciones (mes calendario y días hábiles), bitácora y conservación, expedientes en PDF o ZIP, firma electrónica, usuarios y perfiles | Especificaciones de `axia-plataforma/especificaciones/` |

## 3. Decisiones de la línea

Ninguna todavía. Las pendientes están en el mapa, sección 3.
