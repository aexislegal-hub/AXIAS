# AXIA COMPLIANCE — POLÍTICA DE PREVENCIÓN DE LA FATIGA

**Especificación para programación v1.3** · 26/12/2026 (v1.2, 23/12/2026; v1.1 y v1.0, 22/12/2026) · Hilo 10 de Axia Compliance (prevención de la fatiga)

**Estado.** El usuario aprobó en revisión final el modelo maestro el 22/12/2026: `modelos/Política de prevención de la fatiga (COMP-PF).md` v1.0 (corte 3, PR 128). Esta especificación sale de ese modelo. El usuario la aprobó ese mismo día, con EF1 y EF2 (sección 14), la tabla de la sección 11 y los textos de 12.2. La redactó el hilo 10 y la integró en `especificaciones/` con autorización del Cerebro (PR 141).

**Cambios de la v1.3 (26/12/2026, Nota de Cerebro; revisión final del usuario, aprobada el 26/12/2026; PR 206).** Van marcados «(v1.3)». COMP-PF v1.1: negativa a firmar y qué cambios piden firma nueva (2.1, 5.5, 8, 16.2); máximos legales en la orden (2.2); excepción bloqueada tras un aviso (V13); urgencia médica, retiro con pago, relevo y hospedaje de quien conduce (2.5); descanso en ruta (2.8); entrega de registros (10); documentos de referencia (12.1); textos TXT-PF-ORDEN-FATIGA, TXT-PF-SINACUSE y TXT-PF-URGENCIA; casos 39 a 50; tabla de marcas (11). F1 a F4, EF1 y EF2 no cambian. Encargos RH-48, PL-53 y CYA-34. Análisis: `cortes/Corte - Revisión final de la política de prevención de la fatiga.md`.

**Cambios de la v1.2 (23/12/2026, Nota de Cerebro; encargo de Axia NOMs del mismo día).** Van marcados «(v1.2)». COMPLIANCE_PF_DIAGNOSTICO se calcula con las pausas que registra cada centro en la NOM-030 y se puede corregir (8, 9.3 y 13.3); datos que se exponen a la NOM-030 y a la NOM-035 (9.3); casos 35 a 38. Ningún texto cambia.

**Relación con lo ya hecho por otras líneas (22/12/2026).** Axia Plataforma registró las variables del corte (diccionario v1.32, 13.12). Axia RH atendió RH-20: módulo 9 v1.6 (3.1, punto 14, y 3.4) y RIT v2.2 (4.2 y 5). Lo que esta especificación agrega o precisa va en RH-31, PL-29 y CYA-17. **(v1.1, Nota de Cerebro del mismo día)** Axia RH atendió RH-31 en el módulo 9 v1.7 (3.1, punto 14, 3.4 y 4.2), el RIT v2.4 (4.2) y permisos v2.2 (10.2). Aceptó el tope diario: no se guarda una orden de horas extra que rebase el máximo de `TE_LIMITES`, salvo siniestro. Cambian 1.3 y 16.6; ninguna regla ni texto de esta política.

**Qué cubre y qué no.**
- **Cubre** lo propio de Axia Compliance:
  - la configuración, generación, firma, publicación y revisión de COMP-PF;
  - qué puede cambiar cada cliente, numeral por numeral (sección 11);
  - los registros de aviso de fatiga y de excepción al descanso, y las revisiones de Recursos Humanos;
  - las reglas del descanso entre jornadas y de la entrada recorrida;
  - el tablero de la categoría «Prevención de la fatiga».
- **No cubre:**
  - la jornada esperada, las marcas, las horas extra y la prenómina: **módulo 9 de Axia RH**. Esta especificación le dice qué reglas aplicar (RH-20 y RH-31, sección 15);
  - el expediente disciplinario: Axia RH;
  - licencias, revisión del vehículo y bitácora de la NOM-087: COMP-VH;
  - pruebas de alcohol y drogas y aptitud médica: COMP-EM;
  - pausas por tareas repetitivas, cargas y posturas: futura política de ergonomía.
- **Lo que el sistema no controla.** No mide las pausas del apartado 4 ni detecta la fatiga. No hay cámaras, sensores ni cuestionarios. Las pausas las organiza la jefatura; su evidencia es la política firmada, la capacitación y, en el autotransporte, la bitácora de COMP-VH. Ninguna pantalla debe decir que la plataforma vigila las pausas.
- **Precedencia.**
  - Accesos, perfiles, firma, bitácora y conservación: Axia Plataforma.
  - Cómputo de la jornada y prenómina: módulo 9.
  - Cambios al texto: `Cambios del cliente a las políticas - Regla común.md`. Carátula: `modelos/Carátula de las políticas.md`.
  - Procedimiento, estados, validaciones y textos de esta política: esta.
  - Si chocan, el programador no elige: reporta a AEXIS. Los choques conocidos están en la sección 16.

**Fuente normativa** (verificada en el corte el 22/12/2026).
- LFT: arts. 59, 61, 63 a 69, 132, frs. XVI y XVII, 475 Bis, 490, frs. II a IV, y 519. (v1.3) También 42, 166, 170, fr. IV, 474 y 509; leídos el 26/12/2026 en la Cámara de Diputados (última reforma DOF 14/05/2026).
- (v1.3) LFPDPPP, art. 36, fr. VI (última reforma DOF 14/11/2025).
- Reglamento Federal de Seguridad y Salud en el Trabajo: arts. 23, frs. V, VIII y IX, y 43.
- NOM-035-STPS-2018, 7.2 d) y 8.2. NOM-087-SCT-2-2017, solo con COMPLIANCE_PF_AUTOTRANSPORTE = Sí.
- RIT de Axia RH: arts. 4, 11, 16 a 19 y 30; conductas 21, 25, 26, 31, 46 y 47.
- El descanso de 11 horas y las pausas de 4 horas son **decisión de la Empresa**, no obligación legal (F1 y F2). Las pantallas no los presentan como exigencia de la ley.

---

## 0. Convenciones

- **Variables.** Las del corte (VIII) ya están en el diccionario v1.32, 13.12; las nuevas y los cambios están en 13.2 y 13.3. Mientras no se registren, se programan con el nombre propuesto. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas y las notas entre corchetes nunca se imprimen.
- **Días.** «Días hábiles» son los de la Empresa (notificaciones v1.2, 7.2). «Días naturales» no descuentan nada.
- **Semana.** La semana de cómputo del módulo 9.
- **Fin de una jornada.** Para prever: hora de salida esperada del día más las horas de `TE_ORDEN`. Para revisar lo ocurrido: la marca de salida con la que el módulo 9 termina el cómputo.
- **Inicio de la siguiente.** La hora de entrada esperada de la siguiente jornada (módulo 9, 3.1). Con banda de horario flexible, el inicio de la banda. Para revisar lo ocurrido: la hora en que el módulo 9 inicia el cómputo.
- **Descanso.** Minutos entre el fin y el inicio, con fecha y hora, para que los turnos nocturnos se calculen bien.
- **Persona con tarea de riesgo.** La que cumple al menos una: (a) su puesto está en COMPLIANCE_PF_PUESTOS; (b) su puesto tiene PUESTO_CRITICO_SEGURIDAD = Sí; (c) conduce vehículos por trabajo según la política de vehículos: COMPLIANCE_VH_ROL incluye «Conduce» y está vigente. Cubre los vehículos asignados, los que se entregan cada vez y el propio autorizado.
- **Persona que conduce.** La de (a) con tarea «Conducir», o la de (c).
- **Jefatura.** PERSONA_JEFATURA de la persona en la fecha del hecho. **RH:** usuario con perfil de Recursos Humanos de la Empresa.
- **Arial.** Nada de lo que recibe la Empresa lleva marca AEXIS ni Axia.

---

## 1. Arquitectura

### 1.1 Activación

| Condición | Qué funciona |
|---|---|
| LINEA_ESTADO de Axia Compliance = Activa y PRENOMINA_MODO = Conectado | Todo |
| LINEA_ESTADO = Activa y PRENOMINA_MODO = Solo archivo o vacío | Política, firma, avisos, excepciones, revisiones y tablero. **Sin** aviso automático de descanso corto ni entrada recorrida, porque ese modo no lee horarios ni tiene efectos. Al registrar una excepción, la jefatura captura las dos horas a mano |
| LINEA_ESTADO ≠ Activa | Nada de este bloque |

COMP-PF se genera para toda Empresa; no tiene interruptor propio. El RIT la anuncia (art. 11.3) y cuenta para el plazo del transitorio quinto.

### 1.2 Bloques

1. **Implantación:** configuración, generación, firma, publicación, acuse y capacitación (2.1).
2. **Descanso entre jornadas:** aviso, entrada recorrida y excepción (2.2 a 2.4).
3. **Avisos de fatiga:** registro, reporte de un aviso faltante y revisión al tercer aviso (2.5 a 2.7).
4. **Revisiones de RH:** antes de un procedimiento por dormir, después de un accidente y cada mes (2.8 a 2.10).
5. **Cumplimiento:** tablero (8).

### 1.3 Dependencias

| Necesita | De | Si no está |
|---|---|---|
| Registro de políticas y acuses | Axia RH (RH-20 a) | El tablero calcula las firmas por su cuenta |
| Capa «entrada recorrida por descanso» (JORNADA_ENTRADA_RECORRIDA) | Módulo 9 v1.7, 3.1, punto 14 (atendido, con salida fija y día completo) | RH registra la entrada recorrida y corrige el retardo a mano (módulo 9, 7.3), con el registro como soporte |
| Aviso al capturar `TE_ORDEN` y `ROL_PERIODO` | Módulo 9 v1.7, 3.4 (atendido, con vista previa y tope diario de la orden) | Sin aviso previo; el descanso incompleto se detecta al importar las marcas (5.3) |
| Paso previo en el expediente de la conducta 25 | RIT v2.4, 4.2 (atendido, con resultado y resumen) | Tarea manual a RH con TXT-PF-SUENO |
| COMPLIANCE_VH_ROL | Especificación de vehículos | Solo cuentan (a) y (b) de la definición de tarea de riesgo |
| CSH_MEDIDA y CSH-9 (propuestas de la comisión y respuesta) | Axia NOMs, NOM-019 | Sin Axia NOMs, la Empresa responde por escrito fuera de la plataforma |
| Tabla de marcas y botón «Pedir un cambio» | Axia Plataforma (PL-22) | Solo opciones |
| Constancias | Axia CYA (CYA-8) | Fecha capturada, con evidencia cargada |

