# Autodiagnóstico NOMs — Pantallas, informe y aviso de privacidad del prospecto

> **Sustituido en parte (21/12/2026).** Las secciones 1 (pantallas), 2 (informe), 3.1 (aviso simplificado) y 4 (impacto) las sustituye «Autodiagnóstico NOMs - Especificación para programación» v1.0, aprobada por el usuario el 21/12/2026. De este documento solo se programa la **sección 3.2 (aviso integral)**.

Conversación Autodiagnóstico NOMs · 18/12/2026 · Estado: **aprobado por el usuario el 19/12/2026 (provisional)**, incluidas la finalidad comercial que se puede rechazar, AEXIS como responsable del aviso y la conservación de 12 meses. Usa las reglas de la hoja «Autodiagnóstico NOMs – Banco de preguntas» (https://claude.ai/artifact/QiFXVwVTtQkiPHB6e9W4Rx), aprobadas por el usuario (provisionales) el 19/12/2026, incluidas las aclaraciones de R05.

Convenciones: variables {{MAYÚSCULAS_CON_GUION_BAJO}}; condiciones [SI …] … [FIN SI], que no se imprimen; Arial; PDF generado en el servidor. La versión pública y el informe llevan la marca AEXIS (R14; C15 del mapa: el informe del autodiagnóstico es documento con membrete de AEXIS). La marca Axia no aparece.

---

## 1. Pantallas del cuestionario público

Flujo: Inicio → Bloque 1 (perfil) → Bloque 2 (prueba del inspector) → Bloque 3 (señales de riesgo) → Resultado gratuito → Datos para el informe → Confirmación. Una pregunta por pantalla en el teléfono; hasta cinco por pantalla en la computadora. Barra de avance por bloque. Sin cuenta ni contraseña.

### 1.1 Inicio

**Título:** Si hoy llegara un inspector de la STPS a su centro de trabajo, ¿qué no podría acreditar?

**Texto:** Este autodiagnóstico revisa las normas oficiales mexicanas de seguridad y salud en el trabajo que le aplican a su centro y le pregunta, por cada una, si tiene la evidencia que pediría un inspector. Le toma unos diez minutos. No necesita crear una cuenta.

Al terminar verá, sin dar ningún dato, el resultado general de su centro. Si quiere el informe con los hallazgos y lo que pediría el inspector, se lo enviamos por correo.

- Responda por **un solo centro de trabajo**: la planta, sucursal, oficina o bodega donde está. Si su empresa tiene varios, evalúe cada uno por separado.
- «No sé» es una respuesta válida. Cuenta como algo que hay que revisar, nunca como cumplimiento.

[Botón] Empezar

### 1.2 Bloque 1 — Su centro de trabajo

**Entrada del bloque:** Primero, unas preguntas sobre su centro. Con ellas sabemos qué normas le aplican. No hay respuestas buenas ni malas.

Preguntas: P01 a P19 y P21 de la hoja «Perfil», en ese orden; P20 no se muestra (es derivada). Las cifras de las preguntas (por ejemplo, 3 kg, 1.80 m o 40 %) se toman de UMBRALES_NOM (R12).

**Validaciones:**
- P01 y P02: número entero mayor que cero. Si P02 < P01: «El total de la empresa no puede ser menor que el personal de este centro.»
- P01 en blanco no deja avanzar: «Necesitamos este dato para saber qué le aplica. Si no lo sabe exacto, escriba un aproximado.»

**Ayuda de «No sé» (bajo cada pregunta Sí / No / No sé):** Si no está seguro, elija «No sé». Le mostraremos las preguntas de esa norma para que lo revise.

### 1.3 Bloque 2 — La prueba del inspector

**Entrada del bloque:** Ahora, por cada norma que le aplica, le preguntamos por la evidencia. El inspector no pregunta si «lo hace»: pide verlo.

**Opciones (R01), con su ayuda:**
- **Sí, y lo puedo mostrar** — tiene el documento o el registro y lo encontraría hoy.
- **Sí, pero no tengo el documento** — se hace, pero no hay papel o archivo que lo pruebe.
- **No**
- **No sé**

Encabezado de cada grupo: el nombre corto de la norma en lenguaje común (por ejemplo, «Comisión de seguridad e higiene»), con la clave de la NOM en letra pequeña. Las preguntas que se muestran salen de la columna «Se muestra si» y, si el perfil activa más de 40, solo las de peso 2 y 3 (R11).

En I-020-2 se agrega la opción «No tenemos equipos de categoría III», que no cuenta en el puntaje.

### 1.4 Bloque 3 — Señales de riesgo

**Entrada del bloque:** Para terminar, cinco preguntas que no dependen de ninguna norma en particular, pero que cambian la prioridad de lo que tiene que atender.

Preguntas: S-1 a S-5 de la hoja «Señales de riesgo» (S-2 solo si S-1 es Sí). Opciones Sí / No / No sé.

### 1.5 Resultado gratuito (sin datos)

**Título según AUTODIAG_SEMAFORO general (R04):**
- Rojo: **Su centro tiene puntos que hoy no podría acreditar ante un inspector.**
- Ámbar: **Su centro cumple en parte, pero le falta evidencia.**
- Verde: **Su centro podría acreditar lo que revisamos.**

**Debajo:** Le aplican {{AUTODIAG_NOMS_CON_PRUEBA}} normas que evaluamos: {{AUTODIAG_NOMS_ROJO}} en rojo, {{AUTODIAG_NOMS_AMBAR}} en ámbar y {{AUTODIAG_NOMS_VERDE}} en verde. [SI AUTODIAG_NOMS_REVISION > 0] Además, le aplican {{AUTODIAG_NOMS_REVISION}} normas que este autodiagnóstico no evalúa y que requieren revisión. [FIN SI]

[SI S-3 en Sí o No sé] Nos dijo que puede haber una medida pendiente de una inspección anterior. Es lo primero que revisa una inspección de comprobación, por eso el resultado general es rojo. [FIN SI]

[SI P03 = Sí] Este resultado vale solo para el centro que evaluó. [FIN SI]

**Llamado al informe:** El informe le dice cuáles son sus principales hallazgos, qué documento pediría el inspector en cada uno y qué normas le aplican y por qué. Se lo enviamos por correo.

[Botón] Recibir el informe · [Enlace] Volver a empezar

Nota para programación: esta pantalla no muestra los colores por NOM ni los hallazgos; eso va en el informe (decisión del usuario, 27/11/2026).

### 1.6 Datos para el informe

**Título:** ¿A dónde le enviamos el informe?

Campos (AUTODIAG_PROSPECTO), todos obligatorios: Nombre · Empresa · Correo electrónico · Teléfono.

**Aviso simplificado** (sección 3.1) arriba del botón, con su enlace al integral.

Casilla, sin marcar: ☐ No deseo que AEXIS me contacte para ofrecerme sus servicios.

[Botón] Enviar informe

Validaciones: correo con formato válido; teléfono de 10 dígitos. El sistema guarda con las respuestas la versión del banco (AUTODIAG_BANCO_VERSION, R15), la del aviso mostrado y la fecha y hora.

### 1.7 Confirmación

Listo. Le enviamos el informe a {{AUTODIAG_CORREO}}. Si no lo ve en unos minutos, revise su carpeta de correo no deseado.

Si quiere que revisemos su centro con usted, responda ese correo.

---

## 2. Informe por correo

Documento PDF con membrete de AEXIS (AEXIS_MEMBRETE). Lo genera el sistema con las respuestas guardadas y la versión del banco con que se contestó (R15), así que se puede reproducir aunque el banco cambie.

### 2.1 Correo

**Asunto:** Su autodiagnóstico de seguridad y salud en el trabajo

**Cuerpo:** {{AUTODIAG_NOMBRE}}: le enviamos el informe del autodiagnóstico que respondió el {{AUTODIAG_FECHA}} para {{AUTODIAG_EMPRESA}}. En él encontrará sus principales hallazgos, lo que pediría un inspector en cada uno y las normas que le aplican. Si quiere revisarlo con nosotros, responda este correo.

Adjunto: informe en PDF.

### 2.2 Estructura del informe

**Portada.** Autodiagnóstico de cumplimiento de normas de seguridad y salud en el trabajo · {{AUTODIAG_EMPRESA}} · Fecha: {{AUTODIAG_FECHA}} · Versión del cuestionario: {{AUTODIAG_BANCO_VERSION}}.

**1. Cómo leer este informe** (texto fijo)
Este informe resume lo que usted respondió sobre un centro de trabajo. Le dice qué normas oficiales mexicanas de seguridad y salud en el trabajo le aplican y, en cada una, si podría mostrar la evidencia que pediría la autoridad en una inspección. No es un dictamen ni una opinión legal: se basa en sus respuestas y no revisa documentos ni instalaciones.

Los colores significan:
- **Verde:** podría acreditar lo que revisamos.
- **Ámbar:** cumple en parte o lo hace sin documento que lo pruebe.
- **Rojo:** falta algo que el inspector revisa primero, o no sabe si lo tiene.

[SI P03 = Sí] Su empresa tiene más de un centro de trabajo. Este resultado vale solo para el centro que evaluó; cada centro se evalúa aparte, porque las normas cuentan al personal por centro. [FIN SI] (R08)

**2. Resultado general** — color general y el conteo por color (mismo texto que 1.5).

**3. Resultado por norma** — tabla: Norma (nombre en lenguaje común y clave) · Color · Qué la activa (detonante del perfil). Orden: rojo, ámbar, verde; dentro de cada color, primero la NOM-030, la NOM-019 y la NOM-035. (R03)

**4. Sus principales hallazgos** — de 3 a 5, elegidos con R05. [SI no hay ninguno] No encontramos hallazgos graves en lo que nos respondió. [FIN SI] Para cada uno:
- **Título:** la pregunta convertida en afirmación de lo que falta (por ejemplo, «No hay acta de constitución de la comisión de seguridad e higiene»).
- **Por qué importa:** la columna «Hallazgo en el informe si falta».
- **Lo que pediría el inspector:** la columna «Evidencia que pediría el inspector».
- **Fundamento:** la columna «Fundamento».
- [SI la respuesta fue «Sí, pero no tengo el documento»] Usted dice que sí lo hace. Ante el inspector, lo que no se muestra cuenta como que no existe. [FIN SI]
- [SI la respuesta fue «No sé»] No sabe si lo tiene. Mientras no lo encuentre, cuéntelo como que no lo tiene. [FIN SI]

Si S-1 es Sí, el primer hallazgo es: **Hubo un accidente de trabajo en los últimos 12 meses.** Un accidente puede motivar una inspección extraordinaria inmediata. [SI S-2 en No o No sé] Además, no hay constancia de que se investigaran sus causas: es lo primero que se revisa de la comisión. [FIN SI]

**5. Otras normas que le aplican y requieren revisión** (R10) — lista sin color: norma y detonante («Nos dijo que se suelda o se corta metal: le aplica la NOM-027, que este autodiagnóstico no evalúa»). [SI P17 = Sí] Además, por la actividad de su centro le aplica una norma de su sector, que requiere revisión aparte. [FIN SI]

**6. Lo que no evaluamos por tiempo** (R11) [SI se aplicó el tope] Para que el cuestionario fuera breve, no le preguntamos por: {{AUTODIAG_PREGUNTAS_NO_EVALUADAS}}. No significa que estén cumplidas. [FIN SI]

**7. Notas por norma** — se imprimen solo si la NOM está activa:
- NOM-017: La NOM-017-STPS-2008 dejó de tener efectos el 28/09/2025. Los formatos y procedimientos de equipo de protección que la siguen citando están desactualizados. (nota de I-017-2)
- NOM-037: La lista de verificación del lugar de teletrabajo que llena la persona no basta: la valida la comisión de seguridad e higiene. (nota de I-037-2)
- [SI S-5 = Sí] NOM-035: Las quejas sobre violencia o acoso deben llegar por un mecanismo seguro y confidencial. Revise que su centro lo tenga. [FIN SI]

**8. Cuánto puede costar** (R07; texto fijo con cifras de tabla)
La Ley Federal del Trabajo sanciona al patrón que no observa las normas de seguridad e higiene con una multa de {{MULTA_994_V_MIN_UMA}} a {{MULTA_994_V_MAX_UMA}} veces la Unidad de Medida y Actualización por infracción; con el valor vigente al {{UMA_FECHA}}, de {{MULTA_994_V_MIN_PESOS}} a {{MULTA_994_V_MAX_PESOS}}. Es el rango que fija la ley; la autoridad determina la multa según la gravedad, el daño, la capacidad económica y la reincidencia. Este informe no calcula una multa.
Si una misma omisión afecta a varias personas trabajadoras, la ley prevé una sanción por cada una (advertencia del art. 992 aprobada por el usuario el 19/12/2026).

**9. Lo que no se ve sin visita** (R09; texto fijo)
Este autodiagnóstico no ve el estado físico de sus instalaciones, equipos y señales, ni mide ruido, iluminación o sustancias. Tampoco revisa el contenido de los documentos que nos dijo tener: un documento incompleto o desactualizado no acredita el cumplimiento. Para eso hace falta revisar el centro y su expediente.

**10. Siguiente paso** (texto comercial de AEXIS, fijo)
Si quiere que revisemos su centro y ordenemos la evidencia que le falta, responda el correo con el que recibió este informe.

**Pie:** Informe generado a partir de las respuestas del {{AUTODIAG_FECHA}}, versión {{AUTODIAG_BANCO_VERSION}} del cuestionario. Sus datos se tratan conforme al aviso de privacidad del autodiagnóstico ({{AUTODIAG_AVISO_URL}}).

---

## 3. Aviso de privacidad del prospecto

**Responsable: AEXIS**, no la Empresa: el autodiagnóstico público es una herramienta de AEXIS y el prospecto todavía no es cliente. Se sigue la estructura del aviso de visitantes de la NOM-017 (y, por él, del aviso de candidatos de Axia RH).

**Fuente:** Ley Federal de Protección de Datos Personales en Posesión de los Particulares, DOF 20/03/2025, última reforma DOF 14/11/2025 (texto de la Cámara de Diputados consultado el 18/12/2026): art. 7 (consentimiento tácito), 11 (finalidad nueva), 14 y 15 (contenido del aviso, fr. I a VI), 16 (aviso simplificado por medios electrónicos: fr. I a IV del art. 15 y dónde consultar el integral).

**Finalidad comercial:** ofrecer servicios de AEXIS no es necesario para enviar el informe, así que va como finalidad que requiere consentimiento y que la persona puede rechazar con la casilla de 1.6 (art. 15, fr. III). Aprobada por el usuario el 19/12/2026 (provisional).

### 3.1 Aviso simplificado (pantalla de datos)

{{AEXIS_RAZON_SOCIAL}} usará su nombre, empresa, correo y teléfono para enviarle el informe de este autodiagnóstico y, si no lo rechaza abajo, para ofrecerle sus servicios. Sus respuestas sobre el centro de trabajo sirven para preparar el informe. No le pedimos datos sensibles. Consulte el aviso de privacidad integral en {{AUTODIAG_AVISO_URL}}.

### 3.2 Aviso integral

#### Aviso de privacidad integral del autodiagnóstico de seguridad y salud en el trabajo

##### 1. Responsable
{{AEXIS_RAZON_SOCIAL}}, en lo sucesivo AEXIS, con domicilio en {{AEXIS_DOMICILIO}}, es responsable del tratamiento de los datos personales de quienes responden el autodiagnóstico en línea y piden su informe, conforme a la Ley Federal de Protección de Datos Personales en Posesión de los Particulares, en lo sucesivo la Ley. Para cualquier asunto sobre sus datos personales puede escribir a {{AEXIS_CORREO_DATOS}}.

##### 2. Datos personales que se tratan
- a) Identificación y contacto: nombre, empresa en la que trabaja, correo electrónico y teléfono.
- b) Respuestas del autodiagnóstico sobre el centro de trabajo, con la fecha y la hora en que se dieron.

