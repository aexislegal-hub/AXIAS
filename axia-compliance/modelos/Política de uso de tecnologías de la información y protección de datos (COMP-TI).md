# Política de uso de tecnologías de la información y protección de datos (COMP-TI)

Hilo 3 de Axia Compliance (tecnologías de la información), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.2 (25/12/2026) · Estado: **aprobado por el usuario en revisión final el 15/12/2026**; la 1.0.1 (21/12/2026) solo cambió el nombre de una variable; v1.1, aceptada por el usuario el 23/12/2026 (revisión cruzada); v1.2, **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 202).

**Origen:** corte 3, versión final, del hilo 3, sección VII.1 (`axia-compliance/cortes/Corte - Política de tecnologías de la información.md`, PR 13). El análisis, los escenarios, el impacto en el sistema y las decisiones T1 a T5 siguen en el corte.

**Cambios de la v1.2 (25/12/2026, Nota de Cerebro; revisión final):** 2.2 y 10.2, quién ordena si todas las personas facultadas tienen un conflicto; 5.5, denunciar ante la autoridad; 6.2, datos sensibles; 7.5, áreas señaladas; 7.6, códigos de verificación; 8.2 y 9.2, cámara y micrófono; 9.5 y 10.11, nuevos: registros de actividad y otros hechos; 10.3, la orden dice de quién son las herramientas; 10.5, conflicto de quien ejecuta; 10.7; 10.9, límites para negar lo que pide el canal; 10.10, aviso y reserva en las denuncias; 11.1 y 11.2, urgencia y eliminación; 12.2, datos de clientes; 14.1 y 14.2; 15.2, negativa a firmar y qué cambios piden firma; Anexos 1 y 2 (DR-1). Ningún numeral se renumera. Piden firma nueva (apartados 7, 9 y 10); es la misma que ya pedía la v1.1. Una variable nueva: COMPLIANCE_TIC_PRESERVACION_MESES. Análisis: `axia-compliance/cortes/Corte - Revisión final de la política de tecnologías de la información.md`.

**Cambios de la v1.1 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** 7.6, nuevo, y su salvedad en 7.1 («No se permiten») y 7.2: el portal, el canal y el registro de jornada pueden usarse desde un dispositivo propio, sin COMP-TD y con otro medio para quien no quiera (aplica J3). 9.2, la ubicación del registro de jornada, solo con REGISTRO_GEOLOC = Sí. 10.9, quien autoriza conoce a la persona cuyas herramientas se revisan. Piden firma nueva (apartados 7, 9 y 10). Si se omiten numerales condicionados, el sistema renumera y ajusta las remisiones a 7.6. Hallazgos 4, 5 y 10.

**Cambio de la 1.0.1 (21/12/2026, Nota de Cerebro; encargo de Axia Plataforma del 19/12/2026):** en 3.1, `TELE_CANALES` → `COMPLIANCE_TIC_CANALES` (diccionario, 13.3). El texto aprobado no cambia.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-5) y pueden cambiar al registrarse.

**Acuse:** firma, versión por versión (decisión T4). Es obligatoria desde el acuse (RIT, art. 4). **Folio:** sin folio; se controla por versión y acuse, como COMP-CD y COMP-PR. **Formatos:** COMP-TR (orden y constancia de revisión o preservación) y COMP-TD (autorización de dispositivo personal), en esta misma carpeta. **Capacitación:** al ingreso, anual y con cambios relevantes (decisión T5; encargo a Axia CYA del 15/12/2026).

**Nota de Cerebro (22/12/2026, carátula aprobada por el usuario):** el título y la línea de versión y vigencia pasan a la carátula común (`Carátula de las políticas.md`). El texto no cambia y conserva su versión.

---

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de uso de tecnologías de la información y protección de datos
- Clave: COMP-TI
- Versión: {{COMPLIANCE_TIC_VERSION}} · Vigente desde: {{COMPLIANCE_TIC_FECHA}}
- Aplica a: Las personas trabajadoras que usan herramientas digitales o información de la Empresa]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cómo se usan las herramientas digitales de la Empresa, cómo se protege su información y los datos personales que maneja, qué controles aplica la Empresa y en qué casos, por quién y con qué límites puede revisar el contenido de esas herramientas. Desarrolla el Reglamento Interior de Trabajo, en particular su artículo sobre herramientas digitales, y no lo contradice. En caso de duda prevalece lo más favorable a la persona trabajadora.

