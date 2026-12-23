# AXIA NOMs — AUTODIAGNÓSTICO DE SEGURIDAD Y SALUD EN EL TRABAJO

**Especificación para programación v1.0** · 21/12/2026 · Conversación Autodiagnóstico NOMs · **Aprobada por el usuario el 21/12/2026**, con las precisiones E-1 a E-15.

Reúne en un solo documento lo ya aprobado (diseño, 27/11/2026; reglas R01 a R16, pantallas, informe y aviso, 19/12/2026) y lo que faltaba para programarlo. Lo que se agrega o ajusta respecto de lo aprobado está marcado **[E-n]** y listado en la sección 1.

**Qué sustituye.** En el detalle manda esta especificación. Sustituye a las secciones 1, 2 y 4 de «Autodiagnóstico NOMs - Pantallas, informe y aviso de privacidad»; de ese documento sigue vigente, como anexo de textos, su **sección 3.2 (aviso integral)**. El banco del Anexo A es la carga inicial de BANCO_AUTODIAGNOSTICO (versión **v1.2**). La hoja «Autodiagnóstico NOMs – Banco de preguntas» está en la misma versión y conserva el cotejo por fila; si difieren, manda este anexo.

**Fuente normativa.** La de la hoja del banco (cotejos del 27/11 al 18/12/2026). Consultado el 21/12/2026 para esta especificación:

| Fuente | Resultado | Efecto |
|---|---|---|
| NOM-005-STPS-2025 (DOF 24/11/2026) | Ya es norma definitiva, no proyecto. Entra en vigor a los tres años de su publicación (noviembre de 2029); mientras tanto rige la NOM-005-STPS-1998, y quien se adapte antes a la nueva no se sanciona (transitorios primero a tercero) | Anexo B, fila NOM-005. Corrige la vigilancia del registro, que la tenía como proyecto |
| LFPDPPP (DOF 20/03/2025, reforma 14/11/2025), arts. 15 y 16 | El aviso simplificado por medios electrónicos lleva las fr. I a IV del art. 15; la fr. I pide identidad **y domicilio** del responsable | [E-5]: faltaba el domicilio |
| NOM-009-STPS-2011, 5.3, 5.10 y 14.1 | La autorización por escrito es para andamios y plataformas de elevación; el examen médico anual, para todo trabajo en altura | [E-3]: se ajusta I-009-1 |
| Campo de aplicación (num. 2) de las NOM-005, 010, 011, 015, 022, 024, 027, 033 y 034 | Consultado (Anexo B). La NOM-022 pide sustancias inflamables o explosivas, o procesos que generen cargas estáticas; la NOM-015, exposición que altere la temperatura corporal; la NOM-024, vibraciones que afecten a las personas | «Le aplica o puede aplicarle» [E-6] |
| Programa de Inspección 2026 (STPS, 28/09/2026) | Existe en gob.mx, pero no se pudo abrir el PDF. Es del ejercicio 2026 | [E-4]: ningún texto depende de él |
| LFT 153-V y 994, fr. V | Listas de constancias a la STPS; multa de 250 a 5,000 UMA | Sin cambio |

La consulta se hizo sobre el contenido de los textos publicados, no como cotejo literal palabra por palabra; las sectoriales de P17 (construcción, agrícola, minas y forestal) siguen sin cotejar y no se nombran por clave.

---

## 0. Convenciones

- **Variables** {{MAYÚSCULAS}}; condiciones [SI …] … [FIN SI]; las marcas nunca se imprimen. Los textos se programan como están.
- **Trato:** de «usted». La versión pública habla de «su centro» y «su empresa»: el prospecto todavía no es «la Empresa» de un contrato.
- **Marca (R14; C15):** la versión pública, el correo y el informe llevan la marca AEXIS (DOC_MEMBRETE = AEXIS). La marca Axia no aparece en ningún texto, dirección ni nombre de archivo.
- **Arial** en pantallas e informe.
- **Texto justificado (23/12/2026, decisión del usuario).** El cuerpo del informe (AUTODIAG-IN) y de los avisos de privacidad va justificado: párrafos, numerales, incisos, viñetas y notas, con el último renglón de cada párrafo a la izquierda. Los títulos y subtítulos conservan su formato. Tampoco se justifican las celdas de las tablas, los datos de identificación, los bloques de firma ni los diagramas. Las pantallas del cuestionario no cambian.
- **Cifras.** Los umbrales salen de UMBRALES_NOM; la UMA y las multas, de sus tablas con vigencia. Las periodicidades que dicen los textos del banco («trimestrales», «cada dos años») viven en la fila del banco: si una norma cambia, se carga una fila nueva con vigencia, no se toca el código.
- **Unidad:** un centro de trabajo de la empresa por cuestionario (R08).
- **PDF del informe [E-13].** Se genera **en el servidor**, porque nadie está frente a la pantalla cuando se envía. Es una excepción a la regla general de impresión del navegador (reglas de pantallas y documentos, 1.1): misma plantilla, mismo resultado, sin encabezado ni pie del navegador.

### 0.1 Dos usos de un mismo banco

| Uso | Quién responde | Qué usa | Dónde se programa |
|---|---|---|---|
| **Público** | Un prospecto, sin cuenta | Los tres bloques, el resultado, el informe y el aviso | Esta especificación |
| **Interno** | La Empresa cliente | Solo el bloque 1, como CUESTIONARIO_APLICABILIDAD; precarga lo que ya sabe Axia RH | NOM-030, 3.3 y 12. Aquí solo el catálogo (Anexo A.1) |

En una **instalación de cliente** (LUGAR_TIPO) el uso interno trae solo P21 y P06 a P15, y solo puede activar la NOM-017; no hay prueba del inspector ni semáforo (R16). La versión pública no ofrece este caso.

---

## 1. Lo que esta especificación agrega a lo aprobado

| # | Precisión | Por qué | Tipo | Dónde |
|---|---|---|---|---|
| **E-1** | Las cinco preguntas transversales (I-T-1 a I-T-5) forman un grupo, «Obligaciones generales», que se califica con R03, cuenta como una norma más y mueve el color general | Las reglas solo calificaban «por NOM». Sin esto, un centro sin enfermería obligatoria ni botiquín saldría en verde | Hueco en las reglas | 5.2 |
| **E-2** | S-2 en No o No sé cuenta como una pregunta de peso 3 sin evidencia en la NOM-019; S-4 en Sí, en la NOM-001. Las dos ponen su norma, y el resultado general, en rojo | El banco las llama «hallazgo de peso 3», pero no decía si movían el color. Sin esto, el informe daría verde a la comisión y diría en el primer hallazgo que no investigó el accidente | Hueco en las reglas | 5.2 |
| **E-3** | Opción que no cuenta en el puntaje, como la que ya tenía I-020-2, en I-020-3, I-035-3 e I-035-4. I-009-1 se redacta para quien trabaja en altura sin andamios. I-T-3 lleva opciones propias | Sin ellas, un centro que cumple tiene que contestar «No»: por ejemplo, si ningún resultado de la NOM-035 salió medio o más | Corrección de preguntas | A.2 |
| **E-4** | I-T-2 se funda en la LFT 153-V y ya no menciona el Programa de Inspección 2026 | Ese programa es de 2026: el texto quedaría viejo en enero, y solo teníamos fuente secundaria | Corrección | A.2 |
| **E-5** | El aviso simplificado agrega el domicilio de AEXIS | LFPDPPP, arts. 15, fr. I, y 16, fr. II. **Obligatorio** | Corrección legal | 3.6 |
| **E-6** | «Revisamos N normas» y «hay N normas más que le aplican o pueden aplicarle», en lugar de «le aplican» | Con «No sé», o con preguntas que reúnen varias condiciones (P10, P15), no es cierto que la norma aplique | Ajuste de texto | 3.5; 4 |
| **E-7** | «No sé» en P16 y P17 lista la norma como «puede aplicarle»; en S-1, S-4 y S-5 imprime una nota. No mueven el color | El inicio promete que «No sé» cuenta como algo por revisar; el banco no decía qué hacer | Hueco en las reglas | 5.1; 4.7 |
| **E-8** | Campo opcional «¿Qué centro evaluó?» cuando la empresa tiene varios | Le pedimos evaluar cada centro aparte, y sin esto dos informes de la misma empresa son idénticos en la portada | Recomendable | 3.6 |
| **E-9** | Al contratar, una respuesta «No» deja la fila en «Pendiente» | R13 solo resolvía «Sí» y «No sé» | Hueco en las reglas | 7 |
| **E-10** | Textos nuevos: título de los 46 hallazgos, hallazgos de S-3 y S-4, nombre corto y motivo de cada norma, nota de P19 | El informe aprobado los pedía, pero no existían | Textos | A.2; A.3; B; 4 |
| **E-11** | Ayuda en P01: el personal que trabaja en instalaciones de clientes se cuenta en el centro al que está adscrito | Es el criterio de conteo del usuario (09/12/2026). Sin la ayuda, una prestadora de servicios contesta un número que le baja el tramo | Alineación | A.1 |
| **E-12** | Si la persona no pide el informe, sus respuestas no se guardan | No hay finalidad que lo justifique y evita tratar datos sin aviso | Recomendable | 8 |
| **E-13** | PDF generado en el servidor | Se envía sin nadie frente a la pantalla | Excepción técnica | 0; 4 |
| **E-14** | Si no se juntan tres hallazgos, se completan también con preguntas de peso 1 | Con las reglas actuales, un centro al que solo le falta el estudio de iluminación sale en **rojo** y su informe dice «no encontramos hallazgos graves» | Contradicción corregida | 5.4 |
| **E-15** | Lista interna de prospectos para AEXIS y límites contra el abuso del formulario | Alguien tiene que ver a quién contactar y a quién no, y el formulario envía correos a cualquier dirección | Recomendable | 6 |

---

## 2. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| BANCO_AUTODIAGNOSTICO | Plataforma | Anexos A y B, con versión y vigencia por fila. La administra Administración AEXIS |
| UMBRALES_NOM | Plataforma | Umbrales con vigencia (2.1) |
| Cuestionario en curso | Navegador del prospecto | Respuestas y versión del banco. No sale del dispositivo hasta «Enviar informe» [E-12] |
| AUTODIAG_PROSPECTO | Evento | Quién pidió el informe, qué aviso vio y cuándo |
| AUTODIAG_RESPUESTAS | Evento, por prospecto y centro | Respuestas, fecha y versión del banco |
| Resultado | Sistema | Semáforos, conteos y hallazgos, calculados por el servidor al enviar |
| Informe | Documento | PDF con huella; no se regenera con otra versión del banco |

**Motor compartido.** El autodiagnóstico de Axia REPSE (`F7-autodiagnostico.md`) usa el mismo motor. AUTODIAG_PRODUCTO (NOMs · REPSE) separa registros, avisos, informes y reportes. El aviso tiene texto propio por producto, así que AUTODIAG_AVISO_VERSION y AUTODIAG_AVISO_URL se guardan **por producto**. Registrado en el diccionario v1.28, 15 (21/12/2026).

**Versiones (R15).** Publicar un cambio del banco crea una versión nueva. Quien ya empezó termina con la versión con que empezó.

### 2.1 Umbrales que usa (UMBRALES_NOM)

| Clave de la fila | Valor vigente | Comparación | Usa |
|---|---|---|---|
| UMBRAL_019_PERSONAS | 15 | igual o mayor | I-019-5 |
| UMBRAL_035_TRAMO1 | 15 | mayor | I-035-2 |
| UMBRAL_035_TRAMO2 | 50 | mayor | Solo al contratar (fila N035-02 o N035-03) |
| UMBRAL_030_PERSONAS | 100 | igual o mayor | Texto de I-030-1; filas al contratar |
| UMBRAL_504_ENFERMERIA | 100 | mayor | I-T-5 |
| UMBRAL_504_HOSPITAL | 300 | mayor | Texto de I-T-5 |
| UMBRAL_TELETRABAJO_PORC | 40 | mayor | Texto de P04 |
| UMBRAL_CARGA_KG | 3 | igual o mayor | Texto de P08 |
| UMBRAL_ALTURA_M | 1.80 | mayor | Texto de P11 |

