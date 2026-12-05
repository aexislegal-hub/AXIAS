# AXIA NOMs — MÓDULO NOM-019: COMISIÓN DE SEGURIDAD E HIGIENE

**Especificación para programación v1.1** · 04/12/2026 · Conversación NOM-019

Estado: modelo aprobado por el usuario (02/12/2026, provisional hasta la revisión final de la línea). Incluye el encargo del mapa de Axia NOMs del 02/12/2026 para la NOM-019:
- se mantiene el plazo propio de ajuste de tramo (C18);
- se preparan los pendientes para el plan anual de cumplimiento;
- las periodicidades se cuentan por mes calendario, con aviso el día exacto (C16); los plazos que la norma fija en días se quedan en días naturales (decisión del usuario, 02/12/2026).

Fuente normativa: NOM-019-STPS-2011 (DOF 13/04/2011; confirmada en la revisión sistemática del 13/05/2026); RFSST, arts. 7, 8, 45, 47 y 115 a 117; LFT, arts. 11, 132, fr. V, 183, 509 y 510; Disposiciones sobre trabajo en bipedestación (DOF 03/12/2026; vigor 03/03/2027), Quinta, frs. II, VII y X, y Sexta, inciso c), cotejadas el 04/12/2026 sobre el DOF.

Documentos de diseño (en caso de duda sobre el porqué; **la especificación manda** en el detalle):
- «NOM-019 - Diagnóstico y diseño»;
- «NOM-019 - Depuración de los documentos del usuario»;
- «NOM-019 - Comisión en la plataforma»;
- «NOM-019 - Modelos de integración de la comisión»;
- «NOM-019 - Modelo de nombramiento y constancia de integrante»;
- «NOM-019 - Modelos de operación de la comisión»;
- «Corte - Módulo NOM-019».

Versión anterior: v1.0 (02/12/2026, aprobada como definitiva).

### Cambios respecto de la v1.0 (encargo del mapa del 03/12/2026, trabajo de pie)

1. Tipo de reporte nuevo «Falla de asiento o de área de descanso» (secciones 2, 3.11 y 3.13). Las disposiciones de bipedestación ordenan que las personas trabajadoras informen esas fallas a la Empresa **a través de la comisión** (Sexta, c). La comisión solo transmite: el reporte se convierte en una medida (CSH_MEDIDA) con origen «Reporte» y la Empresa responde con CSH-9.
2. Puntos de verificación de trabajo de pie (BIP-1 a BIP-4) en CSH_PUNTOS_VERIFICACION, solo en centros con HAY_BIPEDESTACION = Sí (sección 3.13).
3. La comisión no fija la frecuencia ni la duración de los descansos: viven en el RIT (art. 54 y Anexo D, Axia RH) y en las tablas de Axia RH. Ninguna pantalla de este módulo los edita.
4. CSH-9 admite el origen «Reporte» (texto en «NOM-019 - Modelos de operación de la comisión»).
5. Datos que este módulo entrega a la ficha de trabajo de pie (sección 3.13.4).
6. El acta de recorrido (CSH-5) no cambia: las disposiciones no piden asentar el trabajo de pie en las actas de la comisión.
7. Casos de prueba 21 a 24.

---

## 0. Convenciones

- Nombres de variables canónicos del diccionario único. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras.** Ningún plazo, periodicidad ni umbral se escribe en el código ni en los textos. Viven en la tabla de plazos con vigencia (sección 6.1) y en UMBRALES_NOM (el umbral de 15). Los textos imprimen fechas ya calculadas.
- **PDF.** Rige la regla general de PROGRAMACION.md: impresión del navegador, con vista previa y «Descargar todos».
- **Marca.**
  - Ningún documento de este módulo lleva marca AEXIS ni Axia.
  - CSH-10 se imprime sobre la hoja membretada de la Empresa (EMPRESA_MEMBRETE), como imagen de fondo en cada página.
  - Si la Empresa no tiene membrete cargado, CSH-10 sale en hoja blanca y el sistema avisa a RH.
- **Unidad de cumplimiento:** el centro de trabajo. Cada centro tiene al menos una comisión.
- Configuración propia de la línea: «configuración NOMs», por empresa y por centro (base común, 17/11/2026).

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Comisión | Centro | CSH_COMISIONES: una fila por comisión (la principal y las adicionales del 7.5), con ámbito y justificación |
| Integrantes | Comisión | CSH_INTEGRANTES: persona (referencia al alta), representación, cargo, funciones, origen de la designación, periodo, fecha de inducción, estado |
| Periodo | Comisión | CSH_PERIODO_NUM, CSH_PERIODO_INICIO y CSH_PERIODO_FIN; cambia con cada renovación |
| Eventos | Comisión | Los de la sección 2. Cada uno genera su documento y su evidencia |
| Medidas | Comisión | CSH_MEDIDA: registro único de medidas propuestas en actas e investigaciones, con la respuesta de la Empresa y su seguimiento |
| Matriz | Centro | Instancia de las filas N019-01 a N019-27 (sección 15), con estado y evidencia, como en la NOM-030 |

Cálculos de sistema por centro:
- **TRAMO019** = «<15» o «≥15». Sale de CENTRO_PLANTILLA_NUM, que cuenta las relaciones vigentes con las suspendidas incluidas, por lugar de prestación. El umbral se lee de UMBRALES_NOM. Se recalcula con cada evento de alta, baja o cambio de centro (PERSONA_CENTRO_HISTORIAL).
- **CSH_CARGO_OBRERO** = «Secretario» si CSH_PERIODO_NUM es impar y «Coordinador» si es par (9.1, alternancia).

Clientes sin Axia RH (modalidad 2): las personas vienen de la carga de plantilla, con los mismos nombres de variable. El contacto de cada integrante se captura en CSH_INTEGRANTE_CONTACTO.

---

## 2. Catálogo de eventos

