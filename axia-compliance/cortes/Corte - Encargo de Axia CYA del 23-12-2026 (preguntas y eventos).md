# Corte — Encargo de Axia CYA del 23/12/2026: preguntas, repetición de cursos y eventos

Hilo «Atender nuevo encargo de Axia CYA» de Axia Compliance · Corte 2 · 23/12/2026 · Estado: **las 49 preguntas, aprobadas por el usuario el 23/12/2026 (tarjeta, «Sí, aprobar y fusionar»; PR 168)**; lo demás aplica decisiones ya tomadas. **CB6 (corte 2): cuatro preguntas del curso del Comité, por aprobar por el usuario.** Cierre hecho por el hilo con autorización del Cerebro.

**Encargo que se atiende:** `axia-cya/encargos-para-axia-compliance.md`, fila del 23/12/2026, «Catálogo POLCAP v1.4: lo que falta de CYA-7 a CYA-23», puntos (1) a (4). Remite a `axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md` v1.4 (en adelante, «POLCAP»), secciones 1.2, 1.3, 2.1 a 2.6 y 4.

**Fuentes leídas (main, 23/12/2026, commit dda58b3):** POLCAP v1.4; `encargos-para-axia-cya.md` (CYA-7 a CYA-23); COMP-PF v1.0, COMP-VH v1.1 (completa y corta), COMP-PA v1.2, COMP-TF v1.1, COMP-IN v1.2, COMP-HJ v1.2 y COMP-EM v1.1.1; especificaciones de esas políticas; diccionario, 13.9 y 13.12 a 13.18. Las preguntas de IN-1 e IN-2 se cotejaron además con COMP-IN v1.3, definitivo desde el 23/12/2026 (PR 167), y siguen siendo correctas.

**Relación con el corte anterior:** `Corte - Encargo de Axia CYA sobre el catálogo de capacitaciones.md` (19/12/2026, CA1 a CA6 e Y1) sigue vigente. Este lo complementa. **Nomenclatura:** CB1 a CB6.

---

## I. Resumen

1. **Preguntas (CB1).** 49 preguntas para los siete cursos: PF-1 (6), PF-2 (5), VH-1 (10, cuatro de ellas condicionadas), PA-1 (7), TF-1 (7, dos condicionadas), IN-1 (8) e IN-2 (6).
2. **Repetición de cursos (CB2).** VH-2 e IN-2 ya tienen su lista de apartados. Además, los apartados de la versión corta de COMP-VH tienen otra numeración, y la lista «2 a 7» no le sirve.
3. **Eventos (CB3).** Se publican las cuatro funciones que pide Axia CYA, al entrar y al salir. Nunca revelan un caso.
4. **Decisiones del usuario del 23/12/2026 (CB4).** IN-1 cada año y TF-1 en fila propia no contradicen ninguna decisión ni texto de esta línea.
5. **Hallazgos (CB5).** Tres preguntas que ya están en el catálogo necesitan revisión: una se valida y dos se ajustan.

---

## II. CB1. Preguntas de comprobación

**Criterios.**
- Cada pregunta describe una situación y tiene una sola respuesta correcta (✓). La respuesta correcta cambia de lugar. Se recomienda a Axia CYA mostrar las opciones en orden aleatorio, porque en las preguntas anteriores casi siempre es la b).
- La **explicación** se muestra después de responder (POLCAP 1.5). La **fuente** es para control y no se muestra. Sirve para suspender la pregunta cuando una Empresa cambia ese numeral (POLCAP 2.5, punto 3).
- Las preguntas entre `[SI …]` y `[FIN SI]` solo existen si se cumple la condición.
- PF-1 y VH-1 comparten curso, igual que PA-1 e IN-2 con CP-4. Por eso no se repite entre ellas la misma pregunta.
- Ninguna pregunta cita artículos del Reglamento Interior de Trabajo.
- La numeración de la fuente es la del modelo completo, no la impresa.

### PF-1 · Fatiga al conducir

1. Vas conduciendo por trabajo y notas que se te cierran los ojos. ¿Qué haces primero? a) Bajas la ventana y sigues, si falta poco. b) Le llamas a tu jefatura mientras conduces. c) ✓ Te detienes en un lugar seguro y permitido, y desde ahí avisas a tu jefatura.
   - Explicación: primero te pones a salvo y después avisas.
   - Fuente: COMP-PF 5.1.
2. Al avisar que tienes fatiga, ¿qué debes explicar? a) ✓ Nada sobre tu vida personal ni tu salud: basta con avisar. b) Qué medicamento tomas. c) Por qué dormiste mal.
   - Explicación: la jefatura registra la fecha, la hora, la tarea y la medida tomada. No registra causas, padecimientos ni medicamentos.
   - Fuente: COMP-PF 5.1 y 5.3.
3. ¿Cuánto tiempo seguido puedes conducir sin una pausa? a) Toda la jornada, si descansas al terminar. b) ✓ Hasta {{COMPLIANCE_PF_HORAS_CONTINUAS}} horas; después haces una pausa de al menos {{COMPLIANCE_PF_MINUTOS_CONDUCCION}} minutos. c) El que tú consideres seguro.
   - Explicación: el tiempo de comida o de reposo cuenta como pausa si dura al menos lo mismo.[SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí] En los servicios de autotransporte federal se cumplen también los tiempos de su norma, y rige el límite que dé más descanso.[FIN SI]
   - Fuente: COMP-PF 4.1, 4.2 y 4.6.
