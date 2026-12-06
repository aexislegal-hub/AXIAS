# AXIA NOMs — MÓDULO NOM-017: EQUIPO DE PROTECCIÓN PERSONAL

**Especificación para programación v1.0** · 06/12/2026 · Conversación NOM-017 · Aprobada por el usuario el 06/12/2026 (provisional hasta la revisión final de la línea).

Estado del modelo: aprobado por el usuario entre el 04 y el 06/12/2026, provisional hasta la revisión final de la línea:
- diseño, propuestas P1 a P12 y decisiones del 04/12/2026;
- NOM017-AR, NOM017-SE y la experiencia en la plataforma (05/12/2026);
- NOM017-PU, NOM017-CR y NOM017-RE (06/12/2026);
- NOM017-CT, NOM017-SV y EXP-017 (06/12/2026).

Incluye:
- el encargo del mapa de Axia NOMs del 05/12/2026 (ruta de implementación y tipos de pendiente para la bandeja, con la forma de la corrida 1 de experiencia);
- el encargo de la NOM-030 v1.1 sobre calzado y trabajo de pie.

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

## 0. Convenciones

- **Variables.** Nombres canónicos del diccionario único. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras.** Ningún plazo, periodicidad, frecuencia ni muestra va en el código ni en los textos. Viven en la tabla de plazos con vigencia (6.1) y en NOM017_MUESTREO_ENTREVISTAS.
- **PDF.** Rige la regla general de Axia Plataforma: impresión del navegador sin encabezado ni pie, con vista previa y «Descargar todos». Arial 12, carta.
- **Membrete.** DOC_MEMBRETE = Empresa en todos los documentos del módulo. Sin EMPRESA_MEMBRETE cargado, salen sin membrete. Ninguno lleva la marca AEXIS ni Axia (C15). AEXIS solo aparece con el nombre de la persona que realizó el análisis o la selección, porque el 5.1 g) exige su firma.
- **Unidad de cumplimiento:** el centro de trabajo, incluidas las instalaciones del catálogo de clientes REPSE donde la Empresa presta servicios. El análisis es por puesto y por área.
- **Configuración propia:** dentro de la ruta de la NOM (paso 1, «Configura»), por centro. La configuración general de Axia NOMs solo guarda lo de toda la Empresa (catálogo de responsables y plazos internos).
- **Experiencia.** Rigen las reglas de la corrida 1 (sección 2 de ese documento): semáforo único, siguiente paso en cada estado, asistentes con vista previa y faltantes, títulos con verbo, «¿Por qué?», «Obligaciones» en lugar de «matriz», celular, sin recaptura.
- **Clientes sin Axia RH (modalidad 2):** personas, puestos, áreas y centros vienen de la carga de plantilla con los mismos nombres de variable. FIRMA_MODALIDAD y el idioma se capturan en la capa de datos de Axia RH (C8).
- **Plazos:** periodicidades por mes calendario; plazos en días, en días naturales (C16 y C23).

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Configuración NOM-017 | Centro | Figuras (responsables de entrega, supervisores por área, quien realiza el análisis y la selección), lavado de ropa contaminada, opciones (revisión antes del turno, visitantes, procedimiento impreso en áreas, plano) |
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

### 3.1 Ruta de implementación (encargo del 05/12/2026)

