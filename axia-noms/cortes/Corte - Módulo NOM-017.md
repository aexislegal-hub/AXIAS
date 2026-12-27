# Corte - Módulo NOM-017 (27/12/2026, actualización 24)

**Actualización 24 (27/12/2026, Cerebro):** Especificación v1.5, con aprobación final del usuario el 27/12/2026 (PR 221). Atiende el encargo de Axia Compliance del 27/12/2026 (COMP-CN).
- **Decisiones nuevas:** (1) el enlace del contratista sigue activo hasta CT_FIN, solo para actualizar la lista de personal; también puede cargarla quien contrata o RH. (2) El estado de la cláusula se lee por comunicación (COMPLIANCE_CN_CUBRE): una hoja no cubre trabajos distintos. (3) «Ya está en el contrato» abre la confirmación de Axia Compliance. (4) La ronda muestra las medidas abiertas y «Registrar una medida»; nada condiciona detener un trabajo. (5) Los contratistas capturados en Axia Compliance se reutilizan.
- **Decisiones que cambian el registro:** la vigencia del enlace (antes, hasta CT_INICIO).
- **Variables:** ninguna nueva. Lee COMPLIANCE_CN_CUBRE, COMPLIANCE_CN_MEDIDAS y REPSE_CONTRATO_LUGARES.
- **Dependencias:** Axia Plataforma ya registró el enlace hasta CT_FIN (usuarios v1.23, 11) y las variables (diccionario v1.39, 13.10).
- **Pendientes y contradicciones:** ninguno. NOM017-CT no cambia. Lo demás, igual que en la actualización 23.

**Actualización 23 (25/12/2026, Cerebro):** Cotejo literal de los avisos de privacidad con la LFPDPPP (PDF vigente de la Cámara de Diputados; última reforma, DOF 14/11/2025). **Aprobado por el usuario el 25/12/2026 (aprobación final).** Sin variables nuevas; la especificación sigue en v1.4.

| Artículo | Qué dice | Resultado |
|---|---|---|
| 9 | Siete supuestos sin consentimiento; fr. I, que una disposición jurídica lo disponga; fr. IV, relación jurídica entre la persona titular y el responsable | **Precisado.** Visitantes: ninguno aplica, todo va con consentimiento. Contratistas: solo la fr. I, para supervisar y acreditar (RFSST 7, fr. XX y XXI) |
| 14 | Informar, a través del aviso, la existencia y características principales del tratamiento | Coincide. Es, con el 15, la base del aviso a contratistas |
| 15, fr. I, II, V y VI | Identidad y domicilio; datos y cuáles son sensibles; medios ARCO; cómo se comunican los cambios | Coinciden los avisos integrales |
| 15, fr. III | Finalidades, «distinguiendo aquéllas que requieren el consentimiento» | **Faltaba** en los tres avisos. Corregido |
| 15, fr. IV | Medios para limitar «el uso o divulgación» | Decían solo «el uso». Corregido |
| 16, fr. II | Simplificado: al menos las fr. I a IV del 15 y el sitio del integral | **Faltaba** distinguir el consentimiento y la finalidad de acreditar ante la autoridad. Corregido |
| 17 | Si los datos no se obtienen directamente de la persona, darle a conocer «el cambio en el aviso de privacidad» | **Cita corregida:** lo citábamos como base del deber de informar, que es de los arts. 14 y 15. El texto del aviso ya cubre los cambios |
| 7 y 35 (relacionados) | El aviso establece cómo revocar el consentimiento; indica si se acepta la transferencia | **Faltaban** en el de contratistas. Corregidos |

**Nota (23/12/2026, Cerebro):** Decisión del usuario: el cuerpo de los documentos se imprime justificado; los títulos y subtítulos conservan su formato. Quedó en el apartado 0 de la especificación, sin versión nueva y sin cambiar ningún texto. Dependencia: Axia Plataforma, que lo aplica en el generador de documentos.

**Actualización 22 (23/12/2026, Cerebro):** Anexos de diagrama y documentos de referencia, aprobados por el usuario (23/12/2026). NOM017-PU lleva diagrama y referencias después de la firma de la parte A; las fichas, no. La descontaminación aparece en el diagrama solo con NOM017_PU_QUIMICO_BIOLOGICO. Fuentes: títulos y fechas de publicación cotejados en el DOF el 23/12/2026. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026). Sin variables nuevas ni contradicciones; la especificación solo lleva una nota. Lo demás, igual.

**Actualización 21 (23/12/2026, Cerebro):** Nota en la especificación, que sigue en v1.4, por la consulta de Axia Compliance del 22/12/2026 sobre el código de vestimenta. El análisis no fija reglas generales de cabello, vello facial, joyería ni ajuste de respiradores, y la NOM-017-STPS-2024 no las trae (DOF 28/03/2025, revisado el 23/12/2026): las restricciones salen de la ficha de cada equipo y de la hoja de riesgos de la persona. Sin variables nuevas. Lo demás, igual que en la actualización 20.

**Actualización 20 (21/12/2026, Cerebro):** Especificación v1.4, por el encargo de Axia Compliance del 21/12/2026 sobre contratistas. **Aprobada por el usuario el 21/12/2026 (aprobación final).** (1) La cláusula COMP-CN se ofrece al dar de alta al contratista y se muestra si está firmada, sin bloquear; con el contrato de Axia REPSE llega ya firmada. (2) Aviso de privacidad para el personal de contratistas, texto nuevo (3 bis del documento de avisos), que acompaña a la CT; es obligatorio, porque la Empresa recibe sus datos de su patrón. Corrige el criterio anterior, según el cual bastaba el contrato de servicios. Sin variables nuevas ni cambios en los documentos impresos o en la matriz.