1.2. Aplica a todas las personas trabajadoras que usen herramientas digitales de la Empresa o información de la Empresa, en el centro de trabajo, en casa, en viaje o en las instalaciones de un cliente, y cualquiera que sea el dispositivo que utilicen.

1.3. Complementa, sin sustituirlos, el contrato individual de trabajo, la carta responsiva de herramientas de trabajo, el documento de asignación de correo institucional, el convenio de confidencialidad cuando exista, el aviso de privacidad para personas trabajadoras[SI TELETRABAJO_EMPRESA = Sí] y la política de teletrabajo[FIN SI]. Lo que esos documentos ya regulan, como la entrega y devolución de equipo, el descuento por pérdida o daño, las respuestas automáticas en ausencias o el cierre de accesos al terminar la relación, se rige por ellos.

1.4. Para esta política:
- **Herramientas digitales** son los equipos de cómputo y dispositivos móviles de la Empresa, la cuenta de correo institucional, los sistemas, plataformas, aplicaciones, servicios en la nube, redes, canales de mensajería institucional y demás accesos que la Empresa proporciona o administra.
- **Información de la Empresa** es la que se genera, recibe o guarda con motivo del trabajo, incluida la de clientes y terceros que la Empresa maneja, con la clasificación que establece la cláusula de confidencialidad del contrato individual de trabajo.
- **Incidente** es cualquier hecho que pueda comprometer la confidencialidad, la integridad o la disponibilidad de la información o de las herramientas digitales, como la pérdida de un equipo, un acceso no autorizado, un programa malicioso o un envío a un destinatario equivocado.

#### 2. Responsables

2.1. {{COMPLIANCE_TIC_RESPONSABLE}} administra las herramientas digitales, publica las reglas técnicas de seguridad (por ejemplo, de contraseñas, conexión segura y actualización de equipos), recibe los reportes de incidentes y ejecuta las preservaciones y revisiones que se ordenen conforme al apartado 10.

2.2. {{COMPLIANCE_TIC_AUTORIZA_REVISION_NOMBRE}}, {{COMPLIANCE_TIC_AUTORIZA_REVISION_PUESTO}}, y en su ausencia o conflicto {{COMPLIANCE_TIC_AUTORIZA_SUPLENTE_NOMBRE}}, {{COMPLIANCE_TIC_AUTORIZA_SUPLENTE_PUESTO}}, son las únicas personas que pueden ordenar una preservación o una revisión del contenido conforme a los apartados 10 y 11, salvo lo previsto en el numeral 10.2.

2.3. Las solicitudes y dudas sobre datos personales se dirigen a {{AVISO_CORREO_DATOS}}.

2.4. Las reglas técnicas de seguridad se publican en {{INTRANET_NOMBRE}} con su fecha. No pueden crear obligaciones distintas de las de esta política ni conductas sancionables: solo explican cómo cumplirla con la tecnología vigente.

#### 3. Uso de las herramientas digitales

3.1. Las herramientas digitales se entregan para el trabajo. La cuenta de correo institucional y los canales de mensajería institucional {{COMPLIANCE_TIC_CANALES}} son de **uso exclusivamente laboral**: no son un medio de comunicación privada y no se usan para comunicaciones, registros ni asuntos personales.

[SI COMPLIANCE_TIC_USO_PERSONAL = Incidental]
3.2. En los equipos de la Empresa y en su acceso a internet se permite un uso personal incidental, siempre que:
- sea breve y ocurra en las pausas o sin afectar el trabajo ni a otras personas;
- no se guarden archivos personales en los equipos, carpetas o servicios de la Empresa;
- no se use la cuenta de correo institucional ni los canales de mensajería institucional; y
- no se acceda a contenidos ilícitos, sexuales, violentos, discriminatorios o de odio, a apuestas, a descargas no autorizadas, ni se realicen actividades económicas propias o de terceros.

Lo que exceda estos límites es uso excesivo en los términos del Reglamento Interior de Trabajo. El uso personal incidental no impide que los controles del apartado 9 operen sobre el equipo.
[FIN SI]
[SI COMPLIANCE_TIC_USO_PERSONAL = No]
3.2. Los equipos de la Empresa y su acceso a internet son de uso exclusivamente laboral.
[FIN SI]