---

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Configuración de 3.1. COMPLIANCE_PF_AUTOTRANSPORTE se contesta siempre. En COMPLIANCE_PF_PUESTOS se eligen los puestos y su tarea, o se marca «Ningún puesto conduce ni opera maquinaria habitualmente» | Consultoría AEXIS con el Administrador de la Empresa | Variables con fecha y usuario |
| 2 | Generación de COMP-PF en Borrador, con la carátula común | Sistema | Borrador |
| 3 | Peticiones de cambio, si las hay (regla común, 4). No detienen la emisión | Administrador o RH; Consultoría | COMPLIANCE_CAMBIO_LISTA |
| 4 | Captura de la vigencia (COMPLIANCE_PF_FECHA) y, desde la versión 2, del resumen del cambio; «Revisada» | Administrador de la Empresa | COMPLIANCE_POL_REVISO_NOMBRE, _PUESTO y _FECHA |
| 5 | Firma del representante legal. Si llega después de la fecha de vigencia, el sistema pide otra y regenera | REP_NOMBRE | Firmada por la Empresa |
| 6 | Publicación en el portal de todas las personas activas | Sistema | Publicada |
| 7 | Acuse con firma de **todas** las personas activas. (v1.3) Desde la versión 2, solo si procede firma nueva (5.5); si no, aviso | Cada persona | COMPLIANCE_PF_ACUSE |
| 8 | Capacitación (9.2) | Axia CYA | Constancia por persona |

- **Altas nuevas:** la política llega como pendiente de firma con el paquete de bienvenida.
- **Negativa a firmar (v1.3; COMP-PF 10.2).** RH la registra con fecha y dos testigos, con el bloque común de negativa de Axia RH (RIT, 4.6); el documento queda a disposición de la persona en su portal. El acuse de esa versión se guarda con el tipo «Constancia de negativa» y vale desde su fecha, nunca hacia atrás (5.5). No es falta ni genera propuesta de expediente. Si la persona firma después, se guardan los dos y rige la fecha del primero.
- **Paso a COMP-PF v1.1 (v1.3):** cambia los apartados 2 a 6 y pide una sola firma nueva a quien ya hubiera firmado. Mientras no firme o no exista la constancia, le obliga el texto que ya firmó.
- **Versión nueva** (COMPLIANCE_PF_VERSION + 1). La abre en Borrador un cambio de valor en una variable impresa o un cambio de texto aceptado. Las variables impresas son HORAS_DESCANSO, HORAS_CONTINUAS, MINUTOS_CONDUCCION, MINUTOS_PAUSA, AUTOTRANSPORTE, MESES_REGISTRO, PUESTOS_CRITICOS_SEGURIDAD y CANAL_DENUNCIAS. El sistema llena COMPLIANCE_PF_APARTADOS_CAMBIADOS y propone el resumen para la carátula.
- **PUESTOS_CRITICOS_SEGURIDAD cambia en el organigrama.** El borrador espera: la Empresa decide cuándo emitirlo. (v1.3) Si solo se agregan puestos, firman quienes los ocupan y las demás personas reciben aviso; si solo se quitan, aviso a todas (COMP-PF 10.2). Las protecciones y la capacitación se aplican al puesto desde el cambio, sin esperar la versión. El tablero muestra «Texto por actualizar» (CMP-PF-01 en ámbar).
- **Un cambio en COMPLIANCE_PF_PUESTOS** no se imprime y no genera versión.
- **Revisión** (COMP-PF 10.3): tarea a Consultoría y al Administrador cuando se deposita un RIT nuevo, cuando se actualiza el diagnóstico de seguridad y salud o cuando la revisión de un accidente (2.9) indica que la fatiga influyó. Termina en «Sin cambios», con fecha, o en versión nueva.

### 2.2 Aviso de descanso corto (COMP-PF 2.2, 3.1 y 3.2)

Solo en modo Conectado. Avisa; no bloquea.

| Paso | Qué pasa |
|---|---|
| 1 | La jefatura captura una `TE_ORDEN`, o RH importa un `ROL_PERIODO` o cambia un turno |
| 2 | El sistema calcula el descanso anterior y el posterior de cada persona de 5.1 |
| 3 | En `TE_ORDEN`, antes de guardar, muestra: horas trabajadas ese día y horas extra de esa semana, descanso que le quedará y si hubo un aviso sobre su fatiga ese día, suyo o de otra persona (TXT-PF-ORDEN). (v1.3) El módulo 9 no guarda una orden que rebase los máximos por día de `TE_LIMITES`, salvo Siniestro, y avisa si rebasa el semanal (módulo 9, 4.2). Que la persona pueda laborar horas extra (menores de edad, embarazo o lactancia) lo valida Axia RH (RIT, art. 17); la pantalla nunca muestra el motivo |
| 4 | Si el descanso es menor que COMPLIANCE_PF_HORAS_DESCANSO, muestra TXT-PF-DESCANSO, con la hora de entrada que lo completa, y tres botones: «Recorrer la entrada» (2.3), «Autorizar un descanso menor» (2.4) y «Decidir después» |
| 5 | «Decidir después» deja una tarea a la jefatura, que vence al inicio de la siguiente jornada. Si llega sin resolverse, el caso pasa al resumen mensual como descanso incompleto |

- En `ROL_PERIODO`, el resultado es una sola lista con los descansos cortos del archivo, no un aviso por persona.
- Si hubo un aviso sobre la fatiga de la persona ese día (v1.3: lo haya dado ella u otra), la orden pide contestar «¿Es para una tarea de riesgo?». Con Sí muestra TXT-PF-ORDEN-FATIGA.

### 2.3 Entrada recorrida (COMP-PF 3.2 y 3.4)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Captura la hora en que la persona salió o saldrá. El sistema propone la nueva entrada: esa hora + COMPLIANCE_PF_HORAS_DESCANSO | Jefatura | JORNADA_ENTRADA_RECORRIDA, Comunicada |
| 2 | La persona recibe TXT-PF-ENTRADA. RH la ve en su bandeja | Sistema | Fecha y hora del aviso |
| 3 | El módulo 9 espera a la persona a la hora nueva. No hay retardo antes de esa hora más TOLERANCIA_MIN | Módulo 9 | Capa «entrada recorrida por descanso» |
| 4 | Al importar las marcas, el sistema propone la salida real y RH confirma, de una en una o en grupo | RH | Confirmada o Corregida |

- **Salida:** se mantiene en su hora habitual (EF1). La jornada esperada de ese día baja en los minutos recorridos, **se paga completa** y no se repone. Si la persona sigue después de su hora de salida, es tiempo extra y necesita orden.
- **La corrección de RH nunca perjudica a la persona:** si la salida real fue anterior, lo que se le comunicó vale. No se genera retardo hacia atrás.
- **Si la hora nueva es igual o posterior a la salida habitual** (por ejemplo, tras un siniestro nocturno), ese día no se esperan marcas: se paga completo, no es falta y no usa vacaciones ni permisos.
- **Siniestro o trabajo urgente en el descanso (3.4):** el descanso completo cuenta desde que terminó. Solo existe este camino; la excepción de 2.4 está bloqueada.
- La jefatura no puede poner una hora posterior en más de 60 minutos a la propuesta. Para más tiempo, permiso.

### 2.4 Excepción al descanso (COMP-PF 3.3)

La jefatura captura persona, jornada que termina, jornada que inicia, motivo (Falta de relevo · Falla o emergencia operativa · Otra causa imprevista) y contesta «¿Va a conducir en esa jornada?». Quien autoriza es el usuario que captura. El sistema aplica V4 a V7 y V13 (v1.3) y guarda COMPLIANCE_PF_EXCEPCION. La persona recibe TXT-PF-EXCEPCION. Si se bloquea, la pantalla ofrece recorrer la entrada.

### 2.5 Aviso de fatiga (COMP-PF 5.1 a 5.5)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | La persona, u otra, avisa por cualquier medio. **No se le pide usar la Plataforma** | Persona | — |
| 2 | La jefatura la retira de la tarea de riesgo y le da pausa u otra tarea | Jefatura | — |
| 3 | El mismo día la registra en «Aviso de fatiga», desde el celular, con campos cerrados (13.2) | Jefatura | COMPLIANCE_PF_AVISO |
| 4 | Captura la hora de regreso a la tarea de riesgo, o marca «No regresó ese día» | Jefatura | Atendido |
| 5 | La persona ve su registro en el portal | Sistema | TXT-PF-REGISTRADO |

- No hay campo de texto libre. La pantalla muestra TXT-PF-NO-CAUSAS.
- Si quien avisó es otra persona, el registro guarda solo «Otra persona», sin nombre.
- Un registro hecho otro día se acepta y queda marcado «Registrado después», con su fecha real. No se bloquea: un registro tardío vale más que ninguno.
- La medida «Permiso» no crea el permiso: enlaza al módulo de permisos (RIT, arts. 16 y 30). Es solo para cuando la persona prefiere irse.
- **Medida «Retiro con pago» (v1.3; COMP-PF 5.4).** Cuando la persona no se recupera y no hay otra tarea segura. La jefatura captura la hora. El día se paga completo; no es permiso, falta ni salida anticipada. El módulo 9 lo recibe como Sí/No por persona y fecha, sin motivo. Al guardarlo, la pantalla recuerda que nadie con fatiga conduce un vehículo de la Empresa y que, si llegó en el suyo, se le ofrece avisar a alguien o pedirle un transporte.
- **Primero la salud (v1.3; COMP-PF 5.2).** La captura empieza con TXT-PF-URGENCIA. Si se pidió atención médica, solo se marca Sí, sin signos ni diagnóstico.
- **Quien conduce fuera de su localidad (v1.3; COMP-PF 5.2).** La pantalla pregunta «¿Necesita dormir antes de continuar?». Con Sí, la jefatura elige «Se envía relevo» u «Hospedaje autorizado». Si COMPLIANCE_VT_ACTIVA = Sí, el hospedaje enlaza con el viaje como gasto autorizado; el enlace no dice el motivo.
- **Aviso a quien esté a cargo del turno o a RH (v1.3; COMP-PF 5.1).** Quien lo recibe hace lo mismo que la jefatura y puede registrarlo; se guarda «Recibido por: Jefatura · A cargo del turno · RH».
- El aviso no genera un expediente, no alimenta evaluaciones ni COMP-ES y no cambia PUESTO_CRITICO_SEGURIDAD.

