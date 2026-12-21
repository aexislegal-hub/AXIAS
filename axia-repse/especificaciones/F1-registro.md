# AXIA REPSE — F1. Registro REPSE de la Empresa prestadora

Especificación para programación · versión 1.1 · 21/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE; la mantiene el Cerebro (C-3). **Aprobaciones del usuario provisionales hasta su revisión final.**

**Fuentes:** corte F1 (`axia-repse/cortes/Corte - F1 Registro.md`, VI, con las notas de Cerebro del 18, 19 y 20/12/2026); registro, D2, D4, D5, D8, F1-1 a F1-7, C-1 y C-2. **Lee primero** `00-base-comun-axia-repse.md` (responsables, notificaciones, revisión mensual, tablas y envíos).

**Alcance:** el registro de la Empresa ante la STPS como prestadora: trámites (inscripción, renovación, actualización, cancelación voluntaria), avisos, estado del registro y sus efectos en F2 y en Axia RH, aviso de la renovación a los Clientes. **No incluye:** las alertas de vigencia de 90, 60 y 30 días ni el bloqueo del módulo R, que son de Axia RH (D2); la verificación del registro de un Proveedor (F3).

---

## 1. Datos

### 1.1 Avisos de registro (REPSE_AVISOS, historial)

Cada aviso que la STPS emite (inscripción, renovación, actualización) es un renglón; el vigente es el último cargado con resolución favorable o el que resulta de una afirmativa ficta.

| Campo | Tipo | Validación |
|---|---|---|
| Tipo | Inscripción · Renovación · Actualización | Obligatorio |
| Archivo del aviso | PDF | Obligatorio |
| Folio REPSE | Texto | Obligatorio. Aviso, sin bloqueo, si no son solo dígitos |
| Número del aviso | Texto, tal como aparece | Obligatorio. Aviso, sin bloqueo, si no sigue el patrón siglas-número/año (ejemplo `ARR-12345/2026`) |
| Fecha del aviso | Fecha | Obligatoria |
| Vigencia | Fecha de vencimiento, tal como aparece | Obligatoria. El sistema no la calcula |
| Actividades | Lista: descripción (obligatoria) y folio de la actividad (opcional, solo si el aviso lo trae) | Al menos una |
| Verificación en el padrón | Resultado (Coincide · No coincide · No localizado), archivo de la consulta, quién y cuándo | Obligatoria para que el aviso quede como vigente (D4) |

**Con Axia REPSE contratada (F1-1), cargar un aviso vigente actualiza** REPSE_FOLIO, REPSE_VIGENCIA y REPSE_ACTIVIDADES de Axia RH. Las pantallas de Axia RH las muestran en solo lectura con la leyenda «Se captura en Axia REPSE · Registro». **[DEPENDE AXIA RH, encargo del 17/12/2026]** Mientras Axia RH no lo atienda, F1 guarda su propio aviso y muestra en su panel el aviso «Los datos del registro también se capturan en Axia RH; verifica que coincidan», con la comparación campo por campo.

### 1.2 Trámites (REPSE_TRAMITES)

| Campo | Tipo | Validación |
|---|---|---|
| Tipo | Inscripción · Renovación · Actualización · Cancelación voluntaria | Obligatorio |
| Actividades (actualización) | Actividades que se agregan, modifican o dan de baja | Obligatorias en actualización |
| Tamaño a la fecha de presentación | S: PLANTILLA_NUM a la fecha de presentación frente a UMBRAL_TAMANO | — |
| Requisitos | S: lista de REPSE_TABLA_REQUISITOS para el tipo y el tamaño, con su respaldo en la plataforma y su estado (Disponible · Falta) | Informativa; no bloquea |
| Fecha de presentación | Fecha | Obligatoria para «Presentado» |
| Folio de ingreso | Texto | Obligatorio para «Presentado» |
| Acuse de presentación | Archivo | Obligatorio para «Presentado» |
| Requerimiento de información | Ligado a REPSE_NOTIFICACIONES (tipo «Requerimiento de información en trámite») | Opcional |
| Fecha límite de resolución | S: presentación más RESOLUCION_HASTA_10 o RESOLUCION_MAS_10, en días hábiles de la STPS | — |
| Requerimiento de emisión (afirmativa ficta) | Fecha, archivo y acuse | Obligatorio para «Requerido» |
| Resolución | Favorable (carga del aviso, 1.1) · Negada (fecha de notificación y archivo) · Afirmativa ficta (fecha en que se tiene por efectuada) · Cancelación resuelta (fecha de notificación y archivo) | Obligatoria para cerrar |
| Motivo (cancelación voluntaria) | Texto | Obligatorio |

