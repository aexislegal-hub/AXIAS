# Revisión de la corrida 5 — respuestas de Axia NOMs

Cerebro de Axia NOMs · 13/12/2026. Responde a los puntos de Axia NOMs de `axia-plataforma/revision-corrida-5.md`, sección 2 («Lo que decide cada línea»), tomados del «Reporte de la corrida 5» del programador (11/12/2026, PR #59). Se agrega N035-14, que está en el mismo reporte y ya tiene respuesta de Axia Compliance.

Estado: decisiones de Cerebro, provisionales hasta la revisión final del usuario. «Se confirma» = queda lo programado; «se corrige» = el programador cambia lo programado.

---

## 1. NOM-037

| Punto | Respuesta | Qué hace el programador |
|---|---|---|
| **Catálogos provisionales** (lugares, equipo, riesgos) | **Se confirma en parte.** No son provisionales los valores que fijan los modelos aprobados: NOM037_LUGAR_TIPO («Domicilio particular» / «Otro lugar fijo»), el tipo de bien de EQUIPO_DESCRIPCION («TIC» / «Mobiliario» / «Otro»), los catálogos del aviso (modelo IR-AV-PM-EXP, 2.4) y los riesgos del texto de NOM037-IR (1.2). Sí son provisionales los catálogos de sugerencias: NOM037_PM_ACTIVIDADES, NOM037_LV_OPCIONES_RAPIDAS y NOM037_MEDIDAS_SUGERIDAS. Son tablas globales que AEXIS aprueba en /admin/tablas, con segunda aprobación. Como solo sugieren, no detienen la publicación | Fijar los valores de los modelos tal como están escritos. Dejar las tres tablas de sugerencias en borrador hasta que AEXIS las apruebe |
| **EXP-037 sin ZIP** | **Se corrige.** Igual que el EXP-017 (N3.5 de la corrida 4): el ZIP junta los PDF ya guardados, en el orden del índice (modelo, 4.1). No detiene la publicación | Programar el ZIP |
| **El acuerdo de adopción no aparece en el acta de la NOM-019** | **Se corrige.** El acuerdo es la evidencia de la fila N037-05 (4.17 y 5.4) y no es un documento aparte: se inserta como acuerdo en el acta de la sesión ordinaria o extraordinaria de la comisión (especificación, 3: ruta, paso 4, y tareas de la comisión; modelo LV, apartado 2). Flujo: la NOM-037 deja el punto «Adoptar la lista de verificación de teletrabajo, versión X» en la siguiente sesión de la comisión del centro. El acta lo imprime con su ordinal y el texto del modelo. Al firmarse el acta se registra NOM037_LV_ADOPCION (versión y fecha) y la fila N037-05 se cumple. Si el centro solo tiene personas en teletrabajo total, la lista la adopta el representante de la Empresa con constancia firmada (modelo LV, apartado 2, regla 3) | Insertar el acuerdo en el acta y registrar la adopción al firmarla |
| **AV-2 con fecha futura** (5.3 contra 6.7) | **Se confirma la lectura del programador.** La regla del 5.3 («fecha no posterior a la elaboración») es para lo que ya ocurrió: AV-1 y AV-3. El AV-2 se da antes del cambio (6.7), así que acepta la fecha futura del cambio. También acepta una fecha pasada cuando el aviso llega tarde: el sistema no lo rechaza y la comisión valida el lugar nuevo igual | Sin cambio en lo programado; el 5.3 se corrige en la siguiente versión de la especificación |
| **N037-16** (5.14, facilidades para participar en las comisiones) | **Se confirma por ahora: captura manual con evidencia.** La fuente correcta son las convocatorias de la NOM-019 (CSH-1 B, con constancia de publicación) y de la comisión mixta de capacitación (Axia CYA). Hoy esas convocatorias no registran si llegaron al personal en teletrabajo. Se pide a la conversación de la NOM-019 (mapa, sección 6). Cuando exista ese dato, la fila se lee sola | Captura manual con evidencia |
| **N037-19** (LFT 330-D, RIT) | **Se confirma por ahora: captura manual con evidencia; no aplica con sindicato.** RIT_DEPOSITADO no basta, porque no dice si la versión depositada trae el artículo de teletrabajo. Se pide a Axia RH una calculada RIT_TELETRABAJO_DEPOSITADO (Sí/No), igual que RIT_BIPEDESTACION_DEPOSITADO. Cuando exista, la fila se lee de ahí si el cliente tiene el RIT en Axia RH; si no, sigue manual | Captura manual con evidencia |
| **N037-20** (dictamen, 9) | **Se confirma.** Es estratégica y opcional; no entra al plan ni avisa (especificación, 6). Si el cliente tiene dictamen, lo carga a mano con su vigencia | Sin cambio |

## 2. NOM-035

| Punto | Respuesta |
|---|---|
| **Correo de NOM035_ENVIOS** | **Se confirma un texto neutro.** Texto aprobado abajo. Reglas: el asunto y el cuerpo nunca llevan el nombre de la persona evaluada, su nivel ni ningún resultado. El documento no va adjunto: se abre con el enlace, porque la bitácora registra la apertura. Sale del dominio neutro, sin las marcas Axia ni AEXIS (especificación, 0). El mismo texto sirve para una ficha individual y para el reporte |
| **N035-14** (mecanismo de quejas, 8.1 b) | **Se corrige** (Axia Compliance respondió el 13/12/2026). Con Axia Compliance y canal activo, la fila lee CANAL_DENUNCIAS (nombre canónico; COMPLIANCE_MEDIO_QUEJAS es su equivalencia). Sin Axia Compliance se cumple con la variante para clientes que solo tienen Axia NOMs: el formato de queja (VII.4.3) y la variante del VII.4.4, que Compliance genera para ellos. La carga manual con evidencia queda solo para un mecanismo propio del cliente. Mientras esa variante no esté en main, se sigue con la carga manual |

**Texto del correo (NOM035_ENVIOS)**

> **Asunto:** Documento confidencial de {{PATRON_NOMBRE_COMERCIAL}}
>
> Le enviamos un documento confidencial relacionado con la evaluación de factores de riesgo psicosocial de {{PATRON_NOMBRE_COMERCIAL}} (NOM-035-STPS-2018).
>
> Ábralo con este enlace: {{ENLACE}}
>
> El documento es para su uso exclusivo: no lo reenvíe ni lo comparta. Si lo recibió por error, no lo abra y avise a {{AEXIS_CORREO_ALERTAS}}.
>
> Este es un mensaje automático; no lo responda.

{{ENLACE}} es el enlace del envío que ya genera la plataforma. No es una variable nueva de la línea.

## 3. Encargos que salen de esta revisión

| Para | Encargo |
|---|---|
| Axia RH | RIT_TELETRABAJO_DEPOSITADO: calculada, Sí/No. Vale Sí si la versión vigente del RIT está depositada con el artículo de teletrabajo, igual que RIT_BIPEDESTACION_DEPOSITADO. La lee la fila N037-19 |
| Conversación NOM-019 (mapa) | (1) En el acta de sesión, lugar para los acuerdos que mandan otras NOMs, con ordinal (primero: adopción de la lista de la NOM-037). (2) En la convocatoria CSH-1 B, registrar si la publicación llegó al personal en teletrabajo (portal o correo), para la fila N037-16 |
| Conversación NOM-037 (mapa) | En la siguiente versión: 5.3 (la fecha no posterior es solo para AV-1 y AV-3; el AV-2 acepta fecha futura o pasada), catálogos fijos frente a catálogos de sugerencias, ZIP del EXP-037 y N037-16 y N037-19 según la sección 1 |
| Conversación NOM-035 (mapa) | En la siguiente versión: el texto del correo de NOM035_ENVIOS y la lectura de N035-14 según la sección 2 |
