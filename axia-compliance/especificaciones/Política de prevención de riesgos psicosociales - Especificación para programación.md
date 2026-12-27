# AXIA COMPLIANCE — POLÍTICA DE PREVENCIÓN DE RIESGOS PSICOSOCIALES

**Especificación para programación v1.0** · 27/12/2026 · Hilo «Revisar versión final de riesgos psicosociales», con autorización del Cerebro de Axia Compliance

**Estado.** **Aprobada por el usuario** el 27/12/2026 (tarjeta, «Sí, aprobar y fusionar»; PR 215), con EPO1 a EPO3 (sección 12), la tabla de marcas (sección 9) y los textos de pantalla (10.2). El texto de la política (COMP-PO-035 v2.0) es definitivo desde el 27/12/2026 (PR 214) y **no cambia**.

**Qué cubre:**
- cuándo se genera COMP-PO-035, cómo se firma, se publica y se revisa;
- cómo consta que cada persona la recibió;
- cómo funciona con Axia Compliance y sin Axia NOMs;
- los exámenes y evaluaciones del numeral 3.4 y su constancia de no autorización;
- qué puede cambiar cada cliente y el tablero.

**Qué no cubre:**
- cuestionarios, calificación, informe, programa de intervención, Guía I, canalización y expediente de inspección: especificación de la NOM-035 (Axia NOMs);
- recepción y atención de quejas y denuncias: especificación del canal y del protocolo;
- aptitud para el trabajo y constancias COMP-EA: especificación de exámenes médicos;
- la política NOM035-PO, para clientes sin Axia Compliance: Axia NOMs, 3.12.

**Precedencia.** Accesos, firma, bitácora y conservación: Axia Plataforma. Evaluación y canalización: NOM-035. Quejas: canal. Carátula: `modelos/Carátula de las políticas.md`. Cambios al texto: `Cambios del cliente a las políticas - Regla común.md`. En lo demás manda esta. Si algo choca, el programador no elige: lo reporta a AEXIS (sección 13).

**Fuentes** (verificadas el 27/12/2026; detalle en `cortes/Corte - Revisión final de la política de riesgos psicosociales.md`, VI). NOM-035-STPS-2018, 2, 4.1, 4.9, 5.1 a 5.7, 6.1 a 6.7 y 8.1; LFT, arts. 132, fr. XXXI, y 134; LFPDPPP, arts. 7, 8 y 36. RIT, arts. 4, 59 a 61, 71, 72, 74, 81.1 y 85.

---

## 0. Convenciones

- **Personas activas:** las que tienen relación vigente en la Empresa a la fecha del cálculo.
- **Contacto:** cada persona de NOM035_CONTACTO_CANALIZACION. Es quien da «seguimiento a los acontecimientos traumáticos severos» (COMP-PO-035 9.1, numeral 4).
- **Persona responsable de la evaluación:** NOM035_RESPONSABLE.
- **Días hábiles:** los de la Empresa.
- Las variables NOM035_POLITICA_* se usan igual en COMP-PO-035 y en NOM035-PO: la Empresa tiene una sola política vigente.
- Las marcas y las notas entre corchetes nunca se imprimen. Nada lleva marca AEXIS ni Axia.

## 1. Cuándo se genera

| LINEA_ESTADO de Axia Compliance | LINEA_ESTADO de Axia NOMs | CANAL_DENUNCIAS_PLATAFORMA | Documento |
|---|---|---|---|
| Activa | Activa | Sí | **COMP-PO-035** |
| Activa | No activa | Sí | **COMP-PO-035**, con la confirmación de 2.2 (EPO2) |
| Activa | Activa | No | NOM035-PO |
| Activa | No activa | No | Ninguno. Tarea a Consultoría: activar el canal, que es parte de Axia Compliance |
| No activa | Activa | Sí o No | NOM035-PO |
| No activa | No activa | — | Ninguno |

- **No basta que CANAL_DENUNCIAS tenga un valor:** puede ser un canal ajeno a la plataforma, y COMP-PO-035 describe el de la plataforma.
- **Cambio de contratación.** Si deja de cumplirse la condición, el sistema prepara el borrador del documento que corresponda. La política firmada sigue vigente hasta que se firme la otra. Al contratar Axia Compliance, igual en sentido contrario.
- Nunca hay dos políticas de riesgos psicosociales publicadas a la vez.

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Se genera el borrador, con la carátula común. Con Axia NOMs, desde el paso 2 de la ruta de la NOM-035; sin ella, desde el catálogo de políticas de Axia Compliance | Sistema | Borrador |
| 2 | Revisión de V1 a V4 | Sistema | — |
| 3 | «Revisada». Desde la versión 2, resumen del cambio de hasta 160 caracteres | Administrador de la Empresa | COMPLIANCE_POL_REVISO_*, COMPLIANCE_POL_HISTORIAL |
| 4 | Firma del representante legal. Si el protocolo no está acordado, primero TXT-PO-PROTOCOLO (EPO1) | REP_NOMBRE | NOM035_POLITICA_VERSION y _FECHA (fecha de firma) |
| 5 | Publicación en el portal de todas las personas activas | Sistema | Publicada |
| 6 | Registro de lectura o su equivalente (2.3) | Cada persona; RH | COMPLIANCE_PO_ACUSE |
| 7 | Difusión en cada centro (2.4) | Sistema y RH | NOM035_POLITICA_DIFUSION |

