# AXIA REPSE — F5. Expediente de materialidad

Especificación para programación · versión 1.4 · 21/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final.**

**Fuentes:** corte F5 (`axia-repse/cortes/Corte - F5 Materialidad.md`, VI, con las notas de Cerebro del 19 y 20/12/2026); registro, D2, D5, F5-1 a F5-5, F5-R (R1 a R11), F6-3 (factor 6 ampliado), F3-5 y F3-R (R3, R6); reglas de pantallas v1.6 (fecha de generación). **Lee primero** `00-base-comun-axia-repse.md`, `F2-contratos.md` y `F4-obligaciones-periodicas.md`.

**Nota de Cerebro (21/12/2026, C-7), versión 1.3:** las personas asignadas se leen de ASIGNACION_CONTRATOS (Axia RH; F4, 7).

**Nota de Cerebro (21/12/2026, C-12), versión 1.4:** en la versión para el Cliente, los nombres del personal dependen de su autorización (sección 8).

**Alcance:** un expediente por contrato y mes calendario, **para las dos posiciones**: en Prestadora prueba que la Empresa prestó el servicio (nivel c) y sostiene sus CFDI; en Contratante prueba que la Empresa recibió el servicio que deduce. Niveles Base y Reforzado, evidencia, confirmación de la contraparte, congruencia, cierre del mes y versión para el Cliente. **La plataforma registra lo que ocurrió; nunca genera ni fecha evidencia hacia atrás.**

---

## 1. Pantalla «Materialidad»

- Tablero con una fila por contrato (filtro por posición y por contraparte) y doce columnas de meses; cada celda es un semáforo.
- Arriba, lo que hay que hacer: «Sube la evidencia de {{mes}} de {{n}} contratos.» · «Explica el CFDI de {{mes}} sin personal asignado.» · «Confirma el envío de {{n}} solicitudes de confirmación.» · «Cierra {{mes}} de {{n}} contratos.»
- Al abrir una celda: lo que el sistema ya tiene (en gris, sin captura) y lo que falta, con botón de carga o de generar modelo.
- **Vista por Cliente** (D2): agrega los contratos del Cliente. **Ficha por persona y contrato** (R6, vista sin dato nuevo): periodos asignados, actividad, oficio de asignación (Axia RH), credencial (P11), capacitación relacionada (Axia CYA), CFDI de nómina por mes.

---

## 2. Expediente (REPSE_EXPEDIENTES)

- **Nace** uno por contrato y mes, para todo contrato en estado Vigente, Con faltante de contenido mínimo o Suspendido por registro en algún día del mes.
- **Cada CFDI** (de ingreso en Prestadora; recibido en Contratante) se liga a los meses de su periodo de servicio (F5-1). Si la facturación no es mensual, el mes queda cubierto por el CFDI de su periodo.

### 2.1 Contenido por nivel, posición Prestadora

| Elemento | Base | Reforzado | Fuente |
|---|---|---|---|
| **Del contrato (una vez)** | | | |
| Contrato vigente, convenios, verificación del Cliente | ✔ | ✔ | F2 (automático) |
| Factores de riesgo (1) y (3) | ✔ | ✔ | Captura única al dar de alta el contrato |
| Origen del servicio (requerimiento, propuesta o cotización aceptada) | Opcional | ✔ | REPSE_CONTRATO_ORIGEN |
| **De cada mes** | | | |
| Personas asignadas con actividad registrada | ✔ | ✔ | ASIGNACION_CONTRATOS (Axia RH; F4, 7) |
| CFDI de nómina de esas personas | ✔ | ✔ | Carga mensual (F4) |
| CFDI de ingreso que cubre el mes | ✔ | ✔ | REPSE_CFDI_INGRESOS (F4) |
| Cobro | ✔ | ✔, con número de operación o comprobante de transferencia | F4-3; en Reforzado, del complemento si F-4 lo permite, o carga |
| Paquete fiscal enviado (si hubo cobro) | ✔ | ✔ | REPSE_PAQUETES (F4) |
| Evidencia de ejecución conforme a REPSE_CONTRATO_EVIDENCIA | Al menos una | Cada tipo pactado y al menos una de origen Cliente o Tercero | Carga o modelo (sección 4) |
| Confirmación del Cliente | Expresa o tácita | Expresa | Sección 5 |
| Congruencia sin rojos abiertos | ✔ | ✔ | Sección 6 |

