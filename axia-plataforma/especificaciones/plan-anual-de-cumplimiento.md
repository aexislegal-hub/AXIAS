# AXIA PLATAFORMA — Plan anual de cumplimiento

Especificación para programación · versión 1.9 · 27/12/2026 · Cerebro de Axia Plataforma. Aprobaciones provisionales hasta la revisión final del usuario.

**Cambios de la v1.9 (27/12/2026, PL-60 y PL-63 de Axia Compliance):** filas de investigación y de riesgos psicosociales; la capacitación de TI la programa Axia CYA (2.2).

**Cambios de la v1.8 (21/12/2026, encargo de Axia RH):** fila RH-CGA-{centro}, cuadro general de antigüedades (2.2).

**Cambios de la v1.7 (21/12/2026, encargos de Axia RH y Axia REPSE):** RH-REPSE-REN entra al abrir la ventana de renovación y vence a su cierre; PAC_ID de Axia REPSE de su base común (2.2).

**Cambios de la v1.6 (19/12/2026, tarde, encargo de Axia RH):** las 8 filas de Axia RH (2.2).

**Cambios de la v1.5 (19/12/2026, encargos de Axia Compliance y Axia REPSE):** lo que entra de Axia Compliance y de Axia REPSE (2.2).

**Cambios de la v1.4 (14/12/2026, revisión de la corrida 5, A4.27 de Axia CYA):** el paso a «No aplica» guarda su motivo en la bitácora, en todas las líneas (1, regla 4).

**Cambios de la v1.3 (09/12/2026, revisión de la corrida 4):**
- responsables de los avisos (5; A1.3);
- fecha de corte del resumen (4.5; A1.4);
- mes en que se regulariza una obligación (4.2; A1.5);
- cifras del corte mensual para líneas sin gráfica de cumplimiento (10; N4.8).

**Cambios de la v1.2 (07/12/2026):** entran las ocho obligaciones de Axia CYA (2.2); el identificador de cada obligación es PAC_ID.

**Cambios de la v1.1 (07/12/2026, decisión del usuario):** «Resumen para juntas» (4.5): reporte visual de uso interno, con gráficas, porcentajes y datos concretos para decidir, que sí se imprime y se descarga. La regla 5 y la sección 0 se ajustan; se agregan PAC_CORTE_MENSUAL y PAC_RESUMEN_GENERADO. El usuario aprobó además los colores del calendario, el texto de la advertencia por plazo interno y los meses elegibles (sección 1, regla 1).

**Origen:** encargo de Axia NOMs del 02/12/2026 («Plan anual de cumplimiento, común a todo el software», decisión del usuario) y NOM-030 punto (6). **Fuentes de la línea:** NOM-030, sección 7 (reglas comunes de Axia NOMs y dueña de la matriz); NOM-019, sección 7; NOM-035, sección 8; NOM-017, sección 7; «Corrida 1 — Experiencia de Axia NOMs», 3.8. **Reglas generales que aplican:** reglas de pantallas y documentos v1.3 (semáforo 3; panel 4.1; tablero 4.2; bandeja 4.7; asistente 4.5; avisos dentro del turno 4.16); usuarios y perfiles v1.4 (matriz 5; bitácora 19). **Componente relacionado:** calendario común v1.0 (mismo control de arrastrar y soltar).

---

## 0. Qué es y qué no es

El plan anual es una herramienta **interna de gestión**: el cliente decide en qué mes va a regularizar cada pendiente de las líneas que contrató y la plataforma le recuerda su propio plan.

| Es | No es |
|---|---|
| Una agenda de regularización, por mes, con avisos | Una prórroga, ni un programa que se presente a la autoridad |
| Visible dentro de la plataforma y en el «Resumen para juntas» de uso interno (4.5) | Un documento de ninguna línea: no entra a ningún expediente (EXP-019, EXP-030, EXP-035, expediente único de Axia CYA, etc.) ni a documentos para la autoridad |
| Un dato más de cada obligación (su mes) | Un estado: no cambia el semáforo de la obligación ni detiene sus avisos |

