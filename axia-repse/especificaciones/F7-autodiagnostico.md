# AXIA REPSE — F7. Autodiagnóstico de servicios u obras especializados

Especificación para programación · versión 1.3 · 22/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final.**

**Fuentes:** corte del autodiagnóstico (`axia-repse/cortes/Corte - Autodiagnóstico.md`, VI, con la nota de Cerebro del 20/12/2026); registro, D6, AD-1 a AD-4, AD-R (R1 a R10), C-2, F3-R (R9); especificación del autodiagnóstico de Axia NOMs v1.0 (`axia-noms/especificaciones/Autodiagnóstico NOMs - Especificación para programación.md`), cuyo motor se reutiliza; aviso integral, en `axia-noms/autodiagnostico/Autodiagnóstico NOMs - Pantallas, informe y aviso de privacidad.md`, 3.2. **Lee primero** esa especificación de Axia NOMs y, de esta línea, `00-base-comun-axia-repse.md` (tablas).

**Nota de Cerebro (22/12/2026, C-17), versión 1.3:** atiende el encargo de Axia RH del 22/12/2026. La casilla de aceptación expresa se queda sin condición: la LFPDPPP vigente (art. 7, con la reforma del 14/11/2025) pide consentimiento expreso para datos financieros o patrimoniales, y las preguntas sobre la situación fiscal y de seguridad social de una persona física con actividad empresarial los recogen (6; cierra VII.1). El autodiagnóstico laboral y de capacitación de Axia RH enlaza a este (2.1). La fr. XXVI Bis de A7 ya estaba corregida (C-15).

**Nota de Cerebro (21/12/2026, C-8), versión 1.2:** atiende dos encargos de Axia NOMs: el aviso simplificado lleva el domicilio de AEXIS (6), las citas remiten a la especificación del autodiagnóstico NOMs v1.0 y se adoptan sus mejoras del motor común (1.1). No cambian AD-1 a AD-4 ni el banco de preguntas.

**Alcance:** producto **público y gratuito de AEXIS, separado de la línea** (D6): cuestionario sin cuenta con tres rutas, resultado gratuito sin datos, informe en PDF por correo, aviso de privacidad del prospecto y plan de arranque cuando el prospecto contrata Axia REPSE. **Es el único documento de la línea con membrete de AEXIS.** Prioridad C.

---

## 1. Motor común con Axia NOMs

- Mismo motor, pantallas (sus secciones 3.1 a 3.7), envío del informe (4.0 y 6.2), aviso (3.6) y conservación (8) que el autodiagnóstico de Axia NOMs, con los cambios de esta especificación (AD-2).
- **Registro común del prospecto** con AUTODIAG_PRODUCTO = REPSE (NOMs · REPSE). Atendido por Axia Plataforma el 21/12/2026 (diccionario v1.28, 15).
- Las variables AUTODIAG_PROSPECTO, AUTODIAG_RESPUESTAS, AUTODIAG_CONTACTO_COMERCIAL, AUTODIAG_FECHA, AUTODIAG_NOMBRE, AUTODIAG_EMPRESA, AUTODIAG_CORREO, AUTODIAG_AVISO_VERSION y AUTODIAG_AVISO_URL valen para los dos productos; las dos últimas se guardan por producto, porque cada aviso tiene texto propio. También son comunes AUTODIAG_ENVIO_ESTADO, AUTODIAG_ENVIO_FECHA y AUTODIAG_LIMITE_DIARIO. AUTODIAG_PROSPECTO suma la aceptación expresa (Sí · No aplica) con fecha y hora cuando RP02 = Persona física.
- **Enlaces de Axia NOMs** (pregunta I-T-1 y NOM-017, contratista de tipo «Servicios u obras especializadas») abren este autodiagnóstico con RP01 = «Contrata servicios u obras especializados de otras empresas» preseleccionada (R8). No pasan respuestas ni datos. Atendido por Axia NOMs el 21/12/2026.
- Al enviar, las respuestas se guardan con REPSE_AUTODIAG_BANCO_VERSION; el informe es un PDF con huella que no se regenera con otra versión (R9, RR10).

### 1.1 Mejoras del motor común de Axia NOMs (su sección 1)

| De Axia NOMs | En F7 | Cómo queda |
|---|---|---|
| E-5 Domicilio en el aviso simplificado | **Se adopta** (obligatorio) | Sección 6. Sin AEXIS_RAZON_SOCIAL, AEXIS_DOMICILIO, AEXIS_CORREO_DATOS y AUTODIAG_AVISO_URL, el formulario no se publica |
| E-7 Nota cuando «No sé» no mueve el color | **Se adopta** para S3, S4 y S5 | Informe, apartado 4 |
| E-10 Título de cada hallazgo | **Se adopta** para RP08, S1, S2 y S5, que no lo tenían | RR6 |
| E-12 No guardar respuestas si no se pide el informe | **Se adopta** | Las respuestas viven en el navegador hasta «Enviar informe»; antes no llega nada al servidor. Evita, además, tratar datos patrimoniales de una persona física sin su aceptación expresa |
| E-13 PDF en el servidor | **Se adopta** | Misma excepción a la impresión del navegador que en Axia NOMs |
| E-14 Completar los hallazgos con peso 1 | **Se adopta** | RR6: un resultado que no es verde nunca dice «No encontramos hallazgos graves» |
| E-15 Lista de prospectos y límites contra el abuso | **Se adopta** (es el mismo registro) | Secciones 6.1 a 6.3 de Axia NOMs, con filtro por producto |
| E-1 a E-4, E-6, E-8, E-9 y E-11; tope de 40 preguntas | No se adoptan | Son propias de las normas o de los centros de trabajo. El estado inicial al contratar ya lo fija AD-4 |

---

## 2. Flujo y pantallas

### 2.1 Inicio

- **Título:** Si mañana llegara la STPS a revisar su registro REPSE, o el SAT a revisar a su cliente, ¿qué no podría acreditar?
- **Texto:** Este autodiagnóstico revisa lo que la autoridad pide a una empresa que presta o contrata servicios u obras especializados y le pregunta, en cada punto, si tiene la evidencia. Le toma unos diez minutos. No necesita crear una cuenta. Al terminar verá, sin dar ningún dato, su resultado general. Si quiere el informe con los hallazgos y lo que pediría la autoridad, se lo enviamos por correo.
- Responda por **una sola razón social**. Si su grupo tiene varias, evalúe cada una por separado.
- «No sé» es una respuesta válida. Cuenta como algo que hay que revisar, nunca como cumplimiento.
- **Entrada desde Axia RH:** el autodiagnóstico laboral y de capacitación (`axia-rh/especificaciones/autodiagnostico-rh-y-cya.md`) muestra un enlace a este cuando su señal S-3 es Sí o No sé. Solo abre esta página: no pasa respuestas ni datos (C-17).

