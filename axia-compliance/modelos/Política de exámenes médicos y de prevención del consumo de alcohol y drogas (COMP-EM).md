# Política de exámenes médicos y de prevención del consumo de alcohol y drogas (COMP-EM)

Hilo 4 de Axia Compliance (exámenes médicos y alcohol y drogas), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.1.1 (22/12/2026) · Estado: **aprobada por el usuario en revisión final**: v1.0, el 15/12/2026; v1.1, el 21/12/2026.

**Cambios de la v1.1.1 (22/12/2026, Nota de Cerebro; aprobada por el usuario el mismo día, PR 151):** 3.1 e), errata: decía «no negarse a él no tiene consecuencia alguna». La regla no cambia y no exige acuse nuevo.

**Origen:** corte 3, versión final, del hilo 4, sección VII.1 (`axia-compliance/cortes/Corte - Política de exámenes médicos y alcohol y drogas.md`, PR 18). El análisis, los escenarios, el impacto en el sistema y las decisiones M1 a M6 siguen en el corte.

**Cambios de la v1.1 (21/12/2026, Nota de Cerebro; decisión S6 del usuario del 16/12/2026 y encargo de Axia RH del 21/12/2026, RIT arts. 60.1 d, 60.2 y 60.3):** 7.3 bis nuevo (prueba diaria de alcohol antes de iniciar el servicio); 2.2, 8.1, 8.2, 8.3, 9.1 y 9.2 d), sus reglas propias; 8.4, confirmación de alcohol en aire espirado o en sangre (M2, C7), y 8.5, contraanálisis cuando no queda muestra. Todo es condicional: sin el Reglamento depositado con esas reglas, el texto que se imprime es el de la v1.0. El detalle está en las notas del final.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-7) y pueden cambiar al registrarse.

**Acuse:** firma, versión por versión (precedente T4). Es obligatoria desde el acuse (RIT, art. 4). **Folio:** sin folio; se controla por versión y acuse. **Formatos:** COMP-ES (registro de sospecha razonable y orden de prueba) y COMP-EA (constancia de aptitud y de resultado), en esta misma carpeta. **Capacitación:** al ingreso y con cambios relevantes; jefaturas y RH, sospecha razonable (CYA-3). **NOM-030:** con esta política vigente, COMPLIANCE_POLITICA_ADICCIONES = Sí. **Condición del Reglamento:** la prueba diaria y la confirmación de alcohol sin laboratorio solo se imprimen con `RIT_ALCOHOL_DEPOSITADO` = Sí (C7, atendida por Axia RH el 21/12/2026).

**Nota de Cerebro (22/12/2026, carátula aprobada por el usuario):** el título y la línea de versión y vigencia pasan a la carátula común (`Carátula de las políticas.md`). El texto no cambia y conserva su versión.

---

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de exámenes médicos y de prevención del consumo de alcohol y drogas
- Clave: COMP-EM
- Versión: {{COMPLIANCE_EM_VERSION}} · Vigente desde: {{COMPLIANCE_EM_FECHA}}
- Aplica a: Todas las personas trabajadoras]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece qué exámenes médicos practica la Empresa, cuándo y cómo se aplican las pruebas de detección de alcohol y drogas, qué información recibe la Empresa de ellos y cómo se protege. Desarrolla los artículos del Reglamento Interior de Trabajo sobre exámenes médicos, pruebas de detección de alcohol y drogas y datos de salud, y no los contradice.

1.2. Aplica a todas las personas trabajadoras de la Empresa, cualquiera que sea su puesto o nivel, en los centros de trabajo, en los lugares donde realicen comisiones y en las instalaciones de clientes.

1.3. Los exámenes y las pruebas tienen un solo propósito: verificar que cada persona puede realizar sus labores con seguridad para ella y para los demás. Sus resultados son confidenciales y nunca se usan para discriminar.

