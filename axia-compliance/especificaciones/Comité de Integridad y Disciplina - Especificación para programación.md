# AXIA COMPLIANCE — COMITÉ DE INTEGRIDAD Y DISCIPLINA

**Especificación para programación v1.4.1** · 23/12/2026 (v1.4, 23/12/2026; v1.1 a v1.3, 22/12/2026; v1.0, 15/12/2026; pendiente 13.1 resuelto por el usuario el mismo día) · Hilo 2 de Axia Compliance (Comité de Integridad y Disciplina)

**Estado.** El usuario aprobó en revisión final el modelo maestro (corte 2, versión final, 15/12/2026; PR 11 y PR 12). Esta especificación sale de ese modelo y el usuario la **aprobó el 15/12/2026**, con los textos del sistema de 11.2 y sin variante para clientes sin Axia Compliance (13.1). La redactó el hilo 2 y se integró en `axia-compliance/especificaciones/` ese mismo día, con autorización del Cerebro.

**Cambios de la v1.4.1 (23/12/2026, Nota de Cerebro):** 9.3 remite a las preguntas del curso cotejadas con COMP-CI v1.4 y COMP-IN v1.3. Análisis: `cortes/Corte - Encargo de Axia CYA del 23-12-2026 (preguntas y eventos).md`, CB6.

**Cambios de la v1.4 (23/12/2026, Nota de Cerebro; revisión final de COMP-CI v1.4 y COMP-IN v1.3, aprobada por el usuario el 23/12/2026 («Aprobados»; PR 167)).** Van marcados «(v1.4)»: firma del FD-3 cuando no hubo mayoría (2.4, 5.4 y V-CI-15); designación para un solo caso, sin publicarla (2.2, 2.3 y TXT-CI-DESIGNACION-CASO); quién no puede integrar el Comité (V-CI-6); personas sin capacitación previa (V-CI-4 bis); a quién se informa quién escucha el caso (2.4); versión nueva del curso con la numeración vigente (9.3); Anexo 2 (11.1), y casos 29 a 35. Análisis: `cortes/Corte - Revisión final del Comité y de la investigación.md`.

**Cambios de la v1.3 (22/12/2026, Nota de Cerebro; especificación de COMP-IN aprobada por el usuario).** `Procedimiento de investigación y resolución de faltas - Especificación para programación.md` rige lo que COMP-IN agrega al Comité, y sustituye la remisión de la v1.2 a la sección VIII del corte: aviso con tres datos de cada reporte interno, sin acceso al expediente (2.2); revisión del informe que propone archivar una falta grave o muy grave, con al menos dos integrantes habilitados y las exclusiones de 2.3 de esta especificación (2.8); causa y corrección al concluir (2.10), e informe anual COMP-RA (2.11). La asignación, la recusación, la votación y la revisión de faltas leves no cambian.

**Cambios de la v1.2 (22/12/2026, Nota de Cerebro; procedimiento de investigación y resolución de faltas, COMP-IN, aprobado por el usuario).** Los apartados 4 a 8 de COMP-CI pasaron a COMP-IN y los 9 a 12 son ahora 5 a 8. Las remisiones de esta especificación a «COMP-CI 4» a «COMP-CI 12» siguen la numeración de la v1.2 de COMP-CI y se leen con la tabla de equivalencias de `modelos/Lineamientos del Comité de Integridad y Disciplina (COMP-CI).md` (v1.3). Las reglas de decisión, recusación, desempate y revisión no cambian. Sí cambia: (a) TXT-CI-NOCONFLICTO cita COMP-IN 6.3; (b) COMP-CI v1.3 y COMP-IN se publican juntos; (c) V-CI-6 bloquea también a quien investiga un reporte interno, solo en ese expediente (COMP-IN 6.2 y 6.3 e). El resto de COMP-IN tendrá su propia especificación; mientras tanto, rige la sección VIII de su corte.

**Cambios de la v1.1 (22/12/2026, Nota de Cerebro; carátula de las políticas, aprobada por el usuario).** Van marcados «(carátula)». COMP-CI lleva carátula, con fecha de vigencia propia (COMPLIANCE_CI_FECHA), distinta de la del Anexo 1 (COMITE_INTEGRACION_FECHA). El Anexo 1 no lleva carátula y su cambio no es una versión nueva de los lineamientos. Reglas y formato: `modelos/Carátula de las políticas.md`. Variables: PL-19.

**Qué cubre y qué no.**
- **Cubre** lo que es propio de Axia Compliance:
  - la integración del Comité: captura, requisitos, incompatibilidades, cartas, capacitación, designación y cese;
  - la generación, difusión y revisión de los lineamientos (COMP-CI) y de su Anexo 1;
  - las reglas del Comité que el expediente disciplinario de Axia RH debe aplicar: asignación de integrantes, excusa, recusación, desempate, ruta del protocolo y revisión de faltas leves;
  - el tablero de cumplimiento de la categoría «Comité de Integridad».
- **No repite:**
  - el procedimiento disciplinario, los formatos FD-1 a FD-6 ni sus plazos, que especifica Axia RH (`axia-rh/especificaciones/rit.md` v1.9, secciones 4 y 6);
  - el canal, el acta de cierre ni los accesos del canal, que especifican la del canal y del protocolo (`axia-compliance/especificaciones/Canal de denuncias y protocolo - Especificación para programación.md` v1.1) y Axia Plataforma (`usuarios-y-perfiles.md` v1.10, 7.2).
- **Precedencia.**
  - Accesos, perfiles, firma y bitácora: manda Axia Plataforma.
  - Formatos y plazos del expediente disciplinario: manda Axia RH.
  - Integración del Comité, sus reglas de decisión, la revisión de faltas leves y la ruta del protocolo en el Comité: manda esta.
  - Si chocan, el programador no elige: reporta a AEXIS. Los choques que ya se conocen están en la sección 15.

**Fuente normativa** (verificada en el corte; [PV] = por verificar).
- LFT: art. 423, fr. X (disposiciones disciplinarias en el RIT; derecho a ser oído; suspensión de hasta 8 días); arts. 424 y 425 (depósito); art. 517, fr. I (un mes para disciplinar); art. 47 (aviso de rescisión); art. 132, fr. XXXI.
- NOM-035-STPS-2018, 8.2 g) 2 (capacitación de quien aplica el protocolo).
- LGRA, art. 25 (política de integridad; procesos disciplinarios y capacitación) [texto literal en el DOF, PV].
- LFPDPPP (DOF 20/03/2025): minimización y confidencialidad. Reglamento no publicado [PV].
- RIT de Axia RH: arts. 76 a 86, Anexo C, FD-1 a FD-5 (cambio 13).

