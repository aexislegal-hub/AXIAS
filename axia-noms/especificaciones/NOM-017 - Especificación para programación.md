# AXIA NOMs — MÓDULO NOM-017: EQUIPO DE PROTECCIÓN PERSONAL

**Especificación para programación v1.5** · 27/12/2026 · Cerebro de Axia NOMs · Sustituye a la v1.4 (21/12/2026, con aprobación final del usuario), que queda en el historial (commit 0825b07). Aplica el encargo de Axia Compliance del 27/12/2026 sobre la cláusula para contratistas (COMP-CN, especificación v1.0); no cambia los documentos impresos, las filas de la matriz ni las decisiones del usuario. Estado: aprobación final del usuario el 27/12/2026 (PR 221). Las marcas «provisional» junto a una aprobación o decisión son históricas.

**Cambios de la v1.5** (encargo de Axia Compliance del 27/12/2026):

| Sección | Cambio | Origen |
|---|---|---|
| 3.11, 4.7, 5.6 y 10 | **El enlace del contratista sigue activo hasta CT_FIN** para actualizar la lista de su personal; antes vencía en CT_INICIO. También puede cargarla quien contrata o RH | COMP-CN, punto 3; Axia Plataforma, usuarios v1.23, 11 |
| 3.11, 6.3 y 13.2 | **Estado de la cláusula por comunicación** (COMPLIANCE_CN_CUBRE): una hoja no cubre trabajos distintos | COMP-CN, especificación, 2.4 |
| 3.11 | «Ya está en el contrato» abre la confirmación de Axia Compliance | COMP-CN, especificación, 2.2 |
| 3.12, 8 y 10 | **La ronda muestra las medidas abiertas** del contratista y el botón «Registrar una medida» | COMP-CN, especificación, 3 |
| 3.11 y 8 | Al activar Axia NOMs se reutilizan los contratistas ya capturados en Axia Compliance | COMP-CN, especificación, 1 y 8 |
| 17 | Caso 42 ajustado; casos 69 a 78 | — |

**Cambios de la v1.4** (historial; encargo de Axia Compliance del 21/12/2026):

| Sección | Cambio | Origen |
|---|---|---|
| 3.11, 6.3, 8, 13.2 y 14 | Cláusula de seguridad para contratistas (COMP-CN): se ofrece al dar de alta al contratista, antes de la comunicación, y se muestra si está firmada. No bloquea | Axia Compliance, 21/12/2026 (5 a) |
| 3.11, 5.6, 10 y 16 | Aviso de privacidad para el personal de contratistas: texto nuevo, que acompaña a la comunicación | Axia Compliance, 21/12/2026 (5 b); LFPDPPP, arts. 14 y 17 |
| 13.2 y 15 | REPSE_PROVEEDORES y sus campos ya están en el diccionario (v1.28, 14) | Axia Plataforma, 21/12/2026 |
| 17 | Casos 64 a 68 | — |

**Cambios de la v1.3** (historial; 21/12/2026; encargos de Axia REPSE del 20/12/2026 y confirmaciones que pedían la NOM-030 v1.2 y la NOM-019 v1.2):

| Sección | Cambio | Origen |
|---|---|---|
| 3.11, 5.6, 8, 13.2, 13.3, 14 y 15 | Nombres canónicos del catálogo único de proveedores (REPSE_PROVEEDORES). Con «Servicios u obras especializadas»: REPSE_PROVEEDOR_RAZON_SOCIAL y REPSE_PROVEEDOR_FOLIO. Sin Axia REPSE se captura también REPSE_PROVEEDOR_RFC. CT_REPSE_FOLIO se elimina; CT_CONTRATISTA_RAZON_SOCIAL queda solo para «Otro contratista» | Axia REPSE, 20/12/2026 (F3) |
| 3.11 y 3.12 | Se muestra REPSE_PROVEEDOR_ESTADO junto al contratista, solo como información: no bloquea la CT ni el ingreso y no se imprime | Axia REPSE, 20/12/2026 (propuesta de F3); decisión del usuario del 21/12/2026: avisa, no bloquea |
| 3.11 y 8 | El enlace al autodiagnóstico REPSE abre la ruta de contratante, preseleccionada | Axia REPSE, 20/12/2026 (R8 y R10) |
| 3.1 | El paso 3 lee NOM030_DX_DISPONIBLE | NOM-030 v1.2 |
| 3.4, 5.1, 6.3 y 8 | La acción en línea del uso T se crea en el borrador del programa con ACC_EPP_REF; la NOM-017 recibe el aviso de acción concluida o vencida | NOM-030 v1.2 |
| 8 y 12.3 | Evento de revalidación con las medidas de la comisión que llevan CSH_MED_EPP = Sí | NOM-019 v1.2 |
| 16 | Anexos ajustados: contratistas, supervisión y expediente; experiencia | — |
| 17 | Casos 52 y 53 ajustados; casos 58 a 63 | — |

**Cambios de la v1.2** (historial; 18/12/2026; encargos del mapa del 07/12 y del 09/12/2026, y de Axia REPSE del 16/12/2026):

| Sección | Cambio | Origen |
|---|---|---|
| 0 y 12.5 (nueva) | Instalación de cliente: solo lo que es por persona; sin pasos 6 y 7; filas que no aplican | N3.1 de la corrida 4 (decisión del usuario del 09/12/2026) |
| 12.5 b) y c) | Instalación de cliente: responsable y comisión del centro de adscripción; información de riesgos del cliente en lugar del diagnóstico de la NOM-030; uso transitorio con solicitud escrita al cliente | Decisión del usuario del 19/12/2026 |
| 3.1 | Tablero: la fila «Por confirmar si te aplican» depende de que falten preguntas del paso 2, no de NOM017_REQUIERE | A3.1 |
| 3.1 y 3.12 | «Opera» se abre con la selección firmada (paso 4 c). En la ronda, las personas que todavía no pueden hacer tareas expuestas van aparte y no se marcan solas como excepción | A3.5 |
| 3.1, 3.2, 3.8 bis y 11 | Sin Axia CYA activa, RH carga la DC-3 en «Tomó su curso»; se registra, no se valida (NOM017_CONSTANCIA_EXTERNA) | Corrida 4 de Axia NOMs, sección 2; registro, 07/12/2026 |
| 3.9, 5.5, 9.1, 9.3, 11 y 13 | Autorización de descuento en el NOM017-RE: bloque con firma propia, RE_AUTORIZA_DESCUENTO, pantalla aparte en el kiosco | Encargo de Axia RH del 07/12/2026 (decisión del usuario) |
| 3.9 y 5.5 | Valor de reposición obligatorio solo en equipo reutilizable; en desechables no se pide ni se imprime | A3.3 |
| 3.11, 5.6, 8, 13 y 14 | Contratista de servicios u obras especializadas: razón social y folio REPSE del catálogo único de proveedores de Axia REPSE; la verificación de fondo es de Axia REPSE | Encargo de Axia REPSE del 16/12/2026 (D7) |
| 3.13, 3.14 y 14 | Sin cápsulas: «Mi equipo» muestra como repaso las fichas del procedimiento | N3.6 |
| 13.5 (nueva) | Definición de las variables nuevas | — |
| 15 | Pendiente de numeración resuelto (C25 y C26); pendientes nuevos | Nota de Cerebro del 06/12/2026 |
| 16 | Anexos ajustados: NOM017-RE, NOM017-AR (propuesta), CT-SV-EXP y experiencia | — |
| 17 | Caso 2 corregido; casos 2 bis y 34 (reescrito); casos 45 a 57 | — |

A3.2 y A3.4 de la corrida 4 confirmaron lo que ya hace el sistema: no cambian el texto.

**Cambios de la v1.1** (historial; revisión de sencillez y flujo aprobada por el usuario el 06/12/2026; detalle en «NOM-017 - Revisión de sencillez y flujo»):

| Sección | Cambio |
|---|---|
| 0 | Regla de lenguaje de pantalla |
| 1 | Configuración con NOM017_SUPERVISOR_MODO |
| 3.1 | Ruta de ocho pasos (antes doce). Los bloqueos y las evidencias no cambian |
| 3.2 | Títulos de los pendientes en lenguaje común |
| 3.3 | Precargas que solo se confirman; un supervisor por centro por omisión; «Más opciones»; plazos fuera de la pantalla |
| 3.4 | Preguntas en lenguaje común; parte del cuerpo marcada por el equipo; medidas propuestas del diagnóstico; pregunta única de área |
| 3.5 | Campos obligatorios del catálogo según el tipo de equipo |
| 3.6 | Elementos del 5.3 a) llenados por el sistema |
| 3.8 y 3.9 | Presentación de la hoja en el portal; verificaciones solo cuando algo cambia; motivo y destino sugeridos; leyenda del valor de reposición |
| 3.11 | El contratista acusa primero y carga su personal después; riesgos y equipo en casillas |
| 3.12 | «Todos con su equipo completo» en la ronda |
| 4.6 | Texto en pantalla del estado de la persona |
| 5.2 y 5.5 | Validaciones ajustadas |
| 13 y 17 | Variables nuevas y casos de prueba nuevos |

Estado del modelo: aprobado por el usuario entre el 04 y el 06/12/2026; aprobación final el 21/12/2026:
- diseño, propuestas P1 a P12 y decisiones del 04/12/2026;
- NOM017-AR, NOM017-SE y la experiencia en la plataforma (05/12/2026);
- NOM017-PU, NOM017-CR y NOM017-RE (06/12/2026);
- NOM017-CT, NOM017-SV y EXP-017 (06/12/2026);
- autorización de descuento en el NOM017-RE (07/12/2026) y respuestas de la corrida 4 (09/12/2026);
- v1.2 (18/12/2026): reglas 12.5 b) y c) aprobadas por el usuario el 19/12/2026.

Incluye:
- el encargo del mapa de Axia NOMs del 05/12/2026 (ruta de implementación y tipos de pendiente para la bandeja, con la forma de la corrida 1 de experiencia);
- el encargo de la NOM-030 v1.1 sobre calzado y trabajo de pie;
- (v1.2) los encargos del mapa del 07/12/2026 (autorización de descuento) y del 09/12/2026 (corrida 4), y el de Axia REPSE del 16/12/2026 (catálogo único de proveedores);
- (v1.3) los de Axia REPSE del 20/12/2026 (nombres canónicos del catálogo y enlace a la ruta de contratante);
- (v1.4) el de Axia Compliance del 21/12/2026 (cláusula COMP-CN y aviso de privacidad para el personal de contratistas);
- (v1.5) el de Axia Compliance del 27/12/2026 (especificación de COMP-CN).

Fuente normativa (cotejada literalmente sobre los PDF del usuario):
- NOM-017-STPS-2024 (DOF 28/03/2025; vigor 28/09/2025; sustituyó a la NOM-017-STPS-2008), completa;
- RFSST (DOF 13/11/2014, sin reformas): arts. 3, fr. XII; 7, fr. X, XI, XII y XX; 8, fr. IV; 51, fr. I a XI;
- LFT (última reforma DOF 14/05/2026): arts. 47, fr. XII; 132, fr. III; 134, fr. II; 135, fr. I; 475 Bis; 488 a 490; 519;
- disposiciones de bipedestación (DOF 03/12/2026): Tercera y Quinta, fr. VI.

Documentos de diseño (en caso de duda sobre el porqué; **la especificación manda** en el detalle):
- «NOM-017 - Diagnóstico y diseño»;
- «NOM-017 - Experiencia en la plataforma» (la forma de las pantallas; manda en la forma, junto con la corrida 1);
- los modelos de cada documento (sección 16);
- «Corte - Módulo NOM-017».

---

> **Nota de Cerebro (23/12/2026; consulta de Axia Compliance del 22/12/2026 sobre el código de vestimenta, COMP-VS).** El análisis de riesgos no fija reglas generales de cabello, vello facial, joyería ni ajuste de respiradores, y la NOM-017-STPS-2024 tampoco las trae (texto del DOF del 28/03/2025, revisado el 23/12/2026): pide equipo de la talla y las medidas de la persona, compatible con otros dispositivos y adecuado a sus características físicas (5.3). Una restricción de ese tipo solo existe para un equipo concreto: sale de la ficha del fabricante (EPP_NO_PROTEGE, EPP_USO, EPP_VERIFICACION), de las indicaciones de la Empresa (EPP_INDICACION_EMPRESA) y de la hoja de riesgos que recibe la persona. Si el equipo no le ajusta, se atiende con EPP_AJUSTE_PERSONA y un equipo alterno de igual protección. COMP-VS ya cede ante esas instrucciones y no necesita otra remisión. El cabello suelto o la joyería cerca de maquinaria no son materia del equipo de protección. La especificación sigue en v1.4.

> **Nota de Cerebro (23/12/2026; diagrama y documentos de referencia; aprobado por el usuario ese día).** El procedimiento NOM017-PU (parte A) lleva el Anexo 1 (diagrama, `anexos/diagramas/NOM017-PU.html`) y el Anexo 2 (documentos de referencia); la traducción validada incluye los dos. Las fichas, el análisis, la selección, la hoja de riesgos, el registro de entrega, los documentos de contratistas y los avisos no llevan anexos. Textos: `anexos/nom-017/`, modelo del procedimiento (2). El diagrama es parte del documento: entra en su huella, lleva texto alternativo y sus marcas [SI …] se resuelven al generar. Un cambio solo en la lista de referencias genera versión nueva con apartados «Anexo de referencias», sin acuse nuevo. Si una marca del cliente cambia un numeral que el diagrama cita, se avisa a AEXIS antes de publicar. Un documento ya firmado no se vuelve a emitir por esto. Sin variables nuevas. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026).

