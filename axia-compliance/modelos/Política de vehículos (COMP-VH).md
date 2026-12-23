# Política de vehículos (COMP-VH)

Hilo 11 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.1 · Estado: **aprobada por el usuario el 22/12/2026** (v1.0, en revisión final; ajustes de la v1.1, con la especificación para programación).

**Origen:** corte 6, versión final, del hilo 11, sección VII.1 (`axia-compliance/cortes/Corte - Política de vehículos.md`, PR 129). El análisis, los escenarios, el impacto en el sistema y las decisiones VH1 a VH4 siguen en el corte.

**Cambios de la v1.1 (22/12/2026, decisiones EV1 y EV2 de la especificación, PR 143):**
- 11.1: los vehículos «pueden llevar» equipo de localización, y el formato o el checklist indica cuál lo lleva.
- 9.2: el costo se cubre «conforme a lo que haya autorizado por escrito».
- Versión corta, solo para vehículo propio, al final de este archivo. Se genera cuando la Empresa no tiene vehículos y autoriza el uso del propio.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Si se omiten los apartados 11 o 12, el sistema renumera los siguientes. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 22/12/2026, PL-20) y pueden cambiar al registrarse.

**Acuse:** firma solo de quienes conducen y de las jefaturas que asignan vehículos o programan viajes, versión por versión. Es obligatoria desde la firma. En la versión corta firman quienes usan su propio vehículo para el trabajo y las jefaturas que programan sus viajes. **Folio:** sin folio; se controla por versión y acuse. **Formatos:** COMP-VR (entrega y devolución de vehículo asignado), COMP-VL (checklist de entrega y revisión) y COMP-VG (guía en caso de accidente o robo). Las fallas, las multas y los accidentes son registros de la Plataforma. **Capacitación:** CYA-9 y CYA-15. **Especificación:** `especificaciones/Política de vehículos - Especificación para programación.md`.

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

1.2. Aplica a las personas trabajadoras que conduzcan un vehículo de la Empresa, porque lo tengan asignado o porque se les entregue para un trabajo, y a las jefaturas que asignen vehículos o programen viajes.[SI COMPLIANCE_VH_PROPIO = Con autorización] También aplica, en lo que indica su apartado, a quienes usen su propio vehículo para el trabajo.[FIN SI]

1.3. Para esta política:

- **Vehículo de la Empresa** es el automóvil, camioneta, motocicleta, camión u otro vehículo de motor que circula por la vía pública y que la Empresa proporciona para el trabajo, sea de su propiedad, arrendado o esté bajo su control. No incluye montacargas ni maquinaria.
- **Responsable de vehículos** es quien ocupa el puesto de {{COMPLIANCE_VH_RESPONSABLE}}. Administra los vehículos, sus documentos, seguros y mantenimiento, y lleva los registros de esta política.

#### 2. Quién puede conducir

2.1. Solo conduce un vehículo de la Empresa la persona trabajadora que:

a) tenga licencia vigente, del tipo que exija el vehículo[SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí], incluida la licencia federal cuando el servicio la requiera[FIN SI];

b) haya firmado esta política y recibido la capacitación que establece; y

c) tenga el vehículo asignado o lo haya recibido con el checklist de entrega.

2.2. El responsable de vehículos revisa la licencia antes de la primera entrega y registra su tipo, número y fecha de vencimiento. La Plataforma avisa a la persona y al responsable 60 y 30 días antes de que venza.

2.3. La persona avisa el mismo día si su licencia vence, se extravía, o si la autoridad la suspende o cancela. Desde ese momento no conduce. Avisar no es una falta; conducir sin licencia vigente sí lo es.

2.4. Mientras regulariza su licencia, la Empresa le propone otras tareas si las hay. Si no es posible, se aplica lo que la Ley Federal del Trabajo prevé para la falta de los documentos necesarios para prestar el servicio.

