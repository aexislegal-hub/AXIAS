# Política de registro de jornada (COMP-RJ)

Hilo 5 de Axia Compliance (registro de jornada), con autorización del Cerebro de Axia Compliance · 18/12/2026 · Versión 1.3 (26/12/2026) · Estado: **aprobado por el usuario en revisión final el 18/12/2026**; el cambio de la v1.1 lo ordenó el usuario el 21/12/2026; v1.2, aceptada por el usuario el 23/12/2026 (revisión cruzada); v1.3, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 205).

**Origen:** corte 4, versión final, del hilo 5, sección VII.1 (`axia-compliance/cortes/Corte - Política de registro de jornada.md`, PR 21). El análisis, las disposiciones de la STPS (DOF 16/12/2026), los escenarios, el impacto en el sistema y las decisiones J1 a J5 siguen en el corte.

**Cambios de la v1.3 (26/12/2026, Nota de Cerebro; revisión final):** 1.2, la exención se imprime siempre y dice qué reglas aplican a las personas exentas; 1.3; 2.3, personal de servicios especializados; 3.1 y 3.2, texto sin ventana; 3.4 y 4.3, siniestro; 3.5 y 3.6, nuevos: horario del día y hora real; 4.2 y 4.5, presión para responder y autoridad; 5.1, 5.2, 5.4 y 7.2, por escrito si la Plataforma no lleva la jornada, plazo sin cifra y registros que no cuentan; 6.1 y 6.2, aviso tardío y datos biométricos; 7.1 y 7.3; 8, datos biométricos solo si se usan y quién consulta; 9.1, nuevo: negativa a firmar y qué cambios piden firma; bloque de firma y Anexo 1 (DR-1). Ningún numeral se renumera; 8 y 9 se dividen. Pide firma nueva (apartados 3, 4 y 5). Sin variables nuevas. Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de registro de jornada.md`.

**Cambio de la v1.2 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** 8, la ubicación se menciona solo si la Empresa la captura (REGISTRO_GEOLOC, de Axia RH) y se aclara que no se captura en los días en casa (RIT, art. 22.2; módulo 9). Hallazgo 5.

**Cambio de la v1.1 (21/12/2026, Nota de Cerebro; decisión del usuario, J6):** se quitó el 2.3 (uniforme y equipo de protección personal) y 2.4 y 2.5 pasaron a ser 2.3 y 2.4. Ningún otro apartado los citaba. La política ya no menciona ese tiempo; rige el RIT, art. 9, que no cambia y lo cuenta como jornada.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (PL-11) y a Axia RH (RH-13) y pueden cambiar al registrarse.

**Acuse:** firma (J4); firma nueva solo si cambian los apartados 3, 4 o 5 o se agrega una obligación (ER1; 9.1). Es obligatoria desde el acuse (RIT, art. 4) o desde la constancia de negativa ante dos testigos. **Folio:** sin folio; se controla por versión y acuse. **Formatos:** ninguno; la confirmación del apartado 5 es una pregunta de la Plataforma o, si esta no lleva la jornada, de Recursos Humanos por escrito. **Capacitación:** al ingreso y con cada cambio del sistema (Disposición Décima Primera, fr. III; CYA-4).

**Condición del Reglamento (Nota de Cerebro, 21/12/2026):** Axia RH ya atendió RH-13. `RIT_VENTANA_REGISTRO` pasa a Sí cuando el cliente deposita el RIT con la ventana; antes, se imprime el texto sin ventana. `REGISTRO_JORNADA_EXENTO` ya existe en el alta (No por omisión).

**Nota de Cerebro (22/12/2026, carátula aprobada por el usuario):** el título y la línea de versión y vigencia pasan a la carátula común (`Carátula de las políticas.md`). El texto no cambia y conserva su versión.

---

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de registro de jornada
- Clave: COMP-RJ
- Versión: {{COMPLIANCE_RJ_VERSION}} · Vigente desde: {{COMPLIANCE_RJ_FECHA}}
- Aplica a: Las personas trabajadoras que registran su jornada]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cuándo y cómo se registran la entrada, la salida y los demás eventos de la jornada, qué hacen las jefaturas para que el registro refleje el tiempo realmente trabajado y cómo se aclaran los registros que no coinciden con el horario. Desarrolla los artículos del Reglamento Interior de Trabajo sobre inicio y término de la jornada, registro, tolerancia y tiempo extraordinario, y no los contradice.

1.2. Aplica a todas las personas trabajadoras que registran su jornada, en los centros de trabajo, en los lugares donde realicen comisiones, en las instalaciones de clientes y en los días en casa. No están obligadas a registrar su jornada las personas de confianza o con puestos de dirección, gerencia, jefatura o supervisión a quienes la Empresa se lo comunique por escrito, salvo que decidan hacerlo. La exención no cambia su jornada, sus descansos ni su tiempo extraordinario. Respecto de ellas rigen los numerales 3.4, 4.2 a 4.5 y 7.2 y los apartados 8 y 9.

1.3. El registro de jornada sirve de prueba del tiempo trabajado, para la Empresa y para cada persona. Por eso debe reflejar exactamente cuándo se empieza y cuándo se termina de trabajar: ni tiempo trabajado sin registrar, ni tiempo registrado sin trabajar.

#### 2. Qué se registra

2.1. Cada persona registra personalmente su entrada y su salida en {{SISTEMA_REGISTRO_NOMBRE}}, conforme al Reglamento Interior de Trabajo.

[SI CHECADOR_REGISTRA_COMIDA = Sí]
2.2. También registra el inicio y el término de su tiempo de comida y de sus reposos, y la salida y el regreso cuando tenga autorización para ausentarse durante la jornada.
[FIN SI]
[SI CHECADOR_REGISTRA_COMIDA = No]
2.2. También registra la salida y el regreso cuando tenga autorización para ausentarse durante la jornada.
[FIN SI]

2.3. Quien inicie o termine su jornada fuera del centro de trabajo, en una comisión, en la instalación de un cliente o en su domicilio, la registra en el lugar y por el medio que corresponden a ese caso según el Reglamento Interior de Trabajo y su contrato.[SI REPSE_EMPRESA = Sí] Quien preste servicios especializados en instalaciones de clientes registra además cada llegada a ellas y cada salida.[FIN SI]

2.4. Al ingresar y con cada cambio del sistema, la Empresa capacita a cada persona para registrar su entrada y su salida, reportar incidencias y consultar sus registros.

#### 3. Cuándo se registra

[SI RIT_VENTANA_REGISTRO = Sí]
3.1. La entrada se registra dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos anteriores a la hora de entrada del turno y, a más tardar, al terminar la tolerancia. La salida se registra al terminar la jornada y dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos posteriores a la hora de salida.

3.2. Conforme al Reglamento Interior de Trabajo, el tiempo entre un registro hecho dentro de esos minutos y la hora del turno no es tiempo de trabajo. Es tiempo libre: la persona puede esperar, tomar alimentos o conversar, pero no realiza labores ni preparativos de su puesto, y nadie puede pedírselo. Si la persona sí laboró ese tiempo, puede aclararlo y se le paga.
[FIN SI]
[SI RIT_VENTANA_REGISTRO = No]
3.1. La entrada se registra a partir de la hora de entrada del turno y, a más tardar, al terminar la tolerancia. La salida se registra en cuanto termina la jornada, a la hora de salida del turno.

3.2. Conforme al Reglamento Interior de Trabajo, la jornada inicia con el registro de entrada y termina con el de salida. Por eso nadie registra antes de su hora de entrada ni demora el registro de su salida, salvo que tenga una orden de tiempo extraordinario.
[FIN SI]

3.3. Quien llegue antes puede esperar en las áreas comunes sin realizar labores ni presentarse en su puesto. Esta política es la autorización de la Empresa para esa permanencia. Fuera de ese tiempo, la permanencia en las instalaciones sigue requiriendo autorización de la jefatura.

3.4. Cuando la operación requiera iniciar antes o terminar después, la jefatura emite la orden de tiempo extraordinario antes de que inicie ese tiempo, por la Plataforma o por escrito. Con esa orden, el registro se hace a la hora indicada en ella. En un siniestro o riesgo inminente, la jornada puede prolongarse sin orden previa por el tiempo indispensable; ese tiempo también se registra y se paga.

3.5. Las horas de entrada y de salida son las del horario de la persona para ese día, con los cambios que la Empresa haya autorizado.

3.6. Siempre se registra la hora real. Quien llegue después de la tolerancia o se retire antes registra en ese momento; los retardos y las salidas sin autorización se atienden conforme al Reglamento Interior de Trabajo.

#### 4. Lo que nadie puede hacer

4.1. Trabajar antes de registrar la entrada o después de registrar la salida.

4.2. Pedir, sugerir o permitir que otra persona registre su salida y siga trabajando, que trabaje antes de registrar su entrada o que responda que no laboró cuando sí lo hizo.

4.3. Asignar tareas, reuniones o capacitaciones fuera del horario, salvo en el siniestro del numeral 3.4, sin orden de tiempo extraordinario o sin el acuerdo y el pago que prevé el Reglamento Interior de Trabajo.

4.4. Registrar la asistencia de otra persona o alterar un registro, en los términos del Reglamento Interior de Trabajo.

4.5. Quien reciba presiones para trabajar sin registrar o para ocultar que laboró puede denunciarlo por {{CANAL_DENUNCIAS}} o ante la autoridad laboral. La Empresa prohíbe cualquier represalia. El tiempo que se haya trabajado se paga, aunque no se haya registrado, una vez aclarado.

#### 5. Registros fuera del horario

5.1. Cuando un registro de entrada sea anterior[SI RIT_VENTANA_REGISTRO = Sí] a los minutos del apartado 3.1[FIN SI][SI RIT_VENTANA_REGISTRO = No] a la hora de entrada[FIN SI], o uno de salida sea posterior[SI RIT_VENTANA_REGISTRO = Sí] a esos minutos[FIN SI][SI RIT_VENTANA_REGISTRO = No] a la hora de salida[FIN SI], sin orden de tiempo extraordinario, se le preguntará a la persona, por la Plataforma o por escrito, si laboró ese tiempo.

5.2. La persona responde con la verdad dentro del plazo para aclarar registros que fijan el Reglamento Interior de Trabajo y las disposiciones de la Secretaría del Trabajo y Previsión Social. La pregunta indica la fecha límite.
- Si laboró, el tiempo se paga. La jefatura explica por qué se laboró sin orden y la falta de orden se atiende respecto de quien la omitió.
- Si no laboró, Recursos Humanos corrige el registro con su respuesta como soporte, sin borrar la marca original.
- Si no responde, el tiempo se trata como laborado mientras no exista otro soporte.

5.3. La respuesta no afecta el derecho de la persona a aclarar sus registros ni a reclamar el tiempo que haya laborado.

5.4. Un registro fuera del horario sin trabajo genera solo un recordatorio. Cuando en un periodo de 30 días naturales una persona acumule {{COMPLIANCE_RJ_REGISTROS_EXPEDIENTE}} o más registros así, el incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo.[SI RIT_VENTANA_REGISTRO = No y COMPLIANCE_RJ_VENTANA_MIN > 0] Para ese número no cuentan los hechos hasta {{COMPLIANCE_RJ_VENTANA_MIN}} minutos antes de la hora de entrada o después de la hora de salida.[FIN SI]

#### 6. Olvidos y fallas

6.1. Quien olvide registrar un evento avisa a su jefatura el mismo día o, si lo nota después, en cuanto lo note, por la Plataforma o por otro medio escrito. Avisar después no quita el derecho a aclarar el registro ni a cobrar el tiempo laborado. Recursos Humanos corrige el registro con el soporte que corresponda.

6.2. Si el sistema falla o no reconoce a la persona, se usa el medio alterno o el registro manual que prevé el Reglamento Interior de Trabajo.[SI REGISTRO_BIOMETRICO = Sí] Quien no dio su consentimiento para usar sus datos biométricos, o lo retiró, usa siempre el medio alterno, sin consecuencia alguna.[FIN SI]

6.3. Lo registrado por el medio alterno o en el registro manual se incorpora al sistema con la fecha y hora en que se hizo originalmente.

#### 7. Responsabilidades

7.1. **Personas trabajadoras:** registrar en los momentos de esta política, no laborar fuera del registro y responder con la verdad las preguntas del apartado 5.

7.2. **Jefaturas:** no asignar trabajo fuera del horario sin orden previa; verificar que nadie labore antes de registrar su entrada o después de registrar su salida; dar por escrito las explicaciones del numeral 5.2.

7.3. **Recursos Humanos:** corregir registros solo con soporte y avisar a la persona de cada corrección; revisar cada periodo los registros fuera del horario por área y avisar a la dirección del área cuando se repitan en un mismo equipo.

#### 8. Datos personales

8.1. Los registros se tratan conforme al aviso de privacidad para personas trabajadoras y a su contrato.[SI REGISTRO_GEOLOC = Sí] La ubicación se guarda solo en el momento de cada registro y nunca en los días en casa.[FIN SI][SI REGISTRO_BIOMETRICO = Sí] Los datos biométricos se usan solo para identificar a la persona al registrar su jornada.[FIN SI]

8.2. Consultan los registros la persona, su jefatura respecto de su equipo y Recursos Humanos. También acceden a ellos, solo en lo necesario, quienes operan el sistema, quienes calculan la nómina, quienes investigan o resuelven un caso y la autoridad que los requiera conforme a la ley. La jefatura no ve las respuestas en que una persona indique que no laboró.

8.3. Los registros se conservan durante los plazos que fija el Reglamento Interior de Trabajo.

#### 9. Acuse, difusión y revisión

9.1. Esta política se publica en el portal de cada persona trabajadora, que la firma como constancia de recibo y conocimiento. Es obligatoria desde ese acuse. Si alguien se niega a firmar, la entrega se hace constar ante dos testigos y la política obliga desde ese día. Los cambios en los apartados 3, 4 o 5, y los que agreguen una obligación, requieren un nuevo acuse con firma; los demás se comunican con aviso.

9.2. La Empresa revisa esta política cuando cambien la Ley, las disposiciones de carácter general de la Secretaría del Trabajo y Previsión Social sobre el registro electrónico de la jornada laboral, el Reglamento Interior de Trabajo o el sistema de registro.

[Bloque de firma de la Empresa: `Carátula de las políticas.md`, sección 2. El Anexo 1 va después, en página nueva.]

#### Anexo 1. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica esta política.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y disposiciones** | |
| Ley Federal del Trabajo (DOF 01/04/1970) | Jornada y siniestros (3.2, 3.4), obligación de registrarla y su valor de prueba (1.3, 2.1), tiempo extraordinario (3.4, 4.3) y pago del tiempo laborado (4.5, 5.3) |
| Disposiciones de carácter general que determinan el ámbito de aplicación y excepción del Registro Electrónico de la Jornada Laboral (DOF 16/12/2026) | Personas no obligadas (1.2), capacitación (2.4), plazo para aclarar (5.2), registro alternativo (6.2, 6.3) y protección de los registros (8) |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Datos personales (8)[SI REGISTRO_BIOMETRICO = Sí] y consentimiento para los biométricos (6.2)[FIN SI] |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Jornada, registro, tolerancia, tiempo extraordinario, aclaraciones, conductas y procedimiento (1.1, 2 a 6) |
| Contrato individual de trabajo | Sistema y lugar de registro (2.3, 8.1) |
| Aviso de privacidad para personas trabajadoras | Datos personales del registro (8.1) |
| Procedimiento del canal de denuncias | Denuncias (4.5) |

---

*Notas de redacción (no se imprimen):*
- 5.4 remite a la conducta 21 del catálogo del RIT sin nombrarla, como COMP-TI y COMP-EM.
- (v1.3) 1.2: la frase se imprime siempre. Solo produce efectos con la comunicación escrita (COMP-RX), así que eximir a una persona no cambia el texto ni pide versión nueva.
- (v1.3) 2.3: RIT, art. 9, numeral 3 de las personas que prestan servicios especializados.
- (v1.3) 3.4 y 4.3: LFT, arts. 65 y 67; RIT, art. 19. La orden de tipo «Siniestro» se captura después en el módulo 9.
- (v1.3) 3.6: el retardo es la conducta 1 y la salida sin autorización, la 24. No se sancionan además por la 21, que solo procede cuando la conducta no está en otro punto.
- (v1.3) 5.1: con PRENOMINA_MODO = Conectado pregunta la Plataforma; en los demás casos, Recursos Humanos por escrito (especificación, 1.1).
- (v1.3) 5.2: el texto no fija la cifra. El plazo de la Disposición Sexta es de 15 días desde el registro y se programa en días hábiles (PLAZO_ACLARACION_STPS_DIAS).
- (v1.3) 5.4: mientras no se deposita el Reglamento con la ventana, todo registro posterior a la hora de salida, aunque sea de un minuto, se pregunta. Sin la salvedad, tres de ellos abrirían un expediente.
- (v1.3) 8.2: la jefatura no ve las respuestas «No» (ER4). «Quienes operan el sistema» incluye el soporte de la Plataforma, con bitácora.
- (v1.3) 9.1: misma regla que COMP-CE 6.1, COMP-AN 13.1, COMP-TI 15.2 y COMP-EM 14.2. La constancia de negativa vale como acuse vigente (especificación, 5.1).