4. Durante la pausa: a) aprovechas para cargar o descargar. b) puedes trabajar y sumar esos minutos para salir antes. c) ✓ no conduces, no operas equipo, no cargas y no descargas.
   - Explicación: las pausas son para recuperarte; no se acumulan ni se cambian por salir antes.
   - Fuente: COMP-PF 4.3 y 4.5.
5. Avisaste que tienes fatiga y te piden seguir conduciendo. ¿Qué haces? a) Sigues, porque es una orden. b) ✓ No sigues. Quien te lo ordena incumple la política, y avisar nunca es motivo de sanción. c) Sigues, pero más despacio.
   - Explicación: [SI CANAL_DENUNCIAS ≠ vacío]puedes denunciarlo por {{CANAL_DENUNCIAS}}. [FIN SI]Vuelves a conducir solo cuando confirmes que puedes hacerlo con seguridad y tu jefatura no observe señales de fatiga.
   - Fuente: COMP-PF 5.2 c), 5.5, 8.1 y 9.1.
6. Saliste tarde y mañana te toca conducir temprano, sin completar el descanso entre jornadas. ¿Qué procede? a) ✓ Se recorre tu hora de entrada para completar el descanso, y eso no es un retardo. b) Tu jefatura puede autorizarte un descanso más corto. c) Conduces y descansas al regresar.
   - Explicación: el descanso reducido por una causa imprevista nunca se autoriza a quien va a conducir.
   - Fuente: COMP-PF 3.1 a 3.3.

### PF-2 · Fatiga en otras tareas de riesgo

1. ¿Cuál de estas es una señal de fatiga que pone en riesgo la seguridad? a) Tener prisa por terminar. b) ✓ Reaccionar con lentitud, repetir errores o no poder concentrarte. c) Que la tarea te parezca aburrida.
   - Explicación: también lo es el sueño.
   - Fuente: COMP-PF 1.3.
2. Operas un equipo y adviertes fatiga. ¿Qué haces? a) Terminas lo que falta y después avisas. b) Le pides a un compañero que te cubra, sin decirlo. c) ✓ Avisas de inmediato a tu jefatura, que te retira de esa tarea y te da una pausa u otra tarea segura.
   - Explicación: no tienes que explicar causas personales ni de salud, y avisar nunca es motivo de sanción.
   - Fuente: COMP-PF 5.1, 5.2 y 5.5.
3. ¿Cuándo vuelves a la tarea de riesgo? a) ✓ Cuando confirmas que puedes hacerla con seguridad y tu jefatura no observa señales de fatiga. b) Cuando termina la pausa, aunque sigas con sueño. c) Cuando lo decide tu jefatura, sin preguntarte.
   - Explicación: se necesitan las dos cosas.
   - Fuente: COMP-PF 5.2 c).
4. En tu tarea, ¿qué puede sustituir a la pausa? a) Trabajar más despacio. b) ✓ Cambiar a una tarea que no sea de riesgo, al menos por el mismo tiempo. c) Salir antes.
   - Explicación: las pausas no se acumulan. Si la tarea no puede quedar sola, tu jefatura organiza el relevo.
   - Fuente: COMP-PF 4.4 y 4.5.
5. Terminó tu turno y tu relevo no llegó. ¿Qué haces? a) Te vas y dejas el equipo funcionando. b) Te quedas hasta que llegue, sin importar la hora. c) ✓ Avisas a tu jefatura. Puedes continuar con orden de horas extra, y solo hasta el máximo diario que fija la ley.
   - Explicación: al llegar a ese máximo, te sustituye otra persona capacitada o la tarea se detiene de forma segura.
   - Fuente: COMP-PF 2.1 y 2.3.

### VH-1 · Manejo seguro y actuación en accidentes

1. Tu licencia venció ayer y hoy tienes un viaje de trabajo. ¿Qué haces? a) Viajas y la renuevas esta semana. b) ✓ Lo avisas hoy mismo y no conduces hasta regularizarla. c) Viajas si te acompaña alguien con licencia.
   - Explicación: avisar no es una falta; conducir sin licencia vigente sí lo es.
   - Fuente: COMP-VH 2.3 (versión corta, 2.4).
2. ¿Cuánto alcohol puedes tener en el organismo al conducir por trabajo? a) El que permita el reglamento de tránsito. b) Un poco, si ya pasaron varias horas. c) ✓ Nada.
   - Explicación: tampoco se conduce bajo los efectos de drogas. Si un medicamento afecta tu capacidad para conducir, avisa que no puedes hacerlo; a tu jefatura no le explicas causas de salud.
   - Fuente: COMP-VH 2.5 (versión corta, 2.5).
3. Un mensaje de trabajo llega a tu teléfono mientras conduces. ¿Qué haces? a) ✓ No lo lees ni lo contestas hasta que te detengas en un lugar permitido. b) Lo lees en el semáforo. c) Contestas con pocas palabras.
   - Explicación: solo puedes hablar con manos libres y por el tiempo indispensable. Nadie puede exigirte que contestes mientras conduces.
   - Fuente: COMP-VH 5.1 b) y 5.2 (versión corta, 3.1 b) y 3.2).