### 1.3 Calculadas

| Variable | Regla |
|---|---|
| REPSE_AVISO_NUMERO, REPSE_AVISO_FECHA | Del aviso vigente |
| REPSE_VENTANA_INICIO | Día 1 del mes que está VENTANA_MESES meses antes del mes de REPSE_VIGENCIA |
| REPSE_VENTANA_FIN | Último día del mes anterior al mes de REPSE_VIGENCIA |
| REPSE_ESTADO | Sección 3 |
| REPSE_RENOVACION_FECHA, REPSE_RENOVACION_FOLIO | Fecha de presentación y folio de ingreso del trámite de renovación abierto; solo con REPSE_ESTADO = Vencido con renovación en trámite (los lee F2: carátula y Anexo A) |
| REPSE_AVISO_ARCHIVO, REPSE_RENOVACION_ACUSE | Archivo del aviso vigente (1.1) y acuse de presentación del trámite de renovación abierto (1.2). F2 los inserta en el Anexo A del contrato, sin volver a cargarlos. *Nota de Cerebro (21/12/2026, C-4)* |

Ejemplo de ventana: vigencia al 15/06/2027 → ventana del 01/03/2027 al 31/05/2027; plazo interno (F1-3) hasta el 31/03/2027.

---

## 2. Pantalla «Registro»

Un panel con: estado del registro (con su color), Folio REPSE, número y fecha del aviso, vencimiento, ventana, actividades con su folio si existe, trámite abierto con su estado y **siguiente paso**. Debajo: historial de avisos y de trámites, y las notificaciones de la STPS (filtro de REPSE_NOTIFICACIONES).

Textos del siguiente paso (cerrados):

| Situación | Texto |
|---|---|
| Ventana abierta, primer mes, sin trámite | «Presenta la renovación este mes.» |
| Ventana abierta, después del primer mes, sin trámite | «Presenta la renovación cuanto antes: la ventana cierra el {{REPSE_VENTANA_FIN}}.» |
| Ventana cerrada sin presentar, antes del vencimiento | «Ya no puedes renovar. Prepara una nueva inscripción.» |
| Trámite presentado, en plazo de resolución | «Espera la resolución. Si no llega el {{fecha límite}}, requiere la emisión al día hábil siguiente.» |
| Plazo de resolución vencido | «Requiere a la STPS la emisión del aviso hoy.» |
| Requerido, plazo de emisión vencido | «Registra la afirmativa ficta y conserva el acuse del requerimiento.» |
| Notificación de la STPS en plazo | «Responde la notificación antes del {{vencimiento}}.» |
| Aviso renovado cargado, aviso a Clientes pendiente | «Confirma el aviso de la renovación a {{n}} clientes.» |
| Revisión mensual abierta | «Haz la revisión de este mes.» |
| FONACOT_AFILIACION_ESTADO distinto de «Afiliada» con trámite en preparación | «El portal del REPSE valida la afiliación al Instituto FONACOT.» |

---

## 3. Estado del registro (REPSE_ESTADO) y consecuencias

