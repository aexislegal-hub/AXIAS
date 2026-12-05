# Axia NOMs — Corrida 1: experiencia de uso (tablero, bandeja y acceso por NOM)

**05/12/2026 · Cerebro de Axia NOMs · Observaciones del usuario a la primera corrida de la NOM-030, la NOM-019 y la NOM-035.** Dirección aprobada por el usuario el 05/12/2026, y también los bocetos del tablero (sección 3) y de la ruta de una NOM (sección 4) que Cerebro le presentó ese día; el resto del detalle es propuesta de Cerebro y se ajusta con la siguiente revisión del usuario. **Se programa antes de seguir con las funciones de cada NOM.**

Esta corrida no cambia reglas, estados, plazos, documentos ni textos de las especificaciones v1.1 de la NOM-030 y la NOM-019 ni de la v1.1 de la NOM-035. Cambia **cómo se ven y se recorren**. Si una pantalla de una especificación contradice este documento en la forma, rige este documento; en el fondo (qué se valida, qué se firma, qué estado tiene una fila), rige la especificación.

Las reglas generales de pantallas son de Axia Plataforma (Giorgio). Lo que aquí se pide como componente común (gráfica de cumplimiento, bandeja de entrada, asistente paso a paso) va como encargo a la plataforma. Mientras la plataforma no lo entregue, se programa dentro de Axia NOMs con la misma forma, para no detener la línea.

---

## 1. Qué observó el usuario en la primera corrida

| # | Pantalla | Problema | Corrección (sección) |
|---|---|---|---|
| 1 | Inicio de AxiaNoms | Dos tarjetas de texto («Tablero de cumplimiento», «Configuración NOMs»). No hay ninguna cifra ni una idea de por dónde empezar | Tablero de control nuevo (3) |
| 2 | Tablero por centro | Cada centro es una lista de texto; los avisos no tienen botón; las filas que no cumplen están escondidas en un desplegable («Filas de la matriz que no cumplen (49)») | Tarjetas de centro con avance y acción (3.5); bandeja (3.3) |
| 3 | Página del centro | Veinte pestañas en cuatro renglones (CENTRO, NOM-030, NOM-019, NOM-035): las funciones están escondidas y no se sabe el orden | Acceso directo por NOM con ruta guiada (4) |
| 4 | Tarjetas de estado | No se pueden pulsar y no dicen qué hacer | Cada tarjeta lleva un botón con el siguiente paso (2, regla 2) |
| 5 | Colores | Verde en estados que no son cumplimiento: «Sin programa firmado», «Sin documentos firmados», «No aplica», y «Al corriente» en Medidas o en Guía I sin comisión ni evaluación | Semáforo único (2, regla 4) |
| 6 | Configuración | La configuración de cada NOM está en pantallas aparte, lejos de donde se usa | La configuración es el primer paso de cada NOM (4.2) |
| 7 | Aplicabilidad | «Faltan 19 respuestas del cuestionario de aplicabilidad» es solo un letrero | Asistente «Primeros pasos» (3.6) |
| 8 | Centro sin personas | «Oficina 1» con 0 personas muestra 47 filas que no cumplen | Centro sin personas (3.5) |
| 9 | Personas sin centro | La Empresa tiene 6 personas y los centros suman 3; nadie lo avisa | Aviso con acción (3.3) |
| 10 | Nombres | El centro se llama «Matriz» y la tabla de obligaciones también se llama «matriz» | En pantalla, la matriz se llama «Obligaciones» (2, regla 8) |
| 11 | «Cumplimiento por categoría» (pestaña de Compliance) | El usuario quiere esa gráfica en Axia NOMs, con porcentaje de cumplimiento y pendientes | Gráfica de cumplimiento (3.2) |

---

## 2. Reglas de experiencia de toda la línea

