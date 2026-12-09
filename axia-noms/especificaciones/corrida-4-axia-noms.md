# Corrida 4 de Axia NOMs: qué cargar

Preparado por el Cerebro de Axia NOMs el 07/12/2026. Lleva el número 4 para correr junto con las corridas 4 de la familia. Axia NOMs no tuvo corrida 3: sus ajustes de la NOM-019 viajaron en la corrida 3 de Axia RH.

**Qué reúne:**
- las observaciones del usuario a la corrida del 07/12/2026 (sección 4);
- el módulo **NOM-017** completo (sección 2);
- la interfaz con Axia CYA (sección 3);
- los encargos de Axia RH y Axia CYA del 07/12/2026.

**Orden con las otras líneas.** Se corre **después** de la corrida 4 de Axia Plataforma (`axia-plataforma/especificaciones/corrida-4-funciones-de-plataforma.md`), porque usa:
- su diccionario v1.17;
- sus reglas de pantallas v1.4 (2.9 diseño de pantalla, 2.10 configuración en preguntas, 4.5 asistente paso a paso, 4.8 aviso con registro de lectura);
- sus componentes de campo (silueta, kiosco, QR, plano, carga asistida, captura sin conexión).

Va junto con la corrida 4 de Axia RH, o después de ella, porque esa corrida publica los eventos y el bloque «Equipo de protección» del alta para la NOM-017.

**Si algo ya está programado,** se verifica contra la especificación y se sigue. **Si una especificación choca con otra,** no se elige: se reporta a AEXIS.

---

## 0. Antes de empezar: la corrida 2 no se ve aplicada

Las capturas del 07/12/2026 muestran dos pantallas que la corrida 2 (`corrida-2-experiencia-de-axia-noms.md`, 06/12/2026) ya eliminaba o cambiaba:
- la tabla «Perfiles en la evaluación» con casillas;
- la configuración de la NOM-035 como un formulario de quince campos.

**Si la corrida 2 no se cargó, va primero y completa.** Luego se cargan las secciones 2 a 4 de este archivo. Los casos 1 a 9 de la corrida 2 se repiten en la sección 5 de este archivo para confirmarla.

---

## 1. Qué cargar, en este orden

| # | Archivo | Versión | Qué aplicar |
|---|---|---|---|
| 1 | `corrida-1-experiencia-de-axia-noms.md` | 05/12/2026 | Verificar que esté completa: tablero con gráfica y bandeja, rutas por NOM, semáforo único, «Inspección hoy» |
| 2 | `corrida-2-experiencia-de-axia-noms.md` | 06/12/2026 | Completa si no se cargó (sección 0). Sus reglas de pantalla ya están en las reglas de pantallas v1.4 de Axia Plataforma |
| 3 | `NOM-017 - Especificación para programación.md` y `anexos/nom-017/` | **v1.1** (06/12/2026), con las notas de Cerebro del 07/12/2026 | Módulo completo (sección 2) |
| 4 | `interfaz-con-axia-cya.md` | **v1.2** (07/12/2026) | Matriz de capacitación, datos para la DNC y evidencia de la DNC de la NOM-035 (sección 3) |
| 5 | Sección 4 de este archivo | — | Ajustes por las observaciones del 07/12/2026: NOM-035, NOM-030 y NOM-019 |
| 6 | `NOM-035 - Especificación para programación.md` y `anexos/nom-035/` | **v1.2** (actualizada el 08/12/2026) | Agregado el 08/12/2026: configuración en el paso 1 de la ruta, política de prevención NOM035-PO en el paso 2, DNC, entrega a Axia CYA y casos 29 a 44. Sustituye lo que la sección 3 de este archivo tomaba de la interfaz |
| 7 | `NOM-037 - Especificación para programación.md` y `anexos/nom-037/` | **v1.0** (08/12/2026) | Agregado el 08/12/2026: módulo de teletrabajo completo, con sus casos 1 a 36. Solo aparece en centros con alguna persona con TELETRABAJO_ACTIVO = Sí |

