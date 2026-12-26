# Política de exámenes médicos y de prevención del consumo de alcohol y drogas (COMP-EM)

Hilo 4 de Axia Compliance (exámenes médicos y alcohol y drogas), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.2 (25/12/2026) · Estado: **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 203). Aprobadas antes: v1.0, el 15/12/2026; v1.1, el 21/12/2026.

**Cambios de la v1.2 (25/12/2026, Nota de Cerebro; revisión final):** negativa a firmar, tanto el acuse (14.2) como la autorización de un examen o una prueba (3.5, 8.2 d, 10.4); urgencia médica (7.5); constancia de negativa para todos los casos (10.2); salario de quien no es apto y no tiene incapacidad (5.2 b); oposición al médico sin exigir causa (3.4); pruebas en el juicio (12.4); textos que quedaban en blanco (1.4) y servicio médico distinto por centro (1.5); diagrama y documentos de referencia (DR-1). Los numerales que ya existían conservan su número. Análisis: `cortes/Corte - Revisión final de exámenes médicos y alcohol y drogas.md`.

**Cambios de la v1.1.1 (22/12/2026, Nota de Cerebro; aprobada por el usuario el mismo día, PR 151):** 3.1 e), errata: decía «no negarse a él no tiene consecuencia alguna». La regla no cambia y no exige acuse nuevo.

**Origen:** corte 3, versión final, del hilo 4, sección VII.1 (`axia-compliance/cortes/Corte - Política de exámenes médicos y alcohol y drogas.md`, PR 18). El análisis, los escenarios, el impacto en el sistema y las decisiones M1 a M6 siguen en el corte.

**Cambios de la v1.1 (21/12/2026, Nota de Cerebro; decisión S6 del usuario del 16/12/2026 y encargo de Axia RH del 21/12/2026, RIT arts. 60.1 d, 60.2 y 60.3):** 7.3 bis nuevo (prueba diaria de alcohol antes de iniciar el servicio); 2.2, 8.1, 8.2, 8.3, 9.1 y 9.2 d), sus reglas propias; 8.4, confirmación de alcohol en aire espirado o en sangre (M2, C7), y 8.5, contraanálisis cuando no queda muestra. Todo es condicional: sin el Reglamento depositado con esas reglas, el texto que se imprime es el de la v1.0. El detalle está en las notas del final.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-7) y pueden cambiar al registrarse.

**Acuse:** firma, versión por versión (precedente T4); cambios de los apartados 6 a 10 piden firma nueva (14.2). Es obligatoria desde el acuse (RIT, art. 4). Quien se niega: constancia ante dos testigos. **Folio:** sin folio; se controla por versión y acuse. **Formatos:** COMP-ES (registro de sospecha razonable y orden de prueba, y constancia de negativa) y COMP-EA (constancia de aptitud y de resultado), en esta misma carpeta. **Capacitación:** al ingreso y con cambios relevantes; jefaturas y RH, sospecha razonable (CYA-3). **NOM-030:** con esta política vigente, COMPLIANCE_POLITICA_ADICCIONES = Sí. **Condición del Reglamento:** la prueba diaria y la confirmación de alcohol sin laboratorio solo se imprimen con `RIT_ALCOHOL_DEPOSITADO` = Sí (C7, atendida por Axia RH el 21/12/2026).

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
- **Servicio médico** es [SI COMPLIANCE_SERVICIO_MEDICO_VARIOS = No]{{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}}[FIN SI][SI COMPLIANCE_SERVICIO_MEDICO_VARIOS = Sí]el de cada centro de trabajo, conforme a 1.5[FIN SI], que practica los exámenes, valora la aptitud y conserva el expediente clínico.
- **Laboratorio** es [SI COMPLIANCE_LABORATORIO_NOMBRE ≠ vacío]{{COMPLIANCE_LABORATORIO_NOMBRE}}[FIN SI][SI COMPLIANCE_LABORATORIO_NOMBRE = vacío]el que la Empresa contrate y dé a conocer a la persona antes de la prueba[FIN SI], que analiza las muestras de las pruebas de alcohol y drogas y practica las pruebas de confirmación.
- **Sustancias** son el alcohol y las drogas, narcóticos o enervantes, así como cualquier medicamento que pueda alterar la capacidad para trabajar con seguridad.
- **Puesto crítico para la seguridad** es el que la Empresa ha identificado así porque un error en él puede causar daños graves a personas o instalaciones. [SI PUESTOS_CRITICOS_SEGURIDAD ≠ vacío]Los puestos críticos vigentes son: {{PUESTOS_CRITICOS_SEGURIDAD}}.[FIN SI][SI PUESTOS_CRITICOS_SEGURIDAD = vacío]Por ahora, la Empresa no tiene ninguno.[FIN SI]

