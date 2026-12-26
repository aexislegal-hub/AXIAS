# Política de trabajo flexible (COMP-TF)

Hilo «Separar política de trabajo flexible» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.2 (26/12/2026) · Estado: **aprobado por el usuario el 22/12/2026** (v1.0; ajuste de la v1.0.1, con la especificación para programación); v1.1, aceptada por el usuario el 23/12/2026 (revisión cruzada); v1.2, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 209).

**Origen:** corte 2, versión final, sección VII.1 (`axia-compliance/cortes/Corte - Política de trabajo flexible.md`, PR 136). El análisis, los escenarios, el impacto en el sistema y las decisiones TF1 a TF3 siguen en el corte.

**Cambios de la v1.2 (26/12/2026, Nota de Cerebro; revisión final):** 1.3, familiares en caso de fallecimiento; 1.4, cada frase con su condición; 2.2, la decisión se comunica antes de aplicarla; 3.2, quién recibe los avisos en turnos sin Recursos Humanos; 3.3, si no hay relevo; 3.4, desde cuándo rige el horario temporal y cuándo puede negarse; 3.5, sin permiso que corresponda y mientras corre el plazo; 3.6, datos que se pueden cubrir y explicación; 3.7, renovación, reserva del horario y protocolo; 4.1, periodo de prueba; 4.2, tipo de jornada; 4.3, renovación sin respuesta; 4.4, salvedad; 5.1, sin dirección del área y conflicto; 5.3 y 5.4, turnos y motivos prohibidos; 6.4, quién revisa y en qué plazo; 6.5, falta de firma; 7.2 a 7.4, aviso con causa, recordatorio sin efecto, nueva solicitud y revisión; 9.1 a 9.3; 10.1, negativa a firmar y qué cambios piden firma; 10.2; firma con el carácter de quien representa; Anexos 1 y 2 (DR-1). Ningún numeral se renumera. Cambian el apartado 3 y dos definiciones: piden **acuerdo nuevo con el personal** donde ya lo hubo, y firma nueva de quienes la firman (apartados 2 a 7). Una variable nueva: COMPLIANCE_TF_GUARDIA, que no se imprime. Los textos comunes con COMP-HJ (5.1, 5.4, 6.4, 7.3 y 10.1) dicen lo mismo en las dos políticas. Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de trabajo flexible.md`.

**Cambio de la v1.1 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** 3.7, Recursos Humanos aplica el horario temporal «a más tardar al día siguiente» (antes, «el día hábil siguiente»), igual que COMP-HJ 8.1 y NOM037-PT. Hallazgo 11.

**Cambio de la v1.0.1 (22/12/2026, PR 150):** 2.1, última frase nueva: el rol de cada periodo que siga reglas ya consultadas no requiere otra consulta (ET1).

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Si se omiten apartados condicionados, el sistema renumera los siguientes y ajusta las remisiones. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 22/12/2026, PL-24) y a Axia RH (RH-26) y pueden cambiar al registrarse.

**Acuse:** firma de las jefaturas y de quien tenga un horario flexible (en el COMP-TS de su autorización); registro de lectura del resto, versión por versión. Es obligatoria desde el acuse o desde la constancia de negativa ante dos testigos (10.1). **Folio:** sin folio; se controla por versión y acuse. **Formatos:** COMP-TS (solicitud y acuerdo de horario flexible) y COMP-HR (recordatorio de condiciones, común con COMP-HJ). **Capacitación:** jefaturas y quien inicia un horario flexible (CYA-12 y CYA-20). **Relación con COMP-HJ:** el horario flexible salió de esa política el 22/12/2026; COMP-HJ solo regula los días en casa. **Teletrabajo:** su horario flexible se rige por NOM037-PT.

---

[Condición de generación, no se imprime: para toda empresa con Axia Compliance activa. Los apartados 4 a 7 solo con COMPLIANCE_HIB_FLEX = Sí; sin ellos, los apartados 8 a 10 se imprimen como 4 a 6. El sistema identifica los apartados por clave, no por número.]

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de trabajo flexible
- Clave: COMP-TF
- Versión: {{COMPLIANCE_TF_VERSION}} · Vigente desde: {{COMPLIANCE_TF_FECHA}}
- Aplica a: Todas las personas trabajadoras]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cómo participan las personas trabajadoras en la definición de sus horarios y qué apoyo reciben ante una emergencia familiar[SI COMPLIANCE_HIB_FLEX = Sí], y cómo se solicita, se autoriza, se cambia y termina un horario flexible[FIN SI]. Su fin es que el trabajo pueda conciliarse con la vida personal y familiar, como medida de prevención de los riesgos psicosociales. Desarrolla el Reglamento Interior de Trabajo y no lo modifica.[SI RIT_POLITICA_NOMBRE_ANTERIOR = Sí] En lo que se refiere al horario flexible, sustituye a la política de trabajo híbrido y jornada flexible que menciona ese Reglamento.[FIN SI]

1.2. Aplica a todas las personas trabajadoras, en todos los centros de trabajo y turnos.

1.3. Para esta política:

- **Horario pactado** es el de entrada y salida que fija el contrato o que corresponde al turno o al rol de la persona.
[SI COMPLIANCE_HIB_FLEX = Sí]
- **Horario flexible** es un horario de entrada y salida distinto del pactado, con la misma duración de la jornada, las mismas pausas y el mismo tipo de jornada, autorizado por un tiempo determinado.
[FIN SI]
- **Emergencia familiar** es un hecho imprevisto, de los que señala el apartado 3.1, que exige la presencia o la atención inmediata de la persona trabajadora.
- **Familiares** son su cónyuge o pareja, sus hijas e hijos, su madre y su padre, sus hermanas y hermanos, y quienes vivan con ella o dependan de su cuidado. En un fallecimiento, también los demás que señale el Reglamento Interior de Trabajo.

[SI DIAS_EN_CASA_EMPRESA = Sí]
1.4. No regula los días de trabajo en casa, que se rigen por la política de trabajo híbrido.[SI TELETRABAJO_EMPRESA = Sí] Quien está en teletrabajo pide su horario flexible conforme a la política de teletrabajo; los apartados 2 y 3 sí le aplican.[FIN SI]
[FIN SI]
[SI DIAS_EN_CASA_EMPRESA = No y TELETRABAJO_EMPRESA = Sí]
1.4. Quien está en teletrabajo pide su horario flexible conforme a la política de teletrabajo; los apartados 2 y 3 sí le aplican.
[FIN SI]

#### 2. Participación en los horarios

2.1. Cuando las condiciones del trabajo lo permitan, la jefatura escucha a las personas antes de definir o cambiar los horarios, los turnos, los roles o los descansos de su área. Les explica la propuesta y sus razones, y les da al menos tres días hábiles para opinar. El rol de cada periodo que siga reglas ya consultadas no requiere una nueva consulta.

2.2. Antes de aplicar el cambio les comunica la decisión, qué propuestas se adoptaron y por qué no se adoptaron las demás. La propuesta, las opiniones y la decisión se registran en la Plataforma.

2.3. Si el cambio es urgente, puede aplicarse antes. En ese caso, la jefatura escucha a las personas dentro de los tres días hábiles siguientes y corrige lo que sea posible.

2.4. Una vez al año, Recursos Humanos pregunta al personal de cada centro de trabajo si su horario le dificulta atender su vida personal y familiar, y qué cambios propone. Las respuestas no llevan nombre. Recursos Humanos entrega los resultados a la Dirección y comunica al personal las medidas que se adopten.

2.5. La participación no sustituye el acuerdo de la persona cuando la Ley lo exige para cambiar sus condiciones de trabajo[SI SINDICATO = Sí], ni lo que disponga el contrato colectivo[FIN SI]. Tampoco retrasa los ajustes de horario que ordene una reforma de la Ley.

#### 3. Emergencias familiares

3.1. Son emergencias familiares:

a) el accidente, la enfermedad repentina, la hospitalización o el fallecimiento de un familiar;

b) el cierre imprevisto de la escuela, la guardería o el centro de cuidado de un familiar, o la ausencia imprevista de quien lo cuida, cuando nadie más pueda hacerse cargo;

c) una situación que ponga en peligro la seguridad de un familiar, incluida su desaparición; y

d) un siniestro en el domicilio, como un incendio, una inundación o una fuga de gas.

[SI COMPLIANCE_TF_ACUERDO_FECHA ≠ vacío]
Estos casos y los apoyos de este apartado se acordaron con las personas trabajadoras el {{COMPLIANCE_TF_ACUERDO_FECHA}}.
[FIN SI]

3.2. La persona avisa por cualquier medio a su jefatura o, si no le responde, a Recursos Humanos. Quien recibe el aviso autoriza en ese momento la salida, la llegada posterior o la ausencia de ese día. En los turnos en que no haya personal de Recursos Humanos, la Empresa designa a quien recibe estos avisos y lo da a conocer. La solicitud formal se completa al regresar.

3.3. Si la persona atiende una tarea que no puede quedar sola, la jefatura organiza el relevo de inmediato. Si no hay quien la releve, la jefatura asume la tarea o la detiene de forma segura.

3.4. Si la emergencia lo requiere, la persona puede pedir además un horario temporal distinto, hasta por {{COMPLIANCE_TF_DIAS_EMERGENCIA}} días naturales. Su jefatura o Recursos Humanos responde el mismo día o, si ya terminó la jornada de quien decide, antes de que empiece la siguiente jornada de la persona. El horario temporal conserva la duración y el tipo de jornada, las pausas y los días de descanso. Solo puede negarse si no cumple estas condiciones o si dejaría sola una tarea que requiere relevo, y en ese caso se propone otro horario o un permiso. Rige desde que se autoriza; el acuerdo se firma dentro de los dos días hábiles siguientes y la persona puede terminarlo antes. Puede pedirlo también quien esté en periodo de prueba o de capacitación inicial.

3.5. El tiempo que no se trabaje por una emergencia familiar comprobada no es falta ni retardo, aunque el permiso no se haya pedido con anticipación. Se tramita con el permiso del Reglamento Interior de Trabajo que corresponda a la causa, con goce o sin goce de salario según ese permiso; si ninguno corresponde, como permiso sin goce de salario. Mientras corre el plazo para comprobar la emergencia, ese tiempo no se registra como falta ni retardo.

3.6. La persona comprueba la emergencia en el plazo que el Reglamento Interior de Trabajo fija para los permisos, con cualquier documento que muestre el hecho y su fecha. Si no existe un documento, basta una explicación por escrito que Recursos Humanos pueda verificar. No se piden diagnósticos ni detalles médicos, y la persona puede cubrir los datos que no hagan falta. Si no comprueba la emergencia, Recursos Humanos la escucha antes de resolver si el tiempo fue un permiso sin goce de salario o una falta.

3.7. Quien necesite cambiar su horario porque vive una situación de violencia familiar lo pide directamente a Recursos Humanos, que aplica un horario temporal a más tardar al día siguiente. Ese horario conserva la duración y el tipo de jornada, y se renueva si la persona lo pide. Recursos Humanos no le pide pruebas ni detalles, y a la jefatura le informa solo el nuevo horario. Nadie da a conocer el horario de la persona a quien no lo necesite para el trabajo. Si quien la agrede trabaja en la Empresa, la persona puede pedir además las medidas de protección del protocolo para prevenir la discriminación y atender la violencia laboral, el acoso y el hostigamiento sexual.

[SI COMPLIANCE_HIB_FLEX = Sí]
#### 4. Horario flexible

4.1. Pedir un horario flexible es un derecho de toda persona trabajadora[SI COMPLIANCE_HIB_PERIODO_PRUEBA = Sí] desde que concluye su periodo de prueba o de capacitación inicial, cuando lo tenga[FIN SI]. Obtenerlo depende de los criterios del apartado 5, que se aplican igual a todas las personas. Puede pedirse:

[SI COMPLIANCE_HIB_FLEX_TIPOS contiene Escalonado]
- **horario escalonado:** una hora de entrada y una de salida fijas, distintas de las del horario pactado. Quien trabaja con rol o con descanso rotativo lo pide como un ajuste igual en la entrada y la salida de cada turno.
[FIN SI]
[SI COMPLIANCE_HIB_FLEX_TIPOS contiene Banda de entrada]
- **banda de entrada:** la entrada a cualquier hora dentro de los {{COMPLIANCE_HIB_FLEX_BANDA_MIN}} minutos siguientes a la hora pactada, y la salida al cumplir la jornada. La tolerancia del Reglamento Interior de Trabajo se cuenta a partir del final de la banda. No se ofrece a quien trabaja con rol o con descanso rotativo.
[FIN SI]

4.2. El horario flexible no cambia la duración ni el tipo de la jornada (diurna, mixta o nocturna), las pausas, los días de descanso ni el salario. Un cambio de ese tipo, una distribución distinta de la jornada en la semana o un horario permanente se pactan por escrito como modificación del contrato.

4.3. Se autoriza por escrito hasta por {{COMPLIANCE_HIB_FLEX_VIGENCIA_MESES}} meses y puede renovarse con una nueva solicitud. La Plataforma avisa a la persona 15 días antes de que venza. Si no se renueva, al día siguiente vuelve a su horario pactado. Si pidió la renovación antes del vencimiento y no ha recibido respuesta, conserva el horario hasta recibirla, por 15 días naturales como máximo.

4.4. El registro de jornada, los retardos, las horas extra y la desconexión se cuentan conforme al horario autorizado. Fuera de él, la persona no está obligada a atender comunicaciones de trabajo, salvo en los casos que prevén el contrato y la Ley. El horario flexible nunca se usa para alargar la jornada.

#### 5. Quién decide y con qué criterios

5.1. Decide la jefatura inmediata, con el visto bueno de Recursos Humanos. Si entre la persona y su jefatura hay una queja o denuncia en trámite, o si la persona lo prefiere y así lo marca en su solicitud, decide la dirección del área con Recursos Humanos. Nadie tiene que explicar esa preferencia. Si no hay dirección del área, o si es la misma jefatura, decide Recursos Humanos. Nadie decide, da el visto bueno ni revisa una respuesta sobre su propia solicitud o la de una persona con la que tiene una queja o denuncia en trámite; en su lugar lo hace quien designe la Dirección.

5.2. Para decidir se consideran solo estos criterios:

- que las funciones puedan realizarse en ese horario sin afectar la atención a otras personas, la operación de los equipos ni la seguridad;
- que el área conserve el personal que necesita en cada momento de la operación;
[SI COMPLIANCE_HIB_PERIODO_PRUEBA = Sí]
- que la persona haya concluido su periodo de prueba o de capacitación inicial, cuando lo tenga;
[FIN SI]
- que la persona no quede sola en una tarea que requiera compañía o supervisión, y que se respeten sus pausas y su descanso entre jornadas.

5.3. Si varias personas piden un horario que no puede darse a todas, la jefatura les propone turnarse antes de negarlo. En el orden de los turnos puede dar preferencia a quien tenga responsabilidades familiares o de cuidado.

5.4. Nunca se considera en contra de la persona su sexo, género, orientación sexual, embarazo, estado civil, responsabilidades familiares o de cuidado, edad, condición de salud, discapacidad, condición social, origen étnico o nacional, religión, opiniones, afiliación sindical o cualquier otro motivo que la Ley prohíba, ni que haya presentado una queja o denuncia.

5.5. Quien necesite otro horario por una condición de salud o una discapacidad puede pedirlo como ajuste razonable conforme al Reglamento Interior de Trabajo, sin explicar su condición en la solicitud. Los derechos por embarazo y lactancia se otorgan conforme a la Ley y no dependen de esta política.

#### 6. Solicitud y respuesta

6.1. La persona presenta su solicitud en la Plataforma o en el formato de solicitud y acuerdo de horario flexible. Indica el horario que pide, desde qué fecha, hasta cuándo y, si quiere, el motivo. No incluye datos de salud ni de otras personas.

6.2. La Empresa responde por escrito dentro de los {{DIAS_RESPUESTA_DIAS_EN_CASA}} días naturales siguientes. La respuesta:

a) autoriza lo solicitado;

b) lo autoriza con ajustes, que se explican; o

c) lo niega, con el criterio del apartado 5.2 que no se cumple, la razón concreta y la fecha a partir de la cual puede pedirse de nuevo, que no excede de {{COMPLIANCE_HIB_MESES_NUEVA_SOLICITUD}} meses. Si las circunstancias cambian antes, puede pedirse de inmediato.

6.3. Si no hay respuesta en ese plazo, la solicitud pasa a Recursos Humanos, que responde dentro de los tres días hábiles siguientes. La falta de respuesta no autoriza a trabajar en otro horario.

6.4. La persona puede pedir a Recursos Humanos que se revise una negativa. La revisa una persona que no participó en la respuesta, de Recursos Humanos o de la Dirección, y contesta por escrito dentro de los tres días hábiles siguientes. Si considera que fue discriminatoria o una represalia, puede además denunciarlo[SI CANAL_DENUNCIAS ≠ vacío] por {{CANAL_DENUNCIAS}}[FIN SI].

6.5. El horario flexible empieza al día siguiente de que la persona y la Empresa firman el acuerdo, o en la fecha posterior que este señale. Si no se firma dentro de los 30 días naturales siguientes a la respuesta, la autorización queda sin efecto y la persona puede volver a pedirlo.

#### 7. Cambio y terminación

7.1. **A petición de la persona.** Puede volver a su horario pactado al día siguiente de avisarlo o en la fecha que indique, sin explicar la causa.

7.2. **Por causas de la operación.** La Empresa puede terminar el horario flexible, o proponer otro, con el visto bueno de Recursos Humanos y con {{COMPLIANCE_TF_AVISO_DIAS}} días naturales de aviso por escrito que explique la causa, cuando:

a) cambien las funciones de la persona o su equipo de trabajo;

b) la operación requiera su presencia en el horario pactado, por razones que se documentan; o

c) se reorganice el área.

Estas causas se aplican igual a todas las personas que estén en la misma situación. Si la persona no acepta el horario que se le propone, vuelve a su horario pactado al terminar el plazo de aviso.

7.3. **Por falta de sus condiciones.** Las condiciones del horario flexible son cumplirlo y registrar la jornada. Un retardo aislado no basta para terminarlo. Cuando una condición no se cumpla:

a) la Empresa envía a la persona un recordatorio escrito con los hechos concretos;

b) la persona puede dar su explicación en la Plataforma dentro de los {{COMPLIANCE_HIB_DIAS_EXPLICACION}} días hábiles siguientes. Si la explicación justifica el hecho, el recordatorio queda sin efecto; y

c) si la misma condición se incumple de nuevo dentro de los {{COMPLIANCE_HIB_MESES_RECORDATORIO}} meses siguientes, la Empresa puede terminar el horario flexible con {{COMPLIANCE_TF_AVISO_DIAS}} días naturales de aviso por escrito.

Quien pierda el horario flexible por esta causa puede pedirlo de nuevo pasados {{COMPLIANCE_HIB_MESES_NUEVA_SOLICITUD}} meses.

7.4. Terminar un horario flexible no es una medida disciplinaria, no se registra como antecedente y no disminuye el salario ni las demás condiciones de trabajo. Si el hecho es además una falta al Reglamento Interior de Trabajo, se atiende por separado conforme a este. La persona puede pedir que se revise la terminación conforme al apartado 6.4. Pedir la revisión no suspende la decisión.
[FIN SI]

#### 8. Responsabilidades

8.1. **Personas trabajadoras:** avisar y comprobar sus emergencias[SI COMPLIANCE_HIB_FLEX = Sí], cumplir el horario autorizado y trabajar en otro horario solo con autorización[FIN SI].

8.2. **Jefaturas:** escuchar antes de cambiar los horarios, autorizar en el momento las salidas por emergencia y organizar los relevos[SI COMPLIANCE_HIB_FLEX = Sí], responder las solicitudes en plazo y con los criterios del apartado 5, y no tolerar horarios sin autorización[FIN SI].

8.3. **Recursos Humanos:** hacer la consulta anual, atender los avisos que la jefatura no conteste y revisar cada semestre, por área y por sexo y sin datos de cada persona, las emergencias atendidas[SI COMPLIANCE_HIB_FLEX = Sí] y las solicitudes autorizadas, negadas y terminadas[FIN SI], para corregir criterios desiguales.

#### 9. Cumplimiento y datos

9.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo, con audiencia previa. También incumple quien simule una emergencia o presente un comprobante falso, y la jefatura que impida la salida por una emergencia o no organice el relevo. Esta política no establece medidas disciplinarias propias, ni limita la rescisión que proceda conforme a la Ley Federal del Trabajo o las denuncias ante la autoridad.

9.2. Nunca son motivo de sanción, de trato distinto ni de una evaluación desfavorable: opinar sobre los horarios, avisar de buena fe una emergencia familiar[SI COMPLIANCE_HIB_FLEX = Sí], pedir un horario flexible o dejarlo, recibir una negativa, pedir que se revise[FIN SI], ejercer la desconexión o comunicar una situación de violencia familiar.

9.3. Los motivos y los comprobantes los consultan solo la persona, quien decide o revisa la respuesta y Recursos Humanos, en lo que necesiten. Las opiniones del apartado 2.1 las consultan solo la jefatura y Recursos Humanos. Los comprobantes de una emergencia y lo relacionado con el apartado 3.7 los consulta solo Recursos Humanos.

#### 10. Difusión, firma y revisión

10.1. Esta política se publica en la Plataforma. La firman las jefaturas[SI COMPLIANCE_HIB_FLEX = Sí] y quienes tengan un horario flexible[FIN SI]; las demás personas confirman su lectura. Obliga a cada persona desde que la firma o confirma su lectura. Si alguien se niega, la entrega se hace constar ante dos testigos y la política la obliga desde ese día. Los derechos que reconoce no dependen de ese acuse. Los cambios en los apartados [SI COMPLIANCE_HIB_FLEX = Sí]2 a 7[FIN SI][SI COMPLIANCE_HIB_FLEX = No]2 y 3[FIN SI] requieren una nueva firma de quienes la firman; los demás se comunican para su lectura.

10.2. La Empresa la revisa cada año, con los resultados de la consulta del apartado 2.4, y cuando cambien la Ley, el Reglamento Interior de Trabajo o la norma oficial sobre riesgos psicosociales. Los casos y los apoyos del apartado 3, y quiénes se consideran familiares, se modifican de común acuerdo con las personas trabajadoras. Cada versión se comunica con acuse.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}, {{REP_CARACTER}}
{{FIRMA_SELLO_EMPRESA}}

#### Anexo 1. Diagrama de esta política

[SI COMPLIANCE_HIB_FLEX = Sí]
Resume los apartados 2 a 7 de esta política. Los números entre paréntesis remiten a sus numerales. Si difiere del texto, rige el texto.

[Diagrama: `diagramas/COMP-TF.html`]
[FIN SI]
[SI COMPLIANCE_HIB_FLEX = No]
Resume los apartados 2 y 3 de esta política. Los números entre paréntesis remiten a sus numerales. Si difiere del texto, rige el texto.

[Diagrama: `diagramas/COMP-TF sin horario flexible.html`]
[FIN SI]

#### Anexo 2. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica esta política.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y normas** | |
| Ley Federal del Trabajo (DOF 01/04/1970) | Condiciones de trabajo sin discriminación y su cambio de común acuerdo (2.5[SI COMPLIANCE_HIB_FLEX = Sí], 4.2, 5.4[FIN SI]); [SI COMPLIANCE_HIB_FLEX = Sí]jornada (1.3, 4.2, 4.4); [FIN SI]rescisión (9.1) |
| [SI COMPLIANCE_HIB_FLEX = Sí]Ley Federal para Prevenir y Eliminar la Discriminación (DOF 11/06/2003) | Motivos que no pueden considerarse y ajustes razonables (5.4, 5.5)[FIN SI] |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Datos de salud y acceso limitado a motivos y comprobantes (3.6, 3.7, [SI COMPLIANCE_HIB_FLEX = Sí]6.1, [FIN SI]9.3) |
| NOM-035-STPS-2018, Factores de riesgo psicosocial en el trabajo-Identificación, análisis y prevención (DOF 23/10/2018) | Participación en los horarios y apoyo en emergencias familiares (2, 3) |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Permisos, comprobación, registro de jornada, conductas y procedimiento disciplinario (1.1, 3.5, 3.6, [SI COMPLIANCE_HIB_FLEX = Sí]5.5, 7.4, [FIN SI]9.1) |
| Contrato individual de trabajo | Horario pactado (1.3) |
| [SI SINDICATO = Sí]Contrato colectivo de trabajo | Reglas sobre horarios (2.5)[FIN SI] |
| Protocolo para prevenir la discriminación y atender la violencia laboral, el acoso y el hostigamiento sexual | Medidas de protección (3.7) |
| [SI COMPLIANCE_HIB_FLEX = Sí]Formatos de solicitud y acuerdo de horario flexible y de recordatorio de condiciones | Solicitud, acuerdo y recordatorio (3.4, 6.1, 7.3)[FIN SI] |
| [SI COMPLIANCE_HIB_FLEX = No]Formato de solicitud y acuerdo de horario temporal | Horario temporal (3.4)[FIN SI] |
| [SI DIAS_EN_CASA_EMPRESA = Sí]Política de trabajo híbrido | Días de trabajo en casa (1.4)[FIN SI] |
| [SI TELETRABAJO_EMPRESA = Sí]Política de teletrabajo | Horario de quien está en teletrabajo (1.4)[FIN SI] |

---

[Notas de diseño, no se imprimen:
- 1.1, frase puente: C16. RIT_POLITICA_NOMBRE_ANTERIOR es Sí mientras el RIT depositado del cliente nombre la política anterior.
- 2: NOM-035, 8.2 e) 1). «Cuando las condiciones del trabajo lo permitan» es el texto de la norma y se conserva a propósito.
- 3: NOM-035, 8.2 e) 3) y 10.2. La lista de 3.1 y la definición de familiares son propuesta nuestra; cada empresa las acuerda con su personal y puede ampliarlas.
- 3.2: usa la regla del RIT para casos urgentes (aviso primero, solicitud al regresar). No crea una salida sin autorización. Quien recibe los avisos en turnos sin Recursos Humanos sale de COMPLIANCE_TF_GUARDIA; no se imprime, para que un cambio de persona no pida versión nueva.
- 3.5 no promete goce de salario: remite al permiso. Prometerlo aquí contradiría el catálogo que cada cliente edita. «Permiso sin goce» es el que Recursos Humanos ya puede elegir en el módulo de permisos (3.5, punto 5).
- 3.7: criterio de COMP-HJ 8.1; la norma permite pedir comprobación y aquí se renuncia a ella por seguridad de la persona. Los 90 días de cada acuerdo (ET2) quedan en la especificación.
- 4 a 7: decisiones H1, H2, H4 y H5; EP1 (5.1) y EP2 (4.1).
- 7.2 no incluye la evaluación del desempeño (corte, sección III).
- 5.1, 5.4, 6.4, 7.3 y 10.1: textos comunes con COMP-HJ. Si uno cambia, cambia el otro.
- 10.1: misma regla que COMP-TI 15.2 y COMP-EM 14.2, con lectura además de firma. Nunca vale hacia atrás. «Los derechos no dependen de ese acuse»: el apoyo en una emergencia se da aunque la persona no haya firmado.
- Anexo 1: con COMPLIANCE_HIB_FLEX = No se usa el diagrama sin la parte de horario flexible. Si cambia un numeral que cita, se revisa en el mismo cambio.
- 9.1 remite al catálogo de conductas del RIT sin nombrarlo.]