| Evento | Lo abre | Disparador | Documento | Firma |
|---|---|---|---|---|
| CSH_SOLICITUD | RH o AEXIS | Centro sin comisión; renovación; vacante obrera; cambio de tramo | CSH-1 A (sindicato) o B (convocatoria con constancia de publicación) | A: representante. B: representante; constancia: quien publica y dos testigos |
| CSH_DESIGNACION | La mesa de la asamblea o quien reúne firmas (con usuario temporal; ver 3.10) | Cierre de la asamblea o del periodo de firmas | CSH-2 A (asamblea) o B (firmas); con sindicato, carga del oficio sindical | Mesa o recabadores y personas designadas. **La Empresa no firma** |
| CSH_ACTA | RH o AEXIS | Designación obrera registrada | CSH-3 (constitución, actualización o renovación) | Representante, todos los integrantes y, con sindicato, su representante |
| CSH_CONSTANCIA | Sistema | CSH-3 firmada | CSH-10 A (representación de la Empresa) o B (representación obrera), en hoja membretada | Representante; acuse de la persona integrante |
| CSH_PROGRAMA | Coordinador | Constitución, renovación o inicio del año | CSH-4 (se genera del calendario) | Coordinador y secretario; acuse de la Empresa |
| CSH_RECORRIDO | Coordinador o sistema (extraordinario) | Fecha del programa o disparador del 9.9 | CSH-5 | Integrantes que participaron; acuse de la Empresa |
| CSH_INVESTIGACION | Sistema (INC-1), coordinador o reporte calificado | Accidente, enfermedad o incidente | CSH-6 | Integrantes que investigaron; acuse de la Empresa; acuse de la comisión por la información recibida |
| CSH_MEDIDA | Sistema | Cierre de CSH-5 o CSH-6, o transmisión de un reporte de falla de asiento o de área de descanso (3.13.1) | CSH-9 (respuesta de la Empresa) | Representante o persona designada (CSH_RESP_FIRMA_NOMBRE); acuse del coordinador |
| CSH_CAPACITACION | Secretario (programa); sistema (inducción) | Inicio de año; alta de integrante | CSH-7; constancias de Axia CYA | Secretario, coordinador y representante |
| CSH_DIFUSION | Sistema | Cambio de integración, investigación concluida, acta de recorrido | CSH-8 a, b o c | Sin firma; registro de publicación |
| CSH_REPORTE | Persona trabajadora (QR, sin cuenta) o integrante | Reporte de condición insegura (RFSST 8, fr. III) o de falla de asiento o de área de descanso (disposiciones de bipedestación, Sexta, c) | Sin documento; puede abrir un extraordinario. La falla de asiento crea una CSH_MEDIDA con origen «Reporte» (3.13) | — |
| CSH_CANALIZACION | Integrante | Reporte de violencia laboral o acontecimiento traumático severo | Sin documento; solo folio y fecha | — |
| CSH_SUSTITUCION | Sistema o coordinador | Baja, cambio de centro, cambio a confianza, más de dos inasistencias consecutivas injustificadas o petición de quien designó | Abre CSH_SOLICITUD (vacante obrera) o CSH_ACTA (actualización) | — |

---

## 3. Pantallas

### 3.1 Configuración de la comisión (centro)

- TRAMO019 calculado, sin edición.
- CSH_REPRESENTANTES_POR_PARTE: 1 con <15; con ≥15, 2 por omisión y mínimo 1, igual para ambas partes.
- CSH_COMISIONES, con justificación obligatoria desde la segunda comisión (7.5).
- CSH_ASESOR_EXTERNO y CSH_CAP_RESPONSABLE.
- CSH_PLATAFORMA (Sí por omisión).
- Mientras Axia RH no los cree: CENTRO_FECHA_INICIO_OPERACIONES y CENTRO_NUM_TURNOS.

### 3.2 Configuración de la comisión (empresa)

Plazos internos, sin valor legal y editables por AEXIS o RH:
- CSH_ALERTA_DIAS, CSH_DIAS_AJUSTE_TRAMO, CSH_DIAS_SUSTITUCION, CSH_DIAS_RESPUESTA_MEDIDAS y CSH_HORAS_CANALIZACION;
- CSH_DIAS_PUBLICACION_CONVOCATORIA y CSH_DIAS_INVESTIGACION;
- CSH_CAP_DURACION (en el centro).

Además, EMPRESA_MEMBRETE mientras Axia RH no lo cree.

### 3.3 Tablero de la comisión (RH, Dirección, AEXIS)

Por centro:
- estado de la comisión (sección 4.1) e integrantes con su cargo, periodo y estado de inducción;
- próximos vencimientos y filas N019 con su estado;
- medidas sin respuesta y medidas abiertas;
- investigaciones abiertas;
- documentos pendientes de firma o acuse;
- botón «Expediente de inspección» (EXP-019).

La Empresa responde aquí las medidas (CSH-9).

### 3.4 Bandeja del integrante (perfil INTEGRANTE_CSH)

Tareas con vencimiento y cuenta regresiva:
- próximo recorrido;
- extraordinario abierto;
- acta por revisar o firmar;
- investigación asignada;
- reporte por calificar;
- curso pendiente;
- medidas por verificar en el seguimiento.

El coordinador ve, además, el estado de toda la comisión. Las tareas y notificaciones solo se envían dentro del turno de la persona (JORNADA_ID).

### 3.5 Calendario

Diseño completo en «NOM-019 - Comisión en la plataforma», apartado 7. Es la primera capa del calendario común de la familia (encargo a Axia Plataforma).

- **Vistas:** año, trimestre, mes y semana.
- **Colores por tipo de evento:** recorrido ordinario, recorrido extraordinario, capacitación, visita de AEXIS y fechas límite.
- **Edición:** arrastrar y soltar; clic en un día para crear un recorrido con áreas, hora (CSH_REC_HORA_PROG), duración (CSH_REC_DURACION_EST) y convocados (CSH_REC_CONVOCADOS).
- **Sugerencia inicial:** fechas que respetan la regla de periodicidad (6.2), con las áreas de prioridad alta primero.
- **Turnos:** se ven los turnos de los convocados. Si la hora cae fuera del turno de alguno, el sistema avisa y pide confirmación.
- **Bitácora:** CSH_PROG_BITACORA registra cada cambio. Un cambio que rompe la periodicidad, o una cancelación, sube CSH_PROG_VERSION y genera un CSH-4 nuevo para acuse de la Empresa.
- **Calendarios externos** (CSH_CAL_MODO, por persona):
  - fase 1, invitación por correo;
  - fase 2, suscripción con enlace personal revocable;
  - fase 3, más adelante: cuenta de Google o Microsoft 365, solo para crear eventos y consultar si la persona está libre u ocupada.
- **Reglas de los eventos externos:** llevan solo título, fecha, hora, áreas y enlace. La plataforma manda: si alguien mueve el evento en su calendario, el programa no cambia. Solo se lee la respuesta de asistencia (CSH_CAL_RESPUESTA).

### 3.6 Recorrido guiado (móvil, con modo sin conexión)

1. Inicio: se registra la hora.
2. Lista de verificación por área, armada con:
   - los puntos de CSH_PUNTOS_VERIFICACION de las NOMs activas del centro;
   - las recomendaciones pendientes;
   - los aspectos del diagnóstico de la NOM-030 en el área;
   - los puntos libres que agregue la comisión.
3. Respuesta por punto: Cumple / No cumple / No aplica / No se pudo verificar.
4. Por hallazgo:
   - tipo, descripción y fotografía tomada en la aplicación (no se guarda en la galería);
   - aviso de no fotografiar rostros;
   - fundamento y medida sugeridos del catálogo, editables.
5. Orientación a las personas trabajadoras (9.10): Sí o No, y áreas.
6. Cierre:
   - se registra la hora de término;
   - cada participante confirma las recomendaciones y su prioridad, y solo pasan al acta las que confirman todos (consenso);
   - las discrepancias quedan en observaciones.
7. Generación de CSH-5, firma de los participantes y entrega automática a la Empresa con acuse.

### 3.7 Investigación guiada