AEXIS no trata datos personales sensibles. Las respuestas del autodiagnóstico se refieren al centro de trabajo y no a personas.

##### 3. Cómo se obtienen
Directamente de usted, en el formulario del autodiagnóstico.

##### 4. Finalidades necesarias
- a) Calcular el resultado y enviarle el informe a su correo.
- b) Atender las dudas que tenga sobre el informe, si nos escribe.
- c) Conservar la versión del cuestionario y sus respuestas para poder reproducir el informe.

##### 5. Finalidad que puede rechazar
- Contactarle para ofrecerle los servicios de AEXIS.

Si no desea esta finalidad, marque la casilla del formulario o escríbanos en cualquier momento al correo del apartado 1. Negarse no impide que reciba su informe.

##### 6. Comunicación de datos a terceros
AEXIS no comunica sus datos a terceros, salvo en los supuestos de excepción que prevé la Ley. Puede apoyarse en proveedores de servicios tecnológicos que traten los datos por su cuenta, obligados a guardar confidencialidad y a usarlos solo para prestar el servicio contratado.

##### 7. Conservación
AEXIS conservará sus datos durante {{AUTODIAG_PLAZO_CONSERVACION}} contados desde el envío del informe y después los suprimirá. Si su empresa contrata a AEXIS, las respuestas sobre el centro pasan a formar parte del servicio contratado y se rigen por el aviso y el contrato correspondientes.