## 0. Convenciones

- **Variables.** Nombres canónicos del diccionario único. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras.** Ningún plazo, periodicidad, frecuencia ni muestra va en el código ni en los textos. Viven en la tabla de plazos con vigencia (6.1) y en NOM017_MUESTREO_ENTREVISTAS.
- **PDF.** Rige la regla general de Axia Plataforma: impresión del navegador sin encabezado ni pie, con vista previa y «Descargar todos». Arial 12, carta.
- **Texto justificado (23/12/2026, decisión del usuario).** El cuerpo de todos los documentos se imprime justificado: párrafos, numerales, incisos, viñetas y notas, con el último renglón de cada párrafo a la izquierda. Los títulos y subtítulos conservan su formato. Tampoco se justifican las celdas de las tablas, los datos de identificación, los bloques de firma ni los diagramas. La vista previa se ve igual.
- **Membrete.** DOC_MEMBRETE = Empresa en todos los documentos del módulo. Sin EMPRESA_MEMBRETE cargado, salen sin membrete. Ninguno lleva la marca AEXIS ni Axia (C15). AEXIS solo aparece con el nombre de la persona que realizó el análisis o la selección, porque el 5.1 g) exige su firma.
- **Unidad de cumplimiento:** el centro de trabajo, incluidas las instalaciones del catálogo de clientes REPSE donde la Empresa presta servicios. El análisis es por puesto y por área. En una instalación de cliente (LUGAR_TIPO = Instalación de cliente) solo aplica lo que es por persona del propio personal (12.5).
- **Configuración propia:** dentro de la ruta de la NOM (paso 1, «Configura»), por centro. La configuración general de Axia NOMs solo guarda lo de toda la Empresa (catálogo de responsables y plazos internos).
- **Experiencia.** Rigen las reglas de la corrida 1 (sección 2 de ese documento): semáforo único, siguiente paso en cada estado, asistentes con vista previa y faltantes, títulos con verbo, «¿Por qué?», «Obligaciones» en lugar de «matriz», celular, sin recaptura.
- **Clientes sin Axia RH (modalidad 2):** personas, puestos, áreas y centros vienen de la carga de plantilla con los mismos nombres de variable. FIRMA_MODALIDAD y el idioma se capturan en la capa de datos de Axia RH (C8).
- **Plazos:** periodicidades por mes calendario; plazos en días, en días naturales (C16 y C23).
- **Lenguaje de pantalla (v1.1).** En pantalla, palabras comunes; en los documentos, las de la norma. Equivalencias obligatorias:

  | En el documento | En pantalla |
  |---|---|
  | Equipo de protección personal (EPP) | Equipo de protección |
  | Análisis de riesgos y determinación | Riesgos del puesto y equipo que necesita |
  | Región anatómica | Parte del cuerpo |
  | Medida transitoria / complemento / respaldo | Respuestas de 3.4 |
  | Selección | Elegir el equipo |
  | Disposición final | Desecho |
  | Resguardo | Guardado o devolución |
  | Dotación periódica | Entrega semanal (o por turno) |
  | Área de uso obligatorio | Área donde el equipo es obligatorio |
  | Personal ocupacionalmente expuesto | Personas que usan equipo |

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Configuración NOM-017 | Centro | Figuras (responsables de entrega; supervisor del centro o por área según NOM017_SUPERVISOR_MODO; quien realiza el análisis y la selección), lavado de ropa contaminada, «Más opciones» (revisión antes del turno, visitantes, procedimiento impreso en áreas, plano) |
| Catálogo de equipo | Empresa | EPP_CATALOGO: modelos con certificado o ficha y los campos de la ficha de uso |
| Análisis | Centro | NOM017_AR versionado, con filas NOM017_AR_FILA (por puesto y por área) |
| Selección | Centro | NOM017_SE versionada, ligada a una versión del análisis, con NOM017_SE_RECOMENDACION |
| Procedimiento | Centro | NOM017_PU versionado (parte A y fichas por modelo), con traducciones |
| Hoja de riesgos | Persona | NOM017_CR versionada por persona |
| Registro del equipo | Persona o equipo | EPP_REGISTRO (entrega, reposición, revisión, limpieza, mantenimiento, resguardo, devolución, disposición final) |
| Existencias | Centro | NOM017_EXISTENCIAS para visitantes y emergencias |
| Contratistas | Contratista y centro | NOM017_CT con enlace de un solo uso (NOM017_CT_ENLACE) y el personal declarado |
| Supervisión | Área y semana | NOM017_SV |
| Reportes | Persona | NOM017_REPORTE (6.4) y NOM017_CHECK_PRETURNO (opcional) |
| Visitantes | Centro | NOM017_VISITANTE (opcional) |

**Cálculos de sistema:**
- **NOM017_REQUIERE** (centro): Sí / No / Por determinar.
  - «Por determinar» mientras no haya análisis firmado y P20 esté activa (sección 12).
  - «Sí» si el análisis firmado tiene alguna fila con AR_REQUIERE = Sí.
  - «No» solo con análisis firmado sin filas Sí.
  - Si P20 no está activa y no hay análisis, la NOM no se muestra.
- **NOM017_AREA_USO_OBLIGATORIO** (área): Sí si el área tiene, en el apartado 4 del análisis firmado, equipo obligatorio para ingresar.
- **AR_EPP_PERSONA** (persona): unión del equipo de su puesto y de las áreas de uso obligatorio donde trabaja.
- **Personas expuestas** (centro): personas con relación vigente y lugar de prestación titular en el centro (PERSONA_CENTRO_HISTORIAL), con AR_EPP_PERSONA no vacío. Base de los conteos de la ruta, de EXP-017 y de las existencias mínimas (RFSST 51, fr. IV).
- **NOM017_APTA_EXPUESTA** (persona): Sí cuando tiene CR vigente firmada, entrega vigente de cada equipo de AR_EPP_PERSONA y constancia vigente de capacitación de ese equipo; si falta uno, No. Se recalcula con cada evento.
- **NOM017_CALZADO_PUESTO** (puesto y centro): tipos de la región «extremidades inferiores» del análisis firmado. Lo lee la NOM-030 para precargar BIP_CALZADO.
- **EPP_TALLA_ULTIMA** (persona y tipo): última talla de EPP_REGISTRO; precarga editable.
- **SV_CAUSA** (incumplimiento): «Persona» si la persona tenía CR, entrega y constancia vigentes del equipo observado; si no, «Empresa».
- **NOM017_RUTA_PASO** (centro): estado de cada paso de la ruta (3.1).

---

## 2. Catálogo de eventos

| Evento | Lo abre | Disparador | Documento | Firma |
|---|---|---|---|---|
| NOM017_AR | Quien realiza el análisis; AEXIS | P20 activa; revisión anual (BP); «Por revisar» por evento (5.1) | NOM017-AR | Quienes lo realizaron y representante |
| Visita de confirmación | AEXIS | Antes de firmar cada análisis; se reutiliza NOM030_VISITA si cubre las áreas | Sin documento propio | — |
| EPP_CATALOGO (alta o cambio de modelo) | RH; quien compra | Compra; certificado nuevo o por vencer | Sin documento; alimenta SE y PU | Confirmación humana de los campos |
| NOM017_SE | Quien realiza la selección | AR firmado con tipos sin modelo; cambio de modelo; certificado vencido | NOM017-SE | Quien la realizó y representante; respuestas de recomendación sin firma |
| NOM017_PU | Sistema; RH | SE firmada; cambio de un campo de ficha; nueva lengua | NOM017-PU con fichas | Representante |
| NOM017_CR | Sistema | Alta, reingreso, cambio de puesto, área o lugar de prestación (Axia RH); nueva versión de AR, SE o PU que cambie el equipo de la persona | NOM017-CR | Persona Trabajadora (FIRMA_MODALIDAD) |
| EPP_REGISTRO | Responsable de entrega; RH en el alta | Entrega inicial; reposición (vida útil, reporte, cambio de modelo, incidente); revisión, limpieza o mantenimiento; devolución (baja o cambio); disposición final | NOM017-RE | Persona Trabajadora y responsable de entrega (o solo el responsable sin persona usuaria) |
| NOM017_REPORTE | Persona Trabajadora; jefatura; QR del área; falla en la revisión antes del turno | Equipo que ya no protege; reacción adversa | Sin documento; cierra con un RE | — |
| NOM017_CT | Quien contrata; RH | Alta de un contratista con trabajos en el centro; renovación; cambio de áreas o trabajos | NOM017-CT | Emisor por la Empresa; acuse del contratista por enlace |
| NOM017_SV | Supervisor del área | Ronda semanal (NOM017_FRECUENCIA_SUPERVISION); trabajos de contratista | NOM017-SV | Supervisor |
| NOM017_EXISTENCIAS | Responsable de entrega | Alta o ajuste; verificación periódica | Sin documento | — |
| Señalización | RH; mantenimiento | Área que pasa a uso obligatorio | Fotografías | — |
| EXP-017 | RH; AEXIS; responsable | «Inspección hoy» | Carátula e índice | Sin firma |

---

## 3. Pantallas

La forma de cada pantalla está en «NOM-017 - Experiencia en la plataforma». Aquí van la ruta, la bandeja y las reglas de cada pantalla.

### 3.1 Ruta de implementación (encargo del 05/12/2026; v1.1: ocho pasos)

| # | Paso | Qué hace la persona | Se completa con | Bloqueado por |
|---|---|---|---|---|
| 1 | Configura | Confirma lo precargado: quién analiza (responsable de la NOM-030), quién entrega (RH que configura) y un supervisor para todo el centro. Lavado de ropa contaminada, solo si aplica. «Más opciones», cerradas | Configuración completa | — |
| 2 | ¿Te aplica? | P21 y P06 a P15 sin respuesta, una por pantalla | Respuestas completas | — |
| 3 | Analiza los riesgos | Asistente del análisis; visita de confirmación; firma | NOM017-AR firmado. Si NOM017_REQUIERE = No, la NOM pasa a «No aplica» y la ruta termina | Paso 1; NOM-030: NOM030_DX_DISPONIBLE = Sí (diagnóstico firmado vigente o visita cerrada); se lee por área y cada área se analiza cuando está disponible. En instalación de cliente, la información de riesgos del cliente (12.5) |
| 4 | Elige el equipo | Subpasos: a) carga el equipo al catálogo; b) compara y elige, con envío a recomendación; c) firma la selección; d) revisa y firma el procedimiento (generado solo) | NOM017-SE firmada y NOM017-PU firmado en todas las lenguas requeridas | Paso 3; NOM-030: responsable designado (paso 2); en instalación de cliente, el del centro de adscripción de la instalación (12.5). La comisión no bloquea |
| 5 | Prepara a cada persona | Una lista por persona expuesta con tres casillas: «Conoce sus riesgos» (CR firmada), «Tomó su curso» (constancia de Axia CYA o DC-3 cargada por RH; 3.8 bis) y «Tiene su equipo» (RE). Cada casilla abre su acción | Personas expuestas con las tres casillas completas | Paso 4 |
| 6 | Señaliza y prepara visitantes y emergencias | Fotografías por área; existencias | Evidencia por área; existencias en el mínimo o arriba | Pasos 3 y 4; plan de emergencias (NOM-002) para las de emergencia, cuando exista. No se muestra en una instalación de cliente (12.5) |
| 7 | Contratistas | NOM017-CT por enlace antes del inicio | Contratistas activos con CT acusada | Paso 3; solo se muestra con CENTRO_RECIBE_CONTRATISTAS = Sí y nunca en una instalación de cliente (12.5) |
| 8 | Opera | Ronda semanal, reposiciones, reportes, refuerzos, revalidación, revisión anual | Recurrente | Paso 4 c (selección firmada) |

- **Al completar los pasos 1 a 7** (en una instalación de cliente, los pasos 1 a 5), la NOM pasa a «Operación». El paso 8 se abre antes, con la selección firmada, para que la ronda, las reposiciones y los reportes funcionen mientras se completa el paso 5.
- **Contador ámbar** en la ruta: «N personas todavía no pueden hacer tareas que requieren equipo de protección», con «Completar» (abre el paso 5 filtrado).
- **Tarjeta del tablero:** «Equipo de protección personal · NOM-017».
  - Mientras falte alguna pregunta del paso 2, aparece en «Por confirmar si te aplican», con «Responder N preguntas».
  - Con todas respondidas y P20 activa, pasa a la fila normal con «Analiza los riesgos», aunque NOM017_REQUIERE siga en «Por determinar» hasta firmar el análisis.
  - Con «No aplica», sale del tablero.

### 3.2 Tipos de pendiente para la bandeja