| # | Regla | Detalle |
|---|---|---|
| 1 | **Ninguna pantalla solo de texto** | Toda pantalla abre con lo que hay que hacer ahora: una cifra, un estado y un botón. El texto explicativo va en una línea, debajo, o en «¿Por qué?» |
| 2 | **Siempre un siguiente paso** | Cada tarjeta, aviso, fila o estado que no esté en «Cumple» tiene un botón que lleva exactamente al paso que lo resuelve (no a una página general). Si el paso está bloqueado por otro, el botón dice cuál y lleva a él: «Primero: constituye la comisión» |
| 3 | **Asistentes, no formularios** | Toda tarea que genera un documento es un asistente de pocos pasos, con barra de avance, guardado automático, vista previa del documento en vivo y lista de faltantes que se puede pulsar. «Firmar» o «Emitir» se activa solo cuando no falta nada. Es el mismo criterio de «NOM-019 - Comisión en la plataforma» y de «NOM-017 - Experiencia en la plataforma» |
| 4 | **Semáforo único** | Verde: solo «Cumple» (y «Al corriente» de una periodicidad con evidencia). Azul: «En curso». Ámbar: «Pendiente», «Por determinar», «Declarada sin evidencia», «Por vencer». Rojo: «Vencida», «Incumplida», «Sin designar» cuando la norma ya lo exige. Gris: «No aplica» y «Todavía no aplica» (lo que depende de un paso anterior, por ejemplo Medidas sin comisión). El color siempre va con ícono y texto |
| 5 | **Lenguaje de la Persona usuaria** | Títulos con verbo («Designa al responsable», «Constituye la comisión»), no con el nombre del documento. Los numerales y las claves (N030-01, CSH-3) se ven en «¿Por qué?» y en el expediente, no en el título |
| 6 | **«¿Por qué?» en cada paso** | Una línea en lenguaje sencillo: qué pide la norma, con su numeral, y qué revisa el inspector. No se muestra si no se pide |
| 7 | **Estados vacíos útiles** | Una pantalla sin datos explica en una línea qué va ahí y ofrece el botón para empezar. Nunca «Aún no hay requisitos cargados» sin acción |
| 8 | **Nombres en pantalla** | MATRIZ_OBLIGACIONES se muestra como «Obligaciones». El plan anual se muestra como «Plan anual» |
| 9 | **Celular** | Tablero, bandeja y rutas se usan en el teléfono (una columna); visitas, recorridos y reportes, con modo sin conexión, como ya dicen las especificaciones |
| 10 | **Sin recaptura** | Lo que existe en Axia RH o en otra NOM llega precargado y se marca «Viene de Axia RH» o «Viene de la NOM-030», con enlace para corregirlo en su origen |

---

## 3. Tablero de control de Axia NOMs (pantalla de entrada)

Sustituye la página de entrada actual (las dos tarjetas) y el «Tablero de cumplimiento». Es lo primero que se ve al entrar a Axia NOMs.

### 3.1 Encabezado

- Nombre de la Empresa, personas trabajadoras y centros.
- **Selector de centro:** «Todos los centros» por omisión y un centro por opción. Todo el tablero se filtra con él.
- Botones: «Inspección hoy» (expedientes de inspección del centro elegido, 3.7) y «Configuración» (solo lo de toda la Empresa: catálogo de responsables y plazos internos; 4.2).

### 3.2 Gráfica de cumplimiento

Mismo componente que «Cumplimiento por categoría» de Axia Compliance (encargo a Axia Plataforma: un solo componente para las dos líneas). Aquí la categoría es la NOM.

| Elemento | Cálculo |
|---|---|
| **Porcentaje de cumplimiento** (cifra grande, en anillo) | Filas de la instancia de la matriz con TIPO = Obligación y estado «Cumple» ÷ filas con TIPO = Obligación que no están en «No aplica». «Por determinar» cuenta en el divisor: lo que no se sabe no se da por cumplido (R13) |
| **Distribución por estado** (barra apilada o leyenda con cifras) | Número de filas en cada estado común: Cumple · En curso · Pendiente · Por determinar · Declarada sin evidencia · Vencida · Incumplida |
| **Por NOM** (una barra por NOM activa, en el mismo orden que los accesos directos) | El mismo porcentaje por NOM, con el número de pendientes. Pulsar la barra abre la ruta de esa NOM (4) |
| **Pendientes** | Total de filas que no cumplen, con cuántas son rojas (Vencida o Incumplida) |
| **Buenas prácticas** (aparte, en texto pequeño) | Filas con TIPO = Buena práctica o Estratégica que están en «Cumple». No entran al porcentaje |
| **Enlace «Ver obligaciones»** | Abre la lista de obligaciones (3.8) filtrada por el centro elegido |

Con «Todos los centros», el porcentaje suma las filas de todos los centros (no promedia porcentajes). La gráfica se imprime igual que en pantalla (motor de gráficas, encargo existente).

