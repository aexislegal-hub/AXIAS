# NOM-017 — Experiencia en la plataforma

Conversación NOM-017 · 04/12/2026, act. 06/12/2026 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: **revisada por el usuario el 05/12/2026 (provisional); actualizada con la revisión de sencillez y flujo aprobada el 06/12/2026**.

**Cambios del 18/12/2026 (especificación v1.2):** tablero «Por confirmar» por preguntas pendientes; «Opera» con la selección firmada; ronda con las personas no aptas aparte; autorización de descuento en el kiosco; valor de reposición solo en reutilizables; sin cápsulas; instalación de cliente sin pasos 6 y 7. Donde este documento difiera, manda la especificación v1.2.

**Cambios del 06/12/2026 (revisión de sencillez y flujo):**
- ruta de ocho pasos;
- precargas en Configura y un supervisor por centro por omisión;
- preguntas del análisis en lenguaje común;
- selección llenada por el sistema;
- verificaciones de la entrega solo cuando algo cambia;
- el contratista acusa primero;
- «Todos con su equipo completo» en la ronda;
- regla de lenguaje de pantalla.

El detalle está en la especificación v1.1 y en «NOM-017 - Revisión de sencillez y flujo».

**Cambios del 05/12/2026:** se adapta a la forma de la corrida 1 de experiencia de Axia NOMs (encargo del mapa del 05/12/2026):
- tarjeta en el tablero de la línea;
- ruta de implementación (sección 3);
- tipos de pendiente para la bandeja (sección 4);
- semáforo único (sección 5);
- figuras como funciones calculadas (sección 6);
- membrete por documento (sección 13).

Contratistas y visitantes se ajustan a la regla de externos sin usuario de Axia Plataforma (sección 10). El fondo no cambia.

Principio: cada obligación de la NOM se cumple **haciendo** algo en la pantalla, no llenando un formato. El documento que se exhibe en la inspección sale solo de lo que se hizo.

---

## 1. Reglas comunes

Rigen las diez reglas de experiencia de la línea (corrida 1, sección 2): ninguna pantalla solo de texto; siempre un siguiente paso; asistentes, no formularios; semáforo único; títulos con verbo; «¿Por qué?» en cada paso; estados vacíos útiles; «Obligaciones» en lugar de «matriz»; celular; sin recaptura. Además, en la NOM-017:

| Regla | Detalle | Fundamento o motivo |
|---|---|---|
| Dentro del turno | Tareas y avisos a personas trabajadoras solo dentro de su turno, salvo riesgo grave | Regla de la línea |
| Fotografías sin rostros | Aviso en la cámara; fotografías tomadas dentro de la aplicación, que no se guardan en la galería | Regla de la NOM-019 |
| Idioma | Las pantallas de la Persona Trabajadora y el procedimiento, en su idioma cuando no habla español | 7.1 y 7.2 |
| Sin datos de salud | Los ajustes del equipo por características físicas o discapacidad se describen como ajuste del equipo, nunca como condición; solo los ven RH y el responsable de entrega | Datos sensibles (plataforma, sección 7) |

---

## 2. Tarjeta en el tablero de la línea

- **Nombre:** «Equipo de protección personal · NOM-017».
- **Anillo de avance** de la ruta y porcentaje de cumplimiento de sus filas obligatorias.
- **Botón con el siguiente paso** («Analiza los riesgos», «Elige el equipo», «Entrega el equipo a 4 personas»).
- **Por confirmar si te aplica.** Mientras falte alguna pregunta del paso 2 (v1.2; antes decía «mientras NOM017_REQUIERE = Por determinar»), la tarjeta aparece en la fila «Por confirmar si te aplican» con «Responder N preguntas» (P21 y las de P06 a P15 sin respuesta). Si las respuestas la activan, pasa a la fila normal con el paso «Analiza los riesgos».
- **No aplica.** Con un análisis firmado que no requiere equipo, la tarjeta sale del tablero y se consulta en «Ver obligaciones», con el análisis como evidencia.