Son claves de fila de una tabla que ya existe, no variables nuevas de empresa. Si las especificaciones de las NOM ya cargaron estos umbrales con otra clave, se usa la existente.

---

## 3. Pantallas públicas

Flujo: Inicio → Bloque 1 → Bloque 2 → Bloque 3 → Resultado → Datos → Confirmación. Sin cuenta ni contraseña.

- Una pregunta por pantalla en el teléfono; hasta cinco en la computadora. Barra de avance por bloque.
- «Atrás» conserva lo contestado. Cambiar una respuesta recalcula qué preguntas siguen; las que dejan de mostrarse no cuentan, aunque ya tuvieran respuesta.
- Todas las preguntas que se muestran son obligatorias: siempre existe «No sé» (o un número, en P01 y P02; o Sí/No, en P03).
- Si recarga o cierra, las respuestas siguen en ese navegador por 24 horas. «Volver a empezar» las borra.
- El color va siempre con su palabra (Rojo, Ámbar, Verde), nunca solo.

### 3.1 Inicio

**Título:** Si hoy llegara un inspector de la STPS a su centro de trabajo, ¿qué no podría acreditar?

**Texto:** Este autodiagnóstico revisa las normas oficiales mexicanas de seguridad y salud en el trabajo que le aplican a su centro y le pregunta, por cada una, si tiene la evidencia que pediría un inspector. Le toma unos diez minutos. No necesita crear una cuenta.

Al terminar verá, sin dar ningún dato, el resultado general de su centro. Si quiere el informe con los hallazgos y lo que pediría el inspector, se lo enviamos por correo.

- Responda por **un solo centro de trabajo**: la planta, sucursal, oficina o bodega donde está. Si su empresa tiene varios, evalúe cada uno por separado.
- «No sé» es una respuesta válida. Cuenta como algo que hay que revisar, nunca como cumplimiento.

[Botón] Empezar

### 3.2 Bloque 1 — Su centro de trabajo

**Entrada:** Primero, unas preguntas sobre su centro. Con ellas sabemos qué normas le aplican. No hay respuestas buenas ni malas.

**Preguntas:** Anexo A.1, en ese orden. P00 y P20 no se muestran (son reglas).

**Validaciones:**
- P01 y P02: entero mayor que cero. En blanco no avanza: «Necesitamos este dato para saber qué le aplica. Si no lo sabe exacto, escriba un aproximado.»
- P02 menor que P01, no avanza: «El total de la empresa no puede ser menor que el personal de este centro.»

**Ayuda de «No sé»:** Si no está seguro, elija «No sé». Le mostraremos las preguntas de esa norma para que lo revise.

### 3.3 Bloque 2 — La prueba del inspector

**Entrada:** Ahora, por cada norma que le aplica, le preguntamos por la evidencia. El inspector no pregunta si «lo hace»: pide verlo.

**Opciones (R01), con su ayuda:**

| Opción | Ayuda | Estado | Valor (R02) |
|---|---|---|---|
| Sí, y lo puedo mostrar | Tiene el documento o el registro y lo encontraría hoy | Acreditable | 1 |
| Sí, pero no tengo el documento | Se hace, pero no hay papel o archivo que lo pruebe | Declarado sin evidencia | 0.5 |
| No | — | No tiene | 0 |
| No sé | — | No sabe | 0 |
| La opción adicional de la fila, si la hay | — | No cuenta | Sale del puntaje |

**Opciones adicionales [E-3]:**

| Pregunta | Opción |
|---|---|
| I-020-2 | No tenemos equipos de categoría III (ya aprobada) |
| I-020-3 | Solo tenemos equipos de categoría I |
| I-035-3 | No ha ocurrido ninguno |
| I-035-4 | Ningún resultado salió medio, alto o muy alto |

I-T-3 cambia las etiquetas, con los mismos valores: «Sí» (1) · «Solo una parte» (0.5) · «No» · «No sé».

**Orden y encabezados:** por norma, en el orden del Anexo B.1. Encabezado: nombre corto y, en letra pequeña, la clave. «Obligaciones generales» va al final.

**Enlace en I-T-1:** con P05 en Sí o No sé, bajo la pregunta: «Revise también si sus proveedores tienen su registro REPSE en orden». Abre en otra pestaña el autodiagnóstico REPSE con la ruta de contratante preseleccionada (RP01 = «Contrata servicios u obras especializados de otras empresas»). No pasa respuestas ni datos.

### 3.4 Bloque 3 — Señales de riesgo

**Entrada:** Para terminar, unas preguntas que no dependen de ninguna norma en particular, pero que cambian la prioridad de lo que tiene que atender.

**Preguntas:** Anexo A.3. Opciones Sí / No / No sé. S-2 solo si S-1 es Sí.

### 3.5 Resultado gratuito (sin datos)

**Título, según el semáforo general (R04):**
- Rojo: **Su centro tiene puntos que hoy no podría acreditar ante un inspector.**
- Ámbar: **Su centro cumple en parte, pero le falta evidencia.**
- Verde: **Su centro podría acreditar lo que revisamos.**

**Debajo [E-6]:** Revisamos {{AUTODIAG_NOMS_CON_PRUEBA}} normas: {{AUTODIAG_NOMS_ROJO}} en rojo, {{AUTODIAG_NOMS_AMBAR}} en ámbar y {{AUTODIAG_NOMS_VERDE}} en verde. [SI AUTODIAG_NOMS_REVISION > 1] Además, hay {{AUTODIAG_NOMS_REVISION}} normas que le aplican o pueden aplicarle y que este autodiagnóstico no evalúa. [FIN SI] [SI AUTODIAG_NOMS_REVISION = 1] Además, hay una norma que le aplica o puede aplicarle y que este autodiagnóstico no evalúa. [FIN SI]

[SI S-3 en Sí o No sé] Nos dijo que puede haber una medida pendiente de una inspección anterior. Es lo primero que revisa una inspección de comprobación, por eso el resultado general es rojo. [FIN SI]

[SI P03 = Sí] Este resultado vale solo para el centro que evaluó. [FIN SI]

**Llamado al informe:** El informe le dice cuáles son sus principales hallazgos, qué documento pediría el inspector en cada uno y qué normas le aplican y por qué. Se lo enviamos por correo.

[Botón] Recibir el informe · [Enlace] Volver a empezar

Esta pantalla **no** muestra colores por norma ni hallazgos (decisión del usuario, 27/11/2026).

### 3.6 Datos para el informe

**Título:** ¿A dónde le enviamos el informe?

| Campo | Regla |
|---|---|
| Nombre | Obligatorio |
| Empresa | Obligatorio |
| [SI P03 = Sí] ¿Qué centro evaluó? [FIN SI] [E-8] | Opcional. Ayuda: «Por ejemplo, Bodega Norte. Aparecerá en el informe.» |
| Correo electrónico | Obligatorio; formato válido |
| Teléfono | Obligatorio; 10 dígitos |

**Aviso simplificado**, visible arriba del botón, sin casilla de aceptación (el consentimiento es tácito, LFPDPPP, art. 7; sustituye la «casilla de aviso» que decía R06):

> {{AEXIS_RAZON_SOCIAL}}, con domicilio en {{AEXIS_DOMICILIO}}, usará su nombre, empresa, correo y teléfono para enviarle el informe de este autodiagnóstico y, si no lo rechaza abajo, para ofrecerle sus servicios. Sus respuestas sobre el centro de trabajo sirven para preparar el informe. No le pedimos datos sensibles. Consulte el aviso de privacidad integral en {{AUTODIAG_AVISO_URL}}.

Casilla, **sin marcar**: ☐ No deseo que AEXIS me contacte para ofrecerme sus servicios.

[Botón] Enviar informe

El botón exige los campos obligatorios y que el aviso esté en pantalla. Sin AEXIS_RAZON_SOCIAL, AEXIS_DOMICILIO, AEXIS_CORREO_DATOS y AUTODIAG_AVISO_URL cargados, el formulario no se publica.

### 3.7 Confirmación

Listo. Le enviamos el informe a {{AUTODIAG_CORREO}}. Si no lo ve en unos minutos, revise su carpeta de correo no deseado.

Si quiere que revisemos su centro con usted, responda ese correo.

[SI P03 = Sí] [Botón] Evaluar otro centro [FIN SI] — empieza un cuestionario en blanco.

**Si el envío falla en ese momento:** «Recibimos su solicitud, pero el correo tardará un poco más. No necesita volver a enviarla.» El sistema reintenta (6.2).

---

## 4. Informe

Documento AUTODIAG-IN, con membrete de AEXIS. Un informe por cuestionario enviado.

### 4.0 Correo

- **Remitente:** AEXIS_RAZON_SOCIAL, desde el dominio de AEXIS; respuesta a AEXIS_CORREO_RESPUESTAS (notificaciones, 8.5, regla 7).
- **Asunto:** Su autodiagnóstico de seguridad y salud en el trabajo
- **Cuerpo:** {{AUTODIAG_NOMBRE}}: le enviamos el informe del autodiagnóstico que respondió el {{AUTODIAG_FECHA}} para {{AUTODIAG_EMPRESA}}[SI AUTODIAG_CENTRO no vacío] ({{AUTODIAG_CENTRO}})[FIN SI]. En él encontrará sus principales hallazgos, lo que pediría un inspector en cada uno y las normas que le aplican. Si quiere revisarlo con nosotros, responda este correo.
- **Adjunto:** el PDF, con el nombre «Autodiagnostico de seguridad y salud - {{AUTODIAG_FECHA}}.pdf». Va adjunto y no como enlace porque no contiene datos de personas trabajadoras (notificaciones, 8.5, regla 1).

### Portada

Autodiagnóstico de cumplimiento de normas de seguridad y salud en el trabajo · {{AUTODIAG_EMPRESA}} · [SI AUTODIAG_CENTRO no vacío] Centro: {{AUTODIAG_CENTRO}} · [FIN SI] Fecha: {{AUTODIAG_FECHA}} · Versión del cuestionario: {{AUTODIAG_BANCO_VERSION}}

### 4.1 Cómo leer este informe

Este informe resume lo que usted respondió sobre un centro de trabajo. Le dice qué normas oficiales mexicanas de seguridad y salud en el trabajo le aplican y, en cada una, si podría mostrar la evidencia que pediría la autoridad en una inspección. No es un dictamen ni una opinión legal: se basa en sus respuestas y no revisa documentos ni instalaciones.

Los colores significan:
- **Verde:** podría acreditar lo que revisamos.
- **Ámbar:** cumple en parte o lo hace sin documento que lo pruebe.
- **Rojo:** falta algo que el inspector revisa primero, o no sabe si lo tiene.

[SI P03 = Sí] Su empresa tiene más de un centro de trabajo. Este resultado vale solo para el centro que evaluó; cada centro se evalúa aparte, porque las normas cuentan al personal por centro. [FIN SI]

### 4.2 Resultado general

El título y los textos de 3.5, sin el llamado al informe.

### 4.3 Resultado por norma

Tabla: **Norma** (nombre corto y clave) · **Color** · **Por qué se la preguntamos** (Anexo B). Orden: rojo, ámbar, verde; dentro de cada color, el del Anexo B.1 (primero la NOM-030, la NOM-019 y la NOM-035; al final, Obligaciones generales).

### 4.4 Sus principales hallazgos

Los de AUTODIAG_HALLAZGOS (5.4). Cada uno lleva:

- **Título** (Anexo A.2 o A.3).
- **Por qué importa:** columna «Por qué importa».
- **Lo que pediría el inspector:** columna «Evidencia».
- **Fundamento:** columna «Fundamento».
- [SI la respuesta fue «Sí, pero no tengo el documento»] Usted dice que sí lo hace. Ante el inspector, lo que no se muestra cuenta como que no existe. [FIN SI]
- [SI la respuesta fue «No sé»] No sabe si lo tiene. Mientras no lo encuentre, cuéntelo como que no lo tiene. [FIN SI]
- [SI es I-T-1] Revise también si sus proveedores tienen su registro REPSE en orden: enlace al autodiagnóstico REPSE, en su ruta de contratante. [FIN SI]

Los títulos dicen «No puede mostrar…» porque es cierto en las tres respuestas (No, No sé y sin documento); «No hay…» sería falso en dos.

[SI AUTODIAG_HALLAZGOS está vacía] No encontramos hallazgos graves en lo que nos respondió. [FIN SI]

### 4.5 Otras normas que le aplican o pueden aplicarle

[SI AUTODIAG_NOMS_REVISION > 0] Este autodiagnóstico no las evalúa; requieren revisión aparte. Lista sin color con las filas activas del Anexo B.2: nombre corto, clave y motivo. [FIN SI]

### 4.6 Lo que no evaluamos por tiempo

[SI AUTODIAG_PREGUNTAS_NO_EVALUADAS no está vacía] Para que el cuestionario fuera breve, no le preguntamos por: {{AUTODIAG_PREGUNTAS_NO_EVALUADAS}}. No significa que estén cumplidas. [FIN SI]

La lista usa los temas cortos de A.2, separados por punto y coma.

### 4.7 Notas

Cada nota se imprime solo con su condición. Si no hay ninguna, el apartado no se imprime y los siguientes se renumeran.

- [SI P20 activa] **Equipo de protección personal (NOM-017).** La NOM-017 de 2008 dejó de tener efectos el 28/09/2025; los formatos que la siguen citando están desactualizados. [FIN SI]
- [SI NOM-037 activa] **Teletrabajo (NOM-037).** La lista que llena la persona no basta; la valida la comisión de seguridad e higiene. [FIN SI]
- [SI P19 = Sí] **Reconocimiento «Empresa Segura» o sistema de administración acreditado.** Nos dijo que su centro lo tiene vigente. Si lo exhibe en la inspección, la NOM-030 se tiene por cumplida (numerales 9.5 y 9.6). Le preguntamos de todos modos por el diagnóstico y el programa, y así se calificó su color, porque las demás normas los usan. [FIN SI] [E-10]
- [SI S-5 = Sí] **Quejas (NOM-035).** Las quejas sobre violencia o acoso deben llegar por un mecanismo seguro y confidencial. Revise que su centro lo tenga. [FIN SI]
- [SI S-1, S-4 o S-5 en No sé] **Por confirmar.** Nos dijo que no sabe {{lista: «si hubo accidentes de trabajo en el último año» · «si hay equipos o áreas dañados» · «si hay quejas sobre seguridad, violencia o acoso»}}. Confírmelo: cambia la prioridad de lo que tiene que atender. [FIN SI] [E-7]

### 4.8 Cuánto puede costar (R07)

La Ley Federal del Trabajo sanciona al patrón que no observa las normas de seguridad e higiene con una multa de {{MULTA_994_V_MIN_UMA}} a {{MULTA_994_V_MAX_UMA}} veces la Unidad de Medida y Actualización por infracción; con el valor vigente al {{UMA_FECHA}}, de {{MULTA_994_V_MIN_PESOS}} a {{MULTA_994_V_MAX_PESOS}}. Es el rango que fija la ley; la autoridad determina la multa según la gravedad, el daño, la capacidad económica y la reincidencia. Este informe no calcula una multa.

Si una misma omisión afecta a varias personas trabajadoras, la ley prevé una sanción por cada una.

Los pesos se calculan con la UMA vigente el día en que se genera el informe, con formato $1,000.00. Si falta la cifra vigente, el apartado no se imprime y Administración AEXIS recibe un aviso; nunca sale con la cifra en blanco.

### 4.9 Lo que no se ve sin visita (R09)

Este autodiagnóstico no ve el estado físico de sus instalaciones, equipos y señales, ni mide ruido, iluminación o sustancias. Tampoco revisa el contenido de los documentos que nos dijo tener: un documento incompleto o desactualizado no acredita el cumplimiento. Para eso hace falta revisar el centro y su expediente.

### 4.10 Siguiente paso

Si quiere que revisemos su centro y ordenemos la evidencia que le falta, responda el correo con el que recibió este informe.

**Pie de página:** Informe generado a partir de las respuestas del {{AUTODIAG_FECHA}}, versión {{AUTODIAG_BANCO_VERSION}} del cuestionario. Sus datos se tratan conforme al aviso de privacidad del autodiagnóstico ({{AUTODIAG_AVISO_URL}}).

---

## 5. Reglas de cálculo

El servidor calcula al enviar; la pantalla de resultado usa la misma función. El resultado que se guarda es el del servidor.

### 5.1 Qué normas y preguntas se activan

1. Siempre: las de P00 y Obligaciones generales.
2. Por perfil: la columna «Activa» de A.1. **Sí o No sé** activan; solo «No» descarta. En P16 y P17, «No sé» también lista la norma [E-7].
3. **P20 (NOM-017)** está activa si P21 o alguna de P06 a P15 es Sí o No sé.
4. **Tope de duración (R11).** Al terminar el bloque 1 se cuentan las preguntas del bloque 2 cuya condición depende del perfil. Las que dependen de otra respuesta del bloque 2 (I-030-3, I-019-2 a I-019-5 e I-035-4) cuentan como si se fueran a mostrar. Si son **más de 40**, no se muestran las de peso 1 y sus temas pasan a AUTODIAG_PREGUNTAS_NO_EVALUADAS. El tope no se recalcula durante el bloque 2.
5. Una norma cuyas preguntas quitó el tope (NOM-001, NOM-025 y NOM-026) no tiene color, no entra en los conteos y solo aparece en 4.6. Excepción: con S-4 en Sí, la NOM-001 se califica con esa señal.

### 5.2 Color de cada norma (R03)

- Puntaje = Σ (peso × valor) ÷ Σ pesos, con las preguntas mostradas cuya respuesta cuenta.
- **Rojo:** puntaje menor que 50 %, o alguna de peso 3 en No o No sé.
- **Verde:** puntaje de 90 % o más y ninguna de peso 3 en No o No sé.
- **Ámbar:** lo demás. Exactamente 50 % es ámbar; exactamente 90 % es verde. Se compara sin redondear.
- **Señales [E-2]:** S-2 en No o No sé suma a la NOM-019 una pregunta de peso 3 con valor 0; S-4 en Sí, a la NOM-001. Con cualquier otra respuesta no suman nada, ni a favor.
- **Obligaciones generales [E-1]:** I-T-1 a I-T-5, con la misma regla. Cuenta como una norma en los conteos.
- Una norma sin ninguna respuesta que cuente no tiene color ni entra en los conteos.

### 5.3 Color general (R04)

Rojo si alguna norma está en rojo o S-3 es Sí o No sé. Si no, ámbar si alguna está en ámbar. Si no, verde.

### 5.4 Hallazgos (R05)

Se forma una lista en este orden y se toman los primeros **cinco**:

1. S-1 en Sí (un solo hallazgo con S-2).
2. S-3 en Sí o No sé.
3. Peso 3 en No o No sé, con «No evidente» = Sí.
4. S-4 en Sí.
5. Las demás de peso 3 que no sean Acreditable (incluye las de «sin documento»).
6. Peso 2 con «No evidente» = Sí que no sean Acreditable.

Si con eso no hay tres, se completa **solo hasta tres** con: 7. las demás de peso 2 que no sean Acreditable; 8. las de peso 1 que no sean Acreditable [E-14].

Desempate dentro de cada paso: NOM-030, NOM-019, NOM-035 y después el orden del Anexo A.2. Con uno o dos hallazgos, el informe imprime los que haya. Con S-1 y S-3 presentes, ocupan dos de los cinco lugares.

**Consecuencia que se prueba (caso 14):** si el resultado general no es verde, siempre hay al menos un hallazgo.

### 5.5 Conteos

- AUTODIAG_NOMS_CON_PRUEBA = normas con color = _ROJO + _AMBAR + _VERDE.
- AUTODIAG_NOMS_REVISION = claves distintas activas del Anexo B.2. Las sectoriales de P17 cuentan como una.

---

## 6. Operación de AEXIS [E-15]

### 6.1 Prospectos

Pantalla interna, para Administración AEXIS y Consultoría AEXIS. Lista: fecha, empresa, centro, nombre, resultado general, estado del envío, **«Puede contactarse» (Sí/No)** y fecha de supresión. Filtros por producto, color y contacto.

Por prospecto: ver respuestas, descargar el informe enviado, reenviarlo, registrar «No contactar», suprimir (solicitud ARCO) y vincular con un cliente (7).

- Con AUTODIAG_CONTACTO_COMERCIAL = No, el teléfono no se muestra en la lista ni se exporta para fines comerciales, y el registro dice «No contactar para ofrecer servicios». Si la persona escribe, sí se le contesta.
- Ninguna exportación con fines comerciales incluye a quien dijo que no.

### 6.2 Estados del envío (AUTODIAG_ENVIO_ESTADO)

Solicitado → Enviado → Entregado · Rebotado · Fallido.

- Fallido: el sistema reintenta tres veces en 24 horas; después, aviso a Consultoría AEXIS.
- Rebotado: aviso a Consultoría AEXIS, que puede corregir el correo por teléfono. No se avisa a la persona en pantalla, porque ya salió.
- Reenviar manda el mismo PDF; no lo regenera.

### 6.3 Límites contra el abuso

- Campo trampa invisible y verificación de que quien envía es una persona, sin pedir cuenta.
- Máximo de informes por correo y por dirección de red al día: AUTODIAG_LIMITE_DIARIO, valor inicial 10 (alcanza para evaluar varios centros). Al rebasarlo: «Ya enviamos varios informes hoy desde este correo. Intente mañana o escríbanos a {{AEXIS_CORREO_RESPUESTAS}}.»
- El correo no reproduce texto libre distinto del nombre, la empresa y el centro; en los tres se eliminan enlaces y marcas.

---

## 7. Paso al sistema al contratar (R13)

**Quién lo hace.** Consultoría AEXIS vincula, a mano, un cuestionario con un centro de la Empresa que contrató. El sistema puede sugerir coincidencias por correo o nombre de empresa, pero nunca vincula solo. Un cuestionario se vincula con un solo centro; si el centro tiene varios, se usa el más reciente. Después de la supresión (8) ya no hay nada que vincular.

**Regla general.** Nada entra como «Cumple». Las respuestas se marcan «Del autodiagnóstico, por confirmar en la visita».

| Origen | Destino |
|---|---|
| P05 a P19 y P21 | PERFIL_SST_CENTRO, con la misma clave de pregunta |
| P01 y P02 | No pasan: los sustituyen PLANTILLA_CENTRO_ADSCRIPCION y PLANTILLA_NUM. Si difieren del alta, la diferencia se muestra a Consultoría |
| P04 | No activa la NOM-037, que depende de TELETRABAJO_ACTIVO. Si P04 es Sí o No sé y nadie del centro está en teletrabajo, sale en la lista de puntos por confirmar en la visita |
| P05 | Sugiere CENTRO_RECIBE_CONTRATISTAS |
| P18 | Sugiere CENTRO_MEDICINA_MODALIDAD |
| P19 | Sugiere CENTRO_PASST_SAST; exige folio, vigencia y archivo |
| Bloque 2 | Filas de la matriz de la última columna de A.2 |
| S-1 a S-5 | Lista de puntos por confirmar en la visita; S-3 va primero |

**Estado inicial de cada fila:**

| Respuesta | Estado |
|---|---|
| Sí, y lo puedo mostrar | Declarada sin evidencia, con la tarea «Carga la evidencia que nos dijiste que tienes» |
| Sí, pero no tengo el documento | Declarada sin evidencia |
| No | Pendiente [E-9] |
| No sé | Por determinar |
| Opción que no cuenta, o pregunta no mostrada | La que calcule el motor |