| # | Paso | Qué hace la persona | Se completa con | Bloqueado por |
|---|---|---|---|---|
| 1 | Configura | Figuras, lavado, opciones; plazos internos de solo lectura | Configuración completa | — |
| 2 | Confirma si te aplica | P21 y P06 a P15 sin respuesta, una por pantalla | Respuestas completas | — |
| 3 | Analiza los riesgos | Asistente del análisis; visita de confirmación; firma | NOM017-AR firmado. Si NOM017_REQUIERE = No, la NOM pasa a «No aplica» y la ruta termina | Paso 1; NOM-030: diagnóstico firmado o visita registrada (paso 4 de su ruta) |
| 4 | Carga tu equipo | Catálogo con carga asistida | Cada tipo determinado con al menos un modelo con certificado o ficha confirmados | Paso 3 |
| 5 | Elige el equipo | Comparador; envío a recomendación; firma | NOM017-SE firmada | Paso 4; NOM-030: responsable designado (paso 2). La comisión no bloquea |
| 6 | Prepara el procedimiento | Revisión de fichas; lavado; traducciones validadas; firma | NOM017-PU firmado en todas las lenguas requeridas | Paso 5 |
| 7 | Informa a cada persona | Envío de CR | Personas expuestas con CR vigente firmada | Pasos 3 y 6 |
| 8 | Capacita | Asignación del curso (Axia CYA) | Personas expuestas con constancia vigente | Paso 5 |
| 9 | Entrega el equipo | Kiosco o flujo del alta | Personas expuestas con entrega vigente de todo su equipo | Paso 5 |
| 10 | Señaliza y prepara visitantes y emergencias | Fotografías por área; existencias | Evidencia por área; existencias en el mínimo o arriba | Pasos 3 y 5; plan de emergencias (NOM-002) para las de emergencia, cuando exista |
| 11 | Recibe a contratistas | NOM017-CT por enlace antes del inicio | Contratistas activos con CT acusada | Paso 3; solo con CENTRO_RECIBE_CONTRATISTAS = Sí |
| 12 | Opera | Ronda semanal, reposiciones, reportes, refuerzos, revalidación, revisión anual | Recurrente | Paso 9 |

- **Al completar los pasos 1 a 11** la NOM pasa a «Operación».
- **Contador ámbar** en la ruta: personas con NOM017_APTA_EXPUESTA = No, con «Completar su paquete».
- **Tarjeta del tablero:** «Equipo de protección personal · NOM-017». Con NOM017_REQUIERE = Por determinar aparece en «Por confirmar si te aplican», con «Responder N preguntas». Con «No aplica» sale del tablero.

### 3.2 Tipos de pendiente para la bandeja

| Pendiente | Para quién | Se cierra cuando |
|---|---|---|
| Configurar responsables de entrega y supervisores del centro | RH, AEXIS | Configuración completa |
| Hacer el análisis de riesgos; programar la visita; firmar el análisis | Quien realiza el análisis, AEXIS; representante | NOM017-AR firmado |
| Revisar el análisis por un cambio | Quien realiza el análisis | Nueva versión firmada |
| Cargar el certificado o la ficha de un modelo; renovar un certificado por vencer | RH (o quien compra) | Documento vigente confirmado |
| Dar opinión sobre la selección del equipo | Responsable de la NOM-030; integrantes de la comisión | Respuesta o plazo vencido |
| Firmar la selección; firmar el procedimiento | Quien realizó la selección; representante | Documento firmado |
| Validar la traducción del procedimiento | RH | Traducción validada |
| Firmar la hoja de riesgos | Persona Trabajadora | CR firmada (o negativa con testigos) |
| Tomar el curso de equipo de protección o su refuerzo | Persona Trabajadora (Axia CYA) | Constancia registrada |
| Entregar equipo a una persona nueva o que cambió de puesto; reponer equipo que cumple su vida útil | Responsable de entrega | RE firmado |
| Firmar la recepción del equipo | Persona Trabajadora | Firma registrada (o negativa con testigos) |
| Atender un reporte de equipo que ya no protege | Responsable de entrega | Reposición o reparación registrada |
| Hacer la ronda semanal del área | Supervisor del área | SV de la semana |
| Resolver la causa de un uso incorrecto atribuible a la Empresa | RH; responsable de entrega | Causa resuelta |
| Reponer existencias para visitantes o emergencias | Responsable de entrega | Existencias en el mínimo o arriba |
| Comunicar riesgos y equipo a un contratista antes del inicio | Quien contrata, RH | CT acusada |
| Supervisar a un contratista durante sus trabajos | Supervisor del área | SV del periodo de trabajos |
| Colocar la señalización de un área de uso obligatorio | RH, mantenimiento | Fotografía registrada |