---

## 2. NOM-017 (equipo de protección personal)

**Qué se programa.** Todo lo que dice la especificación v1.1:
- ruta de ocho pasos y tipos de pendiente (3.1 y 3.2);
- pantallas (3.3 a 3.14);
- estados, validaciones, plazos, plan anual e integraciones (4 a 8);
- documentos (9), con los textos literales de los seis anexos de textos (sección 16);
- matriz de obligaciones N017-01 a N017-23 y motor de aplicabilidad (11 y 12), incluidas P21 y la nueva regla de P20;
- casos de prueba 1 a 44 (17).

La forma de las pantallas está en `anexos/nom-017/NOM-017 - Experiencia en la plataforma.md` y en las reglas de pantallas de Axia Plataforma. «NOM-017 - Diagnóstico y diseño» sirve para los puntos PV-017 (4.5) y las variables (8.1).

**Notas de Cerebro del 07/12/2026 que se programan ya:**
- **Autorización de descuento en el registro de entrega** (encargo de Axia RH; decisión del usuario).
  - En entrega y reposición de equipo reutilizable con valor de reposición, el RE ofrece el bloque «Autorización de descuento» con **firma propia**, aparte de la de recibido. El texto literal está en el anexo del modelo NOM017-RE.
  - RE_AUTORIZA_DESCUENTO: Sí/No, sin valor por omisión.
  - Si la persona no la firma, el equipo se entrega igual y se registra No.
  - En el kiosco va en una pantalla aparte, después de la firma de recibido, con dos botones del mismo peso: «Firmar la autorización» y «No firmar».

**Mientras falte algo de otra línea:**

| Falta | Mientras tanto |
|---|---|
| Firma con trazo en tableta (la corrida 4 de la plataforma no la trae) | En el kiosco, firma con código de un solo uso en el teléfono de la persona o en papel impreso (especificación 9.3) |
| Axia CYA activa para la empresa | La casilla «Tomó su curso» (paso 5) acepta que RH cargue la constancia de habilidades laborales (DC-3) de la persona y del tipo de equipo. Se registra, no se valida, como la DNC hecha por otro medio de la NOM-035. Con Axia CYA activa, la constancia llega sola |
| Axia RH no publica todavía los eventos del alta | El paso 5 se arma con las personas del centro y su puesto; el bloque dentro del alta se activa cuando llegue la corrida 4 de Axia RH |
| Comisión de seguridad e higiene sin constituir | La selección se envía solo al responsable de la NOM-030, con la constancia «sin comisión constituida»; no bloquea (caso 9 de la especificación) |
| NOM-002 sin diseñar | Las existencias para emergencias se capturan sin plan; el paso 6 no las exige hasta que exista el plan |

**En el tablero:** tarjeta «Equipo de protección personal · NOM-017».
- Mientras no se sepa si aplica, aparece en «Por confirmar si te aplican», con «Responder N preguntas».
- Con un análisis firmado que no requiere equipo, sale del tablero.

---

## 3. Interfaz con Axia CYA

Se programa lo que dice `interfaz-con-axia-cya.md` v1.2:
- **MATRIZ_CAPACITACION_NOM** con su carga inicial: CAP-017-01, CAP-019-01, CAP-019-02, CAP-030-01 y CAP-035-01. Cada fila tiene un identificador que nunca cambia.
- **MATRIZ_CAPACITACION_PUESTO**, sin nombres.
- **Datos para la DNC** (sección 2): conteos sin nombres. Los resultados de la NOM-035 por área solo salen de áreas con al menos el grupo mínimo de respuestas.
- **DNC en la NOM-035** (sección 3):
  - la fila N035-16 se cumple con la DNC de Axia CYA o con una DNC hecha por otro medio que la Empresa carga (NOM035_DNC_EXTERNA);
  - el expediente de inspección (EXP-035) tiene un punto nuevo;
  - el cliente sin Axia CYA ve un aviso con acuse de lectura, con el texto aprobado.