**Documentos de diseño.** Explican el porqué; en el detalle, **manda esta especificación**.

| Documento | Dónde |
|---|---|
| Corte del Comité (corte 2, versión final) | `axia-compliance/cortes/Corte - Comité de Integridad y Disciplina.md` |
| Lineamientos del Comité (COMP-CI) | `axia-compliance/modelos/Lineamientos del Comité de Integridad y Disciplina (COMP-CI).md` |
| Carta compromiso (COMP-CC), carácter «Integrante del Comité» | `axia-compliance/modelos/Carta compromiso (COMP-CC).md` |
| Protocolo (COMP-PR), 7.7 | `axia-compliance/modelos/Protocolo (COMP-PR).md` |
| Expediente disciplinario y formatos | `axia-rh/especificaciones/rit.md` v1.9, secciones 4 y 6 |

---

## 0. Convenciones

- **Variables.**
  - Se usan los nombres canónicos del diccionario único.
  - Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas y notas no se imprimen.
  - Las variables nuevas (12.3) se piden a Axia Plataforma o Axia RH. Mientras no se registren, se programan con el nombre propuesto y el motor resuelve el alias.
- **Días.** Todos los plazos de esta especificación son **días naturales**, como los del expediente disciplinario (decisión del usuario en Axia RH, 18/11/2026). No se recorren si caen en día inhábil, porque la fecha límite del art. 83 del RIT (LN) tampoco se recorre.
- **LN.** `EXP_FECHA_LIMITE_NOTIFICACION` del expediente (RIT 4.3).
- **Integrante habilitado.** Integrante de `COMITE_INTEGRANTES` sin fecha de fin, con designación firmada y carta COMP-CC vigente (5.1).
- **Arial** en todos los documentos generados; sin marca AEXIS ni Axia.

---

## 1. Arquitectura

### 1.1 Activación

| Condición | Qué se genera |
|---|---|
| LINEA_ESTADO de Axia Compliance = Activa y CANAL_DENUNCIAS_PLATAFORMA = Sí | COMP-CI con su Anexo 1; cartas COMP-CC de integrantes; reglas de las secciones 2 a 10 en el expediente disciplinario |
| Axia Compliance ≠ Activa o CANAL_DENUNCIAS_PLATAFORMA = No | Nada de este bloque. `COMITE_INTEGRANTES` se sigue capturando en Axia RH como hoy (pendiente 13.1) |

- COMP-CI imprime 3.1 según `PLANTILLA_NUM` **al generar cada versión**. Si `PLANTILLA_NUM` cruza el umbral de 15 en cualquier sentido, el sistema avisa a Consultoría AEXIS y al Administrador de la Empresa que hay que generar una versión nueva y revisar la integración. No la genera solo.
- Las reglas del expediente (asignación, recusación, desempate, revisión) se aplican aunque Axia CYA no esté activa.

### 1.2 Bloques

1. **Integración** (por empresa, una vez y en cada cambio): integrantes, cartas, capacitación, designación, Anexo 1 y difusión (2.1, 2.2 y pantalla 3.1).
2. **Actuación** (por expediente disciplinario): asignación, excusa, recusación, decisión, ruta del protocolo y revisión de faltas leves (2.3 a 2.6 y pantalla 3.2).
3. **Cumplimiento**: tablero de la categoría y plan anual (sección 8).

### 1.3 Dependencias

| Necesita | De | Si no está |
|---|---|---|
| Expediente disciplinario, FD-1 a FD-5, `COMITE_ASISTENTES` | Axia RH, RIT v1.9 | No se programa el bloque 2 |
| Formato de resolución de la revisión de falta leve | Axia RH (encargo RH-2) | La revisión se resuelve en texto libre con la estructura de 11.2 y se carga firmada |
| Bloques de recusación y sustitución en FD-2 | Axia RH (encargo RH-3) | La recusación se registra en la pantalla 3.2 y se anexa al expediente |
| Función calculada «Integrante del Comité» | Axia Plataforma (encargo PL-1) | RH captura por el Comité y los integrantes firman en papel; se carga el escaneo |
| Firma del Anexo 1 por el representante legal | Axia Plataforma, firma electrónica | Firma autógrafa y escaneo |
| Constancias de capacitación | Axia CYA (encargo CYA-1) | Captura de la fecha con evidencia |

---

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué hace | Quién | Evidencia |
|---|---|---|---|
| 1 | Captura de integrantes en `COMITE_INTEGRANTES` con las validaciones de 6.1 | Administrador de la Empresa o Consultoría AEXIS | Lista |
| 2 | Carta COMP-CC, carácter «Integrante del Comité», de cada integrante | Cada integrante | COMP-CC firmada |
| 3 | Capacitación antes de actuar (CYA-1) | Axia CYA o constancia cargada | Fecha de constancia |
| 4 | Designación: el Anexo 1 se genera con los integrantes capturados y lo firma el representante legal | Representante legal (`REP_NOMBRE`, `REP_CARACTER`) | Anexo 1 firmado; folio COMP-CI |
| 5 | Revisión de COMP-CI («Revisada») por el Administrador de la Empresa, con su fecha de vigencia y, desde la versión 2, el resumen del cambio (carátula); publicación de COMP-CI y del Anexo 1 a las Personas Trabajadoras activas | Administrador de la Empresa; Sistema | Registro de lectura por persona |
| 6 | Revisión anual de los lineamientos y la integración | Consultoría AEXIS con el Administrador de la Empresa | `COMPLIANCE_CI_REVISION_FECHA` |

- El paso 4 exige que cada integrante tenga el paso 2; el paso 3 sin cumplir da alerta, no bloqueo (V-CI-4 y V-CI-4 bis).
- Un integrante solo puede ser asignado a un expediente cuando está **habilitado** (5.1).

### 2.2 Cambio de integración

- Alta, cese o cambio de titular a suplente: se captura en `COMITE_INTEGRANTES` y genera un **Anexo 1 nuevo** con su `COMITE_INTEGRACION_FECHA`, que firma el representante legal y se publica con registro de lectura. El Anexo anterior se conserva.
- (v1.4) **Excepción:** los integrantes «Para el caso» no aparecen en el Anexo 1, no generan uno nuevo ni se publican. Publicarlos revelaría que hay un caso contra alguien con mando sobre todo el Comité (COMP-CI 8). Su designación es el documento de 2.3, paso 4.
- Cese automático: baja de la Persona Trabajadora, fin del contrato del externo, medida firme por falta grave o muy grave del integrante, hechos acreditados en un acta de cierre contra el integrante, o revocación. El sistema pone la fecha de fin y avisa al Administrador de la Empresa.
- Si los integrantes habilitados bajan del mínimo (5.2), alerta inmediata y alerta crítica a los 10 días naturales (V-CI-2).
- Los cambios de integración no generan versión ni alerta del RIT (RIT 3.2).

