# Corte - Usuarios y perfiles

Corte de estado del 05/12/2026 (11:55, hora de Cancún). Reemplaza al corte del 05/12/2026 (11:50). Integra los encargos de Axia NOMs sobre la NOM-035 (`axia-noms/encargos-para-axia-plataforma.md`, 02/12/2026) y las decisiones del usuario del 05/12/2026: datos individuales de la NOM-035 solo para AEXIS y el contacto de canalización (definitiva), usuario temporal para externos que consultan datos de salud y entrada con código de un solo uso solo para clientes que tienen únicamente Axia NOMs. Con esto quedan decididas todas las reglas de esta conversación. Falta la especificación para programación, que redacta y entrega el Cerebro.

## 1. DOCUMENTO

Función común «Usuarios, perfiles, roles y permisos» de la familia Axia (registro, catálogo; mapa, secciones 1 y 2). Rige a todas las líneas. Desde el 04/12/2026 esta conversación también define, a petición del usuario, tres funciones nuevas de la plataforma (sección 3 octies) que el Cerebro debe registrar en el mapa.

**Criterio de trabajo del usuario (05/12/2026):** lo que otra línea Axia pide a la plataforma en sus encargos ya está aprobado por el usuario; la plataforma lo integra sin volver a preguntarlo. Solo se le plantea al usuario cuando contradice una decisión de la plataforma o es técnicamente imposible.

## 2. ESTADO

- Catálogo de niveles y perfiles: decidido (sección 3).
- Matriz de permisos por módulo: decidida (sección 3 bis). Las excepciones por pantalla las define la especificación de cada línea (decisión 21).
- Flujo de alta, cambio y baja de usuarios: decidido (sección 3 ter).
- Consulta de documentos por la Persona Trabajadora sin correo y sin descarga, y forma de acreditar el acceso: decididas (sección 3 quater); requieren ajustes en la firma electrónica y en la cláusula VIGÉSIMA SEGUNDA (sección 4).
- Activación, suspensión y cancelación de líneas por cliente: decididas (sección 3 quinquies).
- Acceso pericial: aprobado (sección 3 sexies).
- Casos reales del 04/12/2026: decididos (sección 3 septies).
- Muro, bandeja de entrada y entrevista inicial: decididos (sección 3 octies).
- NOM-035 (encargos de Axia NOMs): decididos (sección 3 nonies).
- Verificación normativa: hecha con Código de Comercio, LFPDPPP 2025 y LFT (sección 4 bis). La NOM-035-STPS-2018 no se ha verificado en esta conversación.
- Todas las aprobaciones son provisionales hasta la revisión final.

Estados: **aprobada** (el usuario la aprobó expresamente), **provisional** (decidida en conversación; el usuario no objetó la regla propuesta), **propuesta** (planteada en esta conversación, sin decisión del usuario), **de la línea** (regla aprobada por el usuario en el proyecto de otra línea Axia y que la plataforma incorpora).

## 3. DECISIONES VIGENTES

1. **(02/12, aprobada) Niveles.**
   - Nivel 0: Administración AEXIS.
   - Nivel 1: Consultoría AEXIS.
   - Nivel 2: la Empresa, con los perfiles Administrador de la Empresa, Recursos Humanos, perfil configurable, funciones y Trabajador.
   - El nivel indica quién administra a quién.
2. **(02/12, aprobada) Administración AEXIS.**
   - Funciones: parámetros globales, alta de clientes, activación de líneas, asignación de consultoría y recuperación del acceso del Administrador de la Empresa.
   - Ve los datos de los clientes, incluidos los sensibles.
   - (Provisional) Con los mismos candados que consultoría (decisión 4).
   - (De la línea, 05/12, encargo de Axia NOMs «Usuario maestro de AEXIS») Incluye además: seguimiento en tiempo real de eventos abiertos, acciones vencidas y periodicidades de todos los clientes y líneas; mantenimiento de los catálogos de plataforma con versión y vigencia (como los de la NOM-035); y asignación de perfiles y consultores por cliente. La carga del membrete de AEXIS es materia de la función «Reglas de pantallas y documentos».
3. **(02/12) Plantillas.**
   - (Aprobada) Administración AEXIS edita plantillas, no documentos de clientes.
   - (Provisional) Regla:
     - Solo Administración AEXIS carga y edita las plantillas de las líneas.
     - Cada cambio crea una versión nueva con fecha de inicio de vigencia, motivo y la revisión de la línea de la que proviene; la versión anterior se conserva.
     - Los documentos ya generados conservan su versión; para usar la nueva se regeneran. Los firmados no cambian.
     - Ni Consultoría ni los usuarios de la Empresa editan plantillas, salvo los ajustes que cada línea permita dentro de su documento (por ejemplo, los ajustes mínimos del RIT).
     - El contenido de la plantilla lo decide la línea; la plataforma controla quién la carga y su versionado.
4. **(02/12, aprobada) Consultoría AEXIS.**
   - Ve todos los módulos, documentos y datos de los clientes que tiene asignados, incluidos los sensibles.
   - Tiene las mismas facultades que el Administrador de la Empresa.
   - (Provisional) Candados:
     - autorización expresa en el contrato de servicios de AEXIS con el cliente;
     - actúa siempre con su propio usuario y cada acción queda en bitácora a su nombre y con su perfil, sin modo para entrar como otro usuario;
     - no firma por la Empresa;
     - al terminar su asignación a un cliente pierde el acceso y se cierran sus sesiones.
   - La alternativa de que el Administrador de la Empresa pueda restringir a consultoría se planteó una vez y no se adoptó.
5. **(02/12, aprobada) Recuperación del acceso del Administrador de la Empresa.** AEXIS restablece el acceso, nunca la contraseña.
   - Si el administrador sigue en la Empresa:
     - AEXIS activa la recuperación;
     - el sistema envía un enlace de un solo uso a su correo y celular registrados;
     - el administrador crea su contraseña nueva;
     - se cierran todas sus sesiones.
   - Si ya no está o perdió su correo:
     - el representante legal lo solicita por escrito, firmado con su e.firma;
     - AEXIS da de baja al anterior y da de alta al nuevo con enlace de un solo uso;
     - los permisos otorgados por el anterior siguen vigentes para su revisión.
   - En ambos casos: bitácora de quién lo pidió, quién de AEXIS lo ejecutó y la fecha, y aviso al representante legal.
6. **(02/12, aprobada) Funciones calculadas («Forma A»).**
   - Jefatura (`PERSONA_JEFATURA`), dirección (`DIRECTOR_AREA`), representante legal, firmante de RH (`FIRMANTES_EMPRESA`), integrantes de comisiones mixtas y responsables de NOM no se asignan a mano.
   - Cada una sale del organigrama, de la designación firmada o del acta, y se quita sola cuando ese dato cambia o termina.
   - Se suman a cualquier perfil; por ejemplo, Trabajador + jefatura.
   - (Provisional, 05/12) Las funciones propias de la NOM-035 se rigen igual (decisión 47).