### 2.2 Rutas (AD-1)

| Ruta (REPSE_AUTODIAG_RUTA, de RP01 y RP08) | Bloques |
|---|---|
| Prestadora | 1 Perfil → 2 Prueba de la autoridad (áreas A a F) → 3 Señales |
| Orientación («No sé si lo que hago requiere registro», o RP08 = No o No sé) | Perfil (RP01 a RP05) → OR1 a OR5 → si el resultado es «Probablemente necesita registro» y OR5 = Sí, se ofrece continuar con la ruta de prestadora |
| Contratante | RP01, RP02 → K1 a K8 |
| Ambas | Ruta de prestadora y, al final, K1 a K8; un solo informe con dos partes |

### 2.3 Resultado gratuito (sin datos)

Títulos según REPSE_AUTODIAG_SEMAFORO general:
- Rojo: **Hay puntos que hoy no podría acreditar ante la autoridad.**
- Ámbar: **Cumple en parte, pero le falta evidencia.**
- Verde: **Podría acreditar lo que revisamos.**
- Gris (solo Orientación sin necesidad identificada): **Con sus respuestas no identificamos que necesite registro.**

Debajo: Revisamos {{REPSE_AUTODIAG_AREAS}} áreas: {{REPSE_AUTODIAG_AREAS_ROJO}} en rojo, {{REPSE_AUTODIAG_AREAS_AMBAR}} en ámbar y {{REPSE_AUTODIAG_AREAS_VERDE}} en verde. [SI REPSE_AUTODIAG_SENALES no está vacía] Nos dijo algo que, por sí solo, pone en riesgo su registro o la deducción de su cliente; por eso el resultado general es rojo. [FIN SI] [SI ruta Orientación] Se muestra el texto de REPSE_AUTODIAG_ORIENTACION (RR8). [FIN SI]

### 2.4 Datos para el informe

Los de Axia NOMs (nombre, empresa, correo, teléfono; casilla sin marcar «No deseo que AEXIS me contacte para ofrecerme sus servicios»), el aviso simplificado (sección 6) y, [SI RP02 = Persona física] casilla obligatoria, sin marcar: «☐ Acepto que AEXIS trate mis respuestas sobre mi situación fiscal y de seguridad social para preparar mi informe, conforme al aviso de privacidad.» [FIN SI]

**Botón «Enviar informe»:** exige los cuatro datos, que se haya mostrado el aviso simplificado y, con persona física, la casilla de aceptación expresa.

---

## 3. Banco de preguntas v0.1 (REPSE_AUTODIAG_BANCO)

Tabla con versión y vigencia por fila, administrada por AEXIS. Columnas: clave · ruta · bloque · área · texto · opciones · se muestra si · peso · fundamento · estado de verificación · evidencia que pediría la autoridad · hallazgo si falta · pasa a (plan de arranque). Solo entran filas con fundamento ✔ o ◐ marcado como buena práctica; ninguna cifra en el texto.

El contenido de la v0.1 es el del corte, VI.2, que se transcribe sin cambios:

Columnas: clave · texto para el prospecto · opciones · se muestra si · peso (3 = lo que la autoridad revisa primero o causa de cancelación; 2 = revisado en la inspección o requisito fiscal; 1 = refuerza la prueba) · fundamento y estado · evidencia que pediría la autoridad · hallazgo en el informe si falta · pasa a (AD-4). Opciones de evidencia (OE): «Sí, y lo puedo mostrar · Sí, pero no tengo el documento · No · No sé».

**Bloque 1 — Perfil**

| Clave | Pregunta | Opciones | Se muestra si | Uso |
|---|---|---|---|---|
| RP01 | ¿Qué describe mejor a su empresa? | Presta servicios u obras especializados a otras empresas con su propio personal · Contrata servicios u obras especializados de otras empresas · Las dos cosas · No sé si lo que hago requiere registro | Siempre | Ruta (AD-1) |
| RP02 | ¿Su empresa es persona moral o persona física? | Persona moral · Persona física con actividad empresarial | Siempre | Casilla de aceptación expresa (II.4) |
| RP03 | ¿Cuántas personas trabajadoras tiene en total? | Número entero mayor que cero | Prestadora, Ambas, Orientación | Informe (muestra de entrevistas); al contratar, lo sustituye el alta de Axia RH |
| RP04 | ¿Cuántas de ellas prestan servicios a sus clientes? | Número entero, no mayor que RP03 | Ídem | Muestra de entrevistas del Protocolo (1 a 50: todas; 51 a 100: la mitad; más de 100: 40 %), desde REPSE_TABLA_PLAZOS |
| RP05 | ¿Dónde trabaja ese personal? | En instalaciones de los clientes · En instalaciones de su empresa · En ambas | Ídem | Activa E4 y F3; remisión a Axia NOMs (R10) |
| RP06 | ¿Con cuántos clientes tiene hoy contratos de servicios? | 1 · 2 a 5 · 6 a 20 · Más de 20 | Prestadora, Ambas | Prioridad del informe |
| RP07 | ¿Algún cliente representa más de la mitad de lo que factura? | Sí · No · No sé | Prestadora, Ambas | Materialidad reforzada (F5-2, por concentración) |
| RP08 | ¿Su empresa tiene registro REPSE? | Sí, vigente · Venció, pero presenté la renovación a tiempo · Venció o lo cancelaron · Lo solicité por primera vez y está en trámite · No · No sé | Prestadora, Ambas | «No» y «No sé» llevan a la Orientación; «Venció o lo cancelaron» es señal roja (RR5) |
| RP09 | ¿En qué mes y año vence su registro? | Mes y año; «No sé» | RP08 = Sí, vigente | Ventana de renovación (R5); si la ventana está abierta, activa A5 |

**Orientación — ¿necesita registro?** (Sí / No / No sé)