### 2.3 Asignación y excusa (por expediente)

1. RH abre la pantalla 3.2 del expediente y propone integrantes. El sistema solo muestra **habilitados** y excluye sin intervención (V-CI-7):
   - la persona señalada y su `PERSONA_JEFATURA` (y la línea de mando hacia arriba, según el organigrama);
   - quien la persona señalada tenga como jefatura directa a su cargo (integrantes subordinados directos);
   - `EXP_REPORTA`;
   - en la revisión de falta leve, quien firmó el FD-4 como jefatura y la persona de RH que lo registró.
2. Cada integrante asignado acepta la **declaración de no conflicto** (texto TXT-CI-NOCONFLICTO, 11.2) antes de ver el expediente. Si declara causa, queda excusado con la causa en la bitácora y RH asigna a otro el mismo día.
3. En la ruta del protocolo, la Unidad de Atención conserva la alerta V16 de la especificación del canal (integrante con relación con la persona afectada, que RH no conoce). El integrante señalado por V16 queda excusado sin que se registre el motivo en el expediente de RH.
4. Si la persona señalada tiene mando sobre todos los integrantes habilitados, el sistema lo detecta por el organigrama, bloquea la asignación y pide a la Empresa designar integrantes para el caso (COMP-CI 4.5): un alta temporal en `COMITE_INTEGRANTES` con carácter «Para el caso» ligada al expediente, con carta y firma del representante legal. (v1.4) La designación se imprime con TXT-CI-DESIGNACION-CASO, se guarda solo en ese expediente y termina al concluir el caso. Si la persona señalada es quien representa legalmente a la Empresa, firma el órgano de administración o los socios no involucrados; ella no ve ni recibe tarea alguna de esta designación (COMP-IN 9.4).
5. Si la persona señalada es integrante del Comité, su estado pasa a «Apartado por caso» mientras el expediente esté abierto (COMP-CI 4.4) y no puede ser asignada a ningún expediente.

### 2.4 Recusación, audiencia y decisión (ruta ordinaria)

0. **Quién escucha el caso** (v1.4; COMP-IN 9.1). La asignación se hace antes de entregar el FD-1. Al entregarlo, la persona señalada recibe los nombres de los integrantes asignados y el aviso de que puede pedir que alguno no participe. Si cambia uno, se le informa ese día.
1. **Recusación** (COMP-CI 4.3): RH la registra en 3.2 cuando la persona la presenta por la plataforma, por escrito o al inicio de la audiencia. Campos de `EXP_RECUSACION` (12.3).
   - Causa del 4.1 con hecho verificable: resultado «Aceptada» sin más trámite; sustitución obligatoria antes de continuar.
   - Otra: la resuelven los demás integrantes asignados, con razones. Se imprime en el FD-2 (encargo RH-3).
   - No cambia ninguna fecha del expediente.
2. **Audiencia** (RIT, art. 81.3): con al menos 2 integrantes asignados sin excusa. Videollamada solo con `EXP_AUDIENCIA_DISTANCIA` = Sí y la conformidad escrita cargada, o si la persona tiene teletrabajo activo.
3. **Sustitución entre audiencia y resolución** (COMP-CI 5.2): el sustituto marca «Revisé el acta de audiencia y el expediente» y la constancia queda en el expediente.
4. **Votación** (COMP-CI 5.3): cada integrante registra su voto en la pantalla 3.2 (resultado y medida). Reglas de 5.4.
5. **FD-3**: lo firman los integrantes de la mayoría. (v1.4) Si se aplicó la opción más favorable de 5.4, no hay mayoría y lo firman todos los que votaron. El voto en contra y sus razones quedan en el expediente y no se imprimen (COMP-CI 5.5).

### 2.5 Ruta del protocolo (`EXP_RUTA_PROTOCOLO` = Sí)

1. El expediente se abre con el acta de cierre (RIT 4.1). Desde la fecha de recepción del acta (`EXP_PROTOCOLO_ACTA_CIERRE_FECHA`), corre el plazo de 5.5.
2. Si el acta no tiene por acreditados los hechos, no se abre expediente ni se genera FD-3 (COMP-CI 7.4).
3. `FD3_HECHOS_ACREDITADOS` y `FD3_CONDUCTA_CATALOGO` se precargan del acta y **no se pueden editar** (K4; V-CI-10).
4. El Comité elige la medida dentro del rango de la conducta (RIT 4.4). Si difiere de `COMPLIANCE_ACTA_MEDIDA_PROPUESTA`, `FD3_RAZONES_MEDIDA` es obligatorio y se imprime en el punto 4 del FD-3 (V-CI-11; encargo RH-4).
5. Sin audiencia propia: no hay FD-1 ni FD-2 (RIT 4.1).

### 2.6 Revisión de falta leve (COMP-CI 8)

1. La persona pide la revisión por la plataforma (botón en su FD-4) o por escrito ante RH, que la registra con la fecha del escrito. Plazo de petición: el del RIT 4.3 (3 días naturales, regla b). Fuera de plazo, el sistema la rechaza con TXT-CI-REVISION-EXTEMPORANEA.
2. Al registrarse: aviso a RH ese día; el expediente pasa a «Revisión solicitada»; la medida no cuenta para reincidencia (5.6).
3. Asignación con 2.3 (sin quien impuso o registró la medida).
4. Si la persona pide ser escuchada (`EXP_REVISION_AUDIENCIA` = Sí), RH fija fecha dentro del plazo de 5.5.
5. Resolución en el formato de revisión (encargo RH-2; estructura de 11.2): Confirma · Sustituye por una menor · Revoca. El sistema no ofrece ninguna medida mayor ni igual a la del FD-4 en «Sustituye» (V-CI-12).
6. Notificación a la persona por la plataforma; negativa a firmar, como en el FD-4.

### 2.7 Aclaraciones al canal (COMP-CI 6.3; encargo PL-2)

- Solo en expedientes con `EXP_ORIGEN` = Canal de denuncias y `EXP_RUTA_PROTOCOLO` = No.
- El Comité redacta la pregunta en 3.2; llega a `DENUNCIAS_ENLACE`, que la reenvía a la Unidad de Atención sin editarla (el enlace no ve la respuesta antes que el Comité).
- La Unidad de Atención responde sin identidades y, si hay pruebas que pueden mostrarse, las agrega al paquete.
- El sistema calcula el límite de respuesta como la fecha de notificación del FD-3 menos 2 días; si se rebasa, alerta y el Comité resuelve con lo que tiene.