**Diagnóstico jurídico (hallazgo).** Ninguna norma reconoce efectos a un plan interno de regularización: mientras la obligación no se cumpla, el incumplimiento existe y es sancionable aunque el mes elegido no haya llegado. Por eso la regla de oro de esta especificación es que la obligación solo pasa a «Cumple» con evidencia vigente (decisión del usuario del 02/12/2026; el riesgo ya se explicó a Axia NOMs y el usuario lo aceptó).

---

## 1. Reglas (decididas por el usuario el 02/12/2026; comunes a todas las líneas)

1. **Mes libre.** El cliente elige libremente el mes de regularización de cada pendiente (PAC_MES). Solo se pueden elegir el mes en curso y los siguientes, hasta diciembre del año siguiente: el pasado no se planea.
2. **Advertencia sin bloqueo.** Si el mes elegido rebasa la referencia que fija la línea para esa obligación (sección 3), el sistema advierte en ámbar y deja guardar.
3. **El plan no cambia el estado.** La obligación conserva su estado y su color del semáforo; sus avisos de vencimiento siguen saliendo como si el plan no existiera.
4. **Solo con evidencia.** La obligación sale del plan cuando pasa a «Cumple» con evidencia vigente, o a «No aplica». Todo paso a «No aplica», manual o por un evento, queda en la bitácora ligado a la fila: PAC_ID, fecha, usuario o evento, y motivo (14/12/2026).
5. **Interno.** No entra a expedientes, reportes para la autoridad ni documentos de ninguna línea. La única salida impresa o descargable es el «Resumen para juntas» (4.5), de uso interno (decisión del usuario del 07/12/2026).
6. **Cada línea decide qué entra y su referencia** (sección 2 y 3). La plataforma decide la vista, los avisos y los permisos.

---

## 2. Qué entra al plan

### 2.1 Regla general

Entra toda obligación que una línea declare **regularizable** y que esté en un estado ámbar o rojo del semáforo (Pendiente, Por determinar, Declarada sin evidencia, Vencida, Incumplida o el equivalente que la línea asigne). Sale al pasar a verde o a gris.

### 2.2 Lo que cada línea ya definió o debe definir

| Línea | Entra | No entra | Estado |
|---|---|---|---|
| Axia NOMs | Filas de la instancia de la matriz de cada centro (de cualquier NOM) en los estados de 2.1; ajustes por cambio de tramo (TRAMO030, TRAMO504, TRAMO019, cambio de tramo de la NOM-035 y los que creen las demás NOMs) | Periodicidades que se cumplen a tiempo (recorridos, seguimiento y capacitación se programan en el calendario); acciones de los programas (se reprograman en su programa o en el informe anual); canalizaciones y valoraciones de la NOM-035 (inmediatas, datos sensibles); filas estratégicas, opcionales y de buena práctica | Definido (NOM-030 §7, NOM-019 §7, NOM-035 §8, NOM-017 §7) |
| Axia Compliance (19/12/2026) | Categoría «Canal y protocolo»: CMP-CP-01 a CMP-CP-08 (especificación del canal v1.1, sección 8). Categoría «Comité de Integridad»: CMP-CI-01 a CMP-CI-04 (especificación del Comité, sección 8). Política de TI: revisión cada COMPLIANCE_TIC_REVISION_MESES meses; su capacitación (CMP-TI-04) la programa Axia CYA y no se repite aquí (27/12/2026). Investigación: CMP-IV-01 a CMP-IV-05. Riesgos psicosociales: CMP-PO-01 a CMP-PO-05. Las demás políticas, con las filas de la sección 8 de su especificación. Todas con su evidencia, su referencia y la misma gráfica de cumplimiento (reglas 4.3) | Los folios del canal y los expedientes | Definido. Las filas de la matriz de NOMs que resuelve Compliance (N035-01, 08, 14) siguen entrando por Axia NOMs |
| Axia REPSE (19/12/2026; 21/12/2026: los PAC_ID de `axia-repse/especificaciones/00-base-comun-axia-repse.md`, 10, mandan) | REPSE-ICSOE, REPSE-SISUB, REPSE-ICSOEACT, corrección a requerimiento y REPSE-PAQ (corte F4, VI.7); revisión mensual del registro y ventana de renovación (corte F1). Cada fila con PAC_ID y la referencia «plazo normativo» o «plazo interno» | Lo que la línea excluya | Definido |
| Axia RH (19/12/2026; 21/12/2026) | Las 9 filas de `axia-rh/especificaciones/parametros/plan-anual-axia-rh.md`, sección 2, sin cambios: RH-RIT-DEP, RH-RIT-ACT, RH-RIT-DIF, RH-CONT, RH-PTU-COM, RH-PTU-ENT, RH-PTU-PROY, RH-CGA-{centro} (archivo v1.2; sale al publicarse el primer cuadro del centro; la actualización anual no entra) y RH-REPSE-REN (esta última solo sin Axia REPSE contratada; desde el 21/12/2026 entra al abrir la ventana de renovación, día 1 del tercer mes anterior al mes de REPSE_VIGENCIA, y su plazo es el cierre de la ventana, último día del mes anterior, no el vencimiento; archivo v1.1) | Los pagos a cada persona. El registro de jornada entra por Axia Compliance (CMP-RJ); con Axia REPSE contratada, la renovación del registro entra por Axia REPSE | Definido |
| Axia CYA | Ocho obligaciones: integrar la Comisión, firmar el DC-1, aprobar el primer plan del centro, aprobar el plan sucesor, incluir puestos sin cursos, entregar constancias DC-3, presentar en el SIRCE y aprobar la DNC (esta última solo si la empresa no tiene Axia NOMs, porque ahí ya entra como N035-16) | Periodicidades a tiempo (sesiones, cursos, recordatorios), controles internos sin fuente legal (F-5, alertas de cursos, faltas), capacitación por NOM vencida de una persona | **Definido** (`axia-cya/especificaciones/Plan anual y conservación - Axia CYA.md`, sección 1, aprobado por el usuario el 07/12/2026) |