### 2.6 Aviso que no quedó registrado (EF2)

La persona abre «Falta un aviso mío» en su portal y captura fecha y hora aproximada, sin causas. Llega a RH, que lo revisa en 3 días hábiles y elige «Se registró» (crea el aviso, marcado «Registrado por RH») o «No se encontró», con aviso a la persona. La jefatura no es quien resuelve. Plazo para reportarlo: 30 días naturales. No limita su derecho a usar el canal de denuncias, que la pantalla recuerda si CANAL_DENUNCIAS ≠ vacío.

### 2.7 Tercer aviso (COMP-PF 5.6)

Con tres avisos de la misma persona en 30 días naturales (5.4), se crea la tarea de RH «Revisar descansos de {{TRAB_NOMBRE}}», con vencimiento a 5 días hábiles. Muestra horarios, horas extra, descansos y avisos de esos 30 días. RH marca con quién habló, qué corrigió (Horario o turno · Horas extra · Tareas · Relevos · Nada dependía de la Empresa) y si ofreció la valoración médica voluntaria. No captura si la persona la aceptó ni su resultado: eso queda en el servicio médico.

### 2.8 Revisión antes de un procedimiento por dormir (COMP-PF 6)

| Paso | Qué pasa |
|---|---|
| 1 | RH elige la conducta 25 en un expediente. Antes de generar el FD-1, aparece «Revisión previa» |
| 2 | El sistema muestra las horas trabajadas ese día y en los siete anteriores, el último descanso y los avisos de fatiga de ese periodo. En modo Solo archivo, RH los captura |
| 3 | RH contesta «¿Estaba en una pausa concedida por fatiga, en el lugar indicado?» y elige el resultado. (v1.3) Para quien conduce, segunda pregunta: «¿Se detuvo por fatiga en un lugar seguro y avisó en cuanto pudo?» (COMP-PF 6.1) |
| 4 | **Sí** en cualquiera de las dos (v1.3): «No es falta»; el expediente por la conducta 25 no se abre. **No:** «Se inicia» o «No se inicia» |

- Si la jornada rebasó 12 horas, si el descanso previo fue menor de 8 horas o si hubo un aviso sin atender, muestra TXT-PF-SUENO-RIESGO. Avisa; decide RH.
- Al expediente pasa solo un resumen: fecha de la revisión, horas de ese día, descanso previo, «Hubo aviso previo: Sí/No» y resultado. Los registros de aviso no se adjuntan, porque COMP-PF 9.2 limita quién los consulta. Si la persona los ofrece como prueba, RH los agrega a petición suya.
- La revisión **no detiene** el plazo para sancionar: la pantalla muestra EXP_FECHA_LIMITE_NOTIFICACION.

### 2.9 Revisión después de un accidente (COMP-PF 7)

- **Se abre** con un INC-1 con ACCIDENTE_TIPO = En el trabajo, o a mano por RH ante un incidente que pudo causar una lesión grave (v1.3). Vence a 5 días hábiles.
- RH elige a las personas que intervinieron. El sistema reúne sus horas, descansos y avisos de los siete días anteriores.
- RH marca si la fatiga pudo influir (Sí · No · No se sabe) y qué se corrige (Horarios o turnos · Horas extra · Relevos · Pausas · Capacitación · Ninguna corrección). Con Sí exige al menos una corrección, con responsable y fecha.
- Los avisos y excepciones de esas personas en ese periodo quedan ligados al accidente y cambian su conservación (5.6).
- A la comisión de seguridad e higiene, que investiga el accidente, RH le comparte la conclusión y las correcciones, no los registros.

### 2.10 Resumen mensual (COMP-PF 8.3)

El primer día hábil del mes, RH recibe el resumen del mes anterior por área: descansos incompletos sin excepción, excepciones, avisos, avisos registrados después y avisos faltantes. Resalta las áreas donde un mismo dato se repite dos meses seguidos. RH lo cierra con «Revisado» y, si pide una corrección, la jefatura del área recibe la tarea con su fecha. El resumen no lleva nombres.

---

## 3. Pantallas

### 3.1 «Prevención de la fatiga» (Consultoría AEXIS y Administrador de la Empresa)
Configuración, con lo que activa cada valor; estado del documento; vista previa; «Pedir un cambio» junto a cada numeral. Ayudas:
- **Autotransporte:** «Contesta Sí si la Empresa tiene permiso de autotransporte federal, presta sus servicios auxiliares o hace transporte privado que requiere permiso. Con autos o camionetas de reparto normalmente es No.»
- **Puestos:** «Elige los puestos que conducen u operan maquinaria de forma habitual. No los convierte en puestos críticos ni los sujeta a pruebas de alcohol o drogas.»
- **Descanso:** «La ley no fija este descanso. Es un compromiso de la Empresa: elige uno que puedas cumplir.»

### 3.2 «Mi equipo: fatiga y descansos» (jefaturas)
Botón «Registrar aviso de fatiga», visible sin desplazarse; descansos por resolver; entradas recorridas; excepciones; correcciones que pidió RH. El registro de un aviso cabe en una sola pantalla de celular.

### 3.3 «Prevención de la fatiga» (RH)
Entradas por confirmar; avisos y avisos faltantes; revisiones de 2.7 a 2.9 con su vencimiento; resumen mensual; personas con tarea de riesgo sin capacitación.

### 3.4 Portal de la Persona Trabajadora
Política y firma; «Mis avisos y descansos», con sus avisos, sus entradas recorridas y sus excepciones, y «Falta un aviso mío».

---

## 4. Estados

| Registro | Estados |
|---|---|
| COMP-PF | Borrador → Revisada → Firmada por la Empresa → Publicada → Sustituida |
| COMPLIANCE_PF_AVISO | En atención (sin hora de regreso) → Atendido · Anulado (solo RH, por captura equivocada, con motivo cerrado: Persona equivocada · Duplicado) |
| COMPLIANCE_PF_AVISO_FALTANTE | Reportado → Registrado · No se encontró |
| JORNADA_ENTRADA_RECORRIDA | Comunicada → Confirmada · Corregida · Anulada (solo antes de la hora nueva y con aviso a la persona) |
| COMPLIANCE_PF_EXCEPCION | Registrada → Anulada (si el descanso real fue completo) |
| Revisiones de 2.7 a 2.9 | Pendiente → Concluida; Vencida en rojo hasta concluirse |

Un aviso anulado no cuenta y no se borra.

---

## 5. Reglas de cálculo

### 5.1 A quién se le calcula el descanso
Persona con tarea de riesgo, en todas sus jornadas; y **cualquier** persona en la jornada en que laboró horas extra, con orden o sin ella. Nunca a personas con REGISTRO_JORNADA_EXENTO = Sí vigente.

### 5.2 Descanso previsto y nueva entrada
- `DESCANSO` = inicio de la siguiente jornada − fin de la que termina, en minutos.
- Es corto si `DESCANSO` < COMPLIANCE_PF_HORAS_DESCANSO × 60. Igual no es corto.
- `ENTRADA_NUEVA` = fin de la jornada + COMPLIANCE_PF_HORAS_DESCANSO, sin redondear.
- Si `TE_ORDEN` es para antes de la entrada, resta sus horas al inicio de esa jornada y revisa el descanso anterior. Mientras la orden no distinga el momento, se calcula como posterior a la salida.
- Los días de descanso, vacaciones y permisos entre dos jornadas cuentan como descanso.

### 5.3 Descanso real
Al clasificar cada importación, el sistema repite 5.2 con las marcas y clasifica: **Completo** · **Con excepción** (hay una excepción válida y duró al menos 8 horas) · **Incompleto**. «Incompleto» no genera incidencia, sanción ni descuento a la persona. Si duró menos de 8 horas, va al inicio de la bandeja de RH.

### 5.4 Conteo de avisos
- Cuentan los avisos en que la persona es quien presentó la fatiga, avise ella u otra. No cuentan los que ella dio sobre otra persona ni los anulados.
- Ventana móvil de 30 días naturales que termina en la fecha del aviso que se evalúa. Varios avisos del mismo día cuentan como uno.
- Al crear la tarea de 2.7, el conteo vuelve a cero para esa persona.

### 5.5 Acuse
- **(v1.3; sustituye la regla de firmar toda versión)** Pide firma nueva la versión que cambia los apartados 2 a 6 o agrega una obligación en otro (COMP-PF 10.2). Consultoría marca si agrega una obligación al publicarla. Los demás cambios, incluidos el Anexo 1, el representante legal y la razón social, se comunican con aviso. Si solo se agregan puestos críticos, firman quienes los ocupan.
- COMPLIANCE_PF_ACUSE_VIGENTE(persona, apartado) = Sí si firmó la versión vigente, o si firmó una anterior y ese apartado no cambió desde entonces.
- **Constancia de negativa (v1.3).** Con fecha, dos testigos y archivo, cuenta como acuse de esa versión desde su fecha, nunca hacia atrás. Vale para CMP-PF-02 y la conducta 21. COMPLIANCE_PF_ACUSE guarda el tipo: «Firma» o «Constancia de negativa», los mismos valores que COMP-CE, COMP-AN, COMP-EM y COMP-TI. En pantallas, tablero y exportaciones nunca aparece como firma.
- Para el efecto de la regla anterior, «firmó» incluye la constancia (v1.3). Así, mientras llega la firma nueva, lo que la persona ya había firmado se le puede seguir exigiendo.
- Para la conducta 21 cuenta el acuse del apartado incumplido, en la fecha de los hechos.

