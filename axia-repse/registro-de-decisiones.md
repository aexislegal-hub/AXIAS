# AXIA REPSE — Registro de decisiones

Creado el 15/12/2026 por el Cerebro de Axia Plataforma, a petición del usuario, como arranque de la línea. **Desde que exista el Cerebro de Axia REPSE, lo escribe solo él.**

Actualizado: 16/12/2026 (Cerebro de Axia REPSE: arranque; decisiones D1, D6 y D7; D3 acotada; Protocolo de Inspección en `referencias/`).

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

Las aprobaciones del usuario son provisionales hasta la revisión final (instrucciones, sección 12). Las pendientes están en el mapa, sección 3.

| # | Decisión | Fuente | Dónde quedó aplicada |
|---|---|---|---|
| D1 | **Cliente objetivo: la Empresa prestadora de servicios u obras especializadas.** La línea se diseña primero para la prestadora (F1, F2, F4 y F5 desde su posición); la posición de contratante (F3 y la parte de F4 y F5 que le toca) se trabaja después, sin duplicar datos | Usuario, 16/12/2026 | Mapa, secciones 1, 3 y 4 |
| D3 (parcial) | **El proveedor no sube nada a la plataforma.** Se descarta el acceso o enlace de carga para proveedores; lo que la Empresa reciba de un tercero lo carga ella. Queda pendiente, desde la posición de la prestadora, cómo entrega ella a sus clientes la documentación periódica (decisión 41 de Axia Plataforma) | Usuario, 16/12/2026 | Mapa, sección 3 |
| D6 | **Autodiagnóstico público y gratuito, separado de la línea** (opción b), construido sobre la matriz de obligaciones del hilo 1; si el prospecto contrata la línea, sus respuestas pasan sin recaptura | Usuario, 16/12/2026 | Mapa, F7 |
| D7 | **Catálogo único de proveedores.** Los proveedores de servicios u obras especializadas de la Empresa contratante (razón social, RFC, folio y actividades del registro, verificaciones) viven en un solo catálogo de esta línea (F3). La NOM-017 de Axia NOMs lo lee para el contratista de tipo «Servicios u obras especializadas» y no lleva un catálogo propio. Si la Empresa no contrató Axia REPSE, la NOM-017 captura esos datos en la misma tabla y con los mismos nombres (criterio de las empresas sin Axia RH); al contratar la línea, el catálogo se completa sin recaptura y se agregan las verificaciones. La verificación de fondo del registro y de las actividades es de esta línea, no de Axia Compliance (D4 de Axia Compliance) | Usuario, 16/12/2026, sobre la contradicción C1 del mapa | Mapa (C1 y F3); encargo a Axia NOMs del 16/12/2026 |

## 4. Referencias

| Documento | Ubicación | Notas |
|---|---|---|
| Protocolo de Inspección en Materia de Subcontratación, STPS, septiembre de 2025 (76 páginas) | `axia-repse/referencias/STPS - Protocolo de Inspección en Materia de Subcontratación (septiembre de 2025).pdf` | Subido por el usuario el 16/12/2026. Casi todas las páginas son imagen: se leen por página con el lector de PDF, no con extracción de texto. Contenido: aspectos generales y marco jurídico; visitas de constatación REPSE; inspecciones en materia de subcontratación; inspecciones ordinarias y extraordinarias de condiciones generales de trabajo, seguridad e higiene y capacitación con enfoque transversal; entrevistas e interrogatorios; actuaciones posteriores; intercambio de información con el IMSS, el SAT y el INFONAVIT (anexo 6) |