Siete pasos:
1. Apertura.
2. Hechos.
3. Información de la Empresa (5.9), con solicitud a RH y acuse de la comisión.
4. Testimonios.
5. Análisis de causas: clasificación con el catálogo de la Guía de referencia I y preguntas sucesivas de «¿por qué ocurrió?».
6. Medidas.
7. Informe.

Genera CSH-6 completo y la versión de difusión (CSH-8 b).

### 3.8 Medidas

Registro CSH_MEDIDA, con filtros por centro, estado, prioridad y origen. La Empresa responde con CSH-9 (regla de la sección 5.6). El seguimiento lo registran los integrantes en cada recorrido, o como tarea aparte cuando vence la periodicidad de seguimiento (6.2).

### 3.9 Capacitación

- Programa anual (CSH-7).
- Asignación de cursos de Axia CYA: inducción y curso anual.
- Sesiones de los temas 10.2 e) y f) con AEXIS.
- Constancias por persona.

### 3.10 Designación obrera sin sindicato

Pantalla para la mesa de la asamblea o para quienes reúnen firmas, con acceso temporal por código de un solo uso que solo ve este evento.

**Captura:**
- mesa y asistencia (o firmas de conformidad);
- candidaturas, ya filtradas por lugar de prestación y CLASIFICACION = Base;
- votos y cargo obrero.

**Lo que ve la Empresa:** únicamente la relación de personas del centro y el resultado final, sin intervenir.

### 3.11 Reportes (público por QR)

- Formulario sin cuenta, con opción anónima.
- Tipos: condición insegura, propuesta, violencia laboral o acontecimiento traumático severo, riesgo grave e inminente y, solo en centros con HAY_BIPEDESTACION = Sí, falla de asiento o de área de descanso (flujo en 3.13).
- **Riesgo grave e inminente:** dispara el procedimiento RI de la NOM-030 y avisa de inmediato a NOM030_RI_PUESTOS_AVISO, sin esperar a la comisión.
- **Violencia laboral o acontecimiento traumático severo:** se canaliza (sección 12) y no se guarda el contenido en la comisión.

### 3.12 Expediente de inspección (EXP-019)

PDF con el índice y los documentos en el orden de la sección 13.2. Lo pueden generar RH, Dirección, AEXIS y el secretario.

### 3.13 Trabajo de pie (solo con HAY_BIPEDESTACION = Sí)

Datos que se leen de Axia RH, sin recapturarlos: HAY_BIPEDESTACION, PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO, CENTRO_DESCANSO_BIPEDESTACION y CENTRO_DESCANSO_UBICACION. Sin Axia RH (modalidad 2) se capturan en la capa de datos de Axia RH, como el resto de la plantilla.

#### 3.13.1 Reporte de falla de asiento o de área de descanso

1. **Quién reporta.** Cualquier persona trabajadora por QR (con opción anónima) o un integrante desde su bandeja.
2. **Captura.** Puesto o área, tipo de falla (asiento dañado o inestable; respaldo dañado; asientos insuficientes; área de descanso sin asientos, ocupada para otro uso o sin señalización; otra), descripción y fotografía opcional tomada en la aplicación.
3. **Transmisión.** El reporte llega a la bandeja de la comisión. Cualquier integrante lo confirma con un clic y el sistema crea una CSH_MEDIDA con:
   - origen «Reporte» y referencia al reporte;
   - recomendación precargada: «Reparar o reemplazar el asiento o acondicionar el área de descanso», editable;
   - fundamento: disposiciones de bipedestación, Quinta, fr. VII, y Sexta, inciso c); para las áreas de descanso, además, Quinta, frs. II y X; antes del 03/03/2027, LFT, art. 132, fr. V;
   - prioridad Alta por omisión, editable.
4. **Si la comisión lo descarta** (duplicado, no es falla), anota el motivo y el reporte se cierra sin medida.
5. **Respuesta de la Empresa.** Con CSH-9, origen «Reporte». Como el fundamento es obligatorio, no se ofrece «No procedente» (5.6).
6. **Seguimiento.** El de cualquier medida (3.8 y 6.2). La comisión verifica el arreglo en el siguiente recorrido (punto BIP-2).
7. **No abre recorrido extraordinario.** Solo lo abre si la comisión lo califica como condición insegura que lo amerita (9.9 c), con el flujo general.

#### 3.13.2 Puntos de verificación (catálogo CSH_PUNTOS_VERIFICACION)

| Clave | Punto (lenguaje sencillo) | Se incluye en | Fundamento (con vigencia) |
|---|---|---|---|
| BIP-1 | Los puestos que trabajan de pie con asiento en el puesto lo tienen, con respaldo, adecuado a la actividad y sin estorbar ni generar riesgos | Áreas con algún puesto con PUESTO_ASIENTO_EN_PUESTO = Sí | LFT 132, fr. V; desde el 03/03/2027, disposiciones, Quinta, frs. II a) y VII |
| BIP-2 | Los asientos y sillas están completos, estables y con el respaldo en buen estado; las fallas reportadas se atendieron | Todas las áreas con puestos de pie | LFT 132, fr. V; desde el 03/03/2027, disposiciones, Quinta, fr. VII, y Sexta, c) |
| BIP-3 | El área de descanso del Anexo D existe, está en el lugar acordado y tiene asientos o sillas con respaldo suficientes y libres | Centros con algún puesto de pie sin asiento en el puesto; el lugar se lee de CENTRO_DESCANSO_UBICACION | LFT 132, fr. V; desde el 03/03/2027, disposiciones, Quinta, fr. II |
| BIP-4 | El área de descanso está señalizada | Igual que BIP-3 | Desde el 03/03/2027, disposiciones, Quinta, fr. X. Antes, no se incluye |

Un «No cumple» genera una recomendación con el flujo normal del recorrido (consenso, CSH-5, CSH_MEDIDA y CSH-9). El acta no lleva un apartado propio de trabajo de pie.

#### 3.13.3 Lo que la comisión no hace

- No fija la frecuencia ni la duración de los descansos; esas cifras están en el RIT y en las tablas de Axia RH.
- No evalúa la salud ni recibe molestias de las personas trabajadoras: la canalización médica es de la Empresa (disposiciones, Quinta, fr. XI) y se registra en la ficha de trabajo de pie.
- No acuerda el lugar de descanso: lo acuerda la Comisión Mixta del RIT (Axia RH).

#### 3.13.4 Datos para la ficha de trabajo de pie (por centro, derivados)

- CSH_BIP_FALLAS_ABIERTAS: medidas con origen «Reporte» de tipo falla de asiento o de área que no están «Concluida con evidencia».
- CSH_BIP_ULTIMA_VERIFICACION: fecha del último recorrido cerrado que evaluó BIP-1 a BIP-4.
- CSH_BIP_HALLAZGOS: resultado de BIP-1 a BIP-4 en ese recorrido.

La ficha los muestra como evidencia de su punto 5, sin captura doble.

---

## 4. Estados

### 4.1 Estado de la comisión (por comisión)

