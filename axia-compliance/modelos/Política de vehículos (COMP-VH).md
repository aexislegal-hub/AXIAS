# Política de vehículos (COMP-VH)

Hilo 11 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.2 (26/12/2026) · Estado: v1.0 y v1.1, **aprobadas por el usuario el 22/12/2026**; v1.2, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 212).

**Origen:** corte 6, versión final, del hilo 11, sección VII.1 (`axia-compliance/cortes/Corte - Política de vehículos.md`, PR 129). El análisis, los escenarios, el impacto en el sistema y las decisiones VH1 a VH4 siguen en el corte.

**Cambios de la v1.2 (26/12/2026, Nota de Cerebro; revisión final):** 2.1 y 2.2, mayoría de edad, negativa a firmar, vehículo rentado y licencia sin vencimiento; 3.1, devolución cuando nadie puede recibir; 3.6 y 3.7, nuevos: firma de los formatos y vehículo rentado para un viaje; 5.4, multas por medios oficiales y entrega bajo amenaza; 6.5, combustible sin efectivo; 7.1, retirarse si hay peligro y derecho a guardar silencio; 7.2, ausencia por detención; 7.4, quién registra y aviso a Recursos Humanos el mismo día; 7.5, robo sin violencia; 8.3, multas por la licencia y recargos; 10.1, nadie se entrega ni se autoriza a sí mismo; 11.2 a 11.4, juicios, requerimientos y valor de los datos; 12.1, seguro que cubra el uso para el trabajo; 13.2, qué se entrega a terceros; 14.1 y 14.2, negativa a firmar y qué cambios piden firma; Anexo 1 (DR-1). Los mismos cambios, en lo que toca, en la versión corta. Ningún numeral se renumera. Piden firma nueva. Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de vehículos.md`.

**Cambios de la v1.1 (22/12/2026, decisiones EV1 y EV2 de la especificación, PR 143):**
- 11.1: los vehículos «pueden llevar» equipo de localización, y el formato o el checklist indica cuál lo lleva.
- 9.2: el costo se cubre «conforme a lo que haya autorizado por escrito».
- Versión corta, solo para vehículo propio, al final de este archivo. Se genera cuando la Empresa no tiene vehículos y autoriza el uso del propio.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Si se omiten los apartados 11 o 12, el sistema renumera los siguientes y ajusta el 14.2 y los numerales del Anexo 1. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 22/12/2026, PL-20) y pueden cambiar al registrarse.

**Acuse:** firma solo de quienes conducen y de las jefaturas que asignan vehículos o programan viajes, versión por versión, salvo los cambios que solo piden aviso (14.2; versión corta, 7.1). Es obligatoria desde la firma. Quien se niega: constancia ante dos testigos. En la versión corta firman quienes usan su propio vehículo para el trabajo y las jefaturas que programan sus viajes. **Folio:** sin folio; se controla por versión y acuse. **Formatos:** COMP-VR (entrega y devolución de vehículo asignado), COMP-VL (checklist de entrega y revisión) y COMP-VG (guía en caso de accidente o robo). Las fallas, las multas y los accidentes son registros de la Plataforma. **Capacitación:** CYA-9 y CYA-15. **Especificación:** `especificaciones/Política de vehículos - Especificación para programación.md`.

---

## Versión completa

[Condición de generación, no se imprime: VEHICULOS_ASIGNADOS = Sí. Con VEHICULOS_ASIGNADOS = No y COMPLIANCE_VH_PROPIO = Con autorización se genera la versión corta.]

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de vehículos
- Clave: COMP-VH
- Versión: {{COMPLIANCE_VH_VERSION}} · Vigente desde: {{COMPLIANCE_VH_FECHA}}
- Aplica a: Quienes conducen un vehículo de la Empresa[SI COMPLIANCE_VH_PROPIO = Con autorización] o usan el propio para el trabajo[FIN SI] y las jefaturas que asignan vehículos o programan viajes]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece quién puede conducir los vehículos de la Empresa, cómo se usan y qué se hace ante una falla, una multa, un accidente o un robo. Desarrolla el Reglamento Interior de Trabajo y no lo modifica.

1.2. Aplica a las personas trabajadoras que conduzcan un vehículo de la Empresa, porque lo tengan asignado, se les entregue para un trabajo o se rente para un viaje, y a las jefaturas que asignen vehículos o programen viajes.[SI COMPLIANCE_VH_PROPIO = Con autorización] También aplica, en lo que indica su apartado, a quienes usen su propio vehículo para el trabajo.[FIN SI]

1.3. Para esta política:

- **Vehículo de la Empresa** es el automóvil, camioneta, motocicleta, camión u otro vehículo de motor que circula por la vía pública y que la Empresa proporciona para el trabajo, sea de su propiedad, arrendado o esté bajo su control. No incluye montacargas ni maquinaria.
- **Responsable de vehículos** es quien ocupa el puesto de {{COMPLIANCE_VH_RESPONSABLE}}. Administra los vehículos, sus documentos, seguros y mantenimiento, y lleva los registros de esta política.

#### 2. Quién puede conducir

2.1. Solo conduce un vehículo de la Empresa la persona trabajadora mayor de edad que:

a) tenga licencia vigente, del tipo que exija el vehículo[SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí], incluida la licencia federal cuando el servicio la requiera[FIN SI];

b) haya firmado esta política, o conste ante dos testigos su negativa a firmarla, y haya recibido la capacitación que establece; y

c) tenga el vehículo asignado, lo haya recibido con el checklist de entrega o, si es rentado para un viaje, figure como conductor en el contrato de renta.

2.2. El responsable de vehículos revisa la licencia antes de la primera entrega y registra su tipo, su número y, si la tiene, su fecha de vencimiento. La Plataforma avisa a la persona y al responsable 60 y 30 días antes de que venza.

2.3. La persona avisa el mismo día si su licencia vence, se extravía, o si la autoridad la suspende o cancela. Desde ese momento no conduce. Avisar no es una falta; conducir sin licencia vigente sí lo es.

2.4. Mientras regulariza su licencia, la Empresa le propone otras tareas si las hay. Si no es posible, se aplica lo que la Ley Federal del Trabajo prevé para la falta de los documentos necesarios para prestar el servicio.

2.5. Nadie conduce con alcohol en el organismo, en ninguna cantidad, ni bajo los efectos de drogas. Quien tome un medicamento que afecte su capacidad para conducir sigue la política de exámenes médicos, y quien advierta fatiga, la política de prevención de la fatiga. En todos estos casos la persona avisa que no puede conducir, sin explicar causas de salud a su jefatura.

2.6. La Empresa puede cambiar o retirar la asignación de un vehículo por necesidades del trabajo o por seguridad. No es una medida disciplinaria. Cuando el retiro se deba a hechos que se investigan, se sigue lo que el Reglamento Interior de Trabajo establece para las medidas provisionales.

#### 3. Entrega y devolución

3.1. **Vehículo sin asignación fija.** Se entrega al iniciar los trabajos. Cada vez se llena el checklist de entrega de vehículo, en el que se verifica que cuente con lo indispensable, como seguro vigente, combustible, llanta de refacción y documentos, y se anotan el kilometraje y su estado actual, con fotografías. El checklist se completa cuando la persona devuelve el vehículo. Si nadie puede recibirlo, la persona deja fotografías de su estado en la Plataforma y el responsable de vehículos lo revisa al inicio del día hábil siguiente, antes de que lo use alguien más.

3.2. **Vehículo asignado a una persona.** Se entrega una sola vez, con el formato de entrega y devolución de vehículo asignado, y se incluye en el inventario de herramientas de trabajo de la persona. Mientras lo tenga asignado, es responsable de su cuidado y custodia. La Empresa puede hacer revisiones periódicas con el mismo checklist.

3.3. En ambos casos, quien recibe el vehículo lo revisa y notifica en ese momento cualquier falla, desperfecto o faltante que no esté anotado. Los que aparezcan después los notifica el mismo día. Quien no los notifique es responsable de ellos, salvo que demuestre que ya existían o que se deben a alguna de las causas del numeral 9.1.

3.4. La persona devuelve el vehículo, con sus llaves, documentos y accesorios, cuando la Empresa lo solicite, cuando deje de necesitarlo para sus funciones y, a más tardar, el último día que labore. Durante vacaciones, licencias o incapacidades la Empresa puede pedir su devolución o recogerlo. A quien esté incapacitado no se le pide que lo conduzca para devolverlo.

3.5. El vehículo se entrega sin basura ni objetos personales y, si no tiene asignación fija, con el nivel de combustible que indique el responsable de vehículos. La limpieza y la carga de combustible se hacen dentro de la jornada y a cargo de la Empresa.

3.6. **Firma de los formatos.** Si el estado anotado no corresponde al que ve quien recibe el vehículo, esa persona escribe sus observaciones y firma. Sin su firma, el vehículo no se le entrega. Si al devolverlo no está presente o no quiere firmar, el estado del vehículo se hace constar ante dos testigos y con fotografías.

3.7. **Vehículo rentado para un viaje.** En lugar del checklist, la persona revisa el vehículo al recibirlo, pide a la arrendadora que anote los daños que encuentre, conserva el contrato y toma fotografías al recibirlo y al devolverlo. El contrato y las fotografías se cargan en la Plataforma.

#### 4. Uso permitido

4.1. Los vehículos de la Empresa se usan solo para el trabajo. No se usan para asuntos personales, para trabajar para otras personas ni para prestar servicios de transporte o reparto ajenos a la Empresa.

4.2. Al terminar la jornada, el vehículo se guarda en el lugar que indique la Empresa. Solo puede guardarse en el domicilio de la persona si así consta en el formato de entrega y devolución. En ese caso, el trayecto directo entre el domicilio y el lugar de trabajo está permitido y no se considera uso personal. El vehículo se guarda en un lugar seguro y no se usa en días de descanso, permisos ni vacaciones.

4.3. La persona no presta el vehículo ni permite que lo conduzca alguien que no cumpla el apartado 2.

4.4. Solo viajan en el vehículo quienes lo necesiten por motivos de trabajo, cada quien en un asiento con cinturón de seguridad. No se transporta carga ajena a la Empresa, ni más carga o personas de las que el vehículo admite.

4.5. Ante una emergencia que ponga en peligro la vida o la salud de alguien, el vehículo puede usarse para prestar ayuda. La persona lo avisa a su jefatura en cuanto pueda.

[SI COMPLIANCE_VH_PROPIO = No se permite]
4.6. Las actividades de trabajo que requieran un vehículo se realizan con los de la Empresa o con el transporte que ella autorice. Nadie usa su propio vehículo para esas actividades ni puede pedírsele que lo haga. El trayecto habitual entre el domicilio y el trabajo no es una de esas actividades.
[FIN SI]

#### 5. Reglas al conducir

5.1. Quien conduce respeta las disposiciones de tránsito del lugar donde circula, incluidos los límites de velocidad, y además:

a) usa el cinturón de seguridad y verifica que lo usen todas las personas a bordo; en motocicleta, quien conduce y quien acompaña usan casco certificado;

b) no lee, escribe ni envía mensajes. Solo habla por teléfono con manos libres y por el tiempo indispensable;

c) programa el navegador antes de avanzar y lleva el dispositivo en un sujetador que no le quite visibilidad;

d) se estaciona en lugares permitidos y no deja a la vista equipo, documentos ni mercancía; y

e) se detiene en un lugar seguro cuando el vehículo, el clima o el camino no permitan continuar con seguridad.

5.2. Las jefaturas programan las rutas con tiempo suficiente para cumplir los límites de velocidad y las pausas. No exigen que se contesten llamadas o mensajes mientras se conduce, ni sancionan un retraso causado por conducir conforme a esta política.

5.3. Las horas de conducción, las pausas y los descansos se rigen por la política de prevención de la fatiga.

5.4. No se ofrece ni se entrega dinero ni otro beneficio a agentes de tránsito u otras autoridades. Las multas se pagan solo por los medios oficiales. Si alguien pide dinero, la persona lo reporta conforme a la política de integridad y anticorrupción. Si entrega algo para protegerse de una amenaza a su integridad, su salud o su libertad, no es una falta; lo reporta en cuanto esté a salvo.

[SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí]
5.5. En los servicios sujetos a la norma oficial mexicana sobre tiempos de conducción y pausas, quien conduce lleva consigo su bitácora de horas de servicio, la llena durante el viaje con los tiempos reales y la muestra a la autoridad que la pida. La bitácora es personal. El responsable de vehículos entrega el formato impreso o electrónico, revisa las bitácoras y las conserva al menos el plazo que fija la norma. Nadie pide, llena ni acepta una bitácora con tiempos falsos.
[FIN SI]

#### 6. Revisión, fallas y mantenimiento

6.1. Antes del primer viaje del día, quien conduce revisa llantas, frenos, luces, espejos, cinturones, fugas visibles y que lleve los documentos del vehículo. En los vehículos asignados solo registra la revisión cuando encuentra una falla; en los demás, la revisión es la del checklist de entrega.

6.2. Si la falla compromete la seguridad, el vehículo no se usa hasta que el responsable de vehículos confirme su reparación. Negarse a conducir por esa causa no es una falta.

6.3. La Empresa paga y mantiene al día el mantenimiento, las placas, la tarjeta de circulación, las verificaciones, los impuestos y el seguro de cada vehículo, que cubre al menos los daños a terceros. Un vehículo sin seguro vigente no circula.

6.4. La persona presenta el vehículo en las fechas de mantenimiento y no lo repara ni lo modifica sin autorización. Nadie quita, cambia ni intercambia piezas o placas entre vehículos. Puede cambiar una llanta u otra pieza sencilla si sabe hacerlo y el lugar es seguro.

6.5. El combustible y las casetas se pagan con el medio que asigne la Empresa, que solo se usa para ese vehículo y con comprobante. El combustible no se paga en efectivo. Si la persona cubre un gasto autorizado, la Empresa se lo reembolsa contra el comprobante.

#### 7. Accidentes y robo

7.1. En un accidente, la vida y la salud de las personas van primero. Quien conduce:

a) se detiene, no abandona el lugar, enciende las luces de emergencia y señala el sitio si es seguro hacerlo. Si quedarse pone en peligro su vida, se retira a un lugar seguro, llama al 911 e informa dónde está;

b) llama al 911 si hay personas lesionadas o peligro, y no las mueve salvo que corran un riesgo mayor;

c) llama a la aseguradora y a su jefatura en cuanto sea posible, con los datos de la guía que lleva el vehículo;

d) toma fotografías y anota los datos de los demás vehículos, de sus conductores y de los testigos; y

e) no ofrece ni entrega dinero, no acepta responsabilidad en nombre de la Empresa y no firma convenios sin la indicación de la aseguradora o de la Empresa. Ante la autoridad se identifica y no miente. Tiene derecho a guardar silencio y a contar con un abogado antes de declarar.

7.2. El responsable de vehículos acompaña el trámite con la aseguradora. Si la persona es detenida, avisa de inmediato a la aseguradora para que preste la asistencia legal que incluya la póliza, entrega los documentos necesarios y avisa al contacto de emergencia de la persona. La ausencia por una detención se atiende conforme a lo que la Ley Federal del Trabajo prevé para ese caso; no se registra de entrada como falta injustificada.

7.3. Las lesiones se atienden como riesgo de trabajo cuando proceda, conforme al Reglamento Interior de Trabajo. Las pruebas de alcohol o drogas después de un accidente solo se aplican en los casos y con las garantías de la política de exámenes médicos.

7.4. La persona o su jefatura registra el accidente en la Plataforma a más tardar el día hábil siguiente. Si una persona trabajadora resulta lesionada, la jefatura lo informa a Recursos Humanos el mismo día, por el medio más rápido. La Empresa revisa sus causas, incluidos el estado del vehículo, los tiempos de la ruta y los descansos, y corrige lo que dependa de ella.

7.5. En un robo, la persona no se resiste. En cuanto esté en un lugar seguro llama al 911, a la aseguradora y a su jefatura. La Empresa la acompaña a presentar la denuncia. Entregar el vehículo bajo amenaza no es una falta. Si el vehículo no está donde lo dejó, hace los mismos avisos en cuanto lo note.

#### 8. Multas de tránsito

8.1. Quien reciba una multa la entrega o la comunica al responsable de vehículos a más tardar el día hábil siguiente. Si la multa llega a la Empresa, el responsable la comunica a quien conducía dentro de los cinco días hábiles siguientes, para que exponga su versión y, si lo decide, la impugne en plazo.

8.2. Paga la Empresa las multas por el estado, los documentos, las placas o la verificación del vehículo, por la carga, por una ruta o instrucción de la Empresa, y aquellas en las que no se pueda determinar quién conducía.

8.3. Las multas por la forma de conducir, como exceder la velocidad, usar el teléfono o estacionarse en un lugar prohibido, y las que se deban a no llevar su licencia, las paga quien conducía, directamente a la autoridad y dentro del plazo que esta fije. Cuando la Empresa la pague para evitar recargos, la persona le reintegra el importe, sin los recargos que se deban a una demora de la Empresa.

8.4. Quien considere que una de esas multas no procede puede impugnarla y cubre los gastos de la impugnación. Pagar provisionalmente la multa no impide ejercer los medios de defensa que prevea la ley aplicable. La Empresa le facilita los documentos del vehículo que necesite. Si la multa se anula, lo que devuelva la autoridad corresponde a quien la pagó.

8.5. Con independencia de quién pague, conducir sin respetar las disposiciones de tránsito puede atenderse conforme al Reglamento Interior de Trabajo, después de escuchar a la persona.

#### 9. Daños al vehículo

9.1. La persona no responde del desgaste normal, de las fallas mecánicas, del caso fortuito o la fuerza mayor, del robo con violencia ni del daño que cause otra persona.

9.2. Si el daño o la pérdida pudo deberse a su negligencia, se investiga conforme al Reglamento Interior de Trabajo y se le escucha. Cuando su responsabilidad quede establecida, porque la reconozca por escrito o porque se determine en ese procedimiento, cubre el costo conforme a lo que haya autorizado por escrito y a la Ley Federal del Trabajo.

9.3. El importe a su cargo es el que la Empresa pagó en realidad por la reparación, la reposición o el deducible, sin incluir lo que cubra la aseguradora.

#### 10. Responsabilidades de la Empresa y las jefaturas

10.1. **Responsable de vehículos:** entregar, recibir y revisar los vehículos con los formatos de esta política; mantener vigentes documentos, seguros y mantenimiento; revisar las licencias; atender el mismo día las fallas que comprometan la seguridad, y poner en cada vehículo la guía en caso de accidente o robo. No se entrega vehículos ni se autoriza a sí mismo: cuando conduzca, lo hace su jefatura o la persona que esta designe.

10.2. **Jefaturas:** asignar vehículos solo a quien cumpla el apartado 2; programar rutas realizables y retirar de la conducción a quien avise que no puede conducir.

10.3. **Recursos Humanos:** llevar los procedimientos por daños, multas o incumplimientos.

[SI COMPLIANCE_VH_GPS = Sí]
#### 11. Localización de los vehículos

11.1. Los vehículos de la Empresa pueden llevar un equipo de localización que registra su ubicación, recorrido, velocidad y encendido. El formato o el checklist de entrega indica si el vehículo lo lleva. No graba voz ni imagen. La Empresa no usa el teléfono de la persona para este fin.

11.2. Los datos se usan solo para: a) proteger a las personas y al vehículo, y recuperarlo en caso de robo; b) organizar rutas y servicios; c) programar el mantenimiento; d) aclarar un accidente, una multa o un reporte concreto de uso indebido; y e) atender un requerimiento de autoridad o defender un derecho en un procedimiento o juicio.

11.3. Durante la jornada los consultan solo quienes ocupan los puestos de {{COMPLIANCE_VH_GPS_CONSULTA}}. Fuera de la jornada, incluido el tiempo en que el vehículo esté guardado en un domicilio, solo se consultan por robo, emergencia, accidente, falta de devolución, un reporte concreto de uso indebido o los fines del inciso e) del 11.2, y se registra quién consultó y por qué.

11.4. Los datos no sustituyen el registro de jornada. Si se usan en un procedimiento, se valoran junto con las demás pruebas y la persona los conoce antes de ser escuchada.

11.5. Nadie desconecta, cubre ni altera el equipo de localización.

11.6. Los datos se conservan {{COMPLIANCE_VH_GPS_DIAS}} días y después se eliminan, salvo los que se necesiten para un accidente, una reclamación, un procedimiento o un requerimiento de autoridad, que se conservan hasta que concluya. Su tratamiento se explica en el aviso de privacidad para personas trabajadoras.
[FIN SI]

[SI COMPLIANCE_VH_PROPIO = Con autorización]
#### 12. Uso del vehículo propio para el trabajo

12.1. Nadie está obligado a usar su propio vehículo para el trabajo, salvo que lo haya acordado así en su contrato. Quien quiera hacerlo firma esta política y necesita la autorización previa del responsable de vehículos, que revisa la licencia, la tarjeta de circulación y un seguro vigente que cubra daños a terceros y no excluya el uso para el trabajo. La autorización termina cuando venza cualquiera de esos documentos y se recupera cuando el responsable de vehículos revise el documento renovado.

12.2. La Empresa cubre los gastos del uso autorizado conforme a sus reglas de gastos de viaje.

12.3. A ese uso le aplican, en lo que corresponda, los apartados 2 y 5 y los pasos en caso de accidente o robo. La Empresa no instala equipos de localización en el vehículo ni consulta su ubicación.

12.4. El trayecto habitual entre el domicilio y el trabajo no requiere autorización y no se rige por esta política.
[FIN SI]

#### 13. Cumplimiento y datos

13.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo. También incumple quien ordene o permita conducir a una persona sin licencia vigente, bajo los efectos del alcohol o de drogas o que haya avisado fatiga, o usar un vehículo con una falla que comprometa la seguridad.[SI CANAL_DENUNCIAS ≠ vacío] Estos hechos pueden denunciarse por {{CANAL_DENUNCIAS}}.[FIN SI]

13.2. Los registros de licencias, entregas, revisiones, multas y accidentes los consultan la persona, su jefatura, el responsable de vehículos y Recursos Humanos, en lo que necesiten para sus funciones. A la aseguradora, a la autoridad y a quien defienda a la Empresa se les entrega solo lo necesario. Se conservan {{COMPLIANCE_VH_MESES_REGISTRO}} meses; los relacionados con una reclamación o un procedimiento, hasta que concluya.

#### 14. Capacitación, firma y revisión

14.1. Antes de conducir por primera vez un vehículo de la Empresa[SI COMPLIANCE_VH_PROPIO = Con autorización], o el propio para el trabajo[FIN SI], y cuando la política cambie de forma relevante, la persona recibe información sobre los riesgos de la conducción y capacitación en manejo seguro y en qué hacer en un accidente.

14.2. Esta política se publica en la Plataforma y la firman quienes conduzcan y las jefaturas que asignen vehículos o programen viajes. Es obligatoria desde su firma. Si alguien se niega a firmar, la entrega se hace constar ante dos testigos y la política obliga desde ese día. Los cambios en los apartados 2 a 10[SI COMPLIANCE_VH_PROPIO = Con autorización] y 12[FIN SI], y los que agreguen una obligación, requieren una firma nueva; los demás se comunican con aviso.

14.3. La Empresa la revisa cuando cambien la Ley, el Reglamento Interior de Trabajo o el tipo de vehículos que usa, y después de un accidente grave.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}, {{REP_CARACTER}}
{{FIRMA_SELLO_EMPRESA}}

#### Anexo 1. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica esta política.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y normas** | |
| Constitución Política de los Estados Unidos Mexicanos (DOF 05/02/1917) | Derechos ante la autoridad (7.1) |
| Ley Federal del Trabajo (DOF 01/04/1970) | Edad mínima (2.1), falta de documentos (2.4), detención (7.2), riesgos de trabajo (7.3) y daños (9) |
| Ley General de Movilidad y Seguridad Vial (DOF 17/05/2022) | Licencia, alcohol, velocidad, cinturón, casco, teléfono y seguro (2.1, 2.5, 5.1, 6.3) |
| Reglamento Federal de Seguridad y Salud en el Trabajo (DOF 13/11/2014) | Información sobre los riesgos y capacitación de quienes conducen (14.1) |
| Ley del Impuesto sobre la Renta (DOF 11/12/2013) | Pago del combustible (6.5) |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Datos de los registros ([SI COMPLIANCE_VH_GPS = Sí]11, [FIN SI]13.2) |
| [SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí]Ley de Caminos, Puentes y Autotransporte Federal (DOF 22/12/1993) | Licencia federal (2.1)[FIN SI] |
| [SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí]NOM-087-SCT-2-2017, tiempos de conducción y pausas en el autotransporte federal (DOF 28/06/2018) | Bitácora de horas de servicio (5.5)[FIN SI] |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Uso de vehículos, conductas y procedimiento disciplinario (1.1, 2.6, 7.3, 8.5, 9.2, 13.1) |
| Política de exámenes médicos y de prevención del consumo de alcohol y drogas | Medicamentos y pruebas (2.5, 7.3) |
| Política de prevención de la fatiga | Fatiga, pausas y descansos (2.5, 5.3) |
| Política de integridad y anticorrupción | Trato con autoridades (5.4) |
| [SI COMPLIANCE_VT_ACTIVA = Sí]Política de viáticos y traslados | Viajes y gastos (3.7[SI COMPLIANCE_VH_PROPIO = Con autorización], 12.2[FIN SI])[FIN SI] |
| [SI CANAL_DENUNCIAS ≠ vacío]Procedimiento del canal de denuncias | Denuncias (13.1)[FIN SI] |
| [SI COMPLIANCE_VH_GPS = Sí]Aviso de privacidad para personas trabajadoras | Datos de localización (11.6)[FIN SI] |
| Entrega y devolución de vehículo asignado, checklist de entrega y revisión, y guía en caso de accidente o robo | Formatos de esta política (3, 4.2, 7.1, 10.1) |

---

[Notas de diseño, no se imprimen:
- Correspondencia con el RIT: 1.1, arts. 4 y 50; 2.4, evento D4 de permisos y licencias; 2.6, art. 82; 3.2, art. 44 e inventario de la carta responsiva; 3.3, art. 45 y conducta 19; 3.6, art. 44; 4.1, art. 50 y conducta 35; 6.2, arts. 48 y 56, último párrafo; 7.3, arts. 60.1 (c) y 62; 9, arts. 27 y 46 y FD-5; 13.1, conductas 14, 19, 20, 21, 26, 31, 35, 46, 47, 49, 50 y 59, según el caso.
- VH1: 4.2. VH2: 11. VH3: 8.3. VH4: 4.6 y 12.
- 2.5: cero alcohol es obligación legal en carga y pasajeros (Ley General de Movilidad y Seguridad Vial, art. 49, fr. XII, b) y regla de la Empresa en los demás vehículos. Un resultado bajo sin embriaguez no es la conducta 50; se valora como 21 o 47.
- 4.2: el texto no dice si el trayecto es tiempo de trabajo. Rige el Reglamento (la jornada empieza con el registro de entrada). Si la persona sale de su casa directamente a visitar a un cliente, registra la entrada en ese lugar.
- 7.2: la Empresa no promete fianzas ni defensa penal propia; solo lo que cubra la póliza.
- **Control interno de RH, 8.3 (no se menciona en ningún documento impreso, por instrucción del usuario):** el reintegro de una multa se formaliza en un acuerdo. Ningún importe de una multa se descuenta en nómina sin un acuerdo firmado con monto y número de pagos (RIT, art. 27; LFT, art. 110, fr. I). Si la persona no paga ni acuerda, RH valora la conducta y la recuperación con asesoría.
- 8.4: antes de aconsejar el pago provisional, RH confirma en la ley de la entidad que no se toma como aceptación de la multa. Las multas de 8.2 las impugna y paga la Empresa.
- 9.2: para el vehículo asignado, la autorización previa es la cláusula décima segunda de la carta responsiva; sin ella o sin valor de reposición en el inventario no hay descuento. El vehículo sin asignación fija no está en el inventario: solo hay descuento con reconocimiento en el FD-5 y acuerdo firmado, hasta lo que la Empresa pagó (RIT v2.5, 4.5; especificación, 15.3). El texto impreso no menciona ese acuerdo.
- (v1.2) 2.1: la LFT, art. 176, fr. VI, prohíbe a menores de 18 años el manejo de vehículos motorizados. La constancia de negativa vale como acuse (especificación, 5.1); sin ella, bastaría no firmar para dejar de conducir o alegar que la política no obliga. La firma del formato de entrega sí es indispensable (3.6): es la prueba del estado del vehículo.
- (v1.2) 2.2: hay entidades que han expedido licencias sin vencimiento. La Empresa revisa que siga vigente al menos una vez al año (especificación, 2.3).
- (v1.2) 3.7: COMP-VT 4.2 remite aquí el uso de vehículos rentados para un viaje, que no pueden cumplir el 3.1. La renta de larga duración es un vehículo de la Empresa como los demás (1.3).
- (v1.2) 5.4: misma regla que COMP-AN 4.2 y 4.3. 6.5: misma regla que COMP-VT 6.3 (LISR, art. 27, fr. III: el combustible pagado en efectivo no es deducible, cualquiera que sea su importe).
- (v1.2) 7.1, e): el texto anterior obligaba a «decir la verdad» ante la autoridad, contra el derecho a guardar silencio (Constitución, art. 20, B, fr. II). Informar los hechos a la Empresa sigue siendo obligatorio (7.4). 7.1, a): retirarse por peligro no es abandono si se avisa y se informa el lugar; el auxilio se presta llamando al 911 (CPF, art. 341).
- (v1.2) 7.2: LFT, arts. 42, frs. III y IV, y 43, fr. II. 7.4: el aviso a la autoridad laboral vence a las 72 horas (LFT, art. 504, fr. V); por eso RH lo sabe el mismo día, como pide el RIT, art. 62.
- (v1.2) 8.3: la multa por no llevar la licencia es de la persona, porque el documento es suyo. Si la licencia le fue pedida o retenida por la Empresa, decide RH.
- (v1.2) 11.4: decir que los datos «no acreditan por sí solos una falta» era un límite que la ley no pide y que se podía oponer a la Empresa en juicio. Queda la garantía de fondo: la persona los conoce antes de ser escuchada.
- (v1.2) 14.2: misma regla que COMP-EM 14.2 y COMP-TI 15.2, y que la carátula, 3.13 y 4.5. Activar los apartados 11 o 12 agrega obligaciones: pide firma. Cambiar los puestos que consultan la localización o los plazos de conservación solo pide aviso. Con el 11 omitido, el 12 se imprime como 11.
- (v1.2) Anexo 1: DR-1; sin diagrama, porque COMP-VG cumple esa función. El Reglamento se cita sin artículos.
- 11.1: el dato de cada vehículo es COMPLIANCE_VH_GPS_VEHICULO; activa el párrafo de localización de COMP-VR y COMP-VL.
- 8.3: si un cliente cambia o quita este numeral, COMP-VR y COMP-VL dejan de imprimir la frase sobre multas (especificación, 17.4).
- 12.1: si el contrato pide vehículo propio, revisar antes el art. 132, fr. III, de la LFT.
- Antes de la firma no procede la conducta 21 por esta política (transitorio quinto). La conducta 35 sí, porque está en el catálogo.]

---

## Versión corta: solo vehículo propio

[Condición de generación, no se imprime: VEHICULOS_ASIGNADOS = No y COMPLIANCE_VH_PROPIO = Con autorización. No genera COMP-VR, COMP-VL ni COMP-VG.]

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de vehículos
- Clave: COMP-VH
- Versión: {{COMPLIANCE_VH_VERSION}} · Vigente desde: {{COMPLIANCE_VH_FECHA}}
- Aplica a: Quienes usan su propio vehículo para el trabajo y las jefaturas que programan sus viajes]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cuándo se puede usar el vehículo propio para el trabajo, cómo se conduce y qué se hace ante un accidente o un robo. Desarrolla el Reglamento Interior de Trabajo y no lo modifica.

1.2. Aplica a las personas trabajadoras que usen su propio vehículo para el trabajo y a las jefaturas que programen sus viajes. El trayecto habitual entre el domicilio y el trabajo no requiere autorización y no se rige por esta política.

1.3. El responsable de vehículos es quien ocupa el puesto de {{COMPLIANCE_VH_RESPONSABLE}}. Revisa los documentos, autoriza el uso del vehículo propio y lleva los registros de esta política.

#### 2. Autorización

2.1. Nadie está obligado a usar su propio vehículo para el trabajo, salvo que lo haya acordado así en su contrato. Quien quiera hacerlo debe ser mayor de edad y necesita la autorización previa del responsable de vehículos, que revisa la licencia, la tarjeta de circulación y un seguro vigente que cubra daños a terceros y no excluya el uso para el trabajo. La licencia debe ser del tipo que exija el vehículo.

2.2. Antes de usarlo por primera vez para el trabajo, la persona firma esta política y recibe información sobre los riesgos de la conducción y capacitación en manejo seguro y en qué hacer en un accidente.

2.3. La autorización termina cuando venza cualquiera de esos documentos y se recupera cuando el responsable de vehículos revise el documento renovado. La Plataforma avisa a la persona antes de cada vencimiento.

2.4. La persona avisa el mismo día si su licencia vence, se extravía, o si la autoridad la suspende o cancela. Desde ese momento no conduce para el trabajo. Avisar no es una falta; conducir sin licencia vigente sí lo es.

2.5. Nadie conduce con alcohol en el organismo, en ninguna cantidad, ni bajo los efectos de drogas. Quien tome un medicamento que afecte su capacidad para conducir sigue la política de exámenes médicos, y quien advierta fatiga, la política de prevención de la fatiga. En todos estos casos la persona avisa que no puede conducir, sin explicar causas de salud a su jefatura.

2.6. La Empresa cubre los gastos del uso autorizado conforme a sus reglas de gastos de viaje.

2.7. La Empresa no instala equipos de localización en el vehículo ni consulta su ubicación.

#### 3. Reglas al conducir

3.1. Quien conduce respeta las disposiciones de tránsito del lugar donde circula, incluidos los límites de velocidad, y además:

a) usa el cinturón de seguridad y verifica que lo usen todas las personas a bordo; en motocicleta, quien conduce y quien acompaña usan casco certificado;

b) no lee, escribe ni envía mensajes. Solo habla por teléfono con manos libres y por el tiempo indispensable;

c) programa el navegador antes de avanzar y lleva el dispositivo en un sujetador que no le quite visibilidad;

d) se estaciona en lugares permitidos y no deja a la vista equipo, documentos ni mercancía; y

e) se detiene en un lugar seguro cuando el vehículo, el clima o el camino no permitan continuar con seguridad.

3.2. Las jefaturas programan las rutas con tiempo suficiente para cumplir los límites de velocidad y las pausas. No exigen que se contesten llamadas o mensajes mientras se conduce, ni sancionan un retraso causado por conducir conforme a esta política.

3.3. Las horas de conducción, las pausas y los descansos se rigen por la política de prevención de la fatiga.

3.4. No se ofrece ni se entrega dinero ni otro beneficio a agentes de tránsito u otras autoridades. Las multas se pagan solo por los medios oficiales. Si alguien pide dinero, la persona lo reporta conforme a la política de integridad y anticorrupción. Si entrega algo para protegerse de una amenaza a su integridad, su salud o su libertad, no es una falta; lo reporta en cuanto esté a salvo.

#### 4. Accidentes y robo

4.1. En un accidente, la vida y la salud de las personas van primero. Quien conduce:

a) se detiene, no abandona el lugar, enciende las luces de emergencia y señala el sitio si es seguro hacerlo. Si quedarse pone en peligro su vida, se retira a un lugar seguro, llama al 911 e informa dónde está;

b) llama al 911 si hay personas lesionadas o peligro, y no las mueve salvo que corran un riesgo mayor;

c) llama a su aseguradora y a su jefatura en cuanto sea posible;

d) toma fotografías y anota los datos de los demás vehículos, de sus conductores y de los testigos; y

e) no ofrece ni entrega dinero, no acepta responsabilidad en nombre de la Empresa y no firma convenios sin la indicación de la aseguradora o de la Empresa. Ante la autoridad se identifica y no miente. Tiene derecho a guardar silencio y a contar con un abogado antes de declarar.

4.2. Las lesiones se atienden como riesgo de trabajo cuando proceda, conforme al Reglamento Interior de Trabajo. Las pruebas de alcohol o drogas después de un accidente solo se aplican en los casos y con las garantías de la política de exámenes médicos.

4.3. La persona o su jefatura registra en la Plataforma el accidente ocurrido durante el trabajo, a más tardar el día hábil siguiente. Si una persona trabajadora resulta lesionada, la jefatura lo informa a Recursos Humanos el mismo día, por el medio más rápido. La Empresa revisa sus causas, incluidos los tiempos de la ruta y los descansos, y corrige lo que dependa de ella.

4.4. En un robo, la persona no se resiste. En cuanto esté en un lugar seguro llama al 911, a su aseguradora y a su jefatura.

#### 5. Responsabilidades de la Empresa y las jefaturas

5.1. **Responsable de vehículos:** revisar los documentos, autorizar por escrito y retirar la autorización cuando deje de cumplirse un requisito. No se autoriza a sí mismo: cuando quiera usar su vehículo, lo resuelve su jefatura o la persona que esta designe.

5.2. **Jefaturas:** programar rutas realizables; no pedir ni permitir que se use un vehículo propio sin autorización vigente, y retirar de la conducción a quien avise que no puede conducir.

5.3. **Recursos Humanos:** llevar los procedimientos por incumplimientos.

#### 6. Cumplimiento y datos

6.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo. También incumple quien ordene o permita conducir a una persona sin licencia vigente, bajo los efectos del alcohol o de drogas o que haya avisado fatiga, o usar un vehículo con una falla que comprometa la seguridad.[SI CANAL_DENUNCIAS ≠ vacío] Estos hechos pueden denunciarse por {{CANAL_DENUNCIAS}}.[FIN SI]

6.2. Los registros de licencias, autorizaciones y accidentes los consultan la persona, su jefatura, el responsable de vehículos y Recursos Humanos, en lo que necesiten para sus funciones. A la aseguradora, a la autoridad y a quien defienda a la Empresa se les entrega solo lo necesario. Se conservan {{COMPLIANCE_VH_MESES_REGISTRO}} meses; los relacionados con una reclamación o un procedimiento, hasta que concluya.

#### 7. Firma y revisión

7.1. Esta política se publica en la Plataforma y la firman quienes usen su propio vehículo para el trabajo y las jefaturas que programen sus viajes. Es obligatoria desde su firma. Si alguien se niega a firmar, la entrega se hace constar ante dos testigos y la política obliga desde ese día. Los cambios en los apartados 2 a 5, y los que agreguen una obligación, requieren una firma nueva; los demás se comunican con aviso.

7.2. La Empresa la revisa cuando cambien la Ley o el Reglamento Interior de Trabajo, y después de un accidente grave.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}, {{REP_CARACTER}}
{{FIRMA_SELLO_EMPRESA}}

#### Anexo 1. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica esta política.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y normas** | |
| Constitución Política de los Estados Unidos Mexicanos (DOF 05/02/1917) | Derechos ante la autoridad (4.1) |
| Ley Federal del Trabajo (DOF 01/04/1970) | Edad mínima (2.1) y riesgos de trabajo (4.2) |
| Ley General de Movilidad y Seguridad Vial (DOF 17/05/2022) | Licencia, alcohol, velocidad, cinturón, casco, teléfono y seguro (2.1, 2.5, 3.1) |
| Reglamento Federal de Seguridad y Salud en el Trabajo (DOF 13/11/2014) | Información sobre los riesgos y capacitación de quienes conducen (2.2) |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Datos de los registros (6.2) |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Conductas y procedimiento disciplinario (1.1, 4.2, 6.1) |
| Política de exámenes médicos y de prevención del consumo de alcohol y drogas | Medicamentos y pruebas (2.5, 4.2) |
| Política de prevención de la fatiga | Fatiga, pausas y descansos (2.5, 3.3) |
| Política de integridad y anticorrupción | Trato con autoridades (3.4) |
| Política de viáticos y traslados | Gastos por el uso del vehículo (2.6) |
| [SI CANAL_DENUNCIAS ≠ vacío]Procedimiento del canal de denuncias | Denuncias (6.1)[FIN SI] |

---

[Notas de diseño de la versión corta, no se imprimen:
- Textos comunes con la versión completa: 2.5 = 2.5; 2.6 = 12.2; 3.1 a 3.4 = 5.1 a 5.4; 4.1 = 7.1, salvo el inciso c); 4.2 = 7.3; 6.1 = 13.1. (v1.2) 2.1 = 12.1, más la edad y el tipo de licencia; 4.3 = 7.4; 7.1 = 14.2, con sus apartados. Si uno cambia, se cambia el otro en el mismo commit.
- Se apoya en la obligación general de cumplir las políticas (RIT, art. 4): el artículo sobre vehículos solo se imprime con VEHICULOS_ASIGNADOS = Sí. El RIT no cambia.
- (v1.2) Sin firma no hay autorización (2.2): usar el vehículo propio es voluntario. La constancia de negativa del 7.1 sirve para las jefaturas y para las versiones siguientes.
- No dice quién paga las multas ni los daños del vehículo propio; la tarifa por el uso es de COMP-VT. Si un cliente lo pide, entra como regla propia.
- Si el contrato pide vehículo propio, revisar antes el art. 132, fr. III, de la LFT.]