| Clave | Pregunta | Fundamento | Uso |
|---|---|---|---|
| OR1 | ¿Su personal trabaja para otra empresa, en sus instalaciones o a distancia, prestándole un servicio o haciéndole una obra? | LFT 13 ✔ | Sin «Sí», no hay servicio a terceros |
| OR2 | Mientras trabaja para esa empresa, ¿su personal recibe las instrucciones del día a día de personas de esa empresa? | LFT 12 ✔ | «Sí» o «No sé»: resultado de subcontratación de personal (RR8) |
| OR3 | ¿Ese servicio forma parte de lo que hace la otra empresa como actividad principal, o de su objeto social? | LFT 13 ✔; Décimo Quinto ✔ | «Sí»: no puede prestarse como servicio especializado |
| OR4 | ¿El servicio requiere capacitación, equipo, certificaciones o experiencia propios de su empresa? | Disposiciones, Octavo (carácter especializado) ✔ | Orienta si es especializado |
| OR5 | ¿Ya presta hoy ese servicio a alguna empresa? | LFT 15 y 1004-C ✔ | Con registro necesario: rojo si ya presta |

**Bloque 2 — La prueba de la autoridad (prestadora)**

*Área A · Registro (F1)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| A1 | ¿Tiene a la mano su aviso de registro vigente, con su código QR, y la lista de actividades registradas? | OE | RP08 = Sí, vigente | 3 | LFT 13 y 15; Décimo Segundo y Décimo Tercero ✔; Protocolo, anexos 1 y 2 ✔ | Aviso con QR; consulta del padrón | No tiene a la mano el aviso de registro: es lo primero que se revisa en cualquier visita | F1 |
| A2 | ¿Cada servicio que presta hoy corresponde a una actividad registrada en su aviso? | Sí, todos · Algunos no · No sé | RP08 = Sí, vigente | 3 | Octavo y Décimo Quinto ✔ | Aviso y contratos con el folio de la actividad | Presta servicios que no están registrados: es causa de cancelación (señal roja RR5) | F1, F2 |
| A3 | ¿Las actividades registradas están en su objeto social vigente (o en su constancia de situación fiscal, si es persona física)? | OE | RP08 = Sí, vigente | 2 | Octavo, numeral 3 (mod. 2024) ✔ | Acta y reformas; constancia | Sus actividades registradas no constan en su objeto social | F1 |
| A4 | ¿Hoy sus opiniones de cumplimiento ante el SAT, el IMSS y el INFONAVIT son positivas? | Sí, las tres, y las puedo mostrar · Alguna no es positiva · No las he revisado este mes · No sé | RP08 ≠ No | 3 | LFT 15; Octavo 2 y Décimo Quinto ✔ | Opiniones con fecha | Una opinión negativa impide renovar y, con créditos firmes, es causa de cancelación | F1 (F1-4) |
| A5 | ¿Ya presentó la renovación y tiene su folio de ingreso? | OE | La ventana calculada con RP09 está abierta o RP08 = Venció, pero presenté… | 3 | Décimo Sexto (mod. 2024) ✔; D8 | Folio de ingreso | Su ventana de renovación está abierta y no ha presentado: si vence sin presentar, el registro se cancela | F1 |
| A7 | ¿Su empresa está afiliada al Instituto FONACOT y puede mostrar la constancia? | OE | RP08 ≠ No | 3 | Validación del portal del REPSE, confirmada por el usuario (19/12/2026); LFT 132 fr. XXVI Bis ✔ (C-15, V-7) | Constancia de afiliación | Sin afiliación al Instituto FONACOT, el portal del REPSE no deja avanzar el trámite | F1 |
| A6 | Cuando renovó su registro, ¿avisó a sus clientes y puede probarlo? | OE; «Todavía no he renovado» | RP08 = Sí, vigente | 1 | Décimo Octavo, segundo párrafo (mod. 2024) ✔ | Correo o constancia de entrega | No puede probar que avisó a sus clientes la renovación | F1 (F1-5) |

*Área B · Contratos (F2)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| B1 | ¿Tiene contrato de servicios por escrito, firmado por las dos partes, con cada cliente al que presta servicios hoy? | OE | Prestadora, Ambas | 3 | LFT 14 ✔; Protocolo ✔ | Contratos firmados | Presta servicios sin contrato firmado con algún cliente | F2 |
| B2 | ¿Sus contratos dicen el objeto, el número aproximado de personas, los domicilios donde se presta el servicio, el inicio y el término, y su registro con el folio de cada actividad? | OE | B1 ≠ No | 3 | LFT 14; Décimo Octavo ✔; Protocolo, anexos 1, 2 y 4 ✔ | Contrato con esos datos | A sus contratos les falta contenido que revisa la inspección | F2 (modelo de la Empresa o lista de revisión) |
| B3 | Al firmar cada contrato, ¿dejó constancia de que revisó que el servicio no forma parte del objeto social ni de la actividad principal del cliente? | OE | B1 ≠ No | 2 | LFT 13 ✔; Décimo Quinto ✔ | Constancia de situación fiscal u objeto social del cliente, con fecha | No puede probar que revisó la actividad de su cliente | F2 (F2-3) |
| B4 | ¿El número de personas que hoy atiende a cada cliente se parece al que dice su contrato? | Sí · En algún contrato no · No sé | B1 ≠ No | 2 | LFT 14 ✔; Protocolo (número aproximado) ✔ | Asignación frente al contrato | El personal asignado no coincide con el contrato | F2 (F2-7) |
| B5 | ¿Todos los contratos en los que sigue prestando el servicio están vigentes o prorrogados por escrito? | Sí · Alguno venció · No sé | B1 ≠ No | 2 | LFT 14 ✔ (contrato por escrito) | Contrato o convenio de prórroga | Presta servicios con contratos vencidos | F2 (F2-6) |

*Área C · Informes al IMSS y al INFONAVIT (F4)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| C1 | ¿Tiene los acuses del ICSOE (IMSS) de los últimos tres cuatrimestres? | OE | RP08 ≠ No | 3 | LSS 15-A ✔; Protocolo (últimos tres acuses) ✔ | Acuses | Le faltan acuses del ICSOE; la constatación pide los tres últimos | F4 |
| C2 | ¿Tiene los acuses del SISUB (INFONAVIT) de los últimos tres cuatrimestres? | OE | RP08 ≠ No | 3 | Ley del INFONAVIT 29 Bis ✔; Protocolo ✔ | Acuses | Le faltan acuses del SISUB | F4 |
| C3 | ¿Los contratos y personas que informa en el ICSOE y el SISUB coinciden con su SUA y su nómina? | Sí · No · No lo he comparado | C1 o C2 ≠ No | 2 | Quinto de las disposiciones (intercambio con IMSS, SAT e INFONAVIT) ✔ | Acuses, cédula del SUA, CFDI de nómina | Lo que informa no coincide con su SUA o su nómina: la STPS cruza esa información | F4 |

