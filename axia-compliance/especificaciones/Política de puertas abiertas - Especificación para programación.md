# AXIA COMPLIANCE — POLÍTICA DE PUERTAS ABIERTAS

**Especificación para programación v1.1** · 26/12/2026 (v1.0.3, v1.0.2 y v1.0.1, 23/12/2026; v1.0, 22/12/2026) · Hilo 13 de Axia Compliance (puertas abiertas)

**Estado.** Aprobada por el usuario el 22/12/2026 («apruebo y autorizo»), con EPA1 a EPA4 (sección 14), los textos de 11.2 y la tabla de marcas (sección 12). Sale del modelo `modelos/Política de puertas abiertas (COMP-PA).md`, cuya v1.1 incorpora los dos ajustes de 11.3. La redactó el hilo 13 y la integró en `especificaciones/` con autorización del Cerebro (PR 149). Las remisiones «COMP-PA x.y» son a la v1.3, que conserva los numerales de la v1.1.

**Cambios de la v1.1 (26/12/2026, Nota de Cerebro; revisión final del usuario, aprobada ese día; PR 208).** Van marcados «(v1.1)». COMP-PA v1.3: negativa a firmar (2.1, 5.3, V4 y V13); quien no puede atender una petición (2.2); reserva del nombre (2.3); denuncia contra quien la escucha, sin clave en su pantalla (2.6 y V14); registro anotado por error (2.5); asuntos sobre Recursos Humanos en la revisión mensual (2.7); eliminación, juicio y autoridad (5.6 y V12); TXT-PA-NOPUEDE, TXT-PA-SENALADO y TXT-PA-SINFIRMA, y ajuste a TXT-PA-DENUNCIA; dos anexos (11.4); tabla de marcas (12); casos 32 a 43. EPA1 a EPA4 no cambian. Análisis: `cortes/Corte - Revisión final de la política de puertas abiertas.md`.

**Cambio de la v1.0.3 (23/12/2026, Nota de Cerebro; respuesta de Axia RH a RH-33 a RH-36 y encargo de Axia NOMs del mismo día).** Van marcados «(v1.0.3)». V3 lee AVISO_PRIVACIDAD_PUBLICACION (1.3, 6, 9.1 y 13.1), y se precisa lo que se expone a la NOM-035 (9.3). Las reglas no cambian.

**Cambio de la v1.0.2 (23/12/2026, Nota de Cerebro; encargo de Axia CYA del mismo día).** Evento hacia Axia CYA para quienes reciben (9.2). Las reglas no cambian.

**Cambio de la v1.0.1 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario).** COMP-PA v1.2, 5.3, ya dice lo que hace la pantalla en 2.6: si la persona señalada es de RH, se avisa a la Dirección. Las reglas no cambian.

**Qué cubre y qué no.**
- **Cubre** lo propio de Axia Compliance:
  - la configuración, generación, firma, publicación y acuse de COMP-PA;
  - la petición de una conversación desde la Plataforma;
  - el registro de los asuntos pendientes, su respuesta y su paso a otro nivel;
  - la revisión mensual de Recursos Humanos y el informe a la Dirección;
  - qué hace la pantalla cuando lo que se cuenta es una denuncia.
- **No cubre:**
  - la recepción y la atención de denuncias: especificación del canal y usuarios, 7.2;
  - el reporte interno de faltas que una jefatura conoce por sí misma y su investigación: especificación de COMP-IN;
  - permisos, vacaciones, aclaraciones de asistencia y revisión de medidas: cada uno tiene su módulo.
- **Lo que el sistema no hace.** No registra las conversaciones que se resuelven al hablar (PA3). No analiza el texto para detectar denuncias: decide quien escucha. No mide cuántas veces habla cada persona. Ninguna pantalla debe sugerir lo contrario.
- **Precedencia.**
  - Accesos, perfiles, firma, bitácora, conservación y notificaciones: Axia Plataforma.
  - Denuncias: especificación del canal. Carátula: `modelos/Carátula de las políticas.md`. Cambios al texto: `Cambios del cliente a las políticas - Regla común.md`.
  - Procedimiento, estados, validaciones y textos de esta política: esta.
  - Si chocan, el programador no elige: reporta a AEXIS. Los choques conocidos están en la sección 16.

**Fuente normativa** (verificada en el corte, II.1, el 22/12/2026).
- NOM-035-STPS-2018, 8.1 c) y 8.2, a) 1, 3 y 4, c) 1 y 3 y h) 1 y 3 (v1.1): comunicación entre supervisores o gerentes y trabajadores. **Ninguna norma obliga a tener esta política ni fija sus plazos:** son compromisos de la Empresa, y las pantallas no los presentan como exigencia legal.
- LFT: arts. 132, frs. VI y XXXI, 133, frs. IV, V, VII, XII, XIII y XVII, 357 y 517, fr. I.
- (v1.1) LFPDPPP: arts. 10 y 36, frs. V y VI. LFPED: arts. 1, fr. I, y 9, fr. XXII Ter.
- RIT de Axia RH v2.5: arts. 4, 38 a 41, 56, 74 y 80 a 85; conductas 21, 43 y 55.

---

## 0. Convenciones

- **Variables.** Las del corte ya están en el diccionario, 13.17; las nuevas, en 13.3. Mientras no se registren, se programan con el nombre propuesto. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas y las notas entre corchetes nunca se imprimen.
- **Días hábiles.** Los de la Empresa (notificaciones, 7.2). El conteo empieza el día hábil siguiente. El plazo vence al terminar el último día.
- **Persona:** quien pide hablar o plantea el asunto. **Quien recibe:** la jefatura, RH o la Dirección que la escucha. **Quien responde:** quien debe dar la respuesta; al inicio es quien recibe.
- **Jefatura inmediata:** PERSONA_JEFATURA de la persona en la fecha de que se trate. **Jefatura superior:** la PERSONA_JEFATURA de esa jefatura; si el puesto está vacante, el siguiente hacia arriba.
- **RH:** usuarios con perfil de Recursos Humanos de la Empresa. **Nunca** Consultoría AEXIS, aunque la apoye.
- **Dirección:** las personas de COMPLIANCE_PA_DIRECCION (13.3). El representante legal, por omisión.
- **Quienes reciben:** toda persona que sea jefatura inmediata de al menos una persona activa o cuyo puesto tenga PUESTO_MANDO = Sí, RH y la Dirección. El sistema calcula la lista cada día; de ella dependen la firma y el curso.
- **Asunto:** un registro de COMPLIANCE_PA_ASUNTO. **Canal:** {{CANAL_DENUNCIAS}}.
- **Arial.** Nada de lo que recibe la Empresa lleva marca AEXIS ni Axia.

---

## 1. Arquitectura

### 1.1 Activación

| Condición | Qué funciona |
|---|---|
| LINEA_ESTADO de Axia Compliance = Activa, CANAL_DENUNCIAS_PLATAFORMA = Sí y COMPLIANCE_PA_ACTIVA = Sí | Todo este bloque |
| Las dos primeras, con COMPLIANCE_PA_ACTIVA = No | Nada, salvo la opción «La recibí de otra persona» del canal, que no depende de esta política |
| LINEA_ESTADO ≠ Activa o CANAL_DENUNCIAS_PLATAFORMA = No | Nada. COMP-PA promete folio, clave y atención independiente (5.2), y solo el canal de la Plataforma los da |

- **Es opcional** (PA1). No cuenta para la alerta del transitorio quinto. No activarla no es un incumplimiento.
- **Al desactivarla:** pide confirmar, avisa a las personas (TXT-PA-FIN), cierra las peticiones y deja terminar los asuntos abiertos con sus plazos. El documento pasa a Sustituida y los registros se conservan hasta su fecha.
- **Si el canal deja de operar,** la política no se desactiva sola: alerta roja a Consultoría y al Administrador. Mientras tanto, el botón de 2.6 muestra el texto vigente de CANAL_DENUNCIAS.

### 1.2 Bloques

1. **Implantación:** configuración, generación, firma, publicación, acuse y capacitación (2.1).
2. **Conversación:** petición desde la Plataforma (2.2).
3. **Asuntos pendientes:** registro, respuesta, ampliación, otro nivel, corrección y retiro (2.3 a 2.5).
4. **Frontera con el canal** (2.6).
5. **Revisión mensual e informe a la Dirección** (2.7).
6. **Cumplimiento:** tablero (8).

### 1.3 Dependencias

| Necesita | De | Si no está |
|---|---|---|
| «La recibí de otra persona» y su constancia | Axia Plataforma: usuarios, 7.2 (9) (atendido, PL-23) | No se publica COMP-PA |
| Entregar la pantalla a la persona para que ella escriba (2.6; EPA4) | Axia Plataforma | Quien recibe registra por ella, o la persona usa el canal desde su teléfono, sin constancia para quien la escuchó |
| Registro de políticas y acuses | Axia RH (RH-25 a, atendido) | El tablero calcula los acuses por su cuenta |
| Aviso de privacidad con la finalidad de puertas abiertas (3 q) | Axia RH (paquete, cambios 43 y 46): AVISO_PRIVACIDAD_PUBLICACION (v1.0.3) | V3: no se abre el registro |
| PERSONA_JEFATURA y PUESTO_MANDO | Axia RH, organigrama | La persona solo ve «Recursos Humanos» y «Dirección»; aviso a RH para completar el organigrama |
| Curso para quienes reciben | Axia CYA (CYA-11) | Fecha capturada, con evidencia cargada |
| Tabla de marcas y «Pedir un cambio» | Axia Plataforma (PL-22) | Solo opciones |

