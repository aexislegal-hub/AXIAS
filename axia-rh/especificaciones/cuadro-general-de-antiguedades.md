# AXIA RH — CUADRO GENERAL DE ANTIGÜEDADES

Especificación para programación · Versión 1.2 · 22/12/2026 (CGA-1, Quinto: nadie vota su propia objeción; aprobado por el usuario) · Versión 1.1 · 21/12/2026 (nombres de variables ajustados al diccionario; el texto de los documentos no cambia) · Complemento del módulo 11 (vacaciones y aguinaldo)
Fuente: propuesta «Cuadro general de antigüedades» (Claude Docs, https://claude.ai/artifact/AhvoSoSzBFLVrq6Lwgyitc), **aprobada por el usuario el 21/12/2026**.

El cuadro publica la antigüedad que la Empresa reconoce a cada persona trabajadora. Lo formula una comisión mixta, se actualiza una vez al año y se puede objetar. Tres documentos: **CGA-1**, acta de integración; **CGA-2**, cuadro; **CGA-3**, resolución de objeción. Todos en Arial. Las marcas `[SI …] … [FIN SI]` y las variables `{{…}}` nunca se imprimen.

## 1. Fundamento y criterios

| Tema | Qué dice la ley | Criterio de Axia RH |
| --- | --- | --- |
| Obligación | Las personas de planta y las que cubren vacantes, trabajos extraordinarios u obra determinada tienen derecho a que se determine su antigüedad (LFT, art. 158, en relación con el 156) | Se incluye a todas las personas activas, también las de confianza, porque el artículo no las excluye (lectura propia) |
| Quién lo hace | Una comisión con representantes de las personas trabajadoras y de la Empresa (art. 158) | Se elige o designa igual que las demás comisiones; pueden ser las mismas personas |
| Contenido | Antigüedades por categorías de cada profesión u oficio (art. 158) | La categoría es el puesto |
| Publicidad | La comisión ordena publicarlo (art. 158) | Portal y lugar visible del centro |
| Objeciones | Ante la comisión; su resolución se recurre ante el Tribunal (art. 158) | 10 días hábiles para objetar y 15 para resolver (la ley no fija plazos) |
| Periodicidad | No la fija | Una vez al año |
| Vacantes | La antigüedad es uno de los criterios, junto con capacitación, aptitud y productividad (art. 159) | El cuadro aclara que por sí solo no da derecho a un puesto |

Sin sanción específica: aplica la multa genérica de 50 a 5,000 UMA (art. 1002).

## 2. Flujo

1. La comisión se integra una sola vez, en la misma jornada de elección o designación que las de PTU y RIT (CGA-1).
2. Cada año, en `CGA_MES_ACTUALIZACION`, el sistema arma el borrador con las personas activas a la fecha de corte.
3. RH revisa las fechas marcadas por el sistema y las confirma. Sin esa revisión no se genera el cuadro.
4. La comisión firma el cuadro y ordena publicarlo (CGA-2).
5. La persona que no esté conforme presenta su objeción en el portal o por escrito; RH registra la que llegue por escrito.
6. La comisión resuelve (CGA-3). Si procede, el sistema corrige la fecha y publica la versión ajustada.

### 2.1 Fecha que se reconoce

| Caso | Fecha | ¿El sistema la marca para revisión? |
| --- | --- | --- |
| Ingreso normal | `FECHA_INICIO` | No |
| Tiempo determinado, obra, temporada, prueba o capacitación inicial que continuó | La del primer contrato, si no hubo interrupción | Sí |
| Reingreso | La del nuevo ingreso, igual que en vacaciones | Sí, si la interrupción fue menor que `REINGRESO_ALERTA_DIAS`: puede que la relación haya continuado |
| Sustitución patronal | La del ingreso con el patrón anterior (LFT, art. 41) | Sí |
| Incapacidad, licencia o suspensión | No cambia | No |
| Cambio de puesto | No cambia; se agrega la fecha de ingreso a la categoría | No |

**Riesgo que cuida la revisión.** El cuadro firmado prueba la antigüedad que la Empresa reconoce. Una fecha equivocada puede aumentar la prima de antigüedad, las vacaciones o una indemnización.

## 3. Reglas

1. El cuadro no muestra salario, CURP, edad ni motivos de ausencia.
2. Se genera uno por centro de trabajo, ordenado por categoría y de mayor a menor antigüedad.
3. Quien ingresa después de la fecha de corte aparece en la siguiente actualización.
4. `ANTIGUEDAD_FECHA_RECONOCIDA` no cambia por sí sola los cálculos de vacaciones ni de finiquito. Si difiere de `FECHA_INICIO`, el sistema avisa a RH y a Consultoría para que ambas sean congruentes.
5. Una objeción procedente genera la versión ajustada, sin reiniciar el plazo de las demás personas.
6. La objeción fuera de plazo se atiende en la siguiente actualización, salvo error evidente, que se corrige de inmediato.
7. Alertas: 30 días antes de la actualización anual; al recibir una objeción; 3 días hábiles antes de que venza el plazo para resolver.
8. Los tres documentos se firman de forma autógrafa hasta que Axia Plataforma habilite varios firmantes por documento.
9. Con contrato colectivo, sus reglas de escalafón prevalecen. Con `SINDICATO` = Sí, el sindicato designa a la representación de las personas trabajadoras.
10. Conservación: `TABLA_CONSERVACION`, fila 24.
11. (22/12/2026) Si quien objeta integra la comisión, el sistema no le permite votar ni firmar CGA-3 como integrante; la firma su suplente o quien designe su representación. Firma solo la recepción, como persona trabajadora.

## 4. Plantillas

### 4.1 CGA-1. Acta de integración de la comisión

**ACTA DE INTEGRACIÓN DE LA COMISIÓN MIXTA DEL CUADRO GENERAL DE ANTIGÜEDADES**

| Dato | Contenido |
| --- | --- |
| Empresa | {{PATRON_RAZON_SOCIAL}} |
| RFC | {{PATRON_RFC}} |
| Centros de trabajo comprendidos | {{DOMICILIOS_CENTROS_TRABAJO}} |
| Lugar, fecha y hora | {{CGA_LUGAR}}, {{CGA_FECHA_ACTA}}, {{CGA_HORA}} horas |

Las personas que firman, en representación de {{PATRON_RAZON_SOCIAL}} (la «Empresa») y de las personas trabajadoras, integran la Comisión Mixta del Cuadro General de Antigüedades (la «Comisión»), con fundamento en el artículo 158 de la Ley Federal del Trabajo, conforme a lo siguiente.

**Primero. Representación.** [SI SINDICATO = Sí]La representación de las personas trabajadoras fue designada por {{SINDICATO_NOMBRE}}, como consta en el documento de designación que se adjunta.[FIN SI][SI SINDICATO = No Y DESIGNACION_OBRERA = Elección]Las personas trabajadoras eligieron a sus representantes en la jornada de elección del {{FECHA_ELECCION}}, como consta en el acta que se adjunta.[FIN SI][SI SINDICATO = No Y DESIGNACION_OBRERA = Designación]Las personas trabajadoras designaron a sus representantes sin intervención de la Empresa.[FIN SI] La Empresa designó a los suyos por conducto de {{REP_NOMBRE}}.

**Segundo. Integración.** La Comisión se integra con el mismo número de representantes de cada parte:

| Nombre | Representación | Carácter |
| --- | --- | --- |
| {{CGA_REP_EMPRESA_NOMBRE}} | Empresa | {{CGA_REP_EMPRESA_CARACTER}} |
| {{CGA_REP_TRABAJADORES_NOMBRE}} | Personas trabajadoras | {{CGA_REP_TRABAJADORES_CARACTER}} |

**Tercero. Funciones.** La Comisión formula el cuadro general de antigüedades por categorías, ordena su publicación, lo actualiza al menos una vez al año y resuelve las objeciones. No decide ascensos, vacantes, salarios ni medidas disciplinarias.

**Cuarto. Información.** La Empresa entrega a la Comisión la relación de personas trabajadoras con su nombre, categoría y fecha de ingreso, y le muestra los documentos necesarios para resolver una objeción. La Comisión usa esa información solo para sus funciones y guarda confidencialidad sobre los demás datos que conozca.

**Quinto. Decisiones.** Hay quórum con al menos una persona de cada representación. Los acuerdos requieren el voto favorable de la mayoría de las personas presentes de cada representación. Si no hay acuerdo, se asienta la postura de cada una. Quien objeta su propia antigüedad no vota esa objeción; en su lugar vota su suplente o quien designe su representación.

**Sexto. Objeciones.** La persona trabajadora puede objetar el cuadro dentro de los {{CGA_DIAS_OBJECION}} días hábiles siguientes a su publicación, por el portal electrónico o por escrito. La Comisión resuelve dentro de los {{CGA_DIAS_RESOLUCION}} días hábiles siguientes a la objeción y le entrega su resolución. La objeción presentada después se atiende en la siguiente actualización del cuadro, salvo que se trate de un error evidente, que se corrige de inmediato. Estos plazos no limitan el derecho de acudir ante el Tribunal.

**Séptimo. Cargo.** Las personas integrantes duran {{CMRIT_DURACION_CARGO_ANIOS}} años en su cargo y pueden continuar por otro periodo si son designadas o elegidas de nuevo. El tiempo que dedican a la Comisión es tiempo de trabajo. Nadie puede sufrir represalias por integrarla ni por presentar una objeción. El personal de confianza no puede representar a las personas trabajadoras. La vacante la cubre el suplente o, a falta de este, quien designe o elija la misma representación.

Leída esta acta, sus integrantes la firman de conformidad.

| Nombre | Representación | Firma |
| --- | --- | --- |
| {{CGA_REP_EMPRESA_NOMBRE}} | Empresa |  |
| {{CGA_REP_TRABAJADORES_NOMBRE}} | Personas trabajadoras |  |

### 4.2 CGA-2. Cuadro general de antigüedades

**CUADRO GENERAL DE ANTIGÜEDADES DE {{PATRON_RAZON_SOCIAL}}**

Centro de trabajo: {{CENTRO_NOMBRE}} · Versión {{CGA_VERSION}} · Antigüedad calculada al {{CGA_FECHA_CORTE}} · Publicado el {{CGA_FECHA_PUBLICACION}}

La Comisión Mixta del Cuadro General de Antigüedades formula este cuadro con fundamento en el artículo 158 de la Ley Federal del Trabajo y ordena su publicación en {{CGA_LUGARES_PUBLICACION}}.

**Categoría: {{CGA_CATEGORIA}}** (se repite el bloque por cada categoría)

| Núm. | Nombre | Fecha de ingreso reconocida | Antigüedad en la Empresa | Fecha de ingreso a la categoría |
| --- | --- | --- | --- | --- |
| {{N}} | {{TRAB_NOMBRE}} | {{ANTIGUEDAD_FECHA_RECONOCIDA}} | {{CGA_ANTIGUEDAD_TEXTO}} | {{CGA_FECHA_CATEGORIA}} |

**Objeciones.** Si no está de acuerdo con su antigüedad o con su categoría, puede presentar su objeción a más tardar el {{CGA_FECHA_LIMITE_OBJECION}}, en su portal electrónico o por escrito ante cualquier integrante de la Comisión. Indique qué dato es incorrecto y acompañe los documentos que tenga. Si no está conforme con la resolución, puede recurrirla ante el Tribunal laboral competente.

**Alcance.** Este cuadro determina la antigüedad. No otorga por sí mismo derecho a ocupar un puesto; las vacantes se cubren conforme a la Ley[SI SINDICATO = Sí] y al contrato colectivo de trabajo[FIN SI].

[SI CGA_AJUSTADO = Sí]Esta versión sustituye a la versión {{CGA_VERSION_ANTERIOR}} e incluye las correcciones resueltas por la Comisión.[FIN SI]

| Nombre | Representación | Firma |
| --- | --- | --- |
| {{CGA_REP_EMPRESA_NOMBRE}} | Empresa |  |
| {{CGA_REP_TRABAJADORES_NOMBRE}} | Personas trabajadoras |  |

### 4.3 CGA-3. Resolución de objeción

**RESOLUCIÓN DE OBJECIÓN AL CUADRO GENERAL DE ANTIGÜEDADES**

| Dato | Contenido |
| --- | --- |
| Folio | {{CGA_OBJ_FOLIO}} |
| Persona trabajadora | {{TRAB_NOMBRE}} |
| Versión del cuadro | {{CGA_VERSION}} |
| Fecha de la objeción | {{CGA_OBJ_FECHA}} |
| Fecha de la resolución | {{CGA_OBJ_FECHA_RESOLUCION}} |

**1. Objeción.** La persona trabajadora manifestó: {{CGA_OBJ_TEXTO}}

**2. Documentos revisados.** {{CGA_OBJ_DOCUMENTOS}}

**3. Resolución.** [SI CGA_OBJ_RESULTADO = Procedente]La objeción es procedente. La Comisión corrige el dato siguiente: {{CGA_OBJ_CORRECCION}}. La corrección se incluye en la versión ajustada del cuadro.[FIN SI][SI CGA_OBJ_RESULTADO = Improcedente]La objeción es improcedente. El cuadro se conserva sin cambio.[FIN SI][SI CGA_OBJ_RESULTADO = Sin acuerdo]Las representaciones no llegaron a un acuerdo. El dato publicado se conserva y las posturas son: {{CGA_OBJ_POSTURAS}}.[FIN SI]

**4. Razones.** {{CGA_OBJ_RAZONES}}

**5. Derecho de la persona trabajadora.** Si no está conforme, puede recurrir esta resolución ante el Tribunal laboral competente.

| Nombre | Representación | Firma |
| --- | --- | --- |
| {{CGA_REP_EMPRESA_NOMBRE}} | Empresa |  |
| {{CGA_REP_TRABAJADORES_NOMBRE}} | Personas trabajadoras |  |

Recibí esta resolución el {{CGA_OBJ_FECHA_ENTREGA}}. Mi firma acredita la entrega, no mi conformidad.

Firma de {{TRAB_NOMBRE}}: ______________________

[SI NEGATIVA_FIRMA = Sí]La persona trabajadora no quiso firmar. Constan la entrega y su negativa ante {{TESTIGO_1_NOMBRE}} y {{TESTIGO_2_NOMBRE}}, que firman.[FIN SI]

## 5. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Para qué |
| --- | --- | --- | --- |
| CGA_MES_ACTUALIZACION | Empresa | Mes; enero por omisión | Abre la tarea anual |
| CGA_DIAS_OBJECION | Empresa | Entero, días hábiles; 10 por omisión, mayor que 0 | CGA-1 y fecha límite de CGA-2 |
| CGA_DIAS_RESOLUCION | Empresa | Entero, días hábiles; 15 por omisión, mayor que 0 | CGA-1 y alerta a la comisión |
| CGA_LUGARES_PUBLICACION | Empresa | Texto; el portal y el lugar visible del centro por omisión | CGA-2 |
| CGA_LUGAR, CGA_FECHA_ACTA, CGA_HORA | Evento | Texto, fecha y hora; obligatorias | CGA-1 |
| CGA_REP_EMPRESA_NOMBRE, _CARACTER; CGA_REP_TRABAJADORES_NOMBRE, _CARACTER | Evento | Filas por integrante (Propietario o Suplente); mismo número de propietarios por parte; se precargan de D-02 o de otra comisión; las de las personas trabajadoras no pueden ser de confianza | Los tres documentos |
| ANTIGUEDAD_FECHA_RECONOCIDA | Alta o ficha | Fecha; se precarga con FECHA_INICIO; no puede ser posterior a ella; cambiarla exige motivo y documento, y queda en bitácora | CGA-2 |
| ANTIGUEDAD_REVISADA | Evento | Sí/No por persona marcada (2.1); obligatoria para generar | Bloqueo de CGA-2 |
| CGA_FECHA_CORTE, CGA_FECHA_PUBLICACION | Evento | Fechas; el corte no es posterior a la publicación, y la publicación no es anterior a la firma | CGA-2 y cómputo de objeciones |
| CGA_VERSION, CGA_VERSION_ANTERIOR, CGA_AJUSTADO, CGA_CATEGORIA, CGA_ANTIGUEDAD_TEXTO, CGA_FECHA_CATEGORIA, CGA_FECHA_LIMITE_OBJECION | Sistema | Calculadas; la categoría es el puesto y su fecha sale de la última versión de condiciones | CGA-2 |
| CGA_OBJ_FOLIO, CGA_OBJ_FECHA, CGA_OBJ_FECHA_RESOLUCION, CGA_OBJ_FECHA_ENTREGA, CGA_OBJ_TEXTO, CGA_OBJ_DOCUMENTOS, CGA_OBJ_RESULTADO, CGA_OBJ_CORRECCION, CGA_OBJ_RAZONES, CGA_OBJ_POSTURAS | Evento | Folio del sistema; resultado: Procedente · Improcedente · Sin acuerdo; razones obligatorias; corrección obligatoria con Procedente; posturas obligatorias con Sin acuerdo | CGA-3 |

**Se leen, no se capturan:** PATRON_RAZON_SOCIAL, PATRON_RFC, DOMICILIOS_CENTROS_TRABAJO, SINDICATO, SINDICATO_NOMBRE, DESIGNACION_OBRERA, FECHA_ELECCION, REP_NOMBRE, CMRIT_DURACION_CARGO_ANIOS, FECHA_INICIO, REINGRESO_ALERTA_DIAS, CENTRO_NOMBRE y TRAB_NOMBRE. **Bloque de negativa a firmar (CGA-3), igual que en permisos y licencias:** NEGATIVA_FIRMA (evento, Sí/No; No por omisión), TESTIGO_1_NOMBRE y TESTIGO_2_NOMBRE (evento; obligatorios con Sí). FECHA_ELECCION es la fecha de la jornada en que se eligió (la segunda, si la hubo).

**Cambios en otros documentos (aprobados por el usuario el 21/12/2026):** aviso de privacidad, 3 k) (paquete, cambio 41); kit de PTU v1.5, COMISIONES_ELECCION; plan anual v1.2, fila RH-CGA. No cambian el contrato, el RIT ni los cálculos de los módulos 4 y 11.

## 6. Casos de prueba

| Caso | Resultado esperado |
| --- | --- |
| Persona con reingreso 20 días después de su baja, con `REINGRESO_ALERTA_DIAS` mayor que 20 | Marcada para revisión; el cuadro no se genera hasta confirmarla |
| `ANTIGUEDAD_FECHA_RECONOCIDA` posterior a `FECHA_INICIO` | No se permite |
| Objeción procedente | CGA-3, corrección de la fecha y versión ajustada; el plazo de las demás personas no cambia |
| Resultado «Sin acuerdo» sin posturas | No se genera CGA-3 |
| Ingreso posterior a la fecha de corte | No aparece hasta la siguiente actualización |
| Persona sin conformidad que presenta su objeción fuera de plazo | Queda para la siguiente actualización, salvo error evidente |
| La persona que objeta es representante propietaria de las personas trabajadoras | No puede votar ni firmar como integrante; el sistema pide a su suplente o a quien designe su representación |