- **Orden recomendado:** primero el protocolo (canal, 2.1) y después esta política, porque el 5.2 dice que el protocolo existe y fue acordado.
- **Altas nuevas:** llega como pendiente de lectura con el paquete de bienvenida.
- **Versión nueva** (NOM035_POLITICA_VERSION + 1). La abre en borrador un cambio de valor en una variable impresa, un cambio del modelo o un cambio del cliente aceptado. Variables impresas: CANAL_DENUNCIAS, DIAS_ACUSE_DENUNCIA, COMPLIANCE_DIAS_RESPUESTA_ENTORNO y PATRON_RAZON_SOCIAL. El representante legal también se imprime, pero cambiarlo no abre versión: aparece en la siguiente.
- **Paso a COMP-PO-035 v2.0.** Para la Empresa con una versión firmada antes, el sistema prepara el borrador y muestra «Texto por actualizar». La anterior sigue vigente hasta que se firme la nueva.

### 2.2 Empresa con Axia Compliance y sin Axia NOMs (EPO2)

La política promete identificar a quienes vivieron acontecimientos traumáticos, evaluar y dar seguimiento. Sin Axia NOMs, la plataforma no hace nada de eso. Antes de generar el borrador se captura, en una sola pantalla:

| Dato | Se guarda en | Obligatorio |
|---|---|---|
| Quién es responsable de la evaluación | NOM035_RESPONSABLE | Sí |
| A quién se avisa y quién da seguimiento a los acontecimientos traumáticos severos (una a tres personas) | NOM035_CONTACTO_CANALIZACION, con las reglas de la NOM-035, 3.1 | Sí |
| A dónde se envía a quien necesita valoración | NOM035_CANALIZACION_DESTINO | Sí |
| ¿Cómo está la evaluación de la NOM-035? «Hecha y vigente» · «En proceso» · «No se ha hecho» | COMPLIANCE_PO_EVALUACION, con fecha; archivo opcional | Sí |

- Muestra TXT-PO-SIN-NOMS. Con «No se ha hecho» no bloquea: CMP-PO-04 queda en rojo.
- Son los mismos campos de la NOM-035: si después se contrata Axia NOMs, no se recapturan.
- El contacto externo acepta el compromiso de confidencialidad de la NOM-035 (sección 11) antes de ver cualquier dato.
- La plataforma no valida ni recibe cuestionarios, resultados ni informes de una evaluación externa.

### 2.3 Cómo consta que cada persona la recibió (COMP-PO-035 10.1)

| Tipo (COMPLIANCE_PO_ACUSE) | Cuándo | Qué se guarda |
|---|---|---|
| Registro de lectura | La persona abre la política en su portal y confirma TXT-PO-LECTURA | Fecha, hora y versión |
| Acuse impreso | Persona sin acceso a la Plataforma. RH imprime la política y la hoja de recibo | Fecha y escaneo de la hoja firmada |
| Constancia ante dos testigos | La persona no confirma ni quiere firmar la hoja de recibo | Fecha, dos testigos y escaneo |

- **No se pide firma de la política.** La pantalla no usa la palabra «firmar» para las personas trabajadoras.
- La constancia se puede levantar después del segundo recordatorio (sección 6) o al entregarla en persona. Usa el bloque común de negativa de Axia RH (RIT, 4.6), con el texto «no confirmó que la recibió».
- No confirmar no es falta y no abre expediente. En pantallas y exportaciones, la constancia nunca aparece como lectura.
- **Desde cuándo obliga:** desde la fecha del primero de los tres, para esa versión y nunca hacia atrás.
- **Versión nueva:** se da a conocer igual, con registro de lectura. Mientras una persona no la confirme, le obliga la última que recibió en lo que no cambió.
- **Cambios que no piden registro nuevo:** solo el Anexo 1 o la razón social (carátula, 3.13 y 4.5). Llegan con aviso y el acuse anterior sigue contando.

### 2.4 Difusión por centro (NOM-035, 5.7 a)

Reglas de la NOM-035, 3.12. Son dos cosas distintas y no se sustituyen:

| | Para qué | Cómo se mide |
|---|---|---|
| Registro de cada persona (2.3) | Que la política le obligue (RIT, art. 4) | CMP-PO-02 |
| Difusión en el centro | Cumplir la norma | NOM035_POLITICA_DIFUSION: al menos un medio por centro |

- Al publicarla en el portal, el sistema registra el medio «Portal con acuse» en cada centro donde al menos una persona ya confirmó la lectura.
- Con Axia NOMs, también cuenta el enlace en «Antes de comenzar». El cartel se imprime desde el PDF.
- Los centros con personal en instalaciones de clientes conservan la advertencia de la NOM-035.