- Es un punto de partida: en cuanto el módulo de la NOM calcula la fila con sus propios datos, rige el módulo.
- Las preguntas de normas sin módulo (001, 002, 004, 006, 009, 018, 020, 025, 026, 029 y 036-1) no crean filas mientras esas filas no existan en MATRIZ_OBLIGACIONES. Las respuestas se conservan en el perfil del centro y crean la fila cuando se cargue.
- I-T-2 e I-T-3 no tienen fila: van a la lista de la visita. Con Axia CYA contratada, I-T-2 se confirma ahí.

---

## 8. Privacidad y conservación

- **Responsable:** AEXIS. Aviso integral: «Pantallas, informe y aviso de privacidad», 3.2, sin cambios; se publica en AUTODIAG_AVISO_URL, sin cuenta.
- **Antes de «Enviar informe» no se guarda nada en el servidor [E-12]:** ni respuestas ni datos de contacto a medio llenar. Se puede contar cuántas personas empiezan y terminan, sin identificarlas.
- **Con el envío se guarda:** datos de contacto, respuestas, versión del banco, versión del aviso mostrada, fecha y hora, y si rechazó el contacto comercial.
- **Conservación:** CONSERVACION_AUTODIAG_PROSPECTO (12 meses, por mes calendario) desde AUTODIAG_ENVIO_FECHA; si nunca se entregó, desde la solicitud. Al vencer se suprimen contacto, respuestas e informe, con constancia en la bitácora sin datos personales.
- **No alcanza** lo que ya pasó al centro de un cliente (7), que sigue las reglas de ese servicio.
- **ARCO y revocación:** llegan a AEXIS_CORREO_DATOS y se atienden en 6.1. Suprimir antes de tiempo deja la misma constancia. Rechazar el contacto comercial después no afecta el informe.
- **Accesos:** solo Administración AEXIS y Consultoría AEXIS. Ningún usuario de un cliente ve prospectos.

---

## 9. Diccionario de variables

Ninguna es de empresa, organigrama ni alta: no se pide nada a Axia RH.

### 9.1 Ya registradas o aprobadas

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| BANCO_AUTODIAGNOSTICO | Plataforma | Tabla con versión y vigencia por fila (Anexos A y B) | Cuestionario, informe y CUESTIONARIO_APLICABILIDAD |
| AUTODIAG_BANCO_VERSION | Plataforma | Texto (v1.2) | Se guarda con cada envío |
| UMBRALES_NOM | Plataforma | Tabla con vigencia | 2.1 |
| AUTODIAG_PRODUCTO | Evento | NOMs · REPSE | Separa avisos, informes, conservación y reportes. Pedida por Axia REPSE |
| AUTODIAG_PROSPECTO | Evento | Nombre, empresa, correo, teléfono, versión del aviso, fecha y hora | Envío; prueba del consentimiento |
| AUTODIAG_RESPUESTAS | Evento (prospecto y centro) | Respuesta por clave de pregunta, fecha, versión | Resultado, informe, paso al contratar |
| AUTODIAG_CONTACTO_COMERCIAL | Evento | Sí/No; Sí por omisión, No si marcó la casilla o lo pidió después | 6.1 |
| AUTODIAG_NOMBRE, AUTODIAG_EMPRESA, AUTODIAG_CORREO, AUTODIAG_FECHA | Derivadas | Texto o fecha | Correo e informe |
| AUTODIAG_SEMAFORO | Sistema | Rojo · Ámbar · Verde; por norma y general | 3.5; 4.2; 4.3 |
| AUTODIAG_NOMS_CON_PRUEBA, _ROJO, _AMBAR, _VERDE, _REVISION | Sistema | Enteros | 3.5; 4.2; 4.5 |
| AUTODIAG_PREGUNTAS_NO_EVALUADAS | Sistema | Lista de temas | 4.6 |
| AUTODIAG_AVISO_VERSION, AUTODIAG_AVISO_URL | Plataforma, por producto | Consecutivo y fecha; dirección pública | 3.6; pie del informe |
| CONSERVACION_AUTODIAG_PROSPECTO → AUTODIAG_PLAZO_CONSERVACION | Tabla de plazos → derivada | 12 meses calendario → «doce meses» | Supresión; aviso integral, 7 |
| AEXIS_RAZON_SOCIAL, AEXIS_DOMICILIO, AEXIS_CORREO_DATOS, AEXIS_CORREO_RESPUESTAS, AEXIS_MEMBRETE | Plataforma | Ya existen (diccionario, 11) | Aviso, correo e informe |
| MULTA_994_V_MIN_UMA, MULTA_994_V_MAX_UMA → _MIN_PESOS, _MAX_PESOS; UMA_FECHA | Tabla de cifras con vigencia → calculadas | Números; fecha | 4.8. **La UMA ya tiene tabla (diccionario, 5); la multa no:** el corte daba por hecho un encargo a Axia RH que no está en su archivo de encargos |

### 9.2 Nuevas

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| AUTODIAG_CENTRO | Evento | Texto, hasta 80 caracteres; opcional; solo con P03 = Sí | Correo, portada y lista de prospectos |
| AUTODIAG_HALLAZGOS | Sistema | Lista ordenada de 0 a 5 claves (5.4) | 4.4 |
| AUTODIAG_ENVIO_ESTADO, AUTODIAG_ENVIO_FECHA | Sistema | Estados de 6.2; fecha y hora | Reintentos; inicio de la conservación |
| AUTODIAG_CENTRO_VINCULADO | Evento | Referencia a un centro de la Empresa; la fija Consultoría AEXIS | 7 |
| AUTODIAG_LIMITE_DIARIO | Plataforma | Entero mayor que cero; valor inicial 10 | 6.3 |

---

## 10. Dependencias (encargos, por conducto de Cerebro)

| Con | Qué se pide | ¿Bloquea? |
|---|---|---|
| Axia Plataforma | Generar AUTODIAG-IN en el servidor, como excepción (0). **Atendido el 21/12/2026** (reglas v1.7, 1.1) | Ya no |
| Axia Plataforma | Tabla con vigencia para la multa de la LFT 994, fr. V. **Atendido el 21/12/2026** (diccionario v1.28, 15) | No: sin cifra no se imprime 4.8 |
| Axia Plataforma | Registrar las variables de 9.2 y AUTODIAG_PRODUCTO. **Atendido el 21/12/2026** (diccionario v1.28, 15) | No |
| Axia REPSE | F7 cita secciones del documento anterior: 1.1 a 1.7 pasan a 3.1 a 3.7; 3.1 pasa a 3.6; 3.2 no cambia. Su aviso simplificado tampoco lleva el domicilio de AEXIS (LFPDPPP 15, fr. I, y 16, fr. II) **Atendido el 21/12/2026** (F7 v1.2) | No |
| NOM-017 | Su aviso simplificado de visitantes tampoco llevaba el domicilio de la Empresa. Corregido por la conversación de la NOM-017 el 21/12/2026 | No |
| NOM-030 | CUESTIONARIO_APLICABILIDAD pasa a la v1.2 del banco. Para el uso interno solo cambian la ayuda de P01 y «No sé» en P16 y P17, que el motor ya trataba así (12.2) | No |
| Ficha de trabajo de pie | Preguntas de trabajo de pie, que entrarán como filas nuevas del banco | No |

---

## 11. Pendientes que no bloquean

| Pendiente | Mientras tanto |
|---|---|
| Preguntas de trabajo de pie (disposiciones en vigor el 03/03/2027) | Sin preguntas; al cargarse, el banco pasa a la versión siguiente |
| Preguntas de prueba para las normas del Anexo B.2 | «Requiere revisión», sin color |
| Claves de las normas sectoriales de P17 | El texto no las nombra |
| PROY-NOM-004-STPS-2020 y modificaciones de la NOM-002 y la NOM-011 | Rigen las vigentes; al publicarse, filas nuevas con vigencia |
| Revisar los pesos de I-019-4 e I-019-5 con las primeras respuestas reales | Peso 2 |

---

## 12. Casos de prueba