1.4. Para esta política:
- **Servicio médico** es {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}}, que practica los exámenes, valora la aptitud y conserva el expediente clínico.
- **Laboratorio** es {{COMPLIANCE_LABORATORIO_NOMBRE}}, que analiza las muestras de las pruebas de alcohol y drogas y practica las pruebas de confirmación.
- **Sustancias** son el alcohol y las drogas, narcóticos o enervantes, así como cualquier medicamento que pueda alterar la capacidad para trabajar con seguridad.
- **Puesto crítico para la seguridad** es el que la Empresa ha identificado así porque un error en él puede causar daños graves a personas o instalaciones. Los puestos críticos vigentes son: {{PUESTOS_CRITICOS_SEGURIDAD}}.

#### 2. Responsables y confidencialidad

2.1. El servicio médico decide con autonomía sobre la aptitud de cada persona. La Empresa no puede pedirle que cambie una valoración ni que le entregue información clínica.

2.2. Del servicio médico y del laboratorio, la Empresa solo recibe la constancia de aptitud y de resultado, con las categorías que establecen los apartados 5 y 9. Nunca recibe diagnósticos, padecimientos, medicamentos, valores de laboratorio ni el resultado de una prueba preliminar.[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío] De la prueba diaria de 7.3 bis solo recibe el registro «Sin alcohol» o «No inicia el servicio», sin cifras.[FIN SI]

2.3. Dentro de la Empresa, la constancia completa solo la ven las personas de Recursos Humanos autorizadas para datos sensibles. La jefatura inmediata solo conoce si la persona puede trabajar y, en su caso, las restricciones funcionales que debe respetar al asignarle tareas. El Comité de Integridad y Disciplina solo conoce el resultado confirmado cuando es necesario para resolver un procedimiento.

2.4. Toda persona que intervenga en un examen o en una prueba, o que conozca su resultado, guarda confidencialidad. Revelar esa información sin autorización se atiende conforme al Reglamento Interior de Trabajo.

#### 3. Exámenes médicos

3.1. La Empresa practica, a su cargo, los siguientes exámenes:

a) **De ingreso**, a las personas candidatas, solo cuando el puesto lo requiera y en la etapa final del proceso de selección, conforme al aviso de privacidad para candidatos.

b) **Periódicos**, con la frecuencia que el servicio médico determine según los riesgos del puesto y la que exijan las normas oficiales aplicables a él.

c) **De retorno**, cuando la persona regrese de una incapacidad o ausencia por un motivo de salud que pueda afectar su aptitud para el puesto, conforme a la valoración del servicio médico.

d) **Específicos**, cuando la persona cambie a un puesto con riesgos distintos, cuando inicie una exposición nueva o cuando existan hechos objetivos y documentados que hagan dudar de su aptitud para trabajar con seguridad. En este último caso, Recursos Humanos registra por escrito el motivo antes de solicitar el examen.

[SI COMPLIANCE_EM_EGRESO = Sí]
e) **De egreso**, que la Empresa ofrece a quien termine su relación de trabajo. Es voluntario y negarse a él no tiene consecuencia alguna.
[FIN SI]

3.2. Los exámenes se practican durante la jornada o, si no es posible, el tiempo que la persona dedique a ellos se considera tiempo de trabajo. La Empresa avisa la fecha con anticipación razonable, salvo en los exámenes de retorno y en los específicos que no admitan demora.

3.3. La persona recibe directamente del servicio médico la explicación y la copia de sus resultados, sin costo.

3.4. La persona puede oponerse, por causa justificada, al médico que la Empresa designe, conforme a la Ley Federal del Trabajo. Mientras se resuelve, la Empresa puede designar otro médico.

#### 4. Lo que la Empresa nunca solicita

La Empresa no solicita, ni como parte de un examen ni por separado:
- pruebas o certificados de no embarazo;
- pruebas de detección del VIH;
- pruebas genéticas;
- información sobre la vida sexual, la orientación sexual, las creencias o las opiniones de la persona; ni
- el diagnóstico de una incapacidad, para la que basta el certificado que expida la institución de seguridad social.

Los exámenes obligatorios se limitan a verificar la aptitud para las labores. Cualquier examen o servicio de salud adicional que ofrezca la Empresa es voluntario.