*Área D · Lo que su cliente necesita para deducir (F4)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| D1 | Por cada pago de su cliente, ¿le entrega los CFDI de nómina del personal que le prestó el servicio, el entero de retenciones y los pagos de cuotas al IMSS y de aportaciones al INFONAVIT? | OE | Prestadora, Ambas | 3 | LISR 27 fr. V ✔; CFF 81 fr. XLV ✔ | Paquete por pago con acuse | Sin esta documentación, su cliente no puede deducir el pago | F4 (F4-2) |
| D2 | ¿Le entrega la declaración y el pago del IVA a más tardar el último día del mes siguiente a aquel en que le pagó? | OE | Ídem | 3 | LIVA 5o. fr. II ✔ | Declaración y acuse de pago, con fecha de entrega | Sin esta documentación a tiempo, su cliente pierde el acreditamiento del IVA | F4 (F4-2, F4-3) |
| D3 | ¿Puede probar qué entregó y cuándo (correo con acuse o constancia firmada)? | Sí · No · No sé | D1 o D2 ≠ No | 2 | CFF 81 fr. XLV ✔ (la infracción es no entregar) | Bitácora o acuses de envío | No puede probar las entregas a su cliente | F4 |
| D4 | Al entregar la nómina, ¿incluye solo a las personas que atendieron a ese cliente en ese periodo? | Sí · No, envío toda la nómina · No sé | D1 ≠ No | 1 | LISR 27 fr. V ✔ («personal que le proporcionó el servicio»); LFPDPPP 2025 (minimización) ◐ | Paquete filtrado | Entrega datos personales de más | F4 |

*Área E · Personal y evidencia del servicio (F5 y Axia RH)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| E1 | ¿Sabe, mes por mes, qué personas atendieron cada contrato y en qué actividad registrada? | OE | Prestadora, Ambas | 3 | LFT 13 y 14 ✔; Protocolo (personal que realiza el objeto) ✔ | Asignación por contrato y periodo | No puede probar quién prestó cada servicio | F5 (asignación, P2) |
| E2 | ¿Tiene, cada mes y por contrato, evidencia de que el servicio se prestó (órdenes de servicio, reportes, entregables, actas), fechada cuando ocurrió? | OE | Ídem | 2 (3 si RP07 = Sí) | Materialidad (c); CFF 29-A fr. IX y 49 Bis ✔ | Expediente por contrato y mes | No tiene evidencia de que el servicio existió; el SAT puede desconocer el CFDI | F5 |
| E3 | ¿Todo su personal tiene contrato individual firmado, está dado de alta en el IMSS y recibe su CFDI de nómina en cada periodo de pago? | OE | Ídem | 3 | LFT 24 y 25 ✔; LSS ✔; Protocolo (indicadores 9, 12 y 13 de F6) ✔ | Contratos, altas, CFDI | Hay personal sin contrato, sin alta o sin recibo | Axia RH; F6 |
| E4 | En las instalaciones de sus clientes, ¿su personal lleva una identificación de su empresa (credencial o gafete)? | OE | RP05 incluye clientes | 1 | Décimo Séptimo ✔ | Registro de credenciales | Su personal no está identificado en las instalaciones del cliente | F5; Axia RH (P11) |
| E5 | ¿Tiene constancias de capacitación de su personal, de los últimos doce meses, relacionadas con la actividad que presta? | OE | Prestadora, Ambas | 2 | LFT 153-A ✔; Protocolo ✔ | Constancias | Falta capacitación acorde con la actividad | Axia CYA |
| E6 | ¿Las instrucciones del día a día las da una persona de su empresa (coordinador o supervisor), y no personal del cliente? | Sí, siempre · A veces el cliente · No, las da el cliente · No sé | Ídem | 3 | LFT 12 ✔; anexo 5, pregunta 15 ✔ | Coordinador designado; órdenes dirigidas a él | El cliente dirige a su personal: es la señal principal de subcontratación de personal (señal roja si no es «Sí, siempre») | F2 (coordinador), F5 |
| E7 | ¿El equipo y las herramientas que usa su personal son de su empresa? | Sí · Parte es del cliente · No · No sé | Ídem | 1 | Anexo 5, pregunta 19 ✔; Octavo (equipamiento propio) ✔ | Inventario y resguardos | Su personal trabaja con equipo del cliente | F5 |

*Área F · Preparación para una visita (F6)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| F1 | Si hoy llegara una visita, ¿podría reunir en una hora el aviso, los contratos vigentes, los últimos tres acuses del ICSOE y del SISUB, la última cédula del SUA y los recibos de nómina del último mes? | Sí · Parte · No · No sé | Prestadora, Ambas | 2 | Protocolo, anexos 1 y 2 ✔; RGITAS 29 (extraordinaria sin aviso) ✔ | Expediente de constatación | No podría exhibir a tiempo lo que pide una visita; lo que no se exhibe queda asentado | F6 |
| F2 | ¿Tiene una persona, y un suplente, designados para atender una visita de la STPS en cada domicilio? | Sí · No · No sé | Ídem | 1 | Protocolo ✔; F6, R3 | Designación con facultades | Nadie está designado para atender una visita | F6 |
| F3 | Si inspeccionan a su cliente, ¿podría enviarle el mismo día la lista del personal asignado a esa instalación con sus constancias de alta en el IMSS? | Sí · No · No sé | RP05 incluye clientes | 1 | Protocolo, anexo 3 ✔ | Carpeta del Cliente (F6-4) | Su cliente no podría acreditar en su inspección al personal que usted le asigna | F6 |

**Bloque 3 — Señales** (Sí / No / No sé; prestadora y ambas)

| Clave | Pregunta | Efecto | Fundamento |
|---|---|---|---|
| S1 | ¿Personas que no son trabajadoras de su empresa ejecutan, junto con su personal, el mismo servicio que usted presta a algún cliente? | «Sí» o «No sé»: señal roja (RR5) | LFT 12 ✔; F2-4 (en la plataforma, alerta) |
| S2 | ¿Alguno de los servicios que presta forma parte de la actividad principal de su cliente o de su objeto social? | «Sí» o «No sé»: señal roja | LFT 13 ✔; Décimo Quinto ✔ |
| S3 | ¿Alguno de sus clientes es de su mismo grupo (mismos socios o administración)? | Prioridad de E2; nota de materialidad reforzada | LFT 13, segundo párrafo ✔; F5-2 |
| S4 | ¿Factura servicios antes de prestarlos, o servicios cuyo resultado no queda en manos del cliente? | Prioridad de E2 | F5-2 (factores); CFF 29-A fr. IX ✔ |
| S5 | En los últimos doce meses, ¿recibió una visita, notificación o requerimiento de la STPS, el IMSS, el INFONAVIT o el SAT sobre subcontratación? | Primer hallazgo del informe: revisar si hay plazos abiertos | Décimo Quinto ✔; RGITAS 36 ✔ |