### 5.6 Conservación (TABLA_CONSERVACION)

| Documento o registro | Plazo | Inicio |
|---|---|---|
| COMP-PF y sus acuses | Mientras esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años después | Fecha de sustitución |
| Avisos, avisos faltantes, excepciones y revisión del tercer aviso | COMPLIANCE_PF_MESES_REGISTRO meses | Fecha del registro |
| Los mismos, ligados a un accidente, y la revisión de 2.9 | El del expediente del accidente, nunca menos que la fila anterior | El de ese expediente |
| Entradas recorridas | REGISTRO_CONSERVACION_ANIOS, como las marcas | BAJA_FECHA |
| Resumen de la revisión previa (2.8) | El del expediente disciplinario; sin expediente, COMPLIANCE_PF_MESES_REGISTRO meses | El de ese expediente o la fecha del registro |
| Resumen mensual, sin nombres | COMPLIANCE_PF_MESES_REGISTRO meses | Fin del mes |

Un juicio, una inspección o una retención detiene la eliminación (bitácora y conservación, 5.4). Un cambio de COMPLIANCE_PF_MESES_REGISTRO no acorta el plazo de los registros anteriores.

---

## 6. Validaciones

| # | Regla | Efecto |
|---|---|---|
| V1 | Rangos: HORAS_DESCANSO, 10 a 12, entero; HORAS_CONTINUAS, 2 a 5, en medias horas; MINUTOS_CONDUCCION, 15 a 60, y al menos 30 con AUTOTRANSPORTE = Sí; MINUTOS_PAUSA, 10 a 60; MESES_REGISTRO, 24 a 60 | Bloqueo al guardar |
| V2 | COMPLIANCE_PF_AUTOTRANSPORTE sin respuesta, o COMPLIANCE_PF_PUESTOS sin puestos y sin la casilla «Ningún puesto» | No se genera el borrador |
| V3 | Cambiar AUTOTRANSPORTE a Sí con MINUTOS_CONDUCCION menor que 30 | Pide un valor nuevo |
| V4 | Excepción con descanso menor de 8 horas | Bloqueo |
| V5 | Segunda excepción de la misma persona en la semana de cómputo | Bloqueo |
| V6 | «¿Va a conducir en esa jornada?» = Sí. Para una persona que conduce (0), la respuesta viene en Sí; cambiarla a No pide confirmar que esa jornada no conducirá | Bloqueo con Sí |
| V7 | La jornada que termina tuvo una orden de tipo Siniestro o trabajo urgente en el descanso | Excepción bloqueada; solo entrada recorrida |
| V8 | Aviso de fatiga: persona, quién avisó, fecha, hora, tarea y medida, obligatorios. Fecha no futura. Regreso posterior al aviso | No se guarda |
| V9 | Menos de COMPLIANCE_PF_MINUTOS_CONDUCCION minutos entre el aviso y el regreso a conducir | Advertencia: «La pausa al conducir es de al menos {{COMPLIANCE_PF_MINUTOS_CONDUCCION}} minutos». No bloquea |
| V10 | El FD-1 por la conducta 25 no se genera sin la revisión previa concluida | Bloqueo |
| V11 | Nadie registra, confirma ni resuelve lo que se refiere a sí mismo (compara USUARIO_CURP con TRAB_CURP). Si la persona es jefatura, lo hace su propia jefatura; si es de RH, otro usuario de RH o el Administrador | Bloqueo |
| V12 | No se publica COMP-PF sin firma de la Empresa ni con un cambio de texto «Por aceptar» incluido en el borrador | Bloqueo |
| V13 (v1.3) | Excepción al descanso para una persona sobre cuya fatiga hubo un aviso en la jornada que termina | Bloqueo; solo entrada recorrida |
| V14 (v1.3) | Constancia de negativa: fecha no futura, dos testigos distintos entre sí, de la persona y de su jefatura, y archivo | No se guarda |
| V15 (v1.3) | Medida «Retiro con pago»: hora de retiro obligatoria, y sin hora de regreso ese día | No se guarda |

---

## 7. Plazos y avisos

| Evento | Aviso a | Cuándo | Contenido |
|---|---|---|---|
| Descanso corto en una orden | Jefatura | Al capturar | TXT-PF-DESCANSO |
| Descansos cortos en un rol | RH y jefaturas | Al importar | Lista |
| «Decidir después» sin resolver | Jefatura | 2 horas antes de la siguiente entrada | TXT-PF-DESCANSO |
| Entrada recorrida, corregida o anulada | Persona; RH | De inmediato | TXT-PF-ENTRADA |
| Excepción registrada | Persona | De inmediato | TXT-PF-EXCEPCION |
| Aviso de fatiga registrado | Persona | Al guardarse | TXT-PF-REGISTRADO |
| Aviso «En atención» al terminar el día | Jefatura | Al final de su jornada; a RH, al día hábil siguiente | «Falta la hora de regreso de un aviso de fatiga» |
| Aviso faltante | RH | Al reportarse; vence a 3 días hábiles | Tarea |
| Tercer aviso en 30 días | RH | Al alcanzarse; vence a 5 días hábiles | TXT-PF-TERCERO |
| Accidente en el trabajo | RH | Al registrar el INC-1; vence a 5 días hábiles | Tarea de 2.9 |
| Resumen mensual | RH | Primer día hábil del mes; recordatorio a los 5 | Resumen de 2.10 |
| Firma pendiente | Persona | A los 5 y 10 días naturales; después, cada semana | Recordatorio |
| Texto por actualizar | Administrador y Consultoría | Al cambiar el dato; después, cada mes | Borrador pendiente |

La entrada recorrida y la excepción se avisan de inmediato, aunque la persona esté fuera de su turno, porque cambian la hora en que debe presentarse; no piden respuesta. Los demás avisos a la persona van dentro del turno (notificaciones v1.6, 10).

Los correos dicen solo que hay algo por ver en la Plataforma: nunca mencionan fatiga, causas, horas ni nombres (notificaciones, 5.1). La nueva hora de entrada se lee en la notificación del portal, no en el correo.

---

## 8. Tablero de cumplimiento

**Categoría:** «Prevención de la fatiga».

| ID | Obligación | Fuente | Cumple con | Regularizable (plan anual) | Referencia |
|---|---|---|---|---|---|
| CMP-PF-01 | Política publicada y actualizada | RIT, arts. 4 y 11.3, y transitorio quinto [OBL por el RIT] | COMP-PF Publicada; ámbar con «Texto por actualizar» | Sí | 1 mes |
| CMP-PF-02 | Acuses | RIT, art. 4 [OBL para exigirla] | 100 % de las personas activas con acuse de la última versión que les pide firma, incluida la constancia de negativa (v1.3, 5.5); ámbar desde 90 % | Sí | 1 mes |
| CMP-PF-03 | Capacitación de quienes conducen | RFSST, art. 23, frs. VIII y IX [OBL] | 100 % con constancia vigente; sin tramo ámbar | Sí | 1 mes |
| CMP-PF-04 | Capacitación de las demás tareas de riesgo y de jefaturas | COMP-PF 10.1 [REC] | 100 %; ámbar desde 90 % | Sí | 2 meses |
| CMP-PF-05 | Pausas en el diagnóstico de seguridad y salud | RIT, art. 11 [OBL por el RIT] | COMPLIANCE_PF_DIAGNOSTICO = Sí; ámbar con «En proceso». (v1.2) Se precarga por centro (9.3) | Sí | 3 meses |
| CMP-PF-06 | Avisos atendidos y registrados | LFT, art. 490, fr. IV; F3 [REC] | Sin avisos «En atención» de días anteriores ni avisos faltantes vencidos | No (operativa) | — |
| CMP-PF-07 | Descansos | F1 [EST] | Sin descansos incompletos el mes anterior; ámbar si los hay; rojo si alguno fue menor de 8 horas | No (operativa) | — |
| CMP-PF-08 | Revisiones de RH | COMP-PF 5.6, 7.1 y 8.3 [REC] | Ninguna vencida | No (operativa) | — |

- Sin personas con tarea de riesgo, CMP-PF-03 y CMP-PF-05 muestran «No aplica» y CMP-PF-04 mide solo a las jefaturas.
- En modo Solo archivo, CMP-PF-07 se muestra en gris: «Sin datos del registro de jornada».
- El tablero muestra conteos, nunca nombres.

---

## 9. Integraciones

### 9.1 Axia RH
- **Módulo 9.** Aplica JORNADA_ENTRADA_RECORRIDA (variable de Axia RH) como la última capa de la jornada esperada, después del horario flexible y antes de «Antes del alta y después de la baja». No sustituye una ausencia justificada. Entrega horas, marcas, `TE_ORDEN` y `ROL_PERIODO`.
- **Efectos en el módulo 9:** sin PN-03 antes de la hora nueva; los minutos recorridos se pagan y no generan PN-04; el tiempo extra se mide contra la hora de salida habitual, no contra la jornada acortada.
- **Registro de políticas:** versión, fecha y acuse por persona.
- **Expediente disciplinario:** revisión previa de 2.8 para la conducta 25.
- **Permisos:** INC-1 y ACCIDENTE_TIPO abren la tarea de 2.9.
- **Retiro con pago (v1.3, RH-48):** el módulo 9 recibe Sí/No por persona y fecha y la hora. No genera PN-04 ni cuenta para la conducta 24; la jornada se paga completa. No recibe el motivo.
- **Lee:** PERSONA_JEFATURA, DIRECTOR_AREA, AREA, PUESTO, PUESTO_CRITICO_SEGURIDAD, REGISTRO_JORNADA_EXENTO, PRENOMINA_MODO, TOLERANCIA_MIN y BAJA_FECHA.

### 9.2 Axia CYA (CYA-8)