---

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Activa la política. La pantalla muestra TXT-PA-ACTIVAR: los plazos obligan a la Empresa | Administrador de la Empresa, con Consultoría AEXIS | COMPLIANCE_PA_ACTIVA, con fecha y usuario |
| 2 | Configura plazos, espacio de la Dirección, conservación y personas que reciben por la Dirección | Los mismos | Variables |
| 3 | Generación de COMP-PA en Borrador, con la carátula común | Sistema | Borrador |
| 4 | Peticiones de cambio al texto, si las hay (regla común, 4). No detienen la emisión | Administrador o RH; Consultoría | COMPLIANCE_CAMBIO_LISTA |
| 5 | Vigencia (COMPLIANCE_PA_FECHA), resumen del cambio desde la versión 2 y «Revisada» | Administrador de la Empresa | COMPLIANCE_POL_REVISO_* |
| 6 | Firma del representante legal. Si llega después de la vigencia, se pide otra fecha y se regenera | REP_NOMBRE | Firmada por la Empresa |
| 7 | Firma de quienes reciben, o constancia de negativa (v1.1), y su capacitación, **antes** de publicarla al resto (V4) | Quienes reciben; RH, la constancia de negativa | COMPLIANCE_PA_ACUSE; constancia |
| 8 | Publicación en el portal de todas las personas activas, con registro de lectura. Se abren 2.2 a 2.5 | Sistema | Publicada; COMPLIANCE_PA_ACUSE |

- **Altas nuevas:** la política llega con el paquete de bienvenida: por leer o, si la persona va a recibir, por firmar.
- **Quien empieza a recibir** por un cambio de puesto, de perfil o de designación: firma y curso pendientes desde ese día, aunque ya la hubiera leído. Puede recibir desde el primer día: la firma no es condición para escuchar, y sin ella sigue obligada a registrar una denuncia (COMP-PA 9.1). Mientras le falte la firma o el curso, «Mi puerta abierta» muestra TXT-PA-SINFIRMA (v1.1).
- **Negativa a firmar (v1.1; COMP-PA 9.1).** Solo para quienes reciben. RH la registra con fecha y dos testigos, con el bloque común de negativa de Axia RH (RIT, 4.6), y la política queda a disposición de la persona en su portal. Si quien se niega es de RH, la registra otra persona de RH o el Administrador de la Empresa. COMPLIANCE_PA_ACUSE se guarda con tipo «Constancia de negativa» y vale desde su fecha, nunca hacia atrás. No es falta por sí sola. Si la persona firma después, se conservan los dos registros y rige la primera fecha. A quien solo debe leer no se le levanta constancia.
- **Versión nueva** (COMPLIANCE_PA_VERSION + 1). La abre en Borrador un cambio de valor en una variable impresa (DIAS_CITA, DIAS_RESPUESTA, DIRECCION_ESPACIO, MESES_REGISTRO y CANAL_DENUNCIAS) o un cambio de texto aceptado. El sistema llena COMPLIANCE_PA_APARTADOS_CAMBIADOS. Un cambio en COMPLIANCE_PA_DIRECCION no se imprime y no genera versión.
- **Revisión** (COMP-PA 9.3): tarea a Consultoría y al Administrador cuando se deposita un RIT nuevo, cuando cambia COMP-CD o cuando CMP-PA-05 está en rojo dos meses seguidos. Termina en «Sin cambios», con fecha, o en versión nueva.

### 2.2 Pedir una conversación (COMP-PA 2.1 a 2.3)

La persona puede pedirla en persona o por mensaje, sin dejar registro. Desde la Plataforma:

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | «Quiero hablar con…»: elige jefatura inmediata, jefatura superior, RH o Dirección. **No se pregunta el tema ni por qué eligió a esa persona.** Si hay varias personas de RH o de la Dirección, puede elegir a una | Persona | COMPLIANCE_PA_PETICION, Pedida |
| 2 | Quien recibe ve TXT-PA-PETICION y la fecha límite: DIAS_CITA días hábiles | Sistema | — |
| 3 | Propone fecha, hora y forma (En persona · Teléfono · Videollamada), dentro de la jornada de la persona (V6). La persona la acepta o pide otra | Quien recibe | Con fecha |
| 3 bis (v1.1) | Si no puede atender en el plazo, pulsa «No puedo atender a tiempo». No se le pregunta el motivo. La persona recibe TXT-PA-NOPUEDE, con el botón «Elegir a otra persona» | Quien recibe | Sin atender, con la nota «avisó»; en el conteo de RH se separa de las que vencieron sin aviso |
| 4 | Después de hablar, marca «Ya hablamos» y elige: «Quedó resuelto» o «Quedó pendiente una respuesta» (abre 2.3) | Quien recibe; la persona también puede marcar «Ya hablamos» | Atendida |
| 5 | Si vence sin fecha, la persona recibe TXT-PA-SINFECHA, con el botón «Elegir a otra persona» | Sistema | Sin atender |

- **Nadie más ve la petición.** Si la persona eligió a la jefatura superior, a RH o a la Dirección, la jefatura inmediata no recibe ningún aviso.
- **RH ve solo un conteo:** cuántas peticiones dejó sin atender cada persona que recibe, sin decir quién las hizo (EPA3). De las dirigidas a RH, el conteo lo ve la Dirección.
- **Ajuste para comunicarse (v1.1; COMP-PA 2.2):** la petición tiene un campo opcional, «¿Necesitas un ajuste para comunicarte?» (hasta 120 caracteres). No pregunta por la discapacidad ni su causa. Lo ve solo quien recibe y se elimina con la petición.
- La persona puede cancelarla sin explicar.
- La petición se elimina 30 días naturales después de cerrarse. Queda solo el conteo.

### 2.3 Registrar y responder un asunto (COMP-PA 3.2, 3.3 y 6)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | «Registrar un asunto pendiente», el mismo día de la conversación. Antes de escribir ve TXT-PA-ANTES, con dos botones: «Es una posible falta» (2.6) y «Continuar» | Quien recibe | — |
| 2 | Captura persona o personas, fecha de la conversación, tema, «¿Se refiere a Recursos Humanos?», resumen y quién responde | Quien recibe | COMPLIANCE_PA_ASUNTO, Pendiente |
| 3 | La persona lo ve en su portal y recibe TXT-PA-REGISTRADO, con la fecha límite | Sistema | Fecha y hora del aviso |
| 4 | **Ampliar,** si hace falta: una sola vez, antes del vencimiento, con nueva fecha y motivo breve | Quien responde | Ampliado; TXT-PA-AMPLIADO |
| 5 | **Responder:** elige «Sí se hará» (qué y cuándo) · «Se hará en parte» (qué, cuándo y por qué no lo demás) · «No es posible» (por qué) · «Se atiende por otro trámite» (cuál) | Quien responde | Respondido; TXT-PA-RESPUESTA |

- **Registro tardío:** se acepta y queda «Registrado después», con la fecha real. El plazo cuenta desde la conversación.
- **Responde otra área:** quien recibió sigue a cargo de la respuesta (COMP-PA 3.2). Puede pedir información a otra jefatura desde el asunto; antes de enviarla, la pantalla recuerda decir a la persona qué se va a comentar (3.5) y pregunta «¿La persona acepta que se mencione su nombre?»; con No, la pregunta sale sin el nombre (v1.1). Esa jefatura ve solo la pregunta que se le hace, no el asunto.
- **Asunto de varias personas** (2.5): cada una ve el mismo registro. No se registra a quien no quiso aparecer ni se anota cuántas eran.
- **Quien responde se ausenta, cambia de puesto o causa baja:** el asunto pasa a su jefatura o, si era de RH o de la Dirección, a otra persona de la misma lista. La fecha no cambia, y la persona recibe el nombre de quien responderá. Si la nueva persona es alguien a quien el asunto se refiere, RH la cambia.
- **La persona causa baja:** el asunto se cierra como «Cerrado por baja» y empieza su conservación.

### 2.4 Llevar el asunto a otro nivel (COMP-PA 3.4; EPA2)

La persona pulsa «Llevar a otro nivel» desde un asunto Vencido, Respondido o Pendiente, o desde «Mi asunto no aparece aquí».

| Desde | Qué captura | Qué ve el nuevo nivel |
|---|---|---|
| Un asunto registrado | Nada; puede agregar un comentario de hasta 300 caracteres | El asunto y su respuesta |
| «Mi asunto no aparece aquí» | Con quién habló, fecha aproximada, tema y resumen. Antes ve TXT-PA-ANTES-PERSONA, con el enlace al canal | El asunto que ella escribió, marcado «Lo registró la persona» |

- Elige entre los niveles que falten: jefatura superior, RH o Dirección. El plazo es otra vez DIAS_RESPUESTA, desde el día siguiente a que lo lleva.
- El asunto anterior queda «En otro nivel». Quien lo tenía ve ese estado, sin el comentario.
- **Con la respuesta de la Dirección termina** (Concluido) y el botón desaparece. La pantalla muestra TXT-PA-ULTIMA, que recuerda las otras vías.
- Si una misma persona ocupa varios niveles, por ejemplo en una empresa pequeña, solo se ofrece una vez. Si solo queda la Dirección y ya respondió, el asunto está concluido.
- No hay fecha límite para llevarlo a otro nivel mientras el registro exista.

### 2.5 Corregir o retirar un registro (COMP-PA 6.1 y 6.2)

- **Corregir.** La persona pulsa «Pedir una corrección» y dice qué cambiar. Quien responde corrige o explica por qué no, en 5 días hábiles. La versión anterior del texto no se conserva; la bitácora guarda que hubo una corrección, quién la hizo y cuándo.
- **Retirar.** Lo pide la persona, cuando ya no quiere seguir, o lo hace quien responde o RH, cuando el asunto no debía estar ahí. **El motivo no se pregunta ni se guarda.** El sistema borra tema, resumen y respuesta, y deja «Retirado», con fecha. Si no lo retiró la persona, ella recibe TXT-PA-RETIRADO.
- **Si lo escrito resulta una denuncia,** primero se registra en el canal (2.6), ese mismo día, y después se retira (COMP-PA 6.2). El estado es el mismo de cualquier retiro, para que nadie sepa por aquí que hubo una denuncia.