4. [SI COMPLIANCE_VH_ALCANCE = Vehículos de la Empresa]Al recibir un vehículo ves un golpe que no está anotado. ¿Qué haces? a) Nada, porque no lo causaste. b) Lo dices al devolver el vehículo. c) ✓ Lo notificas en ese momento, para que quede anotado.
   - Explicación: quien no notifica un daño responde por él, salvo que demuestre que ya existía o que no se le puede atribuir.
   - Fuente: COMP-VH 3.3.[FIN SI]
5. [SI COMPLIANCE_VH_ALCANCE = Vehículos de la Empresa]En la revisión del día notas que los frenos fallan. ¿Qué haces? a) Sales despacio y lo reportas al volver. b) ✓ Lo avisas y no usas el vehículo hasta que el responsable de vehículos confirme la reparación. c) Lo llevas a reparar por tu cuenta.
   - Explicación: negarte a conducir por una falla que compromete la seguridad no es una falta.
   - Fuente: COMP-VH 6.1, 6.2 y 6.4.[FIN SI]
6. Chocas y hay una persona lesionada. ¿Qué haces primero? a) ✓ Te detienes, señalas el lugar si es seguro y llamas al 911, sin mover a la persona salvo que corra un riesgo mayor. b) La subes a tu vehículo y la llevas al hospital. c) Te retiras para avisar a tu jefatura.
   - Explicación: después llamas a la aseguradora y a tu jefatura, tomas fotografías y anotas los datos de los demás vehículos, conductores y testigos.
   - Fuente: COMP-VH 7.1 (versión corta, 4.1).
7. La otra persona te propone arreglarse ahí mismo con dinero. ¿Qué haces? a) Aceptas si es poco. b) Firmas que tuviste la culpa, para terminar pronto. c) ✓ No firmas convenios, no das dinero y no aceptas responsabilidad en nombre de la Empresa.
   - Explicación: llamas a la aseguradora, que atiende el trámite. Ante la autoridad dices la verdad y puedes pedir la asistencia de un abogado antes de declarar.
   - Fuente: COMP-VH 7.1 c) y e) (versión corta, 4.1 c) y e)).
8. Intentan robarte el vehículo. ¿Qué haces? a) Aceleras para escapar. b) ✓ No te resistes. En un lugar seguro llamas al 911, a la aseguradora y a tu jefatura. c) Negocias para conservar la mercancía.
   - Explicación: tu vida va primero.[SI COMPLIANCE_VH_ALCANCE = Vehículos de la Empresa] Entregar el vehículo bajo amenaza no es una falta.[FIN SI]
   - Fuente: COMP-VH 7.5 (versión corta, 4.4).
9. [SI COMPLIANCE_VH_PROPIO = Con autorización]¿Cuándo puedes usar tu propio vehículo para el trabajo? a) Cuando tu jefatura te lo pida. b) Cuando quieras, si lo avisas después. c) ✓ Con la autorización previa del responsable de vehículos, mientras sigan vigentes tu licencia, tu tarjeta de circulación y tu seguro con daños a terceros.
   - Explicación: la autorización termina cuando vence cualquiera de esos documentos. Nadie está obligado a usar su vehículo, salvo que lo haya acordado en su contrato. El trayecto habitual entre tu casa y el trabajo no requiere autorización.
   - Fuente: COMP-VH 12.1 y 12.4 (versión corta, 1.2, 2.1 y 2.3).[FIN SI]
10. [SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí Y COMPLIANCE_VH_ALCANCE = Vehículos de la Empresa]En un servicio de autotransporte federal, ¿cómo llenas tu bitácora de horas de servicio? a) ✓ Durante el viaje, con los tiempos reales. b) Al final de la semana, de memoria. c) Con los tiempos que te indique tu jefatura.
   - Explicación: la bitácora es personal. Nadie pide, llena ni acepta una con tiempos falsos.
   - Fuente: COMP-VH 5.5.[FIN SI]

### PA-1 · Recepción por puertas abiertas

1. Una persona del equipo de una jefatura que depende de ti pide hablar contigo. ¿Qué haces? a) Le pides que primero hable con su jefatura. b) ✓ La atiendes en ese momento o fijas la conversación dentro de {{COMPLIANCE_PA_DIAS_CITA}} días hábiles. c) Le pides que explique por qué no acudió con su jefatura.
   - Explicación: cada persona elige con quién hablar y no tiene que dar razones.
   - Fuente: COMP-PA 2.1 y 2.3.
2. No puedes resolver el asunto en la conversación. ¿Qué sigue? a) Lo pasas al área que corresponde y termina tu parte. b) Esperas a que la persona vuelva a preguntar. c) ✓ Lo registras ese mismo día en la Plataforma y das la respuesta dentro de {{COMPLIANCE_PA_DIAS_RESPUESTA}} días hábiles, aunque la solución dependa de otra área.
   - Explicación: quien recibe el asunto se encarga de la respuesta. Si necesitas más tiempo, avisas antes de que venza el plazo; se amplía una sola vez.
   - Fuente: COMP-PA 3.2, 3.3 y 6.1.