2.5. Nadie conduce con alcohol en el organismo, en ninguna cantidad, ni bajo los efectos de drogas. Quien tome un medicamento que afecte su capacidad para conducir sigue la política de exámenes médicos, y quien advierta fatiga, la política de prevención de la fatiga. En todos estos casos la persona avisa que no puede conducir, sin explicar causas de salud a su jefatura.

2.6. La Empresa puede cambiar o retirar la asignación de un vehículo por necesidades del trabajo o por seguridad. No es una medida disciplinaria. Cuando el retiro se deba a hechos que se investigan, se sigue lo que el Reglamento Interior de Trabajo establece para las medidas provisionales.

#### 3. Entrega y devolución

3.1. **Vehículo sin asignación fija.** Se entrega al iniciar los trabajos. Cada vez se llena el checklist de entrega de vehículo, en el que se verifica que cuente con lo indispensable, como seguro vigente, combustible, llanta de refacción y documentos, y se anotan el kilometraje y su estado actual, con fotografías. El checklist se completa cuando la persona devuelve el vehículo.

3.2. **Vehículo asignado a una persona.** Se entrega una sola vez, con el formato de entrega y devolución de vehículo asignado, y se incluye en el inventario de herramientas de trabajo de la persona. Mientras lo tenga asignado, es responsable de su cuidado y custodia. La Empresa puede hacer revisiones periódicas con el mismo checklist.

3.3. En ambos casos, quien recibe el vehículo lo revisa y notifica en ese momento cualquier falla, desperfecto o faltante que no esté anotado. Los que aparezcan después los notifica el mismo día. Quien no los notifique es responsable de ellos, salvo que demuestre que ya existían o que se deben a alguna de las causas del numeral 9.1.

3.4. La persona devuelve el vehículo, con sus llaves, documentos y accesorios, cuando la Empresa lo solicite, cuando deje de necesitarlo para sus funciones y, a más tardar, el último día que labore. Durante vacaciones, licencias o incapacidades la Empresa puede pedir su devolución o recogerlo. A quien esté incapacitado no se le pide que lo conduzca para devolverlo.

3.5. El vehículo se entrega sin basura ni objetos personales y, si no tiene asignación fija, con el nivel de combustible que indique el responsable de vehículos. La limpieza y la carga de combustible se hacen dentro de la jornada y a cargo de la Empresa.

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

5.4. No se ofrece ni se entrega dinero ni otro beneficio a agentes de tránsito u otras autoridades. Si alguien lo pide, la persona lo reporta conforme a la política de integridad y anticorrupción.

[SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí]
5.5. En los servicios sujetos a la norma oficial mexicana sobre tiempos de conducción y pausas, quien conduce lleva consigo su bitácora de horas de servicio, la llena durante el viaje con los tiempos reales y la muestra a la autoridad que la pida. La bitácora es personal. El responsable de vehículos entrega el formato impreso o electrónico, revisa las bitácoras y las conserva al menos el plazo que fija la norma. Nadie pide, llena ni acepta una bitácora con tiempos falsos.
[FIN SI]

#### 6. Revisión, fallas y mantenimiento

6.1. Antes del primer viaje del día, quien conduce revisa llantas, frenos, luces, espejos, cinturones, fugas visibles y que lleve los documentos del vehículo. En los vehículos asignados solo registra la revisión cuando encuentra una falla; en los demás, la revisión es la del checklist de entrega.

6.2. Si la falla compromete la seguridad, el vehículo no se usa hasta que el responsable de vehículos confirme su reparación. Negarse a conducir por esa causa no es una falta.

6.3. La Empresa paga y mantiene al día el mantenimiento, las placas, la tarjeta de circulación, las verificaciones, los impuestos y el seguro de cada vehículo, que cubre al menos los daños a terceros. Un vehículo sin seguro vigente no circula.