### 2.3 Lo que entrega la línea por cada obligación regularizable (contrato)

| Dato | Para qué |
|---|---|
| Identificador estable de la obligación (PAC_ID; en Axia NOMs, la fila de la instancia por centro; en Axia CYA, claves como CYA-DC1 o CYA-PPC-PRIMER-{centro}) | El mes se guarda contra él |
| Línea y categoría (en Axia NOMs, la NOM) | Ícono, filtros y agrupación |
| Centro de trabajo, o «Toda la empresa» | Filtro por centro |
| Título con verbo («Constituye la comisión de seguridad e higiene») | Lo que se lee en la tarjeta |
| Estado y su color del semáforo | Se muestra tal cual; el plan no lo cambia |
| Referencia para advertir (tipo y, si la hay, fecha) — sección 3 | Cálculo de la advertencia |
| Acción «Resolver» (paso exacto que la resuelve) | Botón de la tarjeta |
| Responsables (función o perfil que recibe los avisos del mes) | Avisos de la sección 5; si la línea no lo dice, el Administrador de la Empresa |

---

## 3. Referencia para advertir

La calcula la línea (cada módulo con su tabla de plazos, con vigencia y unidad de cómputo); el plan solo la compara con el mes elegido.

| Tipo (PAC_REFERENCIA_TIPO) | Cuándo | Advertencia (PAC_ADVERTENCIA) | Texto en pantalla |
|---|---|---|---|
| Plazo normativo | La norma o la ley fija una fecha (constitución de la comisión, vencimiento por mes calendario, disparador + plazo, inicio de trabajos del contratista, entrada en vigor de una disposición) | Sí, si el mes elegido es **posterior** al mes de la fecha. Si es el mismo mes, no hay advertencia; la tarjeta dice «Antes del [día]» | «El mes elegido rebasa el plazo que fija la norma; mientras tanto hay incumplimiento sancionable» (texto de Axia NOMs) |
| Vigente | La obligación ya es exigible (centro sin responsable, sin diagnóstico, sin procedimiento) | Sí, en cualquier mes | El mismo texto |
| Plazo interno | La norma no fija plazo y la línea usa uno propio (NOM030_DIAS_AJUSTE_TRAMO, CSH_DIAS_AJUSTE_TRAMO, NOM035_DIAS_AJUSTE_TRAMO, NOM030_DIAS_COMUNICACION, NOM017_DIAS_COMUNICACION, etc.) | Sí, si el mes elegido es posterior al mes de la fecha | «El mes elegido rebasa el plazo recomendado. La norma no fija plazo, pero mientras tanto la obligación sigue pendiente» |
| Sin plazo | La norma no fija plazo y la línea no usa uno interno, pero la obligación ya nació (difusiones de NOM-019 y NOM-035) | Sí, en cualquier mes posterior al evento | El texto de «Plazo interno» |

