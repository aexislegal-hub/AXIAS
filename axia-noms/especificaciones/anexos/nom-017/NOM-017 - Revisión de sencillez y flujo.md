# NOM-017 — Revisión de sencillez y flujo

Conversación NOM-017 · 06/12/2026 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: **aprobada por el usuario el 06/12/2026 (provisional)**. Aplicada en la especificación v1.1 y en «Experiencia en la plataforma».

Pregunta del usuario: ¿se revisó que no se pida información innecesaria o difícil de entender, y que todo el flujo sea amigable?

Respuesta: no con una revisión dedicada. El diseño aplicó las reglas de la corrida 1 (asistentes, semáforo, «¿Por qué?», sin recaptura), pero no se revisó, campo por campo, si cada dato hace falta, si se puede deducir y si quien lo captura entiende la pregunta. Esta es esa revisión.

**Criterios usados:**
1. **Cada dato que se pide tiene que hacer falta para una obligación.** Si no, sobra.
2. **Si el sistema lo puede deducir o precargar, no se pregunta.** Se muestra para confirmar.
3. **Se pregunta en palabras de quien contesta,** no en las de la norma. Los documentos conservan el lenguaje legal porque eso es lo que revisa el inspector; las pantallas no.
4. **Lo opcional no estorba lo obligatorio:** va en «Más opciones».
5. **Cada persona ve solo lo suyo,** con el menor número de pasos.

---

## 1. Hallazgos y cambios

**Tipo de cambio:**
- **Forma:** solo pantalla o redacción de la pregunta; no cambia ningún dato ni ningún documento.
- **Diseño:** cambia algo aprobado; requiere aprobación.

### 1.1 Ruta

| # | Qué pasaba | Problema | Cambio | Tipo |
|---|---|---|---|---|
| R1 | Doce pasos | Demasiados para una sola NOM; varios son partes de una misma tarea | **Ocho pasos:** 1 Configura · 2 ¿Te aplica? · 3 Analiza los riesgos · 4 Elige el equipo (incluye cargar el equipo y revisar el procedimiento) · 5 Prepara a cada persona (hoja, curso y entrega, en una lista por persona) · 6 Señaliza y prepara visitantes y emergencias · 7 Contratistas (solo si recibe) · 8 Opera. Los bloqueos y las evidencias no cambian | Diseño |
| R2 | El procedimiento era un paso aparte | Se genera solo del catálogo; lo único que hace la persona es revisarlo y firmarlo | Queda como último subpaso de «Elige el equipo»: «Revisa y firma el procedimiento» | Diseño (parte de R1) |

### 1.2 Configura

| # | Qué pasaba | Problema | Cambio | Tipo |
|---|---|---|---|---|
| C1 | Se pedía quién realiza el análisis y quién la selección | Casi siempre es el responsable de la NOM-030 | Se precarga el responsable de la NOM-030; solo se cambia si es otra persona | Forma |
| C2 | Supervisor por cada área | En un centro con muchas áreas, es la pregunta más pesada del módulo | Por omisión, **un supervisor para todo el centro**; «Asignar por área» queda como opción. Si el organigrama tiene jefaturas por área, se proponen | Diseño |
| C3 | Responsable de entrega obligatorio | Sin almacén formal, nadie sabe a quién poner | Se precarga la persona de RH que configura; se cambia si hay almacén | Forma |
| C4 | Revisión antes del turno, visitantes, procedimiento impreso y plano, en la pantalla principal | Distraen de lo obligatorio | Van en «Más opciones», cerradas | Forma |
| C5 | Plazos internos visibles en solo lectura | No aportan nada a quien configura | Se quitan de esta pantalla; viven en la configuración general | Forma |

### 1.3 Análisis