3. Lo que la persona pide no es posible. ¿Qué haces? a) ✓ Se lo dices en el plazo y le explicas por qué. b) No respondes, para evitar un conflicto. c) Le dices que lo vas a ver, sin dar una fecha.
   - Explicación: si no está conforme, puede llevar el asunto a la jefatura superior, a Recursos Humanos o a la Dirección.
   - Fuente: COMP-PA 3.3 y 3.4.
4. Una persona te cuenta, «solo para desahogarse», que un compañero la humilla todos los días, y te pide no hacer nada. ¿Qué haces? a) Respetas su petición y no lo comentas. b) ✓ Lo tratas como denuncia: le ofreces registrarlo en el canal en ese momento y, si no lo hace, lo registras tú ese mismo día. c) Hablas con el compañero para que lo arreglen entre ellos.
   - Explicación: es una denuncia aunque no use esa palabra. No investigas, no haces careos, no concilias y no prometes guardar el secreto.
   - Fuente: COMP-PA 5.1 y 5.2.
5. En ese caso, la persona no quiere que aparezca su nombre. ¿Qué haces? a) Le explicas que sin nombre no se puede registrar. b) Pones su nombre y pides reserva. c) ✓ Registras los hechos sin su nombre y le entregas el folio y la clave de seguimiento.
   - Explicación: el canal recibe denuncias anónimas. Si ella misma las escribe, le entregas el equipo para que lo haga.
   - Fuente: COMP-PA 4.1 y 5.2 b) y c).
6. Los hechos señalan a alguien de Recursos Humanos y la persona está en peligro. Además de registrar la denuncia, ¿qué haces? a) ✓ Pides ayuda a los servicios de emergencia y avisas a la Dirección, solo con la información necesaria para protegerla. b) Avisas a Recursos Humanos, como en cualquier otro caso. c) Esperas a que el canal responda.
   - Explicación: si los hechos no señalan a Recursos Humanos, el aviso es a esa área.
   - Fuente: COMP-PA 5.3.
7. En la conversación te piden un aumento de salario. ¿Qué haces? a) Ofreces revisarlo si mejora su desempeño. b) ✓ No ofreces ni acuerdas nada; la orientas sobre el trámite que corresponde. c) Le preguntas si está afiliada a un sindicato.
   - Explicación: en estas conversaciones no se ofrecen ni se acuerdan condiciones de trabajo, y nunca se pregunta por la afiliación ni la actividad sindical.
   - Fuente: COMP-PA 3.6; CYA-11 (la prohibición sindical va solo en el curso).

### TF-1 · Trabajo flexible para jefaturas

1. Quieres cambiar los turnos de tu equipo el próximo mes y las condiciones del trabajo permiten consultarlo. ¿Qué haces primero? a) Comunicas los turnos nuevos el día que empiezan. b) ✓ Explicas la propuesta y sus razones, y das al menos tres días hábiles para opinar. c) Lo sometes a votación y aplicas lo que gane.
   - Explicación: después comunicas la decisión, qué propuestas se adoptaron y por qué no las demás, y lo registras en la Plataforma. Si el cambio es urgente, puedes aplicarlo antes y escuchar dentro de los tres días hábiles siguientes.
   - Fuente: COMP-TF 2.1 a 2.3.
2. El rol de esta semana sigue las reglas que ya consultaste con tu equipo. ¿Debes consultarlo otra vez? a) ✓ No. Se consultan las reglas del rol, no cada rol. b) Sí, cada semana. c) Sí, pero solo a quienes no estuvieron de acuerdo.
   - Explicación: vuelves a consultar cuando cambien las reglas.
   - Fuente: COMP-TF 2.1.
3. Una persona te avisa por mensaje que hospitalizaron a su mamá y necesita irse. ¿Qué haces? a) Le pides primero un comprobante. b) Le pides que haga su solicitud y espere la respuesta de Recursos Humanos. c) ✓ Autorizas su salida en ese momento; la solicitud se completa al regresar.
   - Explicación: si atiende una tarea que no puede quedar sola, organizas el relevo de inmediato. El aviso de una emergencia familiar no se puede negar.
   - Fuente: COMP-TF 3.1 a 3.3.
4. ¿Con qué comprueba la persona la emergencia? a) Con el diagnóstico de su familiar. b) ✓ Con cualquier documento que muestre el hecho y su fecha, sin diagnósticos ni detalles médicos. c) Con una fotografía que te envía a ti.
   - Explicación: el comprobante lo revisa solo Recursos Humanos. Si no existe un documento, basta una explicación por escrito que pueda verificarse.
   - Fuente: COMP-TF 3.6 y 9.3.
5. Recursos Humanos te informa un horario temporal para una persona de tu equipo y no te dice el motivo. ¿Qué haces? a) Le preguntas el motivo a la persona. b) No lo aplicas hasta conocerlo. c) ✓ Lo respetas y no preguntas.
   - Explicación: el horario que autoriza Recursos Humanos se respeta sin preguntar el motivo, ni a la persona ni a esa área.
   - Fuente: COMP-TF 3.7.