#### 5. Constancia de aptitud y sus efectos

5.1. Después de cada examen, el servicio médico entrega a Recursos Humanos una constancia con una de estas categorías:
- **Apto.**
- **Apto con restricciones**, que se describen en términos de las tareas que la persona no debe realizar, sin indicar diagnóstico.
- **No apto temporal**, con la fecha en que el servicio médico volverá a valorar a la persona.
- **No apto para el puesto.**

5.2. Una constancia distinta de «Apto» nunca es una sanción. La Empresa:
a) respeta las restricciones al asignar las tareas;
b) busca primero ajustes razonables en el puesto o una reasignación compatible, sin reducir el salario;
c) si existe una incapacidad expedida por la institución de seguridad social, o una enfermedad contagiosa, aplica la suspensión que prevé la Ley; y
d) si el servicio médico dictamina que la persona no es apta para el puesto de forma definitiva y no existe una alternativa compatible, analiza la situación con asesoría jurídica conforme a la Ley, después de escuchar a la persona.

#### 6. Reglas sobre alcohol, drogas y medicamentos

6.1. Ninguna persona trabajadora, incluidas las jefaturas y los directivos, puede:
a) presentarse a trabajar o trabajar en estado de embriaguez o bajo los efectos de drogas, narcóticos o enervantes, salvo prescripción médica en los términos de 6.2;
b) introducir, consumir, poseer o distribuir bebidas alcohólicas o drogas en el centro de trabajo, en vehículos de la Empresa o durante la jornada, incluidas las comisiones.
[SI COMPLIANCE_EM_EVENTOS_ALCOHOL = Sí]
Se exceptúa el consumo moderado de bebidas alcohólicas en los eventos que la Empresa organice y autorice por escrito, fuera de la jornada y sin que las personas que participen vuelvan a sus labores ni conduzcan vehículos de la Empresa después de consumirlas.
[FIN SI]

6.2. Quien tome un medicamento con prescripción médica que pueda afectar su capacidad para trabajar con seguridad lo avisa al servicio médico antes de iniciar su servicio y le presenta la prescripción, por {{COMPLIANCE_SERVICIO_MEDICO_CONTACTO}}. El servicio médico valora su aptitud y solo comunica a la Empresa la categoría que corresponda conforme al apartado 5. La persona no tiene que informar a su jefatura ni a Recursos Humanos el medicamento ni su padecimiento.

6.3. Lo que una persona haga fuera de la jornada y fuera de las instalaciones solo es relevante para esta política si afecta su estado al presentarse o durante el trabajo.

#### 7. Cuándo se aplican pruebas de detección de alcohol y drogas

Solo se aplican en los siguientes supuestos:

[SI PUESTOS_CRITICOS_SEGURIDAD ≠ vacío]
7.1. **Aleatorias, en los puestos críticos para la seguridad.** Cada {{COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD}}, el sistema de la Empresa selecciona al azar, entre las personas que ocupan un puesto crítico, a las que presentarán la prueba, hasta cubrir al año cerca del {{COMPLIANCE_AD_ALEATORIAS_PORCENTAJE}} % de ellas. Una persona puede ser seleccionada más de una vez. Nadie en la Empresa elige a las personas seleccionadas; el sistema conserva el registro de cada selección. La persona seleccionada presenta la prueba el día en que se le notifica.
[FIN SI]

7.2. **Por sospecha razonable.** Cuando dos personas, al menos una de ellas con mando sobre la persona trabajadora o de Recursos Humanos, observen en ese momento signos concretos de que puede estar bajo los efectos de alguna sustancia, como aliento alcohólico, dificultad para hablar o caminar, falta de coordinación, somnolencia anormal o una conducta inusual que ponga en riesgo la seguridad. Las dos personas describen lo que vieron en el registro de sospecha razonable (formato COMP-ES), sin hacer diagnósticos. No puede documentar la sospecha quien tenga un conflicto con la persona trabajadora o una relación con los hechos que pueda restarle imparcialidad. Cuando la persona trabajadora sea una jefatura, la sospecha la documentan otra persona con mando y Recursos Humanos.