### 2.2 Contenido por nivel, posición Contratante (F3-R, R3)

| Elemento | Base | Reforzado | Fuente |
|---|---|---|---|
| Contrato vigente, verificación del Proveedor y de la Empresa | ✔ | ✔ | F2 y F3 |
| CFDI recibido que cubre el mes y su pago | ✔ | ✔ | REPSE_CFDI_RECIBIDOS (F3) |
| Documentación del pago (F3-4) | ✔ | ✔ | REPSE_DOC_PROVEEDOR (F3) |
| Recepción del servicio por el área usuaria | Expresa o tácita (CONFIRMACION_TACITA) | Expresa, con un entregable | REPSE_CONFIRMACIONES, origen «Área usuaria» |
| Evidencia del servicio (entregables, órdenes, actas) | Al menos una | Al menos una de origen Proveedor | Carga |
| Lista del personal del Proveedor en los centros de la Empresa | — | ✔ mensual | Carga o NOM017_CONTRATISTA_PERSONAL (Axia NOMs) |
| Revisión trimestral de instrucciones (el personal recibe instrucciones solo del Proveedor) | — | ✔ cada tres meses | Pregunta al área usuaria: No · A veces · Sí. «A veces» o «Sí»: rojo y REPSE-PG-07 |

En posición Contratante, el origen «Tercero» de la evidencia se lee como «Proveedor».

### 2.3 Nivel (REPSE_CONTRATO_NIVEL)

**Base** para todos. **Reforzado** si se cumple alguno:

| Causa | Posición | Cómo se determina |
|---|---|---|
| Participación: el contrato representa al menos REPSE_UMBRAL_REFORZADO % de la facturación de los doce meses anteriores | Prestadora | S, solo con REPSE_CFDI_INGRESOS |
| Factor 1: Cliente o Proveedor del mismo grupo, o con socios o administradores comunes | Ambas | Captura única (Sí/No, sin valor por omisión) |
| Factor 2: el servicio se presta solo desde centros de la Empresa | Prestadora | S: REPSE_CONTRATO_LUGARES sin instalaciones del Cliente |
| Factor 3: el resultado no queda en un bien o instalación del Cliente (informes, análisis, gestión) | Prestadora | Captura única (Sí/No) |
| Factor 4: tercero que ejecuta el mismo servicio | Prestadora | S: REPSE_CONTRATO_TERCERO = Sí, mismo servicio |
| Factor 5: CFDI emitido antes del periodo de servicio o cobro anticipado | Prestadora | S: fechas del CFDI y del periodo |
| Factor 6: requerimiento, visita o inspección de cualquier autoridad (SAT, STPS, IMSS, INFONAVIT) sobre la contraparte o el contrato | Ambas | S: REPSE_NOTIFICACIONES y REPSE_DILIGENCIAS ligadas |
| Personal del Proveedor en un centro de la Empresa de forma continua | Contratante | S: lugares del contrato en centros de la Empresa |
| Análisis de F3-2 con coincidencia con el objeto de la Empresa | Contratante | S: REPSE_CONTRATO_VERIFICACION |
| Documentación vencida o visto bueno por excepción en los últimos EXCEPCION_FACTOR_MESES meses | Contratante | S: REPSE_DOC_PROVEEDOR, REPSE_PAGO_VISTO_BUENO |
| Requerimiento, visita o reclamación relacionada | Contratante | S: REPSE_NOTIFICACIONES, REPSE_PROVEEDOR_RECLAMACIONES |
| La contraparte es Cliente y Proveedor a la vez (mismo RFC) | Ambas | S (base común, 1.3) |
| Estado del riesgo del Proveedor en rojo | Contratante | S (F3-7) |