| Estado | Condición |
|---|---|
| Sin comisión | No hay CSH-3 firmado |
| En integración | Hay CSH_SOLICITUD abierta y no hay CSH-3 firmado |
| Vigente | CSH-3 firmado, periodo no vencido, integración conforme al tramo, sin vacantes |
| Integración incompleta | Vacante sin cubrir (baja, cambio de centro o a confianza) o paridad rota |
| Integración por ajustar | TRAMO019 cambió de «<15» a «≥15» y la integración no corresponde (sección 7.2) |
| Periodo vencido | CSH_PERIODO_FIN pasado sin acta de renovación |

### 4.2 Medidas

Sin respuesta → Aceptada / Alternativa equivalente / No procedente → En curso → Concluida con evidencia.

Una medida solo llega a «Concluida» con evidencia adjunta. Las medidas aceptadas o con alternativa se crean como acción en el programa de la NOM-030, con origen «Comisión», y comparten estado con esa acción.

### 4.3 Documentos

Borrador → Pendiente de firma → Firmado → Entregado (acuse) → No vigente (solo CSH-10 y versiones superadas de CSH-4).

### 4.4 Filas de la matriz

Se usan los estados comunes de la NOM-030: No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida. Una fila solo pasa a «Cumple» con evidencia vigente.

---

## 5. Validaciones

### 5.1 Integración

1. **Paridad.** El acta no se emite con distinto número de integrantes por parte (LFT 509).
2. **Cargos con ≥15.** Debe haber un coordinador y un secretario, uno de cada representación según CSH_CARGO_OBRERO.
3. **Cargos con <15.** Un integrante por parte, sin cargos.
4. **Representación obrera.** Solo personas con lugar de prestación en el centro y CLASIFICACION = Base. Con TELETRABAJO al 100 %, la persona no puede ser candidata.
5. **Requisitos previos de CSH-3:**
   - CSH_SOLICITUD con acuse (variante A) o con constancia de publicación y fotografía (variante B);
   - CSH_DESIGNACION u oficio sindical cargado.
6. **Convocatoria.** La fecha de la asamblea o del inicio de firmas no puede ser anterior a CSH_FECHA_PUBLICACION más CSH_DIAS_PUBLICACION_CONVOCATORIA.

### 5.2 Mayoría (P4)

- **CSH_MAYORIA = Sí** si:
  - en la variante A, CSH_PRESENTES supera la mitad de CSH_PLANTILLA_FECHA;
  - en la variante B, cada persona designada supera la mitad de firmas.
- **Variante A sin mayoría.** El acta se emite y registra los números, pero no imprime la marca. El sistema marca «Sin mayoría acreditada» y alerta a RH y a AEXIS. No bloquea.
- **Variante B.** Solo se registra como designada a quien supera la mitad. Si nadie la supera, no hay designación y se ofrece una nueva convocatoria.

### 5.3 Programa de recorridos

- No se presenta si algún intervalo entre recorridos ordinarios excede la periodicidad (6.2).
- Necesita al menos un área con prioridad.
- Se valida el turno de los convocados (solo aviso).

### 5.4 Recorrido

- Al menos un participante de cada representación.
- No se cierra sin hora de término, lugar de cierre y la confirmación de recomendaciones de todos los participantes.

### 5.5 Investigación

- Al menos una causa de fondo.
- No se acepta como única causa de fondo un texto del catálogo CSH_CAUSAS_NO_ADMITIDAS («negligencia», «descuido», «falta de atención» y equivalentes): el sistema pide la condición organizacional detrás.
- Sin datos sensibles: los campos de salario, NSS, CURP, domicilio, teléfono, beneficiarios, edad y sexo no existen en el formulario.
- La versión de difusión no imprime nombre, puesto ni turno de la persona, y la fecha sale solo por mes.
- Con TRAMO019 = <15, aviso de redactar el resumen en términos generales.

### 5.6 Respuesta a medidas (P6)

- «No procedente» no se ofrece si CSH_MED_FUNDAMENTO cita una obligación del RFSST, de una NOM, de la LFT o de las disposiciones de bipedestación (catálogo de fundamentos marcados como obligatorios).
- El motivo es obligatorio en «Alternativa equivalente» y en «No procedente».
- «Aceptada» y «Alternativa» exigen acción, responsable y fecha de término, y crean la acción en el programa de la NOM-030.

### 5.7 Capacitación

- El programa incluye siempre los ocho temas del 10.2 e integra a todas las personas integrantes vigentes.
- Si una persona va a participar en un recorrido sin haber concluido la inducción, el sistema avisa (sin bloquear).

---

## 6. Plazos, periodicidades y alertas

### 6.1 Tabla de plazos (con vigencia; la administra AEXIS)

| Clave | Valor vigente | Unidad de cómputo | Fuente |
|---|---|---|---|
| PLAZO_CSH_CONSTITUCION | 90 | Días naturales desde CENTRO_FECHA_INICIO_OPERACIONES | RFSST 47 |
| PLAZO_CSH_PROGRAMA_CONSTITUCION | 30 | Días naturales desde CSH_ACTA_FECHA (constitución o renovación) | 9.3 |
| PLAZO_CSH_PROGRAMA_ANUAL | 30 | Días naturales desde el 1 de enero | 9.3 |
| PLAZO_CSH_EXTRAORDINARIO | 30 | Días naturales desde el disparador | 9.9 |
| PERIODICIDAD_CSH_RECORRIDO | 3 | Meses calendario (C16) | 9.5 |
| PERIODICIDAD_CSH_SEGUIMIENTO | 3 | Meses calendario (C16) | 9.11 |
| PERIODICIDAD_CSH_CAPACITACION | 12 | Meses calendario (C16) | 5.13 |
| PERIODO_CSH_NOMBRAMIENTO | 24 | Meses calendario (C16) | 9.1 |
| CONSERVACION_CSH | 24 | Meses calendario (C16) | 12.4 |
| VIGENCIA_CSH_DICTAMEN_UV | 24 | Meses calendario (C16) | 11.4 |

La columna «Unidad de cómputo» es un dato de la tabla, no del código. Los cuatro plazos que la norma fija en días (constitución, programa a la constitución, programa anual y recorrido extraordinario) se cuentan en días naturales por decisión del usuario (02/12/2026): son plazos cortos de los que depende el cumplimiento, y contarlos por mes calendario podría alargarlos hasta casi el doble. Las periodicidades se cuentan por mes calendario (6.2).

### 6.2 Regla de mes calendario (C16)

Para una periodicidad de N meses con ancla en una fecha del mes M:
- **Vencimiento:** el último día del mes M + N.
- **Día exacto:** la misma fecha del mes M + N (o el último día del mes, si ese día no existe). Ese día se emite el aviso «vence hoy contado por días». Advierte que, contado por días, el plazo se excede al día siguiente.

Anclas:

| Periodicidad | Ancla |
|---|---|
| Recorrido ordinario | Fecha del último recorrido ordinario cerrado. El primero se ancla en el acta de constitución o de renovación |
| Seguimiento de una medida | Fecha de recepción del acta o de la investigación que la propuso y, después, la del último seguimiento registrado. Se detiene al concluir la medida |
| Capacitación anual | Fecha de la última constancia del curso anual de cada persona. La primera se ancla en la constancia de inducción |
| Periodo de nombramientos | Fecha del acta de constitución o de renovación. CSH_PERIODO_FIN = último día del mes M + 24 |
| Conservación | Fecha de cada documento |
| Dictamen de unidad de verificación | Fecha del dictamen |

**CSH_PERIODO_FIN** se imprime en CSH-1, CSH-3 y CSH-10 como fecha de fin de mes. El aviso del día exacto se envía en la fecha aniversario.

### 6.3 Avisos

| Qué | Cuándo | A quién |
|---|---|---|
| Comisión pendiente en centro nuevo | Al alta del centro; a la mitad del plazo; CSH_ALERTA_DIAS antes; al vencer | RH, Dirección, AEXIS |
| Centro que ya operaba sin comisión | Inmediato; fila N019-01 en «Incumplida» | RH, Dirección, AEXIS |
| Programa anual | CSH_ALERTA_DIAS antes del 1 de enero; al vencer | Coordinador, secretario, RH |
| Recorrido ordinario | CSH_ALERTA_DIAS antes del vencimiento; al iniciar el mes de vencimiento; día exacto; cada mes si se vence | Integrantes convocados, RH, AEXIS |
| Recorrido extraordinario | Al abrirse; a la mitad; CSH_ALERTA_DIAS antes; al vencer | Todos los integrantes, RH, AEXIS |
| Medida sin respuesta | Al vencer CSH_DIAS_RESPUESTA_MEDIDAS | RH, Dirección |
| Seguimiento de medidas | Igual que el recorrido ordinario | Coordinador, secretario |
| Inducción | Inmediato al alta del integrante; cada semana hasta concluir | Persona integrante, RH |
| Capacitación anual | Igual que el recorrido ordinario | Persona integrante, RH |
| Fin del periodo | CSH_ALERTA_DIAS antes; al iniciar el mes; día exacto; cada mes si se vence | RH, coordinador, AEXIS |
| Sustitución | Al ocurrir el evento; al vencer CSH_DIAS_SUSTITUCION | RH, coordinador |
| Ajuste de tramo | Al cambiar TRAMO019 a «≥15»; al vencer CSH_DIAS_AJUSTE_TRAMO | RH, AEXIS |
| Canalización | Al vencer CSH_HORAS_CANALIZACION sin registro | Integrante que recibió, RH |
| Investigación | Al vencer CSH_DIAS_INVESTIGACION | Coordinador, secretario |
| Difusión | Si un evento que exige aviso no tiene CSH_DIFUSION en CSH_ALERTA_DIAS | RH |
| Constancia sin acuse | CSH_ALERTA_DIAS después de emitida | Persona integrante |
| Reporte de falla de asiento sin transmitir | CSH_ALERTA_DIAS después de recibido | Coordinador, secretario |

Los avisos a personas trabajadoras se envían dentro de su turno. Los avisos a RH, Dirección y AEXIS siguen la regla general de notificaciones de Axia Plataforma.

---

## 7. Plan anual de cumplimiento (encargo del 02/12/2026)

El plan es común a todo el software y lo diseña Axia Plataforma. Esta sección define qué aporta la NOM-019.

### 7.1 Reglas

1. Entran al plan las filas N019 del centro en estado Pendiente, Por determinar, Vencida, Incumplida o Declarada sin evidencia, además del ajuste por cambio de tramo.
2. **No entran las periodicidades que se cumplen en tiempo.** Los recorridos, el seguimiento y la capacitación se programan en su calendario (3.5 y 3.9). Solo entran al plan si se vencen.
3. El cliente elige libremente el mes de regularización de cada pendiente.
4. Si el mes elegido rebasa el plazo normativo de la tabla 7.2, el sistema advierte sin bloquear: «El mes elegido rebasa el plazo que fija la norma; mientras tanto hay incumplimiento sancionable».
5. El plan no cambia el estado de la fila ni detiene los avisos de la sección 6.3. La fila solo pasa a «Cumple» con evidencia vigente.
6. El plan es interno y no se imprime en ningún documento de la NOM-019 ni en EXP-019.

### 7.2 Pendientes de la NOM-019 y referencia para la advertencia

| Fila | Pendiente | Referencia para advertir |
|---|---|---|
| N019-01 / N019-02 | Constituir la comisión | Centro nuevo: CENTRO_FECHA_INICIO_OPERACIONES + PLAZO_CSH_CONSTITUCION. Centro que ya operaba: incumplimiento vigente desde la contratación; cualquier mes genera la advertencia |
| N019-04 | Solicitud de designación | La misma de N019-01 |
| N019-05 / N019-06 | Integración o acta incompleta, vacante sin cubrir | Vigente desde el evento: cualquier mes genera la advertencia. El plazo interno CSH_DIAS_SUSTITUCION se muestra como referencia |
| Ajuste de tramo | Reintegrar con coordinador, secretario y vocales al llegar a 15 | La NOM no fija plazo. Se advierte contra el plazo interno CSH_DIAS_AJUSTE_TRAMO (se conserva por C18), aclarando que la integración no corresponde al tramo desde la fecha del cambio |
| N019-09 | Renovación del periodo | CSH_PERIODO_FIN |
| N019-10 | Programa anual | El plazo de 6.1 que corresponda |
| N019-11 | Recorrido ordinario vencido | Vencimiento por mes calendario (6.2) |
| N019-12 | Recorrido extraordinario vencido | Disparador + PLAZO_CSH_EXTRAORDINARIO |
| N019-15 | Respuesta o seguimiento vencido | CSH_DIAS_RESPUESTA_MEDIDAS (interno) o vencimiento del seguimiento (6.2) |
| N019-16 | Difusión pendiente | La NOM no fija plazo; cualquier mes posterior al evento genera la advertencia |
| N019-17 / N019-18 | Capacitación anual vencida; inducción pendiente | Vencimiento por mes calendario; la inducción es inmediata (10.3), así que cualquier mes genera la advertencia |
| N019-21, N019-19 | Facilidades no acreditadas | Vigente; cualquier mes genera la advertencia |
| N019-25 | Dictamen de unidad de verificación vencido (opcional) | No genera advertencia: es estratégico |

---

## 8. Medidas y conexión con la NOM-030

- Cada recomendación confirmada en CSH-5, cada medida de CSH-6 y cada reporte de falla de asiento o de área de descanso transmitido (3.13.1) crea una fila de CSH_MEDIDA.
- La respuesta «Aceptada» o «Alternativa» crea una acción en el programa de la NOM-030 (filas ACC_*), con origen «Comisión» (encargo a la NOM-030). La acción y la medida comparten responsable, fechas, evidencia y estado.
- Los hallazgos de cada acta quedan disponibles como insumo del inciso a) de la siguiente versión del diagnóstico de la NOM-030.
- El acuse de recepción del diagnóstico y del programa de la NOM-030 por la comisión lo genera la NOM-030 (bloque de acuses). Este módulo solo aporta CSH_INTEGRANTES, de donde se derivan CSH_INTEGRANTE_NOMBRE y CSH_INTEGRANTE_REPRESENTACION.