---

## 3. Ruta de implementación (v1.1: ocho pasos)

La ruta, con qué hace la persona, cómo se completa cada paso y sus bloqueos, está en la especificación v1.1, sección 3.1 (manda la especificación):

1. Configura
2. ¿Te aplica?
3. Analiza los riesgos
4. Elige el equipo: carga, compara, firma la selección, revisa y firma el procedimiento
5. Prepara a cada persona: una lista por persona con «Conoce sus riesgos», «Tomó su curso» y «Tiene su equipo»
6. Señaliza y prepara visitantes y emergencias
7. Contratistas (solo si el centro los recibe)
8. Opera

**Al terminar la ruta** la NOM pasa a «Operación». Quedan arriba las tareas recurrentes con su próxima fecha:
- ronda semanal;
- refuerzos de capacitación por vencer;
- equipo con vida útil por cumplirse;
- revisión anual del análisis;
- existencias bajo el mínimo.

**Contador ámbar:** «N personas todavía no pueden hacer tareas que requieren equipo de protección», con «Completar».

---

## 4. Tipos de pendiente para la bandeja

> v1.1: los títulos de los pendientes en lenguaje común están en la especificación, 3.2, que manda.


| Origen | Pendiente | Para quién | Se cierra cuando |
|---|---|---|---|
| NOM-017 | Configurar responsables de entrega y supervisores del centro | RH, AEXIS | Configuración completa |
| NOM-017 | Hacer el análisis de riesgos; programar la visita de confirmación; firmar el análisis | Quien realiza el análisis, AEXIS; representante | NOM017-AR firmado |
| NOM-017 | Revisar el análisis por un cambio (proceso, puesto, accidente, medida de la comisión, cambio de equipo) | Quien realiza el análisis | Nueva versión firmada |
| NOM-017 | Cargar el certificado o la ficha de un modelo; renovar un certificado por vencer | RH (o quien compra) | Documento vigente confirmado |
| NOM-017 | Dar opinión sobre la selección del equipo | Responsable de la NOM-030; integrantes de la comisión | Respuesta registrada o plazo vencido |
| NOM-017 | Firmar la selección; firmar el procedimiento | Quien realizó la selección; representante | Documento firmado |
| NOM-017 | Validar la traducción del procedimiento | RH | Traducción validada |
| NOM-017 | Acusar la hoja de riesgos y el procedimiento | Persona Trabajadora | Acuse registrado |
| NOM-017 | Tomar el curso de equipo de protección o su refuerzo | Persona Trabajadora (Axia CYA) | Constancia registrada |
| NOM-017 | Entregar equipo a una persona nueva o que cambió de puesto; reponer equipo que cumple su vida útil | Responsable de entrega | Registro de entrega firmado |
| NOM-017 | Firmar la recepción del equipo | Persona Trabajadora | Firma registrada |
| NOM-017 | Atender un reporte de equipo que ya no protege | Responsable de entrega | Reposición o reparación registrada (plazo NOM017_DIAS_REPORTE) |
| NOM-017 | Hacer la ronda semanal del área | Supervisor del área | Registro de supervisión de la semana |
| NOM-017 | Resolver la causa de un uso incorrecto atribuible a la Empresa (falta entrega, curso o acuse) | RH; responsable de entrega | Causa resuelta |
| NOM-017 | Reponer existencias para visitantes o emergencias | Responsable de entrega | Existencias en el mínimo o arriba |
| NOM-017 | Comunicar riesgos y equipo a un contratista antes del inicio | Quien contrata, RH | NOM017-CT acusado |
| NOM-017 | Supervisar a un contratista durante sus trabajos | Supervisor del área | Registro de supervisión del periodo de trabajos |
| NOM-017 | Colocar la señalización de un área de uso obligatorio | RH, mantenimiento | Fotografía registrada |