Los resultados se obtuvieron corriendo las reglas de la sección 5 con el banco del Anexo A. «Todo acreditable» es contestar «Sí, y lo puedo mostrar» en todo lo que se muestra. Salvo que se diga otra cosa, el perfil tiene P04 a P21 en No y las señales en No.

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Oficina de 10 personas, todo acreditable | **Verde**. 19 preguntas; 8 normas: 0 en rojo, 0 en ámbar, 8 en verde. Hallazgos: ninguno. El informe dice «No encontramos hallazgos graves». |
| 2 | Oficina de 60, con teletrabajo (P04) y contratistas (P05), todo acreditable | **Verde**. 27 preguntas; 9 normas: 0 en rojo, 0 en ámbar, 9 en verde. Hallazgos: ninguno. |
| 3 | Todo el perfil en Sí, 150 personas en el centro y 320 en la empresa, todo acreditable | **Verde**. 39 preguntas; 14 normas: 0 en rojo, 0 en ámbar, 14 en verde; 10 en revisión. Hallazgos: ninguno. 46 preguntas activas: entra el tope y se quitan las 7 de peso 1; la NOM-001, la NOM-025 y la NOM-026 no tienen color y aparecen en 4.6. |
| 4 | El caso 3 con S-4 en Sí | **Rojo**. 39 preguntas; 15 normas: 1 en rojo, 0 en ámbar, 14 en verde; 10 en revisión. Hallazgos: S-4. La NOM-001 se califica solo con la señal. |
| 5 | Oficina de 10, todo «Sí, pero no tengo el documento» | **Ámbar**. 19 preguntas; 8 normas: 0 en rojo, 8 en ámbar, 0 en verde. Hallazgos: I-030-1, I-030-2, I-019-1, I-019-2, I-035-1. Cada norma da exactamente 50 %: ámbar, no rojo. |
| 6 | Oficina de 10, todo «No sé» | **Rojo**. 19 preguntas; 8 normas: 8 en rojo, 0 en ámbar, 0 en verde. Hallazgos: I-030-1, I-030-2, I-019-1, I-019-2, I-035-1. |
| 7 | Oficina de 10, todo «No» | **Rojo**. 15 preguntas; 8 normas: 8 en rojo, 0 en ámbar, 0 en verde. Hallazgos: I-030-1, I-030-2, I-019-1, I-035-1, I-035-3. Con «No» en I-030-2 e I-019-1 no se muestran las que dependen de ellas. |
| 8 | NOM-019 con recorridos (I-019-2) sin documento e I-019-4 en No; lo demás acreditable | **Ámbar**. 19 preguntas; 8 normas: 0 en rojo, 1 en ámbar, 7 en verde. Hallazgos: I-019-2, I-019-4. NOM-019: 65 %. |
| 9 | El caso 8 con I-019-2 en No | **Rojo**. 19 preguntas; 8 normas: 1 en rojo, 0 en ámbar, 7 en verde. Hallazgos: I-019-2, I-019-4. Peso 3 en No: rojo, aunque dé 50 %. |
| 10 | S-1 en Sí y S-2 en No; lo demás acreditable | **Rojo**. 19 preguntas; 8 normas: 1 en rojo, 0 en ámbar, 7 en verde. Hallazgos: S-1. La NOM-019 queda en rojo por la señal (E-2). |
| 11 | S-1 en Sí y S-2 en Sí; todo acreditable | **Verde**. 19 preguntas; 8 normas: 0 en rojo, 0 en ámbar, 8 en verde. Hallazgos: S-1. El accidente sale como hallazgo sin cambiar el color. |
| 12 | S-3 en No sé; todo acreditable | **Rojo**. 19 preguntas; 8 normas: 0 en rojo, 0 en ámbar, 8 en verde. Hallazgos: S-3. Rojo general con todas las normas en verde; el texto de S-3 lo explica. |
| 13 | S-4 en Sí; todo acreditable | **Rojo**. 19 preguntas; 8 normas: 1 en rojo, 0 en ámbar, 7 en verde. Hallazgos: S-4. NOM-001: 25 %. |
| 14 | Solo falta el estudio de iluminación (I-025-1 en No) | **Rojo**. 19 preguntas; 8 normas: 1 en rojo, 0 en ámbar, 7 en verde. Hallazgos: I-025-1. Sin E-14, el informe en rojo diría que no hay hallazgos graves. |
| 15 | Solo falta la revisión de extintores (I-002-2 en No) | **Ámbar**. 19 preguntas; 8 normas: 0 en rojo, 1 en ámbar, 7 en verde. Hallazgos: I-002-2. NOM-002: 75 %. Entra por el paso 7. |
| 16 | 20 personas; I-035-4 con «Ningún resultado salió medio, alto o muy alto» | **Verde**. 22 preguntas; 8 normas: 0 en rojo, 0 en ámbar, 8 en verde. Hallazgos: ninguno. La opción no cuenta en el puntaje. |
| 17 | 15 personas en el centro | **Verde**. 20 preguntas; 8 normas: 0 en rojo, 0 en ámbar, 8 en verde. Hallazgos: ninguno. Se muestra I-019-5 (15 o más) y no I-035-2 (más de 15). |
| 18 | 16 personas en el centro | **Verde**. 22 preguntas; 8 normas: 0 en rojo, 0 en ámbar, 8 en verde. Hallazgos: ninguno. Se muestran I-019-5, I-035-2 e I-035-4. |
| 19 | 14 en el centro, 100 en la empresa | **Verde**. 19 preguntas; 8 normas: 0 en rojo, 0 en ámbar, 8 en verde. Hallazgos: ninguno. No se muestra I-T-5. |
| 20 | 14 en el centro, 101 en la empresa; I-T-5 en No | **Ámbar**. 20 preguntas; 8 normas: 0 en rojo, 1 en ámbar, 7 en verde. Hallazgos: I-T-5. Obligaciones generales en ámbar mueve el color general (E-1). |
| 21 | P21 en No sé; todo acreditable | **Verde**. 23 preguntas; 9 normas: 0 en rojo, 0 en ámbar, 9 en verde. Hallazgos: ninguno. NOM-017 activa, con el motivo de «No sé». |
| 22 | P10 en No sé; todo acreditable | **Verde**. 25 preguntas; 10 normas: 0 en rojo, 0 en ámbar, 10 en verde; 3 en revisión. Hallazgos: ninguno. NOM-018 y NOM-017 con prueba; NOM-005, NOM-010 y NOM-022 en revisión. |
| 23 | P16 en No sé; todo acreditable | **Verde**. 19 preguntas; 8 normas: 0 en rojo, 0 en ámbar, 8 en verde; 1 en revisión. Hallazgos: ninguno. «Además, hay una norma que le aplica o puede aplicarle…», en singular. |
| 24 | P02 menor que P01 | No avanza; mensaje de 3.2. |
| 25 | Cambia P11 de Sí a No después de contestar I-009-1 en No | I-009-1 e I-009-2 dejan de mostrarse y de contar. |
| 26 | Casilla «No deseo que AEXIS me contacte» marcada | Recibe el informe igual; la lista dice «No contactar para ofrecer servicios» y no sale en exportaciones comerciales. |
| 27 | Cierra la página en el resultado gratuito | No queda nada en el servidor. |
| 28 | P03 en Sí y centro «Bodega Norte» | El centro aparece en el correo y en la portada; el informe advierte que vale solo para ese centro. |
| 29 | Se publica el banco v1.3 mientras alguien contesta con la v1.2 | Termina con la v1.2; su informe dice v1.2 y no cambia después. |
| 30 | Falta la cifra vigente de la multa | El informe sale sin 4.8; aviso a Administración AEXIS. |
| 31 | El correo rebota | Estado «Rebotado»; aviso a Consultoría AEXIS; la conservación corre desde la solicitud. |
| 32 | Enlace de I-T-1 | Abre el autodiagnóstico REPSE en la ruta de contratante, sin datos. |
| 33 | Contrata a los 3 meses con I-030-1 «Sí, y lo puedo mostrar», I-019-1 en No e I-035-1 en No sé | N030-01 «Declarada sin evidencia» con tarea de carga; N019-01 y N019-06 «Pendiente»; N035-01 y N035-08 «Por determinar». Nada en «Cumple». |
| 34 | Contrata a los 14 meses | Los datos ya se suprimieron; el centro empieza sin precarga. |
| 35 | Contrata y el alta del centro da 22 personas, pero P01 decía 14 | Rige 22; Consultoría ve la diferencia. |

---

## Anexo A. Banco de preguntas v1.2 (carga inicial)

Cambios frente a la v1.1 de la hoja: los de E-3, E-4, E-10 y E-11; los umbrales pasan a marcas de UMBRALES_NOM; las notas del informe de I-017-2 e I-037-2 salen de la columna del hallazgo y van a 4.7. Las demás preguntas, pesos y fundamentos no cambian. El cotejo de cada numeral está en la hoja.

### A.1 Bloque 1 — Perfil del centro

Opciones Sí / No / No sé, salvo P01 y P02 (número) y P03 (Sí / No). «IC» = se usa en una instalación de cliente (solo uso interno).

| Clave | Pregunta | Activa | Fundamento | IC |
|---|---|---|---|---|
| P00 | (Regla, no se muestra) Se activan en todo centro de trabajo | NOM-001, NOM-002, NOM-019, NOM-025, NOM-026, NOM-030, NOM-035 y Obligaciones generales | Cada una dice en su numeral 2 que aplica en todos los centros de trabajo (NOM-026 con las exclusiones de 2.2) | No |
| P01 | ¿Cuántas personas de su empresa trabajan en este centro? (No cuente a contratistas ni a personal de proveedores.) | Tramos (2.1): I-019-5, I-035-2 e I-035-4 | NOM-035 num. 2; NOM-030 4.1.1, 4.4.1, 6.2 y 7.2; NOM-019 7.1 | No |
| P02 | ¿Cuántas personas tiene la empresa en total, sumando todos sus centros? | I-T-5 | LFT 504, fr. II a IV | No |
| P03 | ¿La empresa tiene más de un centro de trabajo (sucursal, planta, bodega, oficina)? | Avisos de varios centros; campo de 3.6 | Decisión del usuario (27/11/2026); los tramos de las NOMs se cuentan por centro | No |
| P04 | ¿Alguna persona trabaja desde su casa u otro lugar fuera del centro más del {{UMBRAL_TELETRABAJO_PORC}} % de su tiempo de trabajo? | NOM-037 | NOM-037 num. 2 (patrones con personas teletrabajadoras); definición de teletrabajo en LFT 330-A | No |
| P05 | ¿Entran a trabajar a este centro personas de otras empresas (mantenimiento, limpieza, vigilancia, obras, servicios especializados)? | I-T-1 y enlace REPSE | RFSST 7, fr. XX; NOM-017 5.8 y 5.10; NOM-029 5.18; NOM-006 5.5 | No |
| P06 | ¿Se usan máquinas o equipos con partes en movimiento (bandas, engranes, cuchillas, prensas, sierras, herramientas fijas)? | NOM-004; P20 | NOM-004-STPS-1999 num. 2 | Sí |
| P07 | ¿Se usan montacargas, patines eléctricos, grúas, polipastos u otra maquinaria para mover o almacenar materiales? | NOM-006; P20 | NOM-006-STPS-2023 num. 2 (centros donde se almacenen y manejen materiales con maquinaria) | Sí |
| P08 | ¿Alguien carga, empuja o arrastra a mano objetos de {{UMBRAL_CARGA_KG}} kg o más, más de una vez al día? | NOM-036-1; P20 | NOM-036-1-STPS-2018 num. 2 («de forma cotidiana (más de una vez al día)») y 2.1 (no aplica a cargas menores de 3 kg) | Sí |
| P09 | ¿Hay compresores de aire, calderas, autoclaves, recipientes criogénicos u otros equipos que trabajen a presión? (No cuentan extintores, cilindros portátiles ni tanques de gas LP.) | NOM-020; P20 | NOM-020-STPS-2011 2.1 y exclusiones de 2.2 (c, g, j, entre otras) | Sí |
| P10 | ¿Se usan, almacenan o trasvasan sustancias químicas peligrosas (solventes, combustibles, ácidos, cloro, productos de limpieza industrial, gases)? | NOM-018; en revisión: NOM-005, NOM-010 y NOM-022; P20 | NOM-018-STPS-2015 num. 2 (excluye productos terminados farmacéuticos, cosméticos, aditivos alimenticios y residuos peligrosos) | Sí |
| P11 | ¿Se trabaja a más de {{UMBRAL_ALTURA_M}} m de altura (techos, escaleras, andamios, plataformas, fachadas)? | NOM-009; P20 | NOM-009-STPS-2011 num. 2 y definición 4.33 | Sí |
| P12 | ¿Personal propio da mantenimiento a instalaciones eléctricas (tableros, cableado, subestación)? | NOM-029; P20 | NOM-029-STPS-2011 num. 2 | Sí |
| P13 | ¿Se suelda o se corta metal con flama o arco eléctrico? | En revisión: NOM-027; P20 | NOM-027-STPS-2008 | Sí |
| P14 | ¿Alguien entra a trabajar en espacios cerrados con salida difícil (cisternas, tanques, fosas, ductos)? | En revisión: NOM-033; P20 | NOM-033-STPS-2015 | Sí |
| P15 | ¿Hay ruido fuerte (hay que alzar la voz para hablar a un metro), calor o frío extremos, o vibraciones de herramientas o vehículos? | En revisión: NOM-011, NOM-015 y NOM-024; P20 | NOM-011-STPS-2001, NOM-015-STPS-2001, NOM-024-STPS-2001 | Sí |
| P16 | ¿Trabajan personas con discapacidad en este centro? | En revisión: NOM-034 | NOM-034-STPS-2016 | No |
| P17 | ¿En este centro se hacen obras de construcción, actividades agrícolas, mineras o forestales? | En revisión: norma de su sector | NOM-031-STPS-2011 y las sectoriales que correspondan | No |
| P18 | ¿Hay médico, enfermería o servicio médico en el centro, propio o contratado? | Nada en el público; perfil | RFSST 7, fr. V y 49 | No |
| P19 | ¿El centro tiene vigente el reconocimiento «Empresa Segura» del PASST o un Sistema de Administración de Seguridad en el Trabajo acreditado? | Nota de 4.7 | NOM-030 9.5 y 9.6 | No |
| P21 | ¿Alguna persona usa, o por su tarea debería usar, equipo de protección como calzado de seguridad, guantes, lentes, tapones, casco, cubrebocas o respirador, mandil o ropa especial? | NOM-017 (por P20) | NOM-017-STPS-2024 num. 2 (centros donde se requiera EPP) | Sí |
| P20 | (Regla, no se muestra) Equipo de protección personal: P21 o alguna de P06 a P15 en Sí o No sé | NOM-017 | NOM-017-STPS-2024 num. 2 (centros donde se requiera EPP) | Derivada |

**Ayudas:**
- **P01 [E-11]:** Si parte de su personal trabaja en las instalaciones de sus clientes, cuéntelo en el centro al que está adscrito.

**Uso de P18.** No cambia el resultado público: la obligación de contar con enfermería o convenio se pregunta en I-T-5. Pasa al perfil del centro al contratar.

### A.2 Bloque 2 — La prueba del inspector

«Se muestra si» usa las respuestas del bloque 1 y del propio bloque 2; «≠ No» incluye No sé. «NE» = no evidente. La última columna son las filas de la matriz al contratar (7).

