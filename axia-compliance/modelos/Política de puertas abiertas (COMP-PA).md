# Política de puertas abiertas (COMP-PA)

Hilo 13 de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.2 (23/12/2026) · Estado: **aprobada por el usuario el 22/12/2026** (v1.0, en revisión final; ajustes de la v1.1, con la especificación para programación); v1.2, aceptada por el usuario el 23/12/2026 (revisión cruzada).

**Origen:** corte 3, versión final, del hilo 13, sección VII.1 (`axia-compliance/cortes/Corte - Política de puertas abiertas.md`, PR 135 y PR 149). El análisis, los escenarios, el impacto en el sistema y las decisiones PA1 a PA4 siguen en el corte.

**Cambio de la v1.2 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** 5.3, ante un peligro se avisa a la Dirección si los hechos señalan a alguien de Recursos Humanos. Hallazgo 13.

**Cambios de la v1.1 (22/12/2026, PR 149):**
- Se retira el 5.3 (doble reporte a Recursos Humanos y al Comité), porque el Reglamento ya da por cumplido el reporte con el registro en el canal (C17). Los numerales 5.4 y 5.5 pasan a 5.3 y 5.4.
- 6.3: los asuntos sobre Recursos Humanos los consulta la Dirección, no esa área (EPA1).

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 22/12/2026, PL-23) y pueden cambiar al registrarse.

**Acuse:** firma de jefaturas, Recursos Humanos y la Dirección; registro de lectura de las demás personas; versión por versión. **Folio:** sin folio; se controla por versión y acuse. **Formatos:** ninguno; los asuntos pendientes son un registro de la Plataforma. **Capacitación:** CYA-11 y CYA-19, solo para quienes reciben.

---

[Condición de generación, no se imprime: COMPLIANCE_PA_ACTIVA = Sí, que exige CANAL_DENUNCIAS_PLATAFORMA = Sí (especificación, V1).]