| REPSE_ESTADO | Cuándo | Contrato de servicios y oficio de asignación (posición Prestadora) | Color |
|---|---|---|---|
| Vigente | Hoy ≤ REPSE_VIGENCIA del aviso vigente, sin cancelación notificada | Se generan, con actividad registrada (D5) | Verde; amarillo desde REPSE_VENTANA_INICIO sin renovación presentada; rojo desde el fin del plazo interno (F1-3) sin presentar |
| Vencido con renovación en trámite | Hoy > REPSE_VIGENCIA y hay un trámite de renovación presentado dentro de la ventana sin resolver | **Se generan (D8)**; rojo en todos los contratos vigentes; tarea de requerir la emisión al día hábil siguiente al vencimiento de la fecha límite de resolución | Rojo |
| Vencido | Hoy > REPSE_VIGENCIA sin renovación presentada en la ventana | **Bloqueo (D5)** | Rojo |
| Cancelado | Resolución de negativa de la renovación o de cancelación, desde su fecha de notificación | **Bloqueo (D5)** desde la notificación | Rojo |

- «Ventana abierta» no es un estado: es REPSE_VENTANA_INICIO ≤ hoy ≤ REPSE_VENTANA_FIN.
- **Afirmativa ficta:** al registrarla, el trámite queda «Renovado por afirmativa ficta» y REPSE_ESTADO = Vigente. **[DEPENDE corte F1, VII.4]** El sistema no calcula la nueva vigencia: pide capturarla con la leyenda «Vigencia por afirmativa ficta, pendiente de aviso de la STPS» y la conserva hasta que se cargue el aviso. Mientras no se capture, queda en «Vencido con renovación en trámite».
- **Con F1-2** (encargo a Axia RH): el bloqueo del módulo R y REPSE_EMPRESA leen REPSE_ESTADO; «Vencido con renovación en trámite» cuenta como vigente y la alerta de Axia RH dice «Renovación presentada el {{REPSE_RENOVACION_FECHA}}, folio {{REPSE_RENOVACION_FOLIO}}». **[DEPENDE AXIA RH]**
- **Actividad:** REPSE_ESTADO no cambia por una actividad; el bloqueo por actividad no registrada lo aplica F2 al comparar las actividades del contrato con las del aviso vigente.
- **Efectos en otras funciones:** el cambio a Vencido o Cancelado pone en «Suspendido por registro» los contratos en posición Prestadora (F2) y abre la tarea de aviso pactado (F2-5). F4 no se bloquea (R8 de F4).

---

## 4. Trámite: estados y validaciones

```
En preparación → Presentado → [Con requerimiento de información] → Plazo de resolución vencido → Requerido → Resuelto
                                                                                                    ├ Favorable (aviso cargado)
                                                                                                    ├ Negado
                                                                                                    └ Por afirmativa ficta
Cancelación voluntaria: En preparación → Presentado → Resuelto (cancelación notificada)
```

| Validación | Efecto |
|---|---|
| Renovación con fecha de presentación fuera de la ventana | No se acepta como renovación. Mensaje: «Esta fecha está fuera de tu ventana de renovación ({{REPSE_VENTANA_INICIO}} a {{REPSE_VENTANA_FIN}}). Fuera de ella solo procede una nueva inscripción.» Botón «Registrar como inscripción» |
| «Presentado» sin folio de ingreso o sin acuse | Bloqueo del cambio de estado, con el campo resaltado |
| FONACOT_AFILIACION_ESTADO ≠ «Afiliada» (o vacío) al marcar «Presentado» (C-2) | Alerta roja «El portal del REPSE valida la afiliación al Instituto FONACOT» y tarea al responsable; **no bloquea** |
| Requisito de REPSE_TABLA_REQUISITOS sin respaldo | Aviso por renglón; no bloquea |
| Revisión mensual con opinión negativa al marcar «Presentado» una renovación | Aviso: «Presentar con una opinión negativa arriesga la negativa de la renovación»; no bloquea |
| Dos trámites del mismo tipo abiertos | Bloqueo; se cierra o se cancela el anterior |
| Actualización de baja de una actividad ligada a un contrato Vigente | Aviso con la lista de contratos afectados; al resolverse, F2-5 |