7. **(02/12, aprobada) Trabajador.** Portal de la Persona Trabajadora: solicita, firma, confirma y consulta lo suyo.
8. **(02/12, aprobada) Contador.**
   - No es usuario de la plataforma.
   - Aprueba por correo los cálculos que le correspondan (PTU, aguinaldo) y recibe por correo las alertas de IMSS y nómina.
   - (Aprobada) La aprobación se da con botones en el correo («Aprobar» y «Hacer observaciones»), no respondiendo el correo.
   - (Aprobada) El correo lleva toda la información que el contador necesita para aprobar u observar sin entrar a la plataforma. El riesgo de enviar salarios por correo se explicó una vez y el usuario decidió mantenerlo.
   - (Provisional) Mecanismo:
     - el correo identifica la versión del cálculo (folio y fecha de generación), y la aprobación vale solo para esa versión; si el cálculo cambia, se anula y se envía un correo nuevo;
     - «Hacer observaciones» abre un formulario de texto sin usuario; las observaciones llegan a RH y a consultoría y quedan en la bitácora del cálculo;
     - bitácora con correo, fecha y hora, y versión aprobada u observada;
     - al cambiar el correo del contador, sus botones pendientes dejan de funcionar.
   - Qué pasa si no responde lo decide cada línea.
9. **(02/12, aprobada en su concepto) Perfil configurable.** Se le habilitan y desactivan módulos; por ejemplo, auxiliar de RH, responsable de NOMs, capacitación.
10. **(02/12, aprobada en su concepto) Recursos Humanos.** Perfil con algunas funciones restringidas (decisiones 13 y 24).
11. **(Vigente por la especificación de firma) Firma por la Empresa.** Solo firman el representante legal y los firmantes designados de RH. Ni Administración AEXIS, ni Consultoría, ni el Administrador de la Empresa firman por la Empresa por su perfil.
12. **(02/12, aprobada con cambio) Administrador de la Empresa.**
    - Es uno solo; AEXIS lo crea al contratar. Se descartó exigir dos.
    - Da de alta, cambia y da de baja a los usuarios del cliente, arma los perfiles configurables y decide quién está en `DATOS_SENSIBLES_ACCESO`.
    - Si se pierde su acceso, rige la decisión 5.
    - (Provisional) Cuando un trámite le concierne a él mismo, lo resuelve Consultoría, que tiene sus mismas facultades.
13. **(02/12, aprobada) Recursos Humanos como plantilla fija.** No gestiona usuarios, no ve datos sensibles si no está en la lista y no tramita, autoriza ni valida sus propios eventos ni lo que él mismo capturó.
14. **(02/12, aprobada) Reglas del perfil configurable.**
    - Se arma por módulo y acción: ver, capturar, autorizar o validar, descargar.
    - Solo ofrece módulos de las líneas contratadas; al dar de baja una línea, sus permisos quedan inactivos sin borrarse.
    - Nunca da acceso a datos sensibles.
    - Nadie otorga más de lo que él mismo tiene.
15. **(02/12, aprobada) Un usuario por persona.** Sin cuentas compartidas. Fundamento verificado: art. 90, fracción II, del Código de Comercio; en materia laboral, arts. 776, fracción VIII, y 836-B, incisos b) y d), de la LFT (sección 4 bis).
16. **(02/12, aprobada) Vínculo usuario–Persona Trabajadora.** Si el usuario de la Empresa es trabajador, su usuario se liga a su alta: la baja del módulo 4 le quita el acceso y el sistema impide que tramite sus propios eventos.
17. **(02/12, aprobada) Varios perfiles para una persona.** Permitido, con el candado de que nadie valida lo que él mismo capturó.
19. **(02/12, aprobada) Confirmación del correo del contador.** Al capturar o cambiar CONTADOR_CORREO, el sistema envía un correo de confirmación; mientras el contador no confirme, no se le envía ningún cálculo y RH ve la alerta «Correo del contador sin confirmar».
20. **(02/12, aprobada) El Administrador de la Empresa tiene todo lo de Recursos Humanos**, más usuarios, perfiles configurables y la lista de datos sensibles. Excepciones: los expedientes de denuncia (decisión 37) y los datos individuales de la NOM-035 (decisión 50).
21. **(02/12, aprobada) Permisos por módulo, heredados por pantalla.** El permiso se da por módulo y acción; cada pantalla del módulo lo hereda. Las excepciones (campos sensibles, pasos de autorización) las define la especificación de cada línea.
22. **(02/12, aprobada) Configuración de la empresa y organigrama.**
    - Configuración de la empresa: la edita solo el Administrador de la Empresa (y Consultoría, por la decisión 4). RH la ve.
    - Organigrama: lo editan el Administrador de la Empresa y RH (y Consultoría).
    - Nadie edita el puesto que ocupa ni la línea de jefatura que lo involucra; ese cambio lo hace el Administrador o Consultoría (decisión 24).
    - (Aprobada) Cada cambio del organigrama crea versión y queda en bitácora; los cambios a atributos legales del puesto (clasificación base/confianza, puesto de dirección o especializado, trabajo material, periodicidad de pago, salario base, nivel de acceso a la información, jornada) generan alerta a Consultoría. Los documentos ya generados no cambian; las condiciones de las personas en funciones se modifican por el módulo 5. Se descartó exigir el visto bueno previo de Consultoría.
23. **(02/12, aprobada) Perfil configurable limitado por centro de trabajo.** Se le pueden asignar uno o varios centros del catálogo.
    - (Provisional) El usuario ve las personas cuyo centro de adscripción vigente (PERSONA_CENTRO_HISTORIAL) es uno de sus centros, y los registros propios de esos centros (por ejemplo, los de Axia NOMs). La reasignación temporal no cambia el centro, igual que en el conteo de plantilla.
    - Sin centros asignados, ve todos.
24. **(02/12, aprobada) Ningún usuario de la Empresa genera sus propios documentos de contratación ni modifica sus propias condiciones.**
    - Alcance: el alta y el paquete de contratación de sí mismo, los eventos del módulo 5 sobre sí mismo y la edición del puesto que ocupa en el organigrama. Aplica a RH y a cualquier usuario de la Empresa.
    - Lo hacen Consultoría o el Administrador de la Empresa; si el interesado es el Administrador, solo Consultoría.
    - (Aprobada) Es la excepción sobre su propio expediente; siguen vigentes la decisión 13 y la regla heredada del mapa («nadie autoriza ni firma su propio permiso o documento»): sus permisos, vacaciones y su terminación tampoco los autoriza él.
    - (Aprobada) Control: al dar de alta a un usuario de la Empresa que es o será trabajador, se registra su CURP (USUARIO_CURP), precargada desde su alta si ya existe. El sistema bloquea que ese usuario capture o genere un alta, un evento del módulo 5 o una edición del organigrama sobre la persona con esa TRAB_CURP o sobre su puesto, aunque su alta todavía no exista.

## 3 bis. MATRIZ DE PERMISOS POR MÓDULO (decidida el 02/12/2026; ampliada el 04 y 05/12/2026)

V ver · C capturar · A autorizar o validar · D descargar · — sin acceso. Cada módulo solo aparece si el cliente contrató su línea y está activa; en todos rige que nadie resuelve lo suyo (decisiones 13 y 24). La columna «Trabajador» se rige por la decisión 30: consulta sin descarga. Los expedientes de denuncia se rigen por la decisión 37 y los datos individuales de la NOM-035 por la decisión 50.

