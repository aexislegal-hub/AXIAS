# Corte — Encargo de Axia CYA sobre el catálogo de capacitaciones por política

Hilo «Atender encargo de Axia CYA» de Axia Compliance · Corte 3, versión final · 19/12/2026 · Estado: **cerrado**. Y1 decidida por el usuario el 19/12/2026 (opción A). Cierre hecho por el hilo el mismo día con autorización del Cerebro: Notas de Cerebro, encargos, marcas de atendido, registro v1.17 y mapa v1.17.

**Cambios del corte 3 (19/12/2026):** cierre de la sección V aplicado. G1 no se corrige aquí: el Cerebro la recibe aparte.

**Cambios del corte 2 (19/12/2026):** el usuario eligió la opción A de Y1: la designación de la persona investigadora por folio no se avisa a Axia CYA y se exige que la persona ya tenga vigente el curso del protocolo (CP-3) al designarla.

**Encargo que se atiende:** `axia-cya/encargos-para-axia-compliance.md`, fila del 19/12/2026, «Catálogo de capacitaciones por política: lo que falta para operarlo», puntos (1) a (6). Remite a `axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md` v1.0 (en adelante, «POLCAP»), secciones 1.3, 1.6, 2.2, 2.3, 4 y 6.

**Fuentes leídas (main, 19/12/2026, commit 9898847):** POLCAP v1.0 completa; `axia-compliance/encargos-para-axia-cya.md`; modelos COMP-CD v1.1, COMP-PR v1.3, COMP-CI, COMP-EM, COMP-RJ v1.0, COMP-HJ, COMP-AN y COMP-CE; especificaciones del canal y protocolo v1.1, del Comité, de TI, de EM, de RJ v1.0, de HJ y de CE/AN; `base-comun/diccionario-variables.md` (búsqueda de nombres); `axia-plataforma/especificaciones/usuarios-y-perfiles.md`, 7.2 (6).

**Nomenclatura de este corte:** CA1 a CA6 responden a los puntos (1) a (6) del encargo; Y1 es la decisión que se pide al usuario; G1 es un hallazgo ajeno al encargo que se informa al Cerebro. No se usan P, Q, K, D, T, M, J, H, E, X, B, C, ER ni EP.

**Marcas:** [OBL] requisito legal o condición para que el mecanismo valga; [REC] recomendación; [EST] decisión estratégica.

---

## I. Diagnóstico ejecutivo

1. **Encargos de Axia CYA sin atender: dos.**
   - **06/12/2026, catálogo de capacitaciones por política.** Ya está cubierto: esta línea entregó las capacitaciones de cada política (encargos del 13/12 al 19/12/2026) y Axia CYA las cargó en POLCAP v1.0. Se propone marcarlo como atendido (sección VI).
   - **19/12/2026, lo que falta para operar el catálogo.** Seis puntos. Cinco se atienden sin consultar al usuario. Uno, el evento de designación aplicado a la **persona investigadora designada por folio**, chocaba con la confidencialidad del canal (decisión 37) y con los plazos del protocolo: es la decisión **Y1**, que el usuario resolvió el 19/12/2026 con la opción A (no se avisa; capacitación previa exigida).
2. **Lo que cambia en documentos de esta línea:** solo especificaciones, nunca el texto impreso de una política. Variables nuevas de «apartados cambiados» para COMP-CD, COMP-PR y COMP-CI; apartados de versión nueva para RJ-2; dos eventos hacia Axia CYA; un aviso en COMP-TR; y la lectura del estado de vigencia en lugar de la sola fecha. Todo entra por Nota de Cerebro (sección V).
3. **Preguntas de Axia CYA:** son correctas en lo sustancial. Ocho necesitan un ajuste (condiciones que faltan o una precisión) y se proponen tres preguntas más para cubrir contenidos que esta línea pidió y que no se evalúan (CA3).

---

## II. Respuesta por punto

### CA1. Apartados que exigen versión nueva del curso (punto 1)

**Problema.** Sin una lista de apartados, POLCAP 2.3 recapacita con toda versión nueva que requiera acuse con firma. En el protocolo eso significa recapacitar a toda la plantilla por cualquier ajuste. Además, el canal y el Comité no calculan hoy qué apartados cambian entre versiones, como sí lo hacen TI, EM, HJ, RJ, CE y AN.