6.4. La persona presenta el vehículo en las fechas de mantenimiento y no lo repara ni lo modifica sin autorización. Nadie quita, cambia ni intercambia piezas o placas entre vehículos. Puede cambiar una llanta u otra pieza sencilla si sabe hacerlo y el lugar es seguro.

6.5. El combustible y las casetas se pagan con el medio que asigne la Empresa, que solo se usa para ese vehículo y con comprobante. Si la persona cubre un gasto autorizado, la Empresa se lo reembolsa contra el comprobante.

#### 7. Accidentes y robo

7.1. En un accidente, la vida y la salud de las personas van primero. Quien conduce:

a) se detiene, no abandona el lugar, enciende las luces de emergencia y señala el sitio si es seguro hacerlo;

b) llama al 911 si hay personas lesionadas o peligro, y no las mueve salvo que corran un riesgo mayor;

c) llama a la aseguradora y a su jefatura en cuanto sea posible, con los datos de la guía que lleva el vehículo;

d) toma fotografías y anota los datos de los demás vehículos, de sus conductores y de los testigos; y

e) no firma convenios, no ofrece ni entrega dinero y no acepta responsabilidad en nombre de la Empresa. Ante la autoridad dice la verdad y puede pedir la asistencia de un abogado antes de declarar.

7.2. El responsable de vehículos acompaña el trámite con la aseguradora. Si la persona es detenida, avisa de inmediato a la aseguradora para que preste la asistencia legal que incluya la póliza, entrega los documentos necesarios y avisa al contacto de emergencia de la persona.

7.3. Las lesiones se atienden como riesgo de trabajo cuando proceda, conforme al Reglamento Interior de Trabajo. Las pruebas de alcohol o drogas después de un accidente solo se aplican en los casos y con las garantías de la política de exámenes médicos.

7.4. El accidente se registra en la Plataforma a más tardar el día hábil siguiente. La Empresa revisa sus causas, incluidos el estado del vehículo, los tiempos de la ruta y los descansos, y corrige lo que dependa de ella.

7.5. En un robo, la persona no se resiste. En cuanto esté en un lugar seguro llama al 911, a la aseguradora y a su jefatura. La Empresa la acompaña a presentar la denuncia. Entregar el vehículo bajo amenaza no es una falta.

#### 8. Multas de tránsito

8.1. Quien reciba una multa la entrega o la comunica al responsable de vehículos a más tardar el día hábil siguiente. Si la multa llega a la Empresa, el responsable la comunica a quien conducía dentro de los cinco días hábiles siguientes, para que exponga su versión y, si lo decide, la impugne en plazo.

8.2. Paga la Empresa las multas por el estado, los documentos, las placas o la verificación del vehículo, por la carga, por una ruta o instrucción de la Empresa, y aquellas en las que no se pueda determinar quién conducía.

8.3. Las multas por la forma de conducir, como exceder la velocidad, usar el teléfono o estacionarse en un lugar prohibido, las paga quien conducía, directamente a la autoridad y dentro del plazo que esta fije. Cuando la Empresa la pague para evitar recargos, la persona le reintegra el importe.

8.4. Quien considere que una de esas multas no procede puede impugnarla y cubre los gastos de la impugnación. Pagar provisionalmente la multa no impide ejercer los medios de defensa que prevea la ley aplicable. La Empresa le facilita los documentos del vehículo que necesite. Si la multa se anula, lo que devuelva la autoridad corresponde a quien la pagó.

8.5. Con independencia de quién pague, conducir sin respetar las disposiciones de tránsito puede atenderse conforme al Reglamento Interior de Trabajo, después de escuchar a la persona.

#### 9. Daños al vehículo

9.1. La persona no responde del desgaste normal, de las fallas mecánicas, del caso fortuito o la fuerza mayor, del robo con violencia ni del daño que cause otra persona.

9.2. Si el daño o la pérdida pudo deberse a su negligencia, se investiga conforme al Reglamento Interior de Trabajo y se le escucha. Cuando su responsabilidad quede establecida, porque la reconozca por escrito o porque se determine en ese procedimiento, cubre el costo conforme a lo que haya autorizado por escrito y a la Ley Federal del Trabajo.