### 3.3 Bandeja de entrada

Es la bandeja de Axia Plataforma (registro de Axia Plataforma, decisión 44): cada línea define sus tipos de pendiente y la plataforma los reúne por usuario, según perfil, funciones, centros y líneas activas. En el tablero de Axia NOMs se muestra a la derecha de la gráfica, filtrada a Axia NOMs y al centro elegido, con el enlace «Ver toda mi bandeja».

**Cada pendiente muestra:** ícono de la NOM, título con verbo, centro, fecha límite con cuenta regresiva y color del semáforo, y un botón **«Resolver»** que abre el paso exacto del asistente. Orden: primero los rojos, luego por fecha límite.

**Tipos de pendiente que aporta Axia NOMs** (cada uno sale de un aviso ya especificado; el aviso puramente informativo va a notificaciones, no a la bandeja):

| Origen | Pendiente | Para quién | Se cierra cuando |
|---|---|---|---|
| Línea | Asignar centro a personas sin lugar de prestación (enlace a Axia RH) | RH | Toda persona vigente tiene centro |
| Línea | Responder las preguntas de aplicabilidad del centro | RH, AEXIS | No quedan respuestas pendientes |
| Línea | Elegir el mes de regularización de una obligación pendiente (plan anual) | Dirección | La fila tiene mes |
| NOM-030 | Designar al responsable; firmar una designación | RH, Dirección, AEXIS | Designación vigente firmada |
| NOM-030 | Elegir la modalidad de medicina del trabajo | RH, AEXIS | Modalidad guardada |
| NOM-030 | Capturar el diagnóstico; programar la visita de confirmación; firmar el diagnóstico | Responsable, AEXIS | Diagnóstico firmado |
| NOM-030 | Emitir o renovar el programa; registrar el avance de una acción (al responsable de ejecución); validar evidencia | Responsable; responsable de ejecución | Programa vigente; acción concluida |
| NOM-030 | Atender un riesgo grave; autorizar la reanudación | Puestos de respuesta inmediata, responsable | Evento cerrado |
| NOM-030 | Firmar el informe anual; acusar recibo del diagnóstico y del programa (integrantes de la comisión) | Responsable; integrantes | Firmado; acuse registrado |
| NOM-019 | Solicitar la designación; capturar la designación obrera (mesa); firmar el acta; acusar la constancia | RH; mesa; integrantes | Documento firmado o acusado |
| NOM-019 | Integrar el programa de recorridos; hacer el recorrido; firmar el acta de recorrido | Coordinador, secretario, integrantes | Acta firmada y entregada |
| NOM-019 | Responder medidas (CSH-9); dar seguimiento | Dirección o quien responda; coordinador | Respuesta firmada; medida concluida |
| NOM-019 | Investigar un accidente; entregar la información del 5.9; transmitir un reporte; canalizar | Integrantes; RH | Investigación cerrada; reporte transmitido |
| NOM-019 | Tomar el curso de inducción o el anual | Integrante | Constancia registrada |
| NOM-035 | Configurar responsable, contactos y canalización | AEXIS, RH | Configuración completa |
| NOM-035 | Confirmar la plantilla; justificar personas; contestar la evaluación (Persona Trabajadora) | RH; persona | Plantilla confirmada; envío |
| NOM-035 | Registrar una canalización; adoptar y firmar el programa; registrar la difusión; dar evidencia de una acción | Contacto de canalización; Dirección; RH; responsable de acción | Registro con evidencia |

Las reglas de privacidad de cada NOM se mantienen: por ejemplo, el pendiente de canalización de la NOM-035 solo lo ven AEXIS y el contacto de canalización, y no dice el resultado.

### 3.4 Accesos directos por NOM

Una tarjeta por NOM activa del centro elegido (o de la Empresa), en el orden del mapa (grupo A primero). Cada tarjeta:

- ícono y nombre corto en lenguaje sencillo («Servicios preventivos · NOM-030», «Comisión de seguridad e higiene · NOM-019», «Riesgo psicosocial · NOM-035»);
- anillo de avance de su ruta (pasos completados ÷ pasos que aplican, 4.1) y su porcentaje de cumplimiento;
- estado en una palabra con el semáforo;
- **botón con el siguiente paso** («Designa al responsable», «Constituye la comisión», «Configura la evaluación»), que entra directo a ese paso;
- enlace «Abrir» a la ruta completa (4).

