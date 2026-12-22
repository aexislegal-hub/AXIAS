# Autodiagnóstico laboral y de capacitación (Axia RH y Axia CYA)

Especificación para programación · **Versión 1.4** · 22/12/2026 (la recomendación del registro electrónico abarca las tres etapas; en la v1.3, recomendación del registro electrónico a empresas de 251 personas o más en total: secciones 5, 6 y 9 y variables; en la v1.2, área de Capacitación de Axia CYA aprobada por el usuario el 22/12/2026 e incorporada aquí por el Cerebro de Axia CYA, a petición del usuario: F-1 a F-5 precisadas, F-6 nueva, fundamento de la multa y casos de prueba; v1.1: el tamaño para el registro electrónico se cuenta por centro de trabajo: C-5, su hallazgo, secciones 5, 9 y 10, y variables; sobre la 1.0 del mismo día) · **Propuesta aprobada por el usuario el 21/12/2026.**
Fuente: propuesta v0.1 (Claude Docs, https://claude.ai/artifact/5HzLk8V8aemtTUXsg9QqcA), que queda como historial.

Es un solo cuestionario para lo laboral y la capacitación. Sigue el modelo de los autodiagnósticos de Axia NOMs y Axia REPSE: público, gratuito, sin cuenta y con informe por correo a nombre de AEXIS. Tiene una pregunta sobre el tamaño de la empresa, entre 26 y 32 preguntas de evidencia y 3 señales. Se responde en unos diez minutos.

**Motor común.** Pantallas, envío y reintentos, prospectos, límites contra el abuso, privacidad y conservación son los de `axia-noms/especificaciones/Autodiagnóstico NOMs - Especificación para programación.md`, v1.0 (secciones 3, 4.0, 6 y 8). Aquí va lo que cambia; donde haya diferencia, manda este documento.

## 0. Quién escribe cada parte

Decisión del usuario del 21/12/2026: Axia CYA escribe lo propio de capacitación.

| Parte | Responsable |
| --- | --- |
| Estructura, pantallas, cálculo, informe, señales, datos personales y las áreas de Contratos, Pagos y prestaciones, Jornada y descansos, Cambios y salidas, y Reglamento y disciplina | Axia RH, en este documento |
| Área de Capacitación: preguntas, opciones que no cuentan, condiciones, pesos, textos de los hallazgos, fundamentos, multas que les correspondan y módulo al que pasa cada respuesta | Axia CYA, en `axia-cya/especificaciones/Autodiagnóstico - Área de Capacitación - Axia CYA.md` |

**Desde la v1.2 (22/12/2026),** el área de Capacitación de este documento (F-1 a F-6) es la versión de Axia CYA aprobada por el usuario; su fuente es `axia-cya/especificaciones/Autodiagnóstico - Área de Capacitación - Axia CYA.md`. Si Axia CYA la cambia y el usuario lo aprueba, el cambio se incorpora aquí.

**Lo que el área de Capacitación debe respetar para encajar:**

1. Las columnas de las secciones 3 y 4 y las cuatro opciones de respuesta de la sección 2.
2. Claves F-1, F-2 y siguientes. Una clave retirada no se reutiliza.
3. Pesos de 1 a 3, y un texto de hallazgo para cada pregunta. Sin él, falla la garantía de la sección 5.
4. Los hallazgos dicen «No puede mostrar…», nunca «incumple», y ninguna pregunta pide montos, adeudos ni nombres.
5. Se recomiendan hasta seis preguntas, para que el cuestionario siga en unos diez minutos. Si hacen falta más, se le plantea al usuario.
6. P-1 es la única pregunta de perfil. Otra condición se resuelve con una opción que no cuenta.
7. Recalcular los casos de prueba de la sección 9 que cambien.

## 1. Decisiones aprobadas

| # | Decisión | Regla | Por qué |
| --- | --- | --- | --- |
| 1 | Un solo resultado | Un color general y un color por área. Capacitación es la sexta área, junto a Contratos, Pagos y prestaciones, Jornada y descansos, Cambios y salidas, y Reglamento y disciplina | Capacitación solo tiene de 4 a 6 preguntas; aparte sería un cuestionario demasiado corto |
| 2 | Capacitación siempre visible | Si Capacitación no sale en verde, al menos uno de los cinco hallazgos del informe es de capacitación | Sin esta regla, los hallazgos de contratos y pagos ocuparían los cinco lugares |
| 3 | Se responde por empresa | Una razón social por cuestionario, no por centro. Solo el registro electrónico (C-5) mira el tamaño de cada centro | Contratos, pagos y capacitación se revisan en toda la empresa. El de NOMs sigue siendo por centro |
| 4 | Una sola pregunta de perfil | Solo cuántas personas trabajan en la empresa. Lo que no aplica se contesta con una opción como «Nadie ha dejado la empresa» y no cuenta | Menos preguntas para quien no sabe de leyes |
| 5 | El informe no reproduce las respuestas | Dice «No puede mostrar…», nunca «incumple», y no pide montos, adeudos ni nombres | El informe podría llegar a un juicio o a una inspección. Así no queda una lista de faltas reconocidas por la empresa |
| 6 | Fuera de alcance | Seguridad y salud, servicios especializados y el protocolo contra la violencia y el acoso (LFT 132, fr. XXXI) no se califican; el informe avisa que se revisan aparte | Los dos primeros ya tienen su autodiagnóstico; el protocolo es de Axia Compliance |

## 2. Pantallas

Flujo: Inicio → Su empresa → La prueba → Señales → Resultado → Datos → Confirmación. Las reglas de pantalla son las de Axia NOMs (su especificación v1.0, sección 3). Aquí van solo los textos que cambian.

**Inicio**

> **Si mañana lo demanda una persona trabajadora o llega un inspector del trabajo, ¿qué no podría mostrar?**
>
> Este autodiagnóstico revisa lo que toda empresa debe tener de su personal: contratos, pagos, horarios, reglamento, salidas y capacitación. En cada punto le pregunta si tiene el documento que lo prueba. Le toma unos diez minutos. No necesita crear una cuenta.
>
> Al terminar verá, sin dar ningún dato, su resultado general. Si quiere el informe con lo más importante por atender, se lo enviamos por correo.
>
> - Responda por una sola empresa (razón social). Si tiene varias, evalúe cada una por separado.
> - «No sé» es una respuesta válida. Cuenta como algo que hay que revisar, nunca como cumplimiento.

**Entrada de «La prueba»**

> Ahora le preguntamos por los documentos. En un juicio o en una inspección no basta con decir que se hace: hay que mostrarlo.

**Opciones de respuesta**

| Opción | Ayuda | Valor |
| --- | --- | --- |
| Sí, y lo puedo mostrar | Tiene el documento y lo encontraría hoy | 1 |
| Sí, pero no tengo el documento | Se hace, pero nada lo prueba | 0.5 |
| No | — | 0 |
| No sé | — | 0 |
| La opción propia de la pregunta, si la hay | — | No cuenta |

**Resultado (sin dar datos)**

- Rojo: **Hay puntos importantes que hoy no podría probar.**
- Ámbar: **Su empresa cumple en parte, pero le faltan documentos.**
- Verde: **Su empresa podría probar casi todo lo que revisamos.**

> Revisamos {{RHCYA_AUTODIAG_AREAS}} áreas: {{RHCYA_AUTODIAG_AREAS_ROJO}} en rojo, {{RHCYA_AUTODIAG_AREAS_AMBAR}} en ámbar y {{RHCYA_AUTODIAG_AREAS_VERDE}} en verde.

Igual que en NOMs, esta pantalla no muestra el color de cada área ni los hallazgos: van en el informe.

**Datos para el informe.** Los mismos campos, aviso simplificado y casilla «No deseo que AEXIS me contacte…» de Axia NOMs (3.6), con este texto en lugar de «Sus respuestas sobre el centro de trabajo…»: «Sus respuestas sobre su empresa sirven para preparar el informe. No le pedimos datos sensibles ni datos de sus trabajadores.»

## 3. Preguntas

**Peso.** 3: lo que se revisa primero o lo que más caro sale si falta. 2: obligación o prueba importante. 1: refuerza la prueba. **NE:** no evidente; muchas empresas no saben que lo necesitan. Los pesos son criterio de Axia RH, no de la ley.

### Su empresa

| Clave | Pregunta | Validación | Uso |
| --- | --- | --- | --- |
| P-1 | ¿Cuántas personas trabajan en su empresa, sumando todos sus centros? | Entero mayor que cero. Ayuda: «Si no lo sabe exacto, escriba un aproximado» | Activa F-2 y F-5 (más de {{UMBRAL_CMPCA_PERSONAS}}) y C-5 |

### Contratos

| Clave | Pregunta | Opción que no cuenta | Se muestra si | Peso | NE |
| --- | --- | --- | --- | --- | --- |
| A-1 | ¿Cada persona que trabaja en su empresa tiene un contrato escrito, firmado por ella y por la empresa, y recibió su copia? | — | Siempre | 3 | No |
| A-2 | ¿Sus contratos dicen el puesto, el horario, el lugar de trabajo, el salario, el día de pago, los días de descanso, las vacaciones, que la persona recibirá capacitación y a quién nombra como beneficiarios? | — | Siempre | 2 | Sí |
| A-3 | Si contrata por obra, por tiempo determinado, por temporada, a prueba o con capacitación inicial: ¿el contrato está firmado y dice la causa o cuánto dura ese periodo? | Todos mis contratos son por tiempo indeterminado y sin periodo de prueba | Siempre | 2 | Sí |
| A-4 | Si alguien trabaja desde su casa más del {{UMBRAL_TELETRABAJO_PORC}} % de su tiempo: ¿su contrato dice qué equipo se le entregó, qué gastos se le pagan y su horario? | Nadie trabaja así | Siempre | 2 | Sí |
| A-5 | ¿Cada persona recibió el aviso de privacidad de la empresa sobre el uso de sus datos? | — | Siempre | 1 | Sí |

### Pagos y prestaciones

| Clave | Pregunta | Opción que no cuenta | Se muestra si | Peso | NE |
| --- | --- | --- | --- | --- | --- |
| B-1 | ¿Cada persona recibe, en cada pago, un recibo de nómina (CFDI) que incluye todo lo que se le paga? | — | Siempre | 3 | No |
| B-2 | ¿Todo su personal está dado de alta en el IMSS con el salario que realmente recibe? | — | Siempre | 3 | No |
| B-3 | ¿Puede mostrar, por persona, qué días de vacaciones tomó y que se le pagó la prima vacacional? | Nadie ha cumplido un año en la empresa | Siempre | 2 | No |
| B-4 | ¿Entrega cada año a cada persona una constancia con su antigüedad y los días de vacaciones que le tocan? | Nadie ha cumplido un año en la empresa | Siempre | 2 | Sí |
| B-5 | ¿Puede mostrar que pagó el último aguinaldo completo y antes del 20 de diciembre? | La empresa todavía no llega a su primer aguinaldo | Siempre | 3 | No |
| B-6 | Si le tocó repartir utilidades (PTU) este año: ¿puede mostrar que las pagó a tiempo? | No nos tocó repartir utilidades | Siempre | 3 | No |
| B-7 | ¿Una comisión con representantes del personal y de la empresa hizo el proyecto de reparto y se publicó para que el personal lo revisara? | — | B-6 = Sí (cualquiera de las dos) o No sé | 2 | Sí |
| B-8 | ¿Su empresa está afiliada al Fonacot y puede mostrar la constancia? | — | Siempre | 2 | Sí |

### Jornada y descansos

| Clave | Pregunta | Opción que no cuenta | Se muestra si | Peso | NE |
| --- | --- | --- | --- | --- | --- |
| C-1 | ¿Lleva un registro de la hora de entrada y de salida de cada persona, y conserva el del último año? | — | Siempre | 3 | No |
| C-2 | ¿Los horarios de su personal están por escrito y caben en el máximo de {{JORNADA_MAXIMA_ANIO}} horas por semana que rige este año? | — | Siempre | 3 | Sí |
| C-3 | Cuando alguien trabaja tiempo extra, ¿queda registrado y aparece pagado en su recibo? | Nadie trabaja tiempo extra | Siempre | 2 | No |
| C-4 | ¿Su personal descansa al menos un día por semana y, si trabaja en domingo o en día festivo, su recibo muestra el pago adicional? | — | Siempre | 2 | No |
| C-5 | En sus centros de trabajo con {{RHCYA_REGISTRO_ELECTRONICO_MINIMO}} personas o más, ¿el registro de entradas y salidas es electrónico? | Ninguno de nuestros centros llega a ese número | Solo si P-1 es igual o mayor que {{RHCYA_REGISTRO_ELECTRONICO_MINIMO}} en la fecha en que contesta | 2 | No |

### Cambios y salidas

| Clave | Pregunta | Opción que no cuenta | Se muestra si | Peso | NE |
| --- | --- | --- | --- | --- | --- |
| D-1 | Cuando cambia el puesto, el salario, el horario o el lugar de trabajo de una persona, ¿lo firman por escrito? | No ha habido cambios | Siempre | 2 | Sí |
| D-2 | ¿Quedan registrados, con su comprobante, los permisos, las faltas y las incapacidades? | No ha habido permisos, faltas ni incapacidades | Siempre | 2 | No |
| D-3 | De quienes dejaron la empresa en el último año, ¿tiene el convenio o la renuncia firmados, el desglose del finiquito y la prueba del pago? | Nadie ha dejado la empresa en el último año | Siempre | 3 | No |
| D-4 | Si despidió a alguien en el último año, ¿le entregó por escrito la causa y la fecha, o avisó al Tribunal dentro de los cinco días hábiles siguientes? | No hemos despedido a nadie en el último año | Siempre | 3 | Sí |
| D-5 | ¿Tiene un cuadro con la antigüedad de todo su personal, hecho por una comisión y dado a conocer? | — | Siempre | 1 | Sí |

### Reglamento y disciplina

| Clave | Pregunta | Opción que no cuenta | Se muestra si | Peso | NE |
| --- | --- | --- | --- | --- | --- |
| E-1 | ¿Tiene un reglamento interior de trabajo depositado ante el Centro Federal de Conciliación y Registro Laboral? | — | Siempre | 2 | Sí |
| E-2 | ¿El reglamento lo hizo una comisión con representantes del personal, y puede probar que lo repartió y lo tiene a la vista? | — | E-1 = Sí (cualquiera de las dos) o No sé | 2 | Sí |
| E-3 | Antes de sancionar a alguien, ¿queda por escrito que se le escuchó? | No hemos sancionado a nadie | Siempre | 2 | Sí |

### Capacitación

**Versión de Axia CYA, aprobada por el usuario el 22/12/2026 (sección 0).** F-6 no depende del tamaño.

| Clave | Pregunta | Opción que no cuenta | Se muestra si | Peso | NE |
| --- | --- | --- | --- | --- | --- |
| F-1 | ¿Tiene por escrito un plan y programas de capacitación vigentes, por periodos de no más de dos años, que comprendan todos los puestos de su empresa? | — | Siempre | 3 | Sí |
| F-2 | ¿Puede mostrar el acta de integración de su comisión mixta de capacitación (o su formato DC-1) y las actas de sus sesiones del último año? | — | P-1 mayor que {{UMBRAL_CMPCA_PERSONAS}} | 3 | Sí |
| F-3 | De los cursos que dio en el último año, ¿cada persona que aprobó recibió su constancia (DC-3)? | — | Siempre | 2 | No |
| F-4 | ¿Avisó a la STPS, en su sistema en línea (SIRCE), de las constancias que entregó? | Todavía no vence el plazo | F-3 = Sí (cualquiera de las dos) o No sé | 2 | Sí |
| F-5 | Si terminó la relación de alguien porque no acreditó su periodo de prueba o de capacitación inicial, ¿tiene por escrito la opinión de la comisión mixta de capacitación, dada antes de la terminación? | No he terminado ninguna relación por ese motivo | P-1 mayor que {{UMBRAL_CMPCA_PERSONAS}} | 2 | Sí |
| F-6 | Si contrata con capacitación inicial, ¿puede mostrar qué capacitación recibió cada persona durante ese periodo (temas, fechas, horas y quién la dio) y cómo se evaluó? | No contrato con capacitación inicial | Siempre | 2 | Sí |

### Señales

Opciones: Sí, No y No sé.

| Clave | Pregunta | Efecto |
| --- | --- | --- |
| S-1 | ¿Hay personas que trabajan con horario o siguiendo sus instrucciones, pero cobran por honorarios o sin contrato de trabajo? | Sí o No sé: cuenta en Contratos como una pregunta de peso 3 sin documento, lo pone en rojo y es hallazgo |
| S-2 | ¿Tiene una demanda laboral, un citatorio a conciliación o una inspección del trabajo en curso? | Sí: es el primer hallazgo y no cambia el color. No sé: nota «Confírmelo hoy: los plazos son cortos» |
| S-3 | ¿Trabaja en su empresa personal de otra empresa, o su personal trabaja en las instalaciones de sus clientes? | Sí o No sé: el informe enlaza el autodiagnóstico de servicios especializados (REPSE). No cambia el color |

## 4. Textos de los hallazgos

Cada hallazgo del informe lleva el título, por qué importa, lo que le pedirían y el fundamento. La última columna dice a qué módulo pasa la respuesta si la empresa contrata.

| Clave | Título | Por qué importa | Lo que le pedirían | Fundamento | Pasa a |
| --- | --- | --- | --- | --- | --- |
| A-1 | No puede mostrar el contrato firmado de cada persona | Si falta el contrato, la ley le atribuye esa falta a la empresa. En un juicio, la empresa tiene que probar lo que pactó; si no puede, se toma por cierto lo que diga la persona. | Contrato firmado de cada persona, con prueba de que recibió su copia | LFT 24, 26, 784 fr. VII, 804 fr. I y 805 | Contratación |
| A-2 | No puede mostrar contratos con todos los datos que pide la ley | Los formatos comunes suelen omitir la capacitación y los beneficiarios. El inspector revisa la cláusula de capacitación en una muestra de contratos. | Contratos con esos datos | LFT 25 | Contratación |
| A-3 | No puede mostrar la causa o la duración de sus contratos temporales o a prueba | Sin causa escrita, la relación se considera por tiempo indeterminado: terminarla al vencer el plazo puede tratarse como un despido. | Contratos con la causa o el periodo por escrito | LFT 35 a 37 y 39-A a 39-E | Contratación |
| A-4 | No puede mostrar los contratos con las condiciones de teletrabajo | El trabajo en casa que rebasa ese porcentaje es teletrabajo y pide un contrato con más datos, aunque la empresa no lo llame así. | Contrato o convenio con las condiciones de teletrabajo | LFT 330-A, 330-B y 330-E | Contratación |
| A-5 | No puede mostrar la entrega del aviso de privacidad a su personal | La empresa maneja identificaciones, cuentas bancarias y datos de salud de su personal, y debe informar para qué los usa. | Aviso de privacidad con acuse | LFPDPPP 14 a 16 | Contratación |
| B-1 | No puede mostrar los recibos de nómina con todo lo que paga | La empresa tiene que probar cuánto pagó. Lo que no está en el recibo es difícil de acreditar, y el inspector compara los recibos con lo que dice el personal. | Recibos de nómina (CFDI) y comprobantes de pago | LFT 101, 784 fr. XII, 804 fr. II y 805; LISR 99 fr. III | Contratación; validación de pagos |
| B-2 | No puede mostrar que todo su personal está en el IMSS con su salario real | El alta se presenta dentro de los cinco días hábiles siguientes al ingreso. La inspección compara la cédula de cuotas con los salarios que declara el personal. | Avisos de alta y cédula de cuotas | LSS 15 fr. I; LFT 784 fr. XIV y 804 fr. IV | Contratación |
| B-3 | No puede mostrar las vacaciones tomadas ni el pago de la prima vacacional | Si no puede probar que la persona las tomó y que se le pagaron, puede tener que pagarlas. | Solicitudes o constancias firmadas y recibos con la prima vacacional | LFT 76, 78, 80, 784 frs. X y XI, y 804 fr. IV | Vacaciones y aguinaldo |
| B-4 | No puede mostrar la constancia anual de antigüedad y vacaciones | La ley obliga a entregarla cada año y pocas empresas lo hacen. | Constancia anual con acuse de cada persona | LFT 81 | Vacaciones y aguinaldo |
| B-5 | No puede mostrar el pago completo y a tiempo del aguinaldo | La empresa tiene que probar el pago, la fecha y el monto, también de quien no cumplió el año. | Recibos del aguinaldo y comprobantes de pago con fecha | LFT 87, 784 fr. IX y 804 fr. IV | Vacaciones y aguinaldo; validación de pagos |
| B-6 | No puede mostrar el pago de las utilidades (PTU) | Se pagan dentro de los 60 días siguientes a la fecha en que debe pagarse el impuesto anual. Tiene su propia multa. | Declaración anual, recibos de PTU y comprobantes de pago | LFT 117, 122, 784 fr. XIII, 804 fr. IV y 994 fr. II | PTU; validación de pagos |
| B-7 | No puede mostrar la comisión ni el proyecto de reparto de utilidades | Pagar no basta: el reparto lo determina una comisión, y el personal tiene derecho a revisarlo y a hacer observaciones. | Acta de la comisión y proyecto publicado | LFT 125 | PTU |
| B-8 | No puede mostrar la afiliación de su empresa al Fonacot | Es obligatoria y gratuita, aunque nadie del personal tenga crédito. | Constancia de afiliación | LFT 132 fr. XXVI Bis | Fonacot |
| C-1 | No puede mostrar el registro de entradas y salidas de su personal | Sin registro, la empresa no puede probar el horario, las faltas ni el tiempo extra. | Registro de entradas y salidas del último año | LFT 784 frs. III y VIII, 804 fr. III y 805 | Análisis de jornada |
| C-2 | No puede mostrar que sus horarios caben en el máximo legal de este año | El máximo semanal baja poco a poco hasta llegar a 40 horas en 2030. Lo que lo rebasa se paga como tiempo extra. | Horarios por escrito, vigentes este año | LFT 59 y 61; decreto DOF 01/05/2026, transitorio segundo | Análisis de jornada; modificación de condiciones |
| C-3 | No puede mostrar el registro y el pago del tiempo extra | Es de lo que más se reclama en los juicios. El recibo debe mostrarlo por separado para poder probarlo. | Registro de horas y recibos con el pago del tiempo extra | LFT 66 a 68 y 784 fr. VIII | Análisis de jornada |
| C-4 | No puede mostrar los descansos ni el pago de domingos y festivos trabajados | El domingo lleva una prima. El festivo trabajado se paga con salario doble, además del salario del día. | Calendario de descansos y recibos con esos pagos | LFT 69, 71, 73 a 75 y 784 frs. IX y XI | Análisis de jornada |
| C-5 | No puede mostrar el registro electrónico de la jornada | En los centros de ese tamaño, el registro electrónico ya es obligatorio y tiene su propia multa. | Sistema de registro y archivo para entregar a la autoridad | LFT 132 fr. XXXIV y 994 fr. IV Bis; disposiciones de la STPS (DOF 16/12/2026), Quinta, fr. I, y transitorio segundo | Análisis de jornada |
| D-1 | No puede mostrar por escrito los cambios de puesto, salario, horario o lugar | Si el contrato dice una cosa y la práctica otra, la empresa no puede probar que la persona aceptó el cambio. | Convenios o comunicados firmados | LFT 24, 25 y 784 frs. VII, VIII y XII | Modificación de condiciones |
| D-2 | No puede mostrar el registro de permisos, faltas e incapacidades | Las faltas las tiene que probar la empresa. Sin registro, no puede descontarlas ni sancionarlas con seguridad. | Solicitudes, autorizaciones y certificados de incapacidad | LFT 42, 132 fr. XXVII Bis y 784 fr. III | Permisos y licencias |
| D-3 | No puede mostrar los documentos y el pago de quienes dejaron la empresa | Un finiquito sin desglose o sin prueba de pago puede reclamarse después. | Renuncia o convenio con el desglose, y comprobante de pago | LFT 33, 784 y 804 | Terminación |
| D-4 | No puede mostrar el aviso escrito del despido | Sin ese aviso, la ley presume que el despido fue injustificado, aunque hubiera causa. | Aviso de rescisión con acuse, o promoción ante el Tribunal | LFT 47, últimos párrafos, y 784 fr. VI | Terminación |
| D-5 | No puede mostrar el cuadro general de antigüedades | La ley lo pide y casi nadie lo tiene. También sirve para probar la fecha de ingreso. | Cuadro general de antigüedades y prueba de su publicación | LFT 158 | Cuadro de antigüedades |
| E-1 | No puede mostrar un reglamento interior de trabajo depositado | El reglamento surte efectos desde que se deposita. Sin él, una suspensión por disciplina no se sostiene. | Reglamento con su constancia de depósito | LFT 422 a 425 | Reglamento interior |
| E-2 | No puede mostrar la comisión del reglamento ni que lo repartió | Un reglamento que el personal no conoce es difícil de aplicar. | Acta de la comisión, acuses de entrega y foto de su publicación | LFT 424 fr. I y 425 | Reglamento interior |
| E-3 | No puede mostrar que escuchó a la persona antes de sancionarla | La ley da derecho a ser oída antes de la sanción. Una medida sin ese paso se puede anular. | Acta con la versión de la persona y la medida | LFT 423 fr. X | Reglamento interior |
| F-1 | No puede mostrar un plan de capacitación vigente para todos los puestos | Es obligatorio sin importar el tamaño de la empresa. Dar cursos sin plan no basta, y el inspector coteja el plan con los puestos de su organigrama. | Plan y programas de capacitación (formato DC-2 o equivalente), formulados con la comisión mixta cuando existe | LFT 132 fr. XV, 153-A, 153-F Bis y 153-H; Acuerdo STPS DOF 14/06/2013, arts. 9 a 12 | Planes y programas |
| F-2 | No puede mostrar la comisión mixta de capacitación ni sus sesiones | Con más de {{UMBRAL_CMPCA_PERSONAS}} personas es obligatoria. Ya no se registra ante la STPS, pero debe existir: si no se muestra el acta, el inspector la da por no cumplida. | Acta de integración o formato DC-1, y actas de sesión | LFT 153-E; Acuerdo STPS DOF 14/06/2013, arts. 7 y 8 | Comisión mixta |
| F-3 | No puede mostrar constancias (DC-3) de los cursos del último año | El personal puede decir que tomó cursos, pero lo que cuenta es la constancia. Si no hubo cursos, tampoco hay forma de acreditar que capacita. | Constancias DC-3 autentificadas, con acuse | LFT 153-T y 153-V; Acuerdo STPS DOF 14/06/2013, arts. 24 y 26 | Constancias |
| F-4 | No puede mostrar el aviso de sus constancias a la STPS | Muchas empresas entregan constancias y olvidan el aviso. Se presenta dentro de los 60 días hábiles siguientes a cada año del plan y a su término. | Acuse del SIRCE | LFT 153-V; Acuerdo STPS DOF 14/06/2013, art. 26, y Acuerdo DOF 04/04/2025 | Constancias y SIRCE |
| F-5 | No puede mostrar la opinión de la comisión sobre quien no acreditó el periodo de prueba o la capacitación inicial | La ley pide tomar en cuenta esa opinión para terminar la relación sin responsabilidad. Si no existe o es posterior, la terminación es más difícil de sostener. | Opinión escrita de la comisión, anterior a la terminación o del mismo día | LFT 39-A y 39-B | Comisión mixta; terminación |
| F-6 | No puede mostrar la capacitación que dio durante la capacitación inicial | Para terminar la relación al concluir ese periodo, la empresa tiene que probar que dio la capacitación y que la persona no adquirió los conocimientos. La constancia DC-3 solo la recibe quien aprueba, así que no sirve para eso. Sin ese registro, la terminación puede tratarse como un despido. | Programa de la capacitación inicial, registro de lo impartido (temas, fechas, horas, quién la dio, asistencia) y evaluación | LFT 39-B y 153-V | Planes y programas (programa del puesto); gestión de cursos (expediente de la capacitación inicial) |
| S-1 | Puede haber personas que la ley considera trabajadoras y no tienen contrato | Lo que cuenta es cómo se trabaja, no cómo se paga. Si hay subordinación, hay relación de trabajo con todas sus prestaciones. | Contrato de trabajo, o pruebas de que el servicio es realmente independiente | LFT 20, 21 y 784 fr. VII | Contratación |
| S-2 | Tiene un asunto laboral en curso con plazos que corren | No acudir a la conciliación causa multa. Una demanda se contesta en 15 días; si no se contesta, se tiene por cierto casi todo lo que pide la otra parte. | El citatorio, la demanda o el acta, con su fecha de notificación | LFT 684-E fr. IV, 873-A y 994 fr. VIII | Atención de AEXIS |

Se agregan las notas ya aprobadas en NOMs para «Sí, pero no tengo el documento» y «No sé», cambiando «Ante el inspector» por «En un juicio o una inspección».

## 5. Reglas del resultado

Es el mismo cálculo de Axia NOMs, por área en lugar de por norma:

1. **Puntaje del área:** suma de peso × valor, entre la suma de pesos de las preguntas que cuentan.
2. **Rojo:** menos de 50 %, o alguna pregunta de peso 3 en No o No sé. **Verde:** 90 % o más, sin ninguna de peso 3 en No o No sé. **Ámbar:** lo demás.
3. **Color general:** rojo si hay un área en rojo; si no, ámbar si hay una en ámbar; si no, verde.
4. **Hallazgos, hasta cinco, en este orden:** S-2 en Sí; S-1 en Sí o No sé; peso 3 en No o No sé; peso 3 sin documento; peso 2 no evidente. Si no se juntan tres, se completan solo hasta tres con las demás de peso 2 y luego con las de peso 1. En cada paso se sigue el orden de las áreas y de las preguntas.
5. **Lugar para capacitación:** si Capacitación no está en verde y ningún hallazgo es de esa área, su primer hallazgo ocupa el siguiente lugar libre o, si ya hay cinco, sustituye al último.

**Garantía:** un resultado que no es verde siempre tiene al menos un hallazgo.

**Color:** AUTODIAG_SEMAFORO, por área y general. **Hallazgos:** AUTODIAG_HALLAZGOS, lista ordenada de 0 a 5 claves. Las respuestas se guardan con RHCYA_AUTODIAG_BANCO_VERSION, y un informe ya enviado no se vuelve a generar con otra versión.

**C-5, registro electrónico.** El tamaño se cuenta **por centro de trabajo** (decisión del usuario, 22/12/2026), con la tabla de fechas del módulo 9: centros de 251 personas o más, desde el 01/05/2027; de 51 a 250, desde el 01/01/2029; de 11 a 50, desde el 01/01/2030. Los de 1 a 10 están exceptuados.

- RHCYA_REGISTRO_ELECTRONICO_MINIMO es el menor tamaño ya obligado en la fecha en que contesta: 251, 51 u 11. Antes del 01/05/2027 está vacío y C-5 no se muestra.
- No se agrega otra pregunta de perfil. Si toda la empresa (P-1) no llega a ese número, ningún centro llega. Si llega, la opción que no cuenta separa a las empresas grandes con centros pequeños.
- **Nota del informe.** Se imprime si queda alguna fecha futura con un tamaño mínimo que no rebase P-1, o si contestó «Ninguno de nuestros centros llega a ese número»: «El registro electrónico de la jornada se exige por etapas, según el tamaño: {{RHCYA_REGISTRO_ELECTRONICO_ETAPAS}}. Los centros de hasta 10 personas están exceptuados. Aquí contamos el tamaño por centro de trabajo; las reglas de la Secretaría del Trabajo no lo dicen de forma expresa.» Con 10 personas o menos en toda la empresa no se imprime.
- RHCYA_REGISTRO_ELECTRONICO_ETAPAS lista las etapas, vigentes o futuras, cuyo mínimo no rebasa P-1. Ejemplo con 120 personas: «de 51 a 250 personas, desde el 1 de enero de 2029; de 11 a 50, desde el 1 de enero de 2030».
- **Recomendación (aprobada por el usuario, 22/12/2026).** Si P-1 es 11 o más, el informe agrega en Notas, antes o después de la fecha: «Su empresa tiene {{RHCYA_REGISTRO_ELECTRONICO_RECOMENDADO_MINIMO}} personas o más en total. Le recomendamos llevar el registro electrónico en todos sus centros desde el {{RHCYA_REGISTRO_ELECTRONICO_RECOMENDADO_FECHA}}, aunque sean pequeños: si la autoridad contara el tamaño por empresa, le sería exigible desde ese día.» Las dos variables salen de la etapa que corresponde a P-1: con 251 o más, 1 de mayo de 2027; de 51 a 250, 1 de enero de 2029; de 11 a 50, 1 de enero de 2030. No es hallazgo, no cambia el color y no cuenta en C-5.

## 6. Informe

PDF con membrete de AEXIS, generado en el servidor y adjunto al correo. **Asunto:** Su autodiagnóstico laboral y de capacitación. Apartados:

1. **Cómo leer este informe.** «Este informe resume, con base en sus respuestas, qué documentos de su personal podría mostrar en un juicio o en una inspección. No es un dictamen ni una opinión legal, y no revisa documentos.» Sigue el significado de los colores.
2. **Resultado general.**
3. **Resultado por área:** nombre y color, de rojo a verde.
4. **Lo más importante por atender:** los hallazgos de la sección 4. Si no hay: «No encontramos hallazgos graves en lo que nos respondió.»
5. **Notas,** solo las que correspondan: S-2 en No sé, S-3, las etapas del registro electrónico y su recomendación (sección 5).
6. **Cuánto puede costar.** Texto:

> **En un juicio:** si la empresa no presenta los documentos que la ley le obliga a conservar, se toma por cierto lo que diga la persona sobre ellos, salvo prueba en contrario. Si no prueba la causa de un despido, puede pagar, además de la indemnización o la reinstalación, hasta doce meses de salarios vencidos, más intereses.
>
> **En una inspección:** la ley fija estas multas por infracción. La autoridad decide el monto según la gravedad, el daño, la capacidad económica y la reincidencia. Si una misma omisión afecta a varias personas, se sanciona por cada una. Este informe no calcula una multa.

Los montos salen de la tabla de cifras. Si falta una cifra vigente, su fila no se imprime. El informe imprime solo las filas con alguna pregunta en No, No sé o sin documento, con su equivalente en pesos:

| Tema | Preguntas | Multa (veces la UMA) | Fundamento (LFT) |
| --- | --- | --- | --- |
| Capacitación | F-1 a F-4 | 250 a 5,000 | 994 fr. IV (incumplimiento del art. 132 fr. XV) |
| Reparto de utilidades | B-6 y B-7 | 250 a 5,000 | 994 fr. II |
| Registro electrónico de la jornada | C-5 | 250 a 5,000 | 994 fr. IV Bis |
| Afiliación al Fonacot | B-8 | 50 a 1,500 | 994 fr. III |
| Vacaciones y descanso semanal | B-3 y C-4 | 50 a 250 | 994 fr. I |
| Las demás faltas a la Ley Federal del Trabajo sin multa propia | A-1, A-2, B-1, B-4, B-5, C-2, C-3, D-5 | 50 a 5,000 | 1002 |

Las preguntas que no están en la tabla no imprimen multa: o bien su consecuencia es perder la prueba en un juicio, o bien la multa está en otra ley y no se ha verificado.

7. **Lo que este autodiagnóstico no revisa.** «No revisamos el contenido de sus documentos: uno incompleto o vencido no le sirve de prueba. Tampoco revisamos la seguridad y salud en el trabajo, los servicios especializados (REPSE) ni el protocolo contra la violencia y el acoso, que también es obligatorio. Pregúntenos por ellos.» Con enlaces a los otros dos autodiagnósticos.
8. **Siguiente paso.** «Si quiere que revisemos sus documentos y ordenemos lo que le falta, responda el correo con el que recibió este informe.»

## 7. Al contratar

- Consultoría AEXIS vincula a mano el cuestionario con la empresa (RHCYA_AUTODIAG_EMPRESA_VINCULADA), dentro de los 12 meses de conservación. **Nada entra como cumplido.**
- «Sí, y lo puedo mostrar» crea la tarea «Carga el documento que nos dijiste que tienes». «Sí, pero no tengo el documento», «No» y «No sé» crean un pendiente en el módulo de la columna «Pasa a».
- Las respuestas de Capacitación pasan a Axia CYA solo si la contrató. Si contrató solo una de las dos líneas, lo de la otra se queda en el informe.
- P-1 no pasa: el número de personas sale del alta.
- El autodiagnóstico interno de Axia CYA (EXP-2) no cambia. Ese califica documentos ya cargados de un cliente; este es para quien todavía no lo es.

## 8. Datos personales

Mismas reglas de Axia NOMs: AEXIS es responsable, nada se guarda si no se pide el informe y todo se suprime a los 12 meses. El aviso integral es el mismo, con el nombre «Aviso de privacidad integral del autodiagnóstico laboral y de capacitación» y la referencia a «su empresa» en lugar de «centro de trabajo».

No se agrega la casilla de aceptación expresa que tiene el de REPSE. La ley la pide para datos financieros o patrimoniales (LFPDPPP 7), y aquí no se preguntan montos, adeudos ni situación fiscal.

## 9. Casos de prueba

Calculados con las reglas de la sección 5. Las señales van en No, salvo que se diga otra cosa.

(v1.2) Con F-6, que se muestra siempre, cada caso suma una pregunta; ningún color ni hallazgo cambia. F-6 va en «Sí, y lo puedo mostrar» salvo en los casos 4 y 5 (como las demás) y en el 14 («No contrato con capacitación inicial»).

| # | Caso | Preguntas | Resultado | Hallazgos |
| --- | --- | --- | --- | --- |
| 1 | 10 personas, todo «Sí, y lo puedo mostrar» | 29 | Verde, 6 áreas en verde | Ninguno |
| 2 | 60 personas, todo «Sí, y lo puedo mostrar» | 31 | Verde | Ninguno; se muestran F-2 y F-5 |
| 3 | 300 personas en junio de 2027, todo «Sí, y lo puedo mostrar» | 32 | Verde | Ninguno; se muestra C-5 con 251; se imprime la recomendación |
| 4 | 10 personas, todo «Sí, pero no tengo el documento» | 29 | Ámbar, 6 áreas en ámbar | A-1, B-1, B-2, B-5, F-1 |
| 5 | 10 personas, todo «No» | 26 | Rojo, 6 áreas en rojo | A-1, B-1, B-2, B-5, F-1 |
| 6 | Solo falta el plan de capacitación (F-1 en No) | 29 | Rojo; solo Capacitación en rojo | F-1 |
| 7 | Todo en No, salvo Capacitación, donde solo falla F-4 | 27 | Rojo; Capacitación en ámbar | A-1, B-1, B-2, B-5, F-4 (regla 5) |
| 8 | Solo falta el aviso al SIRCE (F-4 en No) | 29 | Ámbar | F-4 |
| 9 | Sin reglamento (E-1 en No) y sin sanciones; lo demás acreditable | 28 | Rojo; solo Reglamento en rojo | E-1 |
| 10 | Solo falta registrar y pagar el tiempo extra (C-3 en No) | 29 | Ámbar | C-3 |
| 11 | Solo falta el cuadro de antigüedades (D-5 en No) | 29 | Verde | D-5 |
| 12 | S-1 en No sé, lo demás acreditable | 29 | Rojo; Contratos en rojo | S-1 |
| 13 | S-2 en Sí, lo demás acreditable | 29 | Verde | S-2 |
| 14 | Empresa nueva de 8 personas, con todas las opciones que no cuentan y lo demás acreditable | 28 | Verde | Ninguno |
| 15 | 300 personas en junio de 2027, en dos centros de 150: C-5 «Ninguno de nuestros centros llega a ese número»; lo demás acreditable | 32 | Verde; C-5 no cuenta | Ninguno; se imprimen la nota de etapas y la recomendación |
| 16 | 300 personas en junio de 2027, un centro de 260 con registro en papel (C-5 en No); lo demás acreditable | 32 | Ámbar | C-5; se imprime la recomendación |
| 17 | 120 personas en junio de 2027, todo «Sí, y lo puedo mostrar» | 31 | Verde | Ninguno; C-5 no se muestra; la nota lista las etapas de 2029 y 2030; recomendación con 51 personas y 1 de enero de 2029 |
| 18 | 40 personas en junio de 2027, todo «Sí, y lo puedo mostrar» | 29 | Verde | Ninguno; recomendación con 11 personas y 1 de enero de 2030 |

También se corrieron 200,000 combinaciones al azar: ningún resultado distinto de verde quedó sin hallazgos, y Capacitación siempre tuvo el suyo cuando no salió en verde.

## 10. Pendientes que no bloquean

- **Registro electrónico:** el conteo por centro es criterio del usuario (22/12/2026). Las disposiciones no lo dicen de forma expresa; el sustento y el riesgo están en el módulo 9, sección 16, punto 9. Si la STPS lo aclara en otro sentido, se cambia la regla de C-5.
- **LFT 994 fr. IV (fila Capacitación):** confirmado el 22/12/2026 en el texto de la Cámara de Diputados, última reforma DOF 14/05/2026.
- **Ley Federal del Trabajo:** cotejada con el texto oficial del proyecto, última reforma DOF 14/05/2026.
- **Ley del Seguro Social, art. 15, fr. I (B-2):** plazo de cinco días hábiles confirmado el 22/12/2026 en el texto de la Cámara de Diputados, última reforma DOF 15/01/2026.

## Impacto en el sistema

Ninguna variable es de empresa, organigrama ni alta. Las variables nuevas se piden a Axia Plataforma (encargo del 22/12/2026).

| Variable | Nivel | Tipo y validación | Qué activa |
| --- | --- | --- | --- |
| AUTODIAG_PRODUCTO (ya existe) | Evento del prospecto | Se agrega el valor «RH y CYA» | Aviso, informe, conservación y filtro de prospectos |
| RHCYA_AUTODIAG_BANCO y RHCYA_AUTODIAG_BANCO_VERSION | Plataforma | Tabla con versión y vigencia por fila; texto (v1.0) | Preguntas, hallazgos e informe |
| RHCYA_AUTODIAG_AREAS, RHCYA_AUTODIAG_AREAS_ROJO, RHCYA_AUTODIAG_AREAS_AMBAR y RHCYA_AUTODIAG_AREAS_VERDE | Sistema | Enteros | Resultado e informe |
| RHCYA_REGISTRO_ELECTRONICO_MINIMO | Calculada con la fecha y la tabla del módulo 9 | Entero: 251, 51 u 11; vacía antes del 01/05/2027 | C-5 |
| RHCYA_REGISTRO_ELECTRONICO_ETAPAS | Calculada con P-1 y la tabla del módulo 9 | Texto; vacía con 10 personas o menos | Nota del informe |
| RHCYA_REGISTRO_ELECTRONICO_RECOMENDADO_MINIMO y RHCYA_REGISTRO_ELECTRONICO_RECOMENDADO_FECHA | Calculadas con P-1 y la tabla del módulo 9 | Entero (251, 51 u 11) y fecha de esa etapa; vacías con 10 personas o menos | Recomendación del informe |
| RHCYA_AUTODIAG_EMPRESA_VINCULADA | Evento; la fija Consultoría AEXIS | Referencia a una razón social | Sección 7 |
| UMBRAL_CMPCA_PERSONAS | Plataforma, tabla con vigencia | Entero; 50, comparación «mayor que» | F-2 y F-5 |
| JORNADA_MAXIMA_ANIO | Calculada de JORNADA_MAXIMA (ya existe) | Horas del año en curso | Texto de C-2 |
| MULTA_994_I, _II, _III, _IV y _IV_BIS, y MULTA_1002, cada una con _MIN_UMA y _MAX_UMA | Tabla de cifras con vigencia; los pesos se calculan con la UMA | Números | Informe, apartado 6 |

No se usan AUTODIAG_CENTRO ni AUTODIAG_CENTRO_VINCULADO: este cuestionario es por empresa. Se reutilizan sin cambio las demás variables AUTODIAG_ y AEXIS_, UMBRAL_TELETRABAJO_PORC y la tabla de fechas del registro electrónico.