##### 8. Derechos de acceso, rectificación, cancelación y oposición (ARCO)
Puede ejercerlos mediante solicitud al correo del apartado 1, con su nombre y medio para recibir la respuesta, copia de su identificación o del documento que acredite la representación, y la descripción de los datos y del derecho que ejerce. AEXIS responderá por el mismo medio dentro de los plazos de la Ley.

##### 9. Revocación, limitación y cambios
Puede revocar su consentimiento o limitar el uso de sus datos por el mismo medio. Los cambios a este aviso se publicarán en {{AUTODIAG_AVISO_URL}}; una finalidad nueva requerirá nuevamente su consentimiento. Si considera vulnerado su derecho a la protección de datos personales, puede acudir ante la Secretaría Anticorrupción y Buen Gobierno.

---

## 4. Impacto en el sistema

Todas son de plataforma o de evento del prospecto; ninguna es de empresa, organigrama ni alta (no se piden a Axia RH).

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| AUTODIAG_PROSPECTO (se amplía) | Evento | Nombre, empresa, correo (formato), teléfono (10 dígitos), AUTODIAG_AVISO_VERSION mostrada, fecha y hora | Envío del informe; prueba del consentimiento |
| AUTODIAG_CONTACTO_COMERCIAL | Evento | Sí/No; «No» si marcó la casilla o lo pidió después | Excluye al prospecto de contacto comercial |
| AUTODIAG_FECHA, AUTODIAG_NOMBRE, AUTODIAG_EMPRESA, AUTODIAG_CORREO | Derivadas de AUTODIAG_RESPUESTAS y AUTODIAG_PROSPECTO | Texto o fecha | Correo e informe |
| AUTODIAG_NOMS_CON_PRUEBA, _ROJO, _AMBAR, _VERDE, _REVISION | Sistema | Enteros | Pantalla 1.5 e informe, 2 |
| AUTODIAG_PREGUNTAS_NO_EVALUADAS | Sistema | Lista de las preguntas de peso 1 que quitó R11 | Informe, 6 |
| AUTODIAG_AVISO_VERSION, AUTODIAG_AVISO_URL | Plataforma | Consecutivo y fecha; URL pública | Aviso simplificado e integral |
| AEXIS_RAZON_SOCIAL, AEXIS_DOMICILIO, AEXIS_CORREO_DATOS | Plataforma (datos de AEXIS) | Texto; correo | Aviso integral. Ya existen (diccionario, 11). El informe sale a nombre de AEXIS con AEXIS_RAZON_SOCIAL; las respuestas a ese correo llegan a AEXIS_CORREO_RESPUESTAS (notificaciones de Axia Plataforma, 8.5, regla 7) |
| CONSERVACION_AUTODIAG_PROSPECTO → AUTODIAG_PLAZO_CONSERVACION | Tabla de plazos con vigencia → derivada | Mes calendario; propuesta 12 | Supresión automática con constancia en la bitácora; aviso, 7 |
| MULTA_994_V_MIN_UMA, MULTA_994_V_MAX_UMA, UMA_FECHA y sus valores en pesos | Tabla de cifras con vigencia de la base común (encargo ya vigente a Axia RH) | Números | Informe, 8 |

**Reglas:**
- **Enlace al autodiagnóstico REPSE (21/12/2026).** Con P05 en Sí o No sé, I-T-1 y su hallazgo en el informe ofrecen «Revise también si sus proveedores tienen su registro REPSE en orden», que abre el autodiagnóstico REPSE con la ruta de contratante preseleccionada (en su primera pregunta, RP01 = «Contrata servicios u obras especializados de otras empresas»). No pasa respuestas ni datos del prospecto de un autodiagnóstico al otro. A la inversa, el informe REPSE remite a este autodiagnóstico cuando el personal trabaja en instalaciones de clientes; de ahí se entra por el inicio (1.1), sin preselección.
- El botón «Enviar informe» exige los cuatro campos y que se haya mostrado el aviso simplificado.
- La supresión al vencer CONSERVACION_AUTODIAG_PROSPECTO no alcanza a las respuestas que ya pasaron a PERFIL_SST_CENTRO porque la empresa contrató (R13).
- El informe se guarda como PDF con su huella; no se regenera con una versión nueva del banco.