**Responsable, diagnóstico y programa de seguridad** (NOM-030-STPS-2009)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-030-1 | ¿Hay una persona designada por escrito como responsable de seguridad y salud de este centro? (Con menos de {{UMBRAL_030_PERSONAS}} personas, puede asumirlo el dueño o el representante.) | Siempre | 3 | Sí | No puede mostrar la designación por escrito de la persona responsable de seguridad y salud del centro | La NOM-030 aplica a todos los centros, sin importar su tamaño. Sin responsable designado nadie firma el diagnóstico ni el programa, y las demás NOMs quedan sin base. | Nombramiento o contrato que diga accesos, información y medios; o entrevista al patrón si él lo asume | NOM-030 4.1, 4.1.1 y 4.2; RFSST 48, fr. IV | N030-01 |
| I-030-2 | ¿Tienen un diagnóstico de seguridad y salud del centro y un programa de acciones actualizado en los últimos 12 meses? | Siempre | 3 | Sí | No puede mostrar un diagnóstico y un programa de seguridad y salud vigentes | El programa se actualiza al menos una vez al año: uno con más de 12 meses no acredita nada. Es el hueco más común. | Diagnóstico con los incisos que correspondan; programa o relación de acciones vigente | NOM-030 4.3, 6.1, 6.2, 4.4, 7.1, 4.4.1 y 7.2; RFSST 48, fr. I y II | N030-04 (TRAMO030 «≥100») o N030-05 («<100»); N030-06 |
| I-030-3 | ¿Puede demostrar que el diagnóstico y el programa se dieron a conocer al personal y a la comisión (acuse, acta, carteles)? | I-030-2 ≠ No | 2 | Sí | No puede probar que el diagnóstico y el programa se dieron a conocer | Sin evidencia documental, el inspector entrevista al personal y la NOM exige que el 90 % de las personas entrevistadas los conozca. | Acta de la comisión, acuses, folletos o carteles | NOM-030 4.5 y 9.2; RFSST 48, fr. VI y 45 | N030-12 |

**Comisión de seguridad e higiene** (NOM-019-STPS-2011)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-019-1 | ¿Existe el acta de constitución de la comisión de seguridad e higiene de este centro, actualizada si cambiaron sus integrantes? | Siempre | 3 | Sí | No puede mostrar el acta de constitución actualizada de la comisión de seguridad e higiene | La comisión es obligatoria en todo centro. Con menos de {{UMBRAL_019_PERSONAS}} personas basta una persona trabajadora y el patrón o su representante. | Acta de constitución con los datos del centro y las firmas; actas de actualización; entrevista a dos integrantes | NOM-019 5.1, 5.4, 7.1, 7.3 y 7.4 | N019-01, N019-06 |
| I-019-2 | ¿La comisión hace al menos un recorrido de verificación por trimestre, con su acta firmada, y tiene su programa anual de recorridos? | I-019-1 ≠ No | 3 | Sí | No puede mostrar los recorridos trimestrales de la comisión ni su programa anual | Los recorridos son al menos trimestrales y el programa anual se integra en los primeros 30 días naturales de cada año. Un acta de constitución sin actas de recorrido es una comisión que solo existe en papel. | Programa anual de recorridos; actas de recorrido con el contenido del 9.12 | NOM-019 5.5, 5.6, 9.3, 9.5 y 9.12 | N019-10, N019-11, N019-13 |
| I-019-3 | ¿Los integrantes de la comisión recibieron capacitación en el último año? | I-019-1 ≠ No | 2 | No | No puede mostrar la capacitación anual de los integrantes de la comisión | La capacitación de los integrantes es al menos anual, y los nuevos reciben inducción inmediata. | Programa anual de capacitación y constancias | NOM-019 5.13 y 10.1 a 10.3 | N019-17 |
| I-019-4 | ¿Puede mostrar la solicitud que la Empresa hizo al sindicato, o la convocatoria al personal si no hay sindicato, para que designaran a sus representantes en la comisión? | I-019-1 ≠ No | 2 | Sí | No puede mostrar la solicitud para que el personal o el sindicato designara a sus representantes | Es la prueba que más se pierde y la única que protege a la Empresa si el personal no designa a sus representantes. | Solicitud con acuse del sindicato, o convocatoria publicada al personal | NOM-019 5.3; RFSST 45, fr. III | N019-04 |
| I-019-5 | ¿Los nombramientos de la coordinación y la secretaría de la comisión tienen menos de dos años, o se renovaron alternando esos cargos entre la Empresa y el personal? | P01 ≥ UMBRAL_019_PERSONAS e I-019-1 ≠ No | 2 | Sí | No puede mostrar que los cargos de la comisión están vigentes o se renovaron alternándolos | Con {{UMBRAL_019_PERSONAS}} o más personas, los nombramientos duran dos años y la coordinación y la secretaría se alternan entre las dos representaciones. Una comisión con nombramientos vencidos se cuestiona en la inspección. | Acta de constitución o de actualización con la fecha de los nombramientos | NOM-019 9.1 | N019-09 |

**Riesgos psicosociales** (NOM-035-STPS-2018)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-035-1 | ¿Tienen por escrito una política de prevención de riesgos psicosociales y pueden demostrar que se dio a conocer a cada persona? | Siempre | 3 | Sí | No puede mostrar la política de prevención de riesgos psicosociales ni su difusión a cada persona | Aplica también en centros de {{UMBRAL_035_TRAMO1}} personas o menos. Tener la política no basta: hay que probar que cada persona la recibió. | Política firmada y evidencia de difusión | NOM-035 num. 2 a), 5.1 y 5.7 | N035-01, N035-08 |
| I-035-2 | ¿Aplicaron los cuestionarios de la NOM-035 a todo el personal (o a la muestra que corresponde) en los últimos dos años? | P01 > UMBRAL_035_TRAMO1 | 3 | No | No puede mostrar la evaluación de riesgos psicosociales de los últimos dos años | Con más de {{UMBRAL_035_TRAMO1}} personas hay que identificar y analizar los factores de riesgo con los cuestionarios, y repetir la evaluación periódicamente. | Resultados de la evaluación e informe | NOM-035 num. 2 b) y c), 7.7 y 7.9 | N035-02 (16-50) o N035-03 (>50); N035-11, N035-13 |
| I-035-3 | ¿Identificaron a las personas que vivieron acontecimientos traumáticos severos en el trabajo y las canalizaron para valoración? *Opción que no cuenta: «No ha ocurrido ninguno».* | Siempre | 2 | Sí | No puede mostrar cómo identificó y canalizó a quienes vivieron un acontecimiento traumático severo | Es obligatorio en todo centro, aun en los pequeños, y casi nadie lo tiene documentado. | Cuestionario de la Guía de referencia I y constancia de canalización | NOM-035 num. 2 a) (hasta 15 personas: 5.1, 5.4, 5.5, 5.7, 8.1 y 8.2) y 5.5; Guía de referencia I | N035-05 |
| I-035-4 | Si algún resultado salió medio, alto o muy alto: ¿tienen un programa de intervención con acciones, responsables y fechas? *Opción que no cuenta: «Ningún resultado salió medio, alto o muy alto».* | P01 > UMBRAL_035_TRAMO1 e I-035-2 = Sí (cualquiera de las dos opciones «Sí») | 2 | Sí | No puede mostrar el programa de intervención que exige el resultado de la evaluación | Basta un cuestionario con resultado medio o más para que el programa sea obligatorio. | Programa de intervención y registros de su avance | NOM-035 8.4; Guías II.4 y III.4 | N035-15 |

**Prevención de incendios** (NOM-002-STPS-2010)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-002-1 | ¿Está determinado por escrito si el riesgo de incendio del centro es ordinario o alto? | Siempre | 2 | Sí | No puede mostrar la clasificación del riesgo de incendio del centro | De esa clasificación depende si las brigadas, las alarmas y los sistemas fijos son obligatorios. | Clasificación del riesgo de incendio del centro o por áreas | NOM-002 5.1, 5.6 y 5.10 | — |
| I-002-2 | ¿Hay registro de la revisión mensual de los extintores? | Siempre | 2 | No | No puede mostrar la revisión mensual de los extintores | Los extintores se revisan cada mes y se registra; tenerlos cargados no basta. | Programa anual de revisión mensual y registro de resultados | NOM-002 7.2 y 7.3 | — |
| I-002-3 | ¿Hicieron un simulacro de incendio en el último año, con planeación por escrito y registro de resultados? | Siempre | 2 | No | No puede mostrar la planeación y el registro del simulacro de incendio del último año | Al menos un simulacro al año con riesgo ordinario y dos con riesgo alto, planeado por escrito y con registro. | Planeación y registro de resultados del simulacro | NOM-002 5.7, 10.2 y 10.3 | — |
| I-002-4 | ¿Existe un plan de atención a emergencias de incendio por escrito? | Siempre | 2 | No | No puede mostrar el plan de atención a emergencias de incendio | El plan es obligatorio en todo centro; con riesgo alto incluye además brigadas de primeros auxilios, comunicación y evacuación. | Plan de atención a emergencias | NOM-002 5.5, 8.2 | — |

**Edificio e instalaciones** (NOM-001-STPS-2008)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-001-1 | ¿Hay registro de la revisión del edificio y las instalaciones de los últimos 12 meses, y de la que se hace tras un sismo, inundación u otro evento? | Siempre | 1 | Sí | No puede mostrar la revisión anual del edificio y las instalaciones | La verificación ocular es cada 12 meses y después de cada evento que pueda dañar el centro, con registro que se conserva un año. | Bitácora o actas de verificación ocular | NOM-001 5.2 y 5.3 | — |

**Iluminación** (NOM-025-STPS-2008)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-025-1 | ¿Tienen el informe de reconocimiento y evaluación de los niveles de iluminación del centro? | Siempre | 1 | Sí | No puede mostrar el estudio de iluminación del centro | Aplica a todo centro, incluidas las oficinas. La puede hacer la propia Empresa; un laboratorio acreditado es opcional. | Informe de resultados de la evaluación | NOM-025 5.3, 5.4, 5.5 y 13.1 | — |

**Colores y señales de seguridad** (NOM-026-STPS-2008)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-026-1 | ¿Puede mostrar constancias de que el personal fue capacitado para entender las señales de seguridad del centro? | Siempre | 1 | Sí | No puede mostrar la capacitación del personal en las señales de seguridad | Colocar señales no basta: la NOM pide capacitar al personal en su interpretación y dar mantenimiento a la señalización. | Constancias, diplomas o programas de capacitación; programa de mantenimiento | NOM-026 5.2 y 5.3 | — |

**Equipo de protección personal** (NOM-017-STPS-2024)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-017-1 | ¿Tienen por escrito el análisis de riesgos por puesto y área que justifica el equipo de protección que se entrega? | P20 activa | 3 | No | No puede mostrar el análisis de riesgos que justifica el equipo de protección de cada puesto | Sin análisis por puesto, la entrega de equipo no se puede justificar ante el inspector, y todo lo demás de la NOM depende de él. | Análisis de riesgos por puesto y área con los incisos a) a g) del 5.1, firmado por quien lo hizo; determinación del equipo por puesto | NOM-017-STPS-2024 5.1 y 5.2 | N017-01, N017-02 |
| I-017-2 | ¿Cada persona firma cuando recibe o le reponen su equipo de protección, y lo puede mostrar? | P20 activa | 2 | Sí | No puede mostrar la firma de cada persona al recibir o reponer su equipo de protección | Entregar el equipo no basta: hay que probar con la firma de cada persona qué recibió y cuándo se le repuso. | Registro de entrega y reposición con nombre y firma de quien recibe | NOM-017-STPS-2024 5.12 | N017-19 |
| I-017-3 | ¿Hay registro de la capacitación en el uso del equipo de protección, dada al ingresar y reforzada en los últimos dos años? | P20 activa | 2 | No | No puede mostrar la capacitación en el uso del equipo de protección | La capacitación se da antes de iniciar labores y se refuerza al menos cada dos años, con registro. | Registro de la capacitación y constancia de habilidades laborales (tabla del 9.3) | NOM-017-STPS-2024 5.9 | N017-14, N017-15 |
| I-017-4 | ¿Tienen equipo de protección para visitantes y para emergencias? | P20 activa | 1 | Sí | No puede mostrar equipo de protección para visitantes y emergencias | Quien visita áreas donde el equipo es obligatorio y quien atiende una emergencia también necesitan equipo, en cantidad suficiente según los planes de atención. | Existencias de equipo para visitantes y para atención a emergencias | NOM-017-STPS-2024 5.5 | N017-09, N017-10 |