### 2.5 Revisión (COMP-PO-035 10.2)

Tarea a RH y a Consultoría AEXIS, con vencimiento a 15 días hábiles, cuando:
- se cierra una evaluación de la NOM-035 (con Axia NOMs) o, sin ella, se cambia COMPLIANCE_PO_EVALUACION a «Hecha y vigente»;
- hay reforma de la Norma (aviso de cambio normativo);
- se publica una versión nueva de COMP-PR o de COMP-CD, salvo si solo cambia su Anexo de referencias;
- Consultoría AEXIS la abre porque las quejas muestran que hace falta. El motivo no cita folios ni hechos.

Termina en «Sin cambios», con fecha y persona, o en versión nueva (NOM035_POLITICA_REVISION). «Sin cambios» no crea versión.

### 2.6 Exámenes y evaluaciones (COMP-PO-035 3.4; NOM-035, 5.6)

Trata datos sensibles. **RH, la jefatura y la Dirección no intervienen ni reciben avisos con el nombre de la persona.**

| Paso | Qué pasa | Quién |
|---|---|---|
| 1 | Se abre si hay las dos cosas: (a) señales de que la salud de la persona está afectada, y (b) un resultado de la identificación o una queja de violencia laboral que lo indique | Contacto o AEXIS |
| 2 | Si el origen es una queja, la Unidad de Atención habla primero con la persona afectada, por el canal. Solo con su consentimiento pasa su nombre al contacto. No le da el folio ni los hechos | Unidad de Atención |
| 3 | La persona recibe TXT-PO-EXAMEN, con el lugar y la fecha. Es tiempo de trabajo y lo paga la Empresa | Contacto |
| 4 | La persona autoriza por escrito ante el servicio médico o el profesional, que conserva la autorización y el detalle clínico (COMP-EM 3.5). La plataforma no los recibe | Servicio médico o profesional |
| 5 | El contacto registra el resultado del trámite: «Con exposición comprobada» · «Sin exposición comprobada» · «No acudió» · «No autorizó» | Contacto |

- **Dónde se guarda:** en NOM035_VALORACION, que ya existe para este fin (fila N035-06). Sus tres primeros resultados y sus orígenes (Guía I · Violencia laboral · Factores de riesgo) ya existen; se pide a Axia NOMs agregar «No autorizó» (sección 11). Sin Axia NOMs, se usa la misma variable desde la pantalla 3.4.
- **«No autorizó»** genera una constancia con fecha, quién ofreció el examen y la frase «La persona decidió no autorizarlo». Sin motivo, diagnóstico, señales ni origen. No es la segunda hoja de COMP-ES ni una negativa de COMP-EM 10.1: **no crea propuesta de expediente, conducta ni descuento.** La persona puede autorizarlo después.
- **Aptitud.** Si hay dudas de que la persona pueda trabajar con seguridad, el servicio médico inicia el examen específico de COMP-EM. RH recibe solo la constancia COMP-EA de ese examen, sin saber que empezó aquí.
- **Pago.** La solicitud a la Empresa dice «Servicio de salud NOM-035», con el importe y sin nombre.
- **Acontecimientos traumáticos severos (7.3).** Siguen la Guía I y la canalización de la NOM-035. Sin Axia NOMs, el escrito llega al contacto, que registra solo «Canalizado» y la fecha.

### 2.7 Quejas que recibe otra persona (9.2, 9.3, 9.5 y 10.3)

Sin pantalla nueva: «La recibí de otra persona» (usuarios y perfiles, 7.2 (9)) y «Canalizar», de la comisión. Una queja recibida y no registrada se atiende por el RIT, art. 81.1. Quien la detecta en el canal es la Unidad de Atención; nunca se avisa a la persona señalada que hubo una queja.

## 3. Pantallas

| # | Pantalla | Quién | Contenido |
|---|---|---|---|
| 3.1 | «Riesgos psicosociales», en el catálogo de políticas | Consultoría AEXIS y Administrador | Estado, vista previa, V1 a V4, «Pedir un cambio» por numeral, historial, texto por actualizar |
| 3.2 | «Recepción de la política» | RH | Quién confirmó, quién falta, «Entregar impresa» y «Levantar constancia». Solo personas de su empresa |
| 3.3 | Portal de la Persona Trabajadora | Persona | La política vigente, su versión y su fecha de lectura; enlaces a {{CANAL_DENUNCIAS}} y a «Informar un acontecimiento» |
| 3.4 | «Exámenes y seguimiento» (solo sin Axia NOMs) | Contacto y AEXIS | Trámites de 2.6 y canalizaciones, sin campos clínicos ni texto libre |

3.2 no muestra 3.4 ni enlaza a ella.

## 4. Estados

