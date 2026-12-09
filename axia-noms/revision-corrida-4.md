# Revisión de la corrida 4 — respuestas de Axia NOMs

Cerebro de Axia NOMs · 09/12/2026. Responde al documento «Corrida 4: puntos por revisar» del programador (09/12/2026), paquete 3, y a las claves de otros paquetes que tocan a esta línea. Las claves son las suyas. Lo de la plataforma está en `axia-plataforma/revision-corrida-4.md` (N3.2 y N3.5 quedaron resueltas ahí; N3.4 y N3.7 siguen en la conversación «Firma electrónica»).

Estado: decisiones de Cerebro, provisionales hasta la revisión final del usuario. El programador leyó el repositorio en b0ac14d (interfaz con Axia CYA v1.2 y NOM-035 v1.1); varias respuestas remiten a la NOM-035 v1.2 y a la interfaz v1.3, que entraron el 08/12/2026.

---

## 1. Reglas ambiguas (A3)

| Clave | Respuesta | Dónde quedó |
|---|---|---|
| A3.1 | **Se confirma lo que hace hoy el sistema.** La fila «Por confirmar si te aplican» depende de que falten preguntas, no de NOM017_REQUIERE. Con todas respondidas y P20 activa (P21 o alguna de P06 a P15 en Sí o «No sé»), la tarjeta pasa a la fila normal con «Analiza los riesgos», aunque NOM017_REQUIERE siga en «Por determinar» hasta firmar el análisis. Caso 2 corregido: «Centro con P21 = "No sé" y las demás respondidas → NOM017_REQUIERE = Por determinar; tarjeta en la fila normal con "Analiza los riesgos"». Caso 2 bis: «P21 = "No sé" con preguntas sin responder → "Por confirmar si te aplican"» | NOM-017 v1.1, nota de Cerebro del 09/12/2026 (3.1 y caso 2) |
| A3.2 | **Se confirma.** Estado interno «Preliminar»; en pantalla, «En curso: falta la visita de confirmación»; firma bloqueada hasta registrar la visita | Sin cambio |
| A3.3 | **Los desechables quedan fuera.** Con NOM017_PU_REMITE_RIT = Sí, el valor de reposición es obligatorio solo en equipo reutilizable. En desechables no se pide ni se imprime en el RE: no hay descuento posible por ellos (decisión del usuario del 07/12/2026) y pedirlo en cada dotación semanal es captura sin efecto. EPP_VALOR_REPOSICION puede seguir en el catálogo para inventario | NOM-017 v1.1, nota (3.9 y 5.5) |
| A3.4 | **Se confirma:** el cambio de modelo asigna el refuerzo y no cambia NOM017_APTA_EXPUESTA mientras la constancia siga vigente. La fila N017-15 queda pendiente desde el cambio y avisa como ya dice la 6.3. Riesgo, una vez: el 5.9 c) pide el refuerzo cuando cambia el equipo; si hay un accidente con el modelo nuevo antes del refuerzo, la autoridad puede tener por incumplido el 5.9 c). Se acota con la entrega del modelo nuevo, que ya pide verificar ajuste y compatibilidad (3.9, paso 4) | Sin cambio |
| A3.5 | **Cambia:** «Opera» se abre con la selección firmada (paso 4 c), sin esperar el paso 5. En la ronda, las personas con NOM017_APTA_EXPUESTA = No **no** se marcan solas como excepción: aparecen aparte, «Todavía no pueden hacer tareas que requieren equipo de protección», con «Completar». Solo si el supervisor ve a una de ellas haciendo una tarea expuesta la marca como excepción, y SV_CAUSA se calcula como siempre. Motivo: una excepción automática deja escrito en la bitácora un incumplimiento que puede no haber ocurrido (la persona no apta no debe estar en tarea expuesta) | NOM-017 v1.1, nota (3.1, paso 8, y 3.12) |
| A3.6 | **Ya estaba resuelta en la NOM-035 v1.2 (10.2) y en la interfaz v1.3.** Por área se entregan solo dominios (porcentaje en nivel medio o más). Las dimensiones con CAP_RELACIONADA = Sí se entregan con el total del centro y su valor es NOM035_DIMENSIONES_PCT: promedio de puntos obtenidos entre puntos posibles, en porcentaje. No llevan nivel. La interfaz v1.4 lo dice expresamente | Interfaz con Axia CYA v1.4, sección 2 (3) |
| A3.7 | **Cambia:** el alcance del programa deja de ser texto libre. NOM035_PROGRAMA_ALCANCE se captura como «Todo el centro» o una lista de áreas del centro, más una descripción opcional. Solo se pueden elegir por separado las áreas que cumplen NOM035_GRUPO_MIN (como ya dice la NOM-035, caso 13); las demás quedan en «Todo el centro». Las personas de CAP-035-01 son las de las áreas elegidas, o todo el centro, a la fecha de la asignación | NOM-035 v1.2, nota de Cerebro del 09/12/2026; interfaz v1.4, 1.2 |
| A3.8 | **Se confirma.** El software no opera con clientes (aclaración del usuario del 09/12/2026), así que no hay evidencias reales que migrar | Sin cambio |

## 2. Lo que no se programó como está escrito (N3)