---

## 9. Investigaciones e INC-1

- **Apertura.** Cada INC-1 de Axia RH abre una investigación en el centro del evento. Solo se copian: fecha, hora, lugar, actividad, nombre, puesto, área, turno y antigüedad en el puesto.
- **Recorrido extraordinario automático.** El evento de resultado del riesgo de trabajo (encargo a Axia RH) con incapacidad permanente o defunción abre un recorrido extraordinario.
- **Información de la Empresa (5.9).** La solicitud llega a RH como tarea. La entrega se registra con fecha y acuse de la comisión.
- **Sin Axia RH.** La investigación se abre a mano. El sistema pide los mismos datos mínimos.

---

## 10. Difusión

| Aviso | Se genera | Contenido |
|---|---|---|
| CSH-8 a | Al firmarse CSH-3 y en cada actualización | Relación de integrantes con puesto, turno y área |
| CSH-8 b | Al cerrar una investigación | Versión sin identificación de la persona |
| CSH-8 c | Al cerrar un recorrido con medidas | Medidas propuestas |

- Se publican en la plataforma y como PDF para LUGARES_PUBLICACION, con registro de publicación: fecha, lugares y fotografía opcional.
- Todos llevan CSH_QR_REPORTE.

---

## 11. Capacitación (interfaz con Axia CYA)

- **Inducción.** El alta de una persona en CSH_INTEGRANTES asigna el curso de inducción (10.2 a a d). La constancia de Axia CYA llena CSH_INT_INDUCCION_FECHA.
- **Programa anual (CSH-7).** Asigna el curso anual (10.2 a a h).
- **Temas e) y f).** Los imparte AEXIS con contenido derivado de las NOMs activas del centro (CSH_CAP_NOMS_CENTRO). Se registran como sesión en el calendario.
- **Evidencia.** Las constancias son la evidencia de N019-17 y N019-18. La DC-3 es opcional y la decide Axia CYA.

---

## 12. Reportes y canalización (NOM-035, 6.4 y 6.5)

- Un integrante que reciba un reporte de violencia laboral, de prácticas contrarias al entorno favorable o de un acontecimiento traumático severo usa «Canalizar».
- El contenido va directo a COMPLIANCE_MEDIO_QUEJAS (6.4) o al responsable de la NOM-035 (6.5). En la comisión solo quedan CSH_CANALIZACION (folio, tipo y fechas).
- Si pasa CSH_HORAS_CANALIZACION sin registro, se envía el aviso de la sección 6.3.
- Los reportes por QR de ese tipo siguen el mismo camino sin pasar por la comisión.

---

## 13. Documentos

### 13.1 Catálogo

| Clave | Documento | Variantes | Se genera | Membrete | Conservación |
|---|---|---|---|---|---|
| CSH-1 | Solicitud de designación | A sindicato / B convocatoria con constancia de publicación | CSH_SOLICITUD | No | CONSERVACION_CSH, y mientras esté vigente el acta que originó |
| CSH-2 | Acta de designación obrera | A asamblea / B firmas | CSH_DESIGNACION | No | Igual |
| CSH-3 | Acta de constitución, actualización o renovación | Por CSH_TIPO_ACTA y TRAMO019 | CSH_ACTA | No | Mientras esté vigente y CONSERVACION_CSH después |
| CSH-4 | Programa anual de recorridos | Versiones por CSH_PROG_VERSION | Calendario | No | CONSERVACION_CSH |
| CSH-5 | Acta de recorrido | Ordinario / extraordinario | Recorrido guiado | No | CONSERVACION_CSH |
| CSH-6 | Investigación | Accidente / enfermedad / incidente | Investigación guiada | No | CONSERVACION_CSH |
| CSH-7 | Programa anual de capacitación | — | Capacitación | No | CONSERVACION_CSH |
| CSH-8 | Avisos de difusión | a / b / c | Difusión | No | CONSERVACION_CSH |
| CSH-9 | Respuesta a medidas | Por origen | Medidas | No | CONSERVACION_CSH |
| CSH-10 | Nombramiento / constancia de integración | A Empresa / B personas trabajadoras | CSH-3 firmada | **EMPRESA_MEMBRETE** | Mientras esté vigente y CONSERVACION_CSH después |
| EXP-019 | Índice del expediente | — | A petición | No | No se conserva; se genera cada vez |

La conservación es mínima. El sistema no borra automáticamente: marca como «Conservación cumplida» y deja la depuración a decisión de la Empresa.

### 13.2 Orden de EXP-019

1. Actas CSH-3.
2. CSH-1 y CSH-2 u oficio sindical.
3. CSH-4 vigente y su acuse.
4. Relación de recorridos y actas CSH-5.
5. Acuse del diagnóstico de la NOM-030.
6. CSH-6.
7. CSH-9 y su seguimiento.
8. CSH-8.
9. CSH-7 y constancias.
10. Facilidades (acuerdo SÉPTIMO de CSH-3).

El periodo por omisión es el ejercicio en curso y el anterior (8.3 i), y se puede ampliar.

### 13.3 Firmas (encargo a Axia Plataforma, firma electrónica)

- **Personas integrantes y mesa:** FES.
- **Representante de la Empresa:** e.firma o FES institucional.
- **Papel como respaldo:** si CSH_MODO_CAPTURA = Papel, se imprime y se sube firmado.
- **Varios firmantes por documento,** en cualquier orden.
- **Si el representante también es integrante,** firma una sola vez.
- **CSH-2 nunca pide firma de la Empresa.**

---

## 14. Privacidad y accesos

| Perfil | Ve | Hace |
|---|---|---|
| Administración AEXIS / Consultoría AEXIS | Todo el módulo de sus clientes | Configura, abre eventos, revisa, asesora |
| RH (Empresa) | Todo el módulo del centro, salvo el contenido de las canalizaciones | Abre solicitudes y actas, entrega información (5.9), publica avisos |
| Dirección (Empresa) | Tablero, documentos y medidas | Responde medidas (CSH-9), firma como representante si lo es |
| INTEGRANTE_CSH — coordinador | Expediente de su comisión; NOMs del centro; diagnóstico y programa de la NOM-030; medidas; investigaciones (versión completa) | Programa, abre recorridos e investigaciones, entrega actas, propone capacitación, canaliza |
| INTEGRANTE_CSH — secretario | Igual | Convoca, integra actas y capacitación, recaba firmas, custodia el expediente, canaliza |
| INTEGRANTE_CSH — vocal / integrante (<15) | Igual | Captura hallazgos, revisa actas, participa en investigaciones, canaliza |
| ASESOR_CSH | Todo el expediente de la comisión | Comenta; sin firma ni voto |
| Mesa de designación (temporal) | Solo el evento de designación y la relación de personas del centro | Captura asistencia, firmas, votos y resultado |
| Persona trabajadora (QR) | Solo el formulario | Envía reportes |