| Módulo | Admin. AEXIS | Consultoría | Administrador de la Empresa | RH | Configurable | Trabajador |
|---|---|---|---|---|---|---|
| Parámetros globales y catálogos de plataforma | C | V | V | V | V | — |
| Plantillas | C | — | — | — | — | — |
| Clientes, líneas contratadas, asignación de consultoría | C | V | V | V | — | — |
| Usuarios, perfiles y lista de datos sensibles | Solo recuperación del acceso | C | C | — | — | — |
| Configuración de la empresa | V | C | C | V | Lo habilitado, solo V | — |
| Organigrama | V | C | C | C | Lo habilitado | — |
| Contratación (PAQ) | V | C A D | C D | C D | Lo habilitado | Firma y consulta lo suyo |
| RIT y acta de la CMRIT | V | C D | C D | C D (solo ajustes que permite la línea) | Lo habilitado | Consulta |
| PTU | V | C D | C D | C D | Lo habilitado | Consulta lo suyo |
| Terminación (M4) | V | C A D (visto bueno, rescisiones) | C D | C D | Lo habilitado | Consulta lo suyo |
| Modificación (M5) | V | C A D | C D | C D | Lo habilitado | Confirma (ACT-1) |
| Validación de pagos (M6) y Fonacot (M8) | V | C D | C D | C D | Lo habilitado | — |
| Análisis de jornada (M9) | V | C D | C D | C D | Lo habilitado | «Mis registros» |
| Permisos y vacaciones | V | C A D | C A D | C A D (paso de RH; resuelve las vencidas) | Lo habilitado | Solicita |
| Firma electrónica | V | Envía a firma | Envía a firma | Envía a firma | Lo habilitado | Firma |
| Axia NOMs, Axia CYA, Axia Compliance | V | C A D | C D | C D | Lo habilitado | Lo que defina su línea, sin descarga |
| NOM-035: datos individuales (respuestas, ficha, Guía I, valoración) | V | V | — (solo si es contacto de canalización) | — | Nunca | Los suyos, sin descarga |
| NOM-035: resultados agregados | V | V | V | V | Lo habilitado | — |
| Datos sensibles (otros) | V | V | Solo si está en la lista | Solo si está en la lista | Nunca | Los suyos, sin descarga |
| Bitácora | V | V | V | — | — | — |
| Muro (decisión 43) | V | Publica y modera | Publica y modera | Publica y modera | Si se le habilita | Comenta |
| Bandeja de entrada (decisión 44) | — | Sus pendientes | Sus pendientes | Sus pendientes | Sus pendientes | Bandeja mínima |
| Entrevista inicial (decisión 45) | V | C y valida documentos | C | C (secciones que le correspondan) | — | — |

Funciones (se suman a cualquier perfil): jefatura (decisión 46: autoriza permisos y vacaciones de su equipo y confirma tiempo extra; ve solo la solicitud, las fechas y el saldo de vacaciones; nunca ve salario, contrato, expediente ni datos sensibles; en la NOM-035, decisión 48); dirección (último paso de la cadena, si existe); representante legal (firma con e.firma lo que le toca y las designaciones); firmante de RH (firma los documentos de tipo «RH designado»); integrante de comisión mixta (firma actas y consulta el expediente de su comisión); responsable de NOM (lo que diga su designación en Axia NOMs); funciones de la NOM-035 (decisión 47); el contacto de canalización ve los datos individuales de la NOM-035 (decisión 50).

## 3 ter. FLUJO DE ALTA, CAMBIO Y BAJA DE USUARIOS (decidido el 02/12/2026)

25. **(Aprobada) Alta.**
    - Administración AEXIS crea solo al Administrador de la Empresa y a los usuarios de Consultoría. Los demás usuarios de la Empresa los crean el Administrador o Consultoría.
    - Si el usuario es trabajador de la Empresa, se elige su persona del alta y se precargan nombre, correo, celular y CURP; si su alta aún no existe, se captura su CURP (decisión 24). Si no es trabajador, se capturan nombre, correo y celular.
    - Se elige el perfil y, si es configurable, sus módulos, acciones y centros.
    - El usuario recibe un enlace de un solo uso y crea su contraseña; nadie más la conoce. El enlace vence si no se usa.
    - El portal de la Persona Trabajadora no se da de alta a mano: se crea con su alta, con TRAB_EMAIL, o con la carga de plantilla (decisión 39). La invitación al portal sale cuando la persona tiene algo que hacer en él (decisión 45). Forma de entrada de la Persona Trabajadora: contraseña o código de un solo uso, según las líneas contratadas (decisión 52).
26. **(Descartada por el usuario) Segundo factor.** Todos los usuarios entran solo con contraseña, salvo la entrada con código de un solo uso de la decisión 52.
27. **(Aprobada) Cambio.**
    - El perfil, los módulos, las acciones y los centros los cambian el Administrador o Consultoría. Surte efecto en ese momento; si reduce permisos, se cierran las sesiones abiertas del usuario.
    - Cambio de puesto de un usuario ligado a su alta (evento del módulo 5 vigente): sus funciones se recalculan solas (decisión 6) y su perfil queda suspendido hasta que el Administrador o Consultoría confirme si lo conserva.
28. **(Aprobada) Baja.**
    - Usuario ligado a su alta: en la fecha de efectos de la baja del módulo 4 (BAJA_FECHA) el usuario se desactiva, se cierran sus sesiones y se revocan sus funciones y designaciones. Sus pendientes (por ejemplo, autorizaciones) pasan a RH como vencidas para reasignarlas, con el mecanismo que ya existe en permisos y vacaciones.
    - Usuario no ligado: lo desactivan el Administrador o Consultoría cuando deja de colaborar.
    - Ningún usuario se borra: se desactiva y conserva su nombre y su historial en la bitácora.
29. **(Aprobada) Portal de la Persona Trabajadora después de la baja.** En la fecha de baja deja de tener acceso.

Todas las altas, cambios y bajas quedan en bitácora: quién la hizo, cuándo, qué cambió (antes y después).

## 3 quater. CONSULTA DE DOCUMENTOS POR LA PERSONA TRABAJADORA (decidida el 02 y 03/12/2026)

30. **Documentos sin correo y sin descarga.**
    - (Aprobada) Los documentos de contratación de la Persona Trabajadora no se le envían por correo. Los ve en su usuario, sin poder descargarlos ni hacer capturas de pantalla, con la leyenda «Confidencial».
    - (Aprobada) Aplica solo al perfil Trabajador, a todos los documentos a los que tiene acceso en su portal. Los demás perfiles conservan la descarga de la matriz, «Descargar todos» y la exportación del paquete probatorio.
    - (Aprobada) Se mantiene sin excepciones. Riesgo explicado una vez (art. 24 de la LFT: dos ejemplares, uno en poder de cada parte; pérdida de la copia en poder de la persona como respaldo de integridad; derecho de acceso ARCO). Se descartó la alternativa de entregar una sola vez el ejemplar del contrato. Criterio del usuario: basta con acreditar que la persona tiene acceso al documento. No se vuelve a plantear salvo hecho nuevo.
    - (Aprobada) La leyenda «Confidencial» va como capa en la pantalla, no dentro del PDF firmado, para no alterar su hash.
    - (Provisional, cómo se ejecuta) Visor dentro de la plataforma sin botón de descarga ni de impresión, con marca de agua visible (nombre de quien consulta, fecha y hora, «Confidencial») superpuesta en pantalla. En un navegador no es posible impedir técnicamente una captura de pantalla ni una foto con otro teléfono; la marca de agua la desalienta y permite rastrear una filtración. En la app de la fase 2, Android permite bloquear la captura; iOS solo permite detectarla o dificultarla.