| Registro | Estados |
|---|---|
| COMP-PO-035 | Borrador → Revisada → Firmada por la Empresa → Publicada → Sustituida |
| COMPLIANCE_PO_ACUSE | Pendiente → Registro de lectura · Acuse impreso · Constancia ante dos testigos |
| Examen de 2.6 | Pendiente → Con exposición comprobada · Sin exposición comprobada · No acudió · No autorizó |
| Revisión | Pendiente → Sin cambios · Versión nueva; Vencida en rojo hasta concluirse |

## 5. Validaciones

| # | Regla | Efecto |
|---|---|---|
| V1 | Condición de la sección 1 | Sin ella no se genera COMP-PO-035 |
| V2 | CANAL_DENUNCIAS, DIAS_ACUSE_DENUNCIA, COMPLIANCE_DIAS_RESPUESTA_ENTORNO (entero, 10 a 30), PATRON_RAZON_SOCIAL, REP_NOMBRE y REP_CARACTER con valor | Bloqueo; lleva al campo que falta |
| V3 | Sin Axia NOMs: los cuatro datos de 2.2 | Bloqueo del borrador |
| V4 | COMP-EM Publicada, porque el 3.4 remite a ella | Advertencia: «Publica también la política de exámenes médicos». No bloquea |
| V5 | COMPLIANCE_PROTOCOLO_ACUERDO_FECHA vacía al firmar | TXT-PO-PROTOCOLO y confirmación del representante legal (EPO1). Guarda COMPLIANCE_PO_SIN_PROTOCOLO |
| V6 | No se publica sin firma de la Empresa ni con un cambio de texto «Por aceptar» en el borrador | Bloqueo |
| V7 | Acuse impreso: fecha no futura y archivo. Constancia: fecha no futura, archivo y dos testigos distintos entre sí, de la persona y de su jefatura | No se guarda |
| V8 | Nadie levanta la constancia ni recibe el acuse impreso de sí mismo | Bloqueo |
| V9 | Examen de 2.6: las dos condiciones del paso 1; con origen «Queja», consentimiento de la persona | No se abre |
| V10 | El contacto no registra el examen de sí mismo ni de quien es su jefatura directa. Lo hace otro contacto o AEXIS | Bloqueo |
| V11 | Adjuntos en 2.6: ninguno | El campo no existe |
| V12 | Impedir una propuesta de expediente por: no confirmar la lectura, no autorizar el examen de 3.4, no contestar o no aceptar el aviso de la evaluación, o no denunciar violencia sufrida | Bloqueo, con TXT-PO-NO-SANCION |

## 6. Plazos y avisos

| Evento | Aviso a | Cuándo |
|---|---|---|
| Lectura pendiente | Persona | A los 5 y 10 días naturales; después, cada semana |
| Persona sin confirmar tras el segundo recordatorio | RH | Ese día: «Entrégala en persona o levanta la constancia» |
| Firmada sin protocolo acordado | Administrador y Consultoría AEXIS | De inmediato y cada 15 días naturales, hasta que haya acuerdo |
| Texto por actualizar | Administrador y Consultoría | Al detectarse; después, cada mes |
| Revisión de 2.5 | RH y Consultoría | Al abrirse, 5 días hábiles antes de vencer y al vencer |
| Examen ofrecido sin resultado | Contacto y AEXIS | A los 10 y 20 días hábiles |

Los correos dicen solo que hay algo por ver en la Plataforma. Los avisos de 2.6 nunca nombran a la persona ni dicen «examen», «violencia» o «NOM-035».

## 7. Tablero de cumplimiento

**Categoría:** «Riesgos psicosociales».

| ID | Obligación | Fuente | Cumple con | Regularizable | Referencia |
|---|---|---|---|---|---|
| CMP-PO-01 | Política firmada y publicada | NOM-035, 5.1; RIT, art. 72 [OBL] | Publicada; ámbar con «Texto por actualizar» o firmada sin protocolo acordado | Sí | 1 mes |
| CMP-PO-02 | Recepción por persona | RIT, art. 4 [OBL para exigirla] | 100 % de personas activas con cualquiera de los tres tipos de 2.3; ámbar desde 90 % | Sí | 1 mes |
| CMP-PO-03 | Difusión en cada centro | NOM-035, 5.7 a) [OBL] | Todos los centros con al menos un medio. Con Axia NOMs, lee N035-08, requisito a) | Sí | 1 mes |
| CMP-PO-04 | Evaluación y seguimiento, sin Axia NOMs | NOM-035, 5.2 a 5.5 [OBL] | «Hecha y vigente» y contacto designado; ámbar «En proceso»; rojo «No se ha hecho». Dato declarado por la Empresa, no verificado. Con Axia NOMs, «No aplica»: lo miden sus filas | Sí | 3 meses |
| CMP-PO-05 | Revisiones | COMP-PO-035 10.2 [REC] | Ninguna vencida | No (operativa) | — |

- Conteos, nunca nombres. Los exámenes de 2.6 **no** aparecen en el tablero de la Empresa: en centros pequeños, un «1» identifica a la persona.
- Cuenta para la alerta del transitorio quinto del RIT, porque el art. 72 anuncia esta política.

## 8. Privacidad y accesos