---

## 3. Pantallas

### 3.1 «Comité de Integridad» (configuración de la empresa; Administrador de la Empresa, RH en lectura, Consultoría y Administración AEXIS)

- Lista de integrantes: nombre, carácter (titular, suplente, para el caso), estado (4.1), sexo, carta (fecha y versión), capacitación (fecha y vencimiento), designación (fecha y folio).
- Semáforo de la integración: mínimo cumplido, ambos sexos, capacitación vigente.
- Botones: «Agregar integrante», «Dar de baja», «Generar Anexo 1 y enviar a firma», «Publicar», «Registrar revisión anual».
- Avance de lectura de COMP-CI y del Anexo 1 vigente (CMP-CI-02).
- Nunca muestra expedientes ni casos.

### 3.2 Panel «Comité» dentro del expediente disciplinario (Axia RH)

- Visible para RH y para los integrantes asignados (función calculada, PL-1).
- Secciones: integrantes asignados y su declaración; excusas; recusaciones; votos; aclaraciones al canal (2.7); en la revisión, petición y resolución.
- Plazos visibles: LN, fecha de notificación del FD-3 (RIT) y, según la ruta, los de 5.5.

### 3.3 Bandeja del integrante

- Expedientes asignados con su siguiente paso y su fecha límite.
- Pendiente «Firmar carta» o «Capacitación por vencer» cuando aplique.
- Nada de expedientes no asignados ni de folios del canal.

---

## 4. Estados

### 4.1 Integrante

| Estado | Entra cuando | Puede ser asignado |
|---|---|---|
| Propuesto | Se captura | No |
| Habilitado | Carta vigente y designación firmada (Anexo 1 que lo incluye) | Sí |
| Apartado por caso | Es persona señalada en un expediente o folio abierto | No |
| Cesado | Fecha de fin (2.2) | No; conserva su historial |

Capacitación vencida no cambia el estado: genera alerta (V-CI-4).

### 4.2 Documentos

| Documento | Estados |
|---|---|
| COMP-CI | Borrador → Publicado → Sustituido |
| Anexo 1 | Borrador → En firma → Firmado y publicado → Sustituido |

Solo una versión de cada uno está publicada a la vez.

### 4.3 Revisión de falta leve (estado del expediente)

Solicitada → Asignada → Resuelta (Confirma · Sustituye · Revoca) → Notificada. Rechazada por extemporánea es un estado final.

---

## 5. Reglas de cálculo

### 5.1 Habilitación

Habilitado = sin `fecha_fin`, con carta COMP-CC de la versión vigente del texto con carácter «Integrante del Comité», y con un Anexo 1 firmado que lo incluye.

### 5.2 Mínimos

| `PLANTILLA_NUM` | Titulares habilitados | Suplentes habilitados |
|---|---|---|
| < 15 | 2 | 1 |
| ≥ 15 | 3 | 2 |

`PLANTILLA_NUM` a la fecha del cálculo (diccionario). Los integrantes «Para el caso» no cuentan.

### 5.3 Capacitación vigente

Vigente si la fecha de la última constancia es posterior a hoy − 2 años. Alerta 30 días antes del vencimiento.

### 5.4 Decisión y desempate (COMP-CI 5.3)

- 2 votos: si coinciden, hay decisión; si no, **empate**.
- 3 o más: mayoría simple; sin mayoría, **empate**.
- Con empate, el sistema pide a RH asignar ese mismo día un integrante habilitado adicional (aplicando 2.3) y fija como **límite del desempate** la menor de: fecha de notificación del FD-3 según el RIT (FD-2 + 5) y LN.
- Si al límite del desempate no hay decisión, el sistema aplica la **opción más favorable**: entre los votos emitidos, el de menor gravedad en este orden: Sin responsabilidad < Amonestación escrita < Suspensión (menos días primero) < Propuesta de rescisión. El FD-3 imprime la medida resultante y la constancia de la regla queda en el expediente. (v1.4) Lo firman todos los que votaron (COMP-CI 4).
- (v1.4) El voto por «Propuesta de rescisión» incluye la medida que se aplica si la Empresa no rescinde (COMP-IN 10.6). Dos votos por la rescisión con medidas distintas coinciden en la propuesta; en la medida se aplica la menor.
- (v1.4) Las reglas de esta sección rigen también la ruta del protocolo y la revisión de faltas leves (COMP-IN 11.4 y 12.4).

### 5.5 Plazos propios del Comité

| Caso | Fecha límite |
|---|---|
| Ruta del protocolo | La menor entre `EXP_PROTOCOLO_ACTA_CIERRE_FECHA` + 3 y LN |
| Revisión de falta leve | Fecha de la petición + 5 |
| Completar la integración bajo el mínimo | Fecha en que bajó del mínimo + 10 |

### 5.6 Antecedentes con revisión

- Revisión solicitada y no resuelta: la medida del FD-4 **no cuenta** para `FD3_REINCIDENCIA`.
- Revocada: no cuenta nunca; el expediente imprime «Revocada en revisión el {{fecha}}».
- Sustituida: cuenta la medida sustituta, con la fecha original del FD-4.

### 5.7 Ejemplos de control (para las pruebas)

- Ruta ordinaria: FD-2 el lunes 11/01/2027; LN 06/02/2027 → FD-3 a más tardar el sábado 16/01/2027 (no se recorre).
- Protocolo: acta recibida el jueves 21/01/2027; LN 06/02/2027 → FD-3 a más tardar el domingo 24/01/2027.
- Protocolo con poco margen: acta recibida el sábado 30/01/2027; LN 01/02/2027 → límite 01/02/2027 (manda LN).
- Revisión: FD-4 el viernes 08/01/2027; petición el domingo 10/01/2027 → resolución a más tardar el viernes 15/01/2027.

---

## 6. Validaciones

### 6.1 Integración