Antes: **Actualización 19 (21/12/2026, Cerebro):** Cambio posterior a la aprobación final, encargado por el usuario ese día: el **aviso simplificado de visitantes** agrega el domicilio de la Empresa (PATRON_DOMICILIO). Al revisarlo contra la misma regla, Cerebro agregó también qué datos se tratan y cómo limitar su uso (LFPDPPP, art. 16, fr. II, en relación con el art. 15, fr. I, II y IV). El aviso integral, los demás modelos y la especificación v1.3 no cambian: la especificación remite al documento del aviso y no repite su texto. Sin variables nuevas. Aprobado por el usuario el mismo día, junto con los encargos por el mismo hueco a Axia REPSE, Axia RH y Axia Compliance.

Antes: **Actualización 18 (21/12/2026, Cerebro):** El usuario dio la **aprobación final** a la especificación v1.3, a los modelos y a las decisiones de este módulo. Las marcas «provisional» junto a una aprobación o decisión de este corte son históricas. No cambia ningún contenido.

La actualización 17 sustituyó a la 16 del 19/12/2026. La 17 registra la especificación v1.3, emitida por Cerebro con los encargos de Axia REPSE del 20/12/2026 y las confirmaciones que pedían la NOM-030 v1.2 y la NOM-019 v1.2.

Historial: la 16 sustituyó a la actualización 15 del 18/12/2026 (y esta a la 14 del 06/12/2026). La 16 registra la aprobación de las reglas 12.5 b) y c) por el usuario el 19/12/2026. Atiende los encargos de la revisión del 18/12/2026 (sección D): autorización de descuento (07/12/2026), nota de la corrida 4 (09/12/2026) y catálogo único de proveedores de Axia REPSE (16/12/2026).

1. DOCUMENTO
Módulo NOM-017-STPS-2024: equipo de protección personal. Cubre:
- análisis de riesgos y determinación del EPP;
- selección y certificación;
- entrega y registros;
- procedimientos y fichas;
- comunicación de riesgos;
- contratistas;
- capacitación;
- supervisión y señalización;
- visitantes y emergencias.

Documentos del proyecto:
- «NOM-017 - Diagnóstico y diseño» (decisiones en su apartado 11);
- «NOM-017 - Modelo de análisis de riesgos y determinación del EPP» (NOM017-AR; aprobado, provisional; apartado 0 con la depuración de los formatos del usuario; **18/12/2026: textos de instalación de cliente; inciso h) y apartado 5 alterno aprobados el 19/12/2026**);
- «NOM-017 - Modelo de selección del EPP» (NOM017-SE; aprobado, provisional);
- «NOM-017 - Experiencia en la plataforma» (aprobada, provisional; adaptada el 05/12/2026 a la forma de la corrida 1; **18/12/2026: sin cápsulas y notas de la v1.2**);
- «NOM-017 - Modelo de procedimiento de uso y fichas del EPP» (NOM017-PU; aprobado, provisional);
- «NOM-017 - Modelos de hoja de riesgos y registro de entrega» (NOM017-CR y NOM017-RE; aprobados, provisional; **18/12/2026: autorización de descuento y valor de reposición solo en reutilizables, como texto propio**);
- «NOM-017 - Modelos de contratistas, supervisión y expediente de inspección» (NOM017-CT, NOM017-SV y EXP-017; aprobados, provisional; **18/12/2026: catálogo de Axia REPSE y sin cápsula**);
- **«NOM-017 - Especificación para programación» v1.4 (21/12/2026)**. Sustituye a la v1.3 (21/12/2026, aprobación final), que sustituyó a la v1.2 (18/12/2026; reglas nuevas aprobadas el 19/12/2026), que sustituyó a la v1.1 (aprobada el 06/12/2026, provisional) e incorpora sus notas de Cerebro del 06/12, 07/12 y 09/12/2026;
- «NOM-017 - Aviso de privacidad de visitantes» (aprobado, provisional; ajustado a la estructura del aviso de candidatos de Axia RH; **21/12/2026: el simplificado lleva domicilio, datos tratados y medio para limitar su uso; 3 bis, aviso para el personal de contratistas**);
- «NOM-017 - Revisión de sencillez y flujo» (aprobada, provisional; aplicada en la v1.1).

2. ESTADO
- **Especificación v1.4 emitida el 21/12/2026.** Aprobada por el usuario el 21/12/2026 (aprobación final).
- **Especificación v1.3 emitida y aprobada por el usuario el 21/12/2026; aprobación final el mismo día.** No cambia obligaciones ni documentos impresos.
- Especificación v1.2 emitida el 18/12/2026; sus reglas nuevas, aprobadas por el usuario el 19/12/2026 (provisional); registrada el 19/12/2026. Incorporó:
  - la autorización de descuento en el NOM017-RE (decisión del usuario del 07/12/2026, encargo de Axia RH);
  - las respuestas de Cerebro a la corrida 4 (09/12/2026): A3.1, A3.3, A3.5, N3.6 y N3.1;
  - la carga de la DC-3 por RH sin Axia CYA (corrida 4, sección 2; registro, 07/12/2026);
  - el catálogo único de proveedores de Axia REPSE (D7, 16/12/2026).