**Ruta de contratante — Sus proveedores** (OE salvo que se indique)

| Clave | Pregunta | Peso | Fundamento | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|
| K1 | Antes de contratar, ¿verifica en el padrón público que el proveedor tenga registro vigente con la actividad que le va a prestar? | 3 | LISR 27 fr. V; LIVA 5o. fr. II ✔ | Sin esa verificación, el pago no es deducible ni el IVA acreditable | F3 |
| K2 | ¿Vuelve a verificar el registro mientras dura el contrato (por ejemplo, antes de cada pago)? | 2 | Buena práctica ◐ (la ley no fija frecuencia) | Un registro cancelado a media relación no se detectaría | F3 |
| K3 | ¿El servicio que contrata queda fuera de su objeto social y de su actividad principal? (Sí / No / No sé) | 3; «No» o «No sé» es señal roja | LFT 13 ✔; CFF 15-D ✔ | El servicio puede ser subcontratación prohibida: sin efectos fiscales y con multa al beneficiario (T1) | F3 |
| K4 | Por cada pago, ¿obtiene del proveedor los CFDI de nómina del personal que le prestó el servicio, el entero de retenciones y los pagos al IMSS y al INFONAVIT? | 3 | LISR 27 fr. V ✔ | Ese pago no es deducible | F3 |
| K5 | ¿Obtiene la declaración y el pago del IVA del proveedor a más tardar el último día del mes siguiente a su pago? | 3 | LIVA 5o. fr. II ✔ | Debe presentar complementaria y disminuir el acreditamiento | F3 |
| K6 | ¿Tiene contrato por escrito con cada proveedor, con objeto, número aproximado de personas y registro y folio de la actividad? | 2 | LFT 14 ✔; Décimo Octavo ✔ | Contrato sin el contenido legal | F3 |
| K7 | ¿Puede probar que recibió el servicio (entregables, órdenes, actas)? | 2 | Materialidad (c) | La deducción no se sostiene sin prueba del servicio | F3 |
| K8 | ¿El personal del proveedor recibe instrucciones solo de su propio coordinador? (Sí / A veces de nosotros / No / No sé) | 3 | LFT 12 y 14 ✔ (responsabilidad solidaria) | Si lo dirige usted, el personal puede considerarse suyo | F3 |

---

## 4. Reglas del resultado (RR)

- **RR1. Valor de cada respuesta de evidencia (OE):** «Sí, y lo puedo mostrar» = Acreditable; «Sí, pero no tengo el documento» = Declarado sin evidencia; «No» = Falta; «No sé» = No sabe (se califica como Falta; el texto del informe distingue). En preguntas de opción propia, la primera opción es Acreditable y las demás, Falta.
- **RR2. Peso 3:** cualquier valor distinto de Acreditable pone el área en **rojo**.
- **RR3. Peso 2:** Falta, No sabe o Declarado sin evidencia ponen el área en **ámbar**. **Peso 1:** dos o más respuestas no acreditables de peso 1 en un área la ponen en ámbar.
- **RR4.** Área **verde** si no cae en RR2 ni RR3.
- **RR5. Señales rojas** (resultado general en rojo aunque todas las áreas estén en verde): RP08 = Venció o lo cancelaron; A2 = Algunos no o No sé; E6 distinto de «Sí, siempre»; S1 o S2 en Sí o No sé; K3 en No o No sé. RP08 = «Venció, pero presenté la renovación a tiempo» **no** es señal roja (D8): pone el área A en ámbar.
- **RR6. Hallazgos principales (3 a 5):** primero las señales rojas; luego las preguntas de peso 3 en Falta o No sabe en este orden de áreas: Registro, Personal y evidencia del servicio, Lo que su cliente necesita, Contratos, Informes, Preparación; luego las de peso 3 Declarado sin evidencia; luego, RP08 = «Venció, pero presenté la renovación a tiempo»; si no se juntan tres, se completan solo hasta tres con peso 2 y, si aún faltan, con peso 1 (no acreditables, en el mismo orden de áreas). Máximo cinco. Con S5 = Sí, el primer hallazgo es revisar los plazos abiertos de esa actuación.
  - Si no hay ninguno, el informe dice que no se encontraron hallazgos graves. **Garantía:** eso solo ocurre con resultado verde.
  - **Ruta Ambas:** la regla se aplica por separado a cada parte del informe. **Ruta Orientación:** no hay hallazgos; el informe lleva el texto de RR8 (sección 5).
  - **Textos de los hallazgos que no vienen de una pregunta con columna «Hallazgo»:**

    | Origen | Hallazgo | Evidencia que pediría | Fundamento |
    |---|---|---|---|
    | RP08 = Venció o lo cancelaron | Presta servicios especializados sin registro vigente: se sanciona con multa y su cliente no puede deducir el pago ni acreditar el IVA | Aviso de registro vigente | LFT 13, 15 y 1004-C; LISR 27 fr. V; LIVA 5o. fr. II |
    | RP08 = Venció, pero presenté la renovación a tiempo | Su registro venció y la renovación sigue en trámite: mientras no se resuelva, necesita probar que la presentó a tiempo | Acuse de la renovación con folio de ingreso y fecha | Disposiciones, Décimo Sexto (mod. 2024) |
    | S1 en Sí o No sé | Personas que no son trabajadoras de su empresa pueden estar ejecutando el mismo servicio: la autoridad puede verlo como subcontratación de personal | Lista del personal que presta cada servicio, con su contrato y su alta en el IMSS | LFT 12 y 13 |
    | S2 en Sí o No sé | Un servicio puede formar parte de la actividad principal o del objeto social de su cliente: en ese caso no puede prestarse como especializado | Constancia de situación fiscal u objeto social del cliente, con fecha | LFT 13; Disposiciones, Décimo Quinto |
    | S5 en Sí | Recibió una visita o un requerimiento en los últimos doce meses: revise primero si tiene plazos abiertos | Documento notificado, respuesta y acuse | Disposiciones, Décimo Quinto; RGITAS 36 |