**Privacidad de los pendientes:**
- Un ajuste del equipo se titula «Entregar equipo con ajuste», sin la causa, y solo lo ven RH y el responsable de entrega.
- La jefatura no recibe pendientes de reacciones adversas.
- Nunca hay un pendiente sobre uno mismo (regla de la plataforma).

### 3.3 Configura (paso 1)
- NOM017_RESP_ENTREGA (una o más personas por centro) y NOM017_SUPERVISOR (por área de uso obligatorio o con puestos expuestos). Son figuras calculadas de la plataforma, no se asignan a mano en usuarios.
- Quien realiza el análisis y la selección: del catálogo RESPONSABLES_NOMS.
- NOM017_PU_LAVADO (obligatoria si hay ropa de protección con riesgo químico o biológico).
- Opciones apagadas por omisión: NOM017_REVISION_PRETURNO, NOM017_VISITANTES_REGISTRO (exige el aviso de privacidad de visitantes vigente), NOM017_PU_IMPRESO_AREAS, NOM017_PLANO_CENTRO.
- De solo lectura, con enlace a la configuración general: NOM017_DIAS_COMUNICACION, NOM017_DIAS_REPORTE, NOM017_FRECUENCIA_SUPERVISION, NOM017_DIAS_RECOMENDACION, NOM017_ALERTA_DIAS.

### 3.4 Análisis (paso 3)

Asistente de la experiencia, sección 7.
- **Precargas, con su origen marcado:** puestos, áreas y actividades («Viene de Axia RH»); aspectos y agentes del diagnóstico del área («Viene de la NOM-030»); hallazgos de recorridos; sugerencias de TIPOS_EPP y de CONSECUENCIAS_RIESGO.
- **Por fila:** tipo de riesgo, regiones (silueta), ¿requiere equipo?, tipo de equipo, uso T/C/R y consecuencia sencilla (AR_CONSECUENCIA; no se imprime en el AR).
- **Con T:** creación en línea de la acción del programa de la NOM-030 (ACC_ORIGEN = «Diagnóstico», con el aspecto «Análisis de EPP»).
- **Áreas:** un riesgo del lugar marca el área como de uso obligatorio y crea las tareas de señalización y existencias.
- **Visita de confirmación** en el teléfono, sin conexión. Sin visita, «Preliminar».
- **Al firmar:**
  - aspectos al diagnóstico de la NOM-030 (DX_ORIGEN «Análisis de EPP») y el diagnóstico pasa a «Por revisar»;
  - tareas de selección y CR;
  - recálculo de NOM017_REQUIERE, NOM017_AREA_USO_OBLIGATORIO y NOM017_CALZADO_PUESTO.

### 3.5 Catálogo (paso 4)
- Carga asistida: el PDF del fabricante o el certificado se sube y el sistema propone los campos. Una persona los confirma (EPP_FICHA_EXTRACCION); sin confirmación no se guardan.
- Un modelo sin certificado vigente (cuando existe NOM de producto en NOM_PRODUCTO_EPP) o sin ficha confirmada (cuando no existe) no se puede asignar.
- Tipos de EPP_NO_COMPARTIBLE: el campo compartible queda fijo en No.
- Vista previa de la ficha de uso.

### 3.6 Selección (paso 5)
- Comparador por tipo de equipo.
- Elementos del 5.3 a), uno por uno: Considerado (fuente) / No aplica (motivo) / Pendiente. Con riesgo químico, SE_C3 es obligatorio.
- Envío a recomendación: a la persona titular de NOM030_RESPONSABLE y a los integrantes vigentes de CSH_INTEGRANTES.
  - Si no hay comisión constituida, solo al responsable, con la constancia «sin comisión constituida».
  - Si quien hizo la selección es el responsable, su recomendación se tiene por incluida.
- Respuestas: «Sin observaciones» / «Recomiendo con cambios» / «No recomiendo». SE_REC_ATENCION es obligatoria si la recomendación no se sigue.
- Firma habilitada cuando todos respondieron o venció NOM017_DIAS_RECOMENDACION.
- Visitantes y emergencias: modelos y existencia mínima sugerida (personal expuesto y plan de emergencias), editable.