[SI COMPLIANCE_SERVICIO_MEDICO_VARIOS = Sí]
1.5. El servicio médico de cada centro de trabajo y su medio de contacto son:

| Centro de trabajo | Servicio médico | Contacto |
|---|---|---|
| [POR CADA centro activo] {{CENTRO_NOMBRE}} | {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}} | {{COMPLIANCE_SERVICIO_MEDICO_CONTACTO}} [FIN POR CADA] |
[FIN SI]

#### 2. Responsables y confidencialidad

2.1. El servicio médico decide con autonomía sobre la aptitud de cada persona. La Empresa no puede pedirle que cambie una valoración ni que le entregue información clínica.

2.2. Del servicio médico y del laboratorio, la Empresa solo recibe la constancia de aptitud y de resultado, con las categorías que establecen los apartados 5 y 9. Nunca recibe diagnósticos, padecimientos, medicamentos, valores de laboratorio ni el resultado de una prueba preliminar. Si hace falta separar a alguien de sus funciones mientras llega la confirmación, el servicio médico lo declara no apto temporalmente, sin decir el motivo.[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío] De la prueba diaria de 7.3 bis solo recibe el registro «Sin alcohol» o «No inicia el servicio», sin cifras.[FIN SI]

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

3.4. La persona puede oponerse al médico que la Empresa designe, si expone sus razones. Mientras se resuelve, la Empresa puede designar otro médico. Si no hay acuerdo, resuelve el Tribunal laboral, conforme a la Ley Federal del Trabajo.

3.5. Antes del examen, el personal médico explica a la persona qué se va a valorar, para qué y qué recibirá la Empresa, y le pide firmar su autorización, que conserva el servicio médico. Si no la firma, se sigue el 10.4.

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
b) busca primero ajustes razonables en el puesto o una reasignación compatible, sin reducir el salario. Mientras no haya tareas compatibles, la persona conserva su salario, salvo en los casos del inciso c);
c) si existe una incapacidad expedida por la institución de seguridad social, o una enfermedad contagiosa, aplica lo que la Ley prevé para cada caso; y
d) si el servicio médico dictamina que la persona no es apta para el puesto de forma definitiva y no existe una alternativa compatible, analiza la situación con asesoría jurídica conforme a la Ley, después de escuchar a la persona.

#### 6. Reglas sobre alcohol, drogas y medicamentos

6.1. Ninguna persona trabajadora, incluidas las jefaturas y los directivos, puede:
a) presentarse a trabajar o trabajar en estado de embriaguez o bajo los efectos de drogas, narcóticos o enervantes, salvo prescripción médica en los términos de 6.2;
b) introducir, consumir, poseer o distribuir bebidas alcohólicas o drogas en el centro de trabajo, en vehículos de la Empresa o durante la jornada, incluidas las comisiones.

La prohibición del inciso b) no incluye los medicamentos que la persona lleva para su propio uso, con su prescripción cuando la requieran, ni los productos que maneja como parte de su trabajo.
[SI COMPLIANCE_EM_EVENTOS_ALCOHOL = Sí]
También se exceptúa el consumo moderado de bebidas alcohólicas en los eventos que la Empresa organice y autorice por escrito, fuera de la jornada y sin que las personas que participen vuelvan a sus labores ni conduzcan vehículos de la Empresa después de consumirlas.
[FIN SI]