- **Se recalcula cada mes**; un contrato que entra a Reforzado lo hace desde el mes en curso, sin exigir hacia atrás lo que no se pidió en su momento.
- **La Empresa puede subir** un contrato a Reforzado (con nota en bitácora), **nunca bajarlo**. Un Reforzado por causa calculada baja a Base el mes siguiente a que la causa desaparezca, salvo que la Empresa lo haya subido manualmente.

---

## 3. Evidencia (REPSE_EVIDENCIAS)

| Campo | Tipo | Validación |
|---|---|---|
| Contrato | Selección | Obligatorio |
| Meses que cubre | Uno o varios | Obligatorio |
| Tipo | Orden de servicio · Reporte del periodo · Acta de entrega-recepción · Entregable · Registro de acceso o asistencia de la contraparte · Comunicación de la contraparte · Otro (texto) | Obligatorio |
| Origen | Empresa · Cliente · Tercero (en Contratante: Empresa · Proveedor · Tercero) | Obligatorio |
| Fecha del hecho | Fecha (la del documento) | Obligatoria; no posterior a la fecha de carga |
| Personas relacionadas | Solo personas asignadas al contrato | Opcional |
| Archivo | Archivo | Obligatorio |
| Fecha y usuario de carga, huella | B | — |
| Marca «cargado después del cierre» | S | Si el mes ya estaba cerrado al cargarse |
| Sustituye a | Evidencia anterior | Opcional |

- **No se edita ni se borra.** Una corrección es una evidencia nueva que sustituye a la anterior; ambas quedan.
- **Carga tardía** permitida con la marca visible en pantalla y en toda exportación.
- **Sin biometría, geolocalización ni fotografías de personas** (R9). El campo de archivo rechaza imágenes con la leyenda «No cargues fotografías de personas»; el usuario confirma que la imagen no las contiene para cargarla.

---

## 4. Modelos de evidencia (F5-4, posición Prestadora)

Orden de servicio, reporte del periodo y acta de entrega-recepción, sin marca AEXIS ni AXIA, con los datos del contrato, el mes y las personas asignadas precargados. **La fecha del documento es la de su generación y no se edita** (reglas de pantallas 1.11: se imprimen la fecha de generación y, aparte, la del hecho). La firma del Cliente, por enlace o autógrafa cargada, completa la evidencia con origen Cliente. La Empresa puede cargar sus propios formatos.

> **EV-1 Orden de servicio** n.º {{folio}}, generada el {{fecha de generación}}. Contrato {{REPSE_CONTRATO_NUMERO}}. Solicita: {{REPSE_CONTRATO_CONTACTO}}, por {{CLIENTE_RAZON_SOCIAL}}. Dirigida a: {{REPSE_CONTRATO_COORDINADOR}}, coordinador de {{PATRON_RAZON_SOCIAL}}. Servicio solicitado: [descripción] · Actividad registrada: [del Anexo B] · Lugar: [del Anexo B] · Fecha requerida: [fecha]. Firma de quien solicita.
>
> **EV-2 Reporte de servicios** de {{mes}}, generado el {{fecha de generación}}. Contrato {{REPSE_CONTRATO_NUMERO}}. Servicios prestados: [descripción por actividad y lugar] · Personas que participaron: [nombre y actividad, de la asignación] · Entregables: [lista] · Observaciones. Firma del coordinador. Recibido por el Cliente: firma o confirmación por enlace.
>
> **EV-3 Acta de entrega-recepción**, generada el {{fecha de generación}}. Contrato {{REPSE_CONTRATO_NUMERO}}. Lo que se entrega: [descripción] · Periodo o fecha del hecho: [fecha] · Conformidad del Cliente: Sí · Con observaciones [texto]. Firmas de ambas partes.

**[DEPENDE PLATAFORMA: firma con varios firmantes]** EV-3 lleva dos firmas: mientras tanto, en papel con escaneo. Para el Cliente, la vía ligera es la confirmación por enlace (sección 5), que es evidencia y no firma.

---

## 5. Confirmación de la contraparte (REPSE_CONFIRMACIONES, F5-3)

### 5.1 Posición Prestadora (Cliente)