**Privacidad.** El pendiente de un ajuste por características físicas solo lo ven RH y el responsable de entrega, y su título dice «Entregar equipo con ajuste», sin la causa. La jefatura no recibe pendientes de reportes de reacción adversa de su equipo.

---

## 5. Semáforo y estados propios

| Estado | Color | Texto en pantalla |
|---|---|---|
| Fila N017 en «Cumple» | Verde | «Cumple» |
| Análisis en «Preliminar» | Azul | «En curso: falta la visita de confirmación» |
| NOM017_REQUIERE = Por determinar | Ámbar | «Por confirmar si te aplica», con botón a las preguntas |
| Persona con NOM017_APTA_EXPUESTA = No | Ámbar | «Todavía no puede hacer tareas que requieren equipo de protección: falta su hoja / su curso / su equipo», con botón. La jefatura ve solo la primera frase |
| Certificado por vencer | Ámbar | «Por vencer», con botón «Cargar el nuevo» |
| Certificado vencido o modelo sin documento | Rojo | «Vencido», con botón |
| Entregas, procedimiento o capacitación sin selección firmada | Gris | «Todavía no aplica: primero elige el equipo» |
| Recomendación de la comisión sin comisión constituida | Gris | «Todavía no aplica: primero constituye la comisión (NOM-019)» |
| Contratistas con CENTRO_RECIBE_CONTRATISTAS = No | Gris | «No aplica: este centro no recibe contratistas» |
| NOM con análisis firmado sin equipo | Gris | «No aplica: el análisis no requiere equipo de protección» |

---

## 6. Figuras de la NOM-017 (funciones calculadas)

Son funciones calculadas de la plataforma («Responsable de NOM y figuras de cada NOM», usuarios y perfiles, sección 4): no se asignan a mano y se quitan con la baja, el cambio de puesto o el retiro de la designación en la configuración.

| Figura | Se configura en | Qué habilita |
|---|---|---|
| Responsable de entrega de EPP | Paso 1, por centro (una o más personas) | Modo kiosco; registro de entregas, reposiciones, revisiones, limpieza, mantenimiento, resguardo y disposición final; existencias; ver los ajustes de equipo de las personas del centro |
| Supervisor de EPP | Paso 1: uno para todo el centro por omisión; por área si se elige «Asignar por área» (NOM017_SUPERVISOR_MODO) | Ronda semanal; supervisión de contratistas; ver la silueta esperada de las personas de su área |
| Quien realiza el análisis o la selección | Paso 1, del catálogo de responsables | Asistentes del análisis y la selección; firma de esos documentos |

La persona responsable de entrega puede ser la misma que la supervisora; el sistema no lo impide.

---

## 7. Silueta del cuerpo y asistente del análisis

> v1.1: la parte del cuerpo se marca sola al elegir el equipo. «¿Para qué se usa?» se sustituye por «¿Hay otra forma de controlar este riesgo?» con tres respuestas comunes. Las medidas existentes se proponen del diagnóstico. El análisis por área es una sola pregunta al final de cada área. Detalle: especificación, 3.4.


**Silueta.** Es una figura humana interactiva con las regiones del apéndice de la norma (cabeza; ojos y cara; oídos; aparato respiratorio; extremidades superiores; tronco; extremidades inferiores; otra). Se usa en cuatro lugares:
- **en el análisis:** se tocan las regiones expuestas por un riesgo y aparecen como tarjetas los tipos de equipo sugeridos (apéndice no normativo);
- **en la selección:** cada región muestra el modelo elegido con su semáforo de certificación;
- **en «Mi equipo»:** la Persona Trabajadora ve su equipo por región;
- **en la supervisión:** se marca qué región iba sin protección.