**Al vencer la fecha límite de resolución sin resolución:** el trámite pasa a «Plazo de resolución vencido» y se crea la tarea «Requiere la emisión del aviso» con vencimiento el día hábil siguiente (capa STPS). Al registrar el requerimiento, corre EMISION_TRAS_REQUERIMIENTO; vencido, el siguiente paso es registrar la afirmativa ficta.

**Al cargar el aviso de una resolución favorable:** se crea el renglón en REPSE_AVISOS (1.1), se exige la verificación en el padrón, se actualizan las variables de Axia RH (F1-1), y si es renovación se prepara el aviso a los Clientes (sección 6). Una revisión mensual extraordinaria se abre en el mes de presentación de todo trámite (F1-4).

**Negativa o cancelación notificada:** REPSE_ESTADO = Cancelado desde la fecha de notificación; tareas: (1) «Decide a quién y cuándo avisas» (F1-6), que muestra los contratos cuyo texto obliga al aviso de 5 días hábiles (F2-5); (2) «Prepara una nueva inscripción»; (3) a Axia RH, «Reasigna al personal» (regla de Axia RH: fin del contrato con el Cliente, nunca baja).

**Cancelación voluntaria resuelta:** igual que la negativa, más la tarea de terminar los contratos en posición Prestadora (F2).

---

## 5. Notificaciones de la STPS

Se registran en REPSE_NOTIFICACIONES (base común, 3) con autoridad STPS. Tipos propios de F1: «Requerimiento de información en trámite» (plazo del documento), «Inicio de procedimiento de cancelación» (AUDIENCIA_CANCELACION), «Resolución de negativa», «Resolución de cancelación». La resolución de negativa o de cancelación cambia REPSE_ESTADO (sección 3). El expediente para responder la audiencia se arma con F6 (variante de constatación o de inspección) y F5.

---

## 6. Aviso de la renovación a los Clientes (F1-5)

- **Cuándo:** al cargar un aviso de renovación (o registrar una afirmativa ficta con su vigencia), la plataforma prepara un correo por cada Cliente con contrato en posición Prestadora en estado Vigente, Firmado por iniciar o Con faltante de contenido mínimo.
- **Envío:** el responsable revisa la lista y confirma en lote (base común, 7). Vencimiento interno: AVISO_RENOVACION_CLIENTES. Semáforo: amarillo mientras esté en plazo; rojo vencido.
- **Destinatario:** CLIENTE_CORREO_ENTREGAS. **Adjunto:** el aviso renovado (no contiene datos de personas trabajadoras; se admite como adjunto o enlace).
- **Efecto contractual:** con la cláusula 11.2 del modelo CS-1 o la 3.2 del Anexo REPSE, la entrega hace que el nuevo aviso sustituya al citado en el contrato sin convenio (F2).
- El envío de una **actualización** se prepara igual, solo a los Clientes cuyos contratos tienen una actividad modificada.

**Texto del correo (sin marca):**

> Asunto: Renovación del registro REPSE de {{PATRON_RAZON_SOCIAL}}
>
> Estimado {{CLIENTE_RAZON_SOCIAL}}:
>
> Le informamos que la Secretaría del Trabajo y Previsión Social renovó el registro de {{PATRON_RAZON_SOCIAL}} como prestadora de servicios especializados u obras especializadas. Folio REPSE: {{REPSE_FOLIO}}. Aviso de registro: {{REPSE_AVISO_NUMERO}}, de fecha {{REPSE_AVISO_FECHA}}. Vigencia: hasta el {{REPSE_VIGENCIA}}. Adjuntamos el aviso.
>
> [SI vía = Modelo de la Empresa o Contrato de la contraparte con Anexo REPSE] Conforme a nuestro contrato, este aviso sustituye al citado en él a partir de esta entrega. [FIN SI]
>
> Atentamente,
> {{PATRON_RAZON_SOCIAL}}


---

## 7. Revisión mensual

La define la base común (4). F1 lee sus renglones de la Empresa:

| Resultado | Efecto en F1 |
|---|---|
| Padrón «No coincide» | Rojo; tarea «Aclara la diferencia con el padrón» |
| Padrón «No localizado» | Rojo; se trata como posible cancelación no notificada hasta que se aclare (alerta REPSE-PG-08); no cambia REPSE_ESTADO por sí solo |
| Opinión negativa | Rojo; tarea de regularización; si la ventana está abierta, aviso de que presentar con opinión negativa arriesga la negativa |
| Afiliación al Instituto FONACOT distinta de «Afiliada» | Rojo con el texto de C-2; sin bloqueo |

---

## 8. Plan anual, calendario y tareas

| Tarea o evento | Destinatario | Vencimiento | Plan anual |
|---|---|---|---|
| Ventana de renovación (REPSE-RENOV-aaaa) | REPSE_RESPONSABLE | REPSE_VENTANA_FIN; interno, fin del primer mes | Sí, si queda en ámbar o rojo |
| Requerir la emisión | REPSE_RESPONSABLE | Día hábil siguiente a la fecha límite de resolución | Sí |
| Responder notificación | REPSE_RESPONSABLE | El de la notificación | Sí (REPSE-NOTIF-n) |
| Revisión mensual (REPSE-REV-aaaa-mm) | REPSE_RESPONSABLE | Último día del mes | Sí, si queda en rojo |
| Aviso a Clientes | REPSE_RESPONSABLE | AVISO_RENOVACION_CLIENTES | No |
| Decidir aviso por cancelación (F1-6) | REPSE_RESPONSABLE y Administrador | Sin vencimiento propio; el de cada contrato en F2-5 | No |

---

## 9. Datos personales y accesos

F1 no trata datos de personas trabajadoras. Captura y carga: REPSE_RESPONSABLE, Administrador, Consultoría; RH ve. La verificación en el padrón queda con quién y cuándo.

---

## 10. Variables

### 10.1 Reutilizadas

REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES (REPSE_ACT_NUMERO opcional, REPSE_ACT_DESCRIPCION), REPSE_EMPRESA (Axia RH) · PLANTILLA_NUM · FONACOT_AFILIACION_ESTADO (Axia RH) · CLIENTE_RAZON_SOCIAL, CLIENTE_CORREO_ENTREGAS (catálogo de clientes REPSE) · REPSE_RESPONSABLE, REPSE_NOTIFICACIONES, REPSE_REVISIONES, REPSE_TABLA_PLAZOS, REPSE_TABLA_REQUISITOS (base común).

### 10.2 De F1

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_AVISOS | P (historial) | Lista de 1.1 | Archivo, Folio REPSE, número, fecha, vigencia, una actividad y verificación en el padrón | Con F1-1, REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES; aviso a Clientes |
| REPSE_AVISO_NUMERO, REPSE_AVISO_FECHA | S | Texto, fecha | Del aviso vigente | Cláusula 1 del modelo (F2); correo de F1-5 y paquetes (F4) |
| REPSE_TRAMITES | V | Registro de 1.2 | Las de la sección 4 | REPSE_ESTADO; D8; tareas |
| REPSE_VENTANA_INICIO, REPSE_VENTANA_FIN | S | Fecha | De REPSE_VIGENCIA y VENTANA_MESES | Semáforo, plan anual, calendario |
| REPSE_ESTADO | S | Vigente · Vencido con renovación en trámite · Vencido · Cancelado | — | Bloqueos D5 y D8 en F2; con F1-2, módulo R de Axia RH |
| REPSE_RENOVACION_FECHA, REPSE_RENOVACION_FOLIO | S | Fecha, texto | Solo en «Vencido con renovación en trámite» | Cláusula 1 del modelo (F2) |

---

## 11. Pendientes que no bloquean la programación