31. **(Aprobada, 03/12/2026) Cómo se acredita el acceso.**
    - Al quedar firmado cada documento, el sistema registra la «puesta a disposición» en el portal (fecha, hora, documento, hash) y la persona la confirma con un clic («Tengo acceso a este documento en mi portal»).
    - La bitácora registra cada consulta del documento por la persona.
    - La cláusula VIGÉSIMA SEGUNDA del contrato **se cambia** (el usuario revirtió el 03/12/2026 la decisión de dejarla como estaba): debe pactar que la entrega de los documentos se hace poniéndolos a disposición de la persona en su portal, para consulta y sin descarga, mientras dure la relación de trabajo. Encargo a Axia RH (sección 4, punto 5).

## 3 quinquies. ACTIVACIÓN DE LÍNEAS POR CLIENTE (decidida el 02/12/2026; ajustes aprobados el 04/12/2026)

32. **(Aprobada) Activación.** Administración AEXIS activa cada línea por cliente con fecha de inicio. Al activarla aparecen sus módulos, los datos que ya existen se usan sin recaptura (decisión heredada del 30/11/2026) y el perfil configurable puede habilitar sus módulos. Queda en bitácora.
33. **(Aprobada) Suspensión (por ejemplo, falta de pago).** La activa Administración AEXIS.
    - La línea queda en «solo consulta»: no se generan documentos nuevos ni se envían a firma; los procesos de firma ya enviados pueden concluir.
    - Los usuarios internos siguen viendo y descargando lo existente.
    - El portal de la Persona Trabajadora sigue mostrando sus documentos (decisión 30: la consulta es la forma de entrega).
    - Las alertas de la línea se detienen y el Administrador de la Empresa y Consultoría reciben un aviso expreso: «La línea [X] está suspendida; no se están emitiendo sus alertas».
    - Al reactivarse, todo vuelve sin pérdida de datos.
34. **(Aprobada) Cancelación.**
    - Plazo de exportación: 15 días (LINEA_EXPORTACION_DIAS).
    - Durante ese plazo se habilita al Administrador de la Empresa una exportación completa de la línea (un ZIP con un PDF por documento y los paquetes probatorios, con su hash, para que la Empresa pueda acreditar después la integridad de lo que conserve). En la NOM-035, sin datos individuales (decisión 49).
    - (Aprobada, 04/12) La exportación incluye, por documento, los datos mínimos para localizarlo (folio, hash, fecha de firma, sistema de origen y custodio), que el art. 836-C, fracción II, de la LFT exige a quien ofrece un documento digital.
    - Se avisa al Administrador por escrito que, al cancelarse, las personas trabajadoras dejan de tener acceso a sus documentos en el portal y que la Empresa debe ponérselos a disposición por otro medio (consecuencia de la decisión 30).
    - (Aprobada, 04/12) El mismo aviso recuerda que la Empresa debe conservar y exhibir en juicio los contratos, nóminas o recibos, controles de asistencia y comprobantes de pago en los plazos del art. 804 de la LFT, y que si no los exhibe se presumen ciertos los hechos de la demanda (art. 805).
    - Vencido el plazo, los datos se devuelven o se eliminan según el contrato de servicios de AEXIS (la LFPDPPP 2025 no regula estas obligaciones de la persona encargada; sección 4 bis), salvo lo que deba conservarse por ley.
35. **(Aprobada) Bitácora.** Toda activación, suspensión, reactivación y cancelación de una línea queda en bitácora con quién, cuándo y motivo.

## 3 sexies. ACCESO PERICIAL (aprobado el 04/12/2026)

36. **(Aprobada) Acceso para el perito o el actuario en un juicio.**
    - Motivo: el art. 836-D, fracción II, de la LFT obliga a quien ofrece un documento digital que tiene en su poder a poner a disposición del perito los medios necesarios para su dictamen, con el apercibimiento de declarar desierta la prueba; el perito debe determinar si el documento está íntegro e inalterado desde que se generó, ubicándolo en tiempo y espacio entre emisor y destinatario (fracción I).
    - El Administrador de la Empresa o Consultoría generan un **paquete pericial** de los documentos ofrecidos (PDF original, hash, sellos, hoja de evidencias, bitácora de firma, puesta a disposición y consultas, versión de plantilla).
    - Si el perito lo pide, un **acceso de consulta pericial**: usuario temporal, solo lectura, limitado a esos documentos y su bitácora, con fecha de vencimiento, sin datos de otras personas y con cada consulta registrada.

## 3 septies. DECISIONES DEL 04/12/2026 SOBRE CASOS REALES

37. **Denuncias.**
    - (Aprobada) Las denuncias van directo a AEXIS. Ni el Administrador de la Empresa ni RH ven los expedientes de denuncia; es una excepción a la decisión 20.
    - (Sustituida el 05/12/2026 por la decisión 50) Los resultados individuales de la NOM-035 ya no los ve el Administrador de la Empresa por su perfil.
    - (Provisional) Si la persona denunciada o denunciante es de AEXIS (por ejemplo, el consultor asignado), el expediente lo atiende otra persona de AEXIS que no esté involucrada.
    - (Provisional) La Empresa recibe de las denuncias solo lo que AEXIS le reporte conforme al procedimiento que defina Axia Compliance. La obligación de implementar el protocolo y atender los casos sigue siendo de la Empresa (art. 132, fracción XXXI, LFT); el contrato de servicios de AEXIS debe regular el canal.
38. **(Aprobada) Una persona en varias empresas.** Un solo usuario por persona, con selector de empresa. Los permisos se dan por empresa: alguien puede ser RH en una empresa y solo Trabajador en otra. Las reglas sobre lo propio (decisiones 13 y 24) se aplican en cada empresa.
39. **(Aprobada) Portal desde la carga de plantilla.** Cuando el cliente no tiene Axia RH y una línea contratada pide que la persona participe (por ejemplo, cuestionarios de la NOM-035 o constancias), el portal se crea desde la carga de plantilla y muestra solo lo de esa línea.
40. **(Aprobada) Externos con función.** El responsable externo de una NOM (u otro externo con función) firma y consulta su designación por un enlace sin usuario, como el contador. La forma de firma la decide la conversación «Firma electrónica». Excepción para quien debe consultar datos de salud: decisión 53.
41. **(Aprobada) Acceso del cliente beneficiario de servicios REPSE.** Se deja para el módulo REPSE.
42. **(Aprobada) Reingreso.** Si la persona vuelve a trabajar en la Empresa, su portal se reactiva y muestra solo los documentos de la nueva relación. Los de la relación anterior los siguen viendo los usuarios internos.
46. **(Aprobada) Qué ve la jefatura de su equipo.** Solo la solicitud, las fechas y el saldo de vacaciones. Nunca salario, contrato, expediente ni datos sensibles.

## 3 octies. FUNCIONES NUEVAS DE LA PLATAFORMA (decididas el 04/12/2026)

El usuario pidió tres funciones nuevas. Se definen aquí sus reglas y permisos; el Cerebro debe registrarlas en el mapa como funciones propias de la plataforma.