6. [SI COMPLIANCE_HIB_FLEX = Sí]Una persona pide un horario flexible. ¿Qué puedes considerar para decidir? a) ✓ Solo los criterios de la política, iguales para todas las personas. b) Su antigüedad y la confianza que le tienes. c) Si tiene hijos, porque podría faltar más.
   - Explicación: los criterios son las funciones, la seguridad, el personal que el área necesita, que no quede sola en tareas que requieren compañía y que se respeten sus descansos[SI COMPLIANCE_HIB_PERIODO_PRUEBA = Sí], y que haya terminado su periodo de prueba o de capacitación inicial[FIN SI]. Las responsabilidades de cuidado nunca cuentan en contra.
   - Fuente: COMP-TF 5.2 y 5.4.[FIN SI]
7. [SI COMPLIANCE_HIB_FLEX = Sí]Varias personas piden el mismo horario y no puede darse a todas. ¿Qué haces? a) Se lo das a quien lo pidió primero. b) Lo niegas a todas, para ser imparcial. c) ✓ Les propones turnarse antes de negarlo.
   - Explicación: una negativa se responde por escrito, con el criterio que no se cumple y la razón concreta.
   - Fuente: COMP-TF 5.3 y 6.2 c).[FIN SI]

### IN-1 · Personas investigadoras internas

1. Te designan para investigar y la persona señalada es tu amiga cercana. ¿Qué haces? a) Aceptas, porque puedes ser imparcial. b) Investigas, pero otra persona firma el informe. c) ✓ Lo dices y te apartas; te sustituyen ese mismo día.
   - Explicación: tampoco investiga quien reportó o presenció los hechos, tiene mando sobre las personas involucradas, depende de ellas o es su familiar. Los plazos no se reinician.
   - Fuente: COMP-IN 6.2 a 6.4.
2. ¿Cuál es una buena pregunta para una entrevista? a) «¿Verdad que Luis se llevó el material?» b) ✓ «¿Qué viste ese día en el almacén?» c) «¿Por qué crees que Luis es culpable?»
   - Explicación: las preguntas abiertas dejan que la persona cuente lo que sabe, sin sugerirle la respuesta.
   - Fuente: COMP-IN 7.2.
3. Una testigo te pide que nadie sepa lo que declaró. ¿Qué le respondes? a) ✓ Le explicas qué parte puede llegar a conocer la persona señalada y que nadie puede tomar represalias. b) Le prometes secreto absoluto. c) Le dices que está obligada a declarar.
   - Explicación: la persona señalada debe conocer las pruebas para defenderse, así que un secreto absoluto no se puede cumplir.
   - Fuente: COMP-IN 4.3 y 7.2.
4. En una entrevista aparecen hechos de acoso. ¿Qué haces? a) Los investigas junto con los demás. b) ✓ No preguntas más sobre ellos, los registras ese mismo día en {{CANAL_DENUNCIAS}} y sigues con los otros hechos. c) Los incluyes en el informe para que el Comité decida.
   - Explicación: la violencia, el acoso, el hostigamiento sexual y la discriminación se atienden con el protocolo, de principio a fin.
   - Fuente: COMP-IN 2.1 y 2.2.
5. Necesitas revisar el correo institucional de la persona señalada. ¿Qué haces? a) Le pides a sistemas que te dé acceso. b) Lo revisas cuando la persona no esté. c) ✓ Pides la orden que prevé la política de uso de tecnologías de la información; sin ella no se revisa.
   - Explicación: una prueba obtenida de forma ilícita no se usa. De cada prueba anotas quién la entregó, cuándo y dónde se guarda.
   - Fuente: COMP-IN 5.6 y 7.4.
6. ¿Cuándo entrevistas a la persona señalada? a) ✓ Solo si es indispensable para aclarar un dato; para defenderse tiene su audiencia. b) Siempre, y antes que a nadie. c) Nunca, está prohibido.
   - Explicación: si la entrevistas, le dices de qué se trata y que puede acompañarla una persona trabajadora de su confianza. La entrevista no sustituye la audiencia.
   - Fuente: COMP-IN 7.3.
7. La investigación se alarga. ¿Qué pasa con el plazo? a) Se detiene mientras investigas. b) ✓ Sigue corriendo: entregas el informe a más tardar en la fecha que marca el expediente, con las pruebas que hayas reunido. c) Lo amplías tú, si lo justificas.
   - Explicación: después de la fecha límite ya no se puede imponer ninguna medida.
   - Fuente: COMP-IN 5.4, 8.1 y 10.4.
8. ¿Qué dice tu informe? a) Quién es responsable y qué sanción merece. b) Quién presentó la denuncia por el canal. c) ✓ Los hechos, las pruebas y lo que no pudo comprobarse, sin afirmar que la persona es responsable.
   - Explicación: todavía no se le escucha. La medida la decide el Comité después de la audiencia.
   - Fuente: COMP-IN 8.2 y 10.2.

### IN-2 · Qué hace una jefatura cuando conoce una posible falta

1. Te enteras de que alguien de tu equipo pudo llevarse material. ¿Cuándo lo reportas? a) Cuando tengas pruebas suficientes. b) ✓ De inmediato, a más tardar al día siguiente. c) En la siguiente reunión con Recursos Humanos.
   - Explicación: un solo registro en la Plataforma avisa a Recursos Humanos y al Comité. El plazo para imponer una medida empieza a correr cuando tú conoces los hechos.
   - Fuente: COMP-IN 5.1 y 5.4.