7.3. **Después de un accidente o incidente grave**, solo a las personas que por su intervención directa pudieron contribuir a que ocurriera, tan pronto como sea posible y sin retrasar la atención médica de nadie. A una persona lesionada solo se le aplica si el personal médico que la atiende lo permite.

[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío]
7.3 bis. **Antes de iniciar el servicio, solo de alcohol.** Quienes ocupan los puestos que la Empresa determina por su riesgo, como la conducción de vehículos, presentan una prueba de alcohol en aire espirado cada día que trabajan, antes de iniciar el servicio y una vez registrada su entrada. Esos puestos son: {{PUESTOS_PRUEBA_DIARIA_ALCOHOL}}. La prueba se aplica por igual a todas las personas de esos puestos que trabajen ese día, y el tiempo que tome forma parte de la jornada.
[FIN SI]

7.4. Una denuncia, un rumor o la opinión de una persona no bastan para aplicar una prueba.

#### 8. Cómo se aplican las pruebas

8.1. Las pruebas las practica el servicio médico o el laboratorio, en un lugar privado y con respeto a la dignidad de la persona. [SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío]La prueba diaria de 7.3 bis puede practicarla también personal capacitado de la Empresa, con un equipo calibrado. [FIN SI]Quien tome la muestra[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío] o aplique la prueba[FIN SI] no puede ser la jefatura de la persona.

8.2. Antes de la prueba, el personal que la aplica:
a) identifica a la persona;
b) le explica qué se va a analizar, para qué y quién conocerá el resultado;
c) le pregunta si toma algún medicamento con prescripción y, en su caso, lo registra en un documento que solo conserva el servicio médico; y
d) le pide firmar la constancia de la prueba.

[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío]
En la prueba diaria de 7.3 bis, la explicación se da cuando la persona empieza a ocupar el puesto y cada vez que cambie el procedimiento, y el registro diario sustituye a la firma de la constancia. Quien la aplica no pregunta por medicamentos ni padecimientos; la persona los avisa al servicio médico conforme a 6.2.
[FIN SI]

8.3. La muestra se identifica, se divide y se resguarda con cadena de custodia. Si la cadena de custodia se rompe o la muestra no es suficiente, la prueba no produce efectos y así se registra.[SI RIT_ALCOHOL_DEPOSITADO = Sí] En las pruebas en aire espirado no hay muestra que resguardar: la lectura del equipo se entrega al servicio médico, que es el único que la conserva, y la persona recibe copia si la pide.[FIN SI]

8.4. Un resultado preliminar positivo se confirma en laboratorio. El laboratorio entrega la confirmación dentro de los {{COMPLIANCE_AD_DIAS_CONFIRMACION}} días hábiles siguientes a la toma de la muestra.[SI RIT_ALCOHOL_DEPOSITADO = Sí] Tratándose de alcohol, la confirmación puede hacerse también con una segunda prueba en aire espirado, practicada por personal médico con un equipo de medición de precisión, entre quince y treinta minutos después de la primera, o con una prueba en sangre.[FIN SI]

8.5. Dentro de los {{COMPLIANCE_AD_DIAS_CONTRAANALISIS}} días hábiles siguientes a que se le notifique un resultado positivo confirmado, la persona puede pedir a Recursos Humanos que la parte resguardada de su muestra se analice en un laboratorio distinto. La Empresa cubre el costo. Si los resultados no coinciden, prevalece el más favorable a la persona.[SI RIT_ALCOHOL_DEPOSITADO = Sí] Cuando el alcohol se haya confirmado solo en aire espirado no queda muestra que analizar de nuevo; en ese caso, la persona puede pedir copia de las dos lecturas y de la constancia de calibración del equipo.[FIN SI]

#### 9. Resultados y sus efectos