| Quién | Ve | No ve |
|---|---|---|
| Persona Trabajadora | La política, su fecha de lectura y sus propios trámites de 2.6 | Los de otras personas |
| Jefatura | La política | Quién no la ha leído; nada de 2.6 |
| RH | 3.1 y 3.2 | 2.6; que se ofreció o no se autorizó un examen |
| Dirección y Administrador | Documento, tablero | Lo mismo que RH |
| Contacto | 2.6 y 3.4 | Folio, hechos y detalle clínico |
| Comité de Integridad y Disciplina | Nada propio de esta política | 2.6 |
| Consultoría AEXIS | Documento, tablero y, el consultor asignado, 2.6 | Detalle clínico |

- Cada consulta de 2.6 queda en la bitácora (NOM035_BITACORA_ACCESOS). Son datos sensibles del catálogo de Axia Plataforma.
- 2.6 no se exporta a expediente laboral, evaluaciones, ascensos ni bajas. A una autoridad o a un juicio, solo lo indispensable, a petición de AEXIS o del contacto, con motivo y bitácora.
- En una inspección se siguen las reglas de la NOM-035, 3.8: los nombres de las personas con exposición comprobada (5.8 c) se muestran al inspector en consulta y no van en el expediente. De quien no autorizó se da solo el número, salvo que la autoridad pida más.

**Conservación (TABLA_CONSERVACION):**

| Documento | Plazo | Inicio |
|---|---|---|
| COMP-PO-035, sus acuses y su difusión | Mientras esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años después; nunca menos de los 5 que fija la NOM-035, 13.1 | Fecha de sustitución |
| COMPLIANCE_PO_SIN_PROTOCOLO y COMPLIANCE_PO_EVALUACION | Igual que la política | Igual |
| Exámenes de 2.6 y canalizaciones | 5 años, como la NOM-035, 13.1 | Conclusión de la evaluación o, si no la hay, fecha del registro |

## 9. Qué puede cambiar cada cliente (tabla de marcas)

Rige la regla común. COMP-PO-035 está en su segundo grupo (MC-4): **solo opciones y reglas que mejoren la protección.** Por eso no hay numerales «Modificables». «Fijo» admite agregar una regla que dé más a la persona o precise cómo se cumple. El motivo completa la frase «Este punto no se puede cambiar porque…».

| Clave | Contenido | Marca | Motivo en pantalla o variable |
|---|---|---|---|
| PO-1.1, PO-1.2 | Para qué sirve y a quién aplica | Fijo | la norma oficial pide que la política cubra a todo el personal |
| PO-1.3 | Definiciones | Fijo | son las de la norma oficial en lenguaje sencillo |
| PO-2 | Compromisos | Fijo | son los principios que la norma oficial pide declarar. Se pueden agregar otros |
| PO-3.1, PO-3.2 | Identificación, medidas y programa | Fijo | los exige la norma oficial |
| PO-3.3 | Acciones de prevención | Fijo | las pide la norma oficial. Aquí se agregan las propias de la Empresa |
| PO-3.4 | Exámenes y evaluaciones | Fijo | los exige la norma oficial y protege datos de salud |
| PO-4 | Entorno organizacional favorable | Fijo | son las seis acciones que pide la norma oficial. Se pueden agregar otras |
| PO-5.1 a PO-5.3 | Violencia laboral | Fijo | lo exigen la Ley Federal del Trabajo y la norma oficial |
| PO-6.1 | Cómo se presenta una queja | Con opciones | CANAL_DENUNCIAS (Axia RH). Lo demás es fijo |
| PO-6.2-a | Folio y aviso | Con opciones | DIAS_ACUSE_DENUNCIA. Se cambia en el Reglamento, no aquí |
| PO-6.2-b | Casos del protocolo | Fijo | aplica el protocolo acordado con las personas trabajadoras |
| PO-6.2-c | Quejas de entorno | Con opciones | COMPLIANCE_DIAS_RESPUESTA_ENTORNO (10 a 30) |
| PO-6.2-d | Audiencia, protección y medidas | Fijo | las medidas y la audiencia solo se regulan en el Reglamento |
| PO-6.3 | Confidencialidad y no represalias | Fijo | protege a quien denuncia y el derecho a defenderse |
| PO-7 | Acontecimientos traumáticos severos | Fijo | lo exige la norma oficial |
| PO-8 | Participación e información | Fijo | la norma oficial fija qué se informa y protege las respuestas |
| PO-9.1 a PO-9.5 | Responsabilidades | Fijo | reparte las obligaciones de la norma oficial. Se pueden agregar tareas a la Empresa, no a las personas trabajadoras |
| PO-9.6 | Recursos | Fijo | es un compromiso de la Empresa. Se puede ampliar |
| PO-10.1 | Difusión y recepción | Fijo | sin esa constancia la política no se puede exigir |
| PO-10.2, PO-10.3 | Revisión y cumplimiento | Fijo | las faltas solo se regulan en el Reglamento. Se pueden agregar fechas de revisión |
| PO-A1 | Documentos de referencia | Fijo | son las fuentes de la política |