6.2. Quien tome un medicamento con prescripción médica que pueda afectar su capacidad para trabajar con seguridad lo avisa al servicio médico antes de iniciar su servicio y le presenta la prescripción, [SI COMPLIANCE_SERVICIO_MEDICO_VARIOS = No]por {{COMPLIANCE_SERVICIO_MEDICO_CONTACTO}}[FIN SI][SI COMPLIANCE_SERVICIO_MEDICO_VARIOS = Sí]por el medio de contacto de su centro (1.5)[FIN SI]. Con ese aviso cumple el que la Ley le pide dar a la Empresa. El servicio médico valora su aptitud y solo comunica a la Empresa la categoría que corresponda conforme al apartado 5. La persona no tiene que informar a su jefatura ni a Recursos Humanos el medicamento ni su padecimiento: solo les dice que está en valoración. Mientras recibe la respuesta, no conduce, no opera maquinaria ni realiza funciones críticas, y conserva su salario.

6.3. Lo que una persona haga fuera de la jornada y fuera de las instalaciones solo es relevante para esta política si afecta su estado al presentarse o durante el trabajo.

#### 7. Cuándo se aplican pruebas de detección de alcohol y drogas

Solo se aplican en los siguientes supuestos:

[SI PUESTOS_CRITICOS_SEGURIDAD ≠ vacío]
7.1. **Aleatorias, en los puestos críticos para la seguridad.** Cada {{COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD}}, el sistema de la Empresa selecciona al azar, entre las personas que ocupan un puesto crítico, a las que presentarán la prueba, hasta reunir en el año un número de pruebas no menor al {{COMPLIANCE_AD_ALEATORIAS_PORCENTAJE}} % de esas personas. Una persona puede ser seleccionada más de una vez. Nadie en la Empresa elige a las personas seleccionadas; el sistema conserva el registro de cada selección. La persona seleccionada presenta la prueba el día en que se le notifica.
[FIN SI]

7.2. **Por sospecha razonable.** Cuando dos personas, al menos una de ellas con mando sobre la persona trabajadora o de Recursos Humanos, observen en ese momento signos concretos de que puede estar bajo los efectos de alguna sustancia, como aliento alcohólico, dificultad para hablar o caminar, falta de coordinación, somnolencia anormal o una conducta inusual que ponga en riesgo la seguridad. Las dos personas describen lo que vieron en el registro de sospecha razonable (formato COMP-ES), sin hacer diagnósticos. No puede documentar la sospecha quien tenga un conflicto con la persona trabajadora o una relación con los hechos que pueda restarle imparcialidad. Cuando la persona trabajadora sea una jefatura, la sospecha la documentan otra persona con mando y Recursos Humanos. Si no hay dos personas que puedan documentarla, no se ordena la prueba; si es riesgoso que la persona siga trabajando, la Empresa la separa ese día de sus tareas, con goce de salario.

7.3. **Después de un accidente o incidente grave**, solo a las personas que por su intervención directa pudieron contribuir a que ocurriera, tan pronto como sea posible y sin retrasar la atención médica de nadie. A una persona lesionada solo se le aplica si el personal médico que la atiende lo permite. La prueba y su resultado no retrasan ni condicionan la atención médica ni el aviso del accidente a la institución de seguridad social, que es la que lo califica.

[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío]
7.3 bis. **Antes de iniciar el servicio, solo de alcohol.** Quienes ocupan los puestos que la Empresa determina por su riesgo, como la conducción de vehículos, presentan una prueba de alcohol en aire espirado cada día que trabajan, antes de iniciar el servicio y una vez registrada su entrada. Esos puestos son: {{PUESTOS_PRUEBA_DIARIA_ALCOHOL}}. La prueba se aplica por igual a todas las personas de esos puestos que trabajen ese día, y el tiempo que tome forma parte de la jornada.
[FIN SI]

7.4. Una denuncia, un rumor o la opinión de una persona no bastan para aplicar una prueba.

7.5. **Primero la salud.** Los signos de 7.2 también pueden deberse a una enfermedad, a un golpe o a una sustancia del propio trabajo. Si la persona pierde el conocimiento, convulsiona, se golpeó la cabeza, tiene dolor intenso o dificultad para respirar, o si hay duda, se pide atención médica de urgencia antes que cualquier prueba. A quien no puede expresar su voluntad no se le toma una muestra para los fines de esta política.

#### 8. Cómo se aplican las pruebas

8.1. Las pruebas las practica el servicio médico o el laboratorio, en un lugar privado, que nunca es el domicilio de la persona, y con respeto a su dignidad. La Empresa las paga y el tiempo que toman es tiempo de trabajo. [SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío]La prueba diaria de 7.3 bis puede practicarla también personal capacitado de la Empresa, con un equipo calibrado. [FIN SI]Quien tome la muestra[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío] o aplique la prueba[FIN SI] no puede ser la jefatura de la persona.