9.3. El importe a su cargo es el que la Empresa pagó en realidad por la reparación, la reposición o el deducible, sin incluir lo que cubra la aseguradora.

#### 10. Responsabilidades de la Empresa y las jefaturas

10.1. **Responsable de vehículos:** entregar, recibir y revisar los vehículos con los formatos de esta política; mantener vigentes documentos, seguros y mantenimiento; revisar las licencias; atender el mismo día las fallas que comprometan la seguridad, y poner en cada vehículo la guía en caso de accidente o robo.

10.2. **Jefaturas:** asignar vehículos solo a quien cumpla el apartado 2; programar rutas realizables y retirar de la conducción a quien avise que no puede conducir.

10.3. **Recursos Humanos:** llevar los procedimientos por daños, multas o incumplimientos.

[SI COMPLIANCE_VH_GPS = Sí]
#### 11. Localización de los vehículos

11.1. Los vehículos de la Empresa pueden llevar un equipo de localización que registra su ubicación, recorrido, velocidad y encendido. El formato o el checklist de entrega indica si el vehículo lo lleva. No graba voz ni imagen. La Empresa no usa el teléfono de la persona para este fin.

11.2. Los datos se usan solo para: a) proteger a las personas y al vehículo, y recuperarlo en caso de robo; b) organizar rutas y servicios; c) programar el mantenimiento; y d) aclarar un accidente, una multa o un reporte concreto de uso indebido.

11.3. Durante la jornada los consultan solo quienes ocupan los puestos de {{COMPLIANCE_VH_GPS_CONSULTA}}. Fuera de la jornada, incluido el tiempo en que el vehículo esté guardado en un domicilio, solo se consultan por robo, emergencia, accidente, falta de devolución o un reporte concreto de uso indebido, y se registra quién consultó y por qué.

11.4. Los datos no sustituyen el registro de jornada ni acreditan por sí solos una falta. Si se usan en un procedimiento, la persona los conoce antes de ser escuchada.

11.5. Nadie desconecta, cubre ni altera el equipo de localización.

11.6. Los datos se conservan {{COMPLIANCE_VH_GPS_DIAS}} días y después se eliminan, salvo los que se necesiten para un accidente, una reclamación, un procedimiento o un requerimiento de autoridad, que se conservan hasta que concluya. Su tratamiento se explica en el aviso de privacidad para personas trabajadoras.
[FIN SI]

[SI COMPLIANCE_VH_PROPIO = Con autorización]
#### 12. Uso del vehículo propio para el trabajo

12.1. Nadie está obligado a usar su propio vehículo para el trabajo, salvo que lo haya acordado así en su contrato. Quien quiera hacerlo necesita la autorización previa del responsable de vehículos, que revisa la licencia, la tarjeta de circulación y un seguro vigente que cubra daños a terceros. La autorización termina cuando venza cualquiera de esos documentos.

12.2. La Empresa cubre los gastos del uso autorizado conforme a sus reglas de gastos de viaje.

12.3. A ese uso le aplican, en lo que corresponda, los apartados 2 y 5 y los pasos en caso de accidente o robo. La Empresa no instala equipos de localización en el vehículo ni consulta su ubicación.

12.4. El trayecto habitual entre el domicilio y el trabajo no requiere autorización y no se rige por esta política.
[FIN SI]

#### 13. Cumplimiento y datos

13.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo. También incumple quien ordene o permita conducir a una persona sin licencia vigente, bajo los efectos del alcohol o de drogas o que haya avisado fatiga, o usar un vehículo con una falla que comprometa la seguridad.[SI CANAL_DENUNCIAS ≠ vacío] Estos hechos pueden denunciarse por {{CANAL_DENUNCIAS}}.[FIN SI]