- **Decisión de este proyecto:** el texto de Axia NOMs («…plazo que fija la norma…») se usa solo cuando la referencia es normativa o la obligación está vigente. Para un plazo interno sería inexacto decir que lo fija la norma, así que se usa el texto propio. Esto no cambia ninguna regla de Axia NOMs.
- Si un módulo de Axia NOMs no existe todavía, su referencia es «Vigente» (NOM-030, 7.1, regla 7).
- Si la referencia cambia (por ejemplo, cambio de tramo o nueva fecha de inicio de operaciones), la advertencia se recalcula sola.
- Una advertencia no impide guardar ni pide justificación.

---

## 4. Pantalla «Plan anual»

### 4.1 Dónde está

- En el panel general, entre las funciones comunes (reglas 4.1), con todas las líneas.
- En el tablero de cada línea (reglas 4.2) y en «Ver obligaciones» de su gráfica (corrida 1 de Axia NOMs, 3.8): la misma pantalla, filtrada a esa línea y al centro elegido.
- En cada tarjeta de la bandeja (reglas 4.7), la etiqueta «Plan: [mes]» cuando la obligación tiene mes.

### 4.2 Vista principal: línea de tiempo de doce meses

- Selector de año (enero a diciembre). Filtros: línea, centro, categoría, estado y «Solo con advertencia».
- Primera columna **«Sin mes»** con las obligaciones que entraron y no tienen mes; arriba, el contador «N pendientes sin mes».
- Una columna por mes. En cada columna: número de pendientes, cuántas tienen advertencia y cuántas se regularizaron en ese mes.
- **Mes en que se regulariza (09/12/2026, A1.5):** el mes en que la plataforma vio la obligación en verde por primera vez, no la fecha de la evidencia, porque la evidencia puede llevar una fecha anterior a cuando se cargó. La tarjeta regularizada muestra las dos: «Regularizada el [fecha en que quedó en verde]; evidencia del [fecha]».
- **Tarjeta** de cada obligación: ícono de la línea y la categoría, título con verbo, centro, estado con su color, ícono y texto (semáforo 3), «Antes del [día]» si aplica, la advertencia en ámbar con su texto, «Movida N veces» si se reprogramó, y el botón «Resolver».
- **Cambiar el mes:** arrastrar y soltar la tarjeta (mismo control que el calendario común) o el selector de mes de la tarjeta. Ambos guardan al instante y muestran la advertencia si la hay.
- Las obligaciones regularizadas quedan en su mes, plegadas en «Regularizadas (N)», para que el plan muestre el avance.

### 4.3 Vista de lista

La misma información en tabla (obligación, centro, estado, mes, advertencia, «Resolver»), con el mes en un selector. Es la vista por omisión en el celular (reglas 2.8) y la que usan lectores de pantalla.

### 4.4 Armar el plan

- Mientras haya obligaciones sin mes, el tablero de cada línea muestra la tarjeta «Arma tu plan anual» (reglas 4.6).
- «Sugerir meses» propone para cada obligación sin mes: el mes de su referencia si es normativa o interna y aún no pasa; el mes en curso si está vigente o ya pasó. El cliente revisa la propuesta en la vista principal, mueve lo que quiera y confirma con «Guardar plan». Nada se asigna sin esa confirmación.
- La propuesta nunca reparte por carga de trabajo ni prioriza: eso lo decide el cliente.

### 4.5 Resumen para juntas (decisión del usuario del 07/12/2026)