### 3.7 Procedimiento (paso 6)
- Parte A con sus bloques condicionales y una ficha por modelo, generados.
- Traducción por lengua: la de las personas con idioma distinto del español (encargo a Axia RH). Propuesta asistida opcional; se publica solo con validación humana (nombre y fecha).
- No se emite si a una ficha le falta un campo obligatorio confirmado.

### 3.8 Hoja de riesgos (paso 7)
- Se genera por persona con AR_EPP_PERSONA no vacío.
- Firma según FIRMA_MODALIDAD. Se puede registrar la lectura asistida.
- **Negativa a firmar:** puesta a disposición en el portal (DOC_PUESTA_DISPOSICION), aviso al correo sin el documento y dos testigos.
- Con capacitación pendiente, imprime la fecha programada (Axia CYA).

### 3.9 Entrega (paso 9)

**Modo kiosco:**
1. Identificación de la persona (QR, número o nombre).
2. El sistema muestra su equipo y su talla anterior.
3. Se captura el motivo y la cantidad.
4. Verificación: talla, compatibilidad y ajuste.
5. Firma.
6. Se genera el RE.

En una reposición se registra además el equipo anterior y su destino. La dotación periódica se ofrece solo para desechables.

**Dentro del alta y del cambio de puesto (Axia RH):** bloque «Equipo de protección» con CR y RE en el mismo paquete de firma.
- Sin análisis firmado, el bloque dice «Todavía no aplica» y abre el pendiente del análisis, **sin detener el alta**.

**Negativa a firmar el RE:** el equipo se entrega igual y la negativa queda con dos testigos.

**Valor de reposición:** se precarga de EPP_VALOR_REPOSICION y es editable. Es obligatorio en entrega y reposición cuando NOM017_PU_REMITE_RIT = Sí.

### 3.10 Señalización, visitantes y emergencias (paso 10)
- Por área de uso obligatorio: fotografía de la señalización (sin rostros).
- Existencias por modelo y destino, con mínimo y alerta.
- Visitantes (opcional): pantalla de acceso sin usuario. Primero muestra el aviso simplificado, con «Continuar con el registro» o «Continuar sin registrarme». Después, el equipo del área y el préstamo y la devolución con firma. Sin registro, el préstamo se anota sin datos personales; el equipo se presta igual.

### 3.11 Contratistas (paso 11)
- **Captura de la Empresa:** contratista, tipo, folio REPSE si aplica, trabajos, áreas, fechas, medidas adicionales y documentos (por omisión: PU con fichas, RIT de seguridad si existe y plan de emergencias si existe).
- **Enlace de un solo uso** al representante del contratista. En él:
  - consulta la comunicación;
  - captura los riesgos de sus trabajos y el equipo que da a su personal;
  - sube la lista de su personal y sus constancias;
  - acusa.

  Todo queda en la bitácora.
- **Antes del inicio,** el supervisor ve el estado del acuse y la lista con constancias. Las constancias se registran, no se validan.

### 3.12 Operación (paso 12)
- **Ronda semanal:**
  - lista del turno con su silueta esperada;
  - resultado por persona y por contratista;
  - cálculo de SV_CAUSA;
  - con «Persona», se ofrece a RH abrir el procedimiento del RIT en Axia RH;
  - con «Empresa», se crea el pendiente de la causa;
  - con «Equipo en mal estado», se abre la reposición inmediata.

  En la pantalla de incumplimiento hay una advertencia fija (LFT 489).
- **Reportes:** desde «Mi equipo», QR del área, jefatura o la revisión antes del turno. Se atienden en NOM017_DIAS_REPORTE.
- **Revalidación del análisis** (12.3) y **revisión anual** (BP).
- **Refuerzos de capacitación:** por vencimiento (24 meses) o por cambio de modelo o de condiciones.