### 2.6 Cuando lo que se cuenta es una denuncia (COMP-PA 5)

El botón «Es una posible falta» está en la pantalla de inicio de quienes reciben, en 2.2 y en 2.3.

| Paso | Qué pasa |
|---|---|
| 1 | Muestra TXT-PA-DENUNCIA: los pasos de COMP-PA 5.2 en cuatro renglones |
| 2 | Pregunta «¿Quién va a escribir?»: **«La persona, ahora»** (EPA4) o «Yo, por ella» |
| 3a | **«La persona, ahora»:** muestra TXT-PA-ENTREGA. Después, la pantalla cambia al formulario del canal, sin menú ni datos de la sesión, y quien recibe entrega el equipo. Al enviar, la persona ve su folio y, si no se identificó, su clave. Después la pantalla se bloquea: quien recibe vuelve a entrar con su contraseña y no ve lo escrito |
| 3b | **«Yo, por ella»:** abre «La recibí de otra persona» (usuarios, 7.2 (9)), con sus reglas. Antes pregunta «¿Los hechos te señalan a ti?» (COMPLIANCE_QUEJA_REGISTRA_SENALADO) (v1.1) |
| 3c (v1.1) | **Con Sí:** muestra TXT-PA-SENALADO y ofrece primero «La persona, ahora» y «Que la reciba alguien más». Si aun así registra quien escuchó, al enviar ve **solo el folio, nunca la clave** (V14), y la Unidad de Atención recibe el dato «La registró la persona señalada». Ese dato solo lo ve ella |
| 4 | En los dos casos, quien recibe obtiene su constancia: nombre, fecha, hora y huella, sin categoría, nombres ni hechos (COMPLIANCE_QUEJA_CONSTANCIA), con TXT-PA-CONSTANCIA |
| 5 | **Solo con un RIT anterior** (5.4), después de la constancia: TXT-PA-RIT-ANTERIOR, con el enlace a «Reportar una posible falta» (especificación de COMP-IN, 2.2) |

- **El folio se entrega siempre;** la clave, solo si la persona no dio su nombre y quien captura no es la persona señalada (v1.1; COMP-PA 5.2 c y e).
- **Temas mezclados (v1.1; COMP-PA 5.4).** Después de la constancia, el botón «Registrar otro asunto de la misma conversación» abre 2.3. El asunto no guarda ninguna relación con el folio.
- **Aquí no queda nada.** Ni COMPLIANCE_PA_ASUNTO, ni COMPLIANCE_PA_PETICION, ni la bitácora que ve la Empresa indican que se abrió el canal. La petición de 2.2 se cierra como cualquier otra: «Ya hablamos».
- **Con el RIT v2.3 o posterior depositado, el registro en el canal basta** para el art. 81.1. No se muestra ningún otro reporte.
- **Faltas que la jefatura conoce por sí misma,** porque las vio o las encontró en un registro: no son de esta política. Van por «Reportar una posible falta».
- **Peligro** (5.3): la pantalla muestra primero «¿Alguien está en peligro ahora?», con los teléfonos de emergencia y el contacto de RH. No obliga a contestar. Si la persona señalada es de RH, se avisa a la Dirección.

### 2.7 Revisión mensual e informe (COMP-PA 8.2 y 8.3)

El primer día hábil del mes:

| Para | Qué recibe | Qué hace |
|---|---|---|
| RH | Asuntos vencidos, con quién debe responder; peticiones sin atender por persona que recibe, en conteo; temas que se repiten por área (5.5) | Pide la respuesta que falte con un botón (TXT-PA-PEDIR), agrega recomendaciones y pulsa «Enviar a la Dirección». Vence a los 5 días hábiles |
| Dirección | El informe sin nombres: temas que se repiten, porcentaje respondido en plazo y vencidos por área; y, aparte, los asuntos vencidos que se refieren a RH, que RH no ve y que la Dirección revisa (COMP-PA 8.3) | Decide por tema: «Se adopta una mejora» (cuál, responsable y fecha) o «Sin cambios», con su razón. Vence a los 10 días hábiles |

- Un mes sin asuntos ni peticiones no genera tarea.
- La decisión de la Dirección queda en COMPLIANCE_PA_INFORME. El sistema propone publicarla al área, sin decir de dónde salió la idea. Publicarla es voluntario.

---

## 3. Pantallas

### 3.1 «Puertas abiertas» (Consultoría AEXIS y Administrador de la Empresa)
Configuración, con lo que activa cada valor; estado del documento; vista previa; «Pedir un cambio» junto a cada numeral. Ayudas:
- **Plazos:** «La ley no los fija. Son un compromiso de la Empresa: elige los que puedas cumplir.»
- **Espacio de la Dirección:** «Ejemplo: el primer martes de cada mes, de 9:00 a 11:00, en la oficina de la Dirección. Escríbelo solo si se va a cumplir.»
- **Quién recibe por la Dirección:** «De una a tres personas que puedan decidir. Si dejas al representante legal, recibirá todas las peticiones.»

### 3.2 «Mi puerta abierta» (quienes reciben)
Peticiones por atender, asuntos por responder en orden de vencimiento, botones «Registrar un asunto pendiente» y «Es una posible falta», y sus constancias del canal. Todo cabe en un teléfono.

### 3.3 «Puertas abiertas» (RH)
Asuntos de la Empresa por estado y vencimiento. La lista muestra fecha, área, tema y quién responde. El nombre de la persona y el resumen aparecen al abrir el asunto, y esa consulta queda en la bitácora. Revisión del mes.

### 3.4 «Puertas abiertas» (Dirección)
Sus peticiones y asuntos, los vencidos que se refieren a RH y el informe mensual.

### 3.5 Portal de la Persona Trabajadora: «Hablar con alguien»
Tres opciones, en este orden y con el mismo tamaño: «Quiero hablar con…» (2.2), «Mis asuntos» (2.3 a 2.5) y «Quiero denunciar algo o prefiero que sea confidencial», que lleva al canal. Al final, la política. La persona nunca tiene que decidir sola si lo suyo es una denuncia: la ayuda dice «Si dudas, usa el canal».

---

## 4. Estados

| Registro | Estados |
|---|---|
| COMP-PA | Borrador → Revisada → Firmada por la Empresa → En firma de quienes reciben → Publicada → Sustituida |
| COMPLIANCE_PA_PETICION | Pedida → Con fecha → Atendida · Sin atender · Cancelada |
| COMPLIANCE_PA_ASUNTO | Pendiente → Ampliado → Respondido · Vencido (sigue abierto hasta responderse) · En otro nivel · Concluido (respondió la Dirección) · Retirado · Cerrado por baja |
| COMPLIANCE_PA_INFORME | En revisión de RH → Con la Dirección → Cerrado |

Color: ámbar desde dos días hábiles antes del vencimiento; rojo, vencido; gris, Retirado y Cerrado por baja; verde, Respondido y Concluido.

---

## 5. Reglas de cálculo

### 5.1 Fechas
- **Límite de la conversación** = fecha de la petición + COMPLIANCE_PA_DIAS_CITA días hábiles.
- **Límite de la respuesta** = fecha de la conversación + COMPLIANCE_PA_DIAS_RESPUESTA días hábiles.
- **Ampliación:** la nueva fecha no puede pasar de otro plazo igual, contado desde el límite original.
- **Otro nivel:** plazo completo desde la fecha en que la persona lo lleva. Admite su propia ampliación, una vez.
- Un cambio de configuración no mueve las fechas ya calculadas.

### 5.2 Niveles que se ofrecen
Se ofrecen los cuatro, sin quien coincida con la propia persona ni niveles repetidos. Si la persona es jefatura, su jefatura inmediata es la de su puesto. Si es de RH, «Recursos Humanos» muestra solo a otras personas de RH. Si es la única persona de la Dirección, no puede plantear asuntos; sí recibe.

### 5.3 Acuse
- **Firman** quienes reciben; **leen** las demás (PA4).
- **(v1.1; COMP-PA 9.1)** Pide firma nueva a quienes reciben, y lectura a las demás, la versión que cambie los apartados 3, 5 o 7 o que agregue una obligación. Las demás se avisan, y el aviso pide lectura a todas; entre ellas, las que solo cambien el plazo de 2.3, el 2.4 o los meses de 6.3. Un cambio solo en los anexos o en la razón social se avisa y no pide firma ni lectura (carátula, 3.13 y 4.5). Si el cambio está en otro apartado, Consultoría contesta «¿Agrega una obligación para quienes reciben?».
- Una regla propia de la Empresa que imponga una obligación nueva pide firma a quienes obliga (regla común, 6.5).
- (v1.1) La constancia de negativa cuenta como la firma, desde su fecha. En pantallas, tablero y exportaciones nunca aparece como firma.
- COMPLIANCE_PA_ACUSE_VIGENTE(persona, apartado) = Sí si tiene el acuse que le corresponde en la versión vigente, o en una anterior cuando ese apartado no cambió. Lo usa la conducta 21, en la fecha de los hechos.
- **A quién le es exigible:** los plazos, el registro y los pasos de 5.2 solo a quienes reciben, con firma o constancia de negativa. El deber de registrar una denuncia existe aun sin acuse, porque viene del RIT (art. 81.1) y de COMP-CD 3; su falta se atiende por la conducta 43 si los hechos son graves, no por la 21 (v1.1). A una persona con solo registro de lectura no se le ofrece la conducta 21 por no usar la política: usarla es voluntario.