- **Solicitud:** en los días CONFIRMACION_SOLICITUD del mes siguiente, la plataforma prepara una solicitud por contrato al REPSE_CONTRATO_CONTACTO, con el reporte o acta del mes; el responsable las confirma en lote. Nunca envío automático.
- **El Cliente responde por enlace** (confirma o no, con comentario) o por correo; la respuesta por correo la carga el responsable como evidencia de origen Cliente.
- **Estados:** Solicitada → Confirmada expresamente · Aceptada tácitamente (CONFIRMACION_TACITA días hábiles sin respuesta, cláusula 10.4 de CS-1) · Con observaciones (hasta que el responsable registre la solución) · Rebotada.
- **Base:** la tácita basta. **Reforzado:** la tácita deja el mes en amarillo; se requiere la expresa.

Texto de la solicitud (sin marca):

> Asunto: Confirmación de los servicios de {{mes}} — contrato {{REPSE_CONTRATO_NUMERO}}
>
> {{REPSE_CONTRATO_CONTACTO}}:
>
> Conforme a la cláusula de informe mensual de nuestro contrato {{REPSE_CONTRATO_NUMERO}}, le enviamos el reporte de los servicios prestados en {{mes}}. Le pedimos confirmar su conformidad o hacernos sus observaciones en el enlace siguiente: {{enlace}}. Si no recibimos respuesta dentro de los diez días hábiles siguientes, los servicios se tendrán por aceptados en los términos del contrato.
>
> {{PATRON_RAZON_SOCIAL}}

### 5.2 Posición Contratante (área usuaria)

Tarea interna a REPSE_CONTRATO_AREA_USUARIA en los días CONFIRMACION_SOLICITUD del mes siguiente: «¿Recibiste el servicio de {{REPSE_PROVEEDOR_RAZON_SOCIAL}} en {{mes}}?» Sí · Con observaciones (texto). En Base, tácita a CONFIRMACION_TACITA días hábiles contados desde el último día del mes (cláusula 10.4 de CC-1 o A9 del Anexo del contratante); en Reforzado, expresa con un entregable cargado. Origen «Área usuaria». Su resultado es requisito del visto bueno de pago (F3-3).

---

## 6. Congruencia (REPSE_CONGRUENCIA)

| Cruce | Posición | Momento | Regla | Semáforo |
|---|---|---|---|---|
| Personas asignadas frente al Anexo B | Prestadora | Continuo | REPSE_MARGEN_PERSONAS (F2-7) | Lo da F2; F5 lo muestra |
| Personas asignadas frente a CFDI de nómina | Prestadora | Cierre del mes | Toda persona asignada tiene nómina; toda persona con REPSE_APLICA = Sí y nómina tiene asignación | Amarillo por persona |
| CFDI de ingreso frente a personas asignadas | Prestadora | Al cargar el CFDI | Mes cubierto por un CFDI con cero personas asignadas | **Rojo inmediato**, tarea «Explica el CFDI sin personal asignado» (R4) |
| Personas asignadas frente a CFDI de ingreso | Prestadora | Cierre del mes | SIN_FACTURAR_MESES meses seguidos con personas y sin CFDI | Amarillo «¿Servicio sin facturar?» |
| Personas por contrato frente a ICSOE y SISUB | Prestadora | Al preparar el informe (F4) | Cada persona asignada en el periodo está en el informe de su contrato | Amarillo antes de presentar |
| Total REPSE frente a la cédula del SUA | Prestadora | Si se cargó la cédula | Personas con REPSE_APLICA = Sí y asignación ≤ personas en la cédula | Amarillo |
| Facturación frente a costo de nómina asignado | Prestadora, solo Reforzado | Cierre del mes | Facturación menor que el costo durante PERDIDA_MESES meses. Con personas en varios contratos, el costo se reparte por días (F4, 7.4) | Amarillo informativo |
| Personas de los XML de nómina del Proveedor frente a su lista y al número aproximado | Contratante | Al cargar la documentación (F3-4) | Coinciden personas y periodo | Amarillo por renglón |