Si Axia CYA no está activa para la empresa, la matriz y los datos quedan listos y no se consultan. El aviso y la carga de la DNC externa sí funcionan.

---

## 4. Ajustes por las observaciones del usuario (07/12/2026)

### 4.1 NOM-035: «Perfiles en la evaluación» se elimina

**Lo que se ve hoy:** una tabla con casillas por usuario: AEXIS responsable, Recursos Humanos, Dirección, Jefatura, Contacto de canalización, Responsable de acción y Validador de salud, más un «Área (jefatura)». El usuario no entiende para qué sirve.

**Corrección (corrida 2, sección 3; Axia Plataforma, usuarios y perfiles v1.5, sección 4):** la tabla desaparece. Cada función se asigna donde tiene sentido, sin casillas:

| Lo que era una casilla | Dónde se decide ahora |
|---|---|
| AEXIS responsable, Recursos Humanos, Dirección | Son perfiles de la plataforma («Usuarios»). Axia NOMs no los vuelve a preguntar |
| Jefatura y su área | Salen del organigrama de Axia RH: quien tiene personas a cargo es jefatura de su área |
| Contacto de canalización | Pregunta 3 del asistente de la NOM-035 (4.2) |
| Validador de salud | Se elige al validar cada programa de intervención (especificación de la NOM-035 v1.2, 3.1 y 3.7); no se pregunta en la configuración |
| Responsable de acción | Se elige en cada acción del programa de intervención, cuando se arma el programa; no antes |

### 4.2 NOM-035: configuración en cuatro preguntas

**Lo que se ve hoy:** un formulario con quince campos en una sola pantalla:
- responsable;
- canalización de la Guía I y «Institución o profesional»;
- tres contactos con correo;
- grupo mínimo, periodicidad y meses de anticipación;
- dos contactos de Recursos Humanos;
- firmante, cargo y usuario;
- «Activar la vista de empresa».

**Corrección:** el asistente de cuatro pantallas de la especificación de la NOM-035 v1.2, 3.1 (manda sobre la corrida 2, sección 4), con estas precisiones:
- **Pregunta 2** (a dónde se envía a quien necesita atención): el campo del nombre de la institución o del profesional aparece **solo** con la opción «Profesional o institución externa». Con «Institución de seguridad social» no se pide nada más.
- **Pregunta 3** (quién recibe el aviso confidencial): un solo contacto visible, con «Agregar otro» hasta tres. El correo se toma del personal; solo se escribe si la persona es externa.
- **Pregunta 4** (quién atiende y quién firma): precargada, con un toque para cambiar. El cargo del firmante sale de su puesto; «Su usuario» no se pregunta, porque la plataforma lo encuentra por la persona.
- **Fuera de la configuración:**
  - grupo mínimo, periodicidad y meses de anticipación van a «Opciones avanzadas», solo para AEXIS y cerradas;
  - «Activar la vista de empresa» va a la emisión del reporte, solo para AEXIS.
- **Cada pregunta trae su «¿Por qué?»** en una línea:
  - pregunta 1: «firma el informe»;
  - pregunta 2: «la NOM pide canalizar a quien vivió un hecho grave»;
  - pregunta 3: «solo esta persona y AEXIS sabrán quién necesita atención»;
  - pregunta 4: «a quién llama el personal y quién adopta el programa».

### 4.3 NOM-030: la designación del responsable se ve contradictoria

**Lo que se ve hoy:** tres tarjetas que se contradicen.
- «Configuración actual» dice «Responsable: GALLO CLAUDIO».
- «Designación vigente» dice «El centro no tiene responsable vigente».
- «Nueva designación D-1: pendiente de firma» muestra fechas, botones y un archivo opcional, sin decir qué falta.