3.3. Sin autorización de {{COMPLIANCE_TIC_RESPONSABLE}} no se instalan programas ni extensiones, no se cambia la configuración de seguridad y no se conectan a la red de la Empresa equipos que no sean suyos. Solo se usa software con licencia de la Empresa.

3.4. Está prohibido usar las herramientas digitales para acosar, hostigar, discriminar, amenazar o exhibir a cualquier persona. Esas conductas se atienden conforme al protocolo de la Empresa.

#### 4. Cuentas y credenciales

4.1. Las credenciales son personales e intransferibles. Cada persona usa el segundo factor de autenticación cuando el sistema lo permita, bloquea su sesión al retirarse del equipo y avisa de inmediato si sospecha que alguien conoce su contraseña.

4.2. La cuenta de correo institucional no se usa para registrarse en servicios, redes sociales o comercios por motivos personales.

#### 5. Protección de la información y de los datos personales

5.1. Cada persona accede solo a la información que su función requiere, aunque técnicamente tenga acceso a más, y la usa solo para la finalidad de su trabajo.

5.2. La información de la Empresa se guarda en los sistemas y servicios que la Empresa autoriza y se envía a terceros solo desde las herramientas de la Empresa y a quien la función exija. No se envía, copia ni sincroniza a cuentas, dispositivos o servicios personales o no autorizados, en los términos de la carta responsiva y del documento de asignación de correo institucional.

5.3. Los datos personales de compañeros, candidatos, clientes y demás personas se tratan con la misma reserva: solo los necesarios, solo para la finalidad del puesto, sin comentarlos ni consultarlos por curiosidad. Los datos de salud, los expedientes disciplinarios y los de denuncias solo los consulta quien tenga la función expresa.

5.4. Los documentos impresos con información confidencial o datos personales se recogen de inmediato de la impresora, se guardan bajo resguardo y se destruyen de forma que no puedan reconstruirse. La información digital se elimina solo por los medios que indique {{COMPLIANCE_TIC_RESPONSABLE}}, sin borrar lo que deba conservarse.

5.5. No infringe esta política:
- presentar información al canal de denuncias {{CANAL_DENUNCIAS}} o entregarla a la persona consejera;
- denunciar ante la autoridad competente o entregarle la información que requiera conforme a la ley;
- conservar o enviarse los documentos propios de su relación de trabajo, como su contrato, recibos y constancias.

Para obtener otra información de la Empresa con el fin de ejercer un derecho, la persona trabajadora puede solicitarla por el medio del apartado 2.3 o pedir su exhibición a la autoridad que conozca del asunto.

#### 6. Inteligencia artificial y servicios externos

6.1. Solo pueden usarse con información de la Empresa las herramientas de inteligencia artificial, traducción, conversión de archivos, almacenamiento u otros servicios externos que la Empresa autorice:
[SI COMPLIANCE_TIC_IA_AUTORIZADAS tiene filas]{{COMPLIANCE_TIC_IA_AUTORIZADAS}}.[FIN SI]
[SI COMPLIANCE_TIC_IA_AUTORIZADAS no tiene filas]por ahora la Empresa no ha autorizado ninguna, por lo que no puede cargarse información de la Empresa ni datos personales en esos servicios.[FIN SI]

6.2. Con una herramienta autorizada:
- no se cargan datos personales sensibles, salvo que la ley lo permita y lo autoricen por escrito {{COMPLIANCE_TIC_RESPONSABLE}} y quien atiende {{AVISO_CORREO_DATOS}};
- quien la usa revisa el resultado antes de utilizarlo y responde por él; y
- ninguna decisión sobre una persona trabajadora, candidata o cliente se toma solo con el resultado de la herramienta.

6.3. Quien necesite una herramienta no autorizada la solicita a {{COMPLIANCE_TIC_RESPONSABLE}}, que responde por escrito.

[SI COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES ≠ No se permiten]
#### 7. Dispositivos personales

7.1. Nadie está obligado a usar su teléfono, computadora o cuentas personales para el trabajo, y negarse nunca es motivo de sanción ni de trato distinto.