8.2. Antes de la prueba, el personal que la aplica:
a) identifica a la persona;
b) le explica qué se va a analizar, para qué y quién conocerá el resultado;
c) le pregunta si toma algún medicamento con prescripción. La persona puede no contestar; si contesta, el dato se registra en un documento que solo conserva el servicio médico; y
d) le pide firmar su autorización para la prueba, que conserva el servicio médico o el laboratorio. La firma acredita que la persona fue informada y que acepta la prueba, no que esté de acuerdo con el resultado. Si no la firma, se sigue el 10.4.

[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío]
En la prueba diaria de 7.3 bis, la explicación se da y la autorización se firma cuando la persona empieza a ocupar el puesto y cada vez que cambie el procedimiento; no se repiten cada día. Quien la aplica no pregunta por medicamentos ni padecimientos; la persona los avisa al servicio médico conforme a 6.2.
[FIN SI]

8.3. La muestra se identifica, se divide y se resguarda con cadena de custodia. Si la cadena de custodia se rompe o la muestra no es suficiente, la prueba no produce efectos y así se registra.[SI RIT_ALCOHOL_DEPOSITADO = Sí] En las pruebas en aire espirado no hay muestra que resguardar: la lectura del equipo se entrega al servicio médico, que es el único que la conserva, y la persona recibe copia si la pide.[FIN SI]

8.4. Un resultado preliminar positivo se confirma en laboratorio. El laboratorio entrega la confirmación dentro de los {{COMPLIANCE_AD_DIAS_CONFIRMACION}} días hábiles siguientes a la toma de la muestra. Antes de informar un positivo, el servicio médico pregunta a la persona si lo explica una prescripción y la valora, aunque no la haya avisado. Si no se obtiene la confirmación, la prueba queda «Sin resultado válido».[SI RIT_ALCOHOL_DEPOSITADO = Sí] Tratándose de alcohol, la confirmación puede hacerse también con una segunda prueba en aire espirado, practicada por personal médico con un equipo de medición de precisión, entre quince y treinta minutos después de la primera, o con una prueba en sangre.[FIN SI]

8.5. Dentro de los {{COMPLIANCE_AD_DIAS_CONTRAANALISIS}} días hábiles siguientes a que se le notifique un resultado positivo confirmado, la persona puede pedir a Recursos Humanos que la parte resguardada de su muestra se analice en un laboratorio distinto. La Empresa cubre el costo. Si los resultados no coinciden, prevalece el más favorable a la persona.[SI RIT_ALCOHOL_DEPOSITADO = Sí] Cuando el alcohol se haya confirmado solo en aire espirado no queda muestra que analizar de nuevo; en ese caso, la persona puede pedir copia de las dos lecturas y de la constancia de calibración del equipo.[FIN SI]

#### 9. Resultados y sus efectos

9.1. Recursos Humanos solo recibe[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío], además del registro diario de 7.3 bis,[FIN SI] el resultado confirmado, con una de estas categorías:
- **Negativo o justificado por prescripción médica.**
- **Positivo confirmado sin prescripción médica.**
- **Sin resultado válido.**

9.2. El día de la prueba:
a) Si la persona presenta signos de estar bajo los efectos de alguna sustancia, no labora ese día y la Empresa la retira con seguridad, aunque el servicio médico todavía no la valore: no se le permite conducir y se le acompaña o se avisa a quien ella designe. Ese día se le paga si el resultado es negativo o justificado, si no hay resultado válido o si no se acredita, en el procedimiento del Reglamento Interior de Trabajo, que se presentó o trabajó bajo esos efectos.
b) Si no presenta signos, ocupa un puesto crítico y el resultado preliminar es positivo, el servicio médico la declara no apta temporalmente. Mientras llega la confirmación, realiza funciones que no sean críticas o queda separada del centro de trabajo con goce de salario.
c) En cualquier otro caso, sigue trabajando normalmente.
[SI RIT_ALCOHOL_DEPOSITADO = Sí y PUESTOS_PRUEBA_DIARIA_ALCOHOL ≠ vacío]
d) Si el resultado positivo es de la prueba diaria de 7.3 bis, la persona no inicia el servicio mientras se confirma. Además se le aplica el inciso a) o el b), según presente o no signos.
[FIN SI]