- **Reglas 12.5 b) y c) (instalación de cliente) aprobadas por el usuario el 19/12/2026**, revisadas una por una (provisional).
- Lo demás, sin cambio respecto de la actualización 14:
  - P1 a P12 aprobadas (04/12/2026, provisional).
  - Cambios del autodiagnóstico aprobados (04/12/2026).
  - **NOM017-AR, NOM017-SE y la experiencia en la plataforma revisados y aprobados por el usuario el 05/12/2026** (provisional).
  - La experiencia se adaptó el mismo día al encargo del mapa del 05/12/2026 (ruta y pendientes); esa adaptación no cambia el fondo de lo aprobado.
  - **NOM017-PU, NOM017-CR y NOM017-RE aprobados por el usuario el 06/12/2026** (provisional).
  - **NOM017-CT, NOM017-SV y EXP-017 aprobados por el usuario el 06/12/2026** (provisional). Modelo completo.
  - **Especificación para programación v1.1 aprobada por el usuario el 06/12/2026** (provisional hasta la revisión final de la línea). Incorpora la revisión de sencillez y flujo. Sustituida por la v1.2. Incluye la ruta y los tipos de pendiente de la bandeja (encargo del mapa del 05/12/2026).

Fuentes cotejadas literalmente sobre los PDF del usuario:
- NOM-017-STPS-2024, completa (04/12/2026);
- RFSST, arts. 3, fr. XII; 7, fr. X a XII y XX; 8, fr. IV; 51, fr. I a XI;
- LFT, arts. 47, fr. XII; 132, fr. III; 134, fr. II; 135, fr. I; 475 Bis; 488 a 490; 519;
- disposiciones de bipedestación, Tercera y Quinta, fr. VI.

Publicación en el DOF: 28/03/2025, según PLATIICA y SIDOF. Vigor: 28/09/2025.

3. DECISIONES NUEVAS
De la v1.4 (21/12/2026; encargo de Axia Compliance):
- **Cláusula COMP-CN:** tarjeta al dar de alta al contratista, con «Generar la hoja para firma», «Ya está en el contrato» y «Ahora no»; estado a la vista; aviso a quien contrata si falta; no bloquea la CT, el acuse ni el ingreso.
- **Aviso de privacidad para el personal de contratistas:** texto propio, no el de visitantes; se entrega con la CT y se descarga al subir la lista. Sin AVISO_CORREO_DATOS no se abre la carga de la lista; la CT no se detiene.
- **Conservación** de la lista y las constancias del contratista: CONSERVACION_NOM017 desde CT_FIN; con servicios especializados, el expediente del Proveedor de Axia REPSE sigue su plazo.

De la v1.3 (21/12/2026; aprobadas por el usuario, provisionales):
- **Nombres canónicos del catálogo único de proveedores.** Con «Servicios u obras especializadas» se leen REPSE_PROVEEDOR_RAZON_SOCIAL y REPSE_PROVEEDOR_FOLIO; sin Axia REPSE se captura también REPSE_PROVEEDOR_RFC (obligatorio y único). CT_REPSE_FOLIO se elimina; CT_CONTRATISTA_RAZON_SOCIAL queda solo para «Otro contratista».
- **Estado del registro (REPSE_PROVEEDOR_ESTADO): se muestra y avisa, no bloquea (decisión del usuario, 21/12/2026).** No es requisito de la NOM-017; el bloqueo del contrato y del pago es de Axia REPSE. No se imprime en la CT.
- **Enlace al autodiagnóstico REPSE** con la ruta de contratante preseleccionada.
- **Confirmado con la NOM-030 v1.2:** la acción definitiva del uso T se crea en línea en el borrador del programa con ACC_EPP_REF; al concluir, el análisis queda «Por revisar»; al vencer, llega el aviso; el paso 3 lee NOM030_DX_DISPONIBLE por área.
- **Confirmado con la NOM-019 v1.2:** la revalidación se dispara con las medidas CSH_MED_EPP = Sí respondidas «Aceptada» o «Alternativa equivalente».

Aplicadas en la v1.2 (decisiones ya tomadas por el usuario o respuestas de Cerebro; no hacen falta decisiones nuevas para ellas):
- **Autorización de descuento (usuario, 07/12/2026).** En Entrega o Reposición de equipo reutilizable con valor de reposición, el RE ofrece el bloque con firma propia de la Persona Trabajadora, aparte de la de recibido. RE_AUTORIZA_DESCUENTO, Sí/No sin valor por omisión. Sin firma, el equipo se entrega igual y no hay descuento posible por ese registro. En el kiosco, pantalla aparte con «Firmar la autorización» y «No firmar», del mismo peso. El texto del bloque pasa a ser texto propio del modelo NOM017-RE.
- **A3.1.** La fila «Por confirmar si te aplican» depende de que falten preguntas del paso 2. Caso 2 corregido y caso 2 bis.
- **A3.3.** Valor de reposición obligatorio solo en equipo reutilizable; en desechables no se pide ni se imprime. La columna del RE se imprime solo si hay algún reutilizable con valor.
- **A3.5.** «Opera» se abre con la selección firmada (paso 4 c). En la ronda, las personas que todavía no pueden hacer tareas expuestas van aparte y no se marcan solas como excepción.
- **N3.6.** Sin cápsulas: «Mi equipo» muestra las fichas como repaso; «Inspección hoy» sin cápsula. Se retira el encargo de cápsulas a Axia CYA.
- **N3.1 (usuario, 09/12/2026).** Instalación de cliente: solo lo que es por persona; sin pasos 6 y 7; N017-09, 10, 13, 17 y 18 en «No aplica»; existencias para emergencias opcionales; sin PV-017 ni intercambios con la NOM-030 de la instalación (12.5 a).
- **DC-3 sin Axia CYA.** RH la carga en «Tomó su curso»; se registra, no se valida (NOM017_CONSTANCIA_EXTERNA).
- **Axia REPSE (D7, usuario, 16/12/2026).** El contratista de servicios u obras especializadas toma razón social y folio del catálogo único de proveedores de Axia REPSE; sin Axia REPSE, se capturan en la misma tabla sin verificación. La verificación de fondo es de Axia REPSE. Corregida la frase «materia de Axia Compliance», que estaba en el anexo de contratistas (CT-SV-EXP, sección 1), no en el diagnóstico. Las variables CT_* no cambian hasta que Axia REPSE fije los nombres canónicos.