43. **Muro de comunicación interna.**
    - (Aprobada) Cada cliente tiene su propio muro; es de la plataforma, no de una línea. RH publica comunicados, fotos de eventos y actividades del mes; las personas trabajadoras comentan y no publican.
    - (Aprobada) El muro es amigable y sin protocolo: no hay comunicados con acuse. El muro no sustituye las notificaciones con efectos legales, que siguen dándose en los módulos de cada línea.
    - (Provisional) Publican y moderan RH, el Administrador de la Empresa, Consultoría y el perfil configurable al que se le habilite el muro. Se puede publicar para toda la Empresa o para uno o varios centros; en un grupo con varias empresas, cada empresa tiene su muro.
    - (Aprobada) Comentarios con nombre visible; se pueden ocultar, pero no se borran: se conservan en bitácora como evidencia.
    - (Aprobada) Fotografías de eventos y actividades: según el usuario, la finalidad ya está contemplada en el aviso de privacidad del primer ingreso. Desde este proyecto no se tiene acceso al texto del aviso de Axia RH para confirmarlo; queda como verificación para Axia RH (sección 4, punto 9).
    - (Provisional) Botón sencillo en la publicación para que la persona pida que se retire una foto en la que aparece (art. 26, LFPDPPP); RH la oculta. Sin casillas ni consentimientos adicionales.
44. **(Aprobada) Bandeja de entrada y acciones rápidas.**
    - Cada línea define sus tipos de pendiente (solicitudes por autorizar, vencidas, documentos por firmar, alertas de vencimiento, observaciones del contador, alertas de cambios en el organigrama, documentos por validar, etc.); la plataforma los reúne en una bandeja por usuario, al estilo de Asana.
    - Cada usuario ve solo los pendientes de lo que su perfil, sus funciones, sus centros y las líneas contratadas le permiten; nunca un pendiente sobre sí mismo (decisiones 13 y 24); sin datos sensibles si no está en la lista.
    - Los botones de acción rápida (contratar, dar de baja, etc.) aparecen solo si el perfil tiene «capturar» en ese módulo y la línea está activa.
    - Cada pendiente tiene estado (pendiente, en proceso, vencido, resuelto), fecha límite y responsable; cuándo llegó y cuándo se atendió queda en bitácora, como evidencia de diligencia.
    - La Persona Trabajadora tiene una bandeja mínima: documentos por firmar, lo que debe confirmar y las respuestas a sus solicitudes.
    - (De la línea) En la NOM-035, la jefatura no tiene lista de pendientes de quién no ha contestado (decisión 48).
45. **(Aprobada) Entrevista inicial del cliente** (antes «diagnóstico inicial»).
    - No es un diagnóstico de cumplimiento: es la entrevista para conocer a la Empresa, con preguntas amigables sobre su jornada, sus puestos, si tiene tabulador, etc. Ahí mismo el cliente sube la plantilla de trabajadores y sus documentos. Es el primer acceso del Administrador de la Empresa.
    - Lo que el sistema extrae de un documento (constancia de situación fiscal, constancia REPSE, poder del representante, etc.) aparece precargado y el cliente lo confirma; queda en bitácora quién confirmó y cuándo.
    - Además de extraer los datos, la entrevista pide siempre los documentos completos.
    - (Aprobada) Los valida Consultoría: cada documento pasa de «Cargado» a «Validado» u «Observado», con el nombre de quien validó y la fecha.
    - (Aprobada) Una línea no genera documentos hasta que la información obligatoria que necesita está confirmada por el cliente y validada por Consultoría.
    - (Aprobada) Cargar la plantilla no envía invitaciones al portal; la invitación sale cuando la persona tiene algo que hacer en él (firma, cuestionario, etc.).
    - (Provisional) Cada documento por validar aparece en la bandeja de Consultoría con fecha límite; el cliente ve su estado («En validación», «Validado», «Observado con comentario»). Un documento observado regresa al cliente para corregirlo o sustituirlo.
    - (Provisional) Solo pregunta lo que piden las líneas contratadas y lo que el sistema no sabe; guarda el avance y se puede retomar. Cada sección la responde quien tiene permiso: la configuración de la empresa, el Administrador (o Consultoría); el organigrama y la plantilla, el Administrador o RH (decisión 22).
    - (Provisional) La carga de plantilla usa el mismo mecanismo que ya existe para Axia NOMs (nómina, cédula del SUA o formato propio) y llena las mismas tablas.
    - Los nombres y validaciones de los datos son del diccionario único (Axia RH); las preguntas de cada sección las aporta cada línea; la plataforma fija el flujo, la carga y la validación de documentos.

## 3 nonies. NOM-035: INTEGRACIÓN DE LOS ENCARGOS DE AXIA NOMs (05/12/2026)

Fuente: `axia-noms/encargos-para-axia-plataforma.md`, encargos del 02/12/2026 «Perfiles: insumo de Axia NOMs para "Usuarios y perfiles"», «Datos sensibles» y «Notificaciones y tareas programadas» (corte de la NOM-035, act. 13). El detalle de la matriz de la línea («NOM-035 – Matriz de permisos por perfil») no está en el conocimiento de este proyecto; se integra con lo que dicen los encargos.

47. **(De la línea) Funciones propias de la NOM-035 como funciones designadas.** Contacto de canalización, responsable de acción, validador de salud y firmante del programa (NOM035_FIRMANTE_PROGRAMA) no son perfiles: son funciones que la Empresa designa por persona en Axia NOMs (NOM035_PERFILES) y que se suman al perfil de la persona, como las demás funciones (decisión 6). Se revocan solas con la baja o el cambio de puesto (decisiones 27 y 28) y quedan en bitácora. Qué hace cada una lo define Axia NOMs.
48. **(De la línea) Jefatura en la NOM-035.** La jefatura solo ve los resultados de su área si se alcanza el mínimo de respuestas que fija Axia NOMs, y no tiene lista de pendientes de quién no ha contestado. Es compatible con la decisión 46 y se aplica también en la bandeja (decisión 44).
49. **(De la línea) Expediente de inspección sin datos individuales.** El expediente de la NOM-035 que se prepara para una inspección no incluye respuestas ni fichas individuales. Esta regla aplica también a la exportación de la línea (decisión 34) y al paquete pericial (decisión 36) cuando se trata de documentos de la NOM-035, salvo que el juicio verse precisamente sobre esos datos y la Empresa decida ofrecerlos.
50. **(Aprobada, 05/12/2026; definitiva: el usuario pidió no volver a plantearla) Quién ve los datos individuales de la NOM-035.** Las respuestas y la ficha individual, el resultado de la Guía I y NOM035_VALORACION solo los ven **AEXIS (Administración y Consultoría) y el contacto de canalización**, como fijó Axia NOMs. El Administrador de la Empresa, RH, la jefatura y los demás perfiles ven solo resultados agregados. Sustituye la decisión 37 del 04/12/2026 en ese punto. Si la Empresa designa al Administrador como contacto de canalización, los ve por esa función, con bitácora.
51. **(De la línea) Bitácora de accesos a datos sensibles inalterable.** Toda consulta de un dato sensible (NOM-035 y demás) queda en una bitácora que nadie puede editar ni borrar, ni siquiera AEXIS. NOM035_BITACORA_ACCESOS es la de la NOM-035; la plataforma la adopta como regla para todo dato sensible.
52. **(Aprobada, 05/12/2026) Entrada de la Persona Trabajadora con código de un solo uso.**
    - Aplica solo cuando el cliente tiene únicamente Axia NOMs (sin Axia RH): la Persona Trabajadora entra a su portal con un código de un solo uso enviado a su correo o celular, sin contraseña.
    - Cuando el cliente tiene Axia RH, la Persona Trabajadora entra con contraseña, como los demás usuarios (decisión 25).
    - (Provisional) Si un cliente que solo tenía Axia NOMs contrata después Axia RH, en su siguiente entrada la persona recibe un enlace de un solo uso para crear su contraseña; desde ahí entra con contraseña. Si el cliente da de baja Axia RH y conserva Axia NOMs, vuelve la entrada con código.
    - Fundamento: el código enviado a su correo o celular es su medio de identificación (art. 90, fracción II, Código de Comercio; art. 836-B, LFT).