2. Antes de reportar quieres aclarar qué pasó. ¿Qué haces? a) Interrogas a la persona señalada. b) Pides a tu equipo declaraciones por escrito. c) ✓ Reportas lo que sabes. No interrogas a nadie ni investigas por tu cuenta.
   - Explicación: investiga una persona capacitada y sin relación con los hechos.
   - Fuente: COMP-IN 6.2.
3. Tienes una grabación y unos documentos sobre los hechos. ¿Qué haces con ellos? a) ✓ Los conservas sin alterarlos y los entregas solo a Recursos Humanos. b) Se los envías también al Comité. c) Se los muestras a la persona para que reconozca los hechos.
   - Explicación: el Comité recibe las pruebas después, con el expediente.
   - Fuente: COMP-IN 5.1.
4. Para terminar pronto, ¿puedes pedirle a la persona que firme su renuncia o que reconozca los hechos? a) Sí, con un testigo. b) ✓ No. A nadie se le presiona para que renuncie, firme un documento o reconozca hechos. c) Sí, si la falta es grave.
   - Explicación: tampoco se le retiene ni se registran sus pertenencias por la fuerza. Lo que se firma bajo presión puede anularse en un juicio.
   - Fuente: COMP-IN 4.5.
5. El reporte es contra alguien de Recursos Humanos. ¿Dónde lo presentas? a) Con la jefatura de Recursos Humanos. b) Con la persona señalada, para que lo aclare. c) ✓ En {{CANAL_DENUNCIAS}}, ese mismo día. Con ese registro cumples.
   - Explicación: haces lo mismo si es contra alguien de la Dirección, del Comité o el enlace con el canal, y cuando otra persona te presenta una denuncia.
   - Fuente: COMP-IN 5.3.
6. Tu equipo te pregunta qué pasó con el caso. ¿Qué respondes? a) ✓ No lo comentas, ni siquiera después de concluido. b) Cuentas lo general, sin nombres. c) Dices quién lo reportó, para evitar rumores.
   - Explicación: solo conocen el caso quienes intervienen en él.
   - Fuente: COMP-IN 4.2.

**Observaciones.**
- **IN-1, pregunta 4.** Depende del apartado 2 de COMP-IN, que no está en su lista de repetición (5 a 8). No hace falta agregarlo: si cambia, Axia CYA avisa a Recursos Humanos que revise las preguntas (POLCAP 1.5).
- **VH-1 en la versión corta.** No se muestran las preguntas 4, 5 y 10. Quedan siete.
- **Guías.** VS-1, PF-3 y VH-2 siguen sin preguntas.

---

## III. CB2. Apartados que exigen repetir el curso o la guía

| Fila | Versión de la política | Apartados | Por qué |
|---|---|---|---|
| **VH-2** (guía para quien asigna o programa) | COMP-VH completa | **2, 4, 5, 10 o 12** | Quién puede conducir (2); uso permitido, resguardo en domicilio y vehículo propio (4 y 12); rutas realizables y no exigir respuesta (5.2); deberes de la jefatura (10.2). Los apartados 3, 6 y 7 son para quien conduce o para el responsable de vehículos |
| **VH-2** | COMP-VH corta | **2, 3 o 5** | Autorización (2), reglas al conducir y rutas (3) y deberes de la jefatura (5.2) |
| **VH-1** | COMP-VH completa | 2 a 7, sin cambio | CYA-15 |
| **VH-1** | COMP-VH corta | **2, 3 o 4** | En la corta, los apartados 5 a 7 son responsabilidades, datos y firma. Repetir el curso por ellos no enseña nada nuevo |
| **IN-2** (jefaturas ante una posible falta) | COMP-IN | **2, 4 o 5** | Qué ruta sigue cada caso (2), trato digno y reserva (4), y cuándo, a quién y cómo se reporta (5) |

**IN-2 sin el apartado 6.** La regla de no interrogar está en 6.2, pero el resto de ese apartado regula a quien investiga y sus conflictos de interés. Incluirlo haría repetir el curso a todas las jefaturas por cambios que no les tocan. Si cambia 6.2, Axia CYA avisa a Recursos Humanos que revise las preguntas.

**Los apartados se identifican por su clave, no por el número impreso.** COMP-VH y COMP-TF renumeran cuando se omiten apartados. Por ejemplo, sin horario flexible, el apartado 8 de COMP-TF se imprime como 4. Las listas COMPLIANCE_VH_APARTADOS_CAMBIADOS y COMPLIANCE_TF_APARTADOS_CAMBIADOS guardan la clave del modelo completo; en la versión corta de COMP-VH, la clave de esa versión. Pasar de la versión completa a la corta, o al revés, cuenta como cambio de todos los apartados.

---

## IV. CB3. Eventos

COMPLIANCE_EVENTO_FUNCION_INICIO y COMPLIANCE_EVENTO_FUNCION_FIN (persona, fecha y función) se publican también con estas cuatro funciones:

| Función | Inicio | Fin | Fila |
|---|---|---|---|
| **Padrón de investigación** | Alta de la persona en COMPLIANCE_IN_INVESTIGADORES, aunque todavía no tenga constancia | Baja de la lista, o cuando la persona pasa a integrar el Comité | IN-1 |
| **Recibe por puertas abiertas** | Con COMPLIANCE_PA_ACTIVA = Sí: al enviarse la política a firma de quienes reciben, y después cuando una persona entra en COMPLIANCE_PA_RECIBE | Cuando la persona sale de la lista, o si la Empresa desactiva la política | PA-1 |
| **Conduce** | Al marcar COMPLIANCE_VH_ROL = Conduce, también por una solicitud de vehículo propio | Fecha de fin del rol, o solicitud negada si no conduce otro vehículo | VH-1 y PF-1 |
| **Asigna o programa vehículos** | Al marcar COMPLIANCE_VH_ROL = Asigna o programa | Fecha de fin del rol | VH-2 |