Del usuario (19/12/2026, provisional), revisada regla por regla:
- **12.5 b), aprobada.** Quien analiza y selecciona se precarga con el responsable de la NOM-030 del centro de adscripción de la instalación (CLIENTE_INSTALACION_CENTRO); la recomendación va a ese responsable y a la comisión de ese centro. El paso 3 no espera el diagnóstico de la NOM-030 (no aplica ahí), sino la información de riesgos del cliente o la constancia de que se le pidió por escrito (inciso h del método del AR). La visita sigue siendo necesaria para firmar.
- **12.5 c), aprobada.** En uso transitorio, la medida definitiva es del cliente: en lugar de una acción del programa se registra la medida solicitada y la fecha de la solicitud escrita; apartado 5 alterno del AR.
- Por qué: sin las reglas b) y c), el análisis de una instalación quedaría bloqueado por un diagnóstico y un programa de la NOM-030 que, por decisión del 09/12/2026, no existen para la instalación.

Decisiones anteriores (04 a 06/12/2026; ya registradas, sin cambio):
Del usuario (04/12/2026, provisionales):
- P1 a P12:
  - análisis por puesto y área;
  - «No aplica» solo con análisis firmado;
  - justificación T, C o R, y acción definitiva con T;
  - recomendación del responsable y la comisión, sin veto;
  - catálogo con certificado o ficha;
  - procedimiento con fichas;
  - registro único;
  - expediente único de contratistas;
  - reporte del 6.4;
  - disciplina con prueba previa;
  - conservación ampliada;
  - paquete de nuevo ingreso.
- **Relación con la NOM-030 (C-017-1):** la NOM-030 y la NOM-017 se complementan en los dos sentidos.
- **Registro único de entrega (C-017-2):** hace de resguardo del EPP; **no se cambia el texto del RIT**.
- **Tallas:** se capturan al entregar el equipo.
- **Plazos internos cortos, dentro de lo viable:**
  - NOM017_DIAS_COMUNICACION = 5;
  - NOM017_DIAS_REPORTE = 1;
  - NOM017_FRECUENCIA_SUPERVISION = 7;
  - NOM017_DIAS_RECOMENDACION = 5 (propuesta dentro de ese criterio).
- **Entrega en el alta:** RH ve el paquete en el flujo del alta y ahí se firma lo necesario.
- **Autodiagnóstico:**
  - P21 nueva; P20 se activa también con P21;
  - I-017-1 a peso 3;
  - I-017-2 sustituida;
  - I-017-4 opcional.
- **Interactividad:** el módulo debe ser muy interactivo.

Del usuario (05/12/2026, provisionales):
- **Modelos aprobados:** NOM017-AR (con la depuración de los formatos anteriores: análisis e informe de riesgos), NOM017-SE y «Experiencia en la plataforma».

Adaptación al encargo del mapa del 05/12/2026 (corrida 1 de experiencia):
- **Tarjeta en el tablero.** «Equipo de protección personal · NOM-017». Mientras NOM017_REQUIERE = Por determinar, aparece en la fila «Por confirmar si te aplican».
- **Ruta de doce pasos:** configura; confirma si te aplica; analiza; carga tu equipo; elige; prepara el procedimiento; informa; capacita; entrega; señaliza y prepara visitantes y emergencias; recibe a contratistas; opera.
  - Bloqueos con otras NOMs: el análisis espera el diagnóstico o la visita de la NOM-030; la selección espera el responsable designado (NOM-030). La comisión no bloquea.
- **Bandeja.** Dieciocho tipos de pendiente con destinatario y cierre. El ajuste por características físicas no revela la causa.
- **Semáforo** con estados propios: «No apta para tareas expuestas» en ámbar y «Todavía no aplica: primero elige el equipo» en gris.
- **Figuras como funciones calculadas:** responsable de entrega (por centro), supervisor (por área) y quien realiza el análisis o la selección.
- **Contratistas y visitantes como externos sin usuario.** El contratista acusa y sube constancias por enlace de un solo uso; el «portal del contratista» se sustituye.
- **DOC_MEMBRETE = Empresa** en todos los documentos de la NOM-017. Ninguno lleva el membrete de AEXIS.

Propuestas del modelo NOM017-PU (por revisar):
- dos piezas: procedimiento general y ficha por modelo generada del catálogo; juntas cubren 7.1 a) a p);
- traducción solo publicada con validación humana;
- acuse dentro de la hoja de riesgos de cada persona, sin hoja colectiva;
- bloques químico y biológico condicionales;
- ropa contaminada: lavado en el centro o servicio especializado, nunca en casa;
- reposición sin costo por desgaste, caducidad o vida útil; daño imputable remitido al RIT, sin citar artículos;
- firma solo del representante.

Del usuario (06/12/2026, provisionales): NOM017-PU, NOM017-CR y NOM017-RE aprobados, con sus propuestas (abajo).