Las NOMs en «Por determinar» aparecen en una fila aparte, «Por confirmar si te aplican», con el botón «Responder 2 preguntas» (las del cuestionario que deciden esa NOM). Las que no aplican no aparecen; se consultan en «Ver obligaciones».

### 3.5 Centros

Con «Todos los centros», una tarjeta por centro: nombre, personas, porcentaje de cumplimiento, los tres pendientes más urgentes con su botón y «Abrir centro» (que filtra el tablero a ese centro).

**Centro sin personas** (CENTRO_PLANTILLA_NUM = 0): la tarjeta dice «Este centro no tiene personas asignadas» con los botones «Asignar personas» (Axia RH) y «Marcar como centro sin operación». Mientras no tenga personas, sus filas quedan en «Por determinar», no en «Incumplida», y no entran al porcentaje de la Empresa. Es criterio de Cerebro: sin personas que presten servicio ahí no hay riesgos de trabajo que atender; si después tiene personas, el motor revalida y las filas se activan con sus plazos.

### 3.6 Primeros pasos (primer ingreso y centros nuevos)

Mientras un centro tenga configuración básica incompleta, el tablero muestra arriba una tarjeta «Primeros pasos» con una lista de casillas que se marcan solas:

1. Asigna a cada persona su centro de trabajo (Axia RH).
2. Responde las preguntas de aplicabilidad del centro (cuestionario de la NOM-030, sección 12, como asistente de una pregunta por pantalla, con «Sí», «No» y «No sé»; lo que ya sabe Axia RH no se pregunta).
3. Designa al responsable de seguridad y salud (NOM-030).
4. Constituye la comisión de seguridad e higiene (NOM-019).
5. Configura la evaluación de riesgo psicosocial (NOM-035).

Cada casilla abre su asistente. Al terminar las cinco, la tarjeta desaparece. Se conecta con la entrevista inicial del cliente de Axia Plataforma (decisión 45): las respuestas que ya dio ahí llegan precargadas.

### 3.7 «Inspección hoy»

Un botón en el tablero y en cada NOM. Abre una pantalla con: los expedientes de inspección (EXP-030, EXP-019, EXP-035) del centro, con su botón de descarga; la lista de lo que falta para que cada expediente esté completo, con botón para resolverlo; y los documentos que el inspector suele pedir primero. Es el mismo modo «Inspección hoy» que pidió la NOM-017.

### 3.8 Obligaciones y plan anual

La lista de obligaciones (instancia de la matriz) deja de estar escondida en un desplegable: se abre desde «Ver obligaciones» de la gráfica y desde cada NOM. Es una tabla con filtros por NOM, estado y tipo, y en cada fila el botón «Resolver» y el mes del plan anual. El plan anual se ve como una línea de tiempo de doce meses con los pendientes colocados en su mes y la advertencia en ámbar cuando el mes rebasa el plazo de la norma (sin bloquear, como dicen las especificaciones).

---

## 4. Cada NOM: su propio acceso, configuración e implementación

Al abrir una NOM se entra a su **ruta de implementación**: una pantalla propia, sin las pestañas actuales.

### 4.1 Forma de la ruta

- **Arriba:** nombre de la NOM, porcentaje de cumplimiento, estado y botón grande **«Continuar: [siguiente paso]»**.
- **La ruta:** los pasos en orden, numerados, como una línea vertical (en computadora puede ser horizontal). Cada paso tiene: título con verbo, estado con semáforo, una línea de explicación, «¿Por qué?» y su botón («Empezar», «Continuar», «Ver», «Renovar»). Los pasos bloqueados muestran un candado y el botón lleva al paso que los bloquea, aunque esté en otra NOM.
- **Al terminar la ruta,** la NOM pasa a «Operación»: los pasos de una sola vez se pliegan y quedan arriba las tareas recurrentes (recorridos, seguimiento, informes, periodicidades) con su próxima fecha.
- **A un lado:** «Pendientes de esta NOM» (la bandeja filtrada), «Documentos» (los emitidos, con su estado y versión) e «Inspección hoy».

### 4.2 Configuración dentro de la NOM