| # | Qué pasaba | Problema | Cambio | Tipo |
|---|---|---|---|---|
| A1 | Columna «Uso» con claves T, C y R y sus nombres de la norma | Nadie fuera de seguridad entiende «medida transitoria» | Se pregunta: **«¿Hay otra forma de controlar este riesgo?»** con tres respuestas: «Sí, se va a instalar; el equipo es mientras tanto» (T) · «Sí, ya existe, pero no basta» (C) · «Sí, ya existe; el equipo es por si falla» (R). El documento sigue imprimiendo la clave y la explicación legal | Forma |
| A2 | Se pedía la región del cuerpo y, aparte, el tipo de equipo | Elegir el equipo ya dice qué parte del cuerpo protege (guantes, manos) | Al elegir el equipo, la región se marca sola en la silueta; solo se corrige si hace falta | Forma |
| A3 | Con C o R se pedía escribir la medida existente | Muchas veces ya está en el diagnóstico de la NOM-030 | Se proponen las medidas del diagnóstico del área para elegir; texto libre solo si no está | Forma |
| A4 | «Qué puede pasar si no se protege» se mostraba como campo | Es un texto sugerido que casi nunca se cambia | Se muestra ya escrito, con «Editar» | Forma |
| A5 | «Tipo de riesgo» como lista de la norma (físico, mecánico, químico, biológico) | Términos técnicos; quien captura no sabe si un corte es «mecánico» | La pregunta de Sí/No que creó el riesgo ya lo clasifica; la lista solo aparece al agregar un riesgo a mano, con ejemplos en cada opción | Forma |
| A6 | Pantalla «Análisis por área» aparte | Confunde: ¿por qué otra vez? | Una sola pregunta al final de cada área: «¿Hay algo en esta área que obligue a cualquiera que entre a usar equipo, aunque no trabaje ahí?» | Forma |

### 1.4 Catálogo y selección

| # | Qué pasaba | Problema | Cambio | Tipo |
|---|---|---|---|---|
| S1 | Cinco casillas por modelo (análisis, normas, hojas de datos, recomendación, fabricante) que se marcaban a mano | Es trámite: el sistema sabe la respuesta de casi todas | Se llenan solas: análisis (siempre); normas (del motor); hojas de datos (las cargadas, o «No aplica» sin riesgo químico); recomendación (del envío); fabricante (ficha confirmada). La persona solo ve las que quedan **pendientes** | Forma |
| S2 | Ficha del modelo con catorce campos, la mayoría obligatorios | Para un guante desechable es desproporcionado | Obligatorios según el tipo. **Desechables:** protege contra, limitaciones, cuándo cambiarlo y cómo desecharlo. **Reutilizables:** además, revisión, limpieza y guardado. El resto, opcional | Diseño |
| S3 | «Grado o capacidad de protección», «disposición final» | Lenguaje de la norma | En pantalla: «Nivel o clase de protección (viene en la etiqueta o la ficha)» y «Cómo se desecha». En el documento, sin cambio | Forma |

### 1.5 Prepara a cada persona (hoja, curso y entrega)

| # | Qué pasaba | Problema | Cambio | Tipo |
|---|---|---|---|---|
| P1 | Estado «No apta para tareas expuestas» | Suena a juicio sobre la persona, y en la jefatura puede leerse como un problema de salud | En pantalla: **«Todavía no puede hacer tareas que requieren equipo de protección»**, con lo que le falta: hoja, curso o equipo. La variable no cambia | Forma |
| P2 | Las tres verificaciones (talla, compatibilidad, ajuste) en cada entrega | En una reposición del mismo modelo y talla no cambia nada | Solo se preguntan en la primera entrega, en un cambio de modelo o talla, o cuando hay un ajuste. En las demás quedan confirmadas con la entrega anterior | Diseño |
| P3 | El valor de reposición aparecía en la pantalla que firma la persona | Puede entenderse como un cobro | Junto al valor: «Valor del equipo para inventario. No se le cobra por desgaste normal». En el documento, sin cambio | Forma |
| P4 | Motivo de la reposición con seis opciones | Desordena el kiosco | Se sugiere según el caso (vida útil cumplida → «Caducidad»; viene de un reporte → «Daño»); se cambia si hace falta | Forma |
| P5 | Destino del equipo anterior | Pregunta de inventario en el kiosco | Por omisión «Desecho» para desechables y «Revisión» para reutilizables | Forma |
| P6 | En el portal, «Firma tu hoja de riesgos» | «Hoja de riesgos» no dice qué hay dentro | «Conoce los riesgos de tu puesto y tu equipo», con la silueta antes del botón de firma | Forma |