9.3. Un resultado positivo confirmado sin prescripción médica implica:
a) en un puesto crítico, el retiro de funciones críticas hasta que el servicio médico emita una constancia de aptitud. Mientras tanto, la persona conserva su salario; y
b) en todos los casos, el ofrecimiento de canalización a atención especializada conforme al apartado 11.

9.4. La medida disciplinaria, si procede, se determina por los hechos y conforme al catálogo de conductas del Reglamento Interior de Trabajo, siguiendo su procedimiento y con audiencia previa. En un puesto crítico, el Reglamento prevé como falta el resultado positivo confirmado sin prescripción médica. Fuera de los puestos críticos, un resultado positivo por sí solo no es una falta: lo que puede ser falta es presentarse o trabajar bajo los efectos de una sustancia, o introducirla o consumirla, y eso se acredita con los hechos.

#### 10. Negativa a un examen o a una prueba

10.1. A nadie se le practica un examen o una prueba por la fuerza. Negarse sin causa justificada a un examen obligatorio o a una prueba en los supuestos del apartado 7 es una falta conforme al Reglamento Interior de Trabajo. Antes de registrar la negativa, se explica a la persona esa consecuencia y se le pregunta el motivo.

10.2. Si la persona se niega, se levanta la constancia de negativa (segunda hoja del formato COMP-ES), con el motivo que exprese y la firma de dos testigos. Lo que sigue ese día depende del caso:
a) si había signos de que estaba bajo los efectos de alguna sustancia, se le retira y se le paga conforme a 9.2 a);
b) si no los había y ocupa un puesto crítico, realiza funciones que no sean críticas o queda separada del centro de trabajo con goce de salario, hasta que acepte el examen o la prueba, o el servicio médico valore su aptitud; y
c) en los demás casos, sigue trabajando normalmente.

10.3. No es negativa:
a) no presentarse a un examen o a una prueba por una causa justificada, como una incapacidad o un permiso previamente autorizado;
b) oponerse al médico designado, conforme a 3.4;
c) no poder dar la muestra por una causa física que el servicio médico confirme; ni
d) estar en el supuesto de 7.5.

En esos casos, el examen o la prueba se reprograma o se practica de otra forma.

10.4. **Negativa a firmar.** Sin la autorización firmada, el examen o la prueba no se practica. Si la persona acepta presentarlo, pero no quiere firmar, el personal médico le explica para qué sirve la firma y le pregunta el motivo. Si aun así no firma, se levanta la constancia de negativa y se sigue el 10.2; Recursos Humanos valora si el motivo la justifica. En un examen voluntario, no firmar solo significa que no se practica. Negarse a firmar cualquier otro documento de esta política no es una falta: se hace constar ante dos testigos y el trámite continúa.

#### 11. Ayuda y prevención

11.1. La Empresa considera el consumo problemático de sustancias como una cuestión de salud. Quien lo reconozca y pida ayuda al servicio médico o a Recursos Humanos antes de haber sido seleccionado para una prueba y antes de que exista una sospecha razonable no es sancionado por esa declaración. El servicio médico valora su aptitud y, si ocupa un puesto crítico, mientras tanto realiza funciones que no sean críticas o queda separado del centro de trabajo con goce de salario. La Empresa le facilita la canalización a la institución de seguridad social o a instituciones públicas de atención especializada, y los permisos para acudir a su tratamiento conforme al Reglamento Interior de Trabajo.

11.2. Esa declaración no deja sin efecto una conducta ya cometida ni impide aplicar esta política después. El servicio médico anota la fecha en que la recibió. Si la persona acude a Recursos Humanos, este la canaliza al servicio médico y no lo registra en su expediente laboral. Solo la conoce el servicio médico, salvo lo que la persona decida compartir; la Empresa recibe únicamente la constancia de aptitud.

11.3. Las acciones de promoción de la salud y de prevención de las adicciones forman parte del programa de seguridad y salud en el trabajo de cada centro, que incluye las que recomiendan o dictan las autoridades competentes.

#### 12. Datos de salud