[Carátula, encabezado y pie: `modelos/Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de puertas abiertas
- Clave: COMP-PA
- Versión: {{COMPLIANCE_PA_VERSION}} · Vigente desde: {{COMPLIANCE_PA_FECHA}}
- Aplica a: Todas las personas trabajadoras, incluidas la Dirección y las jefaturas]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cómo puede cada persona trabajadora hablar directamente de su trabajo con su jefatura, con Recursos Humanos o con la Dirección, y en qué plazo recibe una respuesta. Desarrolla el Reglamento Interior de Trabajo y no lo modifica.

1.2. Pueden usarla todas las personas trabajadoras, de cualquier puesto, turno, centro de trabajo o modalidad. Usarla es voluntario. Las jefaturas, Recursos Humanos y la Dirección están obligados a recibir y responder.

1.3. Sirve para plantear:

a) dudas sobre una instrucción, una regla o una decisión que afecte a la persona;

b) problemas que dificulten el trabajo, como cargas, prioridades, herramientas o coordinación con otras personas o áreas;

c) propuestas para mejorar el trabajo; y

d) inquietudes sobre capacitación, desarrollo o integración al equipo.

#### 2. Con quién hablar y cómo pedirlo

2.1. La persona elige con quién hablar: su jefatura inmediata, la jefatura superior, Recursos Humanos o la Dirección. La jefatura inmediata suele ser quien puede resolver más rápido, pero no es obligatorio acudir antes con ella ni explicar por qué se prefiere a otra persona.

2.2. La conversación se pide en persona, por mensaje o por la Plataforma. Basta con decir que se quiere hablar.

2.3. Quien recibe la petición atiende en ese momento o fija la conversación dentro de los {{COMPLIANCE_PA_DIAS_CITA}} días hábiles siguientes, en privado y dentro de la jornada de la persona. Si trabajan en turnos o lugares distintos, puede ser por teléfono o videollamada.

[SI COMPLIANCE_PA_DIRECCION_ESPACIO ≠ vacío]
2.4. Además, la Dirección recibe sin cita: {{COMPLIANCE_PA_DIRECCION_ESPACIO}}.
[FIN SI]

2.5. Varias personas pueden plantear juntas un mismo asunto.

2.6. Un riesgo para la seguridad o la salud no espera una cita: se avisa de inmediato a la jefatura.

#### 3. La conversación y la respuesta

3.1. Quien recibe escucha, pregunta lo necesario para entender el asunto y dice qué sigue. Comenta lo hablado solo con quien deba intervenir para resolverlo.

3.2. Si puede resolver en ese momento, responde ahí mismo y el asunto termina. Si no, lo registra conforme al apartado 6 y responde dentro de los {{COMPLIANCE_PA_DIAS_RESPUESTA}} días hábiles siguientes a la conversación. Aunque la solución dependa de otra área, quien recibió el asunto se encarga de dar la respuesta.

3.3. La respuesta dice qué se hará y cuándo, o por qué no es posible. Si se necesita más tiempo, se avisa antes de que venza el plazo, con la nueva fecha. El plazo se amplía una sola vez.

3.4. Quien no reciba respuesta a tiempo o no esté conforme con ella puede llevar el asunto a la jefatura superior, a Recursos Humanos o a la Dirección, que responde en el mismo plazo. Con la respuesta de la Dirección termina la atención conforme a esta política.

3.5. Quien recibe un asunto que corresponde a otra jefatura no cambia las decisiones de esta sin escucharla. Antes de hablar con ella, dice a la persona qué le va a comentar.

3.6. En estas conversaciones no se ofrecen ni se acuerdan cambios de salario, puesto, horario u otras condiciones de trabajo. Quien recibe orienta a la persona sobre el trámite que corresponde.

#### 4. Qué se atiende por otra vía

4.1. Estos asuntos tienen su propia vía:

| Asunto | Dónde se atiende |
|---|---|
| Denunciar violencia, acoso, hostigamiento sexual, discriminación, represalias, corrupción, robo u otro incumplimiento del Reglamento, de las políticas o de la ley | {{CANAL_DENUNCIAS}}, incluso de forma anónima |
| Un problema del ambiente de trabajo que la persona prefiera plantear de forma confidencial o anónima | {{CANAL_DENUNCIAS}} |
| Permisos, vacaciones, aclaraciones de asistencia y otros trámites | La Plataforma o la política de cada trámite |
| Inconformidad con una medida disciplinaria | La revisión que prevé el Reglamento Interior de Trabajo, en su plazo |

4.2. Hablar de uno de estos asuntos conforme a esta política no sustituye su trámite ni amplía sus plazos.

4.3. Esta política complementa la participación de las personas trabajadoras por medio de las comisiones mixtas y de sus representantes, y no la sustituye.

#### 5. Cuando lo que se cuenta es una denuncia

5.1. Hay una denuncia cuando la persona cuenta que alguien cometió, o pudo cometer, una conducta de las que menciona el primer renglón de la tabla de 4.1. No importa que no use esa palabra, que lo cuente como desahogo o que pida no hacer nada. En caso de duda, se trata como denuncia.

5.2. Quien la escucha, sea jefatura, Recursos Humanos o la Dirección:

a) deja que la persona cuente lo que quiera contar, sin pedirle más detalles, y le explica que esos hechos se registran en el canal de denuncias, donde se atienden con confidencialidad;

b) le ofrece que ella misma los registre en ese momento. Si no lo hace, los registra quien la escuchó, ese mismo día y tal como los recibió;

c) le pregunta si quiere que aparezca su nombre. Si no quiere, registra los hechos sin él y le entrega el folio y la clave de seguimiento; y

d) no conserva copia, no investiga, no entrevista a otras personas, no habla con la persona señalada ni propone que lo arreglen entre ellas.

5.3. Si alguien está en peligro, lo primero es pedir ayuda a los servicios de emergencia y avisar a Recursos Humanos, o a la Dirección si los hechos señalan a alguien de esa área, solo con la información necesaria para proteger a la persona.

5.4. A partir del registro, los hechos se atienden conforme al procedimiento del canal de denuncias, con sus plazos, y ya no conforme a esta política.

#### 6. Registro de los asuntos pendientes

6.1. Solo se registran los asuntos que no se resuelven en la conversación. Quien los recibe anota en la Plataforma, ese mismo día, la fecha, el tema, un resumen breve y quién responderá, y después la respuesta. La persona puede consultar el registro y pedir que se corrija.

6.2. No se anotan datos de salud ni de la vida privada, ni datos de otras personas que no sean necesarios. Las denuncias se registran solo en el canal.

6.3. Consultan el registro la persona, quien debe responder y Recursos Humanos. Si el asunto se refiere a Recursos Humanos, lo consulta la Dirección en su lugar. No se usa para evaluar el desempeño. Se conserva {{COMPLIANCE_PA_MESES_REGISTRO}} meses desde la respuesta.

#### 7. Respeto y represalias

7.1. Hablar de buena fe conforme a esta política nunca es motivo de sanción, de represalia ni de una evaluación desfavorable, aunque la opinión sea contraria a la de la jefatura.

7.2. Impedir que alguien use esta política, presionar para saber quién habló o qué dijo, o perjudicar a una persona por haberla usado es un incumplimiento y puede denunciarse por {{CANAL_DENUNCIAS}}.

7.3. Las conversaciones se tienen con respeto de ambas partes. No son una audiencia ni parte de una investigación. Si la persona da a conocer una posible falta propia, cualquier medida sigue el procedimiento del Reglamento Interior de Trabajo.

#### 8. Responsabilidades

8.1. **Jefaturas:** decir a su equipo cuándo y cómo pueden buscarlas, recibir, responder en plazo y registrar.

8.2. **Recursos Humanos:** revisar cada mes los asuntos vencidos y pedir la respuesta que falte, e informar a la Dirección los temas que se repiten por área, sin nombres.

8.3. **Dirección:** responder los asuntos que le lleguen y decidir qué mejoras se adoptan ante los temas que se repiten.

#### 9. Capacitación, acuse y revisión

9.1. Las jefaturas, Recursos Humanos y la Dirección firman esta política y reciben capacitación sobre los apartados 3 y 5 antes de aplicarla o al asumir su cargo. Las demás personas trabajadoras la reciben en la Plataforma, con registro de lectura. Obliga a cada persona desde su firma o su lectura registrada.

9.2. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo.

9.3. La Empresa la revisa cuando cambien la Ley, el Reglamento Interior de Trabajo o el procedimiento del canal de denuncias, y cuando el registro muestre que los asuntos no se responden a tiempo.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}
{{FIRMA_SELLO_EMPRESA}}

---

[Notas de diseño, no se imprimen:
- Correspondencia con el RIT: 1.1, art. 4; 2.6, art. 56; 3.6, art. 40; 4.1, arts. 13, 30, 74 y 80.4; 4.3, arts. 41 y 87; 5, arts. 74, 81.1 (RIT v2.5) y 85 y conducta 43; 7.1, art. 38.4; 7.2, conducta 21, y 55 solo si hubo denuncia; 7.3, arts. 80 a 82; 9.1, art. 4.
- Correspondencia con el canal: 5.2, COMP-CD 3, 5 y 8; 5.3, COMP-PR 7.2.
- PA1: condición de generación. PA2: 2.1 y 3.4. PA3: 6. PA4: 9.1.
- v1.1: se retiró el 5.3 de la v1.0 al resolverse C17 (RH-25 b). 6.3, segunda frase: EPA1.
- Si se omite el 2.4, el sistema renumera los siguientes y ajusta las remisiones.
- Los plazos de 2.3 y 3.2 son compromisos de la Empresa, no requisitos legales.]
