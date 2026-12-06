# Axia NOMs — Corrida 2: ajustes de experiencia de uso

**06/12/2026 · Cerebro de Axia NOMs · Observaciones del usuario a la corrida 1 de experiencia.** Se programa sobre la corrida 1 (`corrida-1-experiencia-de-axia-noms.md`), que sigue vigente en todo lo que este documento no cambia. Las reglas generales de pantallas viven en `axia-plataforma/especificaciones/reglas-de-pantallas-y-documentos.md`; las de la sección 2 de este documento se pidieron a Axia Plataforma para todo el sistema y, mientras se incorporan allá, rigen en Axia NOMs como aquí se escriben.

No cambia reglas, estados, plazos ni cálculos. Cambia la forma de pantallas y un campo de la NOM-019 (sección 5).

---

## 1. Qué observó el usuario

| # | Pantalla | Problema | Corrección |
|---|---|---|---|
| 1 | Todas | El contenido ocupa dos tercios y deja un espacio vacío a la derecha: la pantalla parece recortada | 2.1 |
| 2 | «Configuración NOMs» | No se entiende: catálogo de responsables, toda la configuración de la NOM-035 y trece plazos internos en una sola página, con nombres técnicos | 3 |
| 3 | Asistentes (acta de la comisión y otros) | Todos los pasos están amontonados en una sola página; al guardar, la pantalla no lleva al siguiente paso y hay que volver al tablero para saber qué sigue | 2.2 |
| 4 | Botones | «Vista previa» aparece como texto suelto y se pierde; no se distingue la acción principal | 2.3 |
| 5 | NOM-030 · paso «Configura» de la NOM-035 | El usuario no pudo configurar la NOM-035 porque no entendió los campos | 4 |
| 6 | NOM-019 · acta de la comisión | Pide escribir «las funciones que motivan cada designación de la Empresa»; el usuario había pedido no preguntar lo que no hace falta | 5 |

---

## 2. Reglas nuevas de pantalla

### 2.1 Ancho completo

- Las pantallas usan todo el ancho disponible, con márgenes laterales iguales. No hay un ancho fijo que deje vacío un lado.
- En pantallas anchas (desde unos 1,280 px), el tablero se acomoda en columnas: «Primeros pasos» a todo lo ancho; debajo, gráfica y bandeja lado a lado, en partes iguales; debajo, las tarjetas de las NOMs, de tres a cuatro por renglón.
- En un asistente, el formulario va a la izquierda y la vista previa del documento a la derecha, siempre visible. En pantallas angostas, la vista previa pasa a un botón.
- En pantallas muy anchas (más de 1,600 px) el contenido puede limitarse a 1,600 px, centrado.

### 2.2 Un paso por pantalla y avance automático

- Cada asistente muestra **un solo paso a la vez**, con la barra de avance arriba («Paso 2 de 4 · Las personas trabajadoras designan»).
- El botón principal es **«Guardar y continuar»**: guarda y abre el siguiente paso del mismo asistente.
- Al terminar el último paso de un asistente, la pantalla dice qué se logró y ofrece el **siguiente paso de la ruta de la NOM** con un botón principal («Listo: la comisión quedó constituida. Siguiente: programa los recorridos»). Nunca deja a la persona sin un siguiente paso ni la obliga a volver al tablero.
- «Atrás» regresa al paso anterior sin perder lo capturado.
- Si un paso está bloqueado, se explica en una línea y el botón lleva a lo que lo bloquea (corrida 1, 4.1).

### 2.3 Jerarquía de botones

| Nivel | Uso | Forma |
|---|---|---|
| Principal | Una sola por pantalla: la que lleva adelante («Guardar y continuar», «Firmar», «Resolver», «Continuar: …») | Rojo de la marca, relleno |
| Secundario | Acciones útiles que no avanzan: «Vista previa», «Descargar», «Guardar borrador» | Contorno, con ícono, siempre visible junto a la principal |
| Terciario | Acciones raras o que deshacen: «Descartar», «Desactivar» | Texto en gris; las que borran piden confirmación |

«Vista previa» es siempre un botón secundario con ícono de ojo, nunca texto suelto. Los faltantes se muestran como lista que se puede pulsar y llevan al campo.

### 2.4 Configuración como preguntas

- La configuración se pregunta en lenguaje sencillo, una pregunta por pantalla, con la respuesta más común ya elegida.
- Lo que tiene valor por omisión y casi nunca se cambia (plazos internos, grupo mínimo, periodicidades) no se pregunta: va en **«Opciones avanzadas»**, cerradas, visibles solo para AEXIS.
- Nunca se muestra un nombre de variable ni una clave de fila.

---

## 3. «Configuración NOMs» se divide

| Hoy en «Configuración NOMs» | Pasa a | Cómo se ve |
|---|---|---|
| Catálogo de responsables | **«Responsables»**, única pantalla de configuración de toda la Empresa (botón del tablero) | Lista de tarjetas por responsable, con su tipo y el estado de su capacitación (semáforo). «Agregar responsable» abre un asistente de tres preguntas: ¿quién es? (persona del personal, la Empresa o un externo, con buscador del personal); ¿tiene cédula o registro? (opcional); sube su constancia (opcional; si falta, queda en ámbar «Sin constancia» con botón para subirla) |
| Configuración de la NOM-035 | **Paso 1 de la ruta de la NOM-035**, como asistente (sección 4) | — |
| Perfiles en la evaluación (casillas) | **Se elimina de Axia NOMs.** Los perfiles los asigna Axia Plataforma en «Usuarios» (usuarios y perfiles, catálogo común; contradicción C2 de su mapa). La jefatura sale del organigrama; el contacto de canalización y el validador de salud se eligen en el asistente de la sección 4 | — |
| «Activar la vista de empresa» | Lo decide AEXIS al emitir el reporte de cada evento | Casilla dentro del reporte, solo para AEXIS |
| Plazos internos (trece campos) | **«Opciones avanzadas»** de cada NOM, solo para AEXIS, cerradas por omisión. Valores por omisión ya aprobados | Cada plazo en la NOM que lo usa, con una línea que dice para qué sirve |