| Curso | Destinatarios | Se repite |
|---|---|---|
| Fatiga al conducir (unido al de manejo seguro, CYA-9) | Personas que conducen, antes de hacerlo por primera vez (v1.3) | Versión que cambie los apartados 3, 4 o 5; (v1.3) también el 6 |
| Fatiga en otras tareas de riesgo | Las demás personas con tarea de riesgo | Igual |
| Guía para jefaturas | Jefaturas | Versión que cambie los apartados 2 a 6 |

- Se dispara al ingresar, al asumir la función o el puesto, y cuando el puesto entra a la lista.
- La falta de constancia avisa y no bloquea. Para vehículos de la Empresa, el bloqueo lo pone COMP-VH 2.1 b).
- Se lee POLCAP_VIGENCIA_ESTADO: Vigente o Por vencer = con capacitación.
- Un cambio de texto del cliente que afecte lo que enseña un curso se avisa por CYA-10.

### 9.3 Axia NOMs
- **NOM-019:** las propuestas de la comisión sobre pausas y rotaciones entran como CSH_MEDIDA y se responden con CSH-9; esa respuesta cumple COMP-PF 8.4. No se crea otro registro.
- **NOM-030 (v1.2; NOM-030 v1.3, 1, 3.5 y 8).**
  - **Precarga de COMPLIANCE_PF_DIAGNOSTICO,** que es por empresa, con NOM030_PAUSAS_DX de cada centro. Los centros en «No aplica» no cuentan:

| Centros con tareas de riesgo | Valor |
|---|---|
| Todos en «Sí» | Sí, con la fecha del diagnóstico firmado más reciente y el enlace a cada uno, que hace las veces del archivo |
| Alguno en «Sí» o «En proceso», sin cumplir lo anterior | En proceso |
| Ninguno lo ha empezado | No |
| Ningún centro tiene tareas de riesgo | Sin precarga; CMP-PF-05 «No aplica» |

  - **Corrección.** Consultoría AEXIS puede cambiar el valor con un motivo; queda en la bitácora. Si después cambia el dato de la NOM-030, el sistema muestra la diferencia y pregunta; no sustituye lo corregido. Sin corrección, el valor se actualiza solo: si un diagnóstico firmado deja de contemplar un puesto nuevo, pasa a «En proceso».
  - **Pausas más exigentes.** Se leen de NOM030_PAUSAS_PUESTO. Si el diagnóstico pide pausas más largas o frecuentes, se muestra a Consultoría que rigen esas (COMP-PF 4.5); si pide menos, se aplica la política. El texto no se cambia solo.
  - **Se le expone,** en solo lectura: COMPLIANCE_PF_PUESTOS con su tarea; COMPLIANCE_PF_HORAS_CONTINUAS, _MINUTOS_CONDUCCION y _MINUTOS_PAUSA, y si COMP-PF está Publicada. Son puestos y valores, nunca personas. Los puestos que conducen según COMPLIANCE_VH_ROL los entrega la especificación de vehículos (9.4).
  - Sin Axia NOMs, se captura a mano, con fecha y archivo.
- **NOM-035 (v1.2; NOM-035 v1.4, 14):** por empresa y sin nombres, estado y fecha de CMP-PF-01 (la de publicación) y de CMP-PF-07 (la del último mes calculado). En modo Solo archivo, CMP-PF-07 se envía como «Sin datos», nunca como «Cumple». Apoyan las acciones D04 y D11; no cambian por sí solas el estado de N035-04.

### 9.4 Axia Compliance
- **COMP-VH:**
  - lee de ella COMPLIANCE_VH_ROL para saber quién conduce (0); quién conducía en un momento dado lo resuelve la especificación de vehículos, 5.3;
  - le entrega COMPLIANCE_PF_RETIRO_VIGENTE (Sí/No), sin motivo ni detalle: con Sí no se entrega un vehículo a la persona. Quien entrega no ve que hubo un aviso de fatiga;
  - COMPLIANCE_PF_AUTOTRANSPORTE la leen las dos políticas y se contesta una sola vez;
  - la bitácora de la NOM-087 vive allá: la plataforma la recibe y la conserva, no la genera.
- **COMP-EM:** un aviso de fatiga no abre COMP-ES. Si dos personas observan otros signos, se captura COMP-ES aparte, sin citar el aviso.
- **COMP-RJ:** la ventana de registro se mide contra la hora recorrida.

### 9.5 Axia Plataforma
Firma, bitácora de cada consulta de avisos por RH, conservación (5.6), carátula y cambios del cliente.

---

## 10. Privacidad y accesos

| Quién | Ve | No ve |
|---|---|---|
| Persona Trabajadora | Sus avisos, excepciones, entradas recorridas y sus respuestas | Los de otras personas; quién avisó por ella, si fue otra |
| Jefatura | Lo de su equipo actual, de los últimos 30 días | Lo anterior; las revisiones de 2.7 y 2.8; quién reportó un aviso faltante |
| RH | Todo lo de este bloque | Resultado de la valoración médica |
| Dirección, Administrador de la Empresa | Configuración, tablero y resumen mensual | Registros por persona |
| Comité de Integridad y Disciplina | El resumen de 2.8, dentro del expediente | Los avisos |
| Comisión de seguridad e higiene | Conclusión y correcciones de 2.9 | Registros por persona |
| Consultoría AEXIS | Configuración, documento, cambios de texto y tablero | Registros por persona, salvo soporte con bitácora |

- Los registros no se exportan a evaluaciones de desempeño, ascensos, bonos ni al reclutamiento. No hay reporte por persona fuera de 2.7 a 2.9.
- Un requerimiento de autoridad o un juicio se atiende con una exportación que hace RH, con motivo y bitácora. (v1.3; COMP-PF 9.3) Solo esos dos motivos permiten entregarlos a un tercero; RH elige los registros indispensables y la pantalla no preselecciona todos.
- La finalidad está cubierta por el aviso de privacidad integral, apartado de finalidades, inciso e): prevenir riesgos de trabajo y cumplir la normativa de seguridad y salud. No se guarda información de salud.

---

## 11. Qué puede cambiar cada cliente (tabla de marcas)

Rige `Cambios del cliente a las políticas - Regla común.md`. **Fijo** solo admite agregar una regla que dé más a la persona o precise cómo se cumple. **Con opciones** se cambia sin revisión. **Modificable** se puede cambiar, quitar o completar, con revisión de AEXIS. El motivo completa la frase «Este punto no se puede cambiar porque…». Las letras después del guion dividen un numeral en frases.