| Pendiente | Para quién | Se cierra cuando |
|---|---|---|
| Confirmar quién analiza, quién entrega y quién supervisa | RH, AEXIS | Configuración completa |
| Hacer el análisis de riesgos; programar la visita; firmar el análisis | Quien realiza el análisis, AEXIS; representante | NOM017-AR firmado |
| Revisar el análisis por un cambio | Quien realiza el análisis | Nueva versión firmada |
| Cargar el certificado o la ficha de un equipo; renovar un certificado por vencer | RH (o quien compra) | Documento vigente confirmado |
| Dar opinión sobre el equipo elegido | Responsable de la NOM-030; integrantes de la comisión | Respuesta o plazo vencido |
| Firmar la elección del equipo; firmar el procedimiento | Quien realizó la selección; representante | Documento firmado |
| Validar la traducción del procedimiento | RH | Traducción validada |
| Conoce los riesgos de tu puesto y tu equipo | Persona Trabajadora | CR firmada (o negativa con testigos) |
| Toma tu curso de equipo de protección (o su refuerzo) | Persona Trabajadora (Axia CYA); sin Axia CYA activa, RH | Constancia registrada (de Axia CYA o DC-3 cargada por RH) |
| Entregar equipo a una persona nueva o que cambió de puesto; reponer equipo que cumple su vida útil | Responsable de entrega | RE firmado |
| Firma que recibiste tu equipo | Persona Trabajadora | Firma registrada (o negativa con testigos) |
| Atender un reporte de equipo que ya no protege | Responsable de entrega | Reposición o reparación registrada |
| Hacer la ronda semanal | Supervisor | SV de la semana |
| Resolver la causa de un uso incorrecto atribuible a la Empresa | RH; responsable de entrega | Causa resuelta |
| Reponer existencias para visitantes o emergencias | Responsable de entrega | Existencias en el mínimo o arriba |
| Avisar a un contratista de los riesgos y el equipo antes de que empiece | Quien contrata, RH | CT acusada |
| Supervisar a un contratista durante sus trabajos | Supervisor | SV del periodo de trabajos |
| Colocar la señalización de un área donde el equipo es obligatorio | RH, mantenimiento | Fotografía registrada |

**Privacidad de los pendientes:**
- Un ajuste del equipo se titula «Entregar equipo con ajuste», sin la causa, y solo lo ven RH y el responsable de entrega.
- La jefatura no recibe pendientes de reacciones adversas.
- Nunca hay un pendiente sobre uno mismo (regla de la plataforma).

### 3.3 Configura (paso 1)
- **Precargas que solo se confirman:**
  - **Quien realiza el análisis y la selección:** la persona titular de NOM030_RESPONSABLE; se cambia por otra del catálogo RESPONSABLES_NOMS solo si es distinta.
  - **NOM017_RESP_ENTREGA:** la persona de RH que configura; se cambia si hay almacén.
  - **NOM017_SUPERVISOR_MODO** = Centro por omisión: un supervisor para todo el centro (NOM017_SUPERVISOR). Con «Asignar por área», se pide uno por área de uso obligatorio o con puestos expuestos y se proponen las jefaturas del organigrama si existen.

  Las figuras son funciones calculadas de la plataforma.
- **Lavado de ropa contaminada (NOM017_PU_LAVADO):** solo se pregunta si hay ropa de protección con riesgo químico o biológico.
- **«Más opciones», cerradas:** NOM017_REVISION_PRETURNO, NOM017_VISITANTES_REGISTRO (exige el aviso de privacidad de visitantes vigente), NOM017_PU_IMPRESO_AREAS y NOM017_PLANO_CENTRO.
- Los plazos internos no se muestran aquí: viven en la configuración general.

### 3.4 Análisis (paso 3)

Asistente de la experiencia, sección 7.
- **Precargas, con su origen marcado:**
  - puestos, áreas y actividades («Viene de Axia RH»);
  - aspectos y agentes del diagnóstico del área («Viene de la NOM-030»);
  - hallazgos de recorridos;
  - sugerencias de TIPOS_EPP y de CONSECUENCIAS_RIESGO.
- **Por cada riesgo, preguntas en lenguaje común (v1.1):**
  - **Tipo de riesgo:** lo fija la pregunta de Sí/No que creó el riesgo. La lista (físico, mecánico, químico, biológico, otro) solo aparece al agregar un riesgo a mano, con ejemplos en cada opción.
  - **«¿Necesita equipo de protección?»:** Sí / No. Con No: «¿Cómo se controla?», con las medidas del diagnóstico del área para elegir.
  - **Equipo:** se elige de TIPOS_EPP. **La parte del cuerpo se marca sola** en la silueta según el equipo (TIPOS_EPP.region) y se corrige solo si hace falta.
  - **«¿Hay otra forma de controlar este riesgo?»:**
    - «Sí, se va a instalar; el equipo es mientras tanto» = T;
    - «Sí, ya existe, pero no basta» = C;
    - «Sí, ya existe; el equipo es por si falla» = R.
  - **Medida existente (C o R):** se proponen las del diagnóstico del área; texto libre solo si no está.
  - **Consecuencia (AR_CONSECUENCIA):** ya escrita, con «Editar»; no se imprime en el AR.
- **Con T:** creación en línea de la acción del programa de la NOM-030, sin salir del análisis (v1.3, según la NOM-030, 3.7):
  - se guarda en el borrador de la siguiente versión del programa, con ACC_ORIGEN = Diagnóstico, ACC_DX_REF = el aspecto «Análisis de EPP» de ese riesgo, que se liga al firmarse el análisis, y ACC_EPP_REF = la fila del análisis;
  - AR_ACC_REF y AR_ACC_TERMINO se leen de esa acción;
  - al concluir la acción, el análisis queda «Por revisar»: quien lo realiza cambia el uso T a C o R, o quita el equipo si ya no se requiere. Si la acción vence, llega el aviso (6.3). Mientras tanto, el equipo sigue siendo obligatorio.
- **Áreas:** al final de cada área, una sola pregunta: «¿Hay algo en esta área que obligue a cualquiera que entre a usar equipo, aunque no trabaje ahí?». Con Sí, se capturan riesgo y equipo; el área queda como de uso obligatorio y se crean las tareas de señalización y existencias.
- **Visita de confirmación** en el teléfono, sin conexión. Sin visita, «Preliminar».
- **Al firmar:**
  - aspectos al diagnóstico de la NOM-030 (DX_ORIGEN «Análisis de EPP») y el diagnóstico pasa a «Por revisar»;
  - tareas de selección y CR;
  - recálculo de NOM017_REQUIERE, NOM017_AREA_USO_OBLIGATORIO y NOM017_CALZADO_PUESTO.

### 3.5 Elige el equipo: catálogo (paso 4 a)
- **Carga asistida:** el PDF del fabricante o el certificado se sube y el sistema propone los campos. Una persona los confirma (EPP_FICHA_EXTRACCION); sin confirmación no se guardan.
- **Campos obligatorios según el tipo** (EPP_CAMPOS_OBLIGATORIOS en TIPOS_EPP; v1.1):
  - **desechables:** protege contra, limitaciones, cuándo se cambia y cómo se desecha;
  - **reutilizables:** además, cómo se revisa, cómo se limpia y cómo se guarda.

  El resto es opcional.
- **Etiquetas en pantalla:** «Nivel o clase de protección (viene en la etiqueta o la ficha)», «Cómo se desecha».
- Un modelo sin certificado vigente (cuando existe NOM de producto en NOM_PRODUCTO_EPP) o sin ficha confirmada (cuando no existe) no se puede asignar.
- Tipos de EPP_NO_COMPARTIBLE: el campo compartible queda fijo en No.
- Vista previa de la ficha de uso.

### 3.6 Elige el equipo: selección (paso 4 b y c)
- Comparador por tipo de equipo.
- **Elementos del 5.3 a), llenados por el sistema (v1.1):**
  - SE_C1, del análisis firmado;
  - SE_C2, de las NOMs activas del motor;
  - SE_C3, de las hojas de datos cargadas, o «No aplica» sin riesgo químico;
  - SE_C4, del envío a recomendación;
  - SE_C5, de la ficha confirmada.

  La persona solo ve los que quedan en «Pendiente», con un botón para resolverlos.
- **Envío a recomendación:** a la persona titular de NOM030_RESPONSABLE y a los integrantes vigentes de CSH_INTEGRANTES.
  - Si no hay comisión constituida, solo al responsable, con la constancia «sin comisión constituida».
  - Si quien hizo la selección es el responsable, su recomendación se tiene por incluida.
- **Respuestas:** «Sin observaciones» / «Recomiendo con cambios» / «No recomiendo». SE_REC_ATENCION es obligatoria si la recomendación no se sigue.
- **Firma** habilitada cuando todos respondieron o venció NOM017_DIAS_RECOMENDACION.
- **Visitantes y emergencias:** modelos y existencia mínima sugerida (personal expuesto y plan de emergencias), editable.

### 3.7 Elige el equipo: procedimiento (paso 4 d)
- Parte A con sus bloques condicionales y una ficha por modelo, generados. La persona revisa y firma.
- **Traducción por lengua:** la de las personas con idioma distinto del español (encargo a Axia RH). Propuesta asistida opcional; se publica solo con validación humana (nombre y fecha).
- No se emite si a una ficha le falta un campo obligatorio de su tipo.

### 3.8 Prepara a cada persona (paso 5): hoja de riesgos
- Se genera por persona con AR_EPP_PERSONA no vacío.
- En el portal se presenta como «Conoce los riesgos de tu puesto y tu equipo», con la silueta antes del botón de firma.
- **Firma:** código de un solo uso, e.firma o papel impreso, según FIRMA_MODALIDAD y TIPO_FIRMA. Sin trazo. Se puede registrar la lectura asistida.
- **Negativa a firmar:** puesta a disposición en el portal (DOC_PUESTA_DISPOSICION), aviso al correo sin el documento y dos testigos.
- Con capacitación pendiente, imprime la fecha programada (Axia CYA).

### 3.8 bis Prepara a cada persona (paso 5): curso
- Con Axia CYA activa, la constancia de habilidades laborales (DC-3) llega sola y marca «Tomó su curso».
- **Sin Axia CYA activa,** la casilla «Tomó su curso» acepta que RH cargue la DC-3 de la persona y del tipo de equipo (NOM017_CONSTANCIA_EXTERNA). Se registra, no se valida, igual que la DNC hecha por otro medio en la NOM-035. N017-14 y N017-15 la toman como evidencia y el refuerzo se cuenta desde su fecha de emisión.
- Si después se activa Axia CYA, las DC-3 cargadas se conservan y no se recapturan.

### 3.9 Prepara a cada persona (paso 5): entrega

**Modo kiosco:**
1. Identificación de la persona (QR, número o nombre).
2. El sistema muestra su equipo y su talla anterior.
3. Motivo y cantidad. El motivo se sugiere: vida útil cumplida → «Caducidad»; viene de un reporte → «Daño»; cambio en la selección → «Cambio de modelo». Se puede cambiar.
4. **Verificación (talla, compatibilidad y ajuste):** solo en la primera entrega de ese equipo, en un cambio de modelo o de talla, o cuando hay un ajuste. En las demás reposiciones se tienen por confirmadas con la entrega anterior y el RE lo dice así (v1.1).
5. Firma de recibido: trazo en tableta con los candados de 9.3, código de un solo uso o papel.
6. **Autorización de descuento:** solo en Entrega o Reposición de equipo reutilizable con valor de reposición. Pantalla aparte, después de la firma de recibido, con el texto del bloque y dos botones del mismo peso: «Firmar la autorización» y «No firmar». No hay opción marcada de antemano. Con «No firmar», RE_AUTORIZA_DESCUENTO = No y el equipo se entrega igual.
7. Se genera el RE.

**Reposición:** se registra además el equipo anterior. Su destino se sugiere «Desecho» para desechables y «Revisión» para reutilizables.

**Desechables:** se ofrece la entrega semanal o por turno (dotación periódica).

**Valor de reposición:** se precarga de EPP_VALOR_REPOSICION y es editable. Es obligatorio en entrega y reposición de equipo reutilizable cuando NOM017_PU_REMITE_RIT = Sí. En equipo desechable no se pide ni se imprime en el RE: no hay descuento posible por él y pedirlo en cada dotación sería captura sin efecto. EPP_VALOR_REPOSICION puede seguir en el catálogo para inventario. En la pantalla que ve la persona se muestra con la leyenda «Valor del equipo para inventario. No se le cobra por desgaste normal».

**Autorización de descuento fuera del kiosco:** con firma electrónica es un segundo acto de firma, aparte del de recibido, según FIRMA_MODALIDAD; en papel, firma propia junto al bloque. El pendiente «Firma que recibiste tu equipo» muestra los dos actos, con «No firmar» del mismo peso en el segundo.

**Dentro del alta y del cambio de puesto (Axia RH):** bloque «Equipo de protección» con CR y RE en el mismo paquete de firma.
- Sin análisis firmado, el bloque dice «Todavía no aplica» y abre el pendiente del análisis, **sin detener el alta**.

**Negativa a firmar el RE:** el equipo se entrega igual y la negativa queda con dos testigos.

### 3.10 Señalización, visitantes y emergencias (paso 6)
- Por área de uso obligatorio: fotografía de la señalización (sin rostros).
- Existencias por modelo y destino, con mínimo y alerta.
- **Visitantes (opcional):** pantalla de acceso sin usuario.
  - Primero muestra el aviso simplificado, con «Continuar con el registro» o «Continuar sin registrarme».
  - Después, el equipo del área, y el préstamo y la devolución con firma.
  - Sin registro, el préstamo se anota sin datos personales; el equipo se presta igual.