### 5.4 Con un RIT anterior
RIT anterior = el RIT vigente está depositado y se generó con RIT_MODELO_VERSION menor que 2.3. Si no hay RIT de Axia RH en el sistema, Consultoría contesta una vez «¿El reglamento pide a la jefatura reportar también a Recursos Humanos lo que ya registró en el canal?» (COMPLIANCE_PA_RIT_DOBLE; Sí equivale a RIT anterior). La condición termina sola con el depósito de una versión posterior. **El texto impreso es el mismo en los dos casos.**

### 5.5 Temas que se repiten
- Un tema se repite cuando tiene **dos o más asuntos** de la misma área en los tres meses anteriores. Los que no se repiten suman en «Otros», sin nombre del tema.
- **Área de menos de cinco personas activas:** se cuenta por centro. **Centro de menos de cinco:** por Empresa. **Empresa de menos de cinco:** no hay informe por tema; solo cuántos asuntos hubo y cuántos se respondieron en plazo.
- No cuentan los Retirados. Los asuntos que se refieren a RH no entran al informe que prepara RH.
- El valor de cinco es fijo de la plataforma.

### 5.6 Conservación (TABLA_CONSERVACION)

| Documento o registro | Plazo | Inicio |
|---|---|---|
| COMP-PA y sus acuses | Mientras esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años después | Fecha de sustitución |
| Asuntos | COMPLIANCE_PA_MESES_REGISTRO meses | Última respuesta o cierre. Un asunto Vencido no se elimina hasta responderse o cerrarse |
| Peticiones | 30 días naturales | Cierre |
| Constancia del canal de quien recibió | La del expediente de denuncia, sin mostrar esa relación | La fija la Unidad de Atención |
| Informe mensual, sin nombres | COMPLIANCE_PA_MESES_REGISTRO meses | Fin del mes |

Un juicio, una inspección o una retención detiene la eliminación (bitácora y conservación, 5.4). Terminado el plazo, el sistema elimina el asunto sin pedir confirmación (v1.1; COMP-PA 6.3). Un cambio de COMPLIANCE_PA_MESES_REGISTRO no acorta el plazo de los registros anteriores.

---

## 6. Validaciones

| # | Regla | Efecto |
|---|---|---|
| V1 | COMPLIANCE_PA_ACTIVA = Sí con CANAL_DENUNCIAS_PLATAFORMA = No o CANAL_DENUNCIAS vacío | Bloqueo |
| V2 | Rangos: DIAS_CITA, 1 a 5; DIAS_RESPUESTA, 5 a 15; MESES_REGISTRO, 12 a 36, enteros; DIRECCION_ESPACIO, hasta 120 caracteres; COMPLIANCE_PA_DIRECCION, de 1 a 3 personas activas o el representante legal | Bloqueo al guardar |
| V3 | El aviso de privacidad vigente de la Empresa no incluye la finalidad de puertas abiertas, o no se ha puesto a disposición del personal activo. (v1.0.3) Se lee en AVISO_PRIVACIDAD_PUBLICACION: la versión vigente debe incluir «puertas abiertas» y tener fecha de publicación | No se abren 2.2 a 2.5. La política puede estar en firma |
| V4 | Publicar al resto sin la firma de al menos una persona de RH (si la Empresa la tiene) y una de la Dirección, y del 80 % de las jefaturas | Bloqueo. Quien falte sigue como pendiente. Con otra versión no se repite. La constancia de negativa cuenta (v1.1) |
| V5 | Asunto: persona, fecha no futura, tema, resumen (hasta 300 caracteres), «¿Se refiere a Recursos Humanos?» y quien responde, obligatorios | No se guarda |
| V6 | Fecha de conversación fuera de la jornada de la persona, en su descanso, vacaciones o incapacidad | Advertencia: «Está fuera de su jornada. Elige otra hora». Bloquea en días de vacaciones, incapacidad o descanso, sin decir el motivo de la ausencia |
| V7 | «¿Se refiere a Recursos Humanos?» = Sí | No puede responder alguien de RH; propone a la Dirección. RH no lo ve (EPA1) |
| V8 | Segunda ampliación, ampliación después de vencer o fecha mayor que la de 5.1 | Bloqueo |
| V9 | Respuesta sin texto; «Sí se hará» o «Se hará en parte» sin fecha | No se guarda |
| V10 | Nadie registra, responde ni retira como quien recibe un asunto propio (USUARIO_CURP = TRAB_CURP) | Bloqueo |
| V11 | No se publica COMP-PA sin firma de la Empresa ni con un cambio de texto «Por aceptar» en el borrador | Bloqueo |
| V12 | Exportar asuntos con nombres | Solo RH, o la Dirección en los que se refieren a RH, por requerimiento de autoridad o juicio, con motivo y bitácora |
| V13 (v1.1) | Constancia de negativa sin fecha, con fecha futura, sin archivo o sin dos testigos distintos de la persona y de su jefatura; o para quien no debe firmar | Bloqueo |
| V14 (v1.1) | COMPLIANCE_QUEJA_REGISTRA_SENALADO = Sí | La clave de seguimiento no se muestra, no se imprime ni se envía a quien captura |

No hay una validación que busque palabras como «acoso» en el resumen: daría falsas alarmas y haría creer que el sistema detecta las denuncias.

---

## 7. Plazos y avisos

| Evento | Aviso a | Cuándo | Contenido |
|---|---|---|---|
| Petición nueva | A quien se pidió | Al enviarse | TXT-PA-PETICION |
| Petición por vencer | A quien se pidió | El último día | «Tienes una conversación pendiente de fecha» |
| Petición sin atender | Persona | El día hábil siguiente al límite | TXT-PA-SINFECHA |
| Asunto registrado, ampliado, respondido, reasignado, corregido o retirado | Persona | Al guardarse | El texto de 11.2 |
| Asunto por vencer | Quien responde | 2 días hábiles antes | TXT-PA-PORVENCER |
| Asunto vencido | Quien responde y RH; si se refiere a RH, la Dirección en lugar de RH | El día hábil siguiente al límite; después, cada semana | «Un asunto de puertas abiertas está vencido» |
| Asunto vencido | Persona | El mismo día | TXT-PA-VENCIDO |
| Asunto llevado a otro nivel | Quien recibe | Al enviarse | «Recibiste un asunto que ya pasó por otro nivel» |
| Revisión mensual | RH; después, la Dirección | Primer día hábil del mes; recordatorio a los 3 días hábiles | 2.7 |
| Firma o lectura pendiente | Persona | A los 5 y 10 días naturales; después, cada semana | Recordatorio |

- Todos van dentro del turno de la persona que los recibe. Ninguno es inmediato.
- **Los correos dicen solo que hay algo por ver en la Plataforma.** Nunca mencionan el tema, el resumen, quién pidió hablar ni las palabras «puertas abiertas», «queja» o «denuncia».
- Registrar una denuncia por 2.6 no genera ningún aviso a la Empresa desde este bloque. Los del canal siguen sus reglas.

---

## 8. Tablero de cumplimiento

**Categoría:** «Puertas abiertas». Solo con COMPLIANCE_PA_ACTIVA = Sí; con No, la categoría no aparece y no resta.

| ID | Obligación | Fuente | Cumple con | Regularizable (plan anual) | Referencia |
|---|---|---|---|---|---|
| CMP-PA-01 | Política publicada y actualizada | PA1 [EST] | COMP-PA Publicada; ámbar con borrador pendiente | Sí | 1 mes |
| CMP-PA-02 | Firma de quienes reciben | RIT, art. 4; PA4 [OBL para exigirla] | 100 %, con firma o constancia de negativa, en conteos separados (v1.1); ámbar desde 90 % | Sí | 1 mes |
| CMP-PA-03 | Lectura de las demás personas | RIT, art. 4 [REC] | 100 %; ámbar desde 90 % | Sí | 1 mes |
| CMP-PA-04 | Capacitación de quienes reciben | COMP-PA 9.1 [REC] | 100 % con constancia vigente; ámbar desde 90 % | Sí | 2 meses |
| CMP-PA-05 | Asuntos respondidos | COMP-PA 3 [EST] | Ninguno vencido; ámbar con vencidos de hasta 5 días hábiles; rojo con más | No (operativa) | — |
| CMP-PA-06 | Revisión mensual | COMP-PA 8.2 y 8.3 [EST] | La del mes, cerrada por RH y la Dirección en plazo | No (operativa) | — |

- El tablero muestra conteos, nunca nombres ni temas.
- **NOM-035:** con CMP-PA-01, 02 y 05 en verde, la política, los acuses y el conteo mensual por tema se ofrecen como evidencia de 8.1 c) y 8.2 (9.3). No sustituyen el mecanismo de quejas del 8.1 b).

---

## 9. Integraciones

### 9.1 Axia RH
- **Registro de políticas:** COMP-PA con versión, fecha, tipo de acuse y acuses. Le entrega la lista de quienes deben firmar, por persona y al día (COMPLIANCE_PA_RECIBE).
- **Conducta 21:** solo a quien recibe y firmó el apartado incumplido, o tiene constancia de negativa anterior a los hechos (5.3; v1.1). Negarse a firmar no la activa. La fuente de la prueba es el registro de RH, sin el resumen del asunto.
- **Conducta 43:** no cambia. Quien registró en el canal lo que le contaron cumplió; su prueba es la constancia de 2.6, que ella misma presenta si se le reclama. RH no puede buscar constancias.
- **Lee:** PERSONA_JEFATURA, PUESTO_MANDO, AREA, JORNADA_ID, ausencias (solo «no disponible»), BAJA_FECHA, RIT_ESTADO, RIT_MODELO_VERSION, RIT_FECHA_DEPOSITO y AVISO_PRIVACIDAD_PUBLICACION (v1.0.3).
- **No escribe** en el expediente laboral ni en el disciplinario.

### 9.2 Axia CYA (CYA-11)