### 3.13 «Mi equipo» (portal de la Persona Trabajadora)
Visor sin descarga. Contiene:
- su silueta;
- su CR;
- sus fichas y cápsulas;
- la revisión antes del turno (si está activa);
- «Mi equipo ya no protege»;
- «Mis entregas»;
- «Mis cursos».

Bandeja mínima: firmar la CR y la recepción.

### 3.14 Inspección hoy (EXP-017)
- Índice por numeral con estado y botón «Resolver» en lo que falta.
- Descarga como PDF único con carátula e índice, o como ZIP.
- Lista de revisión física (5.3, 5.5, 5.10 y 5.11).
- Muestra de entrevistas según NOM017_MUESTREO_ENTREVISTAS.
- Cápsula de repaso a todas las personas expuestas.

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
NOM017_APTA_EXPUESTA: Sí / No (con la causa: CR, entrega o constancia).

### 4.7 Contratista
Por comunicar → Enviada → Acusada → Vencida (fin del periodo) / Por actualizar (cambio de áreas o trabajos).

### 4.8 Filas de la matriz
Estados comunes de la línea: No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida. Solo «Cumple» con evidencia vigente. Colores del semáforo único de la corrida 1; estados propios en «Experiencia en la plataforma», sección 5.

### 4.9 Documentos
Borrador → Pendiente de firma → Firmado → Entregado (acuses) → No vigente.

---

## 5. Validaciones

### 5.1 Análisis
- Todos los puestos y áreas del centro en el documento.
- Filas con AR_REQUIERE = Sí: región, tipo de equipo, uso y consecuencia obligatorios.
- Uso T: acción del programa ligada y vigente.
- Uso C o R: medida existente.
- Firma solo con visita registrada.
- AR_TIPO_RIESGO = Otro exige descripción.

### 5.2 Selección
- Solo modelos del catálogo con documento vigente.
- SE_C1 a SE_C5 sin «Pendiente».
- SE_REC_ATENCION obligatoria si una recomendación no se sigue.
- No compartible para los tipos de EPP_NO_COMPARTIBLE.
- Con suministro de aire: estudio de calidad del aire vigente.

### 5.3 Procedimiento
- Campos obligatorios de cada ficha confirmados.
- NOM017_PU_LAVADO elegido cuando aplica.
- Cada lengua requerida con traducción validada.

### 5.4 Hoja de riesgos
- Solo para personas con AR_EPP_PERSONA no vacío.
- La negativa exige dos testigos distintos de la persona.

### 5.5 Registro del equipo
- RE_VERIF_TALLA y RE_VERIF_COMPATIBLE en Sí para firmar una entrega o reposición.
- Talla obligatoria en entrega y reposición de equipo con tallas.
- Desechables: solo Entrega y Reposición.
- RE_ANTERIOR_MOTIVO obligatorio si no se recibió el equipo anterior.
- **Ningún campo de cargo a la persona.**
- CENTRO_DOMICILIO_COMPLETO con todos sus componentes.
- La negativa exige dos testigos.

### 5.6 Contratistas
- CT_INICIO no anterior a la emisión.
- Folio REPSE obligatorio con «Servicios u obras especializadas».
- El contratista declara al menos una fila de riesgos de sus trabajos, o «sin riesgos que requieran equipo».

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
| NOM-030 | Diagnóstico del área (DX_*, AG_*) para precargar; visita (NOM030_VISITA); responsable (NOM030_RESPONSABLE); bloqueo de los pasos 3 y 5 | Aspectos con DX_ORIGEN «Análisis de EPP»; acciones con uso T; NOM017_CALZADO_PUESTO para BIP_CALZADO; NOM017_CT y NOM017_SV para N030-25 |
| NOM-019 | CSH_INTEGRANTES; hallazgos de recorridos; medidas aceptadas sobre EPP (revalidación) | Tarea «Opinión sobre selección de EPP»; filas PV-017-01 a 10 en CSH_PUNTOS_VERIFICACION |
| NOM-002 (cuando exista) | Plan de emergencias y brigadas | Existencias de emergencia (5.5 b) |
| NOM-018 (cuando exista) | Hojas de datos de seguridad | SE_C3 |
| NOM-026 (cuando exista) | Reglas de señalización | Áreas de uso obligatorio |
| Axia RH | Puestos, áreas, actividades, PUESTO_BIPEDESTACION, personas y centros, FIRMA_MODALIDAD, idioma (encargo), eventos de alta, reingreso, cambio y baja; RIT | Bloque «Equipo de protección» en el alta y el cambio; BIEN_* de EPP_REGISTRO para FD-5; equipo con EPP_REQUIERE_DEVOLUCION para el acta de devolución de la baja |
| Axia CYA | Constancias y fechas programadas | Asignación de cursos por tipo de equipo; refuerzo por vencimiento o cambio de modelo |
| Axia Compliance | Cláusula del contrato con contratistas | — |
| Autodiagnóstico | Respuestas de P06 a P15 y P21 | Preguntas I-017-1 a I-017-4 alineadas |
| Axia Plataforma | Bandeja, firmas, figuras, membrete, portal | Tipos de pendiente (3.2), figuras (10) |