**Cambio [REC].** Tres variables nuevas, con la misma lógica de COMPLIANCE_TIC_APARTADOS_CAMBIADOS: COMPLIANCE_CD_APARTADOS_CAMBIADOS, COMPLIANCE_PR_APARTADOS_CAMBIADOS y COMPLIANCE_CI_APARTADOS_CAMBIADOS. En COMP-PR la lista guarda también el subnumeral (por ejemplo, «7.2»), porque el apartado 7 mezcla la recepción, que interesa a jefaturas, con la investigación y el cierre, que no. Un cambio en 7.2 cuenta también como cambio en 7.

| Fila | Apartados que exigen versión nueva del curso | Por qué |
|---|---|---|
| CP-1 y CP-2 (todo el personal) | COMP-PR 3, 4, 5, 6 o 9; COMP-CD 2, 3, 5, 8 o 10 | Qué conductas se prohíben, principios, prevención, cómo y dónde denunciar, anonimato, confidencialidad y represalias |
| CP-3 (quienes aplican el protocolo) | COMP-PR 4, 6 bis, 6 ter, 7 u 8; COMP-CD 4, 6, 7, 8, 9 u 11 bis | Funciones de consejeras y subcomité, atención, medidas, investigación, cierre y seguimiento |
| CP-4 (jefaturas, RH, comisión) | COMP-PR 4, 5, 6, 7.1 o 7.2; COMP-CD 3, 8 o 10 | Recepción, registro el mismo día, primer contacto, medidas de protección y no revictimización |
| CI-1 (Comité) | COMP-CI 2 o 4 a 10; COMP-PR 7.5, 7.6 o 7.7 | Funciones, excusa, sesiones, faltas, casos del protocolo, revisiones, represalias y datos. No cuentan 1, 3 (integración), 11 y 12 |
| RJ-1 | COMP-RJ 2, 3, 5 o 6 | **Ya definido** en la especificación de RJ v1.0 (sección 14) y enviado a Axia CYA en el encargo del 19/12/2026, aún pendiente allá. No cambia |
| RJ-2 (jefaturas) | COMP-RJ 3, 4, 5 o 7 | Orden previa (3.4), prohibiciones (4), explicaciones de 5.2 y responsabilidades de jefaturas (7.2). La especificación de RJ solo fijó el disparador «al asumir la jefatura»; esto lo completa |

**Nota sobre CP-1.** Es anual, así que la versión nueva solo adelanta el curso. Se conserva por coherencia con el resto del catálogo.

**Nota sobre RJ-1.** La pregunta 4 de RJ-1 evalúa el apartado 4, que no está en la lista. No hace falta agregarlo: POLCAP 1.5 ya pide a RH revisar las preguntas cuando cambia la política aunque no haya versión nueva del curso.

### CA2. Eventos que publica Axia Compliance (punto 2)

**«Designación en una función de Compliance».** Se acepta para las funciones **permanentes**, con dos precisiones:

- **Contenido:** persona, fecha y **función** (persona consejera, padrón del subcomité, integrante del Comité, persona de enlace, TI). Axia CYA necesita la función para saber qué POLCAP_ID genera (CP-3, CI-1 o TI-2). La función no revela nada de un caso: estas designaciones ya son públicas dentro de la Empresa.
- **Listas que lo disparan:** COMPLIANCE_PERSONAS_CONSEJERAS, COMPLIANCE_PADRON_SUBCOMITE, COMITE_INTEGRANTES, DENUNCIAS_ENLACE y DENUNCIAS_ENLACE_SUPLENTE (variables de empresa de Axia RH; POLCAP 1.2 cita «la persona de enlace del canal», que en el diccionario tiene estos dos nombres), COMPLIANCE_TIC_RESPONSABLE, COMPLIANCE_TIC_AUTORIZA_REVISION_NOMBRE, COMPLIANCE_TIC_AUTORIZA_SUPLENTE_NOMBRE y las personas del 2.2 de COMP-TI.
- **Evento de baja [REC]:** cuando una persona sale de la lista, se publica «Fin de una función de Compliance» (persona, fecha, función), para que Axia CYA cierre la necesidad abierta y no siga marcándola como «Bloquea una función de Compliance».