7.2. Salvo en los casos del numeral 7.6, el acceso a las herramientas digitales desde un dispositivo personal requiere la autorización escrita de {{COMPLIANCE_TIC_RESPONSABLE}} en el formato de autorización de dispositivo personal, que la persona firma voluntariamente.
[SI COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = Con perfil de trabajo]
La información de la Empresa se maneja solo dentro del perfil de trabajo que se instala en el dispositivo. La Empresa solo ve el estado de seguridad de ese perfil (versión del sistema, cifrado y bloqueo); nunca ve ni copia las fotografías, mensajes, aplicaciones, contactos, archivos personales ni la ubicación del dispositivo. En caso de pérdida, robo, retiro de la autorización o terminación de la relación, la Empresa borra solo el perfil de trabajo.
[FIN SI]
[SI COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = Solo navegador]
El acceso se hace solo por el navegador, sin descargar ni guardar información de la Empresa en el dispositivo. La Empresa puede cerrar a distancia las sesiones abiertas, sin acceder al dispositivo.
[FIN SI]

7.3. La persona puede retirar su autorización en cualquier momento por el mismo medio. La Empresa le proporciona entonces la herramienta necesaria o deja de requerir ese acceso.

7.4. El uso de aplicaciones de mensajería en dispositivos personales para comunicaciones de trabajo solo procede con el consentimiento de la persona. La Empresa no revisa dispositivos ni cuentas personales en ningún caso.
[FIN SI]
[SI COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = No se permiten]
#### 7. Dispositivos personales

7.1. Salvo en los casos del numeral 7.6, no se accede a las herramientas digitales desde dispositivos personales. Nadie está obligado a usar su teléfono, computadora o cuentas personales para el trabajo. El uso de aplicaciones de mensajería en dispositivos personales para comunicaciones de trabajo solo procede con el consentimiento de la persona, y la Empresa no revisa dispositivos ni cuentas personales en ningún caso.
[FIN SI]

[SI COMPLIANCE_TIC_REGLAS_DISPOSITIVOS = Sí]
7.5. Durante la jornada, el uso del teléfono personal con fines no laborales se limita a las pausas, a emergencias y a la atención de responsabilidades familiares que no puedan esperar. En las áreas donde la Empresa lo prohíba por seguridad y así lo señale, no se usa en ningún caso.
[FIN SI]

7.6. La persona puede usar su propio dispositivo, si así lo quiere y sin autorización previa, para consultar y firmar sus documentos, recibir códigos de verificación, enviar solicitudes y avisos, usar el canal de denuncias y registrar su jornada. La Empresa da otro medio a quien no quiera hacerlo. En estos casos la Empresa no instala controles en el dispositivo ni accede a su contenido.

#### 8. Trabajo fuera del centro de trabajo

8.1. Quien trabaje en casa, en viaje o en las instalaciones de un cliente:
- se conecta a los sistemas de la Empresa solo por los medios seguros que indique {{COMPLIANCE_TIC_RESPONSABLE}} y no usa redes públicas abiertas para información confidencial sin esa conexión segura;
- mantiene la pantalla y los documentos fuera de la vista de otras personas y bloquea el equipo al retirarse;
- no permite que otras personas usen el equipo de la Empresa;
- no imprime información confidencial fuera del centro de trabajo sin autorización; y
- en las instalaciones de un cliente, cumple además sus reglas de seguridad de la información cuando sean más estrictas.

8.2. [SI TELETRABAJO_EMPRESA = Sí]En teletrabajo, la supervisión se rige por el contrato y por la política de teletrabajo, que señala los únicos casos en que se usan la cámara y el micrófono. Fuera de esos casos, la[FIN SI][SI TELETRABAJO_EMPRESA ≠ Sí]La[FIN SI] Empresa no usa la cámara ni el micrófono de los equipos para vigilar el trabajo.

#### 9. Controles automáticos

9.1. Para proteger la información y las herramientas, la Empresa aplica los siguientes controles automáticos:
{{COMPLIANCE_TIC_CONTROLES}}
[SI CORREO_AUDITORIA = Sí]Los registros de actividad del correo se conservan por {{CORREO_RETENCION_MESES}} meses como mínimo.[FIN SI]

9.2. La Empresa **no** graba las pulsaciones del teclado ni la pantalla, no activa la cámara ni el micrófono para vigilar, conforme al numeral 8.2, no sigue la ubicación de las personas a través de las herramientas digitales y no accede a dispositivos ni cuentas personales. La función de localización de un equipo de la Empresa solo se activa cuando se reporta su pérdida o robo.[SI REGISTRO_GEOLOC = Sí] El registro de jornada puede guardar la ubicación únicamente en el momento de cada registro, conforme a la política de registro de jornada y al aviso de privacidad.[FIN SI]