| Curso | Destinatarios | Se repite |
|---|---|---|
| Recibir y responder; reconocer una denuncia (unido al de recepción de denuncias del canal) | Quienes reciben | Versión que cambie los apartados 3 o 5 |

- Se dispara al publicar la política y al entrar en COMPLIANCE_PA_RECIBE. Se lee POLCAP_VIGENCIA_ESTADO: Vigente o Por vencer = con capacitación. La falta de constancia avisa y no bloquea.
- **Contenido (v1.1, CYA-37):** qué no es una denuncia (5.1); qué hacer si los hechos señalan a quien escucha (5.2 e); el nombre de la persona se menciona solo si ella acepta (3.5); lo que se anotó por error se pasa al canal y se borra. Cambian los apartados 3 y 5: versión nueva del curso.
- **Ajuste al contenido de CYA-11:** ya no se enseña el doble reporte del 5.3 de la v1.0; se agrega el paso «La persona, ahora».
- **Nota de Cerebro (v1.0.2, 23/12/2026; `axia-compliance/cortes/Corte - Encargo de Axia CYA del 23-12-2026 (preguntas y eventos).md`, CB1 y CB3).** Se publica COMPLIANCE_EVENTO_FUNCION_INICIO (persona, fecha y función «recibe por puertas abiertas») al enviar la política a firma de quienes reciben (2.1, paso 7), antes de publicarla al resto, y después cuando una persona entra en COMPLIANCE_PA_RECIBE. Se publica un solo evento aunque la persona reciba por más de una razón. COMPLIANCE_EVENTO_FUNCION_FIN se publica cuando ya no queda ninguna, o si la Empresa desactiva la política. Las preguntas de comprobación están en el corte.

### 9.3 Axia NOMs
Política vigente, acuses y conteo mensual por tema y centro, sin nombres, con la regla de 5.5. Si CMP-PA-05 está en rojo, no se ofrece como evidencia: un registro con asuntos sin responder prueba lo contrario.

(v1.0.3) Se exponen a la NOM-035, por empresa, el estado y la fecha de CMP-PA-01, 02 y 05 (NOM-035 v1.4, 14). Aquella especificación solo los muestra con los tres en «Cumple», así que un ámbar en CMP-PA-05 tampoco se ofrece. Con COMPLIANCE_PA_ACTIVA = No no se envía nada: la política es opcional y su ausencia no es un faltante.

### 9.4 Axia Compliance
- **Canal:** entrada desde 2.6 y desde el portal. El canal no informa a este bloque qué pasó.
- **COMP-IN:** «Reportar una posible falta» solo se ofrece con un RIT anterior (5.4). Si llega el mismo hecho por las dos vías, opera su sección 2.5.
- **COMP-VS, COMP-VT, COMP-TF y demás trámites:** «Se atiende por otro trámite» muestra los que la Empresa tiene activos y enlaza a su solicitud.

### 9.5 Axia Plataforma
Firma, bitácora de cada consulta de un asunto por RH, conservación (5.6), carátula, cambios del cliente y pantalla de 2.6 (3a).

---

## 10. Privacidad y accesos

| Quién | Ve | No ve |
|---|---|---|
| Persona | Sus peticiones y asuntos, completos | Los de otras personas; a qué otra jefatura se pidió información |
| Quien recibe o responde | Las peticiones que se le hicieron y los asuntos que tiene a cargo | Los de otras personas que reciben; el asunto cuando pasó a otro nivel |
| Jefatura inmediata que la persona no eligió | Nada | Que se pidió la conversación, el asunto o su existencia |
| RH | Todos los asuntos, salvo los que se refieren a RH; conteo de peticiones sin atender | Quién hizo cada petición; que existe un asunto sobre RH |
| Dirección | Los suyos, los que se refieren a RH y el informe | Los demás asuntos, por persona |
| Administrador de la Empresa | Configuración, documento y tablero | Asuntos y peticiones, salvo que también reciba |
| Comité de Integridad y Disciplina, comisiones | Nada | Que existen los registros |
| Consultoría AEXIS | Configuración, documento, cambios de texto y tablero | Asuntos y peticiones, salvo soporte con bitácora |
| Unidad de Atención | Lo que se registra en el canal | Asuntos y peticiones |

- Los registros no se exportan a evaluaciones, ascensos, bonos ni reclutamiento, y no aparecen en la búsqueda general de personas.
- No hay reporte por persona que diga cuántas veces pidió hablar o cuántos asuntos planteó.
- **Expediente de inspección:** la política, los acuses y el conteo sin nombres. Los asuntos, solo si la autoridad los pide (V12).
- La finalidad está en el aviso de privacidad integral, 3 q). El resumen no lleva datos de salud, de la vida privada ni de actividad sindical; lo recuerda TXT-PA-ANTES.

---

## 11. Documentos y textos

### 11.1 Catálogo

| Código | Documento | Modelo | Genera | Firma o acuse | Folio | Conservación |
|---|---|---|---|---|---|---|
| COMP-PA | Política de puertas abiertas | `modelos/Política de puertas abiertas (COMP-PA).md` | Sistema, por empresa y versión, con carátula común | Representante legal; firma de quienes reciben o constancia de negativa (v1.1); lectura del resto | No; versión | 5.6 |

Sin formatos impresos.

### 11.2 Textos del sistema (plantillas cerradas; aprobados por el usuario el 22/12/2026; los marcados v1.1 y el ajuste a TXT-PA-DENUNCIA, el 26/12/2026)

| Clave | Texto |
|---|---|
| TXT-PA-ACTIVAR | «Esta política es opcional. Al activarla, la Empresa se compromete a recibir y a responder en los plazos que elijas. Un asunto sin respuesta puede usarse como prueba en su contra. Actívala si tus jefaturas pueden cumplirla.» |
| TXT-PA-PETICION | «{{TRAB_NOMBRE}} quiere hablar contigo. Atiende ahora o propón una fecha antes del {{fecha}}. No le preguntes por la Plataforma de qué se trata.» |
| TXT-PA-SINFECHA | «{{nombre}} no fijó una fecha a tiempo. Puedes esperar o elegir a otra persona. No tienes que explicar por qué.» |
| TXT-PA-NOPUEDE (v1.1) | «{{nombre}} no puede atenderte dentro del plazo. Elige a otra persona o espera a que te proponga una fecha.» |
| TXT-PA-SINFIRMA (v1.1) | «Te falta firmar la política de puertas abiertas o tomar su curso. Mientras tanto puedes escuchar a tu equipo. Si te cuentan una denuncia, regístrala hoy en el canal.» |
| TXT-PA-ANTES | «Si la persona contó una posible falta de alguien, no la escribas aquí: regístrala hoy en el canal de denuncias. Tampoco anotes datos de salud, de la vida privada ni de actividad sindical. Escribe el asunto en una o dos frases; la persona lo va a leer.» |
| TXT-PA-ANTES-PERSONA | «Escribe aquí dudas, problemas del trabajo o propuestas. Si alguien cometió una falta contra ti o contra otra persona, usa el canal de denuncias: ahí es confidencial y puedes no dar tu nombre.» |
| TXT-PA-REGISTRADO | «Tu asunto quedó registrado. {{nombre}} te responde a más tardar el {{fecha}}. Revisa lo que se anotó: puedes pedir que se corrija.» |
| TXT-PA-AMPLIADO | «{{nombre}} necesita más tiempo para responderte. La nueva fecha es el {{fecha}}. Motivo: {{motivo}}.» |
| TXT-PA-REASIGNADO | «Ahora te responde {{nombre}}. La fecha no cambia: {{fecha}}.» |
| TXT-PA-PORVENCER | «Tienes un asunto por responder a más tardar el {{fecha}}. Decir que no es posible también es una respuesta, si explicas por qué.» |
| TXT-PA-PEDIR | «Tienes un asunto vencido desde el {{fecha}}. Responde hoy o dile a la persona cuándo lo harás.» |
| TXT-PA-VENCIDO | «Venció el plazo para responderte. Puedes esperar o llevar tu asunto a otro nivel.» |
| TXT-PA-RESPUESTA | «Ya hay respuesta a tu asunto. Si no estás de acuerdo, puedes llevarlo a otro nivel.» |
| TXT-PA-ULTIMA | «Esta es la respuesta de la Dirección, con la que termina la atención de tu asunto por esta vía. Tus trámites y {{CANAL_DENUNCIAS}} siguen disponibles.» |
| TXT-PA-RETIRADO | «Se retiró un registro que se refería a ti y se borró su contenido. Si no estás de acuerdo, puedes registrarlo de nuevo o hablar con otra persona.» |
| TXT-PA-DENUNCIA | «1. Escucha sin pedir más detalles. 2. Explica que esto se registra hoy en el canal de denuncias, donde se atiende con confidencialidad. 3. Ofrécele que lo escriba ahora; si no quiere, regístralo tú, tal como lo contó, y pregúntale si quiere que aparezca su nombre y entrégale el folio. 4. No guardes copia, no investigues y no hables con la persona señalada.» |
| TXT-PA-ENTREGA | «Entrega el equipo a la persona y dale privacidad. Cuando termine, tendrás que volver a entrar. No verás lo que escribió.» |
| TXT-PA-SENALADO (v1.1) | «No discutas los hechos ni te defiendas en este momento: tendrás tu oportunidad en el procedimiento. Ofrécele que lo escriba ahora o que acuda a otra jefatura, a Recursos Humanos o a la Dirección. Si no quiere, regístralo tú hoy, tal como lo contó, y entrégale el folio. Por protección de las dos partes, no verás la clave.» |
| TXT-PA-CONSTANCIA | «El {{fecha}} a las {{hora}} quedó registrado en el canal lo que te contaron. Guarda esta constancia: no dice de qué se trata ni quién te lo contó. No comentes el caso con nadie.» |
| TXT-PA-RIT-ANTERIOR | «El Reglamento vigente de tu Empresa todavía pide otro paso. Si lo que te contaron puede ser una falta grave y no es de violencia, acoso, hostigamiento sexual ni discriminación, repórtalo también en «Reportar una posible falta», a más tardar mañana. No digas quién te lo contó.» (sin COMP-IN activo: «…repórtalo también a Recursos Humanos y al Comité, a más tardar mañana. Si alguno de ellos está involucrado, basta el canal. No digas quién te lo contó.») |
| TXT-PA-FIN | «A partir del {{fecha}} deja de aplicarse la política de puertas abiertas. Los asuntos pendientes se responderán en su plazo. {{CANAL_DENUNCIAS}} sigue disponible.» |