**Peticiones de prueba**

| Petición | Resultado |
|---|---|
| «Responder las quejas de entorno en 15 días» | Opción; sin revisión |
| «Agregar dos días de descanso a quien viva un asalto en el trabajo» | Procede como regla propia: mejora la protección. Aviso a Axia RH para que exista el permiso |
| «Agregar nuestro programa de apoyo psicológico» | Procede, si está contratado y dice cómo se pide |
| «Que RH reciba el resultado de la valoración» | No procede: son datos de salud. Alternativa: el número de trámites, a petición de AEXIS |
| «Sancionar a quien no conteste el cuestionario» | No procede: contradice 8.1. Alternativa: recordatorios y tiempo dentro de la jornada |
| «Quitar las quejas anónimas» | No procede: el Reglamento las admite |
| «Que toda queja falsa se castigue» | No procede como está: solo es falta la que se presenta a sabiendas de que es falsa, y el texto ya lo dice |
| «Quitar los exámenes; no tenemos médico» | No procede: los exige la norma oficial. Alternativa: seguridad social o un profesional externo |

El apartado «Reglas propias de la Empresa» va después del 10 y antes de la firma.

## 10. Documentos y textos

### 10.1 Catálogo

| Código | Documento | Modelo | Firma o acuse | Folio | Carátula |
|---|---|---|---|---|---|
| COMP-PO-035 | Política de prevención de riesgos psicosociales | `modelos/Política de prevención de riesgos psicosociales - versión Compliance.md`, entre las dos primeras líneas `---` y la nota «C. Notas de diseño» | Representante legal; registro de lectura de las personas (2.3) | No; versión | **Sí** |
| — | Hoja de recibo | Texto TXT-PO-RECIBO, con nombre, versión y fecha | Persona trabajadora | No | No |
| — | Constancia de no autorización (2.6) | Texto TXT-PO-CONSTANCIA | Contacto | No | No |

Sin diagrama (DR-1). El Anexo 1 va en página nueva, después de la firma. El texto no lleva condiciones.

### 10.2 Textos del sistema (plantillas cerradas; por aprobar)

| Clave | Texto |
|---|---|
| TXT-PO-LECTURA | «Recibí y leí la política de prevención de riesgos psicosociales, versión {{NOM035_POLITICA_VERSION}}.» Botón: «Confirmar» |
| TXT-PO-PROTOCOLO | «Esta política dice que la Empresa aplica un protocolo acordado con las personas trabajadoras contra la discriminación, la violencia y el acoso, y ese acuerdo todavía no está registrado. Lo mejor es firmarla después del acuerdo. Si la firma ahora, la política dirá algo que aún no es cierto y podría usarse en contra de la Empresa.» Botones: «Esperar al acuerdo» · «Firmar ahora; entiendo el riesgo» |
| TXT-PO-SIN-NOMS | «La plataforma no hace la evaluación de riesgos psicosociales con su contratación actual. La Empresa debe hacerla por su cuenta con la norma oficial NOM-035. Díganos quién se encarga y cómo va. No revisamos esa evaluación.» |
| TXT-PO-RECORDATORIO | «Tienes pendiente leer la política de prevención de riesgos psicosociales. Te toma unos minutos y puedes hacerlo en tu jornada.» |
| TXT-PO-RECIBO | «Recibí de {{PATRON_RAZON_SOCIAL}} la política de prevención de riesgos psicosociales, versión {{NOM035_POLITICA_VERSION}}, impresa. Fecha, nombre y firma.» |
| TXT-PO-EXAMEN | «Queremos cuidar tu salud. Puedes acudir a un examen o evaluación sin costo y en tu jornada: {{lugar}}, {{fecha}}. Tú decides si lo autorizas. Si no, no habrá ninguna consecuencia en tu trabajo. Tu jefatura y Recursos Humanos no verán este mensaje.» |
| TXT-PO-CONSTANCIA | «El {{fecha}} se ofreció a {{TRAB_NOMBRE}} un examen o evaluación a cargo de la Empresa. La persona decidió no autorizarlo. Puede hacerlo después. Esta constancia no tiene efectos disciplinarios.» |
| TXT-PO-NO-SANCION | «Esto no es una falta. No se puede abrir un expediente por no confirmar la lectura, no autorizar un examen, no contestar la evaluación o no denunciar un acto de violencia sufrido.» |

## 11. Integraciones y encargos (registrados el 27/12/2026)

**Atendidos el 27/12/2026** (Nota de Cerebro): diccionario v1.39, 13.21, y usuarios v1.23, 7 y 11 (PL-60); NOM-035 v1.5, 3.8 bis, 3.12 y 3.13; RIT v3.1, 5.1, y paquete, cambio 48 (RH-54). La condición de la NOM-035, 3.12, ya es la de la sección 1.