### 3.11 Contratistas (paso 7)
- **Captura de la Empresa:** contratista, tipo, trabajos, áreas, fechas, medidas adicionales y documentos (por omisión: PU con fichas, RIT de seguridad si existe, plan de emergencias si existe y, desde la v1.4, el aviso de privacidad para el personal de contratistas).
- **Cláusula de seguridad (COMP-CN de Axia Compliance; v1.4).** Con Axia Compliance activa, al guardar el alta del contratista y antes de emitir la comunicación, tarjeta «Cláusula de seguridad» con el texto: «Con esta cláusula firmada, puedes impedir la entrada o detener el trabajo de quien no cumpla las reglas, sin que cuente como incumplimiento tuyo».
  - **Tres acciones:** «Generar la hoja para firma» (la genera Axia Compliance con los datos ya capturados), «Ya está en el contrato» (carga el contrato firmado y su fecha; desde la v1.5 abre la confirmación de Axia Compliance, TXT-CN-CONFIRMA, sin la cual no queda como firmada) y «Ahora no». Las pantallas y sus textos son de Axia Compliance (COMP-CN, especificación, 2); este módulo solo las abre.
  - **Estado a la vista** en la ficha del contratista, en la lista del paso 7 y en la ronda: «Firmada en el contrato», «Firmada en hoja», con su fecha, o «Sin firmar». Se lee de COMPLIANCE_CN_FORMA y COMPLIANCE_CN_FECHA; este módulo no guarda copia ni crea variables.
  - **Por comunicación, no por contratista (v1.5).** Se lee la firma cuyo COMPLIANCE_CN_CUBRE incluye el CT_FOLIO de esa comunicación. Al emitir otra CT al mismo contratista en el mismo centro:
    - hoja firmada y mismos trabajos (renovación o prórroga): sigue firmada;
    - hoja firmada y CT_TRABAJOS distinto: «Sin firmar» para los trabajos nuevos, y se ofrece otra hoja;
    - firmada en el contrato: Axia Compliance pregunta si es el mismo contrato; con «No», «Sin firmar».

    En la lista del paso 7, un contratista con varias CT muestra el estado de cada una.
  - **No bloquea** la CT, el acuse ni el ingreso: comunicar los riesgos es obligación de la Empresa (5.8; RFSST 7, fr. XX) aunque el contratista no firme. Con «Sin firmar» se avisa a quien contrata (6.3). Es una medida contractual recomendable, no un requisito de la NOM.
  - **Con el contrato de Axia REPSE** (F3, cláusula 11.1.10 o A12), el estado llega ya como «Firmada en el contrato», solo para los centros que ese contrato incluye (REPSE_CONTRATO_LUGARES; v1.5); no se pide la hoja ni la confirmación.
  - **Sin Axia Compliance** no se ofrece. Si el contrato de Axia REPSE ya la trae, se muestra su estado.
  - **Contratistas capturados antes en Axia Compliance (v1.5).** Al activar Axia NOMs aparecen en el paso 7 como «Por comunicar», con su razón social, centro, trabajos y representante; no se recapturan. Falta lo propio de este módulo: áreas, fechas, comunicación, acuse y aviso de privacidad para su personal. Al emitir la CT, la firma que ya cubría esos trabajos en ese centro agrega el CT_FOLIO a COMPLIANCE_CN_CUBRE.
- **Aviso de privacidad para el personal de contratistas (v1.4; obligatorio).** La Empresa recibe del contratista el nombre y las constancias de personas que no son sus trabajadoras, así que debe informarles cómo los trata (LFPDPPP, arts. 14 y 15; el art. 17 pide además darles a conocer sus cambios). El aviso va entre los documentos que se entregan con la CT, que el contratista se obliga a dar a conocer a todo su personal en el acuse, y queda disponible en NOM017_AVISO_VIS_CONSULTA. La cláusula COMP-CN hace que el patrón también informe, pero no sustituye este aviso.
- **Contratista de servicios u obras especializadas (CT_TIPO):** se elige del catálogo único de proveedores de Axia REPSE (REPSE_PROVEEDORES), del que se leen REPSE_PROVEEDOR_RAZON_SOCIAL y REPSE_PROVEEDOR_FOLIO; este módulo no lleva catálogo propio (v1.3).
  - **Si la Empresa no tiene Axia REPSE,** se capturan aquí, en esa misma tabla, REPSE_PROVEEDOR_RAZON_SOCIAL, REPSE_PROVEEDOR_RFC y REPSE_PROVEEDOR_FOLIO, sin verificación. Con un RFC que ya existe no se crea otro proveedor: se ofrece usar el que está. Al contratar Axia REPSE, el catálogo se completa sin recaptura.
  - **Contratistas ya capturados con la v1.2:** su razón social y su folio pasan al catálogo; el RFC se pide la siguiente vez que se abra el contratista. Las CT ya firmadas no cambian.
  - **Estado del registro (REPSE_PROVEEDOR_ESTADO), solo con Axia REPSE:** Verificado · Verificación pendiente · Vencido con renovación en trámite · Sin registro vigente. Se muestra junto al contratista al elegirlo, en la lista del paso 7 y en la ronda. Es informativo: **no bloquea la CT, el acuse ni el ingreso**, porque el registro no es requisito de la NOM-017; el bloqueo del contrato y del pago es de Axia REPSE. Con «Sin registro vigente» se avisa a quien contrata y a RH: «Este contratista no tiene registro REPSE vigente. Revisa su situación en Axia REPSE antes de que empiece». El estado no se imprime en la CT. Sin Axia REPSE, no se muestra ningún estado.
  - La verificación de fondo del registro y de las actividades es de Axia REPSE, no de esta NOM.
  - **Enlace al autodiagnóstico REPSE:** abre la ruta de contratante, preseleccionada (en su primera pregunta, RP01 = «Contrata servicios u obras especializados de otras empresas»).
  - El «Otro contratista» se captura como hasta ahora (CT_CONTRATISTA_RAZON_SOCIAL) y no entra al catálogo.
- **Enlace de un solo uso** al representante del contratista, en dos momentos (v1.1):
  1. **Acuse:** consulta la comunicación, marca los riesgos de sus trabajos y el equipo que da a su personal **en una lista de casillas** (los riesgos y tipos de TIPOS_EPP, con «Otro» para escribir) y acusa.
  2. **Después del acuse,** en el mismo enlace: sube la lista de su personal y sus constancias. Antes del botón de carga, la pantalla dice (v1.4): «Entrega a cada persona de la lista el aviso de privacidad de la Empresa», con el botón «Descargar el aviso». La bitácora guarda la versión del aviso que estaba vigente al subir la lista.

  **Vigencia del enlace (v1.5).** Hasta CT_INICIO sirve para los dos momentos. Desde CT_INICIO y hasta CT_FIN sigue activo **solo para actualizar la lista de personal** y sus constancias, porque la cláusula (COMP-CN, punto 3) pide actualizarla antes de que entre alguien nuevo; no permite cambiar los riesgos, el equipo ni el acuse. Después de CT_FIN deja de funcionar. Quien contrata puede cerrarlo antes si los trabajos terminan. Si el contratista no acusó antes de CT_INICIO, el enlace vence ese día, como hasta ahora.
  - **La lista se actualiza, no se reemplaza:** quien sale queda con su fecha de baja y sigue en el historial, que es la evidencia de quién estuvo. Las personas agregadas después de CT_INICIO se marcan «Nueva desde el…» para el supervisor.
  - **También puede cargarla quien contrata o RH,** si el contratista la manda por otro medio. Queda quién la cargó y la indicación «Entrega a cada persona de la lista el aviso de privacidad de la Empresa».
  - **La lista no condiciona el ingreso en el sistema.** Impedir la entrada a quien no está en ella es decisión de la Empresa (COMP-CN, punto 4 b).

  Todo queda en la bitácora.
- **Antes del inicio,** el supervisor ve el estado del acuse y la lista con constancias. Las constancias se registran, no se validan. Axia REPSE lee esa lista (NOM017_CONTRATISTA_PERSONAL) para su expediente del Proveedor por centro.

### 3.12 Opera (paso 8)
- **Ronda semanal:**
  - lista del turno con su silueta esperada;
  - las personas con NOM017_APTA_EXPUESTA = No van en un bloque aparte, «Todavía no pueden hacer tareas que requieren equipo de protección», con «Completar». **No se marcan solas como excepción:** el supervisor marca a una de ellas solo si la ve haciendo una tarea expuesta, y SV_CAUSA se calcula como siempre. Una excepción automática dejaría escrito un incumplimiento que pudo no ocurrir;
  - botón **«Todos con su equipo completo»**; solo se marcan las excepciones, persona por persona o por contratista (v1.1);
  - cálculo de SV_CAUSA en cada excepción;
  - con «Persona», se ofrece a RH abrir el procedimiento del RIT en Axia RH;
  - con «Empresa», se crea el pendiente de la causa;
  - con «Equipo en mal estado», se abre la reposición inmediata.

  En la pantalla de incumplimiento hay una advertencia fija (LFT 489).
- **Medidas con contratistas (v1.5; solo con Axia Compliance activa).** En el bloque de cada contratista, la ronda muestra las medidas abiertas de esa área (qué se hizo, causa y desde cuándo) y el botón **«Registrar una medida»**, que abre el registro de Axia Compliance con el contratista, el área y la causa a), equipo de protección, ya puestos. La causa se puede cambiar.
  - **Primero se actúa, después se registra:** ni la ronda ni el botón condicionan impedir la entrada o detener un trabajo.
  - Marcar una excepción del contratista no crea la medida: el supervisor la registra si detuvo el trabajo o impidió la entrada. El NOM017-SV no copia la medida ni su causa.
  - La medida es de Axia Compliance (COMPLIANCE_CN_MEDIDAS): aquí no se guarda. El supervisor ve y registra las de su área; no ve el contrato.
  - No se ofrece en una instalación de cliente (12.5): ahí los contratistas son del cliente.
- **Reportes:** desde «Mi equipo», QR del área, jefatura o la revisión antes del turno. Se atienden en NOM017_DIAS_REPORTE.
- **Revalidación del análisis** (12.3) y **revisión anual** (BP).
- **Refuerzos de capacitación:** por vencimiento (24 meses) o por cambio de modelo o de condiciones.

### 3.13 «Mi equipo» (portal de la Persona Trabajadora)
Visor sin descarga. Contiene:
- su silueta;
- su hoja de riesgos;
- sus fichas del procedimiento, como repaso (sin cápsulas);
- la revisión antes del turno (si está activa);
- «Mi equipo ya no protege»;
- «Mis entregas»;
- «Mis cursos».

Bandeja mínima: «Conoce los riesgos de tu puesto y tu equipo» y «Firma que recibiste tu equipo».

### 3.14 Inspección hoy (EXP-017)
- Índice por numeral con estado y botón «Resolver» en lo que falta.
- Descarga como PDF único con carátula e índice, o como ZIP.
- Lista de revisión física (5.3, 5.5, 5.10 y 5.11).
- Muestra de entrevistas según NOM017_MUESTREO_ENTREVISTAS.
- Sin cápsula de repaso: las personas repasan sus fichas en «Mi equipo».

---

## 4. Estados

### 4.1 Análisis
Borrador → Preliminar (sin visita) → Pendiente de firma → Firmado → Por revisar (evento) → No vigente (al firmarse otra versión). Mientras está «Por revisar», la versión firmada sigue vigente.

### 4.2 Selección
Borrador → En recomendación → Pendiente de firma → Firmada → Por revisar (cambio del análisis, de modelo o certificado vencido) → No vigente.

### 4.3 Procedimiento
Borrador → Pendiente de firma → Firmado (por lengua) → No vigente.

### 4.4 Hoja de riesgos (por persona)
Pendiente de firma → Firmada / Puesta a disposición con negativa → No vigente (nueva versión).

### 4.5 Registro del equipo
Pendiente de firma → Firmado / Firmado con negativa. Se puede anular con motivo y bitácora; nunca se borra.

### 4.6 Persona
NOM017_APTA_EXPUESTA: Sí / No (con la causa: CR, entrega o constancia). En pantalla, con No: «Todavía no puede hacer tareas que requieren equipo de protección», seguido de lo que le falta («su hoja», «su curso», «su equipo»). La jefatura ve solo la primera frase.

### 4.7 Contratista
Por comunicar → Enviada → Acusada → Vencida (fin del periodo) / Por actualizar (cambio de áreas o trabajos). En «Acusada», la lista de personal se puede actualizar hasta CT_FIN (v1.5); actualizarla no cambia el estado.

### 4.8 Filas de la matriz
Estados comunes de la línea: No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida. Solo «Cumple» con evidencia vigente. Colores del semáforo único de la corrida 1; estados propios en «Experiencia en la plataforma», sección 5.

### 4.9 Documentos
Borrador → Pendiente de firma → Firmado → Entregado (acuses) → No vigente.

---

## 5. Validaciones

### 5.1 Análisis
- Todos los puestos y áreas del centro en el documento.
- Filas con AR_REQUIERE = Sí: región, tipo de equipo, uso y consecuencia obligatorios.
- Uso T: acción del programa ligada (ACC_EPP_REF) y vigente; en instalación de cliente, la medida pedida al cliente y la fecha de la solicitud escrita (12.5 c).
- En instalación de cliente, NOM017_AR_INFO_CLIENTE capturada para firmar (12.5 b).
- Uso C o R: medida existente.
- Firma solo con visita registrada.
- AR_TIPO_RIESGO = Otro exige descripción.

### 5.2 Selección
- Solo modelos del catálogo con documento vigente.
- SE_C1 a SE_C5 sin «Pendiente» (los llena el sistema; v1.1).
- SE_REC_ATENCION obligatoria si una recomendación no se sigue.
- No compartible para los tipos de EPP_NO_COMPARTIBLE.
- Con suministro de aire: estudio de calidad del aire vigente.

### 5.3 Procedimiento
- Campos obligatorios de cada ficha, según EPP_CAMPOS_OBLIGATORIOS de su tipo, confirmados (v1.1).
- NOM017_PU_LAVADO elegido cuando aplica.
- Cada lengua requerida con traducción validada.

### 5.4 Hoja de riesgos
- Solo para personas con AR_EPP_PERSONA no vacío.
- La negativa exige dos testigos distintos de la persona.