Del usuario (06/12/2026, provisionales): **Revisión de sencillez y flujo aprobada** y aplicada en la v1.1:
- ruta de ocho pasos;
- precargas en Configura y un supervisor por centro por omisión (NOM017_SUPERVISOR_MODO);
- preguntas del análisis en lenguaje común, con la parte del cuerpo marcada por el equipo;
- elementos de la selección llenados por el sistema;
- campos obligatorios del catálogo por tipo (EPP_CAMPOS_OBLIGATORIOS en TIPOS_EPP);
- verificaciones de la entrega solo cuando algo cambia;
- el contratista acusa primero y carga su personal después;
- «Todos con su equipo completo» en la ronda;
- textos de pantalla sin juicios sobre la persona;
- regla de lenguaje de pantalla.

No cambian los documentos, las obligaciones ni las variables, salvo las dos nuevas.

Del usuario (06/12/2026, provisionales): NOM017-CT, NOM017-SV y EXP-017 aprobados, con sus propuestas (abajo).
- **Evidencia del 5.9:** la constancia de habilidades laborales (DC-3) es la evidencia aceptable de la capacitación. Se cierra el pendiente.
- **Aviso de privacidad de visitantes:** el usuario pidió redactarlo. Está redactado como propuesta, en dos piezas: aviso simplificado en la pantalla del acceso (art. 16) y aviso integral (art. 15).
  - Registrarse es voluntario y el equipo se presta igual sin registro.
  - Datos mínimos y no sensibles, sin finalidades secundarias.
  - Responsable: la Empresa; la plataforma, como encargada y sin nombre.
  - Se reutiliza AVISO_CORREO_DATOS.
  - **Aprobado** con la condición de basarse en los avisos que ya usamos. Antes de registrarlo se rehízo con la estructura, la redacción y las variables del aviso de candidatos de Axia RH (paquete de contratación, 3.10):
    - plazo de conservación impreso como variable (NOM017_VIS_PLAZO_CONSERVACION);
    - mención de la Secretaría Anticorrupción y Buen Gobierno, como en ese aviso;
    - sin apartado de finalidad voluntaria ni casillas.
- **Firma de la Persona Trabajadora** (decisión del usuario, 06/12/2026):
  - **Trazo en tableta solo en el registro de entrega (NOM017-RE).**
  - **La hoja de riesgos (NOM017-CR) se firma con código de un solo uso, e.firma o en papel impreso**, según FIRMA_MODALIDAD y TIPO_FIRMA. No admite trazo (confirmado por el usuario).
  - Candados de atribución: identificación previa (QR o número de empleado); presencia y firma de quien entrega en el mismo acto; fecha y hora del servidor, hash y bitácora; puesta a disposición en el portal con confirmación.
  - Sin captura de presión ni velocidad del trazo.
  - FES y papel siguen disponibles.
  - Encargo a Axia Plataforma (firma electrónica).

Propuestas de NOM017-CT, NOM017-SV y EXP-017 (aprobadas el 06/12/2026):
- la CT se emite a todo contratista que trabaje dentro del centro (RFSST 7 XX); con servicios u obras especializadas, además cumple el 5.8 y pide el folio REPSE;
- la Empresa comunica riesgos, medidas y equipo de las áreas; el contratista declara los riesgos de sus propios trabajos y el equipo que da a su personal; sus constancias se registran, no se certifican;
- se entregan por omisión el procedimiento con fichas, el RIT de seguridad y el plan de emergencias cuando existan;
- la Empresa puede impedir el ingreso o suspender la actividad de quien no porte el equipo, si lo prevé el contrato (encargo a Axia Compliance);
- la CT la firma por la Empresa quien contrata o RH, y el contratista acusa por enlace;
- el SV es semanal por área; ante un incumplimiento, el sistema determina si la causa es de la persona o de la Empresa y solo ofrece el procedimiento del RIT en el primer caso; lo firma el supervisor;
- EXP-017 es carátula e índice en el orden del 9.3, sin firma, con «Sin evidencia» visible, lista de revisión física y muestra de entrevistas de la Tabla 1 (cifras en NOM017_MUESTREO_ENTREVISTAS).

Propuestas de NOM017-CR y NOM017-RE (aprobadas el 06/12/2026):
- la Persona Trabajadora firma según su FIRMA_MODALIDAD;
- con negativa a firmar: puesta a disposición en el portal (CR), entrega del equipo de todos modos (RE) y dos testigos;
- lectura asistida anotada (BP);
- la CR remite al procedimiento y a las fichas, y la firma abarca los tres;
- la CR dice la fecha de capacitación pendiente y prohíbe la tarea expuesta antes;
- campo nuevo AR_CONSECUENCIA en las filas del análisis: «qué puede pasar», sugerido por catálogo; no se imprime en el AR ni cambia su texto aprobado;
- un solo formato RE para todos los tipos del 5.12, más «devolución»; dotación periódica para desechables;
- valor de reposición precargado del catálogo y obligatorio con RIT (hace de resguardo del art. 44);
- en una reposición se registra el equipo anterior (RIT 45), sin condicionar la entrega;
- verificación de talla y compatibilidad obligatoria para firmar;
- ningún cargo a la persona dentro del registro; el descuento solo por el RIT 46, en Axia RH;
- equivalencias BIEN_* para el formato de daño o pérdida del RIT;
- en el alta, si el puesto no tiene análisis firmado, el bloque queda en «Todavía no aplica» y no detiene el alta.

4. DECISIONES QUE CAMBIAN EL REGISTRO
De la v1.4: secciones 1 y 3.3 ter; mapa, apartados 3 y 6. Encargo de Axia Compliance del 21/12/2026, atendido.