- **Axia Plataforma (PL-60; completa PL-58):** variables nuevas; pantallas 3.1 a 3.4; tres tipos de acuse; V1 a V12; avisos sin nombre; conservación; tabla de marcas; el perfil «Contacto de canalización» disponible también sin Axia NOMs.
- **Axia NOMs:** condición de la sección 1 en su 3.12, que hoy dice «CANAL_DENUNCIAS no vacío»; agregar «No autorizó» a NOM035_VALORACION y su constancia como evidencia de N035-06; permitir que NOM035_RESPONSABLE, NOM035_CONTACTO_CANALIZACION, NOM035_CANALIZACION_DESTINO, NOM035_VALORACION y NOM035_POLITICA_* se usen sin Axia NOMs.
- **Axia RH (RH-54; completa RH-53):** COMPLIANCE_PO_ACUSE_VIGENTE como regla de «acuse vigente»; V12 al elegir una conducta; renglón del Anexo 3 del paquete de contratación con la política Publicada, tenga o no Axia NOMs.
- **Axia CYA:** ninguno. El curso para directivos, gerentes y supervisores (9.3, numeral 4) es el de la NOM-035.
- **Canal y protocolo, exámenes médicos:** sin cambio de texto. La Unidad de Atención agrega el paso 2 de 2.6 a su lista de tareas.

## 12. Puntos decididos por el usuario (27/12/2026)

Se aprobó la opción (a) en los tres.

| # | Punto | Opciones | Decisión y motivo |
|---|---|---|---|
| **EPO1** | **Firmar la política antes de que el protocolo esté acordado** | (a) Avisar y dejar firmar, con la confirmación del representante legal; (b) no dejar firmar hasta que haya acuerdo | **(a).** No tener la política es un incumplimiento seguro de la NOM-035, 5.1, y el acuerdo puede tardar. El riesgo de firmar antes es que la política diga algo que aún no es cierto; el aviso lo explica y el tablero lo recuerda hasta que haya acuerdo |
| **EPO2** | **Empresa con Axia Compliance y sin Axia NOMs** | (a) Generar la política después de que la Empresa diga quién hace la evaluación y cómo va; (b) no generarla y dejar esa obligación fuera | **(a).** El Reglamento anuncia esta política y la norma obliga a toda empresa. Sin la confirmación, prometería evaluaciones que nadie hace |
| **EPO3** | **Quién sabe que una persona no autorizó un examen de 3.4** | (a) Solo el contacto de canalización y AEXIS; (b) también RH | **(a).** Ese dato revela que la persona pudo sufrir violencia o tener un problema de salud. RH no lo necesita: no hay sanción posible y, si hay dudas de aptitud, recibe la constancia médica por su propia vía |

## 13. Choques con lo ya especificado

| # | Choque | Cómo se resuelve |
|---|---|---|
| X1 | NOM-035, 3.12 y 10: COMP-PO-035 «sustituye 6.1, 6.2 y 9.2.3» con CANAL_DENUNCIAS no vacío | Rige la sección 1. Avisado a Axia NOMs el 27/12/2026; se completa con el encargo de la sección 11 |
| X2 | COMP-EM 10.1: negarse a un examen obligatorio es una falta. COMP-PO-035 3.4: no autorizarlo no se sanciona | No chocan si el sistema distingue el origen: 2.6 no usa la pantalla de negativas de COMP-EM. V12 lo asegura |
| X3 | NOM-035, 3.12: la difusión se acredita con un solo medio por centro; COMP-PO-035 pide registro por persona | Se miden por separado (2.4) |
| X4 | Paquete de contratación, Anexo 3: el renglón depende de NOM035_POLITICA_PUBLICADA, que exige Axia NOMs | RH-53 d) y RH-54 |
| X5 | COMP-EM 2.2: el examen específico lo ordena RH | En 2.6 no interviene RH. Solo si hay dudas de aptitud el servicio médico pide el de COMP-EM, sin decir el origen |