13.2. Los registros de licencias, entregas, revisiones, multas y accidentes los consultan la persona, su jefatura, el responsable de vehículos y Recursos Humanos, en lo que necesiten para sus funciones. Se conservan {{COMPLIANCE_VH_MESES_REGISTRO}} meses; los relacionados con una reclamación o un procedimiento, hasta que concluya.

#### 14. Capacitación, firma y revisión

14.1. Antes de conducir por primera vez un vehículo de la Empresa, y cuando la política cambie de forma relevante, la persona recibe información sobre los riesgos de la conducción y capacitación en manejo seguro y en qué hacer en un accidente.

14.2. Esta política se publica en la Plataforma y la firman quienes conduzcan y las jefaturas que asignen vehículos o programen viajes. Es obligatoria desde su firma. Cada nueva versión se comunica y se firma de nuevo.

14.3. La Empresa la revisa cuando cambien la Ley, el Reglamento Interior de Trabajo o el tipo de vehículos que usa, y después de un accidente grave.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}
{{FIRMA_SELLO_EMPRESA}}

---

[Notas de diseño, no se imprimen:
- Correspondencia con el RIT: 1.1, arts. 4 y 50; 2.4, evento D4 de permisos y licencias; 2.6, art. 82; 3.2, art. 44 e inventario de la carta responsiva; 3.3, art. 45 y conducta 19; 4.1, art. 50 y conducta 35; 6.2, arts. 48 y 56, último párrafo; 7.3, arts. 60.1 (c) y 62; 9, arts. 27 y 46 y FD-5; 13.1, conductas 14, 19, 20, 21, 26, 31, 35, 46, 47, 49, 50 y 59, según el caso.
- VH1: 4.2. VH2: 11. VH3: 8.3. VH4: 4.6 y 12.
- 2.5: cero alcohol es obligación legal en carga y pasajeros (Ley General de Movilidad y Seguridad Vial, art. 49, fr. XII, b) y regla de la Empresa en los demás vehículos. Un resultado bajo sin embriaguez no es la conducta 50; se valora como 21 o 47.
- 4.2: el texto no dice si el trayecto es tiempo de trabajo. Rige el Reglamento (la jornada empieza con el registro de entrada). Si la persona sale de su casa directamente a visitar a un cliente, registra la entrada en ese lugar.
- 7.2: la Empresa no promete fianzas ni defensa penal propia; solo lo que cubra la póliza.
- **Control interno de RH, 8.3 (no se menciona en ningún documento impreso, por instrucción del usuario):** el reintegro de una multa se formaliza en un acuerdo. Ningún importe de una multa se descuenta en nómina sin un acuerdo firmado con monto y número de pagos (RIT, art. 27; LFT, art. 110, fr. I). Si la persona no paga ni acuerda, RH valora la conducta y la recuperación con asesoría.
- 8.4: antes de aconsejar el pago provisional, RH confirma en la ley de la entidad que no se toma como aceptación de la multa. Las multas de 8.2 las impugna y paga la Empresa.
- 9.2: para el vehículo asignado, la autorización previa es la cláusula décima segunda de la carta responsiva; sin ella o sin valor de reposición en el inventario no hay descuento. El vehículo sin asignación fija no está en el inventario: solo hay descuento con reconocimiento en el FD-5 y acuerdo firmado, hasta lo que la Empresa pagó (RIT v2.5, 4.5; especificación, 15.3). El texto impreso no menciona ese acuerdo.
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

2.1. Nadie está obligado a usar su propio vehículo para el trabajo, salvo que lo haya acordado así en su contrato. Quien quiera hacerlo necesita la autorización previa del responsable de vehículos, que revisa la licencia, la tarjeta de circulación y un seguro vigente que cubra daños a terceros. La licencia debe ser del tipo que exija el vehículo.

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

3.4. No se ofrece ni se entrega dinero ni otro beneficio a agentes de tránsito u otras autoridades. Si alguien lo pide, la persona lo reporta conforme a la política de integridad y anticorrupción.

#### 4. Accidentes y robo

4.1. En un accidente, la vida y la salud de las personas van primero. Quien conduce:

a) se detiene, no abandona el lugar, enciende las luces de emergencia y señala el sitio si es seguro hacerlo;