**Persona investigadora designada (COMPLIANCE_INVESTIGADOR_DESIGNADO): no se publica (decisión Y1 del usuario, opción A, 19/12/2026).**

**Inicio de modalidad híbrida.** Se acepta, con una precisión [REC]: el evento lleva la **modalidad** (días en casa u horario flexible) y se publica con la primera COMP-HS Vigente **de cada modalidad**. Sin ese dato, Axia CYA haría a quien solo tiene horario flexible preguntas sobre días en casa, y a quien empieza días en casa después de un horario flexible no le daría nunca el contenido de los días en casa (HJ-2 no vence). Cómo lo modela Axia CYA (una fila con preguntas por modalidad o una necesidad por modalidad) le corresponde a esa línea.

### CA3. Validación de las preguntas de comprobación (punto 3)

Cotejadas con el texto vigente de cada política. **Las que no se mencionan quedan validadas tal como están.**

**EM-1 (COMP-EM)**
- Pregunta 2 — **ajuste.** La selección aleatoria solo existe si la Empresa tiene puestos críticos (COMP-EM 7.1 está condicionado). Respuesta b): «No: se necesitan signos concretos observados en ese momento por dos personas[SI PUESTOS_CRITICOS_SEGURIDAD ≠ vacío], una selección aleatoria en un puesto crítico[FIN SI] o un accidente o incidente grave en el que hayas intervenido directamente.»
- **Pregunta 5, nueva [REC].** La negativa es el punto que más se discute en juicio, y la política exige explicar antes su consecuencia (COMP-EM 10.1): «Te piden una prueba por sospecha razonable y no quieres presentarla. ¿Qué pasa? a) Nada: es voluntaria. b) ✓ Negarte sin causa justificada es una falta conforme al Reglamento Interior de Trabajo; antes te explican esa consecuencia y te preguntan el motivo. c) Te despiden en ese momento.»

**EM-2 (COMP-EM)**
- Pregunta 1 — **ajuste.** COMP-EM 7.2 exige mando **sobre la persona**: «dos personas, al menos una con mando sobre la persona trabajadora o de RH, que observen en ese momento signos concretos». Explicación: si la persona es una jefatura, documentan otra persona con mando y RH.
- **Pregunta 6, nueva [REC].** El retiro seguro estaba en el contenido que pidió esta línea (CYA-3) y no se evalúa (COMP-EM 9.2 a): «El servicio médico declara a la persona no apta ese día. ¿Qué haces? a) La dejas ir sola a su casa. b) ✓ La retiras con seguridad: no la dejas conducir y la acompañas o avisas a quien ella designe. Si la confirmación resulta negativa o justificada, ese día se le paga. c) La dejas en su puesto hasta que termine el turno.»

**RJ-1 y RJ-2 (COMP-RJ).** Validadas sin cambios. Coinciden con 2.1, 3.2, 3.4, 4.3, 4.5, 5.2, 6.1, 6.2 y 7.2. La pregunta 5 de RJ-1 ya lleva la condición correcta.

**HJ-1 (COMP-HJ)**
- Preguntas 4 y 5 — **ajuste.** Solo aplican con días en casa (el apartado 8 se imprime solo con DIAS_EN_CASA_EMPRESA = Sí): van entre [SI DIAS_EN_CASA_EMPRESA = Sí] … [FIN SI].
- Pregunta 4 — **ajuste de la explicación.** La opción c) «la sancionas conforme al Reglamento» es incorrecta como paso previo, pero no porque el hecho nunca pueda ser falta. Explicación propuesta: «Reducir los días en casa no es una sanción. Si el hecho también es una falta del Reglamento, Recursos Humanos lo atiende por separado» (COMP-HJ 8.5).
- Pregunta 6 — **ajuste.** «Fuera del horario de una persona con días en casa u horario flexible» (COMP-HJ 5.3 y 7.4), con la condición que corresponda a cada modalidad.

**HJ-2 (COMP-HJ)**
- Preguntas 1 a 4 — **ajuste.** Solo para quien inicia días en casa (modalidad del evento, CA2). La pregunta 5 solo para quien inicia horario flexible; su condición debe ser la modalidad de la persona, no solo COMPLIANCE_HIB_FLEX de la Empresa.