De la v1.3: sección 1 (módulo NOM-017 con v1.3), 3.3 ter y 5; mapa, apartados 3, 4 y 6. Encargos de Axia REPSE del 20/12/2026, atendidos. Aplicado en el repositorio el 21/12/2026.

De la v1.2 (ya registradas):
- Sección 1: módulo NOM-017 «Especificación v1.2 (18/12/2026), aprobada (provisional)».
- Sección 3.3 ter: 19/12/2026, reglas 12.5 b) y c) de instalación de cliente (decisión del usuario).
- Sección 3.3 ter: entradas nuevas con las decisiones aplicadas de la sección 3 de este corte (A3.1, A3.3, A3.5, N3.6, N3.1, DC-3 y Axia REPSE). La 3.3 ter bis (autorización de descuento) queda incorporada a la especificación y al modelo.
- Repositorio: sustituir `especificaciones/NOM-017 - Especificación para programación.md` por la v1.2 y, en `anexos/nom-017/`, los cuatro anexos que cambian (RE, AR, CT-SV-EXP y experiencia). Las notas de Cerebro de la especificación y del anexo RE quedan incorporadas al texto; las de la copia del diagnóstico no cambian. Actualizar el README de anexos (estado «Actualizado con la v1.2»).
- Mapa, apartado 6: encargos de la NOM-017 del 07/12/2026 y del 09/12/2026, atendidos en la v1.2.
- Encargo de Axia REPSE del 16/12/2026 (`axia-repse/encargos-para-axia-noms.md`): atendido en la v1.2 (3.11, 5.6, 8, 13 y 14 de la especificación; anexo CT-SV-EXP). Anotar en el mapa que CT_CONTRATISTA_RAZON_SOCIAL y CT_REPSE_FOLIO pasan a los nombres canónicos de Axia REPSE cuando se fijen.
- Mapa, dependencias de la NOM-017 con Axia CYA: sin cápsulas.

5. VARIABLES
De la v1.3 (sin variables nuevas del módulo): lee REPSE_PROVEEDORES, REPSE_PROVEEDOR_RAZON_SOCIAL, REPSE_PROVEEDOR_RFC, REPSE_PROVEEDOR_FOLIO, REPSE_PROVEEDOR_ESTADO, NOM030_DX_DISPONIBLE, ACC_EPP_REF y CSH_MED_EPP. Se elimina CT_REPSE_FOLIO. Axia REPSE lee NOM017_CONTRATISTA_PERSONAL.

Nuevas de la v1.2 (definición en la especificación, 13.5):
- NOM017_CONSTANCIA_EXTERNA (evento, por persona y tipo de equipo);
- RE_AUTORIZA_DESCUENTO (evento del registro; ya pedida a Axia Plataforma por Cerebro el 07/12/2026);
- NOM017_AR_INFO_CLIENTE, NOM017_AR_INFO_CLIENTE_FECHA y NOM017_AR_INFO_CLIENTE_ARCHIVO (regla b) y AR_T_SOLICITUD_FECHA (regla c), aprobadas el 19/12/2026.

Reutilizadas nuevas: LUGAR_TIPO (plataforma), CLIENTE_RAZON_SOCIAL y CLIENTE_INSTALACION_CENTRO (catálogo de clientes REPSE), catálogo único de proveedores (Axia REPSE). Ninguna variable de empresa, organigrama o alta nueva: no hay encargo a Axia RH.

Cambian: RE_VALOR_REPOSICION (obligatoria solo en reutilizables); CT_CONTRATISTA_RAZON_SOCIAL y CT_REPSE_FOLIO (leídas del catálogo de Axia REPSE con «Servicios u obras especializadas»).

Anteriores, sin cambio:
Definición completa en los apartados de «Impacto en el sistema» de cada documento.

Del diseño:
- NOM017_REQUIERE;
- EPP_CATALOGO;
- NOM017_AR y NOM017_AR_FILA;
- NOM017_AREA_USO_OBLIGATORIO;
- NOM017_SE y NOM017_SE_RECOMENDACION;
- NOM017_PU;
- NOM017_CR;
- EPP_REGISTRO (talla obligatoria en entrega y reposición; estado al entregarse; valor de reposición opcional);
- EPP_TALLA_ULTIMA;
- EPP_AJUSTE_PERSONA (acceso restringido);
- NOM017_EXISTENCIAS;
- NOM017_CT;
- NOM017_SV;
- NOM017_REPORTE;
- NOM017_APTA_EXPUESTA;
- NOM017_CALZADO_PUESTO.

Tabla de plazos:
- PERIODICIDAD_NOM017_REFUERZO_CAP, 24 meses;
- PERIODICIDAD_NOM017_REVISION_AR, 12 meses;
- CONSERVACION_NOM017, 12 meses mínimo;
- VIGENCIA_NOM017_DICTAMEN_UV, 24 meses;
- NOM017_ALERTA_DIAS, 30;
- NOM017_DIAS_COMUNICACION, 5;
- NOM017_DIAS_REPORTE, 1;
- NOM017_FRECUENCIA_SUPERVISION, 7;
- NOM017_DIAS_RECOMENDACION, 5.

Catálogos: REGIONES_ANATOMICAS, TIPOS_EPP, EPP_NO_COMPARTIBLE, NOM_PRODUCTO_EPP y NOM017_AIRE_LIMITES.

Del modelo AR: NOM017_AR_* y AR_* (apartado 5 del modelo).

Del modelo SE: NOM017_SE_*, SE_* y SE_REC_* (apartado 5 del modelo).