**Reglas.**
1. **Un evento por función.** Quien conduce y además asigna genera dos. Quien recibe por más de una razón, por ejemplo como jefatura y como Recursos Humanos, genera uno, y su fin se publica cuando ya no queda ninguna.
2. **Nada de un caso.** Que una persona del padrón quede excluida para investigar un caso concreto (es testigo, jefatura o amiga de alguien) **no publica el fin**: revelaría que hay un caso y quién participa. Tampoco lo publica una constancia vencida. La designación en un expediente sigue sin publicarse, con el criterio de la decisión Y1.
3. **Sin constancia no se investiga ni se conduce.** El evento solo pide el curso. La lista de personas disponibles y COMPLIANCE_VH_HABILITADA siguen leyendo POLCAP_VIGENCIA_ESTADO.
4. **Puertas abiertas, antes de publicar.** La política se firma y se enseña a quienes reciben antes de publicarla al resto. Si el evento esperara a la publicación, el curso llegaría tarde. POLCAP 2.1 dice «al publicarse COMP-PA» y conviene precisarlo.
5. **Puestos con riesgo de fatiga.** COMPLIANCE_PF_PUESTOS no lleva evento por persona: el alta de un puesto entra como «cambio en el catálogo de Compliance» (POLCAP 1.3).

---

## V. CB4. Decisiones del usuario que informa Axia CYA

- **IN-1, cada año.** COMP-IN 6.2 solo pide que quien investiga haya recibido capacitación, sin periodicidad. «Cada dos años» era una propuesta de CYA-13. No cambia ningún texto. **Consecuencia:** la constancia dura la mitad de lo previsto; si vence y no se renueva, la persona sale de la lista y Recursos Humanos pide a la Unidad de Atención que investigue. Para que un vencimiento no detenga un caso, **la vigencia se revisa al designar**: si vence durante la investigación, la persona la termina.
- **TF-1 en fila propia y HJ-1 solo para trabajo híbrido.** Coincide con la separación de COMP-TF y COMP-HJ del 22/12/2026.

---

## VI. CB5. Preguntas del catálogo que se revisaron

| Pregunta | Resultado |
|---|---|
| **EM-1, pregunta 2** (Axia CYA agregó la prueba diaria de alcohol y pidió verla) | **Validada.** Coincide con COMP-EM 7.3 bis y con sus dos condiciones |
| **HJ-1, pregunta 6** | **Se ajusta.** El horario flexible salió de COMP-HJ. Queda: «Fuera del horario de una persona con días en casa: a) puedes escribirle si es urgente y esperar respuesta. b) ✓ respetas su desconexión: no está obligada a atender comunicaciones de trabajo. c) puede contestar si quiere, y lo anotas en su evaluación.» La condición de las preguntas 4 y 5 ya no hace falta, porque COMP-HJ solo se genera con DIAS_EN_CASA_EMPRESA = Sí. El título de POLCAP 4.5 debe decir «Trabajo híbrido para jefaturas» |
| **CI-1, pregunta 1** | **Se ajusta.** La respuesta b) cita el «Anexo C del Reglamento», y el usuario pidió no citar anexos ni artículos en lo que lee el personal. Queda: «solo con las medidas y los rangos de la escala del Reglamento» |

No se revisaron las demás preguntas del catálogo, porque el encargo no lo pide. Las de CI-1 se cotejaron después, en CB6.

---

## VI bis. CB6. Cotejo de las preguntas del curso del Comité (CI-1)

**Qué se hizo.** Las diez preguntas de `Corte - Comité de Integridad y Disciplina.md`, VII.4, se escribieron el 15/12/2026, antes de COMP-IN. Se compararon una por una con COMP-CI v1.4 y COMP-IN v1.3, definitivos, y con COMP-PR v1.5, 7.6 y 7.7. Ninguna respuesta marcada pasa a ser falsa. Cinco coinciden, una ya se había ajustado (CB5) y cuatro se corrigen.

| # | Tema | Resultado | Fuente |
|---|---|---|---|
| 1 | Medidas que puede imponer | Coincide, con el ajuste de CB5 («la escala del Reglamento») | COMP-IN 10.2 y Anexo 2 |
| 2 | La jefatura de la persona señalada integra el Comité | **Se corrige.** Decía «excusarse antes de la audiencia». Ahora se aparta antes de conocer el expediente: esperar a la audiencia le permitiría leer las pruebas | COMP-IN 6.3 b) y 6.4 |
| 3 | Piden que una integrante no participe | Coincide | COMP-IN 9.5 |
| 4 | Dos integrantes no se ponen de acuerdo | **Se completa.** Quien desempata revisa antes el acta y el expediente | COMP-IN 10.3 |
| 5 | Caso del protocolo | Coincide | COMP-IN 11.1 y 11.2; COMP-PR 7.7 |
| 6 | Revisión de una amonestación | Coincide | COMP-IN 12.3 |
| 7 | Denuncia anónima como única prueba | Coincide | COMP-IN 7.5 |
| 8 | Aclaraciones en un caso del canal | **Se corrige.** Solo se piden en los casos que no son del protocolo (especificación del Comité, 2.7). La pregunta no lo distinguía y podía enseñar a pedirlas en un caso de acoso | COMP-IN 9.8; COMP-CI 2.2 |
| 9 | Copias del expediente | Coincide | COMP-CI 6.2 |
| 10 | Posible rescisión | **Se completa.** La resolución señala además la medida que se aplica si la Empresa no rescinde. Si falta, el caso puede quedar sin medida al vencer la fecha límite | COMP-IN 10.6; COMP-CI 2.1 e) y 2.2 |