### 5.5 Registro del equipo
- RE_VERIF_TALLA y RE_VERIF_COMPATIBLE: se preguntan y deben estar en Sí en la primera entrega del equipo, en un cambio de modelo o de talla, o con ajuste. En las demás reposiciones toman el valor «Confirmada en la entrega del {{fecha}}» de la entrega anterior (v1.1).
- Talla obligatoria en entrega y reposición de equipo con tallas.
- Desechables: solo Entrega y Reposición.
- RE_ANTERIOR_MOTIVO obligatorio si no se recibió el equipo anterior.
- **Ningún campo de cargo a la persona.** La autorización de descuento no es un cargo.
- RE_VALOR_REPOSICION obligatorio en Entrega y Reposición de equipo reutilizable con NOM017_PU_REMITE_RIT = Sí. En desechables no se pide.
- RE_AUTORIZA_DESCUENTO: Sí/No, sin valor por omisión; solo en Entrega o Reposición de equipo reutilizable con RE_VALOR_REPOSICION; firma propia de la Persona Trabajadora, aparte de la de recibido. Si no la firma, se registra No, el equipo se entrega igual y no hay descuento posible por ese registro. El descuento lo tramita Axia RH solo por pérdida o daño por dolo o negligencia establecidos conforme al RIT (FD-3 ofrece su bloque de descuento solo con Sí).
- CENTRO_DOMICILIO_COMPLETO con todos sus componentes.
- La negativa exige dos testigos.

### 5.6 Contratistas
- CT_INICIO no anterior a la emisión.
- Con «Servicios u obras especializadas», contratista de REPSE_PROVEEDORES con REPSE_PROVEEDOR_FOLIO. Sin Axia REPSE, además REPSE_PROVEEDOR_RFC, obligatorio, con formato de RFC y único en el catálogo.
- REPSE_PROVEEDOR_ESTADO no valida ni bloquea nada en este módulo (3.11).
- El contratista marca al menos un riesgo de sus trabajos, o «sin riesgos que requieran equipo», para poder acusar. La lista de personal y las constancias no se exigen para el acuse (v1.1).
- (v1.4) El aviso de privacidad para el personal de contratistas necesita versión vigente y AVISO_CORREO_DATOS capturado. Si falta el correo, la CT se emite y se acusa igual, pero la carga de la lista se abre hasta que RH lo capture (pendiente para RH: «Captura el correo para datos personales»). No depende de NOM017_VISITANTES_REGISTRO.
- (v1.4) COMPLIANCE_CN_FORMA no valida ni bloquea nada en este módulo (3.11).
- (v1.5) CT_FIN no anterior a CT_INICIO. Desde CT_INICIO, el enlace solo acepta altas, bajas y constancias de la lista.

### 5.7 Supervisión
- Al menos una persona o contratista observado.
- SV_CAUSA calculada, no editable.

---

## 6. Plazos, periodicidades y alertas

### 6.1 Tabla de plazos (con vigencia; la administra AEXIS)

| Clave | Valor | Unidad de cómputo | Fuente |
|---|---|---|---|
| PERIODICIDAD_NOM017_REFUERZO_CAP | 24 | Mes calendario | 5.9 c) |
| PERIODICIDAD_NOM017_REVISION_AR | 12 | Mes calendario | BP |
| CONSERVACION_NOM017 | 12 | Mes calendario | 9.5 (mínimo) |
| CONSERVACION_NOM017_ENTREGA_CAP | Durante la relación y 24 meses después | Mes calendario | P11; LFT 519 |
| CONSERVACION_NOM017_VISITANTES | 12 (propuesta) | Mes calendario | Aviso de visitantes; alineado con el 9.5; se imprime como NOM017_VIS_PLAZO_CONSERVACION |
| VIGENCIA_NOM017_DICTAMEN_UV | 24 | Mes calendario | 8.4 |
| NOM017_ALERTA_DIAS | 30 | Días naturales | Interno |
| NOM017_DIAS_COMUNICACION | 5 | Días naturales | Interno (decisión del 04/12/2026) |
| NOM017_DIAS_REPORTE | 1 | Días naturales | Interno (decisión del 04/12/2026) |
| NOM017_FRECUENCIA_SUPERVISION | 7 | Días naturales | Interno (decisión del 04/12/2026) |
| NOM017_DIAS_RECOMENDACION | 5 | Días naturales | Interno (decisión del 04/12/2026) |
| NOM017_MUESTREO_ENTREVISTAS | Rangos y número por entrevistar | Tabla | 9.4, Tabla 1 |
| NOM017_AIRE_LIMITES | Calidad del aire comprimido | Tabla | 5.3 f) |

### 6.2 Regla de mes calendario (C16)
La misma de la NOM-030 (especificación, 6.2): aviso el día exacto del aniversario y estado «Vencido» desde el primer día del mes siguiente al vencimiento.

### 6.3 Avisos

| Qué | Cuándo | A quién |
|---|---|---|
| NOM-017 por confirmar | Al activarse P20 | RH, AEXIS |
| Análisis Preliminar sin visita | Al completar la captura; cada semana | AEXIS, RH |
| Análisis «Por revisar» | Inmediato | Quien realiza el análisis, AEXIS |
| Acción definitiva del uso T concluida o vencida (ACC_EPP_REF; v1.3) | Al concluir; al vencer y cada semana mientras siga vencida (lo manda la NOM-030, 6.3) | Quien realiza el análisis |
| Contratista «Sin registro vigente» en Axia REPSE (informativo; v1.3) | Al cambiar a ese estado con trabajos vigentes o por iniciar | Quien contrata; RH |
| Revisión anual del análisis (BP) | NOM017_ALERTA_DIAS antes; día exacto | Quien realiza el análisis, AEXIS |
| Certificado por vencer o vencido | NOM017_ALERTA_DIAS antes; al vencer | RH |
| Recomendación sin respuesta | A la mitad de NOM017_DIAS_RECOMENDACION; al vencer | Destinatarios; quien realiza la selección |
| CR sin firmar | Al vencer NOM017_DIAS_COMUNICACION | Persona Trabajadora; RH |
| Persona «No apta para tareas expuestas» | Al alta o cambio; cada día hasta completarse | RH; responsable de entrega; jefatura (solo «falta su paquete», sin detalle) |
| Refuerzo de capacitación | NOM017_ALERTA_DIAS antes; día exacto; cambio de modelo | Persona Trabajadora; RH |
| Vida útil del equipo entregado | NOM017_ALERTA_DIAS antes del fin | Responsable de entrega |
| Reporte sin atender | Al vencer NOM017_DIAS_REPORTE | Responsable de entrega; RH |
| Ronda semanal sin registro | Al cerrar la semana | Supervisor; RH |
| Existencias bajo el mínimo | Inmediato | Responsable de entrega |
| Contratista sin CT acusada | Antes del inicio; el día de inicio | Quien contrata; RH; supervisor |
| Contratista con la cláusula de seguridad «Sin firmar» (informativo; solo con Axia Compliance; v1.4) | Al emitir la CT; una sola vez por CT. También con una CT de trabajos distintos que la hoja firmada no cubre (v1.5) | Quien contrata |
| Reposición por Daño o Pérdida | Inmediato | RH (decide en Axia RH si abre la investigación del RIT 46) |

Los avisos a personas trabajadoras se envían dentro de su turno.

---

## 7. Plan anual de cumplimiento

Rigen las reglas de la especificación de la NOM-030, sección 7.1.

| Fila | Pendiente | Referencia para advertir |
|---|---|---|
| N017-01, 02, 03, 08, 11, 19 | Sin análisis, sin determinación, sin selección, sin certificado, sin procedimiento, sin registros | Vigente: cualquier mes advierte |
| N017-12 | Hojas de riesgos pendientes | Interno NOM017_DIAS_COMUNICACION |
| N017-13 | Contratista sin CT | Fecha de inicio de los trabajos |
| N017-14 | Persona sin capacitación previa | Vigente desde el alta o el cambio |
| N017-15 | Refuerzo vencido | Vencimiento por mes calendario |
| N017-16, 17 | Supervisión sin registro | Vigente |
| N017-09, 10, 18 | Existencias o señalización | Vigente |
| N017-21, 23 | Estratégica o buena práctica | No entran al plan |

---

## 8. Integraciones

| Con | Qué recibe | Qué entrega |
|---|---|---|
| NOM-030 | Diagnóstico del área (DX_*, AG_*) para precargar; visita (NOM030_VISITA); responsable (NOM030_RESPONSABLE; bloquea el paso 4); NOM030_DX_DISPONIBLE, por centro y área (bloquea el paso 3); aviso de acción concluida o vencida con ACC_EPP_REF | Aspectos con DX_ORIGEN «Análisis de EPP»; acciones del uso T en el borrador del programa, con ACC_EPP_REF; NOM017_CALZADO_PUESTO para BIP_CALZADO; NOM017_CT y NOM017_SV para N030-25 |
| NOM-019 | CSH_INTEGRANTES; hallazgos de recorridos; evento de revalidación cuando la Empresa responde «Aceptada» o «Alternativa equivalente» a una medida con CSH_MED_EPP = Sí | Tarea «Opinión sobre selección de EPP»; filas PV-017-01 a 10 en CSH_PUNTOS_VERIFICACION |
| NOM-002 (cuando exista) | Plan de emergencias y brigadas | Existencias de emergencia (5.5 b) |
| NOM-018 (cuando exista) | Hojas de datos de seguridad | SE_C3 |
| NOM-026 (cuando exista) | Reglas de señalización | Áreas de uso obligatorio |
| Axia RH | Puestos, áreas, actividades, PUESTO_BIPEDESTACION, personas y centros, FIRMA_MODALIDAD, idioma (encargo), eventos de alta, reingreso, cambio y baja; RIT | Bloque «Equipo de protección» en el alta y el cambio; BIEN_* de EPP_REGISTRO para FD-5; equipo con EPP_REQUIERE_DEVOLUCION para el acta de devolución de la baja |
| Axia CYA | Constancias y fechas programadas | Asignación de cursos por tipo de equipo; refuerzo por vencimiento o cambio de modelo |
| Axia Compliance | COMP-CN, cláusula de seguridad para contratistas: COMPLIANCE_CN_FORMA y COMPLIANCE_CN_FECHA de la firma que cubre cada CT (COMPLIANCE_CN_CUBRE), y las medidas abiertas (COMPLIANCE_CN_MEDIDAS), solo lectura (v1.5). Contratistas capturados sin Axia NOMs (3.11) | Al generar la hoja: CT_TIPO, razón social del contratista, CT_TRABAJOS, CENTRO_NOMBRE y CT_REPRESENTANTE_NOMBRE. Al emitir cada CT: CT_FOLIO y CT_TRABAJOS. Al registrar una medida desde la ronda: contratista, área y causa a); la lista de personal, para elegir el nombre donde la cláusula lo permite |
| Axia REPSE | REPSE_PROVEEDORES: REPSE_PROVEEDOR_RAZON_SOCIAL, REPSE_PROVEEDOR_FOLIO y REPSE_PROVEEDOR_ESTADO (informativo) del contratista de servicios u obras especializadas | NOM017_CONTRATISTA_PERSONAL (lista de personas por centro, para F3). Sin Axia REPSE, la NOM-017 captura en la misma tabla razón social, RFC y folio. Enlace al autodiagnóstico REPSE con la ruta de contratante |
| Autodiagnóstico | Respuestas de P06 a P15 y P21 | Preguntas I-017-1 a I-017-4 alineadas |
| Axia Plataforma | Bandeja, firmas, figuras, membrete, portal | Tipos de pendiente (3.2), figuras (10) |

En una instalación de cliente no hay intercambio con la NOM-030 ni con la NOM-019 sobre la instalación (12.5).

---

## 9. Documentos

### 9.1 Catálogo

| Clave | Documento | Numeral | Firma | DOC_MEMBRETE |
|---|---|---|---|---|
| NOM017-AR | Análisis de riesgos y determinación del EPP | 5.1, 5.2 | Quienes lo realizaron; representante | Empresa |
| NOM017-SE | Selección del EPP | 5.3, 5.4 | Quien la realizó; representante | Empresa |
| NOM017-PU | Procedimiento con fichas por modelo | 5.6; cap. 7 | Representante | Empresa |
| NOM017-CR | Hoja de riesgos y EPP del puesto | 5.7 | Persona Trabajadora | Empresa |
| NOM017-RE | Registro de equipo de protección personal | 5.12; RIT 44 | Persona Trabajadora (recibido y, en su caso, autorización de descuento); responsable de entrega | Empresa |
| NOM017-CT | Comunicación a contratista | 5.8; RFSST 7 XX | Emisor por la Empresa; acuse del contratista | Empresa |
| NOM017-SV | Registro de supervisión | 5.10; RFSST 51 VIII y XI | Supervisor | Empresa |
| EXP-017 | Carátula e índice del expediente | 9.3 | Sin firma | Empresa |

### 9.2 Orden de EXP-017
5.1 y 5.2 (AR) · 5.3 (SE) · 5.4 (certificados y fichas) · 5.5 (existencias) · 5.6 (PU) · 5.7 (CR) · 5.8 (CT) · 5.9 (registro y constancias) · 5.10 (SV) · 5.11 (señalización) · 5.12 (RE) · 8 (dictamen, si existe).