9.1. Recursos Humanos solo recibe[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío], además del registro diario de 7.3 bis,[FIN SI] el resultado confirmado, con una de estas categorías:
- **Negativo o justificado por prescripción médica.**
- **Positivo confirmado sin prescripción médica.**
- **Sin resultado válido.**

9.2. El día de la prueba:
a) Si la persona presenta signos de estar bajo los efectos de alguna sustancia, el servicio médico la declara no apta temporalmente para ese día, no labora y la Empresa la retira con seguridad: no se le permite conducir y se le acompaña o se avisa a quien ella designe. Si la confirmación resulta negativa o justificada, ese día se le paga.
b) Si no presenta signos, ocupa un puesto crítico y el resultado preliminar es positivo, mientras llega la confirmación realiza funciones que no sean críticas o queda separada del centro de trabajo con goce de salario.
c) En cualquier otro caso, sigue trabajando normalmente.
[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío]
d) Si el resultado positivo es de la prueba diaria de 7.3 bis, la persona no inicia el servicio mientras se confirma. Además se le aplica el inciso a) o el b), según presente o no signos.
[FIN SI]

9.3. Un resultado positivo confirmado sin prescripción médica implica:
a) en un puesto crítico, el retiro de funciones críticas hasta que el servicio médico emita una constancia de aptitud; y
b) en todos los casos, el ofrecimiento de canalización a atención especializada conforme al apartado 11.

9.4. La medida disciplinaria, si procede, se determina por los hechos y conforme al catálogo de conductas del Reglamento Interior de Trabajo, siguiendo su procedimiento y con audiencia previa. Fuera de los puestos críticos, un resultado positivo por sí solo no es una falta: lo que puede ser falta es presentarse o trabajar bajo los efectos de una sustancia, o introducirla o consumirla, y eso se acredita con los hechos.

#### 10. Negativa a un examen o a una prueba

10.1. Negarse sin causa justificada a un examen obligatorio o a una prueba en los supuestos del apartado 7 es una falta conforme al Reglamento Interior de Trabajo. Antes de registrar la negativa, se explica a la persona esa consecuencia y se le pregunta el motivo.

10.2. Si la persona se niega, dos testigos firman la negativa en el registro de sospecha razonable o en la constancia de la prueba. Si había signos de que estaba bajo los efectos de alguna sustancia, se le retira ese día conforme a 9.2 a); ese día se le paga si, al terminar el procedimiento, no se tiene por acreditado que se presentó o trabajó bajo esos efectos.

10.3. No es negativa no presentarse a un examen o prueba por una causa justificada, como una incapacidad o un permiso previamente autorizado. En ese caso, se reprograma.

#### 11. Ayuda y prevención

11.1. La Empresa considera el consumo problemático de sustancias como una cuestión de salud. Quien lo reconozca y pida ayuda al servicio médico o a Recursos Humanos antes de haber sido seleccionado para una prueba y antes de que exista una sospecha razonable no es sancionado por esa declaración. El servicio médico valora su aptitud y, si ocupa un puesto crítico, mientras tanto realiza funciones que no sean críticas o queda separado del centro de trabajo con goce de salario. La Empresa le facilita la canalización a la institución de seguridad social o a instituciones públicas de atención especializada, y los permisos para acudir a su tratamiento conforme al Reglamento Interior de Trabajo.

11.2. Esa declaración no deja sin efecto una conducta ya cometida ni impide aplicar esta política después. Solo la conoce el servicio médico, salvo lo que la persona decida compartir; la Empresa recibe únicamente la constancia de aptitud.

11.3. Las acciones de promoción de la salud y de prevención de las adicciones forman parte del programa de seguridad y salud en el trabajo de cada centro, que incluye las que recomiendan o dictan las autoridades competentes.

#### 12. Datos de salud

12.1. Los datos de salud se tratan conforme al aviso de privacidad para personas trabajadoras y a la legislación de protección de datos personales. El expediente clínico lo integra y conserva el servicio médico que lo genera, durante el plazo que fije la norma sanitaria aplicable. Recursos Humanos conserva las constancias de aptitud y de resultado y los registros de sospecha razonable separados del expediente laboral, durante el plazo que fije su tabla de conservación.