9.3. Una alerta o un bloqueo automático no es una sanción ni una imputación. Si una alerta indica un posible incumplimiento, se atiende conforme al apartado 10.

9.4. Si la Empresa activa un control nuevo que registre la actividad de las personas, lo comunica antes de activarlo y actualiza esta política.

9.5. Los registros de actividad los consulta {{COMPLIANCE_TIC_RESPONSABLE}} para la seguridad y la operación de las herramientas. Consultar los de una persona determinada para verificar un posible incumplimiento requiere una orden conforme al apartado 10. Nunca se consultan para saber quién usó el canal de denuncias.

#### 10. Revisión del contenido de las herramientas digitales

10.1. **Cuándo procede.** La Empresa solo revisa el contenido de los equipos, la cuenta de correo institucional, los canales de mensajería institucional y los sistemas en estos casos:
- a) un incidente de seguridad, para contenerlo y conocer su alcance;
- b) la continuidad de la operación durante la ausencia de la persona o tras la terminación de la relación, solo para localizar la información de trabajo necesaria;
- c) el requerimiento de una autoridad competente;
- d) indicios de incumplimiento de esta política, de la confidencialidad o del Reglamento Interior de Trabajo; y
- e) la investigación de una denuncia presentada en el canal de denuncias, a solicitud de quien la investiga.

10.2. **Quién la ordena.** La revisión la ordena por escrito una de las personas del apartado 2.2. Nunca la ordena la jefatura inmediata de la persona cuya herramienta se revisa, ni quien tenga relación con los hechos. Si las dos personas del apartado 2.2 tienen conflicto, la ordena el representante legal de la Empresa; si el conflicto también lo alcanza, la ordena un tercero sin relación con los hechos, que contratan para ese caso el órgano de administración o los socios no involucrados. Mientras tanto, la información se preserva conforme al numeral 11.1.

10.3. **Qué dice la orden.** La orden señala la persona cuyas herramientas se revisan, el caso del apartado 10.1 en que se funda, el motivo concreto, las herramientas, el periodo, los criterios de búsqueda, quién la ejecuta y a quién se entrega el resultado. En el caso del inciso e), el motivo se indica solo con el número de folio de la denuncia.

10.4. **Límites.** La revisión se limita a lo necesario para su motivo. Se hace primero por criterios de búsqueda y solo después, si es necesario, por lectura de los resultados.

10.5. **Cómo se hace.** La ejecuta {{COMPLIANCE_TIC_RESPONSABLE}} con las facultades de administración de la Empresa, nunca con la contraseña de la persona. Si se trata de sus propias herramientas, depende de la persona cuyas herramientas se revisan o tiene relación con los hechos, la ejecuta otra persona o un proveedor que designa quien ordena la revisión, y antes se protege la información para que nadie la altere. Quien ejecuta no comenta ni comparte lo que conoce, salvo con quien deba recibir el resultado.

10.6. **Comunicaciones que nunca se revisan.** No se revisan ni se usan las comunicaciones con el canal de denuncias y con quien lo atiende, con la persona consejera, con la representación sindical o de las personas trabajadoras en las comisiones, con la abogada o el abogado de la persona, ni con autoridades ante las que ejerza sus derechos. Si aparecen en una búsqueda, se apartan sin leerlas. Ninguna revisión puede tener por objeto identificar a quien presentó una denuncia.

10.7. **Contenido personal.** Si aparece contenido personal, se aparta sin copiarlo ni leerlo más allá de lo necesario para identificarlo como tal, y no se usa para ningún fin, salvo que ese mismo contenido sea el incumplimiento que motivó la orden o deba atenderse conforme al numeral 10.11.

10.8. **Constancia.** Quien ejecuta deja constancia de qué se revisó, cuándo, qué se obtuvo y el valor que permite verificar su integridad, y la entrega con el resultado.

10.9. **Denuncias.** En el caso del inciso e), la persona que investiga la denuncia solicita la revisión con el folio, la persona cuyas herramientas se revisan, las herramientas, el periodo y los criterios. La persona del apartado 2.2 la autoriza sin conocer los hechos; solo puede negarla o reducirla si falta alguno de esos datos o si excede lo que permite este apartado, y explica la causa por escrito a quien investiga. Quien ejecuta entrega el resultado directamente a quien investiga, sin conservar copia. Quien autoriza y quien ejecuta guardan reserva sobre la existencia misma de la revisión.