- **RR7. Resultado general:** rojo si hay un área roja o una señal roja; ámbar si hay un área ámbar; verde en otro caso.
- **RR8. Orientación:** OR2 en Sí o No sé → «Lo que describe parece subcontratación de personal, que la ley prohíbe aunque haya registro» (rojo, con el texto de la sección 5, apartado 7). Si no: OR1 = Sí, OR3 = No y OR4 = Sí → «Probablemente necesita registro»: rojo si OR5 = Sí, ámbar si OR5 = No. OR3 = Sí → «Ese servicio no puede prestarse como servicio especializado a esa empresa» (rojo si OR5 = Sí, ámbar si no). En otro caso → «Con sus respuestas no identificamos que necesite registro; si presta servicios a otras empresas, revíselo con un especialista» (gris).
- **RR9. Ruta Ambas:** dos resultados generales (prestadora y contratante) y uno combinado con RR7.
- **RR10.** Al enviar, cada respuesta se guarda con REPSE_AUTODIAG_BANCO_VERSION; quien ya empezó termina con la versión con que empezó; el informe no se regenera con otra versión.

**Áreas** (para los conteos): A Registro · B Contratos · C Informes al IMSS y al INFONAVIT · D Lo que su cliente necesita para deducir · E Personal y evidencia del servicio · F Preparación para una visita · K Sus proveedores (solo rutas Contratante y Ambas). Las preguntas del perfil y las señales no forman área.

---

## 5. Informe

PDF con membrete de AEXIS (AEXIS_MEMBRETE), generado **en el servidor** con las respuestas guardadas y la versión del banco. Archivo: «Autodiagnostico de servicios especializados - {{AUTODIAG_FECHA}}.pdf».

**Ruta Orientación:** los apartados 3 a 6 no se imprimen; en su lugar va el texto de REPSE_AUTODIAG_ORIENTACION. Los demás se renumeran.

**Correo** (a nombre de AEXIS, con AEXIS_CORREO_RESPUESTAS como dirección de respuesta; notificaciones 8.5, regla 7). **Asunto:** Su autodiagnóstico de servicios especializados (REPSE). **Cuerpo:** {{AUTODIAG_NOMBRE}}: le enviamos el informe del autodiagnóstico que respondió el {{AUTODIAG_FECHA}} para {{AUTODIAG_EMPRESA}}. En él encontrará sus principales hallazgos y lo que pediría la autoridad en cada uno. Si quiere revisarlo con nosotros, responda este correo. Adjunto: informe en PDF.

**Portada:** Autodiagnóstico de servicios u obras especializados · {{AUTODIAG_EMPRESA}} · Fecha: {{AUTODIAG_FECHA}} · Versión del cuestionario: {{REPSE_AUTODIAG_BANCO_VERSION}}.

1. **Cómo leer este informe** (texto fijo): Este informe resume lo que usted respondió sobre una razón social. Le dice, en cada punto que revisa la autoridad, si podría mostrar la evidencia que pediría. No es un dictamen ni una opinión legal: se basa en sus respuestas; no revisa documentos ni consulta el padrón público del registro. Los colores significan: **Verde:** podría acreditar lo que revisamos. **Ámbar:** cumple en parte o lo hace sin documento que lo pruebe. **Rojo:** falta algo que la autoridad revisa primero, o no sabe si lo tiene. Este resultado vale solo para la razón social que evaluó; si su grupo tiene varias, evalúe cada una por separado. [SI RP01 = Las dos cosas] El informe tiene dos partes: como prestadora y como contratante. [FIN SI]
2. **Resultado general** (texto de 2.3).
3. **Resultado por área:** Registro · Contratos · Informes al IMSS y al INFONAVIT · Lo que su cliente necesita para deducir · Personal y evidencia del servicio · Preparación para una visita [· Sus proveedores]. Orden: rojo, ámbar, verde.
4. **Sus principales hallazgos** (RR6): título (lo que falta, de la columna «Hallazgo»), por qué importa, lo que pediría la autoridad (columna «Evidencia»), fundamento; con las notas de Axia NOMs (4.4) para «Sí, pero no tengo el documento» y «No sé». [SI ninguno] No encontramos hallazgos graves en lo que nos respondió. [FIN SI] [SI S3, S4 o S5 en No sé] **Por confirmar.** Nos dijo que no sabe {{lista: «si algún cliente es de su mismo grupo» · «si factura servicios antes de prestarlos o sin un resultado que quede en manos del cliente» · «si recibió una visita, notificación o requerimiento en los últimos doce meses»}}. Confírmelo: cambia la prioridad de lo que tiene que atender. [FIN SI]
5. [SI RP09 con mes] **Su renovación:** Su registro vence en {{REPSE_AUTODIAG_VENCIMIENTO}}. Puede presentar la renovación de {{REPSE_AUTODIAG_VENTANA_INICIO}} a {{REPSE_AUTODIAG_VENTANA_FIN}}; le recomendamos hacerlo en el primer mes, para que la resolución llegue antes del vencimiento. Si no la presenta en ese plazo, el registro se cancela y tendría que inscribirse de nuevo. [FIN SI]
6. **Lo que se comprueba en las entrevistas** (texto fijo, R6; solo rutas Prestadora y Ambas): En una inspección, la autoridad entrevista por separado a una parte de su personal; con {{RP04}} personas, la muestra puede ser de {{REPSE_AUTODIAG_MUESTRA}}. Pregunta quién le paga y cuántos recibos recibe, quién le da instrucciones, de quién es el equipo que usa, dónde trabaja y si ha firmado con otras empresas. Las respuestas deben coincidir con sus contratos, su nómina y la asignación de cada persona. **No prepare respuestas para su personal:** la autoridad lo lee como influencia en la diligencia y, si lo dicho no coincide con los hechos, como indicio de simulación. Lo que hay que corregir son los hechos.
7. [SI E6 ≠ «Sí, siempre», OR2 en Sí o No sé, S1 en Sí o No sé, o K8 ≠ «Sí»] **Subcontratación de personal** (texto fijo, R7): La ley prohíbe poner personal a disposición de otra empresa para que trabaje bajo su dirección, aunque se tenga registro. No se corrige cambiando los contratos: la salida es que el cliente contrate directamente a ese personal, o que su empresa preste un servicio especializado real, con su propia dirección, su equipo y su responsabilidad sobre el resultado. [FIN SI]
8. **Lo que puede costar** (AD-3): Prestar servicios sin registro, o poner personal a disposición de otra empresa, se sanciona con una multa de {{T1_MIN_UMA}} a {{T1_MAX_UMA}} veces la Unidad de Medida y Actualización; con el valor vigente al {{UMA_FECHA}}, de {{T1_MIN_PESOS}} a {{T1_MAX_PESOS}}, que también puede imponerse a la empresa que se beneficia. La autoridad fija el monto según la gravedad y las circunstancias; este informe no calcula una multa. Además, sin cifras: la cancelación del registro; la pérdida de la deducción y del acreditamiento del impuesto al valor agregado de su cliente [SI ruta Contratante o Ambas], o de su propia empresa como contratante,[FIN SI] cuando falta la documentación de cada pago; y la infracción por no entregar esa documentación al cliente. Si una misma falta afecta a varias personas trabajadoras, la ley prevé una sanción por cada una. *Nota de Cerebro (21/12/2026, C-15; V-8 aprobada por el usuario «Sí, sin cifra»): LFT 992 y 1004-C ✔; sin cifra por persona.*
9. **Lo que no se ve sin revisión** (texto fijo): Este autodiagnóstico no revisa el contenido de sus contratos, acuses, recibos ni avisos, ni consulta el padrón público del registro. Un documento incompleto, vencido o con datos que no coinciden no acredita el cumplimiento. Para eso hace falta revisar su expediente. [SI RP05 incluye clientes] Las obligaciones de seguridad y salud de su personal en las instalaciones de sus clientes se revisan en el autodiagnóstico de seguridad y salud en el trabajo de AEXIS: {{enlace al autodiagnóstico de Axia NOMs}}. [FIN SI]
10. **Siguiente paso** (texto comercial de AEXIS, fijo): Si quiere que revisemos su registro, sus contratos y su expediente, y que ordenemos la evidencia que le falta, responda el correo con el que recibió este informe.