Reporte visual para que la dirección decida en una junta. Se abre con «Resumen para juntas» en la pantalla del plan, se ve en pantalla y se imprime igual que en pantalla, con la impresión del navegador (reglas 1.1). Usa la gráfica de cumplimiento (reglas 4.3) y el motor de gráficas (4.14). Cada gráfica lleva cifras visibles (no solo barras) y cada color va con texto (semáforo 3).

**Antes de generarlo** se eligen: línea o todas, centro o todos, y la fecha de corte: «Hoy» o «Cierre de [mes]» de un mes ya cerrado (09/12/2026, A1.4). Con un cierre de mes, las páginas 1 y 2 salen del corte mensual (PAC_CORTE_MENSUAL). Las páginas 3 y 4 son siempre al día de hoy y lo dicen en su encabezado («Al [fecha de hoy]»), porque el corte no guarda el estado de cada obligación. No se reconstruye el estado de un día pasado. El resumen solo trae las obligaciones de los módulos que el usuario puede ver.

**Página 1 — Cómo estamos**
- Porcentaje de cumplimiento en anillo (cálculo de reglas 4.3), con la variación contra el mes anterior y contra el inicio del año (de PAC_CORTE_MENSUAL).
- Línea del porcentaje en los últimos doce meses.
- Cinco cifras grandes: pendientes; en rojo (incumplimiento); con advertencia (mes planeado posterior al plazo); sin mes; con mes del plan vencido.
- Porcentaje por línea y, dentro de cada línea, por categoría (en Axia NOMs, por NOM), en barras ordenadas de menor a mayor cumplimiento.

**Página 2 — Cómo va el plan**
- Barras por mes del año: obligaciones planeadas y regularizadas.
- **Cumplimiento del plan:** de lo que se planeó para los meses ya cerrados, qué porcentaje se regularizó en su mes, después de su mes o sigue pendiente.
- Carga de los próximos tres meses por línea y por centro, con el mes más cargado marcado.

**Página 3 — Dónde está el riesgo**
- Barras por centro con pendientes y rojos (si hay más de un centro).
- **Las diez obligaciones de mayor exposición**, en este orden: primero las rojas con advertencia; después las rojas; después las vigentes con advertencia; dentro de cada grupo, la que lleva más tiempo sin cumplirse. Columnas: obligación, línea y categoría, centro, estado, desde cuándo (días), mes del plan, veces reprogramada y responsable (por función o puesto, no por nombre).

**Página 4 — Decisiones que se piden**
Lista calculada, con números concretos y sin recomendar prioridades (el sistema no las fija):
- N obligaciones sin mes: asignarles mes.
- N con advertencia: confirmar el mes o adelantarlo.
- N con mes del plan vencido: elegir mes nuevo.
- N reprogramadas dos veces o más: revisar recursos o responsable.
- El mes más cargado de los próximos tres, con su número de pendientes.

**Reglas del resumen**
- **Leyenda al pie de cada página:** «Documento interno de gestión. No es un programa, una prórroga ni un compromiso ante autoridad alguna. Generado el [fecha y hora] por [nombre del usuario].» La misma leyenda, en tenue, como marca de agua.
- **Membrete:** el de la Empresa (EMPRESA_MEMBRETE) si lo tiene cargado y su nivel de servicio lo incluye; si no, ninguno. Nunca AEXIS ni AXIA (los documentos que recibe el cliente no llevan esas marcas).
- **Sin folio:** no es un documento de ninguna línea.
- **Sin datos personales de Personas Trabajadoras** ni datos individuales de la NOM-035: solo obligaciones, cifras y funciones.
- **Bitácora:** cada vez que se genera o se imprime queda en bitácora quién, cuándo y con qué filtros (PAC_RESUMEN_GENERADO).
- **Mientras no haya historia:** si no existen cortes mensuales anteriores, las variaciones dicen «Sin dato del mes anterior» y la línea de doce meses empieza en el primer corte.