**AN-1 (COMP-CE y COMP-AN)**
- **Pregunta 7, nueva [REC].** El umbral y el registro estaban en el contenido de CYA-6 (a) y no se evalúan (COMP-AN 5.3 y 5.4): «Un cliente te regala algo cuyo valor pasa del umbral de la política de integridad. ¿Qué haces? a) Lo conservas si no hay una negociación en curso. b) ✓ Lo registras en COMP-RG dentro de los tres días hábiles siguientes y lo entregas o resguardas hasta que Recursos Humanos decida qué se hace con él. c) Lo devuelves sin registrarlo.» No se imprime el monto, porque cambia con la UMA; si Axia CYA quiere mostrarlo, usa COMPLIANCE_REGALOS_UMBRAL_PESOS en la explicación.

**AN-2 (COMP-AN)**
- Pregunta 1 — **ajuste.** COMP-AN 7.1 tiene dos textos. Respuesta b): «[SI COMPLIANCE_AUTORIDAD_ATIENDE ≠ vacío]Las personas de los puestos que fija la política[FIN SI][SI COMPLIANCE_AUTORIDAD_ATIENDE = vacío]La jefatura del centro de trabajo[FIN SI] o quien la Dirección designe por escrito.» Con el campo vacío, la opción c) «Cualquier jefatura» se cambia por «Cualquier persona del área que lleva el trámite».

### CA4. Tres ajustes a filas del catálogo (punto 4)

| Ajuste | Respuesta | Fundamento |
|---|---|---|
| CP-2 también al ingreso | **Se confirma** | La sensibilización de la NOM-035 se liga a la difusión, y a quien ingresa se le difunde la política en su paquete de bienvenida (COMP-PR con firma). Sin el ingreso, nunca la recibiría. Puede impartirse en el mismo curso de inducción que CP-1, con ambos POLCAP_ID en GC_TEMAS |
| EM-2 sin vencimiento | **Se confirma** | COMP-EM 14.1 pide la capacitación «antes de poder documentar» y no fija periodicidad. Imponer un vencimiento crearía un requisito que la política no tiene. La versión nueva por cambios en 6 a 10 ya cubre la actualización |
| AN-2 también al ocupar el puesto | **Se confirma** | COMP-AN 13.2 dice «cada año» y no impide la primera al ocupar el puesto. Es coherente con 6.8 (revisión antes del alta en puestos expuestos). No requiere cambiar el texto de la política |

### CA5. TI-2 al designarse, recomendado y no obligatorio (punto 5)

Es una decisión del usuario del 19/12/2026 y **no contradice** nada de esta línea: COMP-TI 15.1 y su especificación no condicionan la revisión a la constancia del módulo. Para ejecutarla, la especificación de TI agrega un **aviso que no bloquea** en la pantalla de autorización de COMP-TR cuando quien autoriza o ejecuta no tiene TI-2 Vigente o Por vencer: «Esta persona no tiene vigente el módulo de capacitación para revisiones. Puedes continuar.» El aviso queda en la bitácora de la orden.

### CA6. Lo que entrega Axia CYA (punto 6)

**Se acepta.** Coincide con lo que pidieron las especificaciones de esta línea (fecha de la última constancia) y agrega dos datos útiles sin información sensible: POLCAP_VIGENCIA_ESTADO y la versión del curso. Ajuste en las especificaciones: donde hoy se lee «fecha de la última constancia» para habilitar o alertar, se lee POLCAP_VIGENCIA_ESTADO (Vigente o Por vencer = habilitado; Vencida o sin registro = no habilitado o alerta). Consumidores: habilitación de personas consejeras y padrón (canal, 9.3), alerta del Comité (COMITE_INTEGRANTES), advertencia al capturar COMP-ES (EM), aviso de COMP-TR (CA5) e indicadores CMP-CP-07, CMP-CI-03, CMP-TI-04, CMP-EM-04, CMP-HJ-06, CMP-RJ-03 y CMP-IN-11.

---

## III. Decisión del usuario

### Y1. Persona investigadora designada por folio: ¿se publica su designación a Axia CYA?

**Problema.** POLCAP 1.2 y 1.3 tratan a COMPLIANCE_INVESTIGADOR_DESIGNADO como una función más: al designarla, Axia Compliance publicaría el evento, la DNC mostraría a RH la necesidad como «Bloquea una función de Compliance» y propondría un grupo en 10 días hábiles. Pero esa designación **no es permanente: es por folio** (diccionario; usuarios y perfiles, 7.2 (6)). Publicarla tiene dos efectos:

1. **Confidencialidad.** Le dice a RH y a quien opere la DNC que hay un caso abierto del protocolo, cuándo empezó y quién lo investiga. La decisión 37 deja los expedientes solo en AEXIS, y la persona designada solo tiene acceso a su folio.
2. **Plazos.** Una persona que se capacita en los 10 días hábiles siguientes a su designación no puede investigar en ese tiempo, y el plazo para notificar la medida corre desde la recepción en el canal (decisión del hilo 1). COMP-PR 7.3 exige que la persona ya esté capacitada cuando se le designa.

**Opciones.**

| | Qué pasa | Riesgo |
|---|---|---|
| **A (recomendada; elegida por el usuario el 19/12/2026)** | No se publica evento para la persona investigadora. Al designarla, Axia Compliance consulta POLCAP_VIGENCIA_ESTADO de CP-3: sin constancia Vigente o Por vencer, la designación se rechaza y sigue investigando AEXIS, que es la regla por omisión. En la variante para clientes que solo tienen Axia NOMs, donde AEXIS no investiga, es un aviso que no bloquea. La Empresa que quiera investigadores propios los capacita antes, como necesidad organizacional que RH captura a mano (POLCAP 1.2), sin ligarla a ningún folio | Ninguno relevante: la capacitación previa ya la exige COMP-PR 7.3 |
| B | Se publica el evento como lo propone Axia CYA | RH conoce la existencia del caso y a su investigador; la capacitación llega después de que la persona ya investiga |

**Qué cambia con A.** Especificación del canal: nueva validación al registrar COMPLIANCE_INVESTIGADOR_DESIGNADO (bloqueo con Axia Compliance activa; aviso en la variante). POLCAP 1.2 y 1.3: Axia CYA quita a la persona investigadora de la lista de destinatarios por evento; sigue siendo destinataria de CP-3 cuando RH la captura a mano. Se comunica a Axia CYA como un encargo, porque es su documento.

---

## IV. Hallazgo ajeno al encargo (para el Cerebro)

**G1. Nota de generación de COMP-HJ desactualizada.** La nota que no se imprime al inicio de COMP-HJ (modelo y corte del hilo 6) dice: «Los apartados 3 a 7 solo con DIAS_EN_CASA_EMPRESA = Sí; el apartado 8, solo con COMPLIANCE_HIB_FLEX = Sí». El texto dice otra cosa: 3 y 4 se imprimen siempre, 5 y 6 con días en casa, 7 con horario flexible y 8 con días en casa. La especificación de HJ sigue el texto. Se propone corregir la nota con una Nota de Cerebro: «Los apartados 5, 6 y 8 solo con DIAS_EN_CASA_EMPRESA = Sí; el apartado 7, solo con COMPLIANCE_HIB_FLEX = Sí». No cambia el texto impreso.

---

## V. Cierre propuesto (lo hace el Cerebro o un hilo con su autorización)

1. **Notas de Cerebro en especificaciones de esta línea:**
   - Canal y protocolo: COMPLIANCE_CD_APARTADOS_CAMBIADOS y COMPLIANCE_PR_APARTADOS_CAMBIADOS (con subnumeral); 9.3 con los apartados de CA1 para CP-1 a CP-4; eventos de designación y fin de función para consejeras, padrón y enlace; Y1.
   - Comité: COMPLIANCE_CI_APARTADOS_CAMBIADOS; apartados de CI-1; evento de designación y fin de función para COMITE_INTEGRANTES.
   - RJ: apartados de RJ-2 (3, 4, 5 o 7).
   - TI: evento para las personas de 2.2 y el responsable de TI; aviso de COMP-TR (CA5).
   - HJ: evento «Inicio de modalidad híbrida» con modalidad.
   - Todas las que leen constancias: POLCAP_VIGENCIA_ESTADO (CA6).
   - COMP-HJ: nota de generación (G1).