| # | Regla | Efecto |
|---|---|---|
| V-CI-1 | Persona Trabajadora integrante con puesto que no es de confianza | Bloqueo |
| V-CI-2 | Habilitados por debajo del mínimo (5.2) | Alerta; crítica a los 10 días naturales |
| V-CI-3 | Sin carta COMP-CC vigente | No se habilita (bloqueo para asignar) |
| V-CI-4 | Sin capacitación vigente | Alerta al integrante, a RH y al Administrador; no bloquea |
| V-CI-4 bis (v1.4) | Asignar a quien nunca ha recibido la capacitación (COMP-CI 3.2 d) | La lista muestra primero a quienes la tienen. Elegir a alguien sin ella pide el motivo, que queda en el expediente. No bloquea, para no perder la fecha límite |
| V-CI-5 | Todos los habilitados del mismo sexo | Alerta (buena práctica, COMP-CI 3.3) |
| V-CI-6 | Persona en `COMPLIANCE_PERSONAS_CONSEJERAS`, `COMPLIANCE_PADRON_SUBCOMITE`, usuario de la Unidad de Atención, persona investigadora designada en un folio abierto o, (v1.4) persona con fila activa en `COMPLIANCE_IN_INVESTIGADORES` | Bloqueo (COMP-CI 3.4) |
| V-CI-6 bis | Integrante con medida firme grave o muy grave dentro de `MESES_CANCELACION_ANTECEDENTES` | Bloqueo al capturar; cese automático si ocurre después |

### 6.2 Expediente

| # | Regla | Efecto |
|---|---|---|
| V-CI-7 | Exclusiones automáticas de 2.3 | El integrante no aparece en la lista |
| V-CI-8 | Integrante sin declaración de no conflicto | No ve el expediente ni puede votar o firmar |
| V-CI-9 | Recusación «Aceptada» sin sustitución | Bloqueo para celebrar la audiencia o votar |
| V-CI-10 | Ruta del protocolo: edición de hechos o conducta del FD-3 | Bloqueo |
| V-CI-11 | Ruta del protocolo: medida distinta de la propuesta sin `FD3_RAZONES_MEDIDA` | Bloqueo para generar el FD-3 |
| V-CI-12 | Revisión: medida sustituta igual o mayor que la del FD-4 | No se ofrece |
| V-CI-13 | Revisión extemporánea (RIT 4.3, regla b) | Rechazo con TXT-CI-REVISION-EXTEMPORANEA |
| V-CI-14 | Audiencia por videollamada sin conformidad cargada ni teletrabajo activo | Bloqueo |
| V-CI-15 | FD-3 firmado por quien no votó con la mayoría, (v1.4) salvo que se haya aplicado la opción más favorable de 5.4: entonces firman todos los que votaron | Bloqueo |
| V-CI-16 (v1.4) | Integrante «Para el caso» en un Anexo 1, en su publicación o en un aviso al personal | No se incluye |

---

## 7. Plazos y avisos

Los avisos nunca llevan el contenido del expediente (notificaciones 5.1).

| Evento | A quién | Cuándo |
|---|---|---|
| Asignación a un expediente | Integrante asignado | Al asignarse |
| Empate | RH y Administrador de la Empresa | Al registrarse el segundo voto discordante |
| Límite del desempate, ruta del protocolo o revisión | Integrantes asignados y RH | 2 días y 1 día antes, y el día |
| Revisión solicitada | RH | Al registrarse |
| Integración bajo el mínimo | Administrador de la Empresa y Consultoría AEXIS | Al ocurrir y a los 10 días |
| Capacitación por vencer | Integrante y RH | 30 días antes |
| Cese automático | Administrador de la Empresa | Al ocurrir |
| `PLANTILLA_NUM` cruza 15 | Consultoría AEXIS y Administrador de la Empresa | Al ocurrir |
| Revisión anual | Consultoría AEXIS y Administrador de la Empresa | 30 días antes de cumplirse 12 meses desde `COMPLIANCE_CI_REVISION_FECHA` |

---

## 8. Tablero de cumplimiento y plan anual

**Categoría:** «Comité de Integridad» (gráfica de cumplimiento, reglas de pantallas 4.3).

| ID | Obligación | Fuente | Cumple con | Regularizable (plan anual) | Referencia del plan |
|---|---|---|---|---|---|
| CMP-CI-01 | Comité integrado | RIT, art. 79 [OBL]; COMP-CI 3.1 | Mínimo de 5.2 habilitado y Anexo 1 firmado | Sí | 1 mes |
| CMP-CI-02 | Lineamientos y Anexo 1 dados a conocer | RIT, art. 79 [OBL] | 100 % de registros de lectura de la versión vigente; ámbar desde 90 % | Sí | 1 mes |
| CMP-CI-03 | Integrantes capacitados | NOM-035, 8.2 g) 2 [OBL, parte del protocolo]; COMP-CI 11 | Todos los habilitados con capacitación vigente | No (la programa Axia CYA) | — |
| CMP-CI-04 | Revisión anual | COMP-CI 12 | `COMPLIANCE_CI_REVISION_FECHA` en los últimos 12 meses | Sí | 1 mes |

- **Los expedientes no entran** al tablero ni al plan anual.
- Si `LINEA_ESTADO` de Axia Compliance ≠ Activa, la categoría no existe.

---

## 9. Integraciones

### 9.1 Axia RH (encargos RH-1 a RH-5 del 15/12/2026)

| Recibe de Compliance | Uso |
|---|---|
| Lista de integrantes habilitados (5.1) | Selección de `COMITE_ASISTENTES` en FD-2, FD-3 y revisión |
| Exclusiones (2.3) y declaración de no conflicto | Validación de `COMITE_ASISTENTES` |
| Reglas de 5.4 a 5.6 | Votación, desempate, plazos y antecedentes |

| Entrega a Compliance | Uso |
|---|---|
| Medidas firmes de integrantes (por `PERSONA_ID`) | Cese automático (2.2) |
| Baja de integrantes | Cese automático |
| Organigrama (`PERSONA_JEFATURA`, puestos de confianza) | V-CI-1 y exclusiones |

### 9.2 Axia Compliance, canal y protocolo

- Recibe del canal: personas consejeras, padrón, persona investigadora designada (V-CI-6); alerta V16; acta de cierre y su fecha (2.5); persona señalada que es integrante en un folio abierto (estado «Apartado por caso», sin dato del folio).
- Entrega al canal: `COMITE_INTEGRANTES` para la exclusión del subcomité (usuarios 7.2 (12)), sin cambio.

### 9.3 Axia CYA (encargo CYA-1)