10.10. **Uso y conocimiento de la persona.** El resultado solo se usa para el motivo de la orden. Si se utiliza en un procedimiento disciplinario, se pone a disposición de la persona trabajadora, junto con la orden y la constancia, para que sea escuchada conforme al Reglamento Interior de Trabajo; si proviene de una denuncia, sin los datos que permitan identificar a quien la presentó. En el caso del inciso b), la Empresa avisa a la persona antes de la revisión o, si no es posible, a más tardar el día hábil siguiente. En los casos de los incisos a), c) y d) le avisa cuando se concluya el asunto, salvo que el aviso comprometa una investigación en curso o lo impida la autoridad. En el caso del inciso e), quien investiga decide si procede el aviso y cuándo.

10.11. **Otros hechos.** Si durante la revisión aparecen indicios de otro incumplimiento, quien ejecuta no amplía la búsqueda: conserva lo encontrado y avisa a quien ordenó la revisión o, en el caso del inciso e), a quien investiga, que decide si procede una orden nueva. Los indicios de violencia, acoso, hostigamiento sexual o discriminación se registran en el canal de denuncias.

#### 11. Preservación de la información

11.1. Cuando exista un incidente, indicios de incumplimiento, una denuncia que pueda requerir una revisión, un requerimiento de autoridad o la terminación de la relación de trabajo de una persona con acceso a información calificada, las personas del apartado 2.2 pueden ordenar que se preserve una copia íntegra de las herramientas digitales de que se trate o que se suspenda su borrado automático. Si el caso es urgente, {{COMPLIANCE_TIC_RESPONSABLE}} suspende el borrado automático sin esperar la orden y avisa de inmediato a quien deba emitirla.

11.2. Preservar no es revisar: la copia se guarda sin leerla y solo se revisa con una orden conforme al apartado 10. Se conserva hasta que concluya el asunto y, en su caso, durante el plazo de conservación del expediente que corresponda. Si no se inicia ningún asunto, se elimina a los {{COMPLIANCE_TIC_PRESERVACION_MESES}} meses.

#### 12. Incidentes y vulneraciones de seguridad

12.1. Cualquier persona que advierta un incidente lo reporta de inmediato por {{COMPLIANCE_TIC_INCIDENTES_MEDIO}}, aunque lo haya causado ella misma. No intenta resolverlo por su cuenta ni borra rastros.

12.2. {{COMPLIANCE_TIC_RESPONSABLE}} contiene el incidente, lo registra y, si puede afectar datos personales, lo comunica el mismo día a quien atiende {{AVISO_CORREO_DATOS}}, que determina si la vulneración afecta de forma significativa los derechos de las personas titulares y, en ese caso, les informa de inmediato en los términos de la ley de la materia. Si la información es de un cliente, la Empresa le avisa conforme a su contrato.

12.3. Reportar un incidente nunca es motivo de sanción. La conducta que lo haya causado se valora por separado, y el reporte oportuno se toma en cuenta para graduar la medida que, en su caso, corresponda.

#### 13. Requerimientos de autoridad

Los requerimientos de autoridad sobre herramientas digitales o información los atiende el representante legal de la Empresa, que entrega solo lo requerido y deja constancia conforme al apartado 10.8.

#### 14. Cumplimiento

14.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo, con audiencia previa. Esta política no establece medidas disciplinarias propias, ni limita la rescisión que proceda conforme a la Ley Federal del Trabajo o las denuncias ante la autoridad.

14.2. Nunca son motivo de sanción:
- reportar un incidente;
- presentar una denuncia de buena fe o colaborar en una investigación;
- negarse a usar un dispositivo o una cuenta personal para el trabajo, o retirar la autorización para hacerlo;
- no atender comunicaciones de trabajo fuera de la jornada, salvo en los casos que prevén el contrato y la Ley; y
- conservar o enviarse los documentos propios de la relación de trabajo.

#### 15. Capacitación, difusión y revisión

15.1. La Empresa capacita en esta política a cada persona al ingresar, cada año y cuando la política cambie de forma relevante.

15.2. Esta política se publica en {{INTRANET_NOMBRE}} y en el portal de cada persona trabajadora, que la firma como constancia de recibo y conocimiento. Es obligatoria desde ese acuse. Si alguien se niega a firmar, la entrega se hace constar ante dos testigos y la política obliga desde ese día. Los cambios en los apartados 3, 7, 9 o 10, y los que agreguen una obligación, requieren un nuevo acuse con firma; los demás se comunican con aviso.