### 9.3 Firmas (encargo a Axia Plataforma)
- **Códigos nuevos:** NOM017-AR, NOM017-SE, NOM017-PU, NOM017-CR, NOM017-RE, NOM017-CT y NOM017-SV.
- **Persona Trabajadora:** según FIRMA_MODALIDAD. En el alta, CR y RE van en el mismo paquete.
- **Representante:** e.firma o según la especificación de firma.
- **Responsable de entrega y supervisor:** FES institucional o su FES de Persona Trabajadora.
- **Contratista:** acuse por enlace de un solo uso (externos sin usuario).
- **Autorización de descuento (NOM017-RE):** segunda firma de la Persona Trabajadora, aparte de la de recibido; son dos actos distintos en la hoja de evidencias. Con firma electrónica sigue FIRMA_MODALIDAD; en papel o con trazo en tableta, firma propia junto al bloque. Axia Plataforma ya la tiene en su especificación de firma (nota del 07/12/2026).
- **Hoja de riesgos (NOM017-CR):** código de un solo uso (FES), e.firma o papel impreso, según FIRMA_MODALIDAD y TIPO_FIRMA; sin trazo (decisión del usuario, 06/12/2026).
- **Encargo nuevo:** firma con trazo en tableta para la Persona Trabajadora **solo en NOM017-RE** (decisión del usuario, 06/12/2026), con candados de atribución: identificación previa (QR o número de empleado); presencia y firma de quien entrega en el mismo acto; fecha y hora del servidor, hash y bitácora; puesta a disposición en el portal con confirmación. No se captura la presión ni la velocidad del trazo (no hay datos biométricos). Mientras no exista, FES o papel.

---

## 10. Privacidad y accesos

| Perfil o figura | Ve | Hace |
|---|---|---|
| Administración y Consultoría AEXIS | Todo el módulo de sus clientes | Configura, realiza el análisis y la selección, visita |
| RH | Todo el módulo del centro, incluidos los ajustes de equipo | Configura, envía CR, gestiona contratistas, genera EXP-017 |
| Dirección | Tablero, documentos, obligaciones, plan anual | Firma como representante |
| Quien realiza el análisis o la selección | Análisis, selección, catálogo, diagnóstico del área | Elabora y firma AR y SE |
| Responsable de entrega de EPP | Equipo, tallas, entregas y ajustes de las personas del centro | Registra entregas y eventos del equipo; existencias |
| Supervisor de EPP | Personas de su área con su silueta esperada; contratistas del área | Ronda semanal; supervisión de contratistas; con Axia Compliance, registra las medidas de su área (v1.5) |
| Responsable de la NOM-030 e integrantes de la comisión | La propuesta de selección | Responden la recomendación |
| Jefatura | Si una persona de su equipo está «No apta para tareas expuestas», sin el detalle | — |
| Persona Trabajadora | Lo suyo en «Mi equipo» | Firma, reporta, revisa |
| Contratista (externo, sin usuario) | Su CT y los documentos adjuntos | Captura sus riesgos y su personal; acusa. Desde CT_INICIO y hasta CT_FIN, solo actualiza su lista (v1.5) |

**Personal de contratistas (v1.4).** Su aviso de privacidad acompaña a la CT (3.11). La lista y las constancias solo las ven RH, quien contrata y el supervisor del área; con «Servicios u obras especializadas» las lee también Axia REPSE (F3). Se conservan CONSERVACION_NOM017 contado desde CT_FIN y después se suprimen, salvo las que formen parte del expediente del Proveedor de Axia REPSE, que siguen su propio plazo. Las constancias pueden traer la CURP: no se muestra en listas ni en la ronda.

**Sin datos de salud.** EPP_AJUSTE_PERSONA describe el ajuste del equipo, nunca la condición; lo ven solo RH y el responsable de entrega. Los reportes de reacción adversa no registran diagnósticos. Ningún perfil de este módulo ve expedientes clínicos ni resultados de la NOM-035.

---

## 11. Matriz de obligaciones (carga inicial de la NOM-017)

| FILA_ID | Numeral | Tipo | Condición | Periodicidad | Evidencia |
|---|---|---|---|---|---|
| N017-01 | 5.1; RFSST 51 I | Obligación | NOM017_REQUIERE ≠ No | Por evento; revisión anual (BP) | NOM017-AR firmado |
| N017-02 | 5.2; RFSST 51 II | Obligación | NOM017_REQUIERE = Sí | Con el AR | Determinación con uso T, C o R |
| N017-03 | 5.3 a), b) | Obligación | Igual | Con el AR | NOM017-SE |
| N017-04 | 5.3 a) 4 | Obligación | Igual | Con la SE | Envío y respuestas de recomendación |
| N017-05 | 5.3 c), e) | Obligación | Igual | Por entrega | Talla y verificación en RE; ajuste |
| N017-06 | 5.3 d) | Obligación | Igual | Continua | Catálogo y RE individual |
| N017-07 | 5.3 f) | Obligación | EPP con suministro de aire | Según la NOM aplicable | Estudio de calidad del aire |
| N017-08 | 5.4; RFSST 51 III | Obligación | Cada modelo | Por compra; vigencia | Certificado o ficha confirmados |
| N017-09 | 5.5 a) | Obligación | Áreas de uso obligatorio | Continua | Existencias para visitantes |
| N017-10 | 5.5 b); RFSST 51 V | Obligación | Plan de emergencias | Continua | Existencias según el plan |
| N017-11 | 5.6; 7.1; 7.2; RFSST 51 VI | Obligación | NOM017_REQUIERE = Sí | Por cambio | NOM017-PU vigente en las lenguas requeridas |
| N017-12 | 5.7; RFSST 51 IX | Obligación | Igual | Alta, cambio, nueva versión | NOM017-CR firmadas |
| N017-13 | 5.8; RFSST 7 XX | Obligación | CENTRO_RECIBE_CONTRATISTAS = Sí | Por contrato | NOM017-CT acusada |
| N017-14 | 5.9 b) | Obligación | Persona expuesta | Antes de iniciar | Constancia (de Axia CYA o DC-3 cargada por RH) |
| N017-15 | 5.9 c), d); RFSST 51 X | Obligación | Igual | 24 meses o por cambio | Registro y constancia de habilidades laborales (DC-3), que es la evidencia aceptable (decisión del usuario, 06/12/2026) |
| N017-16 | 5.10 a); RFSST 51 VIII y XI | Obligación | NOM017_REQUIERE = Sí | Semanal por área (interno) | NOM017-SV |
| N017-17 | 5.10 b) | Obligación | CENTRO_RECIBE_CONTRATISTAS = Sí | Durante los trabajos | NOM017-SV |
| N017-18 | 5.11; RFSST 51 VII | Obligación | Áreas de uso obligatorio | Continua | Fotografías |
| N017-19 | 5.12; RFSST 51 XI | Obligación | NOM017_REQUIERE = Sí | Por evento | NOM017-RE firmados |
| N017-20 | 9.5 | Obligación | Igual | 12 meses mínimo | Tabla de conservación |
| N017-21 | 8.1 a 8.4 | Estratégica | Si el cliente lo decide | 24 meses | Dictamen |
| N017-22 | LFT 132 III; RFSST 7 X | Obligación (LFT) | Igual | Continua | Equipo sin costo; descuento solo con RE_AUTORIZA_DESCUENTO = Sí y por el RIT 46 |
| N017-23 | 6.4; LFT 490 IV | Buena práctica | Igual | Por evento | Reporte y reposición registrados |

**Instalación de cliente (12.5):** N017-09, N017-10, N017-13, N017-17 y N017-18 quedan en «No aplica»: la señalización, los visitantes, los contratistas y el plan de emergencias son del cliente. Las existencias para emergencias se pueden registrar si la Empresa quiere, sin fila. Las demás filas aplican como en cualquier centro.

---

## 12. Motor de aplicabilidad

### 12.1 Preguntas
- **P21 (nueva):** «¿Alguna persona usa, o por su tarea debería usar, equipo de protección como calzado de seguridad, guantes, lentes, tapones, casco, cubrebocas o respirador, mandil o ropa especial?» Sí / No / No sé.
- **P20 (derivada):** se activa si P21 o alguna de P06 a P15 es Sí o No sé.

### 12.2 Reglas
- Con P20 activa y sin análisis firmado: NOM017_REQUIERE = Por determinar.
- «No sé» nunca equivale a «No aplica».
- Un análisis firmado sin equipo deja la NOM en «No aplica», con el análisis como evidencia.

### 12.3 Revalidación del análisis
Pone el análisis «Por revisar» cualquiera de estos eventos:
- cambio de respuesta del motor sobre procesos, maquinaria o sustancias;
- alta o cambio de un puesto o un área del centro;
- INC-1 en el centro;
- medida de la comisión con CSH_MED_EPP = Sí que la Empresa responde «Aceptada» o «Alternativa equivalente» (NOM-019, 3.17);
- acción definitiva del uso T concluida (ACC_EPP_REF; NOM-030);
- cambio de tipo de equipo;
- certificado vencido sin reemplazo.

### 12.4 Puntos de verificación para los recorridos (CSH_PUNTOS_VERIFICACION)
PV-017-01 a PV-017-10 de «NOM-017 - Diagnóstico y diseño», 4.5. Entran solo en centros con NOM017_REQUIERE = Sí, y los de áreas, solo en áreas de uso obligatorio. No se generan para una instalación de cliente (12.5).

### 12.5 Instalación de cliente
Lugar de trabajo con LUGAR_TIPO = Instalación de cliente (catálogo de clientes REPSE). Principio del usuario (09/12/2026): la instalación no es de la Empresa; ahí la Empresa responde solo por su propio personal y todo lo del lugar es del cliente.

**a) Lo decidido (N3.1, decisión del usuario del 09/12/2026):**
- Aplica todo lo que es por persona: análisis de las actividades del personal en la instalación, selección, procedimiento, hoja de riesgos, entrega, capacitación y supervisión del uso por la propia Empresa.
- No aplican la señalización de áreas, los visitantes ni los contratistas: los pasos 6 y 7 no se muestran y sus filas quedan en «No aplica» (11). Las existencias para emergencias son opcionales.
- Cuestionario de la instalación: P21 y P06 a P15, sobre lo que hace el personal ahí. Lo responde la Empresa.
- Personas expuestas: las que tienen la instalación como lugar de prestación titular (PERSONA_CENTRO_HISTORIAL).
- Los riesgos del lugar se toman de la información que dé el cliente.
- La NOM-019 y la NOM-030 no aplican en la instalación: no hay puntos PV-017, aspectos con DX_ORIGEN «Análisis de EPP», lectura de NOM017_CALZADO_PUESTO ni evidencia para N030-25 de la instalación.

**b) Responsable, comisión e información del cliente (decisión del usuario del 19/12/2026):**
- Quien realiza el análisis y la selección se precarga con el responsable de la NOM-030 del centro de adscripción de la instalación (CLIENTE_INSTALACION_CENTRO). El paso 4 espera a ese responsable.
- La recomendación del 5.3 a) 4 va a ese responsable y a la comisión de ese centro, a la que pertenece el personal de la instalación (N3.1). Sin comisión constituida, rige el caso 9.
- El paso 3 no espera el diagnóstico de la NOM-030, que no existe para la instalación. Espera NOM017_AR_INFO_CLIENTE: el archivo con la información de riesgos que entregó el cliente o, si no la entregó, la constancia de que se le pidió por escrito, con su fecha. La visita de confirmación sigue siendo necesaria para firmar.
- El método del AR imprime esa fuente como inciso h) (anexo del modelo AR).

**c) Uso transitorio (decisión del usuario del 19/12/2026):** la medida definitiva le corresponde al cliente, porque el lugar es suyo. Una fila con AR_USO = T no se liga a una acción del programa de la NOM-030: se registra la medida que se pidió al cliente (AR_MEDIDA_DEFINITIVA) y la fecha de la solicitud escrita (AR_T_SOLICITUD_FECHA). El apartado 5 del AR imprime el texto alterno del anexo. Sin esa fecha, no se firma.

---

## 13. Diccionario de variables

### 13.1 Reutilizadas
PATRON_RAZON_SOCIAL, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, PUESTO, AREA, ACTIVIDADES_PRINCIPALES, PUESTO_BIPEDESTACION, JORNADA_ID, TRAB_NOMBRE, FIRMA_MODALIDAD, REP_NOMBRE, LUGAR_FIRMA, FECHA_FIRMA, DOC_MEMBRETE, EMPRESA_MEMBRETE, DOC_MEMBRETE_VERSION, DOC_PUESTA_DISPOSICION, BIEN_* (lectura desde el RIT), INC-1.

### 13.2 De otras líneas y módulos
- RESPONSABLES_NOMS, MATRIZ_OBLIGACIONES y MATRIZ_MES_REGULARIZACION (comunes).
- NOM030_RESPONSABLE, NOM030_VISITA, NOM030_DX_DISPONIBLE, NOM030_DIAG_VERSION, NOM030_DIAG_FECHA, DX_*, AG_*, ACC_* (con ACC_EPP_REF), CENTRO_RECIBE_CONTRATISTAS y BIP_* (NOM-030).
- CSH_INTEGRANTES, CSH_PUNTOS_VERIFICACION y CSH_MED_EPP (NOM-019).
- BANCO_AUTODIAGNOSTICO y AUTODIAG_RESPUESTAS (autodiagnóstico).
- LUGAR_TIPO (plataforma), CLIENTE_RAZON_SOCIAL y CLIENTE_INSTALACION_CENTRO (catálogo de clientes REPSE de Axia RH), para la instalación de cliente (12.5).
- REPSE_PROVEEDORES, REPSE_PROVEEDOR_RAZON_SOCIAL, REPSE_PROVEEDOR_RFC, REPSE_PROVEEDOR_FOLIO y REPSE_PROVEEDOR_ESTADO (catálogo único de proveedores de Axia REPSE, F3; diccionario v1.28, 14).
- (v1.4) COMPLIANCE_CN_FORMA y COMPLIANCE_CN_FECHA (Axia Compliance; diccionario, 13.10); desde la v1.5, de la firma que cubre cada CT (COMPLIANCE_CN_CUBRE), y COMPLIANCE_CN_MEDIDAS, solo lectura; REPSE_CONTRATO_LUGARES (Axia REPSE); LINEA_ESTADO (plataforma), para ofrecer la cláusula.