53. **(Aprobada, 05/12/2026) Validador de salud y contacto de canalización externos.** Si la Empresa designa como validador de salud o contacto de canalización a una persona externa (por ejemplo, un médico), recibe un usuario temporal de solo lectura, limitado a los datos de la NOM-035 de esa Empresa, con fecha de vencimiento, cada consulta en la bitácora de la decisión 51 y obligación de confidencialidad (art. 20, LFPDPPP) aceptada al primer ingreso. Es la excepción al enlace sin usuario de la decisión 40.

## 4. DECISIONES QUE CAMBIAN EL REGISTRO, EL MAPA O LA BASE COMÚN

1. **Registro, sección 5 (D1 y D5, datos sensibles)** y **mapa, sección 2 (Consultoría AEXIS):** se elimina «consultoría solo si la Empresa la incluye». Consultoría y Administración AEXIS ven los datos sensibles de sus clientes por su perfil (decisiones 2 y 4).
2. **`DATOS_SENSIBLES_ACCESO` deja de ser la única vía de acceso a datos sensibles.** Sigue siendo la lista única de **usuarios de la Empresa** autorizados. AEXIS (administración y consultoría) accede por su perfil. Los datos individuales de la NOM-035 no se rigen por la lista: solo AEXIS y el contacto de canalización (decisión 50).
3. **Contradicción con otra función, no resuelta aquí:** la decisión 18 del corte de «Firma electrónica» (video y resultados de la verificación con INE solo para `DATOS_SENSIBLES_ACCESO`; consultoría, solo si la Empresa la incluye) y la especificación de firma v1.5 quedan en contradicción con las decisiones 2 y 4. Corresponde ajustarlas en la conversación «Firma electrónica» o por nota de Cerebro.
4. **Contradicción con la firma electrónica por la decisión 30, no resuelta aquí:** la decisión 3 del corte de «Firma electrónica» y la especificación v1.5 (sección 2, prueba de integridad) prevén el envío inmediato al correo personal del PDF firmado con su hash. La decisión 30 suprime ese envío y la descarga para la Persona Trabajadora. Hay que ajustar en la conversación «Firma electrónica» la prueba de integridad sin la copia en poder de la persona e incorporar la puesta a disposición con confirmación (decisión 31). Insumo de la LFT para esa conversación (sección 4 bis): el perito del art. 836-D determina la integridad «desde el primer momento» y ubica el documento «en tiempo y espacio entre el emisor y destinatario»; sin copia en poder de la persona, esa prueba descansa solo en los registros de la plataforma, por lo que conviene que esa conversación valore el sello de tiempo o la constancia de conservación (NOM-151) en la prueba de integridad. El paquete probatorio debe incluir los datos de localización del art. 836-C, fracción II. También le corresponde la firma de externos por enlace sin usuario (decisión 40).
5. **Cláusula VIGÉSIMA SEGUNDA del contrato (Axia RH): se cambia** (decisión 31, 03/12/2026). Encargo a Axia RH: pactar la entrega por puesta a disposición en el portal, solo consulta y sin descarga, mientras dure la relación de trabajo, con la confirmación de la persona como acuse; ajustar o retirar PORTAL_DESCARGA (22.4). Apoyo: el art. 90 bis, fracción I, del Código de Comercio presume el origen de un mensaje de datos cuando se aplica el procedimiento acordado previamente con el emisor, y la LFT sigue la misma lógica en el registro electrónico de jornada, que hace prueba plena si se acredita que fue acordado (art. 132, fracción XXXIV, tercer párrafo).
6. **Mapa, sección 2:** jefatura, dirección, representante legal, firmante de RH, integrantes de comisiones, responsables de NOM, funciones de la NOM-035 y usuarios de datos sensibles pasan de «perfiles» a **funciones calculadas o designadas** (decisiones 6 y 47). El Contador pasa a **contacto externo sin usuario** (decisión 8).
7. **Registro, catálogo:** «Usuarios, perfiles, roles y permisos por pantalla» pasa de «Por diseñar» a «Decidida en conversación (corte del 05/12/2026); especificación para programación pendiente». Registrar también el criterio de trabajo de la sección 1 (los encargos de otras líneas ya están aprobados por el usuario).
8. **Mapa, sección 1:** «Usuarios, perfiles y permisos» y «Acceso por producto contratado» pasan a decididos; falta la especificación. Agregar tres funciones nuevas definidas en esta conversación: «Muro de comunicación interna» (decisión 43), «Bandeja de entrada y acciones rápidas» (decisión 44) y «Entrevista inicial del cliente» (decisión 45). **Mapa, sección 4:** encargos 1 y 2 de «Usuarios y perfiles» cumplidos. **Mapa, sección 5:** el reglamento de la LFPDPPP 2025 sigue pendiente de verificar.
9. **Encargos para Axia RH** (`axia-plataforma/encargos-para-axia-rh.md`):
   - registrar CONTADOR_NOMBRE y CONTADOR_CORREO (sección 5);
   - **aviso de privacidad**: no es necesario mencionar a AEXIS ni al contador externo como destinatarios de transferencias, porque actúan por cuenta de la Empresa como personas encargadas (art. 2, fracciones XII y XX, LFPDPPP). Sí conviene que el aviso fije como medio para el derecho de acceso la puesta a disposición en el portal mientras dure la relación de trabajo y, después de la baja, el medio que la Empresa determine (art. 32, LFPDPPP). **Verificar** que el aviso del primer ingreso ya contemple la publicación de fotografías de eventos y actividades en el muro, como indicó el usuario (decisión 43); si no, agregarla;
   - **contradicción con la base común:** `base-comun/arquitectura-y-convenciones.md`, sección 2, dice que la configuración de la empresa y el organigrama los captura Consultoría. Por la decisión 22, la configuración la capturan Consultoría y el Administrador de la Empresa, y el organigrama Consultoría, el Administrador de la Empresa y RH, a través de la entrevista inicial (decisión 45) o de sus pantallas. Pedir al Cerebro de Axia RH que actualice la columna «Quién lo captura» (este proyecto no modifica `base-comun/`). Revisar también `base-comun/contexto.md` («consultoría, que configura la empresa y el organigrama»);
   - para las especificaciones del paquete de contratación y del módulo 5: el bloqueo de la decisión 24 aplica en sus pantallas; la validación compara USUARIO_CURP con TRAB_CURP;
   - cláusula VIGÉSIMA SEGUNDA y PORTAL_DESCARGA (punto 5);
   - observación para el módulo 9: la LFT vigente incorpora la obligación de registrar electrónicamente la jornada y proporcionarla a la autoridad (art. 132, fracción XXXIV, adicionada DOF 01-05-2026), con prueba plena si el registro fue acordado; la STPS fija su ámbito y excepciones. Si el módulo 9 o la cláusula de jornada aún no lo reflejan, corresponde a Axia RH;
   - entrevista inicial (decisión 45): marcar en el diccionario qué variables pueden tomarse de un documento cargado (por ejemplo, de la constancia de situación fiscal), qué documentos respaldan cada grupo de variables y cuáles son obligatorios para que cada documento de Axia RH pueda generarse; redactar con lenguaje amigable las preguntas de sus secciones.