12.1. Los datos de salud se tratan conforme al aviso de privacidad para personas trabajadoras y a la legislación de protección de datos personales. El expediente clínico lo integra y conserva el servicio médico que lo genera, durante el plazo que fije la norma sanitaria aplicable. Recursos Humanos conserva las constancias de aptitud, de resultado y de negativa y los registros de sospecha razonable en una sección separada del expediente laboral, de acceso restringido, durante el plazo que fije su tabla de conservación.

12.2. El sistema de la Empresa registra cada consulta de esas constancias y registros.

12.3. La persona trabajadora puede ejercer sus derechos sobre sus datos ante el servicio médico, respecto del expediente clínico, y ante la Empresa por {{AVISO_CORREO_DATOS}}, respecto de las constancias.

12.4. La Empresa solo entrega constancias o resultados a un tercero cuando lo ordena una autoridad competente, mediante mandato fundado y motivado, o cuando son necesarios para ejercer o defender un derecho en un juicio. Entrega únicamente lo indispensable.

#### 13. Cumplimiento

13.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo, con audiencia previa. Esta política no establece medidas disciplinarias propias.

13.2. Nunca son motivo de sanción:
- tener un padecimiento o una constancia distinta de «Apto»;
- tomar un medicamento con prescripción médica avisado conforme a 6.2;
- pedir ayuda en los términos de 11.1;
- pedir un contraanálisis u oponerse al médico designado; ni
- negarse a un examen voluntario.

13.3. Quien considere que se le pidió un examen o una prueba fuera de estas reglas, que se divulgó su información de salud o que se le discriminó por ella puede denunciarlo[SI CANAL_DENUNCIAS ≠ vacío] por {{CANAL_DENUNCIAS}}[FIN SI]. Hacerlo nunca es motivo de represalia.

#### 14. Capacitación, difusión y revisión

14.1. La Empresa capacita en esta política a cada persona al ingresar y cuando la política cambie de forma relevante. Las jefaturas y las personas de Recursos Humanos reciben además capacitación para identificar y documentar una sospecha razonable. Que alguien no la haya recibido todavía no invalida, por sí solo, lo que observó.

14.2. Esta política se publica en {{INTRANET_NOMBRE}} y en el portal de cada persona trabajadora, que la firma como constancia de recibo y conocimiento. Obliga desde que cada persona firma su acuse. Si alguien se niega a firmar, la entrega se hace constar ante dos testigos y la política obliga desde ese día. Los cambios en los apartados 6 a 10 requieren un nuevo acuse con firma; los demás se comunican con aviso.

14.3. La Empresa la revisa al menos cada {{COMPLIANCE_EM_REVISION_MESES}} meses, cuando cambie la ley o cuando cambien el servicio médico, el laboratorio o los puestos críticos.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}, {{REP_CARACTER}}
{{FIRMA_SELLO_EMPRESA}}

#### Anexo 1. Diagrama de las pruebas de alcohol y drogas

Resume los apartados 7 a 11 de esta política. Los números entre paréntesis remiten a sus numerales. Si difiere del texto, rige el texto.

[Diagrama: `diagramas/COMP-EM.html`]

#### Anexo 2. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica esta política.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y reglamentos** | |
| Ley Federal del Trabajo (DOF 01/04/1970) | Exámenes médicos y oposición al médico (3), certificados de no embarazo (4), suspensión y otro empleo compatible (5.2), alcohol, drogas y prescripción médica (6) y medidas disciplinarias (9.4) |
| Ley General de Salud (DOF 07/02/1984) | Autorización informada y por escrito (3.5, 8.2, 10.4) y genoma humano (4) |
| Ley del Seguro Social (DOF 21/12/1995) | Calificación de los accidentes de trabajo (7.3) |
| Ley Federal para Prevenir y Eliminar la Discriminación (DOF 11/06/2003) | Condiciones de salud y adicciones (1.3, 4, 11) |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Datos de salud (2, 8.2, 12) |
| Reglamento Federal de Seguridad y Salud en el Trabajo (DOF 13/11/2014) | Autonomía del médico y comunicación de la aptitud (2.1, 5.1); prevención de las adicciones (11.3) |
| **Normas oficiales mexicanas** | |
| NOM-030-STPS-2009, Servicios preventivos de seguridad y salud en el trabajo (DOF 22/12/2009) | Programa de seguridad y salud y prevención de las adicciones (11.3) |
| NOM-004-SSA3-2012, Del expediente clínico (DOF 15/10/2012) | Expediente clínico (12.1) |
| NOM-010-SSA-2023, Para la prevención y el control de la infección por virus de la inmunodeficiencia humana (DOF 02/06/2023) | Prueba de detección del VIH (4) |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Exámenes, pruebas, datos de salud, conductas y procedimiento (1.1, 7, 9.4, 10, 13) |
| Avisos de privacidad para personas trabajadoras y para candidatos | Tratamiento de los datos de salud (3.1, 12.1) |
| Programa de seguridad y salud en el trabajo de cada centro | Prevención de las adicciones (11.3) |
| Registro de sospecha razonable y orden de prueba, con la constancia de negativa (COMP-ES) | Sospecha y negativas (7.2, 10.2) |
| Constancia de aptitud y de resultado (COMP-EA) | Lo que recibe la Empresa (5.1, 9.1) |