**Pie:** Informe generado a partir de las respuestas del {{AUTODIAG_FECHA}}, versión {{REPSE_AUTODIAG_BANCO_VERSION}} del cuestionario. Sus datos se tratan conforme al aviso de privacidad del autodiagnóstico ({{AUTODIAG_AVISO_URL}}).

---

## 6. Aviso de privacidad del prospecto

El de Axia NOMs, sin modificar sus documentos: el simplificado es la sección 3.6 de su especificación v1.0; el integral, la 3.2 de «Pantallas, informe y aviso de privacidad», que ya lleva el domicilio. Con estos cambios:

- **Nombre:** «Aviso de privacidad integral del autodiagnóstico de servicios u obras especializados».
- **Apartado 2, b):** «Respuestas del autodiagnóstico sobre su empresa, con la fecha y la hora en que se dieron. Si usted es persona física con actividad empresarial, algunas respuestas se refieren a su situación fiscal y de seguridad social; para tratarlas le pedimos su aceptación expresa en el formulario.» Se suprime «Las respuestas del autodiagnóstico se refieren al centro de trabajo y no a personas.»
- **Apartado 7:** igual («Si su empresa contrata a AEXIS, las respuestas pasan a formar parte del servicio contratado…»).
- **Aviso simplificado:** «{{AEXIS_RAZON_SOCIAL}}, con domicilio en {{AEXIS_DOMICILIO}}, usará su nombre, empresa, correo y teléfono para enviarle el informe de este autodiagnóstico y, si no lo rechaza abajo, para ofrecerle sus servicios. Sus respuestas sobre su empresa sirven para preparar el informe. No le pedimos datos sensibles ni datos de sus trabajadores. Consulte el aviso de privacidad integral en {{AUTODIAG_AVISO_URL}}.»
- **Casilla de aceptación expresa:** obligatoria para enviar el informe. La LFPDPPP vigente (art. 7) pide consentimiento expreso para datos financieros o patrimoniales, y las respuestas de una persona física con actividad empresarial sobre su situación fiscal y de seguridad social lo son (C-17).

---

## 7. Plan de arranque al contratar (AD-4)

Cuando el prospecto contrata Axia REPSE dentro del plazo de conservación (12 meses), Consultoría AEXIS vincula a mano su cuestionario con la Empresa. El sistema puede sugerir coincidencias por correo o nombre, pero nunca vincula solo (Axia NOMs, 7):

- **Cada respuesta distinta de «Sí, y lo puedo mostrar»** se vuelve un pendiente inicial de la función de la columna «Pasa a», con estado **«Declarado sin evidencia»** (si respondió «Sí, pero no tengo el documento») o **«Por revisar»** (cualquier otra).
- **Las respuestas «Sí, y lo puedo mostrar»** se vuelven una tarea «Carga la evidencia de lo que nos dijiste que tienes», sin estado de cumplimiento.
- **Nada entra como «Cuenta»** ni cambia un semáforo de la línea, que se calcula solo con los datos reales.
- **Perfil** (RP03 a RP06, RP09): se muestra como dato sugerido en la captura inicial (aviso, contratos, alta) y se sustituye por el aviso de F1, los contratos de F2 y el alta de Axia RH.
- **Ruta de contratante** (R9 de F3): K1 y K2 → verificación del Proveedor y revisión mensual (F3, 3); K3 → verificación de la Empresa (F3, 3.4); K4 y K5 → documentación de cada pago (F3, 6); K6 → Anexo REPSE del contratante (F3, 4.3); K7 → recepción y expediente (F5, 2.2); K8 → guía al área usuaria y Reforzado (F3, 4.4).
- **Respuestas que remiten a otra línea** (E3 → Axia RH; E5 → Axia CYA): pendiente en esa línea si está contratada; si no, se muestran solo en el informe.
- Si el prospecto contrata después de los 12 meses, sus respuestas ya se suprimieron y la línea empieza sin plan de arranque.

---

## 8. Conservación y accesos

- **Antes de «Enviar informe» no se guarda nada en el servidor:** ni respuestas ni datos de contacto a medio llenar. Se puede contar cuántas personas empiezan y terminan, sin identificarlas.
- CONSERVACION_AUTODIAG_PROSPECTO: 12 meses desde AUTODIAG_ENVIO_FECHA; si nunca se entregó, desde la solicitud (bitácora y conservación v1.5, 4.3). No alcanza lo que pasó a la línea por el plan de arranque, que sigue la conservación de la función a la que pasó.
- Respuestas e informes: solo Administración AEXIS y Consultoría AEXIS (reportes comerciales separados por AUTODIAG_PRODUCTO).
- AUTODIAG_CONTACTO_COMERCIAL = «No» si el prospecto lo pide después de recibir el informe; el informe y la conservación siguen.

---

## 9. Variables

### 9.1 Reutilizadas