| Clave | Contenido | Marca | Motivo en pantalla, variable o nota |
|---|---|---|---|
| PF-1.1 | Para qué sirve; desarrolla el Reglamento | Fijo | explica cómo se relaciona esta política con el Reglamento |
| PF-1.2 | A quién aplica | Fijo | los límites de jornada y el aviso de fatiga protegen a todo el personal |
| PF-1.3-a | Qué es fatiga | Fijo | de esta definición depende cuándo se debe atender un aviso |
| PF-1.3-b | Conducir y operar maquinaria como tareas de riesgo | Fijo | el Reglamento las menciona expresamente |
| PF-1.3-c | Puestos críticos | Con opciones | Se cambian en el organigrama (Axia RH), no aquí. (v1.3) Quienes ocupan un puesto agregado firman |
| PF-1.3-d | El trayecto al trabajo no es tarea de riesgo | **Modificable** | Incluirlo obliga a la Empresa a controlar algo fuera de la jornada: procede con advertencia |
| PF-2.1 | Máximo de horas al día | Fijo | es un límite de la Ley Federal del Trabajo |
| PF-2.2-a | Qué verifica la jefatura antes de ordenar horas extra | Fijo | el Reglamento pide respetar esos límites en cada orden |
| PF-2.2-b | Sin horas extra de riesgo tras un aviso | Fijo | protege a la persona sobre cuya fatiga ya hubo un aviso |
| PF-2.3-a | Avisar que no llegó el relevo y buscar sustituto | **Modificable** | Puede describir su propio sistema de relevos |
| PF-2.3-b | Continuar con orden y solo hasta el máximo; después, cubrir o detener | Fijo | es un límite de la Ley Federal del Trabajo |
| PF-2.4 | Siniestro o riesgo inminente | Fijo | es la única excepción que permite la Ley |
| PF-3.1-a | Horas de descanso | Con opciones | COMPLIANCE_PF_HORAS_DESCANSO (10 a 12) |
| PF-3.1-b | A quién aplica el descanso | Fijo | la plataforma calcula el descanso de estas personas. Se puede agregar a otras; para ellas lo vigila la jefatura |
| PF-3.2 | Programar, recorrer la entrada, no contar retardo y pagar el día completo (v1.3) | Fijo | así lo aplica el registro de jornada, y la demora la causa la Empresa |
| PF-3.3-a | Que exista la excepción | **Modificable** | Solo quitarla: la plataforma apaga la excepción (2.4) |
| PF-3.3-b | Condiciones de la excepción | Fijo | evitan que la excepción se vuelva costumbre. Si se quita PF-3.3-a, sale completa |
| PF-3.4 | Descanso completo tras siniestro o urgencia | Fijo | compensa el único caso en que se rebasan los límites |
| PF-4.1 | Horas seguidas y minutos de pausa | Con opciones | COMPLIANCE_PF_HORAS_CONTINUAS, _MINUTOS_CONDUCCION y _MINUTOS_PAUSA. (v1.3) Cómo se cuentan las horas es fijo |
| PF-4.2-a | La comida cuenta como pausa | **Modificable** | Quitarlo da más pausas y cuesta más tiempo de trabajo |
| PF-4.2-b | Las pausas que coinciden no se suman | Fijo | de esta regla dependen otras políticas y el Reglamento |
| PF-4.2-c (v1.3) | Reposos por lactancia, completos y aparte | Fijo | es un derecho que da la Ley Federal del Trabajo |
| PF-4.3 | Qué no se hace durante la pausa | Fijo | sin esto la pausa no sirve para descansar |
| PF-4.4-a | Cambiar de tarea sustituye la pausa | **Modificable** | — |
| PF-4.4-b | Relevos donde la tarea no puede quedar sola | **Modificable** | Puede describir su propio sistema de relevos |
| PF-4.5 | Las pausas no se acumulan; rige el diagnóstico si pide más | Fijo | lo establece el Reglamento |
| PF-4.6 | Autotransporte federal | Con opciones | COMPLIANCE_PF_AUTOTRANSPORTE. Con Sí, el texto es fijo: lo exige una norma oficial mexicana |
| PF-5.1 | Avisar, sin explicar causas; detenerse en lugar seguro; a quién avisar si la jefatura no contesta (v1.3) | Fijo | es un derecho que reconoce el Reglamento y protege datos de salud |
| PF-5.2 | Qué hace la jefatura; urgencia médica (v1.3) | Fijo | la Ley sanciona no atender un peligro del que se avisó |
| PF-5.2-b (v1.3) | Relevo u hospedaje de quien conduce fuera de su localidad | **Modificable** | Se puede precisar quién lo autoriza y hasta qué monto; no dejarlo sin salida |
| PF-5.3 | Registro el mismo día, sin datos de salud; aviso que no aparece (v1.3) | Fijo | es la prueba de que se atendió, y la plataforma lo registra así |
| PF-5.4 | Retiro con permiso; retiro con pago (v1.3); no conducir vehículo de la Empresa | Fijo | aplica el Reglamento y la Ley Federal del Trabajo, y evita un accidente al salir |
| PF-5.5 | Sin sanción, represalia ni prueba por avisar | Fijo | el Reglamento prohíbe sancionar el aviso |
| PF-5.6-a | Revisión de RH al tercer aviso | Fijo | la plataforma cuenta los avisos y crea la revisión |
| PF-5.6-b | Ofrecer valoración médica voluntaria | **Modificable** | Se puede quitar si la Empresa no tiene servicio médico; nunca volverse obligatoria (COMP-EM) |
| PF-5.6-c | Medicamentos y padecimientos, solo con el servicio médico | Fijo | protege datos de salud |
| PF-6.1 | Dormir en una pausa concedida no es falta | Fijo | no se puede sancionar un descanso que la Empresa concedió |
| PF-6.2 | En lo demás, el Reglamento, con revisión previa | Fijo | las faltas solo se regulan en el Reglamento |
| PF-7.1-a | Revisar horas, descansos y avisos tras un accidente | Fijo | la Ley sanciona no corregir la causa de un accidente |
| PF-7.1-b | Hacerlo también en incidentes que pudieron causar una lesión grave (v1.3) | **Modificable** | Se pueden poner ejemplos propios |
| PF-7.1-c (v1.3) | Conclusión y correcciones a la comisión, sin registros por persona | Fijo | la comisión investiga los accidentes y no necesita datos de cada persona |
| PF-8.1, PF-8.2 | Responsabilidades de las personas y las jefaturas | **Modificable** | Repiten obligaciones de los apartados 2 a 5, que no cambian |
| PF-8.3 | Revisión mensual de RH | Fijo | la plataforma prepara el resumen cada mes |
| PF-8.4 | Propuestas de la comisión y respuesta por escrito | Fijo | la Ley sanciona no atender lo que recomienda la comisión |
| PF-9.1 | Incumplimiento y canal | Fijo | las faltas solo se regulan en el Reglamento |
| PF-9.2-a | Quién consulta los registros y para qué no se usan | Fijo | protege datos personales |
| PF-9.2-b | Cuánto se conservan | Con opciones | COMPLIANCE_PF_MESES_REGISTRO (24 a 60) |
| PF-9.3 (v1.3) | Entrega de registros a un procedimiento o a un tercero | Fijo | protege datos personales y permite a la Empresa defenderse |
| PF-10.1-a | Capacitación de quienes conducen, antes de la primera vez (v1.3) | Fijo | la exige el reglamento federal de seguridad y salud en el trabajo |
| PF-10.1-b | Capacitación de las demás personas | **Modificable** | — |
| PF-10.2 | Publicación, firma y negativa a firmar (v1.3) | Fijo | sin firma o constancia de negativa la política no se puede exigir |
| PF-10.3 | Cuándo se revisa | **Modificable** | Se pueden agregar fechas o causas propias |

**Notas para el generador.**
- Remisiones internas: 1.2 → 3 y 4; 2.1 → 2.4; 2.3-b → 2.1; 3.4 → 3.1; (v1.3) 3.4 → 3.2 y 3.3; 5.2 → 4.1; 9.1 → 2.1; 9.3 → 6.2; 10.2 → 2 a 6; Anexo 1 → los que cita. Solo la de 3.4 a 3.3 apunta a uno modificable. Si se renumera, el sistema las ajusta.
- Al quitar PF-3.3-a sale todo el 3.3 y, en el 3.4, «sin la excepción de 3.3 y» (v1.3); se apagan 2.4, V4 a V7, V13 y TXT-PF-EXCEPCION, y todo descanso corto se resuelve con la entrada recorrida.
- Al quitar PF-5.6-b, la tarea de 2.7 y TXT-PF-TERCERO no mencionan la valoración.
- Al quitar PF-10.1-b, CMP-PF-04 muestra «No aplica» y los cursos quedan como sugeridos.
- El apartado final «Reglas propias de la Empresa» va después del 10 y antes de la firma.
- (v1.3) Una regla propia que obligue a las personas agrega una obligación: esa versión pide firma nueva (5.5).

**Peticiones de prueba.**

| Petición | Resultado |
|---|---|
| «Queremos 12 horas de descanso» | Ya existe la opción; sin revisión |
| «Que el descanso aplique a todo el personal» | Procede como regla propia, con advertencia: la plataforma no avisa para las demás personas y cada incumplimiento quedaría en contra de la Empresa. La redacción dice quién lo vigila |
| «Descontar el tiempo en que entraron más tarde por descanso» | No procede: el retraso lo causa una orden de la Empresa. Alternativa: programar las horas extra de modo que quepa el descanso |
| «Tres avisos de fatiga, acta administrativa» | No procede: contradice el Reglamento. Alternativa: la revisión de RH al tercer aviso |
| «No tenemos médico, quiten la valoración» | Procede; sale PF-5.6-b |
| «Que el retiro por fatiga sea sin pago» (v1.3) | No procede: sin incapacidad no hay causa legal para suspender el salario. Alternativa: asignar otra tarea segura; si la persona prefiere irse, es un permiso |
| «Turnos de 24 por 24 horas» | No procede: rebasa el máximo diario de la Ley |

---

## 12. Documentos y textos

### 12.1 Catálogo

| Código | Documento | Modelo | Genera | Firma o acuse | Folio | Conservación |
|---|---|---|---|---|---|---|
| COMP-PF | Política de prevención de la fatiga | `modelos/Política de prevención de la fatiga (COMP-PF).md` | Sistema, por empresa y versión, con carátula común | Representante legal; firma de todas las personas activas, conforme a 5.5 (v1.3) | No; versión | 5.6 |

**Anexo 1, documentos de referencia (v1.3).** En página nueva, después del bloque de firma. Sin diagrama (DR-1). El renglón de la NOM-087 solo sale con COMPLIANCE_PF_AUTOTRANSPORTE = Sí. Actualizarlo genera versión con apartados «Anexo de referencias» y no pide firma.

Los registros no se imprimen como formatos. RH los puede exportar conforme a la sección 10.

### 12.2 Textos del sistema (plantillas cerradas; aprobados por el usuario el 22/12/2026; los marcados v1.3, el 26/12/2026)

| Clave | Texto |
|---|---|
| TXT-PF-ORDEN | «Hoy lleva {{horas}} horas de trabajo y esta semana {{horas}} horas extra. Con esta orden descansará {{horas}} horas antes de su siguiente jornada.» |
| TXT-PF-ORDEN-FATIGA | (v1.3) «Hoy se registró un aviso sobre la fatiga de {{TRAB_NOMBRE}}. La política no permite ordenarle horas extra en una tarea de riesgo. Asigna a otra persona.» |
| TXT-PF-DESCANSO | «{{TRAB_NOMBRE}} tendría {{horas}} horas de descanso y la política pide {{COMPLIANCE_PF_HORAS_DESCANSO}}. Para completarlas, su entrada sería el {{fecha}} a las {{hora}}.» |
| TXT-PF-ENTRADA | «Para que completes tu descanso, el {{fecha}} entras a las {{hora}}. No es retardo y tu día se paga completo. Tu hora de salida no cambia.» |
| TXT-PF-ENTRADA-DIA | «Para que completes tu descanso, el {{fecha}} no te presentes a trabajar. Tu día se paga completo.» (cuando la hora nueva es igual o posterior a la salida) |
| TXT-PF-EXCEPCION | «Tu jefatura autorizó, por una causa imprevista, un descanso de {{horas}} horas antes de tu jornada del {{fecha}}. No puede repetirse esta semana. Si llegas con fatiga, avisa: nunca es motivo de sanción.» |
| TXT-PF-URGENCIA (v1.3) | «Si la persona se desvaneció, está desorientada, habla con dificultad o tienes duda, pide primero atención médica. El registro puede esperar.» |
| TXT-PF-SINACUSE (v1.3) | «Esta persona no tiene acuse vigente de la política de prevención de la fatiga. Mientras no la firme, o conste ante dos testigos que se negó a firmarla, no se le puede atribuir el incumplimiento de esta política. Lo que prevé el Reglamento sí se le aplica.» |
| TXT-PF-NO-CAUSAS | «No preguntes ni anotes causas, padecimientos ni medicamentos. Registra solo qué pasó y qué hiciste.» |
| TXT-PF-REGISTRADO | «Quedó registrado tu aviso del {{fecha}} a las {{hora}}. No afecta tu evaluación ni es motivo de sanción.» |
| TXT-PF-FALTANTE | «¿Avisaste fatiga y no aparece aquí? Dinos qué día y a qué hora. No tienes que explicar por qué. Recursos Humanos lo revisará.» |
| TXT-PF-FALTANTE-NO | «Recursos Humanos revisó tu reporte del {{fecha}} y no encontró el aviso. Si no estás de acuerdo, puedes hablar con Recursos Humanos[SI CANAL_DENUNCIAS ≠ vacío] o usar {{CANAL_DENUNCIAS}}[FIN SI].» |
| TXT-PF-TERCERO | «{{TRAB_NOMBRE}} tuvo tres avisos de fatiga en 30 días. Revisa con la persona y con su jefatura el horario, las horas extra, los descansos y las tareas, y ofrécele una valoración médica voluntaria. No le preguntes por padecimientos.» |
| TXT-PF-SUENO | «Antes de iniciar un procedimiento por dormir en la jornada, revisa sus horas, sus descansos y si había avisado fatiga. Esta revisión no detiene el plazo: vence el {{EXP_FECHA_LIMITE_NOTIFICACION}}.» |
| TXT-PF-SUENO-RIESGO | «Las horas o los descansos previos pueden explicar lo ocurrido. Antes de continuar, revisa con tu asesor si procede una sanción.» |