10. **Para Axia Compliance y Axia NOMs (vía Cerebro):** las denuncias van directo a AEXIS (decisión 37). Para Axia NOMs: (a) su regla sobre los datos individuales de la NOM-035 (solo AEXIS y el contacto de canalización) queda adoptada por la plataforma (decisión 50); (b) sus funciones de la NOM-035 se tratan como funciones designadas (decisión 47); (c) sus reglas de jefatura y de expediente de inspección quedan incorporadas (decisiones 48 y 49); (d) la bitácora inalterable se adopta para todo dato sensible (decisión 51); (e) el validador de salud o contacto de canalización externo recibe usuario temporal (decisión 53); (f) la entrada con código de un solo uso aplica cuando el cliente tiene solo Axia NOMs (decisión 52). Ambas líneas aportan las preguntas de sus secciones de la entrevista inicial (decisión 45).
11. **Marcar en `axia-noms/encargos-para-axia-plataforma.md`** (lo hace el Cerebro): «Datos sensibles» atendido (decisiones 50 y 51); «Perfiles: insumo de Axia NOMs» atendido (decisiones 47 a 50 y 53); «Notificaciones y tareas programadas», atendido en lo que toca a los códigos de acceso de un solo uso para personas trabajadoras (decisión 52), lo demás corresponde a la función «Notificaciones»; «Usuario maestro de AEXIS», atendido en lo que toca a perfiles (decisión 2), salvo el membrete, que corresponde a «Reglas de pantallas y documentos». Los demás encargos de Axia NOMs (membrete, gráficas e IA, firma de la comisión, calendario, funciones de la comisión, plan anual, NOM-030) no son de esta función.
12. **Pendiente fuera del proyecto:** contrato de servicios de AEXIS con el cliente, que debe regular, como persona encargada: (a) autorización a Consultoría y Administración AEXIS para acceder a todos los datos, incluidos los sensibles, y ejercer las facultades del Administrador de la Empresa; (b) tratamiento solo por cuenta e instrucciones de la Empresa y medidas de seguridad (art. 18, LFPDPPP); (c) confidencialidad del personal de AEXIS que subsiste al terminar la relación (art. 20, LFPDPPP); (d) suspensión de la línea por falta de pago y sus efectos (decisión 33); (e) exportación en 15 días y devolución o eliminación de datos al cancelar (decisión 34); (f) responsabilidad frente a reclamaciones de las personas titulares (art. 53, LFPDPPP, que alcanza también a la persona encargada); (g) atención de requerimientos de tribunales o autoridades dirigidos a AEXIS como tercero que tiene documentos digitales del cliente (art. 836-D, fracción IV, LFT), con aviso inmediato al cliente; (h) canal de denuncias operado por AEXIS (decisión 37); (i) responsabilidad del cliente por la exactitud de los datos y documentos que entrega y confirma en la entrevista inicial, alcance de la validación de Consultoría (revisión documental, no garantía de veracidad) y plazo de respuesta de Consultoría para validar (decisión 45); (j) acceso exclusivo de AEXIS y del contacto de canalización a los datos individuales de la NOM-035 (decisión 50).
13. **Para la función «Bitácora general»:** registrar las ediciones de plantillas (versión, motivo, revisión de origen, quién la cargó), cada acción de Consultoría y de Administración AEXIS con su perfil, las aprobaciones y observaciones del contador, las recuperaciones de acceso, cada alta, cambio y baja de usuario o permiso (antes y después), cada cambio de la configuración de la empresa y del organigrama (con versión), cada puesta a disposición y cada consulta de un documento por la Persona Trabajadora, cada cambio de estado de una línea, cada acceso pericial, los comentarios ocultos y las fotos retiradas del muro, los pendientes de la bandeja (llegada y atención), las confirmaciones y validaciones de la entrevista inicial y cada entrada con código de un solo uso. La bitácora de accesos a datos sensibles es inalterable (decisión 51).
14. **Para la función «Notificaciones»:** correo al contador con el cálculo completo y botones; correo de confirmación de su dirección; alerta a Consultoría por cambios en atributos legales del puesto; enlace de activación de usuario; aviso de línea suspendida; aviso de cancelación con las advertencias de la decisión 34; invitaciones al portal cuando la persona tenga algo que hacer en él; avisos de documentos validados u observados en la entrevista inicial (decisión 45); códigos de acceso de un solo uso para la Persona Trabajadora de clientes con solo Axia NOMs (decisión 52). Sin envío de documentos de contratación al correo de la Persona Trabajadora (decisión 30).
15. **Para la función «Reglas de pantallas y documentos»:** visor sin descarga con marca de agua y leyenda «Confidencial» como capa en pantalla para el perfil Trabajador (decisión 30).

## 4 bis. VERIFICACIÓN NORMATIVA (03 y 04/12/2026)

Hecha con los textos que entregó el usuario: Código de Comercio (última reforma DOF 14-11-2025), Ley Federal de Protección de Datos Personales en Posesión de los Particulares (nueva ley DOF 20-03-2025; última reforma DOF 14-11-2025) y Ley Federal del Trabajo (última reforma DOF 14-05-2026). La NOM-035-STPS-2018 no se ha verificado en esta conversación; las reglas de las decisiones 47 a 53 se apoyan en los encargos de Axia NOMs y en la LFPDPPP.

**Código de Comercio**
- **Art. 90, fracción II (decisiones 15 y 52):** se presume que un mensaje de datos proviene del emisor si se envió usando sus medios de identificación, como claves o contraseñas.
- **Art. 90 bis, fracción I (decisión 31):** se presume el envío por el emisor cuando se aplicó el procedimiento acordado previamente con él.
- **Art. 93, primer párrafo (decisiones 30 y 31):** la forma escrita se tiene por cumplida con un mensaje de datos si su información se mantiene íntegra y es accesible para su ulterior consulta. Rige en asuntos del orden comercial (art. 89); en materia laboral es argumento de apoyo.
- **Art. 49:** los comerciantes deben conservar por un mínimo de diez años los originales de los mensajes de datos en que consten contratos o compromisos, íntegros e inalterados.
- **Art. 1298-A:** la fuerza probatoria de un mensaje de datos se valora primordialmente por la fiabilidad del método con que se generó, archivó, comunicó o conservó.

**LFPDPPP 2025**
- **Art. 2, fracción VI:** datos sensibles, entre ellos el estado de salud (decisión 50).
- **Art. 2, fracciones XII y XX:** persona encargada es quien trata datos por cuenta del responsable; la comunicación a ella no es transferencia.
- **Art. 8:** datos sensibles con consentimiento expreso y por escrito.
- **Arts. 11 y 15:** el tratamiento se limita a las finalidades del aviso de privacidad; una finalidad distinta requiere nuevo consentimiento.
- **Art. 12:** el tratamiento debe ser el necesario, adecuado y relevante para sus finalidades; para los datos sensibles, el periodo de tratamiento debe limitarse al mínimo indispensable (decisión 50).
- **Art. 18:** medidas de seguridad según el riesgo y la sensibilidad de los datos (decisiones 50 y 51).
- **Art. 20:** confidencialidad de quienes intervienen en el tratamiento, aun después de terminar su relación (decisión 53).
- **Art. 26:** derecho de oposición por causa legítima.
- **Arts. 31 y 32:** respuesta a una solicitud de acceso en 20 días y entrega en los 15 siguientes; la obligación se cumple poniendo los datos a disposición o por el medio que fije el aviso de privacidad.
- **Art. 53:** las personas titulares pueden reclamar indemnización al responsable o a la persona encargada.
- La ley no regula las obligaciones de la persona encargada al terminar el servicio; el transitorio Décimo Segundo ordenó adecuar los reglamentos. No se ha verificado si ya se publicó el nuevo reglamento.