**Ningún perfil de la comisión ve:** salarios, expediente laboral, datos clínicos, resultados individuales de la NOM-035, contenido de las canalizaciones ni información de otros centros. Los accesos a investigaciones quedan en bitácora.

---

## 15. Matriz de obligaciones (carga inicial)

Las filas N019-01 a N019-27 son las de «NOM-019 - Diagnóstico y diseño», apartado 5, con estos cambios por C16:

| Fila | Cambio |
|---|---|
| N019-09 | Periodicidad: PERIODO_CSH_NOMBRAMIENTO por mes calendario; aviso el día exacto |
| N019-11 | Periodicidad: PERIODICIDAD_CSH_RECORRIDO por mes calendario desde el último recorrido; ya no «por trimestre calendario» |
| N019-15 | Seguimiento: PERIODICIDAD_CSH_SEGUIMIENTO por mes calendario |
| N019-17 | Capacitación: PERIODICIDAD_CSH_CAPACITACION por mes calendario por persona |
| N019-25 | Vigencia: VIGENCIA_CSH_DICTAMEN_UV por mes calendario |

Las filas N019-02, N019-10 y N019-12 conservan su cómputo en días naturales (6.1). Ver también la sección 7 para su entrada al plan anual.

---

## 16. Diccionario de variables

### 16.1 Reutilizadas (Axia RH y base común)

PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_ACTIVIDAD, REP_NOMBRE, HAY_BIPEDESTACION, PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO, CENTRO_DESCANSO_BIPEDESTACION, CENTRO_DESCANSO_UBICACION (Axia RH, 03/12/2026), CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_ESTADO, CENTRO_MUNICIPIO_ESTADO, CENTRO_REGISTRO_PATRONAL, CENTRO_PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, LUGARES_PUBLICACION, SINDICATO, SINDICATO_NOMBRE, SINDICATO_REPRESENTANTE, DESIGNACION_OBRERA, CLASIFICACION, PUESTO, AREA, JORNADA_ID, TRAB_NOMBRE, TRAB_EMAIL, TRAB_TELEFONO, TELETRABAJO, INC-1, LUGAR_FIRMA, FECHA_FIRMA.

Ninguna variable de este módulo usa AUTORIDAD_INSPECCION ni NUM_REPRESENTANTES_POR_PARTE ni REPRESENTANTES_SUPLENTES.

### 16.2 De otras líneas de Axia NOMs

NOM030_DIAG_FECHA, RESPONSABLES_NOMS, NOM030_RI_PUESTOS_AVISO, programa de la NOM-030 (filas ACC_*), COMPLIANCE_MEDIO_QUEJAS (Axia Compliance, provisional), responsable de la NOM-035, UMBRALES_NOM, MATRIZ_OBLIGACIONES, motor de aplicabilidad (NOMs activas del centro).

### 16.3 Del módulo

Definición completa (nivel, tipo y validación) en el apartado «Impacto en el sistema» de cada documento de diseño:

| Grupo | Variables | Documento |
|---|---|---|
| Sistema y configuración | TRAMO019, CSH_REPRESENTANTES_POR_PARTE, CSH_COMISIONES, CSH_INTEGRANTES, CSH_ASESOR_EXTERNO, CSH_CAP_RESPONSABLE, CSH_PLATAFORMA, CSH_ALERTA_DIAS, CSH_DIAS_AJUSTE_TRAMO, CSH_DIAS_SUSTITUCION, CSH_DIAS_RESPUESTA_MEDIDAS, CSH_HORAS_CANALIZACION, CSH_DIAS_PUBLICACION_CONVOCATORIA, CSH_DIAS_INVESTIGACION, CSH_CAP_DURACION, CSH_INTEGRANTE_CONTACTO, CSH_MODO_CAPTURA, CSH_CAL_MODO, CSH_CARGO_OBRERO, CSH_PERIODO_NUM, CSH_PERIODO_INICIO, CSH_PERIODO_FIN | Diagnóstico y diseño (10); Comisión en la plataforma (9); Modelos de integración |
| Eventos | CSH_SOLICITUD, CSH_DESIGNACION, CSH_ACTA, CSH_CONSTANCIA, CSH_PROGRAMA, CSH_RECORRIDO, CSH_MEDIDA, CSH_INVESTIGACION, CSH_CAPACITACION, CSH_DIFUSION, CSH_REPORTE, CSH_CANALIZACION, CSH_SUSTITUCION | Diagnóstico y diseño (10) |
| CSH-1 a CSH-3 | CSH_MOTIVO_SOLICITUD … CSH_ASESOR_RAZON_SOCIAL | Modelos de integración, «Impacto en el sistema» |
| CSH-4 a CSH-9, EXP-019 | CSH_PROG_* … EXP_* | Modelos de operación, «Impacto en el sistema» |
| CSH-10 | EMPRESA_MEMBRETE (provisional), CSH_CONSTANCIA_FOLIO, CSH_CONSTANCIA_ACUSE_FECHA, CSH_CONSTANCIA_ESTADO, CSH_INT_*, CSH_INT_SUPLE_CARGO | Modelo de nombramiento y constancia |
| Calendario | CSH_REC_HORA_PROG, CSH_REC_DURACION_EST, CSH_REC_CONVOCADOS, CSH_PROG_BITACORA, CSH_PROG_VERSION, CSH_CAL_RESPUESTA | Comisión en la plataforma (9) |
| Catálogos de plataforma | CSH_PUNTOS_VERIFICACION, CSH_INV_CLASIF_CATEGORIA (categorías de la Guía de referencia I), CSH_CAUSAS_NO_ADMITIDAS (nuevo; textos de culpa individual), catálogo de fundamentos obligatorios para P6 (marca en MATRIZ_OBLIGACIONES) | Modelos de operación; esta especificación |
| Tabla de plazos | Claves de la sección 6.1 | Esta especificación |
| Trabajo de pie (v1.1) | CSH_REP_TIPO (tipos de 3.11; incluye «Falla de asiento o de área de descanso»), CSH_REP_FALLA (tipo de falla, catálogo de 3.13.1), CSH_REP_DESCARTE_MOTIVO, CSH_MED_ORIGEN (Recorrido / Investigación / Reporte), CSH_RESP_ORIGEN (valor nuevo «Reporte»); derivadas CSH_BIP_FALLAS_ABIERTAS, CSH_BIP_ULTIMA_VERIFICACION y CSH_BIP_HALLAZGOS; filas BIP-1 a BIP-4 del catálogo | Esta especificación (3.13); Modelos de operación (CSH-9) |

### 16.4 Eliminadas (no programar)

- CSH_DISPOSITIVO: sustituida por CSH_MODO_CAPTURA.
- NOMS_DIAS_AJUSTE_TRAMO: descartada por C18.
- Captura provisional de CSH_* en la configuración NOMs del centro: sustituida por CSH_INTEGRANTES.