- Curso «Comité de Integridad y Disciplina»: antes de actuar y cada 2 años; preguntas de comprobación del corte, VII.4, con los cambios de las preguntas 1, 2, 4, 8 y 10 (v1.4.1; `cortes/Corte - Encargo de Axia CYA del 23-12-2026 (preguntas y eventos).md`, CB5 y CB6).
- Entrega por persona la fecha de la última constancia.
- **Nota de Cerebro (19/12/2026, encargo de Axia CYA del 19/12/2026; corte `axia-compliance/cortes/Corte - Encargo de Axia CYA sobre el catálogo de capacitaciones.md`):**
  - **Versión nueva del curso (CA1).** En cada versión de COMP-CI el sistema guarda COMPLIANCE_CI_APARTADOS_CAMBIADOS. El curso se repite en versión nueva solo si cambian los apartados 2 o 4 a 6 de COMP-CI; (v1.4) los apartados 6 o 9 a 12 de COMP-IN (COMPLIANCE_IN_APARTADOS_CAMBIADOS), que sustituyeron a los 4 a 8 de COMP-CI; o los numerales 7.5, 7.6 o 7.7 de COMP-PR (COMPLIANCE_PR_APARTADOS_CAMBIADOS).
  - **Eventos hacia Axia CYA (CA2).** «Designación en una función de Compliance» (COMPLIANCE_EVENTO_FUNCION_INICIO; nombres registrados por Axia Plataforma el 19/12/2026) y «Fin de una función de Compliance» (COMPLIANCE_EVENTO_FUNCION_FIN) (persona, fecha y función «integrante del Comité») al agregar o quitar a una persona de `COMITE_INTEGRANTES`. (v1.4) Con carácter «Para el caso», el evento no lleva el expediente ni ese carácter.
  - Lectura de constancias (CA6): Axia CYA entrega por persona y POLCAP_ID POLCAP_ULTIMA_CONSTANCIA, POLCAP_VIGENCIA_ESTADO y la versión del curso (POLCAP v1.0, 1.6). Donde esta especificación usa «la fecha de la última constancia» para habilitar, advertir o calcular un indicador, se lee POLCAP_VIGENCIA_ESTADO: Vigente o Por vencer = con capacitación; Vencida o sin registro = sin capacitación. Sin Axia CYA, vale la fecha que capture la Empresa con evidencia cargada.

### 9.4 Axia Plataforma (encargos PL-1 a PL-4)

- Función calculada «Integrante del Comité de Integridad y Disciplina» desde `COMITE_INTEGRANTES` (estado Habilitado).
- Aclaraciones al canal (2.7).
- Folio COMP-CI, registro de lectura, firma del Anexo 1.
- Diccionario (sección 12).

---

## 10. Privacidad y accesos

- El integrante ve **solo** los expedientes a los que está asignado y después de su declaración; el acceso termina al notificarse el FD-3 o la resolución de la revisión, y queda la consulta en solo lectura de lo que firmó.
- Nunca ve el expediente de la denuncia, la identidad de quien denunció ni el folio del canal más allá de `EXP_FOLIO_CANAL` (RIT 4.1).
- En expedientes con datos sensibles (exámenes médicos, pruebas de alcohol y drogas), ve solo el dictamen de aptitud y el resultado confirmado, aunque esté en `DATOS_SENSIBLES_ACCESO` por otro perfil.
- Sin descarga: consulta en pantalla; se descargan solo los documentos que firmó.
- Cada consulta va a la bitácora. El Administrador de la Empresa ve la bitácora de accesos del Comité a expedientes disciplinarios (no son expedientes de denuncia).
- Integrante externo: usuario con solo la función calculada.

---

## 11. Documentos

### 11.1 Catálogo

| Código | Documento | Modelo | Genera | Firma o acuse | Folio | Conservación |
|---|---|---|---|---|---|---|
| COMP-CI | Lineamientos del Comité | `modelos/Lineamientos del Comité de Integridad y Disciplina (COMP-CI).md` | Sistema, por empresa y versión | Registro de lectura de cada Persona Trabajadora | No; versión | Mientras esté vigente y `ANIOS_CONSERVACION_DISCIPLINARIOS` años más |
| COMP-CI, Anexo 1 | Integración del Comité | Mismo modelo | Sistema, en cada cambio de integración | Firma del representante legal; registro de lectura | COMP-CI | Igual |
| COMP-CI, Anexo 2 (v1.4) | Documentos de referencia | Mismo modelo; `modelos/Carátula de las políticas.md`, sección 4 | Sistema, con COMP-CI | Ninguna; su cambio no pide lectura nueva | COMP-CI | Igual |
| (v1.4) | Designación para un solo caso | TXT-CI-DESIGNACION-CASO | Sistema, por expediente | Firma de quien designa; no se publica | `EXP_FOLIO` | La del expediente disciplinario |
| COMP-CC | Carta compromiso, carácter «Integrante del Comité» | `modelos/Carta compromiso (COMP-CC).md` | Sistema, por persona y versión del texto | Como en el canal | COMP-CC | Mientras sea integrante y `ANIOS_CONSERVACION_DISCIPLINARIOS` años más |
| (Axia RH) | Resolución de la revisión de falta leve | Estructura de 11.2 (encargo RH-2) | RH, por expediente | Integrantes que resolvieron; notificación a la persona | `EXP_FOLIO` | La del expediente disciplinario |

### 11.2 Textos del sistema (plantillas cerradas; aprobados por el usuario el 15/12/2026)

| Clave | Texto |
|---|---|
| TXT-CI-NOCONFLICTO | «Declaro que no me encuentro en ninguna de las causas de excusa del numeral 6.3 del procedimiento de investigación y resolución de faltas respecto de este expediente, y que me excusaré si advierto alguna. Guardaré reserva sobre lo que conozca.» Opciones: «Acepto» · «Tengo causa de excusa» (pide la causa, que va solo a la bitácora) |
| TXT-CI-REVISION-EXTEMPORANEA | «Tu solicitud de revisión llegó después del plazo de 3 días naturales que señala el Reglamento Interior de Trabajo, contado desde el {{FD4_FECHA}}. La medida queda firme. Esto no limita tu derecho a acudir ante la autoridad laboral.» |
| TXT-CI-REVISION-RECIBIDA | «Recibimos tu solicitud de revisión de la medida del {{FD4_FECHA}}. El Comité resolverá a más tardar el {{fecha límite}}. Mientras tanto, la medida no se toma en cuenta como antecedente.» |
| TXT-CI-DESIGNACION-CASO (v1.4) | «{{PATRON_RAZON_SOCIAL}} designa a las personas siguientes como integrantes del Comité de Integridad y Disciplina, solo para el expediente {{EXP_FOLIO}}, porque quienes lo integran dependen de la persona señalada. Ninguna de las personas designadas depende de ella. Su encargo termina cuando concluya el caso. Esta designación queda en el expediente y no se publica.» Tabla: nombre; puesto o carácter externo. Fecha y firma de quien designa |
| Estructura de la resolución de revisión | Folio; fecha de la petición; fecha de la resolución; medida revisada; lo que la persona expuso; sentido (confirma · sustituye por… · revoca); razones; «Esta resolución no puede agravar la medida y no limita tu derecho a acudir ante la autoridad laboral»; firmas de quienes resolvieron; notificación |