---

## 9. Documentos

### 9.1 Catálogo

| Clave | Documento | Numeral | Firma | DOC_MEMBRETE |
|---|---|---|---|---|
| NOM017-AR | Análisis de riesgos y determinación del EPP | 5.1, 5.2 | Quienes lo realizaron; representante | Empresa |
| NOM017-SE | Selección del EPP | 5.3, 5.4 | Quien la realizó; representante | Empresa |
| NOM017-PU | Procedimiento con fichas por modelo | 5.6; cap. 7 | Representante | Empresa |
| NOM017-CR | Hoja de riesgos y EPP del puesto | 5.7 | Persona Trabajadora | Empresa |
| NOM017-RE | Registro de equipo de protección personal | 5.12; RIT 44 | Persona Trabajadora; responsable de entrega | Empresa |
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
| Supervisor de EPP | Personas de su área con su silueta esperada; contratistas del área | Ronda semanal; supervisión de contratistas |
| Responsable de la NOM-030 e integrantes de la comisión | La propuesta de selección | Responden la recomendación |
| Jefatura | Si una persona de su equipo está «No apta para tareas expuestas», sin el detalle | — |
| Persona Trabajadora | Lo suyo en «Mi equipo» | Firma, reporta, revisa |
| Contratista (externo, sin usuario) | Su CT y los documentos adjuntos | Captura sus riesgos y su personal; acusa |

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
| N017-14 | 5.9 b) | Obligación | Persona expuesta | Antes de iniciar | Constancia |
| N017-15 | 5.9 c), d); RFSST 51 X | Obligación | Igual | 24 meses o por cambio | Registro y constancia de habilidades laborales (DC-3), que es la evidencia aceptable (decisión del usuario, 06/12/2026) |
| N017-16 | 5.10 a); RFSST 51 VIII y XI | Obligación | NOM017_REQUIERE = Sí | Semanal por área (interno) | NOM017-SV |
| N017-17 | 5.10 b) | Obligación | CENTRO_RECIBE_CONTRATISTAS = Sí | Durante los trabajos | NOM017-SV |
| N017-18 | 5.11; RFSST 51 VII | Obligación | Áreas de uso obligatorio | Continua | Fotografías |
| N017-19 | 5.12; RFSST 51 XI | Obligación | NOM017_REQUIERE = Sí | Por evento | NOM017-RE firmados |
| N017-20 | 9.5 | Obligación | Igual | 12 meses mínimo | Tabla de conservación |
| N017-21 | 8.1 a 8.4 | Estratégica | Si el cliente lo decide | 24 meses | Dictamen |
| N017-22 | LFT 132 III; RFSST 7 X | Obligación (LFT) | Igual | Continua | Equipo sin costo; descuento solo por el RIT 46 |
| N017-23 | 6.4; LFT 490 IV | Buena práctica | Igual | Por evento | Reporte y reposición registrados |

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
- medida aceptada de la comisión sobre EPP;
- cambio de tipo de equipo;
- certificado vencido sin reemplazo.