### 13.3 Del módulo

Definición completa (nivel, tipo, validación y qué activa) en el apartado «Impacto en el sistema» de cada documento:

| Grupo | Variables | Definición en |
|---|---|---|
| Cálculos | NOM017_REQUIERE, NOM017_AREA_USO_OBLIGATORIO, AR_EPP_PERSONA, NOM017_APTA_EXPUESTA, NOM017_CALZADO_PUESTO, EPP_TALLA_ULTIMA, SV_CAUSA, NOM017_RUTA_PASO | Sección 1 de esta especificación |
| Configuración | NOM017_RESP_ENTREGA, NOM017_SUPERVISOR_MODO (Centro / Por área; Centro por omisión; v1.1), NOM017_SUPERVISOR (por centro o por área según el modo), NOM017_REVISION_PRETURNO, NOM017_VISITANTES_REGISTRO, NOM017_PU_IMPRESO_AREAS, NOM017_PLANO_CENTRO, NOM017_PU_LAVADO | Experiencia, 15; modelo PU, 6 |
| Catálogo | EPP_CATALOGO con EPP_FABRICANTE, EPP_MODELO, EPP_PROTECCION, EPP_GRADO, EPP_LIMITACIONES, EPP_NO_PROTEGE, EPP_USO, EPP_VERIFICACION, EPP_REVISION_DURANTE_DESPUES, EPP_VIDA_UTIL, EPP_LIMPIEZA, EPP_DESCONTAMINACION, EPP_MANTENIMIENTO, EPP_MANTENIMIENTO_TEXTO, EPP_ALMACENAMIENTO, EPP_REACCIONES, EPP_DISPOSICION, EPP_INDICACION_EMPRESA, EPP_FICHA_CONFIRMADA_FECHA, EPP_TALLAS, EPP_COMPARTIBLE, EPP_VALOR_REPOSICION, EPP_REQUIERE_DEVOLUCION y certificación; EPP_FICHA_EXTRACCION | Diseño, 8.1; modelos SE, PU y CR-RE |
| Análisis | NOM017_AR_* y AR_* (incluida AR_CONSECUENCIA) | Modelo AR, 5; modelo CR-RE, 9 |
| Selección | NOM017_SE_*, SE_*, SE_REC_* | Modelo SE, 5 |
| Procedimiento | NOM017_PU_*, FICHA_ID, FICHA_PUESTOS_AREAS | Modelo PU, 6 |
| Hoja de riesgos | NOM017_CR_*, CR_* | Modelo CR-RE, 9 |
| Registro | EPP_REGISTRO con RE_* (incluida RE_AUTORIZA_DESCUENTO); EPP_AJUSTE_PERSONA (EPP_AJUSTE, EPP_AJUSTE_DESCRIPCION); CENTRO_DOMICILIO_COMPLETO | Modelo CR-RE, 9 |
| Existencias y visitantes | NOM017_EXISTENCIAS, NOM017_VISITANTE | Diseño, 8.1; experiencia, 15 |
| Contratistas | NOM017_CT, CT_*, NOM017_CT_ENLACE, NOM017_CONTRATISTA_PERSONAL. CT_CONTRATISTA_RAZON_SOCIAL, solo con CT_TIPO = Otro contratista; con Servicios u obras especializadas se lee REPSE_PROVEEDOR_* (13.2 y 3.11). CT_REPSE_FOLIO se elimina (v1.3) | Modelo CT-SV-EXP, 9; experiencia, 15 |
| Capacitación sin Axia CYA | NOM017_CONSTANCIA_EXTERNA | 13.5 |
| Instalación de cliente | NOM017_AR_INFO_CLIENTE, NOM017_AR_INFO_CLIENTE_FECHA, NOM017_AR_INFO_CLIENTE_ARCHIVO, AR_T_SOLICITUD_FECHA | 13.5; modelo AR |
| Supervisión y reportes | NOM017_SV, SV_*, NOM017_REPORTE, NOM017_CHECK_PRETURNO | Modelo CT-SV-EXP, 9; experiencia, 15 |
| Expediente | EXP017_*, EXP_* | Modelo CT-SV-EXP, 9 |
| Plazos y tablas | Sección 6.1 | Esta especificación |
| Catálogos de plataforma | REGIONES_ANATOMICAS, TIPOS_EPP (con región y EPP_CAMPOS_OBLIGATORIOS por tipo; v1.1), EPP_NO_COMPARTIBLE, NOM_PRODUCTO_EPP, CONSECUENCIAS_RIESGO, NOM017_AIRE_LIMITES, NOM017_MUESTREO_ENTREVISTAS | Diseño, 8.1; modelos |

### 13.4 Eliminadas o sustituidas (no programar)
- SUGERENCIAS_APENDICE_I: la sustituye TIPOS_EPP.
- «Portal del contratista» como usuario: lo sustituye NOM017_CT_ENLACE.
- Tallas como dato del alta: se capturan en EPP_REGISTRO.
- Cápsulas por tipo de equipo (v1.2): no se programan.

### 13.5 Variables nuevas de la v1.2

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM017_CONSTANCIA_EXTERNA | Evento (persona y tipo de equipo) | Archivo PDF o imagen y fecha de emisión, no futura, obligatorias. La carga RH solo sin Axia CYA activa. Se registra, no se valida | Casilla «Tomó su curso»; N017-14 y N017-15; refuerzo contado desde la fecha |
| RE_AUTORIZA_DESCUENTO | Evento (registro) | Sí / No, sin valor por omisión; solo en Entrega o Reposición de equipo reutilizable con RE_VALOR_REPOSICION; firma propia | Bloque del RE; Axia RH: FD-3 ofrece el descuento solo con Sí |
| NOM017_AR_INFO_CLIENTE | Evento (análisis de una instalación de cliente) | Recibida · Solicitada sin respuesta; obligatoria para firmar el AR con LUGAR_TIPO = Instalación de cliente | Paso 3; inciso h) del método del AR |
| NOM017_AR_INFO_CLIENTE_FECHA | Evento | Fecha no futura: de entrega del cliente o de la solicitud escrita | Inciso h) |
| NOM017_AR_INFO_CLIENTE_ARCHIVO | Evento | Archivo: la información del cliente o la solicitud escrita | Expediente; EXP-017, 5.1 |
| AR_T_SOLICITUD_FECHA | Evento (fila del AR) | Fecha no futura; obligatoria con AR_USO = T en instalación de cliente, en lugar de AR_ACC_REF y AR_ACC_TERMINO | Apartado 5 alterno del AR |

---

## 14. Dependencias (encargos, por conducto del Cerebro)

- **Axia RH:**
  - eventos de alta, reingreso, cambio de puesto, área o lugar de prestación y baja hacia Axia NOMs;
  - bloque «Equipo de protección» en el alta y el cambio;
  - idioma de la persona cuando no habla español (opcional en el alta);
  - FD-5 con los BIEN_* de EPP_REGISTRO (tabla de equivalencias, modelo CR-RE, 9);
  - acta de devolución de la baja con el equipo marcado EPP_REQUIERE_DEVOLUCION;
  - EQUIPO_DESCRIPCION sin EPP;
  - PERFIL_RIESGOS ligado al análisis vigente;
  - FD-3 lee RE_AUTORIZA_DESCUENTO (atendido por Axia RH: RIT, cambio 11; módulo 4, punto 8);
  - **sin cambio de texto del RIT**.
- **Axia Plataforma:**
  - códigos de firma (9.3), firma con trazo en tableta y segunda firma de la autorización de descuento (esta, atendida);
  - figuras como funciones calculadas;
  - tipos de pendiente (3.2);
  - componente de silueta;
  - modo kiosco con QR;
  - carga asistida de fichas y traducción asistida, con validación humana;
  - pantalla de visitantes sin usuario;
  - enlace de contratistas con carga de archivos;
  - plano del centro;
  - QR del 6.4;
  - captura móvil sin conexión;
  - EXP-017 como PDF único o ZIP.
- **Axia CYA:** curso por tipo de equipo con práctica presencial, constancia de habilidades laborales, y refuerzo a 24 meses y por cambio de modelo. Sin cápsulas (v1.2); si después se quieren, será un encargo nuevo.
- **Axia Compliance:** cláusula del contrato con contratistas (equipo, CT, lista de personal, impedir el ingreso o suspender la actividad): atendido con COMP-CN v1.0 (`axia-compliance/modelos/Cláusula de seguridad para contratistas (COMP-CN).md`, 21/12/2026). El punto 5 de NOM017-CT no cambia: sus reglas coinciden. Su especificación v1.0 (27/12/2026) agrega la confirmación, las firmas por comunicación y el registro de medidas: atendida con la v1.5.
- **Axia REPSE:** catálogo único de proveedores (D7) con sus nombres canónicos (F3, 20/12/2026): atendido. Aviso a la NOM-017 cuando un proveedor pasa a «Sin registro vigente» (F3, 3.2).
- **NOM-030** (v1.2, confirmado): origen «Análisis de EPP», acción con uso T y ACC_EPP_REF, NOM030_DX_DISPONIBLE, lectura de NOM017_CALZADO_PUESTO, evidencia compartida de contratistas (N030-25).
- **NOM-019** (v1.2, confirmado): tarea «Opinión sobre selección de EPP»; filas PV-017; CSH_MED_EPP.
- **NOM-002:** plan de emergencias y brigadas para las existencias.
- **Autodiagnóstico:** banco con P21 e I-017-1 a I-017-4.

---

## 15. Pendientes que no bloquean

1. Estado de la NOM-113-STPS-2009 y la NOM-116-STPS-2009 en PLATIICA antes de cargarlas en NOM_PRODUCTO_EPP. La NOM-115-STPS-2009 está vigente.
2. Firma con trazo en tableta solo en el RE (decidida el 06/12/2026): pendiente de que Axia Plataforma la incorpore; mientras tanto, FES o papel.
3. ~~Cotejo literal de los arts. 9 y 14 a 17 de la LFPDPPP~~: hecho el 25/12/2026 (nota de Cerebro, sin versión nueva). Cambia el texto de los tres avisos; aprobado por el usuario el 25/12/2026. Si ya se programaron, se sustituye el texto y se crea versión nueva (NOM017_AVISO_VIS_VERSION).

Resuelto el 21/12/2026: REPSE_PROVEEDORES y sus campos están en el diccionario (v1.28, 14).

Resuelto el 06/12/2026 al integrar el corte: C-017-1 = C25 y C-017-2 = C26 en el mapa.

Resueltos el 06/12/2026: la constancia de habilidades laborales (DC-3) es la evidencia del 5.9; el aviso de privacidad de visitantes está redactado («NOM-017 - Aviso de privacidad de visitantes»).


---

## 16. Textos de los documentos

Se programan **literalmente** desde los modelos aprobados, sin corregir la redacción:

| Documentos | Fuente |
|---|---|
| NOM017-AR | «NOM-017 - Modelo de análisis de riesgos y determinación del EPP», apartado 2 |
| NOM017-SE | «NOM-017 - Modelo de selección del EPP», apartado 2 |
| NOM017-PU y fichas | «NOM-017 - Modelo de procedimiento de uso y fichas del EPP», apartados 2 y 3 |
| NOM017-CR, NOM017-RE | «NOM-017 - Modelos de hoja de riesgos y registro de entrega», apartados 3 y 5 |
| NOM017-CT, NOM017-SV, EXP-017 | «NOM-017 - Modelos de contratistas, supervisión y expediente de inspección», apartados 2, 4 y 6 |
| Aviso de privacidad de visitantes (simplificado e integral) | «NOM-017 - Aviso de privacidad de visitantes», apartados 2 y 3 |
| Aviso de privacidad para el personal de contratistas (v1.4) | «NOM-017 - Aviso de privacidad de visitantes», apartado 3 bis |

Las tablas de depuración, las notas de redacción y los escenarios de esos documentos no se programan.

Para el repositorio: el Cerebro copia esos documentos junto con esta especificación, como anexos de textos.

**Anexos que cambian con la v1.5** (sin cambio en el texto impreso):
- «NOM-017 - Modelos de contratistas, supervisión y expediente de inspección»: vigencia del enlace y registro de medidas en las reglas de la CT;
- «NOM-017 - Experiencia en la plataforma» (documento de diseño): enlace, estado por comunicación y botón de la ronda.

**Anexos que cambiaron con la v1.4:**
- «NOM-017 - Aviso de privacidad de visitantes»: apartado 3 bis, aviso para el personal de contratistas;
- «NOM-017 - Modelos de contratistas, supervisión y expediente de inspección»: el aviso entra en la lista de documentos por omisión y se menciona la cláusula COMP-CN; el texto impreso no cambia;
- «NOM-017 - Experiencia en la plataforma» (documento de diseño): tarjeta de la cláusula y aviso en el enlace.

**Anexos que cambiaron con la v1.3:**
- «NOM-017 - Modelos de contratistas, supervisión y expediente de inspección»: variables del contratista según CT_TIPO; el texto impreso no cambia;
- «NOM-017 - Experiencia en la plataforma» (documento de diseño): enlace al autodiagnóstico REPSE y estado del registro.