**Asistente del análisis:**
1. **Inicio.** Puestos y áreas del centro, con cuántos faltan por analizar.
2. **Por puesto, en tarjetas.**
   - Las actividades principales llegan de Axia RH, marcadas «Viene de Axia RH».
   - Por cada actividad hay preguntas de Sí/No que proponen riesgos ya clasificados: «¿usa herramientas con filo?», «¿maneja productos de limpieza o químicos?», «¿está cerca de equipo con ruido fuerte?», «¿tiene contacto con fluidos o residuos de personas o animales?».
   - Los aspectos del diagnóstico de la NOM-030 del área llegan marcados «Viene de la NOM-030».
3. **Silueta y tipo de equipo,** o «No requiere equipo» con la medida que lo controla.
4. **¿Para qué se usa?** Tres botones con una frase cada uno:
   - **Transitoria:** abre la creación de la acción en el programa de la NOM-030, con fecha.
   - **Complemento.**
   - **Respaldo.**
5. **Áreas.** Plano opcional o lista. Un riesgo del lugar pinta el área como de uso obligatorio y crea las tareas de señalización y de equipo para visitantes.
6. **Revisión.** Vista previa del documento en vivo, lista de faltantes que se puede pulsar y envío a firma.
7. **Visita de confirmación** (AEXIS, en el teléfono, sin conexión). Confirma o corrige cada fila con fotografía.

---

## 8. Selección y recomendación

> v1.1: los cinco elementos del 5.3 a) los llena el sistema; la persona solo ve los pendientes (especificación, 3.6).


- **Comparador** por tipo de equipo, en tarjetas lado a lado: protección, limitaciones, tallas, vida útil, semáforo de certificación y si es compartible.
- **Envío a recomendación** con un botón.
- **Bandeja** de los integrantes de la comisión y del responsable: tarjeta con el puesto, el riesgo, la silueta y el modelo, y tres botones: «Sin observaciones», «Recomiendo con cambios», «No recomiendo».
- **Cuenta regresiva** del plazo NOM017_DIAS_RECOMENDACION; al vencer se habilita la firma.

---

## 9. Catálogo de equipo

> v1.1: los campos obligatorios dependen del tipo de equipo (cuatro para desechables) y las etiquetas van en lenguaje común (especificación, 3.5).


- **Carga asistida.** La Empresa sube el PDF del fabricante o el certificado. El sistema propone los campos del catálogo y de la ficha (protección, grado, limitaciones, cuándo no protege, verificación, limpieza, almacenamiento, vida útil, disposición, NOM de producto, organismo, número y vigencia). Una persona los confirma antes de guardar.
- **Alertas** de certificado por vencer y de vida útil de lo entregado.
- **Vista previa de la ficha de uso** (NOM017-PU, parte B) mientras se captura.

---

## 10. Contratistas y visitantes

> v1.1: el contratista marca sus riesgos y su equipo en casillas y acusa primero; la lista de personal y las constancias las sube después, en el mismo enlace (especificación, 3.11).


**Contratistas.** Son externos sin usuario (Axia Plataforma, usuarios y perfiles, sección 11).
- **Comunicación.** La Empresa elige el contratista, las áreas donde trabajará y las fechas. El sistema arma NOM017-CT con los riesgos y el equipo de esas áreas y adjunta los reglamentos y procedimientos del centro.
- **Enlace de un solo uso.** Se envía al correo del representante del contratista, ligado a su correo y al documento, con vencimiento. Ahí consulta, acusa y sube las constancias de capacitación de su personal. Las constancias se registran, no se certifican.
- **Bitácora.** Cada apertura y acción queda registrada.
- **Antes del inicio,** el supervisor ve si el CT está acusado y la lista de personas del contratista con constancia cargada.
- Con «Servicios u obras especializadas», enlace al autodiagnóstico REPSE con la ruta de contratante preseleccionada y, con Axia REPSE, el estado del registro del contratista a la vista, solo como información (v1.3).
- Con Axia Compliance, tarjeta «Cláusula de seguridad» al dar de alta al contratista y su estado a la vista, sin bloquear (v1.4; especificación, 3.11).
- En el enlace, antes de subir la lista, «Descargar el aviso» de privacidad para entregarlo a cada persona (v1.4).
- El enlace sigue activo hasta el fin de los trabajos, solo para actualizar la lista de personal; también puede cargarla quien contrata (v1.5; especificación, 3.11).
- El estado de la cláusula se muestra por comunicación. En la ronda, medidas abiertas del contratista y botón «Registrar una medida», sin condicionar que se detenga el trabajo (v1.5; especificación, 3.12).