**Preguntas que cambian (texto listo para usar):**

2. La jefatura de la persona señalada integra el Comité. Debe: a) participar porque conoce mejor el caso; b) ✓ decirlo y apartarse antes de conocer el expediente; c) participar, pero sin votar.

4. Sesionan dos integrantes y no se ponen de acuerdo: a) decide quien tenga más antigüedad; b) se deja vencer el plazo; c) ✓ se llama ese mismo día a otro integrante, que revisa el acta y el expediente antes de votar; si no es posible a tiempo, se resuelve lo más favorable a la persona trabajadora.

8. Por el canal de denuncias llegó un caso de robo y el informe tiene un punto que no está claro. El Comité puede: a) preguntar a la persona señalada quién cree que denunció; b) consultar el expediente de la denuncia; c) ✓ pedir que se aclare el informe, por conducto de la persona de enlace y sin preguntar quién denunció.

10. Los hechos acreditados pueden ser causa de rescisión. El Comité: a) rescinde la relación; b) ✓ lo propone y señala qué medida se aplica si la Empresa no rescinde; la Empresa decide; c) no puede mencionarlo.

**No se agregan preguntas.** Lo demás que pide CYA-24 (sin posibilidad de defensa no hay medida; la designación para un caso no se comenta) va en el contenido del curso.

---

## VII. Qué cambia en los documentos de esta línea

1. **Ningún texto impreso cambia.**
2. **Especificaciones (Nota de Cerebro del 23/12/2026):** vehículos v1.2 (5.2, punto 4, y 9.3), puertas abiertas v1.0.2 (9.2) y trabajo flexible v1.2 (9.2).
3. **Especificación de COMP-IN v1.3.1, 9.3.** Nota agregada con autorización del Cerebro, después de cotejarla con COMP-IN v1.3 y su especificación. El texto de COMP-IN no cambia:
   > **Nota de Cerebro (23/12/2026, encargo de Axia CYA).** (a) Al dar de alta o de baja a una persona en COMPLIANCE_IN_INVESTIGADORES se publica COMPLIANCE_EVENTO_FUNCION_INICIO o _FIN con la función «padrón de investigación». La exclusión en un caso concreto (5.3), una constancia vencida y la designación nunca se publican. (b) El curso IN-1 vence a los 12 meses (decisión del usuario, 23/12/2026). (c) La vigencia se revisa al designar; si vence durante la investigación, la persona la termina. (d) El curso para jefaturas (IN-2) se repite si cambian los apartados 2, 4 o 5.
4. **Encargos:** CYA-25 y CYA-27 a Axia CYA, y PL-41 a Axia Plataforma.
5. **Especificación del Comité v1.4.1, 9.3 (corte 2):** remite a CB6 para las preguntas vigentes. COMP-CI y COMP-IN no cambian.

---

## VIII. Impacto en el sistema

| Variable o evento | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| COMPLIANCE_EVENTO_FUNCION_INICIO y _FIN (existen; **se amplían**) | Evento, por persona | Persona, fecha y función | Cuatro valores nuevos de función: padrón de investigación · recibe por puertas abiertas · conduce · asigna o programa vehículos. Nunca por una exclusión, un vencimiento o una designación en un caso | Necesidades de IN-1, PA-1, VH-1, PF-1 y VH-2 en Axia CYA |
| COMPLIANCE_VH_APARTADOS_CAMBIADOS y COMPLIANCE_TF_APARTADOS_CAMBIADOS (existen; **se precisan**) | Evento, por versión | Lista de claves de apartado | Clave del modelo, no número impreso; en COMP-VH, además, la versión (completa o corta) | Repetición de VH-1, VH-2, TF-1 y HJ-2F |

No se crean variables. Las preguntas leen variables que ya existen: COMPLIANCE_PF_HORAS_CONTINUAS, COMPLIANCE_PF_MINUTOS_CONDUCCION, COMPLIANCE_PF_AUTOTRANSPORTE, COMPLIANCE_VH_ALCANCE, COMPLIANCE_VH_PROPIO, COMPLIANCE_PA_DIAS_CITA, COMPLIANCE_PA_DIAS_RESPUESTA, COMPLIANCE_HIB_FLEX, COMPLIANCE_HIB_PERIODO_PRUEBA y CANAL_DENUNCIAS.

---

## IX. Pendientes

1. Aprobación del usuario de las cuatro preguntas de CB6.
2. Respuesta de Axia CYA (CYA-25 y CYA-27) y de Axia Plataforma (PL-41).