**Anexos que cambiaron con la v1.2:**
- «NOM-017 - Modelos de hoja de riesgos y registro de entrega»: bloque «Autorización de descuento» y valor de reposición solo en equipo reutilizable, como texto propio del modelo (sustituye las notas de Cerebro del 07/12/2026);
- «NOM-017 - Modelo de análisis de riesgos y determinación del EPP»: inciso h) del método y apartado 5 alterno para la instalación de cliente (aprobados el 19/12/2026);
- «NOM-017 - Modelos de contratistas, supervisión y expediente de inspección»: catálogo de Axia REPSE y sin cápsula de repaso;
- «NOM-017 - Experiencia en la plataforma» (documento de diseño): sin cápsulas.

---

## 17. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro de oficinas con P21 = No y P06 a P15 = No | P20 inactiva; la NOM no aparece en el tablero |
| 2 | Centro con P21 = «No sé» y las demás preguntas respondidas | NOM017_REQUIERE = Por determinar; tarjeta en la fila normal con «Analiza los riesgos» |
| 2 bis | P21 = «No sé» con preguntas sin responder | Tarjeta en «Por confirmar si te aplican», con «Responder N preguntas» |
| 3 | Análisis firmado sin ninguna fila con equipo | NOM017_REQUIERE = No; filas N017 en «No aplica» con el AR como evidencia; la tarjeta sale del tablero |
| 4 | Intento de firmar el análisis sin visita | Bloqueado; «Preliminar» |
| 5 | Fila con uso T sin acción del programa | Firma desactivada; faltante pulsable |
| 6 | Análisis firmado con un riesgo de área | Área de uso obligatorio; pendientes de señalización y de existencias para visitantes; aspecto «Análisis de EPP» en el DX de la NOM-030, que pasa a «Por revisar» |
| 7 | Puesto de pie con calzado determinado | Nota de trabajo de pie en el AR; NOM017_CALZADO_PUESTO expuesto; BIP_CALZADO precargado en la NOM-030 |
| 8 | Modelo sin certificado cuando existe NOM de producto | No aparece en la selección |
| 9 | Selección sin comisión constituida | Se envía solo al responsable; constancia «sin comisión constituida»; no bloquea |
| 10 | La comisión no responde | Al vencer NOM017_DIAS_RECOMENDACION se habilita la firma; tabla con envío sin respuesta |
| 11 | Recomendación no seguida sin explicación | Firma desactivada hasta capturar SE_REC_ATENCION |
| 12 | Intento de marcar guantes como compartibles | Bloqueado |
| 13 | Centro con riesgo biológico | PU con apartado 8 y uso exclusivo; NOM017_PU_LAVADO obligatorio si hay ropa de protección |
| 14 | Persona que solo habla una lengua distinta del español | Pendiente de traducción validada; N017-11 «Pendiente»; la CR se puede entregar con lectura asistida |
| 15 | Alta en un puesto con equipo | Bloque en el alta con CR y RE; persona «No apta para tareas expuestas» hasta la constancia |
| 16 | Alta en un puesto sin análisis firmado | El alta sigue; bloque «Todavía no aplica»; pendiente del análisis |
| 17 | Negativa a firmar la recepción | Equipo entregado; constancia con dos testigos; aviso a RH |
| 18 | Entrega sin verificar la talla | Firma desactivada |
| 19 | Reposición por desgaste sin devolver el anterior | Se entrega el nuevo; motivo obligatorio; sin cargo |
| 20 | Reposición por Pérdida | Aviso a RH; el registro no admite cargo; FD-5 en Axia RH toma los datos del bien del RE |
| 21 | Baja de una persona con arnés asignado | El acta de devolución de Axia RH lista el arnés; RE de devolución |
| 22 | Guantes desechables | Dotación semanal con una firma; solo Entrega y Reposición |
| 23 | Ronda: persona sin equipo con CR, entrega y constancia vigentes | SV_CAUSA = Persona; se ofrece a RH el procedimiento del RIT; advertencia LFT 489 en la pantalla |
| 24 | Ronda: persona sin equipo y sin constancia | SV_CAUSA = Empresa; pendiente de capacitación; no se ofrece la sanción |
| 25 | Contratista REPSE que empieza sin acuse | Pendiente en rojo; aviso el día de inicio; la ronda lo marca |
| 26 | Contratista sin constancias de su personal | «Sin constancia cargada»; nada se certifica |
| 27 | Reporte «Mi equipo ya no protege» | Pendiente al responsable de entrega; aviso al vencer NOM017_DIAS_REPORTE |
| 28 | Cambio de modelo de lentes | Nueva SE y PU; CR nueva a las personas del puesto; refuerzo de capacitación asignado |
| 29 | Certificado vencido de un modelo en uso | Selección «Por revisar»; las entregas advierten, no se bloquean |
| 30 | «Inspección hoy» con 3 de 10 constancias | Fila 5.9 «Pendiente (3 de 10)»; botón «Resolver»; muestra de entrevistas según la tabla |
| 31 | Generar EXP-017 con una fila sin evidencia | El índice la muestra «Sin evidencia»; no se oculta |
| 32 | Persona con ajuste de equipo | La jefatura y el supervisor no ven la descripción; el pendiente dice «Entregar equipo con ajuste» |
| 33 | Empresa sin membrete cargado | Documentos sin membrete; ninguno con AEXIS |
| 34 | Empresa en la instalación de un cliente REPSE | La instalación tiene su propio análisis de lo que hace el personal ahí; los riesgos del lugar se toman de la información del cliente; sin pasos 6 y 7 (12.5) |
| 35 | (v1.1) Configuración de un centro nuevo | Quien analiza, quien entrega y un supervisor para todo el centro ya precargados; la persona solo confirma; «Más opciones» cerradas |
| 36 | (v1.1) Se elige «guantes contra cortes» para un riesgo | La silueta marca «extremidades superiores» sin que nadie la toque |
| 37 | (v1.1) Respuesta «Sí, se va a instalar; el equipo es mientras tanto» | AR_USO = T; se abre la creación de la acción del programa |
| 38 | (v1.1) Selección de un modelo con ficha confirmada, sin riesgo químico, con envío hecho | SE_C1 a SE_C5 llenos; la persona no ve ninguna casilla |
| 39 | (v1.1) Alta de un guante desechable en el catálogo | Solo cuatro campos obligatorios |
| 40 | (v1.1) Reposición del mismo modelo y talla, sin ajuste | No se preguntan las verificaciones; el RE imprime «Confirmada en la entrega del …» |
| 41 | (v1.1) Reposición con cambio de talla | Se preguntan las verificaciones |
| 42 | (v1.1) Contratista sin su lista de personal a la mano | Puede acusar; la lista queda pendiente en el mismo enlace, que desde la v1.5 la recibe hasta CT_FIN |
| 43 | (v1.1) Ronda en un área de veinte personas, todas con su equipo | Un toque: «Todos con su equipo completo» |
| 44 | (v1.1) Persona sin curso vista por su jefatura | «Todavía no puede hacer tareas que requieren equipo de protección», sin detalle |
| 45 | (v1.2) Entrega de un arnés con valor de reposición; la persona firma la autorización | RE con el bloque y su firma propia, aparte de la de recibido; RE_AUTORIZA_DESCUENTO = Sí; FD-3 de Axia RH puede ofrecer el descuento si luego se establece dolo o negligencia |
| 46 | (v1.2) La misma entrega; la persona pulsa «No firmar» | Equipo entregado; el RE imprime «La Persona Trabajadora no firmó la autorización de descuento»; RE_AUTORIZA_DESCUENTO = No |
| 47 | (v1.2) Kiosco: se intenta cerrar sin elegir en la pantalla de autorización | No se cierra; no hay opción marcada de antemano |
| 48 | (v1.2) Dotación semanal de guantes desechables con NOM017_PU_REMITE_RIT = Sí | No se pide valor de reposición; el RE no lo imprime ni ofrece la autorización |
| 49 | (v1.2) Selección firmada y nadie con su paquete completo | «Opera» disponible; en la ronda todas aparecen en el bloque «Todavía no pueden…»; ninguna excepción automática |
| 50 | (v1.2) En la ronda, el supervisor ve a una persona de ese bloque en una tarea expuesta y la marca | Excepción con SV_CAUSA = Empresa; pendiente de la causa; no se ofrece el RIT |
| 51 | (v1.2) Empresa sin Axia CYA; RH carga la DC-3 de una persona | «Tomó su curso» marcada; N017-14 en «Cumple» si lo demás está completo; refuerzo contado desde la fecha de emisión |
| 52 | (v1.3) Contratista de servicios especializados con Axia REPSE activa | Se elige de REPSE_PROVEEDORES; razón social y folio no se recapturan ni se verifican en este módulo; se muestra REPSE_PROVEEDOR_ESTADO |
| 53 | (v1.3) El mismo contratista sin Axia REPSE | Se capturan razón social, RFC y folio en la tabla del catálogo, sin estado; al contratar Axia REPSE, no se recapturan |
| 54 | (v1.2) «Mi equipo» e «Inspección hoy» | Fichas del procedimiento como repaso; ninguna cápsula |
| 55 | (v1.2) Ruta de una instalación de cliente | Pasos 1 a 5 y 8; sin 6 y 7; N017-09, 10, 13, 17 y 18 en «No aplica»; sin PV-017; «Operación» al completar los pasos 1 a 5 |
| 56 | (v1.2) Instalación de cliente sin la información de riesgos del cliente | Firma del AR bloqueada hasta capturar NOM017_AR_INFO_CLIENTE; con «Solicitada sin respuesta», el inciso h) lo dice así |
| 57 | (v1.2) Instalación de cliente con una fila de uso T | Se piden la medida solicitada al cliente y la fecha de la solicitud, sin acción del programa; apartado 5 con el texto alterno |
| 58 | (v1.3) Contratista especializado en «Sin registro vigente» | La CT se emite y se acusa igual; aviso a quien contrata y a RH; el estado no se imprime |
| 59 | (v1.3) Sin Axia REPSE, se captura un RFC que ya está en el catálogo | No se crea otro proveedor; se ofrece usar el existente |
| 60 | (v1.3) «Otro contratista» | CT_CONTRATISTA_RAZON_SOCIAL, sin folio, RFC ni estado; no entra a REPSE_PROVEEDORES |
| 61 | (v1.3) Enlace al autodiagnóstico REPSE desde el contratista | Abre la ruta de contratante con RP01 ya contestada |
| 62 | (v1.3) Concluye en la NOM-030 la acción definitiva de un uso T | Aviso a quien realiza el análisis; análisis «Por revisar»; el equipo sigue siendo obligatorio hasta la nueva versión firmada |
| 63 | (v1.3) La Empresa responde «Alternativa equivalente» a una medida con CSH_MED_EPP = Sí | Análisis «Por revisar» |
| 64 | (v1.4) Alta de un contratista con Axia Compliance activa; se elige «Ahora no» | La CT se emite y se acusa igual; la ficha dice «Sin firmar»; un aviso a quien contrata |
| 65 | (v1.4) Contratista con CC-1 de Axia REPSE firmado y cargado | «Firmada en el contrato», con su fecha; no se ofrece la hoja |
| 66 | (v1.4) Cliente sin Axia Compliance ni Axia REPSE | No aparece la tarjeta de la cláusula; el aviso de privacidad para el personal de contratistas sí acompaña a la CT |
| 67 | (v1.4) El contratista acusa y abre la carga de su lista | Ve la indicación y «Descargar el aviso»; la bitácora guarda la versión |
| 68 | (v1.4) Empresa sin AVISO_CORREO_DATOS | La CT se emite y se acusa; la carga de la lista espera a que RH capture el correo |
| 69 | (v1.5) A mitad de los trabajos, el contratista agrega a dos personas desde su enlace | Entran a la lista como «Nueva desde el…», con el aviso de privacidad a la mano; no puede cambiar riesgos, equipo ni acuse |
| 70 | (v1.5) El contratista abre el enlace al día siguiente de CT_FIN | El enlace ya no funciona |
| 71 | (v1.5) El contratista manda por correo su lista a quien contrata | Quien contrata la carga; queda quién lo hizo |
| 72 | (v1.5) Una persona sale de la lista | Queda con fecha de baja y en el historial |
| 73 | (v1.5) Contratista con hoja firmada; se emite otra CT por la renovación, con los mismos trabajos | La nueva CT se muestra «Firmada en hoja»; no se pide otra |
| 74 | (v1.5) El mismo contratista, con una CT para trabajos distintos | «Sin firmar» en la CT nueva y un aviso a quien contrata; la anterior sigue firmada |
| 75 | (v1.5) Contrato de Axia REPSE con la cláusula que cubre los centros A y B; el contratista va a trabajar al centro C | A y B, «Firmada en el contrato»; C, «Sin firmar», y se ofrece la hoja |
| 76 | (v1.5) En la ronda, el supervisor detiene a una persona del contratista que trabaja sin su equipo | Marca la excepción y abre «Registrar una medida» con contratista, área y causa a) puestos; el sistema no pide el registro para detener el trabajo |
| 77 | (v1.5) Cliente sin Axia Compliance | La ronda no muestra medidas ni el botón; todo lo demás igual |
| 78 | (v1.5) Cliente con Axia Compliance que activa Axia NOMs y ya tenía dos contratistas con hoja firmada | Aparecen en el paso 7 como «Por comunicar», sin recaptura; al emitir la CT con los mismos trabajos, se muestra «Firmada en hoja» |