**Visitantes (opcional por centro, apagado por omisión).**
- Pantalla en el acceso, sin usuario, con el equipo obligatorio del área a la que van, préstamo y devolución con firma en la tableta.
- Requiere un aviso de privacidad para visitantes, por redactar.
- Es buena práctica: el 5.5 a) solo exige disponer del equipo.

---

## 11. Entrega

> v1.1: las verificaciones solo se preguntan en la primera entrega, en un cambio de modelo o talla, o con ajuste; el motivo y el destino se sugieren; el valor de reposición lleva la leyenda de que no se cobra por desgaste normal (especificación, 3.9).
> v1.2: el valor de reposición solo se pide en equipo reutilizable; después de la firma de recibido, pantalla aparte de autorización de descuento con «Firmar la autorización» y «No firmar» (especificación, 3.9).


**Modo kiosco en el almacén:**
1. La persona se identifica con el QR de su gafete, número de empleado o nombre.
2. La pantalla muestra lo que le corresponde por puesto y por área, lo que ya tiene vigente y la talla de su última entrega.
3. El responsable elige el motivo (entrega inicial, desgaste, daño, caducidad, cambio de modelo, incidente) y la cantidad.
4. Verificación rápida en pantalla: talla, compatibilidad con anteojos, auxiliares o prótesis, y ajuste necesario.
5. Firma de la persona en la tableta o con código de un solo uso en su teléfono; firma del responsable.
6. NOM017-RE se genera y aparece en «Mis entregas».

**Dentro del alta** (decisión del 04/12/2026): el mismo flujo aparece en el alta de Axia RH. Ahí la persona firma el acuse de la hoja de riesgos y la recepción del equipo. Se imprime con el kit de contratación si el puesto tiene análisis firmado.

**Otras funciones:**
- dotación periódica de desechables, con una firma por dotación;
- existencias con mínimo;
- devolución y disposición final con destino.

---

## 12. «Mi equipo», supervisión, tablero e inspección

> v1.1: en la ronda, «Todos con su equipo completo» y solo se marcan las excepciones; en el portal, «Conoce los riesgos de tu puesto y tu equipo» (especificación, 3.12 y 3.13).
> v1.2: «Opera» se abre con la selección firmada; en la ronda, las personas que todavía no pueden hacer tareas expuestas van aparte y no se marcan solas como excepción; sin cápsulas (especificación, 3.1, 3.12 a 3.14).


**«Mi equipo»** (portal de la Persona Trabajadora, visor sin descarga):
- su silueta;
- hoja de riesgos con «qué te puede pasar si no lo usas» y «Recibí y entendí»;
- fichas y videos;
- revisión antes del turno, si el centro la activa (NOM017_REVISION_PRETURNO);
- «Mi equipo ya no protege», con fotografía;
- «Mis entregas»;
- «Mis cursos».

**Ronda semanal del supervisor** (teléfono, sin conexión):
- Las personas del turno aparecen con su silueta esperada; se marca «Completo», «Incompleto» o «Sin equipo».
- Ante un incumplimiento, el sistema revisa entrega, constancia y acuse vigentes:
  - si existen, ofrece abrir el procedimiento del RIT;
  - si falta algo, la causa es de la Empresa: crea el pendiente para resolverla y no sanciona.

**Inspección hoy** (botón común de la línea): EXP-017 del centro en el orden del 9.3; lista de lo que falta, con botón; lista de verificación física; muestra de personas según la Tabla 1 de la norma. Sin cápsula de repaso (v1.2).

---