### 11.3 Cambios al texto impreso (COMP-PA v1.1)

| Numeral | v1.0 | v1.1 | Estado |
|---|---|---|---|
| 5.3 | «Si los hechos no son de violencia […] la jefatura los reporta además a Recursos Humanos y al Comité de Integridad y Disciplina, a más tardar al día siguiente. […]» | Se retira. 5.4 y 5.5 pasan a 5.3 y 5.4 | **Aceptado por el usuario (22/12/2026, «Si»)** |
| 6.3 | «Consultan el registro la persona, quien debe responder y Recursos Humanos. No se usa para evaluar el desempeño. […]» | «Consultan el registro la persona, quien debe responder y Recursos Humanos. **Si el asunto se refiere a Recursos Humanos, lo consulta la Dirección en su lugar.** No se usa para evaluar el desempeño. […]» | **Aprobado por el usuario (22/12/2026)** (EPA1) |

La v1.0 no se ha publicado en ninguna empresa: nadie tiene que firmar de nuevo.

### 11.4 COMP-PA v1.3 y sus anexos (v1.1)

- Los cambios de texto y su motivo están en el corte de la revisión final, sección III. Una empresa que ya hubiera publicado una versión anterior necesita firma nueva de quienes reciben, porque cambian los apartados 3, 5 y 7.
- COMP-PA imprime dos anexos después de la firma de la Empresa, conforme a `modelos/Carátula de las políticas.md`, sección 4. **Anexo 1**, diagrama: `modelos/diagramas/COMP-PA.html`, en una página. **Anexo 2**, documentos de referencia, sin renglones condicionados. Actualizarlo no pide firma.
- El diagrama cita 2.1 a 2.3, 2.6, 3.1 a 3.4, 5.1 a 5.4 y 6.1. Si se omite el 2.4, el 2.6 pasa a 2.5 y el generador lo ajusta en el texto y en los anexos. Si un cliente cambia 2.1, 2.2, 2.3 o 3.1 (modificables), Consultoría revisa el diagrama en el mismo cambio.

---

## 12. Qué puede cambiar cada cliente (tabla de marcas; ajustes de la v1.1, el 26/12/2026)

Rige `Cambios del cliente a las políticas - Regla común.md`. **Fijo** solo admite agregar una regla que dé más a la persona o precise cómo se cumple. **Con opciones** se cambia sin revisión. **Modificable** se puede cambiar, quitar o completar, con revisión de AEXIS. El motivo completa la frase «Este punto no se puede cambiar porque…». Las letras después del guion dividen un numeral en frases. Las claves «PA-1.1» no son las decisiones PA1 a PA4.

| Clave | Contenido | Marca | Motivo en pantalla, variable o nota |
|---|---|---|---|
| PA-1.1 | Para qué sirve; desarrolla el Reglamento | Fijo | explica cómo se relaciona esta política con el Reglamento |
| PA-1.2-a | Pueden usarla todas las personas; es voluntario | Fijo | excluir a un grupo sería un trato distinto sin justificación |
| PA-1.2-b | Quienes reciben están obligados a responder | Fijo | sin esa obligación la política no tiene efecto |
| PA-1.3 | Para qué temas sirve | **Modificable** | Cada tema que se quite debe tener otra vía |
| PA-2.1-a | Con quién se puede hablar | **Modificable** | Se puede quitar o agregar un nivel, o pedir que se empiece por uno. Pedir que se empiece por la jefatura inmediata procede con advertencia: quien tiene un problema con ella no la usará. Siempre debe quedar otro nivel. Consultoría ajusta los niveles que ofrece la pantalla (5.2) |
| PA-2.1-b | Sin explicar por qué se prefiere a otra persona | Fijo | pedir explicaciones revelaría que el problema es la jefatura |
| PA-2.1-c (v1.1) | La Plataforma muestra quién recibe | Fijo | sin esos nombres nadie sabría a quién acudir |
| PA-2.2 | Cómo se pide | **Modificable** | Se pueden agregar medios propios. La petición por la Plataforma sigue disponible |
| PA-2.2-b (v1.1) | Ajuste para comunicarse | Fijo | la ley prohíbe negar ajustes razonables a las personas con discapacidad |
| PA-2.3-a | Días para fijar la conversación | Con opciones | COMPLIANCE_PA_DIAS_CITA (1 a 5) |
| PA-2.3-b | En privado, dentro de la jornada y como tiempo de trabajo | Fijo | la conversación es sobre el trabajo y su tiempo cuenta como trabajo |
| PA-2.3-c | Por teléfono o videollamada | **Modificable** | — |
| PA-2.3-d (v1.1) | Quien no puede atender lo dice de inmediato | **Modificable** | — |
| PA-2.4 | Espacio de la Dirección | Con opciones | COMPLIANCE_PA_DIRECCION_ESPACIO; vacío lo omite |
| PA-2.5 | Varias personas juntas | **Modificable** | Se puede quitar o pedir que hable una por todas. No procede prohibirlo |
| PA-2.6 | Los riesgos se avisan de inmediato | Fijo | así lo pide el Reglamento |
| PA-3.1-a | Quien recibe escucha y dice qué sigue | **Modificable** | — |
| PA-3.1-b | Reserva de lo hablado | Fijo | protege datos personales |
| PA-3.2-a | Días para responder | Con opciones | COMPLIANCE_PA_DIAS_RESPUESTA (5 a 15) |
| PA-3.2-b | Se registra solo lo pendiente | Fijo | la plataforma lo registra así |
| PA-3.2-c | Responde quien recibió, aunque dependa de otra área | **Modificable** | Se puede encargar la respuesta a un área |
| PA-3.3-a | Qué dice la respuesta | Fijo | una respuesta sin razones no sirve como prueba de que el asunto se atendió |
| PA-3.3-b | Una sola ampliación, avisada antes y con límite | Fijo | la plataforma calcula así la nueva fecha |
| PA-3.4 | Llevar el asunto a otro nivel; la Dirección es el último | Fijo | es la salida cuando no hay respuesta, y la plataforma la aplica así |
| PA-3.5-a | No cambiar decisiones de otra jefatura sin escucharla | **Modificable** | — |
| PA-3.5-b (v1.1) | Decir antes qué se va a comentar y respetar la reserva del nombre | Fijo | protege a quien habla |
| PA-3.6 | No se ofrecen ni acuerdan condiciones de trabajo | Fijo | esos cambios se acuerdan por escrito |
| PA-4.1 | Tabla de otras vías | Fijo | evita que se pierda un plazo o una denuncia. Se pueden agregar renglones |
| PA-4.2 | No sustituye trámites ni amplía plazos | Fijo | los plazos los fijan la ley, el Reglamento o cada política |
| PA-4.3 | No sustituye a las comisiones ni a los representantes | Fijo | la Ley Federal del Trabajo protege esa participación |
| PA-5.1 a PA-5.4 | Qué hacer si lo que se cuenta es una denuncia | Fijo | así lo piden el Reglamento y el procedimiento del canal |
| PA-6.1 | Qué se anota y cuándo | Fijo | la plataforma lo registra así |
| PA-6.2 | Qué no se anota | Fijo | protege datos personales y la reserva de las denuncias |
| PA-6.3-a | Quién consulta y para qué no se usa | Fijo | protege datos personales |
| PA-6.3-c (v1.1) | Eliminación y entrega solo en un juicio o a una autoridad | Fijo | así lo pide la ley de datos personales |
| PA-6.3-b | Cuánto se conserva | Con opciones | COMPLIANCE_PA_MESES_REGISTRO (12 a 36) |
| PA-7.1 a PA-7.3 | Buena fe, represalias y faltas propias | Fijo | protege a quien habla, y las faltas solo se regulan en el Reglamento |
| PA-8.1 | Responsabilidades de las jefaturas | **Modificable** | Repite obligaciones de los apartados 2, 3 y 6, que no cambian |
| PA-8.2 | Revisión mensual e informe sin nombres | Fijo | la plataforma prepara la revisión cada mes |
| PA-8.3 | Responsabilidades de la Dirección | **Modificable** | — |
| PA-9.1-a | Quién firma y quién solo lee | Fijo | sin ese acuse la política no se puede exigir. Se puede agregar la firma de más personas |
| PA-9.1-c (v1.1) | Negativa a firmar, falta de firma o de curso y qué cambios piden firma | Fijo | sin esa regla, quien no firma no quedaría obligado |
| PA-9.1-b | Capacitación de quienes reciben | **Modificable** | Quitarla procede con advertencia: el error más frecuente es investigar lo que debió ir al canal |
| PA-9.2 | Incumplimiento | Fijo | las faltas solo se regulan en el Reglamento |
| PA-9.3 | Cuándo se revisa | **Modificable** | Se pueden agregar fechas o causas propias |