### 1.6 Contratistas, supervisión y visitantes

| # | Qué pasaba | Problema | Cambio | Tipo |
|---|---|---|---|---|
| T1 | El contratista escribía en texto libre los riesgos de sus trabajos y su equipo | Lo llena mal o lo deja en blanco | Lista de casillas con los mismos riesgos y tipos de equipo del catálogo, con «Otro» para escribir | Forma |
| T2 | Lista de personal y constancias del contratista en la misma pantalla que el acuse | Si no las tiene a la mano, no acusa | Primero el acuse; la lista y las constancias, después, en el mismo enlace, que sigue activo hasta el inicio de los trabajos | Diseño |
| V1 | Ronda semanal: un resultado por cada persona | En un área con veinte personas son veinte toques | Botón **«Todos con su equipo completo»** y solo se marcan las excepciones | Forma |
| V2 | Visitantes | Ya era mínimo (nombre, empresa, área) | Sin cambio | — |

### 1.7 Lenguaje de pantalla

Regla nueva para el módulo (forma): **en pantalla, palabras comunes; en el documento, las de la norma.**

| En el documento (norma) | En pantalla |
|---|---|
| Equipo de protección personal (EPP) | Equipo de protección |
| Análisis de riesgos y determinación | Riesgos del puesto y equipo que necesita |
| Región anatómica | Parte del cuerpo |
| Medida transitoria / complemento / respaldo | Ver A1 |
| Selección | Elegir el equipo |
| Disposición final | Desecho |
| Resguardo | Guardado o devolución |
| Dotación periódica | Entrega semanal (o por turno) |
| Área de uso obligatorio | Área donde el equipo es obligatorio |
| Personal ocupacionalmente expuesto | Personas que usan equipo |

---

## 2. Lo que se revisó y no cambia

- **Datos que se piden a la Persona Trabajadora:** solo la talla (en la entrega) y, si ella lo pide, un ajuste del equipo sin datos de salud. No se le pide nada más.
- **Visitantes:** nombre, empresa, área y firma. Es lo mínimo y el registro es voluntario.
- **Contratistas:** razón social, folio REPSE (solo si es especializado), trabajos, áreas y fechas. Todo lo exige el 5.8 o sirve para la supervisión.
- **Domicilio completo del centro en el registro:** lo exige el 5.12 b); sale de Axia RH, no se captura.
- **Firma de quien hizo el análisis:** lo exige el 5.1 g).

---

## 3. Si se aprueba

- **Especificación v1.1:**
  - sección 3.1 (ocho pasos);
  - 3.3 (supervisor por centro, precargas, «Más opciones»);
  - 3.4 a 3.9 y 3.11 a 3.12 (preguntas y llenado automático);
  - 5.2 (obligatorios del catálogo por tipo);
  - 5.5 (verificaciones solo cuando cambian);
  - regla de lenguaje de pantalla en la sección 0.
- **«Experiencia en la plataforma»:** secciones 3, 6, 7, 8, 10, 11 y 12.
- **Sin cambios:**
  - los textos de los documentos;
  - las obligaciones (matriz);
  - las variables, salvo dos nuevas:
    - NOM017_SUPERVISOR_MODO (Centro / Por área; Centro por omisión);
    - EPP_CAMPOS_OBLIGATORIOS por tipo en TIPOS_EPP.
- **El encargo de ruta y bandeja** se entrega a Cerebro con los ocho pasos; los tipos de pendiente no cambian.