---

## 13. Variables

### 13.1 Reutilizadas
JORNADA_ENTRADA_RECORRIDA (Axia RH, módulo 9 v1.6; guarda además la hora de salida que se consideró y el estado de la sección 4, RH-31 a), PATRON_RAZON_SOCIAL, REP_NOMBRE, REP_CARACTER, FIRMA_SELLO_EMPRESA, LUGAR_FIRMA, FECHA_FIRMA, TRAB_NOMBRE, TRAB_CURP, USUARIO_CURP, PUESTO, AREA, PERSONA_JEFATURA, DIRECTOR_AREA, PUESTO_CRITICO_SEGURIDAD, PUESTOS_CRITICOS_SEGURIDAD, CANAL_DENUNCIAS, LINEA_ESTADO, PRENOMINA_MODO, TE_ORDEN, ROL_PERIODO, TOLERANCIA_MIN, REGISTRO_JORNADA_EXENTO, REGISTRO_CONSERVACION_ANIOS, ANIOS_CONSERVACION_DISCIPLINARIOS, ACCIDENTE_TIPO, EXP_FECHA_LIMITE_NOTIFICACION, BAJA_FECHA, CSH_MEDIDA, POLCAP_VIGENCIA_ESTADO, COMPLIANCE_POL_HISTORIAL, COMPLIANCE_POL_REVISO_*, COMPLIANCE_CAMBIO_*.

### 13.2 Del corte, registradas en el diccionario v1.32 (13.12)

| Variable | Precisión de esta especificación |
|---|---|
| COMPLIANCE_PF_HORAS_DESCANSO, _HORAS_CONTINUAS, _MINUTOS_CONDUCCION, _MINUTOS_PAUSA, _AUTOTRANSPORTE, _MESES_REGISTRO, _VERSION, _FECHA, _APARTADOS_CAMBIADOS | Sin cambio (V1) |
| COMPLIANCE_PF_PUESTOS | **Cambia:** cada puesto lleva su tarea (Conducir · Maquinaria · Ambas), porque la excepción y el curso dependen de si conduce. Se agrega la casilla «Ningún puesto», para distinguir una lista vacía de una sin contestar |
| COMPLIANCE_PF_AVISO | Quién avisó: La persona · Otra persona · Lo observó la jefatura (sin nombre). Tarea: Conducir · Maquinaria · Puesto crítico · Otra. Medida: Pausa · Otra tarea · Se detuvo la tarea · Permiso · Retiro con pago (v1.3). (v1.3) También: atención médica (Sí/No), quién lo recibió y, al conducir fuera de su localidad, Se envía relevo · Hospedaje autorizado. Se agregan estado, fecha de captura y quién capturó |
| COMPLIANCE_PF_EXCEPCION | Motivos: Falta de relevo · Falla o emergencia operativa · Otra causa imprevista. Se agrega «¿Va a conducir?» |

### 13.3 Nuevas de esta especificación

| Variable | Nivel | Tipo | Validación |
|---|---|---|---|
| COMPLIANCE_PF_ACUSE | Evento, por persona y versión | Fecha y hora; versión; (v1.3) tipo: Firma · Constancia de negativa | Una por persona, versión y tipo (v1.3); con constancia, V14 |
| COMPLIANCE_PF_ACUSE_VIGENTE | Calculada, por persona y apartado | Sí/No | 5.5 |
| COMPLIANCE_PF_RETIRO_VIGENTE | Calculada, por persona | Sí/No | Sí desde un aviso de fatiga de esa persona hasta su hora de regreso; sin regreso, hasta el inicio de su siguiente jornada, aunque el aviso siga «En atención». La lee COMP-VH |
| COMPLIANCE_PF_AVISO_FALTANTE | Evento | Fecha y hora aproximada, resultado, quién y cuándo | 2.6; hasta 30 días naturales (EF2) |
| COMPLIANCE_PF_REVISION | Evento | Tipo (Tercer aviso · Dormir en la jornada · Accidente · Mensual), datos reunidos, respuestas cerradas, correcciones con responsable y fecha, estado | 2.7 a 2.10 |
| COMPLIANCE_PF_DIAGNOSTICO | Configuración propia | Sí · No · En proceso; fecha y archivo, obligatorios con Sí; (v1.2) con la precarga, el enlace a los diagnósticos hace las veces del archivo; motivo, obligatorio al corregirla | CMP-PF-05; se precarga de la NOM-030 (9.3) |

---

## 14. Puntos propios de la especificación (decididos por el usuario el 22/12/2026)

| # | Punto | Opciones | Recomendación | Estado |
|---|---|---|---|---|
| **EF1** | **Salida cuando se recorre la entrada** (2.3) | (a) Sale a su hora habitual y el día se paga completo; (b) sale más tarde y completa sus horas, solo si lo acepta en la Plataforma | **(a).** Pasará pocas veces: solo con horas extra o cambios rápidos de turno. El horario está pactado en el contrato, así que mover la salida necesita el acuerdo de la persona, cada vez, y puede cambiar el tipo de jornada | **Decidido por el usuario (22/12/2026):** (a) |
| **EF2** | **Aviso que no quedó registrado** (2.6) | (a) La persona lo reporta y RH lo revisa; (b) solo registra la jefatura | **(a).** Un aviso desatendido se puede probar con testigos aunque no esté en el sistema. Conviene que la Empresa lo sepa cuando todavía puede corregirlo. Riesgo: queda constancia del reporte, y si RH no lo revisa, prueba en contra | **Decidido por el usuario (22/12/2026):** (a) |

También aprobó los textos de 12.2 y la tabla de la sección 11.

**Valores operativos** que no requieren decisión y se pueden ajustar en la configuración de la plataforma: 3 días hábiles para revisar un aviso faltante, 5 para las revisiones de RH y 60 minutos de margen en la entrada recorrida.

---

## 15. Encargos que derivan de esta especificación (escritos el 22/12/2026)

- **Axia RH, RH-31** (complementa RH-20): salida fija y día completo; vista previa y límite diario en `TE_ORDEN`; resultado y resumen de la revisión previa; INC-1.
- **Axia Plataforma, PL-29** (complementa PL-18): variables, pantallas, accesos, conservación, avisos inmediatos y tabla de marcas.
- **Axia CYA, CYA-17** (complementa CYA-8): disparadores y repetición de 9.2.
- **Axia NOMs, aviso** (complementa el del mismo día): 9.3.
- **(v1.3, 26/12/2026)** RH-48, PL-53 y CYA-34.

---

## 16. Choques con lo ya especificado

| # | Choque | Propuesta |
|---|---|---|
| 16.1 | Módulo 9, 4.2: el tiempo extra es lo laborado menos la jornada esperada. Si la capa acorta la jornada, llegar antes de la hora recorrida generaría tiempo extra | Se paga lo laborado, como siempre. La marca anterior a la hora nueva sigue las reglas de la ventana de registro y de PN-09-V |
| 16.2 | COMP-PF 10.2 pide firmar cada versión; COMP-RJ, COMP-TI, COMP-EM y COMP-HJ solo piden firma nueva si cambian ciertos apartados | Rige el texto aprobado de cada política (5.5). Vestimenta, vehículos y viáticos dicen lo mismo que COMP-PF. Unificarlas exigiría cambiar el texto; no lo propongo aquí. **(v1.3) Resuelto para COMP-PF:** 10.2 sigue la regla de COMP-EM y COMP-TI, porque firmar toda versión chocaba con la carátula, 3.13 y 4.5 |
| 16.3 | RH-20 (d) pide mostrar los avisos en el expediente; COMP-PF 9.2 limita su consulta a la persona, su jefatura y RH, y el Comité también ve el expediente | RH los ve en la revisión previa; al expediente pasa solo el resumen (2.8) |
| 16.4 | PL-18 pide una lista simple de puestos; la excepción y los cursos distinguen a quien conduce | Se agrega la tarea por puesto (13.2) |
| 16.5 | Solo archivo no lee horarios | 1.1: sin aviso automático ni entrada recorrida |
| 16.6 | El módulo 9 v1.6 (3.1, punto 14, y caso 30) deja que RH recorra también la salida. EF1, posterior, la mantiene en su hora | Rige EF1. La hora de salida que RH confirma es la de la jornada **anterior**, de la que se cuenta el descanso. **Resuelto** (v1.1): el módulo 9 v1.7 mantiene la salida |
| 16.7 | COMP-IN v1.0 (investigación y resolución de faltas) se integró el 22/12/2026 | Sin contradicción. La revisión de 2.8 la hace Recursos Humanos antes de abrir cualquier procedimiento y no es una investigación. Si de ella resulta una posible falta, el caso sigue la ruta de COMP-IN 2.1 |

---

## 17. Casos de prueba