b) llama al 911 si hay personas lesionadas o peligro, y no las mueve salvo que corran un riesgo mayor;

c) llama a su aseguradora y a su jefatura en cuanto sea posible;

d) toma fotografías y anota los datos de los demás vehículos, de sus conductores y de los testigos; y

e) no firma convenios, no ofrece ni entrega dinero y no acepta responsabilidad en nombre de la Empresa. Ante la autoridad dice la verdad y puede pedir la asistencia de un abogado antes de declarar.

4.2. Las lesiones se atienden como riesgo de trabajo cuando proceda, conforme al Reglamento Interior de Trabajo. Las pruebas de alcohol o drogas después de un accidente solo se aplican en los casos y con las garantías de la política de exámenes médicos.

4.3. El accidente ocurrido durante el trabajo se registra en la Plataforma a más tardar el día hábil siguiente. La Empresa revisa sus causas, incluidos los tiempos de la ruta y los descansos, y corrige lo que dependa de ella.

4.4. En un robo, la persona no se resiste. En cuanto esté en un lugar seguro llama al 911, a su aseguradora y a su jefatura.

#### 5. Responsabilidades de la Empresa y las jefaturas

5.1. **Responsable de vehículos:** revisar los documentos, autorizar por escrito y retirar la autorización cuando deje de cumplirse un requisito.

5.2. **Jefaturas:** programar rutas realizables; no pedir ni permitir que se use un vehículo propio sin autorización vigente, y retirar de la conducción a quien avise que no puede conducir.

5.3. **Recursos Humanos:** llevar los procedimientos por incumplimientos.

#### 6. Cumplimiento y datos

6.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo. También incumple quien ordene o permita conducir a una persona sin licencia vigente, bajo los efectos del alcohol o de drogas o que haya avisado fatiga, o usar un vehículo con una falla que comprometa la seguridad.[SI CANAL_DENUNCIAS ≠ vacío] Estos hechos pueden denunciarse por {{CANAL_DENUNCIAS}}.[FIN SI]

6.2. Los registros de licencias, autorizaciones y accidentes los consultan la persona, su jefatura, el responsable de vehículos y Recursos Humanos, en lo que necesiten para sus funciones. Se conservan {{COMPLIANCE_VH_MESES_REGISTRO}} meses; los relacionados con una reclamación o un procedimiento, hasta que concluya.

#### 7. Firma y revisión

7.1. Esta política se publica en la Plataforma y la firman quienes usen su propio vehículo para el trabajo y las jefaturas que programen sus viajes. Es obligatoria desde su firma. Cada nueva versión se comunica y se firma de nuevo.

7.2. La Empresa la revisa cuando cambien la Ley o el Reglamento Interior de Trabajo, y después de un accidente grave.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}
{{FIRMA_SELLO_EMPRESA}}

---

[Notas de diseño de la versión corta, no se imprimen:
- Textos comunes con la versión completa: 2.5 = 2.5; 2.6 = 12.2; 3.1 a 3.4 = 5.1 a 5.4; 4.1 = 7.1, salvo el inciso c); 4.2 = 7.3; 6.1 = 13.1. Si uno cambia, se cambia el otro en el mismo commit.
- Se apoya en la obligación general de cumplir las políticas (RIT, art. 4): el artículo sobre vehículos solo se imprime con VEHICULOS_ASIGNADOS = Sí. El RIT no cambia.
- No dice quién paga las multas ni los daños del vehículo propio; la tarifa por el uso es de COMP-VT. Si un cliente lo pide, entra como regla propia.
- Si el contrato pide vehículo propio, revisar antes el art. 132, fr. III, de la LFT.]