---

## 17. Dependencias

| Destino | Encargo | Bloquea |
|---|---|---|
| Axia RH | CENTRO_FECHA_INICIO_OPERACIONES; CENTRO_NUM_TURNOS; evento de cambio de CLASIFICACION; evento de resultado del riesgo de trabajo ligado a INC-1; SINDICATO por centro (si aplica); RIT, art. 11 (el 54.2 quedó resuelto en el RIT v1.9); nota del criterio de comisiones (C3); EMPRESA_MEMBRETE | No. Mientras tanto, captura provisional en la configuración NOMs y apertura manual del extraordinario |
| Axia Plataforma | Firma de CSH-1 a CSH-10 con varios firmantes y acuse; calendario común; perfiles INTEGRANTE_CSH y ASESOR_CSH; notificaciones dentro del turno; captura móvil sin conexión; QR; asistente con IA; hoja membretada; plan anual de cumplimiento | Firma y perfiles: sí, para operar en la plataforma (sin ellos, solo papel). Los demás no |
| NOM-030 | Origen «Comisión» en ACC_*; derivación de CSH_* | No |
| NOM-035 | Recepción de canalizaciones del 6.5; redacción de D02 | No |
| Axia Compliance | Recepción de canalizaciones del 6.4 en COMPLIANCE_MEDIO_QUEJAS | No (sin él, la canalización va a RH con aviso) |
| Axia CYA | Cursos de inducción y anual; cápsulas | No (sin ellos, CSH-7 se imparte presencial y se cargan constancias) |
| Ficha de trabajo de pie (Axia NOMs) | Lee CSH_BIP_FALLAS_ABIERTAS, CSH_BIP_ULTIMA_VERIFICACION y CSH_BIP_HALLAZGOS para su punto 5 | No |
| Catálogo CSH_PUNTOS_VERIFICACION | Carga inicial con las NOMs del grupo A del mapa; crece con cada NOM | No (sin él, la lista solo trae pendientes, diagnóstico y puntos libres) |

---

## 18. Pendientes que no bloquean

1. No verificado: vigencia y dirección de las herramientas informáticas de la STPS del 9.7 y 9.8. Ningún texto las cita.
2. Fase 3 del calendario (conexión de cuenta) y asistente con IA: se programan después.

---

## 19. Textos de los documentos

Se programan **literalmente** desde los modelos aprobados, sin corregir la redacción:

| Documentos | Fuente |
|---|---|
| CSH-1, CSH-2, CSH-3 | «NOM-019 - Modelos de integración de la comisión» |
| CSH-4 a CSH-9, EXP-019 | «NOM-019 - Modelos de operación de la comisión» |
| CSH-10 | «NOM-019 - Modelo de nombramiento y constancia de integrante» |

Para el repositorio: el Cerebro copia esos tres documentos junto con esta especificación, como anexos de textos.

---

## 20. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro nuevo de 8 personas, sin sindicato, alta el 10/03 | TRAMO019 = <15; N019-02 vence a los 90 días naturales; avisos a la mitad, CSH_ALERTA_DIAS antes y al vencer; CSH-1 B ofrece las dos vías |
| 2 | Convocatoria por asamblea con 5 asistentes de 12 | CSH-2 A se emite con los números; CSH_MAYORIA = No; alerta a RH y AEXIS; el acta no imprime ninguna marca |
| 3 | Designación por firmas: candidata A con 7 de 12, candidata B con 5 de 12 | Solo A queda designada; B no |
| 4 | Candidatura de una persona de confianza o en teletrabajo total | No aparece como candidata elegible; sí puede votar o firmar |
| 5 | Intento de emitir CSH-3 sin acuse de CSH-1 | Bloqueado (N019-04) |
| 6 | Acta con 2 representantes de la Empresa y 1 obrero | Bloqueada por paridad |
| 7 | Constitución el 15/05/2026 | CSH_PERIODO_FIN = 31/05/2028; aviso «vence hoy contado por días» el 15/05/2028; primer recorrido ordinario vence el 31/08/2026, con aviso del día exacto el 15/08/2026 |
| 8 | Último recorrido el 31/01; se programa el siguiente el 30/05 | El programa no se presenta: vence el 30/04 |
| 9 | Centro que pasa de 14 a 16 | Estado «Integración por ajustar»; alerta; plazo interno CSH_DIAS_AJUSTE_TRAMO; entra al plan anual con advertencia contra el plazo interno |
| 10 | El cliente pone en el plan anual la constitución de un centro nuevo en un mes posterior a los 90 días | Advertencia sin bloqueo; la fila sigue «Pendiente» y los avisos continúan |
| 11 | INC-1 con incapacidad permanente | Investigación abierta y recorrido extraordinario con vencimiento a los 30 días naturales |
| 12 | Investigación con única causa de fondo «negligencia» | No se cierra; el sistema pide la condición organizacional |
| 13 | Medida con fundamento en una NOM | La Empresa no ve «No procedente»; «Alternativa» exige motivo |
| 14 | Medida aceptada | Aparece en el programa de la NOM-030 con origen «Comisión»; el siguiente CSH-5 la muestra en el inciso k) |
| 15 | Integrante que pasa a confianza | Estado «Integración incompleta»; CSH-10 de esa persona pasa a «No vigente»; se abre CSH_SOLICITUD por vacante |
| 16 | Reporte por QR de violencia laboral | Va a COMPLIANCE_MEDIO_QUEJAS; la comisión solo ve folio y fecha |
| 17 | Recorrido programado fuera del turno de un convocado | Aviso y confirmación; la invitación llega dentro del turno de la persona |
| 18 | Empresa sin EMPRESA_MEMBRETE cargado | CSH-10 sale en hoja blanca y RH recibe aviso |
| 19 | Centro de 9 personas: aviso CSH-8 b | Aviso de redactar en términos generales; el PDF no lleva nombre, puesto ni turno, y la fecha sale solo por mes |
| 20 | Generar EXP-019 | PDF en el orden de 13.2, con la relación de recorridos y sus acuses |
| 21 | Centro sin puestos de pie (HAY_BIPEDESTACION = No) | El formulario QR no ofrece «Falla de asiento o de área de descanso» y la lista del recorrido no trae BIP-1 a BIP-4 |
| 22 | Persona trabajadora reporta por QR una silla con el respaldo roto | Llega a la bandeja; un integrante lo confirma; se crea CSH_MEDIDA con origen «Reporte», prioridad Alta y fundamento obligatorio; la Empresa no ve «No procedente» en CSH-9 |
| 23 | Reporte de falla sin confirmar después de CSH_ALERTA_DIAS | Aviso al coordinador y al secretario |
| 24 | Recorrido el 15/02/2027 en un centro con puestos de pie sin asiento en el puesto | La lista trae BIP-2 y BIP-3, pero no BIP-4 (vigente desde el 03/03/2027); si el puesto tiene asiento, trae BIP-1 |