> **Hallazgo jurídico (se explica una vez).** A diferencia de la pantalla, un resumen impreso puede salir de la junta y terminar en una inspección o en un juicio. Ahí probaría que la Empresa conocía cada incumplimiento y eligió una fecha posterior. La LFT, art. 992, fr. I, ordena considerar el carácter intencional o no de la infracción al imponer la sanción. **Consecuencia:** puede pesar al fijar la multa. **Lo que mitiga el diseño:** la leyenda, la marca de agua con el nombre de quien lo generó, la bitácora y la ausencia de datos de personas. **Alternativa:** proyectarlo en la junta sin imprimirlo. El usuario ya decidió tenerlo; esta nota no vuelve a plantearse.

---

## 5. Avisos

Se envían por la función «Notificaciones» (pendiente de especificar) y con la regla de avisos dentro del turno (reglas 4.16). **No sustituyen ni detienen** los avisos de vencimiento de cada línea.

| Cuándo | Aviso | A quién |
|---|---|---|
| Primer día hábil del mes | «Este mes tienes N pendientes en tu plan anual» con la lista | Responsables de cada obligación (2.3); resumen a la Consultoría asignada. **Cómo se resuelve el responsable (09/12/2026, A1.3):** si la línea da una función o un rol (por ejemplo, el responsable de una NOM), el aviso va al usuario de la persona designada en ese rol, por su vínculo usuario–alta (usuarios, decisión 16) o por su usuario de externo. Si la persona designada no tiene usuario, o no hay designación, va al Administrador de la Empresa y a la Consultoría asignada |
| PAC_AVISO_DIAS_FIN_MES días antes de terminar el mes | «Te quedan N pendientes de este mes» | Los mismos |
| Al terminar el mes sin regularizar | La tarjeta muestra «Mes del plan vencido» (rojo, con ícono y texto: es un atraso del plan, no un estado nuevo de la obligación) y pide elegir otro mes | Bandeja de los responsables: «Elige un nuevo mes para [obligación]» |
| Al entrar una obligación nueva al plan | Sin aviso individual; sube el contador «Sin mes» | — |

---

## 6. Permisos y bitácora

| Acción | Quién |
|---|---|
| Ver el plan | Quien tiene V en el módulo de la obligación (usuarios v1.4, matriz 5). Cada quien ve solo las obligaciones de los módulos que puede ver |
| Elegir o cambiar el mes, «Sugerir meses», «Guardar plan» | Quien tiene C en el módulo de la obligación: Consultoría, Administrador de la Empresa, RH y los perfiles configurables a los que se les habilite |
| Generar e imprimir el «Resumen para juntas» | Quien tiene D en el módulo de la obligación (Consultoría, Administrador de la Empresa, RH y los configurables a los que se les habilite); el resumen trae solo esos módulos |
| Administración AEXIS | Solo ve |
| Persona Trabajadora, integrantes de comisiones, usuarios temporales y externos | Sin acceso (los integrantes ven sus fechas en el calendario común) |

- Cada asignación o cambio de mes queda en bitácora (usuarios v1.4, 19): quién, cuándo, obligación, mes anterior y mes nuevo, y si había advertencia. Con eso se cuenta PAC_REPROGRAMACIONES.
- La bitácora del plan no se exporta en expedientes; se consulta en la bitácora general con los permisos de siempre.
- El primer día de cada mes el sistema guarda un corte (PAC_CORTE_MENSUAL) para las variaciones y la línea de doce meses del resumen.

---

## 7. Escenarios

| Escenario | Qué pasa |
|---|---|
| La obligación se cumple antes de su mes | Sale del plan al quedar en verde con evidencia y se cuenta como regularizada en el mes en que ocurrió |
| Se carga evidencia, pero queda observada o vence | Vuelve a entrar con el mes que tenía, si sigue en el futuro; si no, a «Sin mes» |
| Cambia el tramo del centro | Entran los ajustes del nuevo tramo («Sin mes») y se recalculan las referencias |
| El cliente da de baja una línea | Sus obligaciones dejan de mostrarse (acceso por producto contratado); los meses y la bitácora se conservan por si la reactiva |
| Un centro se cierra | Sus obligaciones pasan a «No aplica» según la línea y salen del plan |
| Una autoridad requiere información | El plan no es un documento de ninguna línea y no se entrega como parte de un expediente. Si la autoridad pidiera la información de la plataforma, la entrega la decide la Empresa con su asesoría (no es una función del sistema) |
| El responsable se va de la empresa | Los avisos van a quien quede con la función o, si no hay, al Administrador de la Empresa (usuarios v1.4, 8) |