**LFT (última reforma DOF 14-05-2026)**
- **Art. 14:** la beneficiaria de servicios especializados es responsable solidaria si la contratista incumple con sus trabajadores (decisión 41, para el módulo REPSE).
- **Art. 24:** condiciones de trabajo por escrito en al menos dos ejemplares, uno en poder de cada parte (riesgo ya explicado en la decisión 30; no se vuelve a plantear).
- **Art. 132, fracción XXXI:** protocolo para prevenir la discriminación por razones de género y atender casos de violencia y acoso u hostigamiento sexual (decisión 37).
- **Art. 132, fracción XXXIV (adicionada DOF 01-05-2026):** registro electrónico de la jornada; prueba plena si se acredita que fue acordado.
- **Art. 776, fracción VIII:** son admisibles como prueba los sistemas informáticos, el documento digital, la firma electrónica o contraseña.
- **Art. 784:** corresponde a la Empresa probar, entre otros, el contrato, la jornada, el pago de aguinaldo, vacaciones, salario y PTU.
- **Arts. 804 y 805:** conservación y exhibición en juicio de contratos (mientras dure la relación y un año después) y de nóminas o recibos, controles de asistencia y comprobantes de pago (el último año y un año después); si no se exhiben, se presumen ciertos los hechos de la demanda.
- **Art. 836-B:** definiciones de clave de acceso, contraseña, documento digital y firma electrónica (decisión 52).
- **Art. 836-C:** quien ofrece un documento digital debe presentar una impresión o copia y los datos mínimos para localizarlo.
- **Art. 836-D:** desahogo pericial de documentos digitales; obligaciones del oferente, de la contraparte y del tercero que los tenga en su poder.

## 5. VARIABLES Y REGLAS DEL SISTEMA

- CONTADOR_NOMBRE · empresa · Texto · obligatoria si alguna línea contratada pide validación del contador · saludo del correo y nombre en la bitácora. Nueva; no existe en el diccionario.
- CONTADOR_CORREO · empresa · Correo · misma condición; requiere confirmación del contador antes del primer envío; al cambiarlo, los botones pendientes del anterior dejan de funcionar · correos de aprobación y alertas de IMSS y nómina. Nueva; no existe en el diccionario.
- CONTADOR_CORREO_CONFIRMADO · sistema · Sí/No con fecha y hora · se pone en No al cambiar el correo · habilita el envío de cálculos; con No, alerta a RH.
- PTU_CALCULO_VALIDADO y AGUINALDO_VALIDADO · sin cambio de contenido; se marcan con el botón del correo del contador.
- DATOS_SENSIBLES_ACCESO · empresa · cambia su descripción: lista única de usuarios de la Empresa autorizados para datos sensibles; Consultoría y Administración AEXIS acceden por su perfil; los datos individuales de la NOM-035 no se rigen por la lista (decisión 50).
- NOM035_PERFILES, NOM035_FIRMANTE_PROGRAMA, NOM035_VALORACION, NOM035_BITACORA_ACCESOS · de Axia NOMs · la plataforma las usa para calcular funciones (decisión 47), restringir el acceso (decisión 50) y registrar consultas (decisión 51); su definición es de Axia NOMs.
- PORTAL_ACCESO_MODO · calculada, por empresa · «Código de un solo uso» si la empresa tiene activa Axia NOMs y no Axia RH; «Contraseña» si tiene Axia RH · define cómo entra la Persona Trabajadora a su portal; al cambiar de «Código» a «Contraseña», la siguiente entrada envía enlace para crear contraseña (decisión 52). Nueva; no existe en el diccionario.
- USUARIO_EMPRESAS · configuración de la plataforma, por usuario · lista de empresas a las que tiene acceso, con perfil, módulos, acciones y centros por empresa (decisión 38). Nueva; no existe en el diccionario.
- USUARIO_CENTROS · configuración de la plataforma, por usuario y empresa, con perfil configurable · lista de centros del catálogo; vacía = todos · limita personas y registros por centro de adscripción vigente. Nueva; no existe en el diccionario.
- USUARIO_CURP · configuración de la plataforma, por usuario de la Empresa que es o será trabajador · 18 caracteres con dígito verificador; precargada de TRAB_CURP si el alta existe · bloquea la contratación propia y la modificación de sus propias condiciones (decisión 24). Nueva; no existe en el diccionario.
- USUARIO_ESTADO · configuración de la plataforma, por usuario y empresa · Activo · Suspendido (cambio de puesto, decisión 27) · Desactivado (baja, decisión 28); nunca se borra · controla el acceso. Nueva; no existe en el diccionario.
- USUARIO_TEMPORAL_NOM035 · configuración de la plataforma, por persona externa designada en la NOM-035 · empresa, función, fecha de vencimiento, aceptación de confidencialidad con fecha y hora · usuario de solo lectura limitado a los datos de la NOM-035 (decisión 53). Nueva; no existe en el diccionario.
- DOC_PUESTA_DISPOSICION · sistema, por documento · fecha y hora de la puesta a disposición, hash y fecha y hora de la confirmación de la persona · acredita el acceso (decisión 31). Nueva; no existe en el diccionario.
- LINEA_ESTADO · configuración de la plataforma, por empresa y línea · Activa · Suspendida · Cancelada, con fecha y motivo · controla qué se muestra y qué se genera (decisiones 32 a 34). Nueva; no existe en el diccionario.
- LINEA_EXPORTACION_DIAS · configuración de la plataforma · entero; 15 (aprobado por el usuario el 02/12/2026); valor comercial, no legal · plazo de la exportación tras la cancelación. Nueva; no existe en el diccionario.
- ACCESO_PERICIAL · configuración de la plataforma, por acceso · documentos incluidos, nombre del perito y del juicio, fecha de vencimiento, quién lo otorgó · usuario temporal de solo lectura (decisión 36). Nueva; no existe en el diccionario.
- DOC_EMPRESA_ESTADO · sistema, por documento cargado en la entrevista inicial · Cargado · Validado · Observado, con comentario, quién validó y fecha · solo con Validado se habilita la generación de los documentos de la línea que dependen de él (decisión 45). Nueva; no existe en el diccionario.
- PORTAL_DESCARGA · empresa · se ajusta o retira con el cambio de la cláusula VIGÉSIMA SEGUNDA (encargo a Axia RH); la plataforma no habilita descarga al perfil Trabajador (decisión 30).
- Versión de plantilla (sistema): versión, fecha de vigencia, motivo, revisión de origen en la línea y usuario que la cargó. Cada documento generado guarda la versión de plantilla con la que se generó.

## 6. PENDIENTES

1. Especificación para programación de «Usuarios y perfiles» y de las tres funciones nuevas, a partir de este corte (la redacta y entrega el Cerebro en `axia-plataforma/especificaciones/`).
2. Verificar si ya se publicó el reglamento de la LFPDPPP 2025; verificar la NOM-035-STPS-2018 si el usuario la proporciona.
3. Conversación «Firma electrónica»: puntos 3 y 4 de la sección 4.
4. Contrato de servicios de AEXIS con el cliente: sección 4, punto 12.
5. Axia RH: verificar que el aviso del primer ingreso contemple las fotografías del muro (sección 4, punto 9).