Ningún cruce bloquea (D5). La explicación de un rojo (texto y, si aplica, evidencia) lo cierra; queda en bitácora.

---

## 7. Semáforo, cierre y tareas

- **Por contrato y mes:** gris durante el mes; amarillo desde el día 1 del mes siguiente mientras falte algo del nivel; **verde** al completar el nivel y cerrar; **rojo** desde el día siguiente a CIERRE_MES sin cierre, al cerrar con faltantes (rojo permanente) o de inmediato por la regla del CFDI sin personas.
- **Cierre (R8):** el responsable cierra el mes al completarlo o a más tardar en CIERRE_MES. Cerrar con faltantes exige nota en bitácora y deja el rojo permanente.
- **Tarea mensual única «Evidencia del mes»** (REPSE-EVID-aaaa-mm): se abre el día 1 del mes siguiente; vence en CIERRE_MES; lista de contratos y lo que falta en cada uno; destinatarios: REPSE_CONTRATO_RESPONSABLE de cada contrato (por omisión, REPSE_RESPONSABLE).
- **Plan anual:** cada mes en rojo entra como regularizable con referencia «Plazo interno».
- **Calendario:** «Evidencia del mes» y «Confirmación del Cliente» (fecha de la aceptación tácita).

---

## 8. Versión para el Cliente (F5-5, posición Prestadora)

- **Cuándo:** a petición, por ejemplo cuando el SAT revisa al Cliente.
- **Contenido:** por contrato y meses elegidos: contrato y convenios, CFDI de ingreso, cobros, evidencias y confirmaciones, con nombres y actividad del personal asignado. **Sin nómina, NSS, CURP ni salario.**
- **Nombres del personal (C-12):** solo de quien tiene AVISO_CLIENTES_CONSENT = Sí (F4, 4.5), con la frase «La relación incluye a las personas que autorizaron su entrega». Si el Cliente informó una inspección o un requerimiento, que se registra como en F6, 6, van todas las personas asignadas. Las evidencias que el Cliente ya firmó o recibió van como están; en las demás, si nombran a alguien sin autorización, el sistema lo avisa y el responsable decide si las quita.
- **Envío:** solo con la confirmación del responsable, por correo con enlace de descarga y acuse, con las condiciones del aviso de privacidad (base común, 7). La emisión queda en REPSE_EMISIONES (F6) con destino Cliente.
- Las evidencias con marca «cargado después del cierre» llevan la marca también aquí.

---

## 9. Datos personales y accesos

- Personas relacionadas a una evidencia: solo las asignadas al contrato.
- CFDI de nómina dentro del expediente: solo los perfiles con acceso a nómina (base común, 9). Los demás ven «CFDI de nómina: {{n}} de {{m}} personas» sin abrir los archivos.

---

## 10. Variables

### 10.1 Reutilizadas

REPSE_CONTRATOS y sus campos (F2) · REPSE_CFDI_INGRESOS, REPSE_PAQUETES, REPSE_CARGAS (F4) · REPSE_CFDI_RECIBIDOS, REPSE_DOC_PROVEEDOR, REPSE_PAGO_VISTO_BUENO, REPSE_PROVEEDOR_RECLAMACIONES, REPSE_PROVEEDOR_RIESGO (F3) · REPSE_NOTIFICACIONES, REPSE_DILIGENCIAS (base común, F6) · REPSE_APLICA, ASIGNACION_CONTRATOS y ASIGNACION_ACTIVIDAD (Axia RH) · NOM017_CONTRATISTA_PERSONAL (Axia NOMs).