### 12.4 Puntos de verificación para los recorridos (CSH_PUNTOS_VERIFICACION)
PV-017-01 a PV-017-10 de «NOM-017 - Diagnóstico y diseño», 4.5. Entran solo en centros con NOM017_REQUIERE = Sí, y los de áreas, solo en áreas de uso obligatorio.

---

## 13. Diccionario de variables

### 13.1 Reutilizadas
PATRON_RAZON_SOCIAL, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, PUESTO, AREA, ACTIVIDADES_PRINCIPALES, PUESTO_BIPEDESTACION, JORNADA_ID, TRAB_NOMBRE, FIRMA_MODALIDAD, REP_NOMBRE, LUGAR_FIRMA, FECHA_FIRMA, DOC_MEMBRETE, EMPRESA_MEMBRETE, DOC_MEMBRETE_VERSION, DOC_PUESTA_DISPOSICION, BIEN_* (lectura desde el RIT), INC-1.

### 13.2 De otras líneas y módulos
- RESPONSABLES_NOMS, MATRIZ_OBLIGACIONES y MATRIZ_MES_REGULARIZACION (comunes).
- NOM030_RESPONSABLE, NOM030_VISITA, NOM030_DIAG_VERSION, NOM030_DIAG_FECHA, DX_*, AG_*, ACC_*, CENTRO_RECIBE_CONTRATISTAS y BIP_* (NOM-030).
- CSH_INTEGRANTES y CSH_PUNTOS_VERIFICACION (NOM-019).
- BANCO_AUTODIAGNOSTICO y AUTODIAG_RESPUESTAS (autodiagnóstico).

### 13.3 Del módulo

Definición completa (nivel, tipo, validación y qué activa) en el apartado «Impacto en el sistema» de cada documento:

| Grupo | Variables | Definición en |
|---|---|---|
| Cálculos | NOM017_REQUIERE, NOM017_AREA_USO_OBLIGATORIO, AR_EPP_PERSONA, NOM017_APTA_EXPUESTA, NOM017_CALZADO_PUESTO, EPP_TALLA_ULTIMA, SV_CAUSA, NOM017_RUTA_PASO | Sección 1 de esta especificación |
| Configuración | NOM017_RESP_ENTREGA, NOM017_SUPERVISOR, NOM017_REVISION_PRETURNO, NOM017_VISITANTES_REGISTRO, NOM017_PU_IMPRESO_AREAS, NOM017_PLANO_CENTRO, NOM017_PU_LAVADO | Experiencia, 15; modelo PU, 6 |
| Catálogo | EPP_CATALOGO con EPP_FABRICANTE, EPP_MODELO, EPP_PROTECCION, EPP_GRADO, EPP_LIMITACIONES, EPP_NO_PROTEGE, EPP_USO, EPP_VERIFICACION, EPP_REVISION_DURANTE_DESPUES, EPP_VIDA_UTIL, EPP_LIMPIEZA, EPP_DESCONTAMINACION, EPP_MANTENIMIENTO, EPP_MANTENIMIENTO_TEXTO, EPP_ALMACENAMIENTO, EPP_REACCIONES, EPP_DISPOSICION, EPP_INDICACION_EMPRESA, EPP_FICHA_CONFIRMADA_FECHA, EPP_TALLAS, EPP_COMPARTIBLE, EPP_VALOR_REPOSICION, EPP_REQUIERE_DEVOLUCION y certificación; EPP_FICHA_EXTRACCION | Diseño, 8.1; modelos SE, PU y CR-RE |
| Análisis | NOM017_AR_* y AR_* (incluida AR_CONSECUENCIA) | Modelo AR, 5; modelo CR-RE, 9 |
| Selección | NOM017_SE_*, SE_*, SE_REC_* | Modelo SE, 5 |
| Procedimiento | NOM017_PU_*, FICHA_ID, FICHA_PUESTOS_AREAS | Modelo PU, 6 |
| Hoja de riesgos | NOM017_CR_*, CR_* | Modelo CR-RE, 9 |
| Registro | EPP_REGISTRO con RE_*; EPP_AJUSTE_PERSONA (EPP_AJUSTE, EPP_AJUSTE_DESCRIPCION); CENTRO_DOMICILIO_COMPLETO | Modelo CR-RE, 9 |
| Existencias y visitantes | NOM017_EXISTENCIAS, NOM017_VISITANTE | Diseño, 8.1; experiencia, 15 |
| Contratistas | NOM017_CT, CT_*, NOM017_CT_ENLACE, NOM017_CONTRATISTA_PERSONAL | Modelo CT-SV-EXP, 9; experiencia, 15 |
| Supervisión y reportes | NOM017_SV, SV_*, NOM017_REPORTE, NOM017_CHECK_PRETURNO | Modelo CT-SV-EXP, 9; experiencia, 15 |
| Expediente | EXP017_*, EXP_* | Modelo CT-SV-EXP, 9 |
| Plazos y tablas | Sección 6.1 | Esta especificación |
| Catálogos de plataforma | REGIONES_ANATOMICAS, TIPOS_EPP, EPP_NO_COMPARTIBLE, NOM_PRODUCTO_EPP, CONSECUENCIAS_RIESGO, NOM017_AIRE_LIMITES, NOM017_MUESTREO_ENTREVISTAS | Diseño, 8.1; modelos |