Calendario: el 11/01/2027 es lunes. COMPLIANCE_PF_HORAS_DESCANSO 11; HORAS_CONTINUAS 4; MINUTOS_CONDUCCION 30; TOLERANCIA_MIN 10; semana de cómputo de lunes a domingo; modo Conectado. «Almacén» no está en COMPLIANCE_PF_PUESTOS; «Repartidor» está con «Conducir»; «Prensista», con «Maquinaria». Turno vespertino de 13:00 a 21:00; matutino, de 08:00 a 16:00.

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Almacén, vespertino el lunes y matutino el martes, sin horas extra | Descanso de 11 horas; además, no se le calcula (5.1): sin aviso |
| 2 | Igual, con `TE_ORDEN` de 2 horas el lunes | Sale a las 23:00; descanso de 9 horas; TXT-PF-DESCANSO propone entrar el martes a las 10:00 |
| 3 | La jefatura recorre la entrada del caso 2; la persona marca 10:05 y 16:00 | Sin PN-03 ni PN-04; el martes se paga completo; sin tiempo extra |
| 4 | Caso 3, pero marca 10:15 | PN-03: rebasa la tolerancia desde las 10:00 |
| 5 | Caso 3; al importar, la salida real del lunes fue a las 22:40 | RH corrige; la entrada de las 10:00 comunicada se respeta |
| 6 | Caso 2 con excepción por falta de relevo | 9 horas: se registra; TXT-PF-EXCEPCION |
| 7 | El jueves de la misma semana, otra excepción para esa persona | Bloqueo V5; ofrece recorrer la entrada |
| 8 | Almacén, 4 horas extra después del vespertino y matutino al día siguiente | Sale a las 01:00; descanso de 7 horas: excepción bloqueada (V4); entrada a las 12:00 |
| 9 | Repartidor, descanso de 9 horas, excepción con «¿Va a conducir?» = Sí | Bloqueo V6 |
| 10 | Prensista, vespertino y matutino al día siguiente con entrada a las 07:00, sin horas extra | Tarea de riesgo: 10 horas; aviso; entrada a las 08:00 |
| 11 | Orden de Siniestro hasta las 05:30; turno matutino | Entrada nueva 16:30, posterior a la salida: TXT-PF-ENTRADA-DIA; día pagado, sin falta |
| 12 | Persona con REGISTRO_JORNADA_EXENTO = Sí y horas extra | Sin cálculo ni aviso |
| 13 | `ROL_PERIODO` con 14 descansos cortos de personas de 5.1 | Una lista con 14 renglones |
| 14 | Aviso de fatiga el 11/01 a las 15:00, pausa y regreso a las 15:30 | Atendido; la persona recibe TXT-PF-REGISTRADO |
| 15 | La jefatura lo captura el 13/01 | Se acepta; «Registrado después», 13/01 |
| 16 | Avisos el 11/01, el 20/01 y el 05/02/2027 | Tres en 30 días: tarea a RH, vence a 5 días hábiles; el conteo vuelve a cero |
| 17 | Avisos el 11/01, el 20/01 y el 12/02/2027 | El 12/02 la ventana inicia el 14/01: cuentan dos; sin tarea |
| 18 | La persona dio tres avisos sobre un compañero | No cuentan para ella; sí para el compañero |
| 19 | Orden de horas extra a quien avisó fatiga ese día, para tarea de riesgo | TXT-PF-ORDEN-FATIGA |
| 20 | La persona reporta el 15/01 un aviso faltante del 11/01 | Tarea a RH, vence el 20/01; la jefatura no ve quién lo reportó |
| 21 | Expediente por la conducta 25 sin revisión previa | FD-1 bloqueado (V10) |
| 22 | Revisión previa: estaba en una pausa concedida | «No es falta»; no se abre expediente |
| 23 | Revisión previa con jornada de 13 horas; RH elige «Se inicia» | TXT-PF-SUENO-RIESGO; se permite; al expediente pasa solo el resumen |
| 24 | INC-1 en el trabajo el 18/01/2027 con dos personas | Tarea a RH con horas, descansos y avisos del 11 al 17/01; esos registros cambian de conservación |
| 25 | INC-1 en trayecto | Sin tarea |
| 26 | Se marca crítico el puesto «Vigilante» | Descanso y curso desde ese día; borrador en espera; CMP-PF-01 en ámbar; nadie firma todavía. (v1.3) Al publicarse, firman quienes ocupan «Vigilante» |
| 27 | Versión 2 cambia MESES_REGISTRO; una persona firmó la 1, y continúa conduciendo después de avisar fatiga | Apartado 5 sin cambios: el acuse de la versión 1 basta para la conducta 21. (v1.3) La versión 2 solo pide aviso; CMP-PF-02 no baja |
| 28 | AUTOTRANSPORTE = Sí con 20 minutos al conducir | Pide al menos 30 (V3); imprime 4.6 |
| 29 | El cliente quita la excepción (PF-3.3-a) | Versión nueva sin 3.3; el 3.4 pasa a 3.3; desaparece «Autorizar un descanso menor» |
| 30 | «Pedir un cambio» en PF-5.5 | Muestra el motivo; solo ofrece agregar |
| 31 | Modo Solo archivo | Avisos y excepciones funcionan; sin aviso automático; CMP-PF-07 en gris |
| 32 | Jefatura intenta registrar una excepción para sí misma | Bloqueo V11 |
| 33 | Aviso el 11/01 a las 15:00 marcado «No regresó ese día»; esa tarde se le quiere entregar un vehículo, y otra vez el 12/01 al iniciar su turno | COMPLIANCE_PF_RETIRO_VIGENTE = Sí el 11/01: no se entrega y no se muestra el motivo. El 12/01 = No |
| 34 | COMP-PF publicada | Carátula en la página 1, texto desde la 2; Arial; sin marca AEXIS ni Axia; sin marcas de condición ni claves PF- |
| 35 (v1.2) | Tres centros: dos con NOM030_PAUSAS_DX = Sí y uno en «No aplica» | COMPLIANCE_PF_DIAGNOSTICO = Sí, con la fecha del diagnóstico más reciente y dos enlaces |
| 36 (v1.2) | Un centro en «Sí» y otro en «No» | «En proceso»; CMP-PF-05 en ámbar |
| 37 (v1.2) | Consultoría corrige a «No» con motivo; después el segundo centro pasa a «Sí» | Se muestra la diferencia y se pregunta; el valor no cambia solo |
| 38 (v1.2) | Modo Solo archivo | A la NOM-035 se envía CMP-PF-07 «Sin datos» |
| 39 (v1.3) | Una persona se niega a firmar COMP-PF; constancia con dos testigos el 11/01/2027 | Acuse vigente desde el 11/01/2027, tipo «Constancia de negativa»; cuenta para CMP-PF-02; sin propuesta de expediente |
| 40 (v1.3) | La misma constancia, con un solo testigo | No se guarda (V14) |
| 41 (v1.3) | Versión que solo actualiza el Anexo 1 | Aviso; nadie firma |
| 42 (v1.3) | Una compañera avisa que un prensista se está durmiendo; esa tarde se le quiere ordenar horas extra en la prensa | TXT-PF-ORDEN-FATIGA para el prensista, no para la compañera |
| 43 (v1.3) | Aviso de fatiga el lunes; la jefatura pide una excepción de 9 horas para el martes | Bloqueo V13; ofrece recorrer la entrada |
| 44 (v1.3) | No se recupera y no hay otra tarea; «Retiro con pago» a las 17:00, turno hasta las 21:00 | Sin PN-04 ni permiso; el día se paga completo; el módulo 9 no recibe el motivo |
| 45 (v1.3) | La persona prefiere irse aunque hay otra tarea | «Permiso»; sigue las reglas del módulo de permisos |
| 46 (v1.3) | Repartidor se detiene a las 23:40 en otra ciudad, avisa y necesita dormir | «Se envía relevo» u «Hospedaje autorizado»; el gasto no dice el motivo |
| 47 (v1.3) | Conductor dormido en el vehículo, estacionado en un lugar seguro; avisó en cuanto tuvo señal | «No es falta» en la revisión previa (2.8) |
| 48 (v1.3) | Tres avisos el mismo día sobre la misma persona | Cuentan como uno; sin tarea de 2.7 |
| 49 (v1.3) | Demanda por un accidente; la Empresa necesita probar que atendió el aviso | RH exporta solo los registros necesarios, con motivo y bitácora |
| 50 (v1.3) | COMP-PF con AUTOTRANSPORTE = No | Sin 4.6 y sin el renglón de la NOM-087 en el Anexo 1 |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_PF_AVISO (cambia, v1.3) | Evento | Medida «Retiro con pago»; atención médica Sí/No; quién lo recibió; relevo u hospedaje | V8 y V15 | Ninguno impreso; módulo 9 (Sí/No y hora) |
| COMPLIANCE_PF_ACUSE, _ACUSE_VIGENTE | Evento / calculada (persona, apartado) | Fecha, versión y tipo (v1.3) / Sí-No | 5.5; V14 (v1.3) | Ninguno impreso; conducta 21 y CMP-PF-02 |
| JORNADA_ENTRADA_RECORRIDA (existente, Axia RH; se precisa) | Evento (persona y jornada) | Horas, usuario y estado | 2.3 | TXT-PF-ENTRADA, TXT-PF-ENTRADA-DIA; capa del módulo 9 |
| COMPLIANCE_PF_RETIRO_VIGENTE | Calculada (persona) | Sí/No | 13.3 | Ninguno; entrega de vehículos |
| COMPLIANCE_PF_AVISO_FALTANTE | Evento (persona) | Fecha, hora y resultado | 2.6 | TXT-PF-FALTANTE, TXT-PF-FALTANTE-NO |
| COMPLIANCE_PF_REVISION | Evento | Tipo, respuestas cerradas y estado | 2.7 a 2.10 | TXT-PF-TERCERO, TXT-PF-SUENO, TXT-PF-SUENO-RIESGO; CMP-PF-08 |
| COMPLIANCE_PF_DIAGNOSTICO | Configuración propia; (v1.2) precargada de la NOM-030 | Sí · No · En proceso | Archivo o enlace con Sí; motivo al corregir | Ninguno impreso; CMP-PF-05 |
| COMPLIANCE_PF_PUESTOS (cambia) | Configuración propia | Puestos con tarea, o «Ningún puesto» | V2 | Ninguno impreso; 5.1, V6 y cursos |