## 14. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Axia Compliance y Axia NOMs activas, canal de la plataforma | COMP-PO-035; nunca NOM035-PO |
| 2 | Las dos activas, canal ajeno a la plataforma | NOM035-PO, aunque CANAL_DENUNCIAS tenga valor |
| 3 | Solo Axia Compliance, sin los datos de 2.2 | No hay borrador (V3) |
| 4 | Solo Axia Compliance, evaluación «No se ha hecho» | Se genera; CMP-PO-04 en rojo |
| 5 | La Empresa del caso 4 contrata Axia NOMs | No recaptura; CMP-PO-04 «No aplica»; la política no cambia |
| 6 | La Empresa deja Axia Compliance | Borrador de NOM035-PO; la firmada sigue vigente hasta la nueva firma |
| 7 | Firma sin acuerdo del protocolo, «Esperar al acuerdo» | No se firma; queda «Revisada» |
| 8 | La misma, «Firmar ahora» | Se firma; queda la confirmación; CMP-PO-01 en ámbar; aviso cada 15 días |
| 9 | Se registra el acuerdo del protocolo | CMP-PO-01 en verde; cesan los avisos; sin versión nueva |
| 10 | Persona confirma en el portal | Registro de lectura; obliga desde ese momento |
| 11 | Persona sin acceso a la Plataforma | Hoja de recibo firmada y escaneada; cuenta para CMP-PO-02 |
| 12 | Persona que no confirma tras dos recordatorios | Aviso a RH; constancia con dos testigos; sin expediente |
| 13 | Constancia con la jefatura como testigo | No se guarda (V7) |
| 14 | Hechos del día 1; constancia del día 5 | La conducta 21 no procede por esta política para el día 1 |
| 15 | Violencia cometida por quien no ha leído la política | Procede el protocolo: su fuente es el Reglamento, no esta política |
| 16 | Cambia COMPLIANCE_DIAS_RESPUESTA_ENTORNO de 20 a 15 | Borrador de versión nueva; registro de lectura al publicarse; los folios abiertos conservan su plazo |
| 17 | Solo cambia el Anexo 1 | Versión nueva con aviso; CMP-PO-02 no baja |
| 18 | Alta nueva | Pendiente de lectura en el paquete de bienvenida |
| 19 | Cierra una evaluación de la NOM-035 | Tarea de revisión; «Sin cambios» no crea versión |
| 20 | Se publica COMP-PR con otro texto | Tarea de revisión |
| 21 | Resultado con exposición y señales de afectación | Se puede ofrecer el examen; RH no recibe aviso |
| 22 | Señales sin resultado ni queja | No se abre (V9). Se le recuerda a la persona su institución de seguridad social |
| 23 | Queja de violencia; la persona no acepta que se dé su nombre | No llega al contacto; la Unidad de Atención le explica cómo pedirlo |
| 24 | Queja anónima | TXT-PO-EXAMEN por el folio, sin fecha ni lugar: la persona elige si se identifica |
| 25 | La persona no autoriza | Constancia sin motivo; sin propuesta de expediente; RH no la ve |
| 26 | RH intenta abrir un expediente por ese motivo | Bloqueo, TXT-PO-NO-SANCION |
| 27 | Quien necesita el examen es el contacto | Lo registra otro contacto o AEXIS (V10) |
| 28 | Dudas de aptitud de quien opera maquinaria | Examen específico de COMP-EM; RH recibe solo COMP-EA |
| 29 | Centro de 12 personas | La política es la misma; Axia NOMs aplica solo la Guía I |
| 30 | Empresa de menos de 15 personas | El 6.2 no menciona subcomité; resuelven dos personas especialistas (COMP-PR 6 ter.5) |
| 31 | Petición: «quitar las quejas anónimas» | «No procede», con motivo |
| 32 | Inspección pide evidencia del 5.6 | Registro del 5.8 c) en consulta y número de personas que no autorizaron, sin nombre |
| 33 | Vista impresa | Sin marcas, sin PLANTILLA_NUM, sin AEXIS ni Axia; cuerpo justificado; Anexo 1 en página nueva |

---

## Impacto en el sistema

**Nuevas** (se piden en PL-60; mientras no se registren, se programan con estos nombres):

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| COMPLIANCE_PO_ACUSE | Evento, por persona y versión | Tipo (Registro de lectura · Acuse impreso · Constancia ante dos testigos), fecha y hora; archivo y testigos según V7 | 2.3; CMP-PO-02 |
| COMPLIANCE_PO_ACUSE_VIGENTE | Calculada, por persona y fecha | Sí/No, con la versión que le obliga | RIT, conducta 21; registro de políticas de Axia RH |
| COMPLIANCE_PO_SIN_PROTOCOLO | Evento, por versión | Persona, fecha y hora de la confirmación | V5; CMP-PO-01; avisos |
| COMPLIANCE_PO_EVALUACION | Configuración propia, solo sin Axia NOMs | Hecha y vigente · En proceso · No se ha hecho; fecha; archivo opcional | 2.2; CMP-PO-04; revisión |

**Cambian:** NOM035_VALORACION agrega «No autorizó» (Axia NOMs). NOM035_RESPONSABLE, NOM035_CONTACTO_CANALIZACION, NOM035_CANALIZACION_DESTINO, NOM035_VALORACION, NOM035_BITACORA_ACCESOS y NOM035_POLITICA_* se usan también sin Axia NOMs.

**Reutiliza sin cambio:** PATRON_RAZON_SOCIAL, REP_NOMBRE, REP_CARACTER, FIRMA_SELLO_EMPRESA, LUGAR_FIRMA, FECHA_FIRMA, TRAB_NOMBRE, CANAL_DENUNCIAS, CANAL_DENUNCIAS_PLATAFORMA, DIAS_ACUSE_DENUNCIA, COMPLIANCE_DIAS_RESPUESTA_ENTORNO, COMPLIANCE_PROTOCOLO_ACUERDO_FECHA, LINEA_ESTADO, ANIOS_CONSERVACION_DISCIPLINARIOS, COMPLIANCE_POL_* y COMPLIANCE_CAMBIO_*.

**Elimina:** la lectura de PLANTILLA_NUM en este documento.