**Corrección:** una sola tarjeta, **«Responsable de seguridad y salud del centro»**, con un estado y un solo siguiente paso.

| Estado | Lo que dice la tarjeta | Botón principal |
|---|---|---|
| Sin designar | «Este centro todavía no tiene responsable. La NOM-030 pide designar a alguien.» | «Designar responsable» (asistente de configuración) |
| Designado, falta la firma | «**Claudio Gallo** será el responsable cuando firme su designación. Como la Empresa asume ella misma los servicios preventivos, firma su representante.» Debajo, tres pasos numerados: 1. Revisa e imprime el documento; 2. Fírmalo a mano; 3. Registra la firma (puedes subir el escaneo si lo tienes) | «Registrar la firma» |
| Vigente | «**Claudio Gallo** es el responsable desde el 05/12/2026.» | Siguiente paso de la ruta de la NOM-030 |

**Reglas:**
- **La modalidad se muestra en palabras:**
  - «Patrón» = «La Empresa asume los servicios preventivos (permitido en centros de menos de 100 personas)»;
  - «Interno» = «Una persona del personal»;
  - «Externo» = «Un proveedor contratado»;
  - «Mixto» = «Personal propio y un proveedor».

  La clave D-1, D-2 o D-3 solo aparece en el nombre del documento.
- **Lugar y fecha de firma** van precargados, con un solo enlace «Cambiar». No hay un botón aparte «Cambiar lugar y fecha».
- **Botones:**
  - secundarios: «Imprimir para firma» y «Descargar»;
  - terciario: «Descartar», que pide confirmación.

### 4.4 NOM-019: la fotografía de la publicación ya no bloquea, y las fechas de la convocatoria se validan

**Lo que se ve hoy:**
- «Registrar la publicación» no avanza sin la fotografía de la colocación.
- Además, la convocatoria tiene el cierre de candidaturas (05/12/2026) antes de su publicación (07/12/2026), y el sistema lo aceptó.

**Corrección 1, fotografía (propuesta de Cerebro por la observación del usuario; provisional).** La NOM-019 no exige la fotografía. La publicación queda acreditada con la constancia firmada por quien publicó y dos testigos.
- La fotografía pasa a **opcional y recomendada**.
- Si falta, un aviso en ámbar dice: «Sin fotografía, la publicación se acredita con la firma de quien publicó y de dos testigos. La fotografía la refuerza; puedes subirla después.» El botón «Registrar la publicación» sigue activo.
- **Validación 5.1.5 de la especificación de la NOM-019:** la variante B exige la constancia de publicación firmada, ya no la fotografía.
- **Texto de la constancia (CSH-1 B):** la frase final queda condicionada:
  > [SI CSH_FOTO_PUBLICACION]Se adjunta fotografía de su colocación.[FIN SI]
- **Variable nueva:** CSH_FOTO_PUBLICACION (evento; archivo opcional).

**Corrección 2, fechas de la convocatoria** (validaciones nuevas; se suman a la 5.1.6 de la especificación de la NOM-019):

| Regla | Cuándo se revisa | Si no se cumple |
|---|---|---|
| CSH_FECHA_CIERRE_CANDIDATURAS no anterior a la fecha de firma de la solicitud CSH-1 | Al firmar la solicitud | No deja firmar: «El cierre de candidaturas ya pasó. Cambia la fecha.» |
| Inicio de firmas o fecha de la asamblea no anterior a CSH_FECHA_CIERRE_CANDIDATURAS | Al capturar la solicitud | No deja continuar: «Primero se registran las candidaturas y después se vota o se firma.» |
| CSH_FIRMAS_FIN no anterior a CSH_FIRMAS_INICIO | Al capturar la solicitud | No deja continuar |
| CSH_FECHA_PUBLICACION no posterior a CSH_FECHA_CIERRE_CANDIDATURAS | Al registrar la publicación | Aviso: «Publicaste después de que cerraban las candidaturas. Cambia las fechas de la convocatoria y vuelve a firmarla.» Botón principal «Cambiar fechas», que crea una nueva versión de la solicitud para firma |
| CSH_FECHA_RETIRO no anterior a CSH_FECHA_CIERRE_CANDIDATURAS | Al registrar la publicación | No deja registrar: «La convocatoria debe seguir publicada al menos hasta que cierren las candidaturas.» |