Del modelo PU (nuevas, 05/12/2026):
- NOM017_PU_VERSION, NOM017_PU_FECHA, NOM017_PU_IDIOMA y NOM017_PU_IDIOMAS;
- NOM017_PU_TRADUCCION, NOM017_PU_IMPRESO_AREAS y NOM017_PU_MEDIOS_CONSULTA;
- NOM017_PU_QUIMICO_BIOLOGICO, NOM017_PU_BIOLOGICO y NOM017_PU_ROPA_PROTECCION;
- NOM017_PU_LAVADO y NOM017_PU_REMITE_RIT;
- FICHA_ID y FICHA_PUESTOS_AREAS;
- campos nuevos de EPP_CATALOGO: EPP_GRADO, EPP_NO_PROTEGE, EPP_USO, EPP_VERIFICACION, EPP_REVISION_DURANTE_DESPUES, EPP_VIDA_UTIL, EPP_LIMPIEZA, EPP_DESCONTAMINACION, EPP_MANTENIMIENTO_TEXTO, EPP_ALMACENAMIENTO, EPP_REACCIONES, EPP_DISPOSICION, EPP_INDICACION_EMPRESA y EPP_FICHA_CONFIRMADA_FECHA.

De CR y RE (06/12/2026):
- NOM017_CR_VERSION, NOM017_CR_FECHA, CR_AREAS, CR_FICHAS, CR_MEDIOS_REPORTE, CR_CAPACITACION_FECHA y CR_ENTREGO_NOMBRE;
- CR_LECTURA_* y CR_NEGATIVA, CR_NEGATIVA_FECHA, CR_TESTIGO_1 y CR_TESTIGO_2;
- AR_CONSECUENCIA (nueva en NOM017_AR_FILA) y el catálogo CONSECUENCIAS_RIESGO;
- RE_FOLIO, RE_FECHA, RE_TIPO, RE_TIPO_IMPRESO, RE_DOTACION, RE_PERIODO_INICIO, RE_PERIODO_FIN, RE_IDENTIFICACION, RE_TALLA, RE_CANTIDAD, RE_ESTADO, RE_VALOR_REPOSICION, RE_MOTIVO, RE_ANTERIOR_*, RE_VERIF_TALLA, RE_VERIF_COMPATIBLE, RE_RESULTADO, RE_ACCION, RE_REALIZO, RE_DESTINO, RE_DESTINO_EVIDENCIA, RE_RESPONSABLE_NOMBRE, RE_NEGATIVA y RE_TESTIGO_*;
- EPP_AJUSTE y EPP_AJUSTE_DESCRIPCION (de EPP_AJUSTE_PERSONA);
- CENTRO_DOMICILIO_COMPLETO (derivada);
- campos nuevos de EPP_CATALOGO: EPP_VALOR_REPOSICION y EPP_REQUIERE_DEVOLUCION.

De la v1.1 (06/12/2026): NOM017_SUPERVISOR_MODO (configuración NOMs, centro; Centro / Por área; Centro por omisión) y EPP_CAMPOS_OBLIGATORIOS (campo de TIPOS_EPP, por tipo de equipo).

Del aviso de visitantes (06/12/2026): NOM017_VIS_PLAZO_CONSERVACION (derivada), NOM017_AVISO_VIS_VERSION, NOM017_AVISO_VIS_FECHA, NOM017_AVISO_VIS_CONSULTA, campos nuevos de NOM017_VISITANTE (AVISO_VERSION, REGISTRADO) y CONSERVACION_NOM017_VISITANTES (propuesta: 12 meses). Reutiliza PATRON_DOMICILIO, AVISO_CORREO_DATOS y AVISO_URL.

De CT, SV y EXP-017 (06/12/2026):
- CT_TIPO, CT_CONTRATISTA_RAZON_SOCIAL (solo «Otro contratista», v1.3), CT_TRABAJOS, CT_AREAS, CT_INICIO, CT_FIN, CT_FOLIO, CT_FECHA, CT_FICHA_REF, CT_MEDIDAS_ADICIONALES, CT_RIESGO_CONTRATISTA, CT_EPP_CONTRATISTA, CT_DOC_NOMBRE, CT_DOC_VERSION, CT_EMISOR_NOMBRE, CT_REPRESENTANTE_NOMBRE, CT_ACUSE_FECHA, CT_PERSONAL, CT_PERSONA_NOMBRE y CT_PERSONA_CONSTANCIA;
- SV_FOLIO, SV_FECHA, SV_INICIO, SV_TERMINO, SV_AREA, SV_TURNO, SV_RESULTADO, SV_OBSERVACION, SV_CAUSA, SV_CONTRATISTAS, SV_CT_*, SV_ACC_* y SV_SUPERVISOR_NOMBRE;
- EXP017_FECHA, EXP017_DESDE, EXP017_HASTA, EXP_* y los conteos EXP_EXPUESTOS_N, EXP_CR_N y EXP_CAP_N;
- tabla NOM017_MUESTREO_ENTREVISTAS (Tabla 1 del 9.4, con vigencia).

De la experiencia (05/12/2026):
- NOM017_RESP_ENTREGA y NOM017_SUPERVISOR (figuras);
- NOM017_REVISION_PRETURNO y NOM017_CHECK_PRETURNO;
- NOM017_PLANO_CENTRO;
- NOM017_VISITANTES_REGISTRO y NOM017_VISITANTE;
- NOM017_CT_ENLACE (nueva) y NOM017_CONTRATISTA_PERSONAL;
- EPP_FICHA_EXTRACCION;
- NOM017_RUTA_PASO (nueva).

Retirada: el encargo de tallas a Axia RH.