---

## 12. Variables

### 12.1 Reutilizadas (sin cambios)

PATRON_RAZON_SOCIAL, PLANTILLA_NUM, LINEA_ESTADO, CANAL_DENUNCIAS_PLATAFORMA, MESES_CANCELACION_ANTECEDENTES, ANIOS_CONSERVACION_DISCIPLINARIOS, REP_NOMBRE, REP_CARACTER, TRAB_SEXO, PERSONA_JEFATURA, DENUNCIAS_ENLACE, COMPLIANCE_PERSONAS_CONSEJERAS, COMPLIANCE_PADRON_SUBCOMITE, COMPLIANCE_ACTA_MEDIDA_PROPUESTA, COMPLIANCE_CC_*, EXP_* y FD* del RIT (EXP_ORIGEN, EXP_RUTA_PROTOCOLO, EXP_REPORTA, EXP_FOLIO_CANAL, EXP_PROTOCOLO_ACTA_CIERRE_FECHA, EXP_FECHA_LIMITE_NOTIFICACION, FD3_HECHOS_ACREDITADOS, FD3_CONDUCTA_CATALOGO, FD3_REINCIDENCIA, FD4_FECHA, COMITE_ASISTENTES).

### 12.2 Precisada

| Variable | Cambio |
|---|---|
| COMITE_INTEGRANTES | De «catálogo interno» a lista con: persona (`PERSONA_ID`) o externo (nombre, correo); carácter (Titular · Suplente · Para el caso, con expediente ligado); sexo; fecha y folio de designación; carta (fecha y versión); capacitación (fecha); fecha de fin y causa; estado (4.1). Encargos RH-1 y PL-4 |

### 12.3 Nuevas (nombres propuestos)

| Variable | Nivel | Tipo | Validación | Quién la registra |
|---|---|---|---|---|
| COMITE_INTEGRACION_FECHA | Configuración propia (empresa), derivada | Fecha | Fecha del último Anexo 1 firmado | Axia Plataforma (PL-4) |
| COMPLIANCE_CI_VERSION | Configuración propia (empresa) | Texto | Versión publicada de COMP-CI | Axia Plataforma |
| COMPLIANCE_CI_REVISION_FECHA | Configuración propia (empresa) | Fecha | ≤ hoy | Axia Plataforma |
| EXP_COMITE_DECLARACIONES | Evento (expediente) | Lista: integrante, fecha y hora, resultado (Sin causa · Con causa) | Una por integrante asignado. (v1.4) Agrega el motivo de V-CI-4 bis | Axia RH (RH-5; RH-39) |
| EXP_RECUSACION | Evento (expediente) | Lista: integrante, causa, hecho, resultado (Aceptada · Rechazada), razones, sustituto | Sustituto obligatorio si Aceptada | Axia RH (RH-3) |
| EXP_COMITE_VOTOS | Evento (expediente) | Lista: integrante, resultado, medida, razones del voto en contra | No se imprime | Axia RH (RH-3) |
| EXP_AUDIENCIA_DISTANCIA | Evento (expediente) | Sí/No con documento de conformidad | V-CI-14 | Axia RH (RH-3) |
| FD3_RAZONES_MEDIDA | Evento (expediente) | Texto | Obligatorio en la ruta del protocolo si la medida difiere de la propuesta | Axia RH (RH-4) |
| EXP_REVISION_* (fecha de petición, audiencia sí/no, sentido, medida sustituta, razones, fecha de resolución, fecha de notificación) | Evento (expediente) | Varios | 5.5, 5.6, V-CI-12 y V-CI-13 | Axia RH (RH-2); nombre definitivo a su cargo |

---

## 13. Pendientes

1. **Clientes con Axia RH y sin Axia Compliance (o sin canal de la plataforma).** Decisión del usuario del 15/12/2026: **no hay variante** de COMP-CI para ellos. Se queda como dice 1.1: `COMITE_INTEGRANTES` se captura en Axia RH sin documento generado, y el documento propio al que remite el art. 79 del RIT queda a cargo de la Empresa.
2. **Quién captura `COMITE_INTEGRANTES`** cuando están Axia RH y Axia Compliance: propuesta del corte, Compliance (RH-1, pendiente de respuesta).
3. **Textos de 11.2:** aprobados el 15/12/2026.
4. **Nombres de las variables de Axia RH** (12.3): los define Axia RH al atender RH-2 a RH-5.

---

## 14. Encargos que derivan de esta especificación (los escribe el Cerebro)

Ya escritos el 15/12/2026 (RH-1 a RH-5, PL-1 a PL-4, CYA-1). Nuevos:

| # | Para | Encargo |
|---|---|---|
| 1 | Axia Plataforma | Registrar COMPLIANCE_CI_VERSION, COMPLIANCE_CI_REVISION_FECHA y el carácter «Para el caso» de `COMITE_INTEGRANTES` (12.2 y 12.3) |
| 2 | Axia Plataforma | Gráfica de cumplimiento y plan anual: categoría «Comité de Integridad» con CMP-CI-01 a CMP-CI-04 (sección 8) |
| 3 | Axia Plataforma | Avisos de la sección 7 |
| 4 | Axia RH | Votación, desempate y opción más favorable (5.4); exclusión por mando sobre todos los integrantes (2.3, paso 4); antecedentes con revisión (5.6); `EXP_AUDIENCIA_DISTANCIA` (V-CI-14); entrega de medidas firmes y bajas de integrantes (9.1) |

---

## 15. Choques con lo ya especificado

1. **FD-3 con dos renglones de firma** (RIT 6.4). Con tres integrantes y voto en contra, firman los dos de la mayoría: cabe. Con cinco o más asignados no cabe; esta especificación no lo prevé (máximo práctico de asignados: 3). Se pide a Axia RH confirmar (RH-3 (c)).
2. **Validación de `COMITE_ASISTENTES`** (RIT 8.3: «ninguno con relación con los hechos»). Hoy no tiene dato del que salir; manda 2.3 de esta especificación.
3. **Alerta V16 del canal** (integrante con relación con la persona afectada). RH no conoce a la persona afectada en la ruta del protocolo, así que la exclusión no puede ser automática en el expediente; se conserva V16 y la excusa sin motivo (2.3, paso 3).
4. **Reincidencia** (RIT 4.4: cuenta todo expediente concluido con medida). Manda 5.6 para las medidas en revisión o revocadas (RH-2).

---