AUTODIAG_* comunes con Axia NOMs (sección 1) · AEXIS_RAZON_SOCIAL, AEXIS_DOMICILIO, AEXIS_CORREO_DATOS, AEXIS_CORREO_RESPUESTAS, AEXIS_MEMBRETE · UMA_FECHA y tabla de UMA de la base común · REPSE_TABLA_PLAZOS (VENTANA_MESES, MUESTRA_ENTREVISTAS) · REPSE_TABLA_CONSECUENCIAS (T1, T6, T8; T3, T4 y T5 sin cifra) · CONSERVACION_AUTODIAG_PROSPECTO.

### 9.2 De F7

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| REPSE_AUTODIAG_BANCO | T (AEXIS) | Tabla de la sección 3 con versión y vigencia por fila | Cuestionario e informe |
| REPSE_AUTODIAG_BANCO_VERSION | T | Texto (v0.1) | Se guarda con cada respuesta |
| AUTODIAG_PRODUCTO | V del prospecto (común; Axia Plataforma) | NOMs · REPSE | Conservación, informes y reportes por producto |
| REPSE_AUTODIAG_RUTA | V del prospecto | Prestadora · Contratante · Ambas · Orientación | Bloques |
| REPSE_AUTODIAG_SEMAFORO | S | Por área y general: Rojo · Ámbar · Verde · Gris (solo Orientación) | Resultado e informe |
| REPSE_AUTODIAG_AREAS, _AREAS_ROJO, _AREAS_AMBAR, _AREAS_VERDE | S | Enteros | Resultado e informe |
| REPSE_AUTODIAG_SENALES | S | Lista de señales rojas activas (RR5) | Resultado general; hallazgos |
| REPSE_AUTODIAG_HALLAZGOS | S | Lista ordenada de 0 a 5 claves (RR6) | Informe, 4 |
| REPSE_AUTODIAG_VENCIMIENTO, REPSE_AUTODIAG_VENTANA_INICIO, REPSE_AUTODIAG_VENTANA_FIN | S (de RP09 y VENTANA_MESES) | Mes y año | Informe, 5; activa A5 |
| REPSE_AUTODIAG_MUESTRA | S (de RP04 y MUESTRA_ENTREVISTAS) | Número de personas | Informe, 6 |
| REPSE_AUTODIAG_ORIENTACION | S | Resultado de RR8 | Pantalla e informe |
| T1_MIN_UMA, T1_MAX_UMA, T1_MIN_PESOS, T1_MAX_PESOS | S (de T1 y la tabla de UMA) | Números | Informe, 8 |

No se crean variables de empresa, organigrama ni alta.

---

## 10. Pendientes que no bloquean la programación

| Pendiente (corte, VII) | Qué se programa mientras tanto |
|---|---|
| VII.1 Consentimiento expreso de persona física | *Cerrado (C-17):* casilla obligatoria, LFPDPPP art. 7 |
| VII.3 a VII.5 Montos de T5, T3, T4; LFT 992 | *Cerrado (C-15):* T3 y T5 ✔ con cifra en la tabla; T4 ◐ sin cifra; advertencia por persona sin cifra en el apartado 8 (V-8). El texto aprobado del informe (C-14) no muestra las cifras de T3 ni T5 |
| VII.6 Frecuencia de la verificación por la contratante (K2) | Peso 2 como buena práctica |
| VII.7 Textos definitivos del informe y del aviso | Los de las secciones 5 y 6 de esta especificación |

---

## 11. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Prestadora con «Sí, y lo puedo mostrar» en todo | Verde; informe con «Lo que no se ve sin revisión»; al contratar, tareas de carga, nada «Cuenta» |
| 2 | RP08 = Venció o lo cancelaron | Rojo general; primer hallazgo de la señal; T1 y T8 en el informe |
| 3 | RP08 = Venció, pero presenté la renovación a tiempo | Área A ámbar; no es señal roja |
| 4 | RP09 = junio de 2027 | Ventana de marzo a mayo de 2027 en el informe; A5 se muestra si hoy está dentro |
| 5 | E6 = «A veces el cliente» | Rojo general; apartado 7 en el informe |
| 6 | Ruta Orientación con OR1 = Sí, OR3 = No, OR4 = Sí, OR5 = Sí | Rojo «Probablemente necesita registro»; oferta de continuar como prestadora |
| 7 | Ruta Orientación sin necesidad | Gris |
| 8 | RP02 = Persona física sin la casilla | «Enviar informe» deshabilitado |
| 9 | Ruta Ambas | Dos resultados y uno combinado; informe en dos partes |
| 10 | Cambio del banco a v0.2 después de enviar un informe | El informe enviado no cambia |
| 11 | Enlace desde la NOM-017 | Ruta Contratante preseleccionada |
| 12 | RP04 = 80 | Muestra estimada de 40 (50 %) |
| 13 | Prospecto contrata a los 14 meses | Sin plan de arranque |
| 14 | Cierra la página en el resultado gratuito | No queda nada en el servidor |
| 15 | F2 y F3 (peso 1, área F) en No; lo demás acreditable | Área F y resultado general en ámbar; las dos salen como hallazgos |
| 16 | RP08 = Venció, pero presenté la renovación a tiempo, con todo lo demás acreditable | Ámbar; hallazgo de la renovación en trámite; no dice «No encontramos hallazgos graves» |
| 17 | S1 en No sé, con todo lo demás acreditable | Rojo; hallazgo de S1 |
| 18 | S5 en No sé | Nota «Por confirmar»; no mueve el color |
| 19 | Falta AEXIS_DOMICILIO | El formulario no se publica |
| 20 | Ruta Orientación en rojo | Informe con el texto de RR8, sin apartados 3 a 6 |

---

## Impacto en el sistema

- **Sin variables nuevas** respecto del corte del autodiagnóstico (VI.6), salvo **T1_MIN_PESOS y T1_MAX_PESOS**, que se nombran explícitamente (el corte decía «y sus pesos»); son calculadas, no se capturan. Registro por encargo a Axia Plataforma junto con las de VI.6.
- **Versión 1.2 (C-8):** sin variables nuevas de esta línea; usa AUTODIAG_ENVIO_ESTADO, AUTODIAG_ENVIO_FECHA y AUTODIAG_LIMITE_DIARIO, que Axia NOMs ya pidió a Axia Plataforma. Textos nuevos del informe: cinco hallazgos (RR6) y la nota «Por confirmar» (apartado 4).
- **Se precisan:** el estado gris de la ruta Orientación en la pantalla de resultado; la tarea de carga para las respuestas «Sí, y lo puedo mostrar» al contratar (sin estado de cumplimiento); los textos de las secciones 1, 9 y 10 del informe, redactados aquí (pendiente VII.7 del corte).