### 13.4 Eliminadas o sustituidas (no programar)
- SUGERENCIAS_APENDICE_I: la sustituye TIPOS_EPP.
- «Portal del contratista» como usuario: lo sustituye NOM017_CT_ENLACE.
- Tallas como dato del alta: se capturan en EPP_REGISTRO.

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
  - **sin cambio de texto del RIT**.
- **Axia Plataforma:**
  - códigos de firma (9.3) y firma con trazo en tableta;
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
- **Axia CYA:** curso por tipo de equipo con práctica presencial, constancia de habilidades laborales, refuerzo a 24 meses y por cambio de modelo, y cápsulas por equipo.
- **Axia Compliance:** cláusula del contrato con contratistas (equipo, CT, lista de personal, impedir el ingreso o suspender la actividad).
- **NOM-030:** origen «Análisis de EPP», acción con uso T, lectura de NOM017_CALZADO_PUESTO, evidencia compartida de contratistas (N030-25).
- **NOM-019:** tarea «Opinión sobre selección de EPP»; filas PV-017.
- **NOM-002:** plan de emergencias y brigadas para las existencias.
- **Autodiagnóstico:** banco con P21 e I-017-1 a I-017-4.

---

## 15. Pendientes que no bloquean

1. Estado de la NOM-113-STPS-2009 y la NOM-116-STPS-2009 en PLATIICA antes de cargarlas en NOM_PRODUCTO_EPP. La NOM-115-STPS-2009 está vigente.
2. Numeración definitiva de las contradicciones C-017-1 y C-017-2 (Cerebro; números libres sugeridos: C25 y C26).
3. Firma con trazo en tableta solo en el RE (decidida el 06/12/2026): pendiente de que Axia Plataforma la incorpore; mientras tanto, FES o papel.
4. Cotejo literal de los arts. 9, 15 y 16 de la LFPDPPP (DOF 20/03/2025, última reforma 14/11/2025) para el aviso de visitantes. El aviso sigue la estructura del aviso de candidatos de Axia RH, ya en uso.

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

Las tablas de depuración, las notas de redacción y los escenarios de esos documentos no se programan.

Para el repositorio: el Cerebro copia esos documentos junto con esta especificación, como anexos de textos.

---

## 17. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro de oficinas con P21 = No y P06 a P15 = No | P20 inactiva; la NOM no aparece en el tablero |
| 2 | Centro con P21 = «No sé» | NOM017_REQUIERE = Por determinar; tarjeta en «Por confirmar si te aplican» |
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
| 34 | Empresa en la instalación de un cliente REPSE | La instalación es un centro con su propio análisis; los riesgos del lugar se toman de la información del cliente |