**Notas para el generador.**
- Remisiones internas: 3.2 → 6; 5.1 → tabla de 4.1; 5.2 e) → 5.2 b); 9.1 → 3, 5 y 7 (v1.1). Ninguna apunta a un numeral modificable. Si se omite el 2.4 o se quita un numeral, el sistema renumera y las ajusta.
- El apartado 5 se copia sin cambios en toda versión. Si COMP-CD 3 cambia, Consultoría revisa los dos.
- Al quitar PA-9.1-b, CMP-PA-04 muestra «No aplica» y el curso queda como sugerido.
- El apartado final «Reglas propias de la Empresa» va después del 9 y antes de la firma.

**Peticiones de prueba.**

| Petición | Resultado |
|---|---|
| «Queremos responder en 5 días» | Ya existe la opción; sin revisión |
| «Que primero vayan con su jefe» | Procede con advertencia; debe quedar otro nivel sin explicar por qué |
| «Que la jefatura investigue antes de mandar al canal» | No procede: contradice el Reglamento y el procedimiento del canal |
| «Que la jefatura le avise a RH de toda denuncia que reciba» | No procede: el canal protege esa información. Alternativa: el informe del canal a la Dirección |
| «Que los asuntos cuenten en la evaluación de las jefaturas» | Procede con advertencia si se mide el plazo de respuesta, nunca el contenido ni cuántos asuntos recibió |
| «Agregar un buzón físico» | Procede si dice quién lo abre, cada cuándo, y que las denuncias se registran en el canal ese día |

---

## 13. Variables

### 13.1 Reutilizadas
PATRON_RAZON_SOCIAL, REP_NOMBRE, FIRMA_SELLO_EMPRESA, LUGAR_FIRMA, FECHA_FIRMA, TRAB_NOMBRE, TRAB_CURP, USUARIO_CURP, PERSONA_JEFATURA, PUESTO_MANDO, AREA, JORNADA_ID, BAJA_FECHA, LINEA_ESTADO, CANAL_DENUNCIAS, CANAL_DENUNCIAS_PLATAFORMA, RIT_ESTADO, RIT_MODELO_VERSION, RIT_FECHA_DEPOSITO, AVISO_PRIVACIDAD_PUBLICACION (v1.0.3), ANIOS_CONSERVACION_DISCIPLINARIOS, POLCAP_VIGENCIA_ESTADO, COMPLIANCE_QUEJA_RECIBIDA, COMPLIANCE_QUEJA_REGISTRA, COMPLIANCE_QUEJA_CONSTANCIA, COMPLIANCE_POL_HISTORIAL, COMPLIANCE_POL_REVISO_*, COMPLIANCE_CAMBIO_*.

### 13.2 Del corte, registradas en el diccionario (13.17)

| Variable | Precisión de esta especificación |
|---|---|
| COMPLIANCE_PA_ACTIVA | **Cambia la validación:** exige CANAL_DENUNCIAS_PLATAFORMA = Sí, no solo CANAL_DENUNCIAS con texto (V1) |
| COMPLIANCE_PA_DIAS_CITA, _DIAS_RESPUESTA, _DIRECCION_ESPACIO, _MESES_REGISTRO, _VERSION, _FECHA, _APARTADOS_CAMBIADOS | Sin cambio |
| COMPLIANCE_PA_ASUNTO | Se agregan: estado (4), «¿Se refiere a Recursos Humanos?» (Sí/No), quién lo registró (Quien recibe · La persona), «Registrado después», resultado (Sí se hará · Se hará en parte · No es posible · Se atiende por otro trámite), fecha comprometida, asunto anterior (cuando viene de otro nivel) y más de una persona |

### 13.3 Nuevas de esta especificación

| Variable | Nivel | Tipo | Validación |
|---|---|---|---|
| COMPLIANCE_PA_DIRECCION | Configuración propia | Lista de personas | De 1 a 3; por omisión, el representante legal. Al causar baja la última, alerta y vuelve al valor por omisión. No se imprime |
| COMPLIANCE_PA_RECIBE | Calculada, por persona | Sí/No, con fecha de inicio | Sección 0. La leen el registro de políticas y Axia CYA |
| COMPLIANCE_PA_PETICION | Evento, por petición | Persona, a quién, fecha, límite, fecha propuesta, forma, ajuste para comunicarse (opcional, v1.1), «avisó que no puede atender» (Sí/No, v1.1) y estado. **Sin campo de tema** | 2.2; se elimina a los 30 días naturales |
| COMPLIANCE_PA_ACUSE | Evento, por persona y versión | Tipo (Firma · Lectura · Constancia de negativa, v1.1), fecha y hora; en la constancia, testigos y archivo | Una por persona, versión y tipo (v1.1); V13 |
| COMPLIANCE_QUEJA_REGISTRA_SENALADO (v1.1) | Evento, por registro en el canal | Sí/No | Solo con «Yo, por ella»; obligatoria. La ve solo la Unidad de Atención; no aparece en la bitácora de la Empresa ni en la constancia (V14) |
| COMPLIANCE_PA_ACUSE_VIGENTE | Calculada, por persona y apartado | Sí/No | 5.3 |
| COMPLIANCE_PA_INFORME | Evento, mensual | Conteos, recomendaciones, decisión por tema, responsable y fecha; estado | 2.7; sin nombres |
| COMPLIANCE_PA_RIT_DOBLE | Configuración propia | Sí/No | Solo si no hay RIT de Axia RH en el sistema (5.4). No se imprime |

---

## 14. Puntos propios de la especificación (aprobados por el usuario el 22/12/2026, con la recomendación)

| # | Punto | Opciones | Recomendación | Estado |
|---|---|---|---|---|
| **EPA1** | **Asuntos sobre Recursos Humanos.** La v1.0 dice que RH consulta todo el registro, también lo que se diga de esa área | (a) Esos asuntos los consulta y los vigila la Dirección; RH no los ve; (b) RH ve todo, como hoy | **(a).** Con (b), quien va con la Dirección para hablar de RH es leído por RH. Cuesta una frase en el 6.3 | **Aprobada por el usuario (22/12/2026):** (a) |
| **EPA2** | **Llevar el asunto a otro nivel desde el portal** | (a) La persona lo hace con un botón y, si nadie registró su asunto, lo escribe ella; (b) lo pide de palabra | **(a).** Con (b), si la jefatura no lo registró, no hay asunto, plazo ni forma de saberlo. Riesgo: queda escrito que no se le atendió, y si la Dirección tampoco responde, es prueba en contra | **Aprobada por el usuario (22/12/2026):** (a) |
| **EPA3** | **Peticiones de conversación sin atender** | (a) Avisa a la persona para que elija a otra, y RH ve solo cuántas dejó sin atender cada jefatura; (b) RH ve también quién las pidió | **(a).** Quien pidió hablar no dijo de qué: dar su nombre a RH lo obliga a explicarse. Costo: RH sabe qué jefatura falla, pero no a quién buscar | **Aprobada por el usuario (22/12/2026):** (a) |
| **EPA4** | **La persona escribe su denuncia en el equipo de quien la escuchó** | (a) Se ofrece, y quien la escuchó recibe constancia sin ver lo escrito; (b) solo registra quien la escuchó o la persona desde su teléfono | **(a).** Hoy, si la persona la registra sola, la jefatura no puede probar que cumplió. Los hechos llegan con las palabras de quien los vivió. Exige un ajuste al formulario del canal | **Aprobada por el usuario (22/12/2026):** (a) |

También aprobó los textos de 11.2 y la tabla de la sección 12.

**Valores operativos** que no requieren decisión y se pueden ajustar en la configuración de la plataforma: 30 días naturales para borrar peticiones, 5 días hábiles para una corrección, 5 y 10 días hábiles para la revisión mensual y 80 % de jefaturas con firma para publicar.

---

## 15. Encargos que derivan de esta especificación (escritos el 22/12/2026)

- **Axia RH, RH-33** (complementa RH-25): COMPLIANCE_PA_RECIBE como lista de quienes firman; conducta 21 solo a quien recibe y firmó; RIT_ESTADO, RIT_MODELO_VERSION y RIT_FECHA_DEPOSITO disponibles para 5.4; versión publicada del aviso de privacidad con el inciso 3 q) para V3. El RIT no cambia. Su encargo del 22/12/2026 (punto 1, COMP-PA 5.3) queda atendido con la v1.1.
- **Axia Plataforma, PL-31** (complementa PL-23): variables de 13.2 y 13.3; pantallas y accesos (usuarios, 7.3 bis: RH no ve los asuntos que se refieren a RH); formulario del canal con «La persona, ahora» y bloqueo de la sesión (usuarios, 7.2 (9)); avisos de la sección 7; conservación de peticiones e informe; tabla de marcas.
- **Axia CYA, CYA-19** (complementa CYA-11): disparador por COMPLIANCE_PA_RECIBE y ajuste del contenido (9.2).
- **Axia NOMs:** ninguno nuevo. El aviso del 22/12/2026 sigue vigente, con la condición de 9.3.

- **(v1.1, 26/12/2026) Axia Plataforma, PL-56; Axia RH, RH-51; Axia CYA, CYA-37.** COMP-PA v1.3, aprobada el 26/12/2026.

---

## 16. Choques con lo ya especificado