**Teletrabajo** (NOM-037-STPS-2023)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-037-1 | ¿Tienen un listado actualizado de las personas que teletrabajan y una política de teletrabajo por escrito que se les dio a conocer? | P04 = Sí o No sé | 3 | Sí | No puede mostrar el listado de personas que teletrabajan ni la política de teletrabajo | El home office que rebasa el umbral de la ley es teletrabajo, y con él llega la NOM-037 aunque la empresa no lo llame así. | Listado de personas teletrabajadoras; política de teletrabajo | NOM-037 5.1 y 5.2 | N037-01, N037-03 |
| I-037-2 | ¿Tienen validada la lista de verificación de condiciones de seguridad del lugar donde teletrabaja cada persona? | P04 = Sí o No sé | 2 | Sí | No puede mostrar validadas las condiciones de seguridad de cada lugar de teletrabajo | Si la persona llena la lista por sí misma, la responsabilidad sigue siendo de la Empresa. | Listas de verificación validadas | NOM-037 5.4 y 5.5 | N037-05, N037-06 |
| I-037-3 | ¿Las personas que teletrabajan recibieron capacitación en seguridad y salud en el último año? | P04 = Sí o No sé | 1 | No | No puede mostrar la capacitación anual de quienes teletrabajan | La capacitación del teletrabajo es al menos anual. | Constancias de capacitación | NOM-037 5.9 | N037-11 |
| I-037-4 | ¿Cada persona que teletrabaja firmó la recepción de su silla y su equipo, o su negativa con motivos? | P04 = Sí o No sé | 2 | Sí | No puede mostrar la entrega firmada de la silla y el equipo de cada persona que teletrabaja | El inspector revisa el registro de lo que se entregó para teletrabajar. Sin la firma de recepción o de la negativa, la entrega no se puede acreditar. | Registro de entrega de silla y equipo firmado por la persona, o su negativa con motivos | NOM-037 5.7; LFT 330-K, fr. I | N037-09 |

**Carga manual** (NOM-036-1-STPS-2018)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-036-1 | ¿Tienen el análisis de los riesgos ergonómicos de las tareas en que se cargan, empujan o arrastran objetos? | P08 = Sí o No sé | 2 | Sí | No puede mostrar el análisis de riesgos de las tareas de carga manual | Basta cargar {{UMBRAL_CARGA_KG}} kg o más varias veces al día para que la NOM-036-1 aplique. | Análisis de factores de riesgo ergonómico por manejo manual de cargas | NOM-036-1 5.1 y cap. 7 | — |
| I-036-2 | ¿El personal que carga tiene exámenes médicos de vigilancia y capacitación reforzada en los últimos dos años, con registro? | P08 = Sí o No sé | 2 | No | No puede mostrar los exámenes médicos y la capacitación del personal que carga | Pide vigilancia a la salud del personal expuesto y capacitación al menos cada dos años, con registros. | Programa de vigilancia a la salud; registros de exámenes y de capacitación | NOM-036-1 5.3, 5.5, 5.6, 9.1, 9.2, 10.3 y 10.4 | — |

**Equipos a presión y calderas** (NOM-020-STPS-2011)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-020-1 | ¿Tienen un listado de los equipos a presión con la categoría de cada uno (I, II o III)? | P09 = Sí o No sé | 2 | Sí | No puede mostrar el listado de equipos a presión con su categoría | Sin clasificar los equipos no se sabe cuáles requieren programa de mantenimiento, personal capacitado o aviso a la STPS. | Listado actualizado con clasificación; expediente por equipo | NOM-020 5.1, 5.2, 5.3 y 8.1 | — |
| I-020-2 | ¿Cada equipo de categoría III tiene su número de control de la STPS y el dictamen de una unidad de verificación? *Opción que no cuenta: «No tenemos equipos de categoría III».* | P09 = Sí o No sé | 3 | Sí | No puede mostrar el número de control y el dictamen de los equipos a presión de categoría III | Un equipo de categoría III requiere aviso a la STPS con dictamen antes de operar. El trámite se simplificó en 2026; la obligación no cambió. | Número de control y dictamen de evaluación de la conformidad | NOM-020 5.13, 16.1, 16.4 y 16.5; Acuerdo de simplificación de trámites de la STPS (DOF 31/08/2026; trámite STPS-08-003) | — |
| I-020-3 | ¿Hay programa de revisión y mantenimiento, y personal capacitado para operar los equipos de categoría II y III? *Opción que no cuenta: «Solo tenemos equipos de categoría I».* | P09 = Sí o No sé | 2 | No | No puede mostrar el mantenimiento de los equipos a presión ni la capacitación de quien los opera | Los equipos de categoría II y III piden programa de revisión y mantenimiento, registros de operación y personal capacitado. | Programa, registros de operación y de mantenimiento, constancias | NOM-020 5.4, 5.15, 5.16, 5.17 y 10.1 | — |

**Identificación de sustancias peligrosas** (NOM-018-STPS-2015)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-018-1 | ¿Tienen las hojas de datos de seguridad en español de todas las sustancias peligrosas, a la mano en las áreas donde se usan? | P10 = Sí o No sé | 2 | Sí | No puede mostrar las hojas de datos de seguridad en español de sus sustancias peligrosas | Las hojas de datos deben estar en español y disponibles todo el tiempo donde se manejan las sustancias, no en una oficina. | Hojas de datos de seguridad; listado de sustancias | NOM-018 6.3, 6.4, 8.1 a) y 9.1 b) | — |
| I-018-2 | ¿Los recipientes y las áreas de almacenamiento están señalizados y el personal recibió capacitación en el último año? | P10 = Sí o No sé | 2 | No | No puede mostrar la señalización y la capacitación anual sobre sustancias peligrosas | La capacitación es al menos anual y se repite cada vez que entra una sustancia nueva. | Señalización; constancias de capacitación | NOM-018 6.5, 6.7 y 11.1 | — |

**Trabajos en altura** (NOM-009-STPS-2011)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-009-1 | ¿Quien trabaja en altura tiene examen médico del último año y, si usa andamios o plataformas de elevación, autorización por escrito? | P11 = Sí o No sé | 3 | No | No puede mostrar los exámenes médicos y las autorizaciones de quienes trabajan en altura | El examen médico es al menos anual para todo el personal que trabaja en altura; los andamios y las plataformas de elevación piden además autorización por escrito. Son de los incumplimientos que más pesan tras un accidente. | Exámenes médicos; autorizaciones por escrito | NOM-009 5.1, 5.3, 5.10 y 14.1 | — |
| I-009-2 | ¿Hay registro de la revisión de arneses, líneas de vida y andamios, al menos anual o la que indique el fabricante? | P11 = Sí o No sé | 2 | No | No puede mostrar la revisión de arneses, líneas de vida y andamios | La revisión es anual o la del fabricante, la que sea menor, y el registro se conserva al menos un año. | Programa y registros de revisión y mantenimiento | NOM-009 5.7, 5.8 y 7.14 | — |

**Mantenimiento eléctrico** (NOM-029-STPS-2011)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-029-1 | ¿Tienen el diagrama unifilar actualizado y el cuadro general de cargas de la instalación eléctrica? | P12 = Sí o No sé | 2 | Sí | No puede mostrar el diagrama unifilar actualizado y el cuadro general de cargas | Sin diagrama unifilar actualizado no se puede planear un mantenimiento eléctrico seguro, y el inspector lo pide primero. | Diagrama unifilar y cuadro general de cargas | NOM-029 5.3 | — |
| I-029-2 | ¿Quien da mantenimiento eléctrico tiene autorización por escrito y capacitación, y se trabaja con un plan de trabajo por actividad? | P12 = Sí o No sé | 3 | No | No puede mostrar la autorización, la capacitación y los planes de trabajo del mantenimiento eléctrico | El mantenimiento eléctrico solo lo hace personal capacitado; las actividades de mayor riesgo requieren autorización por escrito y cada actividad, plan de trabajo. | Autorizaciones, constancias de capacitación, planes de trabajo | NOM-029 5.2, 5.5, 5.13 y 5.17 | — |

**Montacargas y manejo de materiales** (NOM-006-STPS-2023)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-006-1 | ¿Hay un programa de revisión y mantenimiento de la maquinaria para mover materiales, con registros? | P07 = Sí o No sé | 2 | No | No puede mostrar el programa de mantenimiento de montacargas, grúas y equipos similares | Montacargas y grúas requieren programa de revisión y mantenimiento y registros de su ejecución. | Programa y registros | NOM-006-STPS-2023 5.1, 5.10 y 7.1 | — |
| I-006-2 | ¿Los operadores de montacargas o grúas están autorizados por la Empresa y tienen capacitación reforzada en los últimos dos años? | P07 = Sí o No sé | 3 | Sí | No puede mostrar que los operadores de montacargas o grúas están autorizados y capacitados | Solo opera quien la Empresa autorizó, y la capacitación se refuerza al menos cada dos años. | Autorizaciones; registro de capacitación | NOM-006-STPS-2023 7.4 k), 10.4 y 10.5 | — |

**Maquinaria y equipo** (NOM-004-STPS-1999)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-004-1 | ¿Tienen el estudio de riesgo de la maquinaria y un programa de seguridad para su operación y mantenimiento? | P06 = Sí o No sé | 2 | No | No puede mostrar el estudio de riesgo de la maquinaria y su programa de seguridad | El estudio de riesgo de la maquinaria es la base del programa específico que pide la NOM-004. | Estudio de riesgo potencial; programa específico de seguridad e higiene | NOM-004 5.2 y 5.3 a) | — |

**Obligaciones generales** (Ley Federal del Trabajo y Reglamento Federal de Seguridad y Salud en el Trabajo)

| Clave | Pregunta | Se muestra si | Peso | NE | Título del hallazgo | Por qué importa | Evidencia | Fundamento | Filas |
|---|---|---|---|---|---|---|---|---|---|
| I-T-1 | ¿Revisa por escrito que los contratistas cumplan las medidas de seguridad dentro de su centro (equipo de protección, capacitación, autorizaciones)? | P05 = Sí o No sé | 2 | Sí | No puede mostrar que supervisa la seguridad de los contratistas dentro de su centro | El Reglamento obliga a supervisar a los contratistas dentro del centro. En las inspecciones con enfoque de subcontratación, este punto se cruza con el REPSE. | Evidencia de supervisión y de comunicación de riesgos a contratistas | RFSST 7, fr. XX; NOM-017-STPS-2024 5.8 y 5.10; NOM-029 5.18; NOM-006-STPS-2023 5.5 | N030-25; con la NOM-017 activa, N017-13 y N017-17 |
| I-T-2 | ¿Las constancias de habilidades (DC-3) de los cursos de seguridad se generaron y están registradas? | Siempre | 2 | Sí | No puede mostrar que las constancias de los cursos de seguridad se registraron | La ley obliga a la Empresa a enviar a la STPS las listas de las constancias que expide, para su registro y control. Una constancia que no está en esas listas queda expuesta en la inspección. | Constancias DC-3 y acuse de las listas DC-4 | LFT 153-V | — |
| I-T-3 | Si hoy llegara un inspector, ¿podría reunir en una hora los documentos de seguridad de este centro, en papel o en digital? | Siempre | 1 | No | No podría reunir a tiempo los documentos de seguridad del centro | Cada NOM obliga a exhibir sus documentos cuando la autoridad los pide. Lo que no aparece en la visita cuenta como que no existe. | Expediente del centro | NOM-030 4.9; NOM-019 5.14; NOM-002 5.12; NOM-026 5.1 | — |
| I-T-4 | ¿Hay botiquín de primeros auxilios y personal capacitado para usarlo? | Siempre | 1 | No | No puede mostrar el botiquín y la capacitación en primeros auxilios | Botiquín y personal adiestrado son obligatorios en todo centro. | Botiquín; constancias de primeros auxilios | LFT 504, fr. I | N030-22 |
| I-T-5 | ¿La empresa tiene enfermería o un convenio con un sanatorio u hospital cercano? | P02 > UMBRAL_504_ENFERMERIA | 2 | Sí | No puede mostrar la enfermería o el convenio con un sanatorio u hospital | Con más de {{UMBRAL_504_ENFERMERIA}} personas en la empresa (sumando todos sus centros) se exige enfermería, y con más de {{UMBRAL_504_HOSPITAL}}, hospital, o un convenio con sanatorio acordado con las personas trabajadoras. | Enfermería instalada o convenio y acuerdo | LFT 504, fr. II, III y IV | N030-23 |