Reutilizadas: PUESTO, AREA, ACTIVIDADES_PRINCIPALES, PUESTO_BIPEDESTACION, CENTRO_NOMBRE, CENTRO_DOMICILIO, PERSONA_CENTRO_HISTORIAL, RESPONSABLES_NOMS, MATRIZ_OBLIGACIONES, CENTRO_RECIBE_CONTRATISTAS, CSH_INTEGRANTES, BIP_*, BIEN_*, DOC_MEMBRETE, EMPRESA_MEMBRETE y DOC_MEMBRETE_VERSION.

6. DEPENDENCIAS (encargos, por conducto del Cerebro)
Cambios de la v1.2:
- **Axia CYA:** se retiran las cápsulas.
- **Axia REPSE:** catálogo único de proveedores con los nombres canónicos de F3 (atendido, 20/12/2026).
- **Axia Plataforma:** la segunda firma de la autorización de descuento ya está en su especificación de firma (nota del 07/12/2026). Sigue pendiente la firma con trazo en tableta.
- **Axia RH:** FD-3 ya lee RE_AUTORIZA_DESCUENTO (RIT, cambio 11; módulo 4, punto 8). Sin encargos nuevos.
- **NOM-030 y NOM-019:** sin encargos nuevos. Por la regla 12.5 b), la NOM-017 lee NOM030_RESPONSABLE y CSH_INTEGRANTES del centro de adscripción de la instalación, sin cambio en esos módulos.

Anteriores, sin cambio salvo lo dicho arriba:
- **Axia RH:**
  - que el alta, el reingreso y el cambio de puesto, área o lugar de prestación avisen a Axia NOMs, para el paquete de P12. RH lo ve y lo firma en el flujo del alta; la entrega se registra en EPP_REGISTRO;
  - idioma de la persona cuando no habla español, opcional en el alta (7.1 y 7.2; lo usa NOM017-PU);
  - sin cambio de texto del RIT. Solo datos: el EPP no se captura en EQUIPO_DESCRIPCION, y el formato de daño o pérdida (FD-5) lee los BIEN_* de EPP_REGISTRO cuando el bien es EPP, con la tabla de equivalencias del modelo RE (sección 9);
  - acta de devolución de la baja (módulo 4): listar el equipo vigente con EPP_REQUIERE_DEVOLUCION = Sí;
  - PERFIL_RIESGOS ligado al análisis vigente.
- **Axia Plataforma:**
  - firmas NOM017-AR, SE, PU, CR, RE y CT, incluida la firma de CR y RE en el flujo del alta;
  - figuras «Responsable de entrega de EPP» y «Supervisor de EPP» como funciones calculadas;
  - tipos de pendiente de la sección 4 de la experiencia;
  - componente de silueta;
  - modo kiosco con QR;
  - carga asistida de fichas y traducción asistida, ambas con validación humana;
  - pantalla de visitantes sin usuario;
  - enlace de un solo uso para contratistas con carga de archivos;
  - plano del centro con áreas que se pueden pulsar;
  - QR del 6.4;
  - captura móvil sin conexión para SV y para la visita;
  - firma de NOM017-SV por el supervisor; descarga de EXP-017 como PDF único con índice o como ZIP;
  - **firma electrónica:** firma con trazo en tableta para la Persona Trabajadora solo en NOM017-RE, con los candados de la sección 3 (nueva; hoy no existe en la especificación de firma).
- **Axia Compliance:** cláusula del contrato de servicios con contratistas: portar el equipo, recibir la CT, dar la lista de su personal y aceptar que se impida el ingreso o se suspenda la actividad de quien no lo porte. **Atendido** (21/12/2026): COMP-CN v1.0.
- **Axia CYA:** curso por tipo de equipo con práctica presencial, constancia de habilidades laborales y refuerzo a 24 meses; cápsulas por tipo de equipo para fichas y «Mi equipo».
- **NOM-019:** tarea «Opinión sobre selección de EPP»; filas PV-017-01 a 10.
- **NOM-030:**
  - origen «Análisis de EPP» en el diagnóstico;
  - acción definitiva con «Transitoria»;
  - lectura de NOM017_CALZADO_PUESTO;
  - evidencia compartida de contratistas (N030-25);
  - bloqueo del paso 3 de la ruta de la NOM-017 por el diagnóstico o la visita.
- **NOM-002:** EPP de brigadas y existencias para emergencias.
- **Autodiagnóstico:** aplicar en la hoja del banco los cambios aprobados.

7. PENDIENTES
- ~~Registro de REPSE_PROVEEDORES en el diccionario~~: hecho (v1.28, 21/12/2026).
- Firma con trazo en tableta en NOM017-RE (Axia Plataforma; mientras tanto, FES o papel).
- ~~Cotejo literal de los arts. 9 y 14 a 17 de la LFPDPPP 2025~~: hecho el 25/12/2026 (act. 23); textos corregidos aprobados por el usuario ese día.
- Estado de la NOM-113 y la NOM-116 en PLATIICA.
- ~~Revisión final de la línea~~: aprobación final del usuario el 21/12/2026.

8. CONTRADICCIONES
- C-017-1 y C-017-2: resueltas y numeradas C25 y C26 por Cerebro.
- Sin contradicciones nuevas en la v1.3 (verificado el 21/12/2026, commit 72711a2). Verificado el 18/12/2026 contra el repositorio (rama main, commit d4065c4): mapa y registro de Axia NOMs, revisiones de las corridas 4 y 5, encargos de Axia RH y Axia REPSE para Axia NOMs, registro y mapa de Axia REPSE, especificación de firma electrónica y usuarios de Axia Plataforma y diccionario de variables (LUGAR_TIPO, CLIENTE_INSTALACION_CENTRO).