### 10.2 De F5

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_EXPEDIENTES | V (contrato y mes) | Contrato, mes, nivel aplicado, elementos con su estado, semáforo, cierre (quién, cuándo, nota, asignación leída: F4, 7.5) | Uno por contrato y mes (sección 2); cierre con faltantes exige nota | Tablero, tarea mensual, plan anual, F6 |
| REPSE_EVIDENCIAS | V | Sección 3 | Fecha del hecho ≤ carga; personas solo asignadas; no se edita ni se borra | Expediente; versión para el Cliente; F6 |
| REPSE_CONFIRMACIONES | V (contrato y mes) | Solicitud (fecha, acuse), origen (Cliente · Área usuaria), estado, respuesta, solución de observaciones | «Aceptada tácitamente» solo tras CONFIRMACION_TACITA | Expediente; calendario; visto bueno (F3) |
| REPSE_CONTRATO_NIVEL | S (contrato y mes) | Base · Reforzado, con las causas | Subir manual con nota; nunca bajar manual | Contenido exigido |
| REPSE_CONTRATO_FACTORES | Del contrato | Factores 1 y 3 capturados (Sí/No, sin valor por omisión) | Obligatorios al dar de alta el contrato | REPSE_CONTRATO_NIVEL |
| REPSE_CONTRATO_ORIGEN | Del contrato | Archivo y fecha | Obligatorio en Reforzado | Expediente |
| REPSE_CONGRUENCIA | S (contrato y mes) | Resultado de cada cruce | — | Semáforo; F4 |

---

## 11. Pendientes que no bloquean la programación

| Pendiente (corte F5, VII) | Qué se programa mientras tanto |
|---|---|
| VII.1 a VII.3 Jurisprudencia y textos literales del CFF | Sin efecto en las reglas |
| VII.4 Aceptación tácita como prueba ante el SAT | Base admite la tácita; si un criterio la descarta, es hecho nuevo para F5-3 |
| VII.6 Número de operación del complemento; firma de actas recurrentes | Carga del comprobante; firma autógrafa o confirmación por enlace |

---

## 12. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Contrato Base, mes con asignación, nómina, CFDI cobrado, paquete enviado, un reporte y aceptación tácita | Verde al cerrar |
| 2 | Mismo contrato en Reforzado con aceptación tácita | Amarillo hasta la confirmación expresa |
| 3 | CFDI de marzo cargado sin personas asignadas en marzo | Rojo inmediato y tarea de explicar |
| 4 | Contrato con 12 % de la facturación de 12 meses (umbral 10) | Reforzado desde el mes en curso; no exige meses anteriores |
| 5 | Usuario intenta bajar un contrato de Reforzado a Base | No se permite |
| 6 | Evidencia con fecha del hecho posterior a la carga | Rechazada |
| 7 | Evidencia cargada en abril para enero ya cerrado | Aceptada con la marca «cargado después del cierre» visible en exportaciones |
| 8 | Corrección de una evidencia | Nueva evidencia que sustituye; ambas visibles |
| 9 | Cierre con faltantes sin nota | No se permite |
| 10 | Diligencia del SAT registrada sobre un Cliente | Sus contratos pasan a Reforzado desde el mes en curso (factor 6) |
| 11 | Versión para el Cliente de tres meses | PDF o ZIP sin nómina, NSS, CURP ni salario; nombres solo de quien autorizó, salvo requerimiento informado; envío solo con confirmación |
| 12 | Contrato en posición Contratante, área usuaria no responde en Base | Aceptada tácitamente; requisito de recepción cumplido para el visto bueno |
| 13 | Revisión trimestral en Reforzado con «A veces» | Rojo y REPSE-PG-07 |

---

## Impacto en el sistema

- **Sin variables nuevas** respecto del corte F5, sus notas de Cerebro y el diccionario v1.27.
- **Se precisan:** el contenido del expediente en posición Contratante (2.2), los factores de Reforzado de esa posición (2.3, de F3-5) y la regla de salida de Reforzado por causa calculada (2.3), que el corte no fijaba: baja a Base el mes siguiente a que la causa desaparezca, salvo subida manual.
- **Documentos nuevos para el catálogo de la plataforma:** EV-1 Orden de servicio, EV-2 Reporte de servicios, EV-3 Acta de entrega-recepción (con fecha de generación no editable).
- **Tablas:** renglones de F5 en REPSE_TABLA_PLAZOS (EVIDENCIA_ENTREGA, CONFIRMACION_SOLICITUD, CONFIRMACION_TACITA, CIERRE_MES, SIN_FACTURAR_MESES, PERDIDA_MESES).