12.2. El sistema de la Empresa registra cada consulta de esas constancias y registros.

12.3. La persona trabajadora puede ejercer sus derechos sobre sus datos ante el servicio médico, respecto del expediente clínico, y ante la Empresa por {{AVISO_CORREO_DATOS}}, respecto de las constancias.

12.4. La Empresa solo entrega constancias o resultados a una autoridad cuando exista un mandato fundado y motivado de autoridad competente, y entrega únicamente lo que el mandato pide.

#### 13. Cumplimiento

13.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo, con audiencia previa. Esta política no establece medidas disciplinarias propias.

13.2. Nunca son motivo de sanción:
- tener un padecimiento o una constancia distinta de «Apto»;
- tomar un medicamento con prescripción médica avisado conforme a 6.2;
- pedir ayuda en los términos de 11.1;
- pedir un contraanálisis; ni
- negarse a un examen voluntario.

#### 14. Capacitación, difusión y revisión

14.1. La Empresa capacita en esta política a cada persona al ingresar y cuando la política cambie de forma relevante. Las jefaturas reciben además capacitación para identificar y documentar una sospecha razonable antes de poder documentarla.

14.2. Esta política se publica en {{INTRANET_NOMBRE}} y en el portal de cada persona trabajadora, que la firma como constancia de recibo y conocimiento. Es obligatoria desde ese acuse.

14.3. La Empresa la revisa al menos cada {{COMPLIANCE_EM_REVISION_MESES}} meses, cuando cambie la ley o cuando cambien el servicio médico, el laboratorio o los puestos críticos.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}, {{REP_CARACTER}}
{{FIRMA_SELLO_EMPRESA}}

---

*Notas de redacción (no se imprimen):*
- 1.1 no cita números de artículo del RIT porque la numeración puede variar entre clientes (mismo criterio de COMP-TI).
- COMPLIANCE_EM_EVENTOS_ALCOHOL: decisión de la Empresa en la configuración; por omisión No. Si es Sí, solo exceptúa la conducta 49 en eventos autorizados por escrito; nunca la 50.
- El 11.1 remite a los permisos del RIT; no crea un permiso nuevo. Si Axia RH lo considera conveniente, puede añadir un supuesto de permiso para tratamiento (no lo pido como encargo; lo señalo en RH-12).
- La conducta 21 solo procede por deberes propios de esta política no previstos en otro punto del Anexo C (por ejemplo, no avisar un medicamento en un puesto crítico, E5).
- (v1.1) 7.3 bis, 8.1, 8.4 y 9.2 d) recogen el RIT, arts. 60.1 (d), 60.2 y 60.3. PUESTOS_PRUEBA_DIARIA_ALCOHOL imprime la lista de la versión depositada; solo incluye puestos críticos (PUESTO_CRITICO_SEGURIDAD = Sí), por eso el 9.2 b) alcanza a todos ellos.
- (v1.1) Redacción propia de esta línea, que el RIT no trae, aprobada por el usuario en revisión final (21/12/2026): que la prueba se aplique por igual a todas las personas del puesto (evita que se use para señalar a alguien); que la explicación no se repita ni se firme cada día; que quien la aplica no pregunte por medicamentos (no es personal médico, RIT, art. 61); quién conserva la lectura; y qué recibe la persona cuando no queda muestra para el contraanálisis (M4 supone una muestra resguardada).
- (v1.1) Si dentro de los treinta minutos no hay personal médico para la segunda prueba en aire, la confirmación se hace en sangre o en laboratorio. Sin confirmación, el resultado es «Sin resultado válido» y el día se paga: el alcohol se elimina en horas y una confirmación tardía no prueba nada.
- (v1.1) **Solo política** (S7, decisión del usuario del 21/12/2026): la Empresa aplica la prueba diaria y lleva su registro por su cuenta; la plataforma no la opera ni la guarda. El «registro diario» de 2.2, 8.2 y 9.1 es el de la Empresa.