- El **paso 1 de cada ruta es «Configura»**: los datos de configuración de esa NOM para el centro (por ejemplo, en la NOM-030, modalidad, responsable y medicina del trabajo). Se pueden cambiar después con el botón «Configuración de esta NOM», que siempre está visible en la ruta.
- La pantalla general **«Configuración»** de Axia NOMs queda solo para lo que es de toda la Empresa y común a las NOMs: catálogo de responsables con su capacitación y plazos internos. Cada plazo interno se muestra también, solo de lectura, en la NOM que lo usa, con enlace para cambiarlo.

### 4.3 Rutas de las tres NOMs programadas

Los pasos agrupan pantallas y documentos que ya están especificados; no se agrega ninguna obligación.

**NOM-030 · Servicios preventivos**

| # | Paso | Qué hace la persona | Se completa con | Bloqueado por |
|---|---|---|---|---|
| 1 | Configura | Modalidad, responsable titular y suplente, medicina del trabajo, alcance del diagnóstico (3.1 de la especificación) | Configuración completa | — |
| 2 | Designa al responsable | Asistente D-1, D-2 o D-3 según la modalidad, con vista previa y firma | Designación vigente | Paso 1 |
| 3 | Responde la aplicabilidad | Cuestionario de una pregunta por pantalla | Sin respuestas pendientes | — |
| 4 | Haz el diagnóstico | Captura por área con fotografía; visita de confirmación (AEXIS) en el teléfono; firma | DX firmado | Pasos 2 y 3 |
| 5 | Arma el programa | Acciones ya sugeridas por cada aspecto; asignar responsables y fechas; indicador de cobertura | PR firmado | Paso 4 |
| 6 | Comunica | Envío a la comisión (acuses) y CO-2 al personal | N030-12 en «Cumple» | Paso 5; comisión constituida (NOM-019) |
| 7 | Prepara la respuesta inmediata | Puestos que suspenden y que autorizan la reanudación | RI firmada | Paso 2 |
| 8 | Opera | Seguimiento de acciones, riesgos graves, revisión anual | Recurrente | Paso 5 |
| 9 | Informa | Informe anual con valoración | IA firmado | Primer programa firmado |

**NOM-019 · Comisión de seguridad e higiene**

| # | Paso | Qué hace la persona | Se completa con | Bloqueado por |
|---|---|---|---|---|
| 1 | Configura | Representantes por parte, asesor, responsable de la capacitación (3.1 de la especificación) | Configuración completa | — |
| 2 | Pide la designación | Oficio al sindicato o convocatoria con constancia de publicación (CSH-1) | Acuse o constancia | Paso 1 |
| 3 | Las personas trabajadoras designan | Acceso temporal para la mesa o para quien reúne firmas (CSH-2), o carga del oficio sindical | Designación registrada | Paso 2 |
| 4 | Constituye la comisión | Acta CSH-3 y constancias CSH-10 | Acta firmada por todas las personas integrantes | Paso 3 |
| 5 | Capacita | Inducción y programa anual (CSH-7) | Constancias de inducción | Paso 4 |
| 6 | Programa los recorridos | Calendario visual (CSH-4) | Programa con acuse de la Empresa | Paso 4 |
| 7 | Opera | Recorridos guiados, medidas y respuestas, investigaciones, reportes por QR, difusión | Recurrente | Paso 6 |

**NOM-035 · Riesgo psicosocial**

| # | Paso | Qué hace la persona | Se completa con | Bloqueado por |
|---|---|---|---|---|
| 1 | Configura | Responsable, contactos de dudas y de consulta, canalización, firmante del programa (3.1 de la especificación) | Configuración completa | — |
| 2 | Ten tu política | Política de prevención (Axia Compliance) | Política vigente | — |
| 3 | Prepara la evaluación | Confirmar la plantilla; AEXIS abre el evento | Evento abierto | Paso 1 |
| 4 | Aplica | Avance en tiempo real; recordatorios | Ventana cerrada | Paso 3 |
| 5 | Revisa resultados | Reporte e informe (AEXIS) | Informe emitido (16 o más personas) | Paso 4 |
| 6 | Actúa | Programa o «Acciones recomendadas»; adopción y firma | Programa adoptado o «No requiere programa» | Paso 5 |
| 7 | Difunde | Versión para el personal con evidencia | Difusión registrada | Paso 6 |
| 8 | Mantente al día | Periodicidad, Guía I y canalizaciones | Recurrente | Paso 4 |

En centros de 15 o menos, la NOM-035 muestra solo los pasos 1, 2, 3, 4 y 8 (Guía I), y dice en una línea por qué.