15.3. La Empresa la revisa al menos cada {{COMPLIANCE_TIC_REVISION_MESES}} meses, cuando cambie la ley o cuando cambien las herramientas o los controles que describe. Las personas trabajadoras pueden enviar sus sugerencias desde su portal.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}, {{REP_CARACTER}}
{{FIRMA_SELLO_EMPRESA}}

#### Anexo 1. Diagrama de la revisión del contenido

Resume el apartado 10 de esta política. Los números entre paréntesis remiten a sus numerales. Si difiere del texto, rige el texto.

[Diagrama: `diagramas/COMP-TI.html`]

#### Anexo 2. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica esta política.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y normas** | |
| Constitución Política de los Estados Unidos Mexicanos (DOF 05/02/1917) | Inviolabilidad de las comunicaciones privadas (3.1, 7.4, 10) |
| Ley Federal del Trabajo (DOF 01/04/1970) | Herramientas de trabajo (3, 7.1), supervisión a distancia (8.2) y rescisión (14.1) |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Medidas de seguridad (5, 15.1), datos sensibles (6.2), límites de la supervisión (9, 10.4), eliminación (11.2) y vulneraciones (12.2) |
| [SI TELETRABAJO_EMPRESA = Sí]NOM-037-STPS-2023, Teletrabajo-Condiciones de seguridad y salud en el trabajo (DOF 08/06/2023) | Protección de datos e información en el teletrabajo (8)[FIN SI] |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Uso y supervisión de las herramientas digitales, conductas y procedimiento disciplinario (1.1, 3.2, 10.10, 14.1) |
| Contrato individual de trabajo, carta responsiva de herramientas de trabajo y asignación de correo institucional | Entrega, uso y devolución de las herramientas y confidencialidad (1.3, 1.4, 5.2) |
| Aviso de privacidad para personas trabajadoras | Datos personales que se tratan con las herramientas (1.3, 2.3) |
| Procedimiento del canal de denuncias | Denuncias y su reserva (5.5, 10.6, 10.9) |
| Protocolo para prevenir la discriminación y atender la violencia laboral, el acoso y el hostigamiento sexual | Atención de esas conductas (3.4, 10.11) |
| [SI TELETRABAJO_EMPRESA = Sí]Política de teletrabajo | Supervisión del teletrabajo (1.3, 8.2)[FIN SI] |
| [SI REGISTRO_GEOLOC = Sí]Política de registro de jornada | Ubicación al registrar la jornada (9.2)[FIN SI] |

---

*Notas de redacción (no se imprimen):*
- 1.1 no cita el número del artículo del RIT: el texto que se imprime no lleva referencias exactas al Reglamento (regla del usuario del 18/12/2026) y el número cambia según el cliente. Axia RH pidió citar `REF_ART_51` (21/12/2026): se usa en la especificación y en el expediente, no en el texto impreso.
- TELETRABAJO_EMPRESA (1.3 y 8.2) es la variable calculada del diccionario, sección 6 (Axia Plataforma, 19/12/2026).
- COMPLIANCE_TIC_CANALES (3.1) es la lista de canales institucionales de toda la Empresa. TELE_CANALES sigue siendo el canal del contrato de teletrabajo, de Axia RH (Axia Plataforma, 19/12/2026).
- 9.5: la Primera Sala protege también los datos que identifican una comunicación, no solo su contenido (ADR 1621/2010). Por eso consultar la actividad de una persona determinada pide la misma orden que revisar su contenido.
- 10.2: el representante legal, y en su caso el tercero, solo intervienen si las dos personas del 2.2 tienen un conflicto. Mismo criterio que COMP-IN 7.7. Con un único socio que dirige la Empresa y es la persona involucrada, no hay quien contrate al tercero: solo procede la preservación (11.1) o el requerimiento de autoridad.
- 11.2: valor por omisión, 12 meses, por la prescripción general de un año (LFT, art. 516). Los datos que ya no son necesarios se suprimen (LFPDPPP, art. 10).
- 15.2: misma regla que COMP-CE 6.1 y COMP-AN 13.1. La constancia de negativa vale como acuse para ordenar una revisión (especificación, 5.1).
- La jurisprudencia 2a./J. 17/2025 (11a.) sustenta el 3.1 y el 10, pero no se cita en el Anexo 2: nació de un asunto de competencia económica y citarla invitaría a discutir si aplica.