**Temas cortos de las preguntas de peso 1 (4.6):**

- I-001-1: la revisión anual del edificio y las instalaciones
- I-025-1: el estudio de iluminación
- I-026-1: la capacitación en señales de seguridad
- I-017-4: el equipo de protección para visitantes y emergencias
- I-037-3: la capacitación de quienes teletrabajan
- I-T-3: si podría reunir los documentos en una hora
- I-T-4: el botiquín y los primeros auxilios

### A.3 Bloque 3 — Señales de riesgo

| Clave | Pregunta | Se muestra si | Efecto |
|---|---|---|---|
| S-1 | ¿Hubo algún accidente de trabajo en este centro en los últimos 12 meses? | Siempre | Sí: muestra S-2; primer hallazgo. No sé: nota de 4.7 |
| S-2 | ¿Se investigó el accidente y quedaron por escrito sus causas y las medidas para que no se repita? | S-1 = Sí | No o No sé: completa el hallazgo de S-1 y cuenta en la NOM-019 (5.2) |
| S-3 | ¿Quedó pendiente alguna medida que ordenó la STPS en una inspección anterior? | Siempre | Sí o No sé: resultado general en rojo; hallazgo |
| S-4 | ¿Hay equipos, instalaciones o áreas que se sabe que están dañados o sin mantenimiento? | Siempre | Sí: hallazgo y cuenta en la NOM-001 (5.2). No sé: nota de 4.7 |
| S-5 | ¿Alguna persona ha presentado quejas sobre condiciones de seguridad, violencia o acoso en el trabajo? | Siempre | Sí: nota de quejas en 4.7. No sé: nota de 4.7 |

**Textos de los hallazgos de las señales:**

| Señal | Título | Por qué importa | Lo que pediría el inspector | Fundamento |
|---|---|---|---|---|
| S-1 (con S-2) | Hubo un accidente de trabajo en los últimos 12 meses | Un accidente puede motivar una inspección extraordinaria inmediata. [SI S-2 en No o No sé] Además, no hay constancia de que se investigaran sus causas: es lo primero que se revisa de la comisión. [FIN SI] | Acta de la comisión con las causas del accidente y las medidas para que no se repita | Lineamientos Operativos de Inspección Federal del Trabajo, 8.1, 8.2 m) y 10.1 a); NOM-019 5.9 y 9.12 |
| S-3 | Puede haber una medida pendiente de una inspección anterior | Una medida ordenada y sin atender es lo primero que revisa una inspección de comprobación. | El acta de la inspección anterior y la prueba de que cada medida se cumplió | Reglamento General de Inspección del Trabajo y Aplicación de Sanciones, art. 27, fr. III |
| S-4 | Hay equipos, instalaciones o áreas dañados o sin mantenimiento | El centro debe conservarse en condiciones seguras. Un daño conocido y sin atender se comprueba a simple vista en el recorrido del inspector. Este autodiagnóstico no puede valorar qué tan grave es: hace falta verlo. | Las instalaciones reparadas, o la orden de reparación con responsable y fecha | NOM-001 5.1 |

En S-1 y S-3, la respuesta «No sé» no agrega las notas de 4.4: su texto ya lo dice.

---

## Anexo B. Normas: nombre corto y motivo

En los motivos se imprime la versión «Sí» o la versión «No sé» según la respuesta. Si varias preguntas activan la misma norma, manda la que esté en Sí. «Igual» quiere decir que se imprime el mismo texto en los dos casos.

### B.1 Normas con prueba (en este orden)

| Orden | Nombre corto | Clave que se imprime | Pregunta | Motivo con «Sí» | Motivo con «No sé» |
|---|---|---|---|---|---|
| 1 | Responsable, diagnóstico y programa de seguridad | NOM-030-STPS-2009 | — | Aplica a todos los centros de trabajo. | — |
| 2 | Comisión de seguridad e higiene | NOM-019-STPS-2011 | — | Aplica a todos los centros de trabajo. | — |
| 3 | Riesgos psicosociales | NOM-035-STPS-2018 | — | Aplica a todos los centros de trabajo. | — |
| 4 | Prevención de incendios | NOM-002-STPS-2010 | — | Aplica a todos los centros de trabajo. | — |
| 5 | Edificio e instalaciones | NOM-001-STPS-2008 | — | Aplica a todos los centros de trabajo. | — |
| 6 | Iluminación | NOM-025-STPS-2008 | — | Aplica a todos los centros de trabajo. | — |
| 7 | Colores y señales de seguridad | NOM-026-STPS-2008 | — | Aplica a todos los centros de trabajo. | — |
| 8 | Equipo de protección personal | NOM-017-STPS-2024 | P20 | [SI P21 = Sí] Nos dijo que hay personas que usan, o deberían usar, equipo de protección. [FIN SI] [SI P21 ≠ Sí y alguna de P06 a P15 = Sí] En su centro hay tareas que suelen requerir equipo de protección. [FIN SI] | No sabe si en su centro hay tareas que requieran equipo de protección. |
| 9 | Teletrabajo | NOM-037-STPS-2023 | P04 | Nos dijo que hay personas que trabajan fuera del centro más del {{UMBRAL_TELETRABAJO_PORC}} % de su tiempo. | No sabe si hay personas que trabajen fuera del centro más del {{UMBRAL_TELETRABAJO_PORC}} % de su tiempo. |
| 10 | Carga manual | NOM-036-1-STPS-2018 | P08 | Nos dijo que se cargan, empujan o arrastran a mano objetos de {{UMBRAL_CARGA_KG}} kg o más. | No sabe si se cargan, empujan o arrastran a mano objetos de {{UMBRAL_CARGA_KG}} kg o más. |
| 11 | Equipos a presión y calderas | NOM-020-STPS-2011 | P09 | Nos dijo que hay equipos que trabajan a presión. | No sabe si hay equipos que trabajen a presión. |
| 12 | Identificación de sustancias peligrosas | NOM-018-STPS-2015 | P10 | Nos dijo que se usan, almacenan o trasvasan sustancias químicas peligrosas. | No sabe si se usan, almacenan o trasvasan sustancias químicas peligrosas. |
| 13 | Trabajos en altura | NOM-009-STPS-2011 | P11 | Nos dijo que se trabaja a más de {{UMBRAL_ALTURA_M}} m de altura. | No sabe si se trabaja a más de {{UMBRAL_ALTURA_M}} m de altura. |
| 14 | Mantenimiento eléctrico | NOM-029-STPS-2011 | P12 | Nos dijo que personal propio da mantenimiento a instalaciones eléctricas. | No sabe si personal propio da mantenimiento a instalaciones eléctricas. |
| 15 | Montacargas y manejo de materiales | NOM-006-STPS-2023 | P07 | Nos dijo que se usan montacargas, grúas u otra maquinaria para mover materiales. | No sabe si se usan montacargas, grúas u otra maquinaria para mover materiales. |
| 16 | Maquinaria y equipo | NOM-004-STPS-1999 | P06 | Nos dijo que se usan máquinas o equipos con partes en movimiento. | No sabe si se usan máquinas o equipos con partes en movimiento. |
| 17 | Obligaciones generales | Ley Federal del Trabajo y Reglamento Federal de Seguridad y Salud en el Trabajo | — | La ley y el reglamento las exigen además de las normas oficiales. | — |

### B.2 Normas sin prueba («requieren revisión»)

| Pregunta | Nombre corto | Clave que se imprime | Motivo con «Sí» | Motivo con «No sé» | Campo de aplicación consultado (no se imprime) |
|---|---|---|---|---|---|
| P10 | Manejo de sustancias químicas peligrosas | NOM-005-STPS-1998 (la sustituye la NOM-005-STPS-2025 en noviembre de 2029) | Nos dijo que se usan, almacenan o trasvasan sustancias químicas peligrosas. | No sabe si se usan sustancias químicas peligrosas. | Centros donde se manejen, transporten o almacenen sustancias químicas peligrosas |
| P10 | Contaminantes químicos en el ambiente | NOM-010-STPS-2014 | Le aplica si esas sustancias pasan al aire que respira el personal. | Igual | Centros donde existan agentes químicos contaminantes del ambiente laboral |
| P10 | Electricidad estática | NOM-022-STPS-2015 | Le aplica si esas sustancias son inflamables o explosivas, o si sus procesos generan cargas estáticas. | Igual | Áreas con sustancias inflamables o explosivas, o que puedan generar cargas estáticas |
| P13 | Soldadura y corte | NOM-027-STPS-2008 | Nos dijo que se suelda o se corta metal. | No sabe si se suelda o se corta metal. | Centros donde se realicen actividades de soldadura y corte |
| P14 | Espacios confinados | NOM-033-STPS-2015 | Nos dijo que se entra a trabajar en espacios cerrados con salida difícil. | No sabe si se entra a trabajar en espacios cerrados con salida difícil. | Centros donde se trabaje en espacios confinados (no aplica al buceo ni a minas subterráneas) |
| P15 | Ruido | NOM-011-STPS-2001 | Nos dijo que hay ruido fuerte, calor o frío extremos, o vibraciones. Le aplica si hay personal expuesto a ruido. | No sabe si hay ruido fuerte. Le aplica si hay personal expuesto a ruido. | Centros con personal expuesto a ruido |
| P15 | Calor o frío extremos | NOM-015-STPS-2001 | Le aplica si el calor o el frío pueden alterar la temperatura corporal del personal. | Igual | Exposición que lleve la temperatura corporal fuera del rango que fija la norma |
| P15 | Vibraciones | NOM-024-STPS-2001 | Le aplica si la maquinaria o los vehículos transmiten vibraciones al cuerpo o a los brazos. | Igual | Vibraciones que afecten a las personas en cuerpo entero o extremidades superiores |
| P16 | Personas trabajadoras con discapacidad | NOM-034-STPS-2016 | Nos dijo que trabajan personas con discapacidad en el centro. | No sabe si trabajan personas con discapacidad en el centro. | Centros donde laboren personas con discapacidad; el 5.2 depende además de tener más de 50 personas |
| P17 | Norma de su sector | (sin clave) | Por la actividad de su centro le aplica una norma de su sector. | No sabe si en su centro se hacen obras de construcción o actividades agrícolas, mineras o forestales. Si es así, le aplica una norma de su sector. | Sin cotejar |

---

## Impacto en el sistema

- **Nuevas:** AUTODIAG_CENTRO, AUTODIAG_HALLAZGOS, AUTODIAG_ENVIO_ESTADO, AUTODIAG_ENVIO_FECHA, AUTODIAG_CENTRO_VINCULADO y AUTODIAG_LIMITE_DIARIO (9.2), todas de evento, sistema o plataforma. Documento AUTODIAG-IN.
- **Banco:** pasa a v1.2, con columnas nuevas: título del hallazgo, opción que no cuenta, tema corto, filas al contratar, nombre corto y motivo.
- **Sin variables** de empresa, organigrama ni alta.