## 13. Membrete por documento (DOC_MEMBRETE)

| Documento | DOC_MEMBRETE | Motivo |
|---|---|---|
| NOM017-AR, NOM017-SE, NOM017-PU (con fichas), NOM017-CR, NOM017-RE, NOM017-CT, NOM017-SV, EXP-017 | Empresa | La Empresa los emite, adopta o exhibe como propios (C15). Sin membrete cargado salen sin membrete. AEXIS solo aparece con el nombre de la persona que realizó el análisis o la selección, porque la NOM exige su firma (5.1 g) |

Ningún documento de la NOM-017 lleva el membrete de AEXIS.

---

## 14. Límites de lo interactivo

| Lo que la pantalla no sustituye | Por qué |
|---|---|
| La parte práctica de la capacitación | 5.9 a) |
| La visita de confirmación | Sin visita, el análisis queda «Preliminar» |
| La revisión física del equipo por la Persona Trabajadora | La casilla es evidencia, no la revisión |
| La firma de quien hizo el análisis | 5.1 g) |
| La sugerencia del apéndice | No es normativa |
| La extracción automática de fichas y la traducción asistida | Siempre las confirma una persona |

---

## 15. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM017_RESP_ENTREGA | Configuración NOMs (centro) | Una o más personas del alta; obligatoria con NOM017_REQUIERE = Sí | Figura «Responsable de entrega de EPP» |
| NOM017_SUPERVISOR_MODO | Configuración NOMs (centro) | Centro / Por área; Centro por omisión (v1.1) | Cómo se pide NOM017_SUPERVISOR |
| NOM017_SUPERVISOR | Configuración NOMs (centro o área, según el modo) | Una o más personas del alta; con modo Por área, por cada área de uso obligatorio o con puestos expuestos | Figura «Supervisor de EPP»; ronda semanal |
| NOM017_REVISION_PRETURNO | Configuración NOMs (centro) | Sí/No; No por omisión | Lista antes del turno |
| NOM017_CHECK_PRETURNO | Evento (persona y turno) | Casillas por equipo; una falla crea NOM017_REPORTE | Evidencia de 6.3 (BP) |
| NOM017_PLANO_CENTRO | Configuración NOMs (centro) | Imagen opcional con áreas marcadas | Vista de áreas |
| NOM017_VISITANTES_REGISTRO | Configuración NOMs (centro) | Sí/No; No por omisión; con Sí exige el aviso de privacidad de visitantes vigente | Pantalla de acceso |
| NOM017_VISITANTE | Evento | Nombre, empresa, área, equipo prestado, devolución, firma | Préstamo (BP) |
| NOM017_CT_ENLACE | Evento (contratista) | Enlace de un solo uso: correo, documento, vencimiento, bitácora | Acuse y carga de constancias |
| NOM017_CONTRATISTA_PERSONAL | Evento | Persona del contratista, constancias cargadas, fecha | Lista previa al inicio |
| EPP_FICHA_EXTRACCION | Evento (catálogo) | Campos propuestos, persona que los confirmó, fecha | EPP_CATALOGO |
| NOM017_RUTA_PASO | Sistema (centro) | Estado por paso de la sección 3 | Tarjeta, ruta y anillo de avance |

**Encargos a Axia Plataforma** (por conducto del Cerebro):
- componente de silueta reutilizable;
- modo kiosco con firma en tableta y QR;
- carga asistida de fichas con confirmación humana;
- traducción asistida con validación humana;
- pantalla de visitantes sin usuario;
- enlace de un solo uso para contratistas con carga de archivos;
- plano del centro con áreas que se pueden pulsar;
- tipos de pendiente de la sección 4;
- figuras de la sección 6 como funciones calculadas;
- códigos de firma NOM017-AR, SE, PU, CR, RE y CT.

**Axia CYA:** sin cápsulas (v1.2; N3.6 de la corrida 4). «Mi equipo» muestra como repaso las fichas del procedimiento.