| Pendiente (corte F1, VII) | Qué se programa mientras tanto |
|---|---|
| VII.1 Si el aviso trae folio por actividad y significado de las siglas | Folio de actividad opcional; aviso de formato sin bloqueo |
| VII.2 Plazo de resolución para más de diez personas | RESOLUCION_MAS_10 = 20 días hábiles (el más largo) |
| VII.4 Desde cuándo corre la vigencia renovada; vigencia con afirmativa ficta | Se captura del aviso; con afirmativa ficta, captura manual con leyenda (sección 3) |
| VII.5 Medio de notificación de la STPS | Renglón manual de la revisión mensual |
| VII.6 Nueva inscripción antes del vencimiento | Se permite registrar una inscripción en cualquier fecha; el estado sigue las reglas de la sección 3 |
| VII.7 Días de la afirmativa ficta | Hábiles (el más largo) |
| Cambios del portal (cancelación en línea, historial, no adeudos por correo) | Sin efecto en las reglas |

---

## 12. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Vigencia 15/06/2027, hoy 10/03/2027, sin trámite | Ventana abierta; amarillo; «Presenta la renovación este mes» |
| 2 | Mismo registro, hoy 02/04/2027, sin trámite | Rojo; texto del segundo mes; contratos y oficios se siguen generando |
| 3 | Renovación con fecha de presentación 05/06/2027 | Rechazada como renovación; se ofrece «Registrar como inscripción» |
| 4 | Renovación presentada el 10/03/2027 (plantilla de 8), sin resolución | Fecha límite = 5 días hábiles STPS; al vencer, tarea «Requiere la emisión» para el día hábil siguiente |
| 5 | Ídem, sin resolución al 16/06/2027 | REPSE_ESTADO = Vencido con renovación en trámite; F2 genera contratos con la declaración condicional; rojo en contratos vigentes; REPSE-PG-02 |
| 6 | Vencido sin renovación presentada | REPSE_ESTADO = Vencido; F2 bloquea generación de contratos y Anexo REPSE; Axia RH (con F1-2) bloquea oficios |
| 7 | Negativa notificada el 20/07/2027 | Cancelado desde el 20/07/2027; contratos «Suspendido por registro»; tareas F1-6, nueva inscripción y reasignación |
| 8 | Aviso renovado cargado con 4 Clientes con contrato Vigente | 4 correos preparados; confirmación en lote; acuses en bitácora; rojo al sexto día hábil si no se confirmó |
| 9 | «Presentado» con FONACOT_AFILIACION_ESTADO vacío | Alerta roja y tarea; el estado cambia |
| 10 | Revisión mensual: padrón «No localizado» | Rojo y alerta en el panel general; REPSE_ESTADO no cambia |
| 11 | Aviso con número «12345-ARR» | Aviso de formato; se guarda |
| 12 | Actualización resuelta que da de baja una actividad ligada a dos contratos | F2 suspende los servicios de esa actividad y prepara el aviso F2-5 en ambos |

---

## Impacto en el sistema

- **Variables nuevas (C-4, 21/12/2026):** REPSE_AVISO_ARCHIVO y REPSE_RENOVACION_ACUSE, calculadas de REPSE_AVISOS y REPSE_TRAMITES; dan nombre a archivos que F1 ya pide. Las demás son las del corte F1 y del diccionario v1.27 (sección 14). Se precisan: REPSE_RENOVACION_FECHA y REPSE_RENOVACION_FOLIO se calculan en F1 (antes listadas en F2); REPSE_ESTADO conserva cuatro valores y la ventana se deriva de REPSE_VENTANA_INICIO y REPSE_VENTANA_FIN.
- **Lee de Axia RH:** FONACOT_AFILIACION_ESTADO (C-2), PLANTILLA_NUM. **Escribe en Axia RH** con F1-1: REPSE_FOLIO, REPSE_VIGENCIA, REPSE_ACTIVIDADES. **[DEPENDE AXIA RH]**
- **Tablas:** renglones de F1 en REPSE_TABLA_PLAZOS (VENTANA_MESES, VENTANA_INTERNO_MESES, RESOLUCION_*, UMBRAL_TAMANO, EMISION_TRAS_REQUERIMIENTO, AUDIENCIA_CANCELACION, AVISO_RENOVACION_CLIENTES) y REPSE_TABLA_REQUISITOS con la afiliación al Instituto FONACOT.