---

## 4. Asistente «Configura la evaluación» (NOM-035, paso 1 de su ruta)

Lo llena AEXIS (la especificación de la NOM-035 dice que la configura AEXIS). Si entra una persona de la Empresa, ve el paso con la etiqueta «Lo hace AEXIS» y su estado, sin poder editar. Cuatro pantallas:

| # | Pregunta en pantalla | Opciones y precarga | Variable que llena |
|---|---|---|---|
| 1 | **¿Quién es responsable de la evaluación?** «Firma el informe y responde por el método.» | Lista del catálogo de responsables, con AEXIS primero si el contrato lo incluye; su cédula, si la tiene, se muestra sola | NOM035_RESPONSABLE |
| 2 | **Si alguien necesita atención después de un hecho grave, ¿a dónde lo enviamos?** «Ocurre cuando la Guía I indica que la persona debe valorarse; es confidencial.» | Tres opciones: Unidad de medicina familiar del IMSS (o institución de seguridad social); Servicio médico de la Empresa; Profesional o institución externa (con nombre). Precarga según la medicina del trabajo de la NOM-030 (NOM030_DESTINO_CANALIZACION), si ya existe | NOM035_CANALIZACION_DESTINO |
| 3 | **¿Quién recibe el aviso confidencial y da seguimiento?** «Solo esta persona y AEXIS verán que alguien necesita atención. No debe ser su jefe directo.» | Una persona (del personal o externa, con correo); botón «Agregar otra» hasta tres. Si es externa, la plataforma le da un usuario temporal | NOM035_CONTACTO_CANALIZACION |
| 4 | **¿Quién atiende al personal y quién firma el programa?** | Tres campos precargados: dudas durante la aplicación (RH), consulta de resultados (RH), firma del programa (representante legal). Cada uno se cambia con un toque | NOM035_CONTACTO_DUDAS, NOM035_CONTACTO_CONSULTA, NOM035_FIRMANTE_PROGRAMA |

Al terminar: «Listo: la evaluación está configurada. Siguiente: ten tu política de prevención» (paso 2 de la ruta).

**Opciones avanzadas (AEXIS, cerradas):** grupo mínimo para mostrar resultados (5), periodicidad (24 meses), meses de anticipación de los avisos (3 y 1), plazo de canalización (3 días), plazo por cambio de tramo (30 días), vigencia del acceso a la Guía I individual (7 días).

---

## 5. NOM-019: no se pide justificar la representación de la Empresa

**Fundamento.** El 5.2 de la NOM-019 dice: «Designar a sus representantes para participar en la comisión que se integre en el centro de trabajo. Dicha designación deberá realizarse con base en las funciones por desempeñar.» Las funciones por desempeñar son las de la comisión, que el acta CSH-3 ya describe en su acuerdo TERCERO (coordinador, secretario, vocales o, en centros de menos de 15, las de cada representación). No hace falta que la Empresa escriba una justificación.

**Cambio (propuesta de Cerebro; encargo a la conversación de la NOM-019 para ajustar el modelo y la especificación):**
- Se elimina el campo «Funciones que motivan la designación» y su validación («Escribe las funciones que motivan cada designación de la Empresa»).
- La Empresa solo elige a sus representantes y, con 15 o más personas, su cargo.
- En CSH-3, acuerdo PRIMERO, la columna «Funciones que motivan la designación» se sustituye por «Cargo en la comisión», que se llena solo con el cargo (o «Integrante» con menos de 15), y el texto queda: «… designa como sus representantes, con base en las funciones por desempeñar en la comisión que se describen en el acuerdo TERCERO, a las personas siguientes».
- CSH_EMP_FUNCIONES deja de capturarse.

Mientras la conversación de la NOM-019 no publique el modelo ajustado, se programa así: sin el campo, sin la validación y con la columna «Cargo en la comisión».

---

## 6. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Abrir el tablero en una pantalla de 1,920 px | Sin espacio vacío a la derecha: gráfica y bandeja lado a lado ocupan el ancho |
| 2 | Abrir el acta de la comisión | Un paso por pantalla con barra de avance; «Vista previa» visible como botón con ícono |
| 3 | Terminar el acta de la comisión | Mensaje de logro y botón principal «Siguiente: capacita a la comisión» (o el paso que siga en la ruta) |
| 4 | Constituir la comisión con la Empresa representada por una persona | No se pide justificación; el acta imprime su cargo en la comisión |
| 5 | Entrar a «Responsables» | Solo el catálogo de responsables; sin plazos ni configuración de la NOM-035 |
| 6 | Configurar la NOM-035 como AEXIS | Cuatro pantallas de preguntas; al final, el paso 2 de la ruta |
| 7 | Una persona de RH abre el paso 1 de la NOM-035 | Ve «Lo hace AEXIS» y el estado; no puede editar |
| 8 | Una persona de RH busca los plazos internos | No los ve; las «Opciones avanzadas» solo aparecen para AEXIS |
| 9 | Elegir como contacto de canalización al jefe directo de alguien | El sistema avisa a AEXIS (especificación de la NOM-035, 7.3) |