### 4.4 Otras NOMs

Cada conversación de NOM entrega su ruta (pasos, qué completa cada paso, bloqueos) y sus tipos de pendiente para la bandeja, con la misma forma de las secciones 3.3 y 4.3. La NOM-017 ya tiene «NOM-017 - Experiencia en la plataforma», que encaja en esta forma.

---

## 5. Estados de las tarjetas que hoy se ven mal

| Tarjeta | Hoy | Debe decir | Color |
|---|---|---|---|
| NOM-030 · Informe anual, sin programa firmado | «Sin programa firmado» | «Todavía no aplica: se ancla en el primer programa» | Gris |
| NOM-030 · Comunicación, sin documentos firmados | «Sin documentos firmados» | «Todavía no aplica: primero firma el diagnóstico» | Gris |
| NOM-019 · Medidas, sin comisión | «Al corriente» | «Todavía no aplica: primero constituye la comisión» | Gris |
| NOM-019 · Recorridos y capacitación, sin comisión | «Sin comisión» (rojo) y «Sin programa» (rojo) | «Todavía no aplica: primero constituye la comisión», con el botón a ese paso | Gris; el rojo queda solo en «Constituye la comisión» |
| NOM-035 · Evaluación, centro de 15 o menos | «No aplica» (verde) | «No aplica en este centro: 15 personas o menos; solo la Guía I» | Gris |
| NOM-035 · Guía I y canalización, sin eventos | «Al corriente» | «Sin canalizaciones pendientes» solo si hubo evento; si no, «Todavía no aplica» | Gris |
| Trabajo de pie · Por determinar | Etiqueta sin acción | «Falta indicar qué puestos trabajan de pie», con botón a Axia RH (PUESTO_BIPEDESTACION) | Ámbar |

---

## 6. Encargos

**A Axia Plataforma (Giorgio)** (`encargos-para-axia-plataforma.md`, 05/12/2026): un solo componente de gráfica de cumplimiento para Axia Compliance y Axia NOMs; la bandeja de entrada (decisión 44) con los tipos de pendiente de la sección 3.3 y el botón «Resolver» que lleva al paso exacto; componente común de «ruta de implementación» y de asistente paso a paso; semáforo único de estados para toda la familia; reglas de experiencia de la sección 2 como reglas generales de pantallas, si la plataforma las adopta.

**A las conversaciones de NOM** (mapa, apartado 6): cada una entrega su ruta y sus tipos de pendiente con la forma de las secciones 3.3 y 4.3.

---

## 7. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Primer ingreso de una Empresa con 2 centros y ninguna configuración | Tablero con «Primeros pasos», gráfica en 0 %, bandeja con los pendientes de configuración y tarjetas de NOM con el botón «Configura» |
| 2 | Pulsar «Resolver» en «Designar al responsable» | Abre directamente el asistente de designación del centro, no la NOM-030 en general |
| 3 | Pulsar la barra de la NOM-019 en la gráfica | Abre la ruta de la NOM-019 del centro elegido |
| 4 | Centro con 0 personas | Tarjeta «Este centro no tiene personas asignadas»; sus filas en «Por determinar»; no baja el porcentaje de la Empresa |
| 5 | 6 personas en la Empresa y 3 con centro | Pendiente «Asignar centro a 3 personas» en la bandeja de RH, con enlace a Axia RH |
| 6 | Intentar el paso «Comunica» de la NOM-030 sin comisión | Candado; el botón dice «Primero: constituye la comisión» y abre el paso 4 de la NOM-019 |
| 7 | Centro sin comisión | Medidas, recorridos y capacitación de la NOM-019 en gris «Todavía no aplica»; solo «Constituye la comisión» en rojo |
| 8 | Cuestionario con 19 respuestas pendientes | Las NOMs en «Por determinar» aparecen en «Por confirmar si te aplican» con «Responder N preguntas» |
| 9 | Dos centros: uno con 10 filas obligatorias y 5 en «Cumple», otro con 30 y 3 en «Cumple» | Porcentaje de la Empresa = 8 ÷ 40 = 20 % (suma de filas, no promedio) |
| 10 | Abrir el tablero en un teléfono | Una columna: gráfica, bandeja, accesos directos, centros |
| 11 | Pendiente de canalización de la NOM-035 | Solo lo ven AEXIS y el contacto de canalización; el título no revela el resultado |