| # | Choque | Propuesta |
|---|---|---|
| 16.1 | C17: el RIT pedía el reporte a RH y al Comité además del canal | Resuelto en el RIT v2.3 (art. 81.1 y conducta 43; vigente, v2.5). Se retira el 5.3. Con un RIT anterior depositado, lo resuelve la pantalla (2.6, paso 5), igual que la especificación de COMP-IN, 2.2, pregunta 3 |
| 16.2 | Usuarios, 7.3 bis, permite a RH consultar todos los asuntos; solo el vencimiento de los que se refieren a RH va a la Dirección | EPA1: RH no los ve. Ajuste pedido en PL-31 |
| 16.3 | Diccionario, 13.17: COMPLIANCE_PA_ACTIVA solo exige CANAL_DENUNCIAS con texto. Un canal externo cumpliría, pero no da el folio ni la clave que promete el 5.2 | V1: exige el canal de la Plataforma (PL-31) |
| 16.4 | Usuarios, 7.2 (9): la constancia solo se da a quien captura por otra persona | EPA4: también cuando la persona escribe en ese equipo (PL-31) |
| 16.5 | COMP-CD 3 y COMP-PA 5.2 piden registrar el mismo día; el RIT da hasta el día siguiente | No se contradicen: la política es más estricta. Un registro al día siguiente incumple la política, no la conducta 43 |
| 16.6 | COMP-PA 6.1 dice que anota quien recibe; en 2.4 puede escribir la persona | El 6.1 es la obligación de quien recibe; el 3.4 da a la persona el derecho de llevar su asunto aunque nadie lo haya anotado. El texto no cambia. (v1.1) El 3.4 ya lo dice: «aunque nadie lo haya registrado» |
| 16.7 (v1.1) | Usuarios, 7.2 (9): quien captura por una persona anónima ve la clave para entregarla. Si es la persona señalada, podría seguir la denuncia en su contra | V14: con COMPLIANCE_QUEJA_REGISTRA_SENALADO = Sí solo se muestra el folio (PL-56) |
| 16.8 (v1.1) | RIT, 5: fuera de las políticas que enumera, el registro de políticas solo admite firma | RH-51: admitir la constancia de negativa en COMP-PA |

---

## 17. Casos de prueba

Calendario: el 11/01/2027 es lunes; el 01/02/2027 es descanso obligatorio. DIAS_CITA 3; DIAS_RESPUESTA 10; MESES_REGISTRO 12; RIT depositado con modelo 2.5, salvo que se diga otra cosa.

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Activar la política con CANAL_DENUNCIAS_PLATAFORMA = No y un canal externo escrito | Bloqueo V1 |
| 2 | Petición a RH el 11/01/2027 | Límite, 14/01. La jefatura inmediata no recibe aviso ni ve nada |
| 3 | La misma, sin fecha al 14/01 | El 15/01 la persona recibe TXT-PA-SINFECHA. El conteo lo ve la Dirección, porque era para RH |
| 4 | Petición a una jefatura, sin atender | RH ve «1 sin atender» de esa jefatura, sin nombre de quien la pidió |
| 5 | Conversación el 14/01/2027; queda pendiente | Límite, 28/01; aviso a quien responde el 26/01 |
| 6 | La jefatura registra ese asunto el 18/01 | Se acepta; «Registrado después»; el límite sigue siendo el 28/01 |
| 7 | Ampliación el 28/01 al 12/02/2027 | Se acepta: son 10 días hábiles sin contar el 01/02. Al 15/02, bloqueo V8 |
| 8 | Segunda ampliación | Bloqueo V8 |
| 9 | Sin respuesta al 28/01; el 29/01 la persona lo lleva a la Dirección | Nuevo límite, 15/02/2027. La jefatura ve «En otro nivel» |
| 10 | La Dirección responde «No es posible», con su razón | Concluido; TXT-PA-ULTIMA; sin botón para otro nivel |
| 11 | La jefatura nunca registró; la persona usa «Mi asunto no aparece aquí» | Asunto en el nivel elegido, marcado «Lo registró la persona» |
| 12 | Asunto con «¿Se refiere a Recursos Humanos?» = Sí | Responde la Dirección; RH no lo ve en lista, conteo ni informe; si vence, avisa a la Dirección |
| 13 | Una persona cuenta un robo en almacén y acepta escribirlo en ese momento | Pantalla del canal sin datos de la sesión; folio para ella; bloqueo; constancia para la jefatura. No se muestra otro reporte |
| 14 | El caso 13 con un RIT depositado de modelo 2.0 | Además, TXT-PA-RIT-ANTERIOR |
| 15 | Cuenta un acoso y no quiere escribir ni dar su nombre | «Yo, por ella»; folio y clave para entregar; constancia. La petición queda «Atendida», igual que cualquier otra |
| 16 | La jefatura escribió un acoso como asunto pendiente | Se registra en el canal y se retira: sin tema, resumen ni motivo; la persona recibe TXT-PA-RETIRADO |
| 17 | RH busca en la bitácora quién usó «Es una posible falta» | No aparece |
| 18 | La jefatura vio personalmente un robo | No es de esta política: «Reportar una posible falta» |
| 19 | Área de 4 personas con dos asuntos sobre cargas de trabajo | El informe los cuenta por centro |
| 20 | Área de 20 personas con un solo asunto sobre herramientas en tres meses | Suma en «Otros»; no se nombra el tema |
| 21 | Empresa de 3 personas: el dueño es jefatura, RH y Dirección | Un solo nivel; su respuesta concluye el asunto; el portal muestra el canal |
| 22 | La jefatura propone hablar un domingo de descanso de la persona | Bloqueo V6, sin decir el motivo |
| 23 | Una persona asciende a supervisora el 18/01 | Firma y curso pendientes desde ese día, aunque ya había leído la política |
| 24 | Versión 2 que solo cambia DIAS_CITA de 3 a 2 | Lectura de todas las personas; nadie firma. Las peticiones abiertas conservan su límite |
| 25 | Versión 2 que cambia DIAS_RESPUESTA | Firma de quienes reciben; lectura del resto |
| 26 | Quien responde causa baja con un asunto pendiente | Pasa a su jefatura con la misma fecha; TXT-PA-REASIGNADO |
| 27 | RH intenta abrir un expediente por la conducta 21 a una persona que no quiso usar la política | No se ofrece (5.3) |
| 28 | «Pedir un cambio» en PA-5.2 | Muestra el motivo; solo ofrece agregar |
| 29 | Aviso de privacidad publicado sin el inciso de puertas abiertas | V3: la política puede firmarse; el registro no se abre |
| 30 | Correo de cualquier aviso | Solo «Tienes algo por ver en la Plataforma» |
| 31 | COMP-PA publicada | Carátula en la página 1, texto desde la 2; apartado 5 con cuatro numerales; dos anexos al final (v1.1); Arial; sin marca AEXIS ni Axia; sin marcas de condición ni claves PA- |
| 32 (v1.1) | Una jefatura se niega a firmar el 18/01/2027; RH carga la constancia con dos testigos | Acuse «Constancia de negativa»; exigible desde el 18/01; no se abre expediente; cuenta en V4 y, aparte, en CMP-PA-02 |
| 33 (v1.1) | La misma constancia, con la jefatura de esa persona como testigo | Bloqueo V13 |
| 34 (v1.1) | Incumplió el plazo el 15/01, antes de la constancia | La conducta 21 no se ofrece |
| 35 (v1.1) | Una persona dice a su jefatura «usted me humilla» y no quiere escribir ni acudir con nadie más | TXT-PA-SENALADO; la jefatura registra; ve el folio y no la clave; recibe su constancia; la Unidad de Atención ve «La registró la persona señalada» |
| 36 (v1.1) | «Mi compañero llegó diez minutos tarde y me atrasó» | No es denuncia: se atiende como problema de trabajo |
| 37 (v1.1) | «Me faltaron dos horas extra en el pago» | Aclaración de pago, por su trámite; no es denuncia. Si cuenta que se las quitan a propósito o por haberse quejado, sí lo es |
| 38 (v1.1) | En la misma conversación plantea cargas de trabajo y un acoso | Acoso, al canal; cargas, asunto pendiente sin relación con el folio |
| 39 (v1.1) | Quien recibe está de vacaciones y pulsa «No puedo atender a tiempo» | La persona recibe TXT-PA-NOPUEDE; elige a otra; plazo nuevo desde ese día |
| 40 (v1.1) | La persona no acepta que se mencione su nombre a otra jefatura | La pregunta sale sin nombre; si así no se puede resolver, se le explica en la respuesta |
| 41 (v1.1) | Demanda laboral con un asunto que vence su conservación | Con la retención activa no se elimina; se exporta solo ese asunto (V12) |
| 42 (v1.1) | Versión 2 que solo cambia una fecha del Anexo 2 | Versión nueva con apartados «Anexo de referencias»; nadie firma ni confirma lectura |
| 43 (v1.1) | Generación sin COMPLIANCE_PA_DIRECCION_ESPACIO | Se omite el 2.4; el 2.6 se imprime como 2.5 en el texto, el diagrama y las referencias |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_PA_ACTIVA (cambia) | Configuración propia | Sí/No | V1 | Genera COMP-PA; TXT-PA-ACTIVAR |
| COMPLIANCE_PA_DIRECCION | Configuración propia | Lista de 1 a 3 personas | V2 | Ninguno impreso; quién recibe y firma |
| COMPLIANCE_PA_RIT_DOBLE | Configuración propia | Sí/No | 5.4 | TXT-PA-RIT-ANTERIOR; ninguno impreso |
| COMPLIANCE_PA_RECIBE | Calculada (persona) | Sí/No | Sección 0 | Ninguno; firma y curso |
| COMPLIANCE_PA_PETICION | Evento | Registro sin tema | 2.2 | TXT-PA-PETICION, TXT-PA-SINFECHA |
| COMPLIANCE_PA_ASUNTO (cambia) | Evento | Registro | V5 a V10 | TXT-PA-REGISTRADO y los demás de 2.3 a 2.5 |
| COMPLIANCE_QUEJA_REGISTRA_SENALADO (v1.1) | Evento | Sí/No | V14 | TXT-PA-SENALADO; ninguno impreso |
| COMPLIANCE_PA_ACUSE (cambia en la v1.1), _ACUSE_VIGENTE | Evento / calculada | Tipo y fecha / Sí-No | 5.3 y V13 | Ninguno impreso; conducta 21, CMP-PA-02 y 03 |
| COMPLIANCE_PA_INFORME | Evento mensual | Conteos y decisiones | 5.5 | Ninguno impreso; CMP-PA-06 |