| Clave | Respuesta |
|---|---|
| N3.1 | Encargo de Axia Plataforma del 09/12/2026 (opción a del usuario). **Resuelta en la sección 3 (decisión del usuario del 09/12/2026).** El caso 34 de la NOM-017 queda como está: la instalación tiene su propio análisis y los riesgos del lugar se toman de la información del cliente |
| N3.2 | Resuelta por Axia Plataforma (aviso con destinatario externo). El texto ya está en la NOM-017, 6.3 |
| N3.3 | **Se confirma que no entra.** Es opcional y depende del aviso de privacidad de visitantes, que sigue provisional. Se programa cuando AEXIS lo pida |
| N3.4 y N3.7 | Siguen en «Firma electrónica». Mientras tanto, código de un solo uso o papel |
| N3.5 | Resuelta por Axia Plataforma: el ZIP junta los PDF ya guardados |
| N3.6 | **Se quitan las cápsulas de la NOM-017.** No son obligación de la norma y Axia CYA no las tiene. «Mi equipo» muestra como repaso las fichas del procedimiento (PU); la «Inspección hoy» no ofrece cápsula de repaso. Si después se quieren, será encargo a Axia CYA |
| N3.8 | Igual que A3.6 |

## 3. N3.1: instalaciones de clientes REPSE (decisión del usuario, 09/12/2026)

**Principio (usuario):** las instalaciones de los clientes no son de la Empresa. En ellas la Empresa responde solo por su propio personal; todo lo que es del lugar (condiciones, señalización, recorridos, comisión, diagnóstico del centro) es del cliente beneficiario.

Regla de la plataforma: en una «Instalación de cliente» aplican solo las obligaciones de la Empresa respecto de su propio personal; el personal cuenta por su lugar de prestación titular; el cuestionario lo responde la Empresa.

| NOM | Qué aplica en la instalación | Qué no |
|---|---|---|
| NOM-017 | Todo lo que es por persona: análisis de las actividades de su personal en la instalación (con la información de riesgos que dé el cliente), selección, procedimiento, hoja de riesgos, entrega, capacitación y supervisión del uso por la propia Empresa. Cuestionario: P21 y P06 a P15 sobre lo que hace su personal ahí | Señalización de áreas, visitantes y contratistas (pasos 6 y 7): son del cliente. Existencias, opcional |
| NOM-035 | No aplica en la instalación (decisión del usuario, 09/12/2026). El personal en instalaciones de clientes se contempla en su centro de adscripción (CT_DOMICILIO): cuenta ahí para el tramo, entra en su evaluación y recibe ahí la política y su difusión | Todo, en la instalación |
| NOM-037 | No aplica: una instalación de cliente no es domicilio de teletrabajo | Todo |
| NOM-030 | No aplica en la instalación (decisión del usuario, 09/12/2026): sin responsable, diagnóstico ni programa propios y sin apartado especial en el diagnóstico del centro de adscripción. El personal cuenta en su centro de adscripción, igual que en la NOM-019 y la NOM-035 | Todo, en la instalación |
| NOM-019 | **Sin comisión en la instalación** (decisión del usuario). El personal queda en la comisión de su centro de adscripción (CT_DOMICILIO) y cuenta ahí para el tramo de la NOM-019, como excepción a la regla de conteo por lugar de prestación. Esa comisión investiga sus accidentes y recibe sus reportes; no hace recorridos en la instalación, que corresponden a la comisión del cliente | Comisión, recorridos y actas en la instalación |

**Cuestionario de aplicabilidad de la instalación:** solo las preguntas de la NOM-017 (P21 y P06 a P15) sobre lo que hace el personal ahí. La NOM-019, la NOM-030, la NOM-035 y la NOM-037 no se preguntan.

**Conteo del personal:** solo la NOM-017 usa la instalación. Para la NOM-019, la NOM-030 y la NOM-035, el personal cuenta en su centro de adscripción (excepción de esta línea a la regla de conteo por lugar de prestación).

**Riesgo (dicho una vez al usuario):** la NOM-019, 5.1, pide una comisión «en el centro de trabajo» y no hay criterio de la STPS para contratistas; un inspector puede pedirla en la instalación. El usuario decidió sin comisión porque las instalaciones no son de la Empresa.

## 4. Claves de otros paquetes que tocan a esta línea

| Clave | Respuesta de Axia NOMs |
|---|---|
| P1 (con Axia RH) | Axia RH lo programa en su corrida 5. Axia NOMs no cambia nada: el análisis firmado (NOM017-AR) ya publica los riesgos por puesto y su cambio (especificación, 14). La precarga toma los riesgos del análisis vigente del puesto |
| A4.16 (de Axia CYA) | Coincide con la interfaz v1.3: CAP-019-01 y CAP-019-02 son por integrante de la comisión, no por puesto. Lo que hace hoy el sistema es correcto |
| A4.25 (de Axia CYA) | **Contradicción C28, para el Cerebro de Axia CYA.** El documento dice que la NOM-035 no fija una fecha para la DNC. Esta línea sostiene que el 8.2 i) la pide al menos cada dos años, y la fila N035-16 vence a los 24 meses del cierre (NOM-035 v1.2, 3.11). Si DNC_FECHA_SIGUIENTE no pasa de esos 24 meses, no hay choque en el resultado; sí en el fundamento |
| Sección 5, paso 8 | La lista de CAP_RELACIONADA ya la confirmó AEXIS el 08/12/2026 (NOM-035 v1.2, 10.2): la dimensión «Limitada o inexistente capacitación» y los dominios «Carga de trabajo», «Falta de control sobre el trabajo», «Liderazgo», «Relaciones en el trabajo» y «Violencia». Solo falta revisar que la configuración cargada coincida |