Estas correcciones entran también en el encargo de la v1.2 de la especificación de la NOM-019 (mapa, apartado 6).

---

## 5. Casos de prueba

**Corrida 2 (confirmar que se cargó):** casos 1 a 9 de su sección 6.

**NOM-017:** casos 1 a 44 de la especificación v1.1, sección 17.

**Nuevos de esta corrida:**

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Abrir la configuración de la NOM-035 | No aparece «Perfiles en la evaluación». Aparece el asistente de cuatro preguntas |
| 2 | En la pregunta 2 elegir «Institución de seguridad social» | No aparece el campo «Institución o profesional» |
| 3 | En la pregunta 2 elegir «Profesional o institución externa» | Aparece el campo del nombre, obligatorio |
| 4 | Una persona de RH busca el grupo mínimo o la periodicidad | No los ve |
| 5 | Centro con modalidad Patrón y D-1 sin firmar | Una sola tarjeta: «Claudio Gallo será el responsable cuando firme su designación», con «Registrar la firma» |
| 6 | Registrar la firma de D-1 | La tarjeta pasa a «Claudio Gallo es el responsable desde…» y ofrece el siguiente paso de la ruta |
| 7 | Registrar la publicación de la convocatoria sin fotografía | Se registra; aviso en ámbar; la constancia no dice «Se adjunta fotografía» |
| 8 | Firmar una solicitud con el cierre de candidaturas en el pasado | Bloqueado, con el mensaje de 4.4 |
| 9 | Registrar una publicación posterior al cierre de candidaturas | Aviso y botón «Cambiar fechas»; nueva versión de la solicitud |
| 10 | Firmas del 10/12 al 09/12 | No deja continuar |
| 11 | Entrega de guantes reutilizables con valor de reposición; la persona no firma la autorización | Equipo entregado; RE_AUTORIZA_DESCUENTO = No; el RE dice «no firmó la autorización de descuento» |
| 12 | Entrega de cubrebocas desechables | No aparece el bloque de autorización |
| 13 | Persona expuesta sin Axia CYA activa | RH carga la DC-3 en «Tomó su curso»; la casilla se marca; N017-14 pasa a «Cumple» si lo demás está completo |
| 14 | Cliente de la NOM-035 sin Axia CYA | Aviso con el texto aprobado y acuse de lectura; botón «Ya la hice por otro medio: cargarla» |
| 15 | Cargar una DNC externa con fecha de cierre de hace 10 meses | N035-16 en «Cumple»; EXP-035 muestra el punto nuevo con esa DNC |
| 16 | Consultar MATRIZ_CAPACITACION_PUESTO | CAP_ID y subclave por puesto, con número de personas y sin nombres |

---

## 6. Lo que no entra en esta corrida

| Pendiente | Mientras tanto |
|---|---|
| Especificación de la NOM-019 v1.2 (sin CSH_EMP_FUNCIONES, validación de teletrabajo, tarea «Validar lugar de teletrabajo») | Lo de la corrida 2, sección 5, y lo de 4.4 de este archivo se programan ya. La tarea «Validar lugar de teletrabajo» y el acuerdo de adopción se programan desde la especificación de la NOM-037 v1.0 (3.6, 3.7 y 15) |
| Ficha de trabajo de pie | Sin diseñar; fecha límite 03/03/2027 |
| Autodiagnóstico NOMs | Sin especificación de pantallas |