2. **Encargo a Axia CYA (`axia-compliance/encargos-para-axia-cya.md`):** apartados de CA1; contenido de los eventos (CA2), incluida la modalidad de HJ-2 y el evento de fin de función; ajustes y preguntas nuevas de CA3; confirmación de CA4; Y1 según lo que decida el usuario; nombres DENUNCIAS_ENLACE y DENUNCIAS_ENLACE_SUPLENTE en POLCAP 1.2.
3. **Encargo a Axia Plataforma (`axia-compliance/encargos-para-axia-plataforma.md`):** alta en el diccionario de las variables de la sección VII.
4. **Marcas de atendido** en `axia-cya/encargos-para-axia-compliance.md` (sección VI).
5. **Registro y mapa** de esta línea: decisión Y1 y punto del mapa.

---

## VI. Marcas de atendido propuestas

| Encargo de Axia CYA | Marca |
|---|---|
| 06/12/2026, catálogo de capacitaciones por política | «Atendido 19/12/2026: encargos de Axia Compliance del 13/12 al 19/12/2026 (`axia-compliance/encargos-para-axia-cya.md`), integrados por Axia CYA en POLCAP v1.0; complemento en `axia-compliance/cortes/Corte - Encargo de Axia CYA sobre el catálogo de capacitaciones.md`» |
| 19/12/2026, lo que falta para operarlo | «Atendido 19/12/2026: corte citado, CA1 a CA6 y Y1; encargo a Axia CYA del 19/12/2026; registro v1.17, sección 3» |

---

## VII. Impacto en el sistema

| Variable o evento | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| COMPLIANCE_CD_APARTADOS_CAMBIADOS | Evento, por versión de COMP-CD | Lista de apartados | La llena el sistema al comparar versiones | Versión nueva de CP-1 a CP-4 (POLCAP 2.3) |
| COMPLIANCE_PR_APARTADOS_CAMBIADOS | Evento, por versión de COMP-PR | Lista de apartados y subnumerales | La llena el sistema; un subnumeral arrastra su apartado | Versión nueva de CP-1 a CP-4 y CI-1 |
| COMPLIANCE_CI_APARTADOS_CAMBIADOS | Evento, por versión de COMP-CI | Lista de apartados | La llena el sistema | Versión nueva de CI-1 |
| Evento «Designación en una función de Compliance» | Evento, por persona | Persona, fecha y función | Solo funciones permanentes de CA2; nunca COMPLIANCE_INVESTIGADOR_DESIGNADO (Y1, opción A) | Necesidad de CP-3, CI-1 o TI-2 en Axia CYA |
| Evento «Fin de una función de Compliance» | Evento, por persona | Persona, fecha y función | Al salir de la lista | Cierre de la necesidad abierta en Axia CYA |
| Evento «Inicio de modalidad híbrida» | Evento, por persona | Persona, fecha y modalidad (días en casa u horario flexible) | Primera COMP-HS Vigente de cada modalidad | Necesidad de HJ-2 con las preguntas de esa modalidad |
| Validación de COMPLIANCE_INVESTIGADOR_DESIGNADO (Y1, opción A) | Evento, por folio | Regla | CP-3 Vigente o Por vencer; si no, bloqueo con Axia Compliance activa y aviso en la variante solo NOMs | Rechazo de la designación; investiga AEXIS |
| Aviso en COMP-TR (CA5) | Evento, por orden | Aviso en pantalla y bitácora | TI-2 no Vigente ni Por vencer | Solo aviso; nunca bloquea |

Variables que se leen de otras líneas y no se crean aquí: POLCAP_ULTIMA_CONSTANCIA y POLCAP_VIGENCIA_ESTADO (Axia CYA); DENUNCIAS_ENLACE y DENUNCIAS_ENLACE_SUPLENTE (Axia RH); PUESTOS_CRITICOS_SEGURIDAD, DIAS_EN_CASA_EMPRESA (Axia RH); COMPLIANCE_AUTORIDAD_ATIENDE, COMPLIANCE_HIB_FLEX y COMPLIANCE_REGALOS_UMBRAL_PESOS (esta línea, ya definidas). Los tres nombres COMPLIANCE_CD_, COMPLIANCE_PR_ y COMPLIANCE_CI_APARTADOS_CAMBIADOS se buscaron en el diccionario el 19/12/2026 y no existen.

---

## VIII. Pendientes de validación

1. Las aprobaciones del usuario son provisionales hasta su revisión final.