---

*Notas de redacción (no se imprimen):*
- 1.1 no cita números de artículo del RIT porque la numeración puede variar entre clientes (mismo criterio de COMP-TI).
- COMPLIANCE_EM_EVENTOS_ALCOHOL: decisión de la Empresa en la configuración; por omisión No. Si es Sí, solo exceptúa la conducta 49 en eventos autorizados por escrito; nunca la 50.
- El 11.1 remite a los permisos del RIT; no crea un permiso nuevo. Si Axia RH lo considera conveniente, puede añadir un supuesto de permiso para tratamiento (no lo pido como encargo; lo señalo en RH-12).
- La conducta 21 solo procede por deberes propios de esta política no previstos en otro punto del Anexo C (por ejemplo, no avisar un medicamento en un puesto crítico, E5).
- (v1.1) 7.3 bis, 8.1, 8.4 y 9.2 d) recogen el RIT, arts. 60.1 (d), 60.2 y 60.3. PUESTOS_PRUEBA_DIARIA_ALCOHOL imprime la lista de la versión depositada; solo incluye puestos críticos (PUESTO_CRITICO_SEGURIDAD = Sí), por eso el 9.2 b) alcanza a todos ellos.
- (v1.1) Redacción propia de esta línea, que el RIT no trae, aprobada por el usuario en revisión final (21/12/2026): que la prueba se aplique por igual a todas las personas del puesto (evita que se use para señalar a alguien); que la explicación no se repita ni se firme cada día; que quien la aplica no pregunte por medicamentos (no es personal médico, RIT, art. 61); quién conserva la lectura; y qué recibe la persona cuando no queda muestra para el contraanálisis (M4 supone una muestra resguardada).
- (v1.1) Si dentro de los treinta minutos no hay personal médico para la segunda prueba en aire, la confirmación se hace en sangre o en laboratorio. Sin confirmación, el resultado es «Sin resultado válido» y el día se paga: el alcohol se elimina en horas y una confirmación tardía no prueba nada.
- (v1.1) **Solo política** (S7, decisión del usuario del 21/12/2026): la Empresa aplica la prueba diaria y lleva su registro por su cuenta; la plataforma no la opera ni la guarda. El «registro diario» de 2.2 y 9.1 es el de la Empresa.
- (v1.2) 10.4: sin la autorización firmada no se practica el examen ni la prueba, porque la Ley General de Salud pide que el consentimiento conste por escrito (art. 51 Bis 2) y la LFPDPPP, que el de los datos sensibles se dé con firma u otro mecanismo de autenticación (art. 8). Es la aplicación literal de la propuesta AD-14 del corte de origen, que no había llegado al texto.
- (v1.2) 14.2: misma regla que COMP-CE 6.1 y COMP-AN 13.1. La constancia de negativa vale como acuse vigente (especificación, 5.1).
- (v1.2) 5.2 b): sin incapacidad ni enfermedad contagiosa no hay causa de suspensión (LFT, art. 42), así que el salario se sigue pagando.
- (v1.2) 12.4: LFPDPPP, art. 36, fr. VI. El texto anterior impedía a la Empresa usar la constancia en su propia defensa.
- (v1.2) COMPLIANCE_SERVICIO_MEDICO_VARIOS se calcula: Sí cuando dos centros activos tienen nombre o contacto distinto.