## 16. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Empresa con 40 personas captura 2 titulares y 1 suplente | V-CI-2: alerta «faltan 1 titular y 1 suplente»; CMP-CI-01 en rojo |
| 2 | Empresa con 12 personas: 2 titulares y 1 suplente con carta y Anexo 1 firmado | CMP-CI-01 en verde |
| 3 | Se captura como integrante a una persona consejera | Bloqueo V-CI-6 |
| 4 | Integrante sin carta asignado a un expediente | No aparece en la lista (V-CI-3) |
| 5 | Integrante con capacitación de hace 25 meses | Habilitado con alerta V-CI-4; CMP-CI-03 en rojo |
| 6 | Expediente donde la jefatura de la persona señalada es integrante | No aparece en la lista de asignación |
| 7 | La persona señalada es directora y todos los integrantes dependen de ella | Bloqueo de asignación; pide integrantes «Para el caso» firmados por el representante legal |
| 8 | Integrante señalado en un folio del protocolo | Estado «Apartado por caso»; no se le puede asignar; RH no ve el folio |
| 9 | Recusación con causa del 4.1 y hecho verificable | «Aceptada»; no se puede celebrar la audiencia sin sustituto (V-CI-9) |
| 10 | Recusación sin causa | La resuelven los demás integrantes; se imprime en FD-2 |
| 11 | Dos integrantes votan distinto el 12/01/2027 (FD-2 del 11/01/2027, LN 06/02/2027) | Aviso de empate; límite del desempate 16/01/2027 |
| 12 | Nadie desempata al 16/01/2027; votos: amonestación escrita y suspensión de 3 días | FD-3 con amonestación escrita; constancia de la regla en el expediente |
| 13 | Ruta del protocolo: acta recibida el 21/01/2027 | Límite del FD-3: 24/01/2027 |
| 14 | Ruta del protocolo: acta recibida el 30/01/2027 con LN 01/02/2027 | Límite: 01/02/2027 |
| 15 | Ruta del protocolo: RH intenta cambiar la conducta del FD-3 | Bloqueo V-CI-10 |
| 16 | Ruta del protocolo: medida menor que la propuesta, sin razones | Bloqueo V-CI-11 |
| 17 | Acta de cierre con hechos no acreditados | No se abre expediente ni FD-3 |
| 18 | Revisión de amonestación escrita pedida el 10/01/2027 (FD-4 del 08/01/2027) | Asignación sin la jefatura que firmó el FD-4; resolución a más tardar el 15/01/2027; «Sustituye» solo ofrece amonestación verbal |
| 19 | Revisión pedida el 12/01/2027 (FD-4 del 08/01/2027) | Rechazo con TXT-CI-REVISION-EXTEMPORANEA |
| 20 | Nuevo expediente grave mientras una amonestación está en revisión | `FD3_REINCIDENCIA` no la cuenta |
| 21 | Amonestación revocada | No cuenta nunca; el expediente imprime «Revocada en revisión» |
| 22 | Audiencia por videollamada sin conformidad y sin teletrabajo | Bloqueo V-CI-14 |
| 23 | Integrante con declaración pendiente intenta abrir el expediente | No lo ve (V-CI-8) |
| 24 | Integrante intenta ver el expediente de la denuncia | No existe ese acceso; solo el paquete de hechos |
| 25 | Integrante causa baja | Cese automático; Anexo 1 nuevo en borrador; aviso al Administrador |
| 26 | `PLANTILLA_NUM` pasa de 14 a 15 | Aviso para generar versión nueva de COMP-CI; mínimo de 5.2 cambia a 3 y 2 |
| 27 | Anexo 1 publicado | Imprime nombre, puesto o carácter, titular o suplente y fecha de designación; no imprime sexo, correo ni capacitación |
| 28 | Aclaración al canal en un expediente de origen canal, ruta ordinaria | Llega a la Unidad de Atención por el enlace; respuesta sin identidades |
| 29 (v1.4) | Empate de 11 y 12 sin tercer integrante | FD-3 con la opción más favorable, firmado por los dos que votaron |
| 30 (v1.4) | Designación «Para el caso» del 7 | TXT-CI-DESIGNACION-CASO en el expediente; el Anexo 1 no cambia y nadie más recibe aviso |
| 31 (v1.4) | Se captura como integrante a quien está en `COMPLIANCE_IN_INVESTIGADORES` | Bloqueo V-CI-6 |
| 32 (v1.4) | RH asigna a un integrante nunca capacitado, con otro capacitado disponible | Pide el motivo y continúa |
| 33 (v1.4) | Se entrega el FD-1 | La persona recibe los nombres de quienes la escucharán |
| 34 (v1.4) | Dos votos por la rescisión; medidas si no se rescinde: suspensión de 6 y de 8 días | Propuesta de rescisión, con suspensión de 6 días |
| 35 (v1.4) | Versión de COMP-CI con cambio solo en el Anexo 2 | Sin lectura nueva ni curso nuevo |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMITE_INTEGRANTES (precisada) | Configuración propia de Axia Compliance (empresa) | Lista (12.2) | 5.1, 5.2 y 6.1 | Anexo 1 de COMP-CI; selección de COMITE_ASISTENTES |
| COMITE_INTEGRACION_FECHA | Configuración propia, derivada | Fecha | Último Anexo 1 firmado | Anexo 1 |
| COMPLIANCE_CI_VERSION | Configuración propia (empresa) | Texto | Versión publicada | Registro de lectura |
| COMPLIANCE_CI_REVISION_FECHA | Configuración propia (empresa) | Fecha | ≤ hoy | CMP-CI-04 |
| EXP_COMITE_DECLARACIONES | Evento (expediente) | Lista | V-CI-8 | Ninguno impreso |
| EXP_RECUSACION | Evento (expediente) | Lista | V-CI-9 | Bloque de FD-2 |
| EXP_COMITE_VOTOS | Evento (expediente) | Lista | 5.4 | Ninguno impreso |
| EXP_AUDIENCIA_DISTANCIA | Evento (expediente) | Sí/No | V-CI-14 | Ninguno impreso |
| FD3_RAZONES_MEDIDA | Evento (expediente) | Texto | V-CI-11 | FD-3, punto 4 |
| EXP_REVISION_* | Evento (expediente) | Varios | 5.5, 5.6, V-CI-12, V-CI-13 | Resolución de la revisión |

(v1.4) Sin variables nuevas de esta línea. `EXP_COMITE_DECLARACIONES` agrega el motivo de V-CI-4 bis; el carácter «Para el caso» de `COMITE_INTEGRANTES` activa TXT-CI-DESIGNACION-CASO y excluye del Anexo 1. Encargos RH-39, PL-40 y CYA-24.