---

## 8. Integración con las líneas

| Línea | Qué necesita de esta función | Qué decide la línea | Pendiente |
|---|---|---|---|
| Axia NOMs | Vista de 12 meses, mes por fila de la instancia, advertencia, avisos por mes | Qué filas entran y su referencia (ya lo hizo) | Programar el contrato 2.3 desde la instancia. MATRIZ_MES_REGULARIZACION se resuelve a PAC_MES (equivalencia en el diccionario); sus especificaciones no se reescriben |
| Axia Compliance | La misma vista | Sus obligaciones regularizables y su referencia | Cuando defina su tablero (sin encargo por ahora: aún no hay especificación) |
| Axia RH | La misma vista | Qué pendientes suyos entran y su referencia | Encargo del 07/12/2026 en `axia-plataforma/encargos-para-axia-rh.md` |
| Axia CYA | La misma vista | Qué pendientes suyos entran y su referencia | Definido (sección 1 de su archivo de plan anual y conservación) |
| Aviso de privacidad (Axia RH) | No agrega datos personales ni finalidades | — | Ninguno |

---

## 9. Pendientes de validación

1. Canales y horarios de los avisos: función «Notificaciones».

---

## 10. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| PAC_ID | Sistema, por obligación regularizable (lo entrega la línea) | Texto estable | Único por empresa | Identifica la obligación en el plan |
| PAC_MES | Evento, por obligación regularizable (en Axia NOMs, por fila de la instancia de la matriz por centro) | Mes y año | Del mes en curso a diciembre del año siguiente; vacío = «Sin mes» | Posición en el plan, avisos del mes, advertencia. Equivalencia: MATRIZ_MES_REGULARIZACION (Axia NOMs) → PAC_MES |
| PAC_REFERENCIA_TIPO | Calculada, por obligación (la entrega la línea) | Lista: Plazo normativo · Vigente · Plazo interno · Sin plazo | Obligatoria para toda obligación regularizable | Regla de la advertencia y su texto |
| PAC_REFERENCIA_FECHA | Calculada, por obligación (la entrega la línea) | Fecha | Obligatoria con Plazo normativo y Plazo interno; vacía en los demás | Advertencia; «Antes del [día]» |
| PAC_ADVERTENCIA | Calculada | Sí / No | Se recalcula al cambiar PAC_MES o la referencia | Aviso ámbar en la tarjeta; filtro «Solo con advertencia» |
| PAC_REPROGRAMACIONES | Calculada desde la bitácora | Número | ≥ 0 | «Movida N veces» |
| PAC_MES_VENCIDO | Calculada | Sí / No | Sí si terminó el mes de PAC_MES y la obligación no salió del plan | «Mes del plan vencido» y tarea en la bandeja |
| PAC_CORTE_MENSUAL | Sistema, por empresa, línea, categoría y centro, el primer día de cada mes | Registro: fecha, porcentaje de cumplimiento, pendientes, rojos, con advertencia, sin mes, planeadas y regularizadas del mes anterior. **Las cifras del plan se guardan para todas las líneas** con obligaciones en el plan. El porcentaje de cumplimiento solo para las que tienen gráfica de cumplimiento (hoy Axia NOMs y Axia Compliance). En las demás, el resumen dice «Sin porcentaje: la línea no tiene gráfica de cumplimiento» (09/12/2026, N4.8) | Inalterable una vez guardado | Variaciones y línea de doce meses del resumen (4.5) |
| PAC_RESUMEN_GENERADO | Evento, bitácora | Registro: usuario, fecha y hora, filtros (línea, centro, fecha de corte) | — | Leyenda y marca de agua con nombre y fecha; rastreo de copias |
| PAC_AVISO_DIAS_FIN_MES | Configuración de la plataforma (por empresa; la cambia el Administrador de la Empresa o Consultoría) | Número de días | 1 a 15; por omisión 7 | Aviso de fin de mes |

El prefijo PAC_ queda reservado para esta función (no se usa PLAN_, que ya ocupa Axia CYA).
