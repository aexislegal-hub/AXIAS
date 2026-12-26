# AXIA COMPLIANCE — POLÍTICA DE REGISTRO DE JORNADA

**Especificación para programación v1.7** · 26/12/2026 (v1.6 y v1.5, 23/12/2026; v1.4, v1.3 y v1.2, 22/12/2026; v1.1, 21/12/2026; v1.0, 19/12/2026) · Hilo 5 de Axia Compliance (registro de jornada)

**Estado.** El usuario aprobó en revisión final el modelo maestro (corte 4, 18/12/2026; PR 21 y PR 36): `modelos/Política de registro de jornada (COMP-RJ).md` v1.0 (v1.1 desde el 21/12/2026, sin efecto en esta especificación). Esta especificación sale de ese modelo. El usuario la aprobó el 19/12/2026, con los puntos propios ER1 a ER6 (sección 13) y los textos de 11.2 y 11.3, todos con la recomendación. La redactó el hilo 5 y se integró en `axia-compliance/especificaciones/` ese mismo día, con autorización del Cerebro.

**Cambios de la v1.7 (26/12/2026, Nota de Cerebro; revisión final del usuario, aprobada el 26/12/2026; PR 205).** Van marcados «(v1.7)». COMP-RJ v1.3: negativa a firmar (2.1, 5.1); pregunta por escrito si la Plataforma no lleva la jornada (1.1); registros que no cuentan mientras el Reglamento con la ventana no esté depositado (5.2, V10); texto que cambia con REGISTRO_BIOMETRICO y REPSE_EMPRESA, y ya no con la primera exención (2.1); presión para responder (2.2); hora real y siniestro (2.2); accesos (10); bloque de firma y documentos de referencia (11.1); casos 30 a 39; tabla de marcas (17). Los textos de 11.2 y 11.3 no cambian. Pide firma nueva por los apartados 3, 4 y 5. Sin variables nuevas. Análisis: `cortes/Corte - Revisión final de la política de registro de jornada.md`.

**Cambios de la v1.6 (23/12/2026, Nota de Cerebro; respuesta de Axia RH a RH-33 a RH-36).** Va marcado «(v1.6)»: Axia RH avisa cada cambio de REGISTRO_GEOLOC y el sistema prepara la versión nueva (2.1 y 9.1); caso 29. Ningún texto cambia.

**Cambios de la v1.5 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario).** Van marcados «(v1.5)». COMP-RJ v1.2, 8: la ubicación se imprime solo con REGISTRO_GEOLOC = Sí (Axia RH), con la aclaración de los días en casa. El uso del teléfono personal se rige por COMP-TI 7.6.

**Cambios de la v1.3 (22/12/2026, Nota de Cerebro; carátula de las políticas, aprobada por el usuario).** Van marcados «(carátula)». La fecha de vigencia se captura antes de la firma y la publicación ya no la escribe; paso «Revisada» antes de firmar. Reglas y formato: `modelos/Carátula de las políticas.md`. Variables: PL-19.

**Cambios de la v1.2 (22/12/2026, Nota de Cerebro; dos encargos de Axia RH del 22/12/2026).** Aplican decisiones del usuario de ese día (J7) y van marcados «(v1.2)». El texto de COMP-RJ no cambia.

| Sección | Cambio |
|---|---|
| 8 (CMP-RJ-07) | La fecha del registro electrónico se muestra por centro de trabajo, con CENTRO_PLANTILLA_NUM, y se agrega el aviso de recomendación por el total de la Empresa |
| 8 (CMP-RJ-03) | La obligación de capacitar se toma de la fecha del centro de cada persona. El indicador no cambia |
| 9.1 y 12.1 | Se leen CENTRO_PLANTILLA_NUM y REGISTRO_ELECTRONICO_RECOMENDADO_FECHA; se deja de leer PLANTILLA_NUM |
| Casos 22 y 26 a 28 | Caso 22 ajustado y tres nuevos |

**Cambios de la v1.1 (21/12/2026, Nota de Cerebro; encargo de Axia RH del 19/12/2026, RH-13 y RH-18 atendidos).** Van marcados «(v1.1)». El usuario aprobó los textos del sistema en su revisión final el 21/12/2026.

| Sección | Cambio |
|---|---|
| Fuente normativa, 1.3, 5.3, 15.2 y casos 6 y 11 | El plazo de la Disposición Sexta se programa en **días hábiles**: PLAZO_ACLARACION_STPS_DIAS (15). La regla de 15.2 deja de ser transitoria |
| 2.1, 3.1, 6 (V1 y V9) y caso 25 | COMPLIANCE_RJ_VENTANA_MIN se bloquea con RIT_VENTANA_REGISTRO = Sí; cambiarla exige una versión nueva del RIT |
| 2.2 y 11.2 | Sin cambio en la pregunta ni en sus respuestas: el usuario retiró el ajuste sobre uniforme y equipo de protección (J6, 21/12/2026) |
| 2.3, 6 (V4), 9.1 y caso 15 | Puesto elegible para la exención: CLASIFICACION = Confianza o PUESTO_MANDO = Sí; la exención excluye también PN-04 |
| 1.3 y 15 | Dependencias de RH-13 atendidas; C9 y C11 resueltas en el RIT |

**Cambios de la v1.4 (22/12/2026, Nota de Cerebro; aprobada por el usuario el mismo día, PR 151).** Sección 17, nueva: qué puede cambiar cada cliente, conforme a la regla común de cambios del cliente. Variable nueva para que el sistema aplique lo que se cambie. Los textos de la política no cambian.

**Qué cubre y qué no.**
- **Cubre** lo que es propio de Axia Compliance:
  - la configuración, generación, publicación, firma y revisión de COMP-RJ;
  - las reglas y los textos de la confirmación de registros fuera de la ventana (COMP-RJ 5), el recordatorio y el paso a la conducta 21;
  - la comunicación de exención del registro (J5) y sus reglas;
  - el tablero de cumplimiento de la categoría «Registro de jornada»;
  - las integraciones con Axia RH, Axia CYA y Axia Plataforma.
- **No cubre:**
  - la importación del checador, la jornada esperada, el cálculo del tiempo laborado y del tiempo extra, las incidencias PN-01 a PN-18, las aclaraciones y correcciones ni la prenómina: los hace el **módulo 9 de Axia RH**. Esta especificación le dice qué reglas aplicar (RH-13 c, d, e, g, h, i) y qué textos mostrar;
  - el sistema designado, la ubicación y los biométricos: los resuelven el contrato (6.5), el Anexo 3 y el aviso de privacidad (Axia RH);
  - el uso del teléfono personal: COMP-TI, 7.6 (v1.5);
  - el horario flexible: COMP-TF (22/12/2026; antes, COMP-HJ) su especificación, 9.1 (la ventana se mide contra el horario del día que entrega esa especificación al módulo 9).
- **Precedencia.**
  - Accesos, perfiles, firma, bitácora y conservación: mandan las especificaciones de Axia Plataforma.
  - Cómputo de la jornada, incidencias y prenómina: manda el módulo 9 de Axia RH.
  - Procedimiento, estados, plazos, validaciones y textos de esta política: manda esta.
  - Si chocan, el programador no elige: reporta a AEXIS. Los choques conocidos están en la sección 15.

**Fuente normativa** (verificada en el corte; [PV] = por verificar).
- LFT: arts. 33, 58, 65 a 68, 132, fr. XXXIV (DOF 01/05/2026), 784, 804, fr. III, 994, fr. IV Bis, y transitorio quinto del decreto (cotejo literal el 26/12/2026; última reforma, DOF 14/05/2026).
- Disposiciones de carácter general que determinan el ámbito de aplicación y excepción del Registro Electrónico de la Jornada Laboral (STPS, DOF 16/12/2026): Cuarta, Quinta (fr. XV), Sexta, Séptima, Octava, Novena, Décima Primera y transitorio segundo. Si los «15 días» de la Sexta son naturales o hábiles: [PV]; (v1.1) se programan **hábiles** (PLAZO_ACLARACION_STPS_DIAS, Axia RH), que es la lectura que da más plazo: si la STPS los leyera en hábiles, un plazo en naturales quedaría corto y el «Conforme» sería impugnable.
- RIT de Axia RH: arts. 4, 9, 10, 13, 17, 18, 43, 52, 74 y Anexo C (conductas 3, 5, 21 y 45).
- Módulo 9 de Axia RH v1.2.

---

## 0. Convenciones

- **Variables.**
  - Nombres canónicos del diccionario único. Las del corte (VIII) están pedidas en PL-11 y RH-13; las nuevas de esta especificación, en 12.3. Mientras no se registren, se programan con el nombre propuesto y el motor resuelve el alias.
  - Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`. Las marcas y las notas entre corchetes de los modelos nunca se imprimen.
- **Días.** «Días hábiles» son los de la Empresa (notificaciones v1.2, 7.2). «Días naturales» no descuentan nada. Las fechas límite no se recorren, salvo que se diga lo contrario.
- **Hora de entrada y hora de salida del día.** Las que el módulo 9 tiene como jornada esperada de la persona ese día (módulo 9, 3.1), incluidas la reasignación MOD-5, el rol y el horario flexible vigente (COMP-TF; antes del 22/12/2026, COMP-HJ).
- **Ventana.** De la hora de entrada menos COMPLIANCE_RJ_VENTANA_MIN a la hora de entrada; y de la hora de salida a la hora de salida más COMPLIANCE_RJ_VENTANA_MIN. Solo existe con RIT_VENTANA_REGISTRO = Sí; con No, la ventana mide 0 minutos.
- **Registro fuera del horario.** Marca de entrada anterior al inicio de la ventana, o marca de salida posterior a su fin, sin TE_ORDEN que cubra ese tiempo.
- **Jefatura.** PERSONA_JEFATURA de la persona en la fecha del registro. **RH:** usuario con perfil de Recursos Humanos de la Empresa.
- **Arial** en todos los documentos. Ningún documento que recibe la Empresa lleva marca AEXIS ni Axia.

---

## 1. Arquitectura

### 1.1 Activación

| Condición | Qué se genera |
|---|---|
| LINEA_ESTADO de Axia Compliance = Activa y PRENOMINA_MODO = Conectado | COMP-RJ; confirmaciones y recordatorios (2.2); comunicación de exención (2.3); tablero (8) |
| LINEA_ESTADO = Activa y PRENOMINA_MODO = Solo archivo o vacío | COMP-RJ y su acuse; exención (2.3); tablero. **Sin** confirmaciones ni conteo automáticos para la conducta 21, porque el modo Solo archivo no tiene efectos en otros módulos (módulo 9, 10). (v1.7) Recursos Humanos pregunta por escrito con TXT-RJ-PREGUNTA y la fecha límite, y carga la respuesta firmada como soporte de la corrección. Si abre un expediente, lo hace a mano, con las respuestas y las reglas de 5.2 |
| LINEA_ESTADO ≠ Activa | Nada de este bloque. El módulo 9 sigue igual que hoy (PN-09 sin confirmación) |

### 1.2 Bloques

1. **Implantación** (por empresa, una vez y en cada versión): configuración, generación, publicación, acuse y capacitación (2.1; pantalla 3.1).
2. **Registros fuera del horario** (por persona y registro): pregunta, respuesta, explicación de la jefatura, corrección de RH, recordatorio y expediente sugerido (2.2; pantallas 3.2 a 3.4).
3. **Exención** (por persona): comunicación escrita y acuse (2.3).
4. **Cumplimiento:** tablero de la categoría y alertas (7 y 8).

### 1.3 Dependencias

| Necesita | De | Si no está |
|---|---|---|
| Párrafo nuevo del art. 9 del RIT depositado | Axia RH (RH-13 a y b; (v1.1) atendido el 19/12/2026, rige desde el depósito de cada cliente) | RIT_VENTANA_REGISTRO = No: COMP-RJ imprime el texto sin ventana y la ventana mide 0 (0) |
| Cómputo desde la hora pactada dentro de la ventana | Axia RH, módulo 9 (RH-13 c; (v1.1) atendido) | Igual que la fila anterior |
| Subtipo «Registro fuera de la ventana» (PN-09-V) con la pregunta | Axia RH, módulo 9 (RH-13 d; (v1.1) atendido); Axia Plataforma (PL-11 b) | No hay confirmaciones: PN-09 sigue su flujo actual. El tablero muestra CMP-RJ-05 en gris |
| Plazo de aclaración de 15 días desde el registro (C11) | Axia RH (RH-13 g; (v1.1) atendido: PLAZO_ACLARACION_STPS_DIAS) | Regla de 15.2 |
| REGISTRO_JORNADA_EXENTO y salvedad del art. 13 | Axia RH (RH-13 i; (v1.1) atendido) | No se ofrece la exención (2.3); todos registran |
| Registro de políticas y acuses (art. 4) | Axia RH (RH-13 j) | El tablero calcula el porcentaje de firmas por su cuenta (CMP-RJ-02) |
| Firma electrónica con código | Axia Plataforma | Firma autógrafa con escaneo cargado |
| Constancias de capacitación | Axia CYA (CYA-4) | Captura de la fecha con evidencia cargada |

---

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Configuración: COMPLIANCE_RJ_VENTANA_MIN (15 por omisión) y COMPLIANCE_RJ_REGISTROS_EXPEDIENTE (3 por omisión). Lee de Axia RH SISTEMA_REGISTRO_NOMBRE, CHECADOR_REGISTRA_COMIDA, RIT_VENTANA_REGISTRO y CANAL_DENUNCIAS. (v1.1) Con RIT_VENTANA_REGISTRO = Sí, COMPLIANCE_RJ_VENTANA_MIN está bloqueada (V9) | Consultoría AEXIS con el Administrador de la Empresa | Variables con fecha y usuario |
| 2 | Generación de COMP-RJ en Borrador | Sistema | Documento en Borrador |
| 3 | Captura de la fecha de vigencia (COMPLIANCE_RJ_FECHA), con el resumen del cambio desde la versión 2; revisión («Revisada») y firma de la Empresa (representante legal) (carátula) | Administrador de la Empresa; firma REP_NOMBRE | COMPLIANCE_POL_REVISO_NOMBRE, _PUESTO y _FECHA; estado Firmada por la Empresa |
| 4 | Publicación en el portal de todas las Personas Trabajadoras activas | Sistema | Estado Publicada |
| 5 | Acuse con firma de todas las personas activas (J4), incluidas las exentas y las jefaturas | Cada persona en su portal | COMPLIANCE_RJ_ACUSE por persona y versión: firma o constancia de negativa (v1.7) |
| 6 | Capacitación (CYA-4): curso para todas; módulo adicional para jefaturas | Axia CYA | Constancia por persona |

- **Altas nuevas:** COMP-RJ llega como pendiente de firma con el paquete de bienvenida.
- **Negativa a firmar (v1.7; COMP-RJ 9.1).** Recursos Humanos la registra con fecha y dos testigos, con el bloque común de negativa de Axia RH (RIT, 4.6); el documento queda a disposición de la persona en su portal. El acuse de esa versión se guarda con forma «Constancia de negativa» y vale desde su fecha, nunca hacia atrás (5.1). No genera falta por sí sola. Si la persona firma después, se conservan las dos constancias y rige la primera fecha.
- **Versión nueva:** un cambio de configuración que cambie el texto impreso genera un Borrador de versión nueva (COMPLIANCE_RJ_VERSION + 1). El sistema guarda qué apartados cambiaron (COMPLIANCE_RJ_APARTADOS_CAMBIADOS) para 5.1. **Cambio de RIT_VENTANA_REGISTRO** (de No a Sí, al depositarse el RIT reformado; o de Sí a No, v1.7): genera el Borrador en automático y avisa a Consultoría AEXIS y al Administrador.
- **Cambio de CHECADOR_REGISTRA_COMIDA o de SISTEMA_REGISTRO_NOMBRE:** versión nueva (cambian 2.1 o 2.2).
- **Cambio de REGISTRO_GEOLOC (v1.6):** con el evento de Axia RH, y si COMP-RJ está publicada, se genera el Borrador en automático (cambia el apartado 8) y se avisa a Consultoría AEXIS y al Administrador, junto con el de COMP-TI. No pide firma nueva (ER1). Si pasa a Sí, el aviso dice: «Publica esta versión antes de empezar a registrar la ubicación.»
- **Cambio de REGISTRO_BIOMETRICO o de REPSE_EMPRESA (v1.7):** mismo trato, porque cambian 6.2, 8.1 y el Anexo 1, o 2.3. No pide firma nueva: el Reglamento ya impone esas reglas. Si REGISTRO_BIOMETRICO pasa a Sí, el aviso dice: «Publica esta versión antes de empezar a usar datos biométricos.» REPSE_EMPRESA se calcula por fecha: si pasa a No por una renovación en trámite, no se genera versión hasta que venza ese estado.
- **Exenciones (v1.7):** marcar o revocar REGISTRO_JORNADA_EXENTO ya no cambia el texto (COMP-RJ 1.2 se imprime siempre) ni genera versión.

### 2.2 Registro fuera del horario (COMP-RJ 5)

Solo con PRENOMINA_MODO = Conectado y el subtipo de RH-13 d programado.

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Al clasificar la importación, el módulo 9 detecta un registro fuera del horario y crea el subtipo «Registro fuera de la ventana» de PN-09 (PN-09-V) | Módulo 9 | Incidencia con fecha, marca, hora de entrada o salida del día y minutos fuera |
| 2 | La pregunta aparece en «Mis registros» de la persona, agrupada por periodo (ER3), con TXT-RJ-PREGUNTA por cada registro y las respuestas «Sí, laboré desde esa hora» / «No, inicié labores a la hora de mi turno» (o «terminé a la hora de mi turno» en la salida) | Sistema | COMPLIANCE_RJ_CONFIRMACION en estado Pendiente; fecha límite (5.3) |
| 3a | **Respuesta «No»:** RH puede corregir con tipo «permanencia sin labor acreditada» y la respuesta como soporte, sin borrar la marca (módulo 9, 7.3). La persona recibe un recordatorio con TXT-RJ-RECORDATORIO, salvo que se active el paso 5 | Persona; RH | Respuesta firmada con código (no repudio, Disposición Novena) |
| 3b | **Respuesta «Sí»:** el tiempo se paga. La jefatura recibe la tarea de explicar por qué se laboró sin orden (TXT-RJ-JEFATURA). El módulo 9 sigue el flujo de PN-09 y propone la conducta 5 a quien omitió la orden | Persona; jefatura | Respuesta firmada; explicación de la jefatura |
| 3c | **Sin respuesta al vencer el plazo:** se trata como laborado; sigue PN-09 y se paga. La falta de respuesta no es falta | Sistema | Estado Sin respuesta |
| 4 | Si el periodo llega a «Validado» con preguntas pendientes, se exporta con el tiempo como laborado. Una respuesta «No» posterior no se descuenta en automático: sigue la vía de pago en exceso del art. 28 del RIT (módulo 9, 7.3) | Módulo 9 | Ajuste en el periodo siguiente |
| 5 | **Conducta 21:** si la persona acumula COMPLIANCE_RJ_REGISTROS_EXPEDIENTE respuestas «No» en 30 días naturales (5.2) y tiene acuse vigente, el sistema genera un expediente sugerido por la conducta 21 en lugar del recordatorio | Sistema; RH decide si lo abre | Expediente sugerido con los registros y respuestas como soporte |

- **Presión para responder (v1.7; COMP-RJ 4.2 y 4.5).** La pantalla de la pregunta muestra el enlace a CANAL_DENUNCIAS. Nadie responde a nombre de la persona. Si una aclaración posterior acredita que sí laboró, la respuesta «No» deja de contar para 5.2 y el expediente sugerido que la use se marca para revisión de Recursos Humanos.
- **Siniestro (v1.7; COMP-RJ 3.4).** El tiempo cubierto por una TE_ORDEN de tipo «Siniestro», aunque se capture después, no genera pregunta o anula la que exista (4.1).
- La respuesta nunca se puede cambiar después de enviada; la persona conserva su aclaración del art. 13 del RIT (TXT-RJ-PREGUNTA lo dice).
- La pregunta no se crea si existe TE_ORDEN que cubra el tiempo, si el día tiene PN-05 (trabajo en vacaciones, incapacidad, suspensión o licencia) o PN-07 (falla del checador), ni para personas con REGISTRO_JORNADA_EXENTO = Sí.
- La jefatura no ve las respuestas «No» ni su conteo; solo ve las «Sí» que debe explicar (ER4).

### 2.3 Exención del registro (J5; COMP-RJ 1.2)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | RH marca REGISTRO_JORNADA_EXENTO = Sí en el alta de la persona | RH | Fecha y usuario |
| 2 | Validación V4 (puesto elegible) y advertencia TXT-RJ-EXENCION-RIESGO, que RH debe aceptar | Sistema | Aceptación con fecha y usuario |
| 3 | Se genera la comunicación COMP-RX (11.1, ER2) y se pone a disposición en el portal de la persona para su firma | Sistema | Documento en estado Por firmar |
| 4 | Firma de la persona. La exención surte efectos desde la fecha de firma; antes, la persona sigue registrando | Persona | COMP-RX firmado |
| 5 | Desde la firma, el módulo 9 no genera PN-01 a PN-04 por falta de registro para esa persona (RH-13 i; PN-04, v1.1) | Módulo 9 | — |
| 6 | **Revocación:** RH cambia a No; se genera COMP-RX en su variante de revocación, con efectos desde el día hábil siguiente a su puesta a disposición | RH; sistema | COMP-RX de revocación |

- La persona exenta que registra por su cuenta («salvo que decidan hacerlo») ve sus registros como cualquier otra, pero no recibe preguntas ni recordatorios y no se le cuenta para la conducta 21 ni la conducta 3.
- Si la persona cambia a un puesto no elegible (V4), el sistema alerta a RH para revocar la exención.

---

## 3. Pantallas

### 3.1 «Registro de jornada» (implantación; Consultoría AEXIS y Administrador de la Empresa)
Configuración de 2.1, paso 1; estado del documento y de su versión; vista previa con lo que activa cada valor; estado de RIT_VENTANA_REGISTRO con el texto «El Reglamento con la ventana de registro no está depositado: la política se imprime sin ventana» cuando es No. (v1.1) Cuando es Sí, el campo de la ventana aparece bloqueado con TXT-RJ-VENTANA.

### 3.2 «Mis registros» (portal de la Persona Trabajadora; pantalla del módulo 9)
Se agrega la sección «Registros por confirmar» con las preguntas del periodo (2.2, paso 2), su fecha límite y el historial de respuestas. Para personas exentas, la leyenda TXT-RJ-EXENTA.

### 3.3 «Registros fuera del horario» (jefaturas)
Solo las respuestas «Sí» de su equipo pendientes de explicación (2.2, paso 3b), con fecha, hora y minutos; campo de explicación obligatorio; casilla «Emitiré la orden de tiempo extraordinario previa en lo sucesivo».

### 3.4 «Registro de jornada» (RH)
Bandeja de respuestas «No» por corregir; registros sin respuesta; explicaciones de jefaturas; expedientes sugeridos; exenciones y su estado; resumen por área de registros fuera del horario del periodo (COMP-RJ 7.3), con alerta a la dirección del área cuando un equipo pasa el umbral de 5.4.

---

## 4. Estados

### 4.1 Confirmación (COMPLIANCE_RJ_CONFIRMACION)

| Estado | Cómo se llega | Qué permite |
|---|---|---|
| Pendiente | Paso 2 de 2.2 | Responder hasta la fecha límite |
| Respondida «No» | Respuesta de la persona | Corrección de RH; cuenta para 5.2 |
| Respondida «Sí» | Respuesta de la persona | Tarea de explicación de la jefatura |
| Explicada | La jefatura escribe la explicación | Cierre |
| Sin respuesta | Vence la fecha límite | Ninguna; se paga |
| Anulada | RH carga después una TE_ORDEN previa válida o de tipo «Siniestro» (v1.7), o se reclasifica el día como PN-05 o PN-07 | Ninguna |

### 4.2 Documentos

| Documento | Estados |
|---|---|
| COMP-RJ | Borrador → Revisada (carátula) → Firmada por la Empresa → Publicada → Sustituida |
| COMP-RX | Por firmar → Firmada · Negativa a firmar (con dos testigos, como en el RIT) → Revocada |

---

## 5. Reglas de cálculo

### 5.1 Acuse vigente
COMPLIANCE_RJ_ACUSE_VIGENTE(persona) = Sí si la persona tiene acuse de la versión Publicada vigente, **o** de una anterior y la vigente no cambió los apartados 3, 4 o 5 (ER1) ni agregó una obligación (v1.7; COMP-RJ 9.1). (v1.7) La «Constancia de negativa» con fecha, dos testigos y archivo cuenta como acuse desde esa fecha. **La v1.3 de COMP-RJ pide firma nueva** a quien haya firmado una anterior.

### 5.2 Conteo para la conducta 21
- Ventana móvil de 30 días naturales que termina en la fecha del registro que se evalúa.
- Cuentan solo las respuestas «No» de registros posteriores a la fecha del acuse vigente.
- (v1.7) Con RIT_VENTANA_REGISTRO = No en la fecha del registro y COMPLIANCE_RJ_VENTANA_MIN > 0, no cuentan los registros hechos hasta ese número de minutos antes de la hora de entrada o después de la de salida (COMP-RJ 5.4). La pregunta y el pago no cambian. El recordatorio de esos registros se envía una vez por periodo.
- Si el conteo ≥ COMPLIANCE_RJ_REGISTROS_EXPEDIENTE y COMPLIANCE_RJ_ACUSE_VIGENTE = Sí: expediente sugerido por la conducta 21, con EXP_FECHA_CONOCIMIENTO_JEFATURA = fecha en que se registró la respuesta que alcanzó el umbral.
- Después de un expediente sugerido, el conteo vuelve a cero para esa persona (ER5).
- Sin acuse vigente, nunca expediente: solo recordatorio.
- Las respuestas «Sí» y las «Sin respuesta» nunca cuentan para la persona.

### 5.3 Fecha límite de la respuesta
*(v1.1)* La del plazo de aclaración del art. 13.5 del RIT para ese registro, que calcula el módulo 9 (7.2): la mayor entre la fecha del registro + PLAZO_ACLARACION_STPS_DIAS **días hábiles** (15) y el cierre del periodo de pago + DIAS_ACLARACION_REGISTRO días hábiles. (v1.7) COMP-RJ 5.2 no fija la cifra: remite al Reglamento y a las disposiciones, y la pregunta muestra esta fecha.

### 5.4 Umbral de alerta por equipo (COMP-RJ 7.3)
Por jefatura y periodo de pago: registros fuera del horario de su equipo ÷ días laborados por su equipo ≥ 10 % (COMPLIANCE_RJ_UMBRAL_EQUIPO_PCT, por omisión 10) → alerta a DIRECTOR_AREA y a RH con TXT-RJ-EQUIPO.

### 5.5 Conservación (TABLA_CONSERVACION)

| Documento | Plazo | Inicio |
|---|---|---|
| COMP-RJ y sus acuses | Mientras esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años después de sustituida | Fecha de sustitución |
| Confirmaciones, respuestas y explicaciones | REGISTRO_CONSERVACION_ANIOS desde la baja (las mismas que las marcas; módulo 9, 11; Disposición Octava) | BAJA_FECHA |
| COMP-RX | Igual que la fila 6 de la tabla de Axia RH (modificaciones de condiciones) | Cierre fiscal del ejercicio de BAJA_FECHA |

---

## 6. Validaciones

| # | Regla | Efecto |
|---|---|---|
| V1 | COMPLIANCE_RJ_VENTANA_MIN entre 0 y 30 | Bloqueo al guardar |
| V2 | COMPLIANCE_RJ_REGISTROS_EXPEDIENTE ≥ 2 | Bloqueo al guardar |
| V3 | No se publica COMP-RJ sin SISTEMA_REGISTRO_NOMBRE | Bloqueo |
| V4 | REGISTRO_JORNADA_EXENTO = Sí solo si el puesto tiene CLASIFICACION = Confianza o (v1.1) PUESTO_MANDO = Sí, atributo del organigrama de Axia RH para las categorías de la Disposición Quinta, fr. XV (dirección, gerencia, administración, contraloría, auditoría, subdirección, jefatura o encargo de departamento, supervisión de área). REGISTRO_JORNADA_EXENTO es No por omisión | Bloqueo, con el texto «Solo se puede eximir del registro al personal de confianza o con puestos de dirección, gerencia, jefatura o supervisión» |
| V5 | La explicación de la jefatura (3.3) tiene al menos 20 caracteres | No se guarda |
| V6 | RH no puede corregir con tipo «permanencia sin labor acreditada» un registro cuya confirmación está en «Sí», «Pendiente» o «Sin respuesta», salvo con otro soporte cargado | Bloqueo |
| V7 | La pregunta no se crea en los casos de 2.2 (orden, PN-05, PN-07, persona exenta) | — |
| V8 | El expediente sugerido de 5.2 no se genera sin COMPLIANCE_RJ_ACUSE_VIGENTE = Sí | — |
| V9 (v1.1) | COMPLIANCE_RJ_VENTANA_MIN no se edita con RIT_VENTANA_REGISTRO = Sí. El valor nuevo se captura en el borrador de una versión nueva del RIT y rige para COMP-RJ y el módulo 9 desde su depósito, para que la política nunca imprima una cifra distinta de la depositada | Bloqueo, con TXT-RJ-VENTANA |
| V10 (v1.7) | COMPLIANCE_RJ_VENTANA_MIN = 0: advertencia al guardar, solo para Consultoría AEXIS: «Con 0 minutos, un registro hecho un minuto después de la salida cuenta para abrir un expediente. Se recomiendan 15» | Advertencia |

---

## 7. Plazos y avisos

| Evento | Aviso a | Cuándo | Contenido |
|---|---|---|---|
| Preguntas del periodo creadas | Persona Trabajadora | Al cerrar la clasificación del periodo (ER3) | «Tienes {{n}} registros por confirmar en tu portal antes del {{fecha}}». Al correo personal solo el aviso, sin datos |
| Pregunta por vencer | Persona | 3 días naturales antes de la fecha límite | Recordatorio |
| Respuesta «Sí» | Jefatura | Al responderse | TXT-RJ-JEFATURA |
| Explicación pendiente | Jefatura y RH | 5 días hábiles después | Recordatorio; a RH desde el segundo |
| Respuesta «No» | RH | Al responderse | Tarea de corrección |
| Recordatorio a la persona | Persona | Al responder «No» sin llegar al umbral | TXT-RJ-RECORDATORIO |
| Umbral de la conducta 21 | RH | Al alcanzarse | Expediente sugerido |
| Equipo sobre el umbral | Dirección del área y RH | Al validar el periodo | TXT-RJ-EQUIPO |
| COMP-RX por firmar | Persona | Al generarse; a los 5 y 10 días naturales | Aviso en el portal |
| Persona exenta cambia a puesto no elegible | RH | Al registrarse el cambio | «Revisa la exención del registro de {{TRAB_NOMBRE}}» |
| RIT con ventana depositado | Consultoría AEXIS y Administrador | Al cambiar RIT_VENTANA_REGISTRO a Sí | Borrador de versión nueva de COMP-RJ |
| Firma pendiente de COMP-RJ | Persona | A los 5 y 10 días naturales; después semanal | Recordatorio |

Los correos nunca llevan fechas, horas, respuestas ni explicaciones (notificaciones, 5.1).

---

## 8. Tablero de cumplimiento

**Categoría:** «Registro de jornada».

| ID | Obligación | Fuente | Cumple con | Regularizable (plan anual) | Referencia del plan |
|---|---|---|---|---|---|
| CMP-RJ-01 | Política publicada | RIT, art. 4 y transitorio quinto [OBL para la conducta 21] | COMP-RJ Publicada | Sí | 1 mes |
| CMP-RJ-02 | Acuses | RIT, art. 4 [OBL]; J4 | 100 % de personas activas con COMPLIANCE_RJ_ACUSE_VIGENTE, incluidas las constancias de negativa (v1.7), que se cuentan aparte; ámbar desde 90 % | Sí | 1 mes |
| CMP-RJ-03 | Capacitación en el uso del sistema | Disposición Décima Primera, fr. III [OBL desde la fecha de obligatoriedad del transitorio segundo que corresponde al centro de la persona (v1.2)] | 100 % de personas que registran con constancia de CYA-4; ámbar desde 90 % | Sí | 2 meses |
| CMP-RJ-04 | RIT con ventana depositado | J1 [EST] | RIT_VENTANA_REGISTRO = Sí | Sí | Próximo depósito del RIT |
| CMP-RJ-05 | Registros fuera del horario | COMP-RJ 7.3 [REC] | Ningún equipo sobre el umbral de 5.4 en el último periodo validado | No (operativa) | — |
| CMP-RJ-06 | Exenciones documentadas | Disposición Quinta, fr. XV; J5 | Ninguna persona con REGISTRO_JORNADA_EXENTO = Sí sin COMP-RX firmado (o con negativa y testigos) | Sí | 1 mes |
| CMP-RJ-07 (v1.2) | Fecha de obligatoriedad del registro electrónico, por centro | Transitorio segundo y Quinta, fr. I, de las disposiciones; J7 | Informativo: un renglón por centro, con la fecha que da la tabla del módulo 9 de Axia RH (sección 13) según CENTRO_PLANTILLA_NUM, o «Exceptuado» con 10 personas o menos. Debajo, el aviso de recomendación, si procede | No | — |

- Las respuestas individuales no entran al tablero más que como conteo.
- **(v1.2) CMP-RJ-07.** Las fechas no se copian aquí: se leen de la tabla con vigencia del módulo 9 (v1.5, secciones 13 y 16, punto 7), para que las dos pantallas muestren siempre lo mismo.
  - **Aviso de recomendación.** Se muestra si REGISTRO_ELECTRONICO_RECOMENDADO_FECHA tiene valor y algún centro tiene una fecha posterior a ella o está exceptuado. Es el texto del módulo 9: «Por el total de personas de su Empresa, se recomienda llevar el registro electrónico en todos los centros desde el {{REGISTRO_ELECTRONICO_RECOMENDADO_FECHA}}, aunque sean pequeños: si la autoridad contara el tamaño por empresa, sería exigible desde ese día».
  - Es una recomendación, no una obligación. No cambia el color ni las fechas por centro, no bloquea, no genera tarea ni entra al plan anual, y no se muestra a las personas trabajadoras.

---

## 9. Integraciones

### 9.1 Axia RH
- **Módulo 9:** aplica la ventana (RH-13 c) con COMPLIANCE_RJ_VENTANA_MIN y RIT_VENTANA_REGISTRO; crea el subtipo de PN-09 (RH-13 d) y lee COMPLIANCE_RJ_CONFIRMACION para la corrección y el pago; calcula la fecha límite de 5.3 (RH-13 g); excluye a las personas exentas de PN-01 a PN-04 (RH-13 i). (v1.1) Todo lo anterior ya está en el módulo 9 v1.2.
- **Registro de políticas (RH-13 j):** COMP-RJ con versión, fecha y acuses por persona; cuenta para el transitorio quinto.
- **Expediente disciplinario:** expediente sugerido de 5.2 con la conducta 21 precargada; RH decide si abre FD-1 o FD-4. La conducta 5 a la jefatura la sigue proponiendo PN-09.
- **Alta y organigrama:** REGISTRO_JORNADA_EXENTO y PUESTO_MANDO (V4; v1.1); CLASIFICACION.
- **Lee:** PERSONA_JEFATURA, DIRECTOR_AREA, AREA, PUESTO, CHECADOR_REGISTRA_COMIDA, SISTEMA_REGISTRO_NOMBRE, PRENOMINA_MODO, DIAS_ACLARACION_REGISTRO, PLAZO_ACLARACION_STPS_DIAS (v1.1), CENTRO_PLANTILLA_NUM y REGISTRO_ELECTRONICO_RECOMENDADO_FECHA (v1.2; CMP-RJ-07), BAJA_FECHA. (v1.6) REGISTRO_GEOLOC, con un evento en cada cambio (módulo 9 v1.8, 10). (v1.7) REGISTRO_BIOMETRICO y REPSE_EMPRESA, con el mismo evento (RH-45).

### 9.2 Axia CYA
- CYA-4: curso para todas las personas que registran (al ingreso y con cada versión nueva que cambie los apartados 2, 3, 5 o 6, o con cambio de SISTEMA_REGISTRO_NOMBRE) y módulo de jefaturas (al asumir la jefatura). Entrega por persona la fecha de la última constancia para CMP-RJ-03.
- **Nota de Cerebro (19/12/2026, encargo de Axia CYA del 19/12/2026; corte `axia-compliance/cortes/Corte - Encargo de Axia CYA sobre el catálogo de capacitaciones.md`):**
  - **Módulo de jefaturas (RJ-2), versión nueva (CA1):** se repite solo si COMPLIANCE_RJ_APARTADOS_CAMBIADOS incluye los apartados 3, 4, 5 o 7.
  - Lectura de constancias (CA6): Axia CYA entrega por persona y POLCAP_ID POLCAP_ULTIMA_CONSTANCIA, POLCAP_VIGENCIA_ESTADO y la versión del curso (POLCAP v1.0, 1.6). Donde esta especificación usa «la fecha de la última constancia» para habilitar, advertir o calcular un indicador, se lee POLCAP_VIGENCIA_ESTADO: Vigente o Por vencer = con capacitación; Vencida o sin registro = sin capacitación. Sin Axia CYA, vale la fecha que capture la Empresa con evidencia cargada.

### 9.3 Axia Plataforma
- Firma electrónica de COMP-RJ, de COMP-RX y de cada respuesta de confirmación (con código).
- Pregunta en «Mis registros» y recordatorios (PL-11 b).
- Bitácora: cada consulta de respuestas y explicaciones por RH.
- Conservación (5.5).

---

## 10. Privacidad y accesos

| Quién | Ve | No ve |
|---|---|---|
| Persona Trabajadora | Sus preguntas, respuestas, recordatorios y su COMP-RX | Las de otras personas |
| Jefatura | Las respuestas «Sí» de su equipo que debe explicar; la alerta de equipo | Las respuestas «No», el conteo para la conducta 21 y los recordatorios |
| Dirección del área | Alerta de equipo (conteos) | Respuestas individuales |
| RH | Todo lo de este bloque | — |
| Administrador de la Empresa | Configuración, documento y tablero | Respuestas individuales |
| Consultoría AEXIS | Configuración, documento y tablero | Respuestas individuales, salvo soporte con bitácora |
| Quien calcula la nómina (v1.7) | La prenómina exportada | Respuestas y explicaciones |
| Quien investiga o resuelve un caso (v1.7) | Los registros y respuestas de ese caso, que Recursos Humanos agrega al expediente | Lo demás |
| Autoridad (v1.7) | La exportación del módulo 9 (11), cuando la requiere | Las respuestas, salvo que las pida |

---

## 11. Documentos

### 11.1 Catálogo

| Código | Documento | Modelo | Genera | Firma o acuse | Folio | Conservación |
|---|---|---|---|---|---|---|
| COMP-RJ | Política de registro de jornada | `modelos/Política de registro de jornada (COMP-RJ).md` | Sistema, por empresa y versión | Representante legal; firma de todas las personas activas | No; versión | 5.5 |
| COMP-RX | Comunicación de exención del registro de jornada (y su revocación) | Texto de 11.3 (ER2) | Sistema, por persona | Firma de la persona; con negativa, dos testigos | COMP-RX | 5.5 |

**(v1.7)** COMP-RJ imprime, después del apartado 9, el bloque de firma de la Empresa y, en página nueva, el **Anexo 1, documentos de referencia** (`modelos/Carátula de las políticas.md`, secciones 2 y 4). No lleva diagrama (DR-1). El renglón de la ley de datos personales menciona los biométricos solo con REGISTRO_BIOMETRICO = Sí.

### 11.2 Textos del sistema (plantillas cerradas; aprobados por el usuario el 19/12/2026; los marcados v1.1, el 21/12/2026)

| Clave | Texto |
|---|---|
| TXT-RJ-PREGUNTA | «El {{fecha}} registraste tu {{entrada o salida}} a las {{hora}}, {{n}} minutos {{antes de tu hora de entrada o después de tu hora de salida}}. ¿Trabajaste en ese tiempo? Tu respuesta no afecta tu derecho a aclarar tus registros ni a reclamar el tiempo que hayas trabajado.» |
| TXT-RJ-RECORDATORIO | «Gracias por confirmar. Recuerda: si llegas antes, espera en las áreas comunes y registra tu entrada [SI RIT_VENTANA_REGISTRO = Sí]dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos anteriores a tu hora[FIN SI][SI RIT_VENTANA_REGISTRO = No]a partir de tu hora de entrada[FIN SI]. Registra tu salida al terminar.» |
| TXT-RJ-JEFATURA | «{{TRAB_NOMBRE}} confirmó que trabajó el {{fecha}} de {{hora}} a {{hora}} sin orden de tiempo extraordinario. Ese tiempo se paga. Explica por qué se trabajó sin orden previa.» |
| TXT-RJ-EQUIPO | «En el periodo {{periodo}}, el equipo de {{PERSONA_JEFATURA}} tuvo registros fuera del horario en el {{porcentaje}} % de los días trabajados. Revisa con la jefatura si hace falta emitir órdenes previas o recordar la política.» |
| TXT-RJ-EXENTA | «La Empresa te eximió de registrar tu jornada. Puedes registrarla si lo deseas.» |
| TXT-RJ-EXENCION-RIESGO | «Si eximes a esta persona, la Empresa no tendrá registro de su jornada para defenderse de un reclamo de tiempo extra. La exención no cambia sus límites de jornada, descansos ni tiempo extra. ¿Continuar?» |
| TXT-RJ-VENTANA (v1.1) | «Los minutos de la ventana son los del Reglamento depositado. Para cambiarlos hay que depositar una versión nueva del Reglamento.» |

### 11.3 Texto de COMP-RX (ER2; aprobado por el usuario el 19/12/2026)

> **COMUNICACIÓN DE EXENCIÓN DEL REGISTRO DE JORNADA**
>
> {{PATRON_RAZON_SOCIAL}} · Folio {{DOC_FOLIO}}
>
> {{TRAB_NOMBRE}}, {{PUESTO}}:
>
> [SI variante = Exención]Conforme a la política de registro de jornada y a las disposiciones de la Secretaría del Trabajo y Previsión Social sobre el registro electrónico de la jornada laboral, a partir de la fecha de firma de esta comunicación no está obligada a registrar su entrada y su salida, por la naturaleza de su puesto. Puede registrarlas si lo desea. La exención no modifica su jornada, sus descansos ni el pago del tiempo extraordinario, que sigue requiriendo orden previa conforme al Reglamento Interior de Trabajo. La Empresa puede revocarla por escrito en cualquier momento.[FIN SI]
>
> [SI variante = Revocación]A partir del {{fecha de efectos}}, deberá registrar de nuevo su entrada y su salida conforme a la política de registro de jornada.[FIN SI]
>
> {{LUGAR_FIRMA}}, {{FECHA_FIRMA}}
>
> Por la Empresa: {{FIRMA_SELLO_EMPRESA}} · Recibí: {{FIRMA_SELLO_TRAB}}

---

## 12. Variables

### 12.1 Reutilizadas (sin cambios)
PATRON_RAZON_SOCIAL, REP_NOMBRE, FIRMA_SELLO_EMPRESA, FIRMA_SELLO_TRAB, LUGAR_FIRMA, FECHA_FIRMA, DOC_FOLIO, DOC_FOLIO_TIPO, TRAB_NOMBRE, PUESTO, AREA, PERSONA_JEFATURA, DIRECTOR_AREA, BAJA_FECHA, CANAL_DENUNCIAS, SISTEMA_REGISTRO_NOMBRE, CHECADOR_REGISTRA_COMIDA, PRENOMINA_MODO, REGISTRO_GEOLOC (v1.5), REGISTRO_BIOMETRICO y REPSE_EMPRESA (v1.7), DIAS_ACLARACION_REGISTRO, REGISTRO_CONSERVACION_ANIOS, ANIOS_CONSERVACION_DISCIPLINARIOS, TE_ORDEN, EXP_FECHA_CONOCIMIENTO_JEFATURA, CLASIFICACION (Base · Confianza). (v1.1) PUESTO_MANDO y PLAZO_ACLARACION_STPS_DIAS (Axia RH). (v1.2) CENTRO_PLANTILLA_NUM y REGISTRO_ELECTRONICO_RECOMENDADO_FECHA (calculadas; Axia RH).

### 12.2 Del corte (VIII), ya pedidas en PL-11 y RH-13
COMPLIANCE_RJ_VERSION, COMPLIANCE_RJ_FECHA, COMPLIANCE_RJ_VENTANA_MIN, COMPLIANCE_RJ_REGISTROS_EXPEDIENTE, RIT_VENTANA_REGISTRO, REGISTRO_JORNADA_EXENTO.

### 12.3 Nuevas de esta especificación (se piden a Axia Plataforma)

| Variable | Nivel | Tipo | Validación |
|---|---|---|---|
| COMPLIANCE_RJ_ACUSE | Evento, por persona y versión | Fecha y hora; versión; tipo: Firma · Constancia de negativa (v1.7) | Una por persona y versión; la constancia pide dos testigos, archivo y fecha ≤ hoy |
| COMPLIANCE_RJ_ACUSE_VIGENTE | Calculada, por persona | Sí/No | 5.1 |
| COMPLIANCE_RJ_APARTADOS_CAMBIADOS | Evento, por versión | Lista de apartados | La llena el sistema |
| COMPLIANCE_RJ_CONFIRMACION | Evento, por registro | Estado (4.1); respuesta; fecha y hora; fecha límite; explicación de la jefatura | 2.2 |
| COMPLIANCE_RJ_UMBRAL_EQUIPO_PCT | Configuración propia (empresa) | Porcentaje | 1 a 100; 10 por omisión |
| COMPLIANCE_RJ_EXENCION_RIESGO | Evento, por persona | Aceptación de RH con fecha y usuario | 2.3, paso 2 |

---

## 13. Puntos propios de la especificación (aprobados por el usuario el 19/12/2026, con la recomendación)

| # | Punto | Opciones | Recomendación (aprobada) |
|---|---|---|---|
| **ER1** | **Acuse vigente** (5.1) | (a) Firma nueva solo si cambian los apartados 3, 4 o 5; (b) en toda versión nueva | **(a).** Mismo criterio que COMP-TI, COMP-EM y COMP-HJ: un cambio de redacción no justifica volver a firmar |
| **ER2** | **Forma de la exención** (2.3) | (a) Comunicación COMP-RX con firma de la persona, con efectos desde la firma; (b) solo aviso en el portal con registro de lectura | **(a).** La firma prueba que la persona sabía que no tenía que registrar; sin ella, la falta de registro puede leerse como omisión de la Empresa |
| **ER3** | **Cuándo se pregunta** (2.2, paso 2) | (a) Una vez por periodo, con todos los registros juntos; (b) cada día, al importarse | **(a).** La importación es al menos por periodo (módulo 9, 2.6) y preguntar a diario genera avisos que se ignoran. El plazo de 5.3 sigue contando por registro |
| **ER4** | **Qué ve la jefatura** (10) | (a) Solo las respuestas «Sí» que debe explicar; (b) también las «No» | **(a).** Las «No» llevan a un posible expediente de la persona; si la jefatura las ve, se presta a presión o a represalias. La jefatura recibe la alerta de equipo en conteos |
| **ER5** | **Conteo tras un expediente sugerido** (5.2) | (a) Vuelve a cero; (b) sigue la ventana móvil | **(a).** Con la ventana móvil, el siguiente registro del mes volvería a generar otro expediente por los mismos hechos |
| **ER6** | **Umbral de alerta por equipo** (5.4) | (a) 10 % de los días trabajados, configurable; (b) sin alerta | **(a).** COMP-RJ 7.3 obliga a RH a avisar a la dirección cuando se repitan en un equipo; sin umbral la regla no se puede ejecutar |

Además, los textos de 11.2 y 11.3 (aprobados el 19/12/2026).

---

## 14. Encargos que derivan de esta especificación (los escribe el Cerebro)

- **Axia Plataforma:** (a) variables de 12.3; (b) firma con código de cada respuesta (no repudio); (c) pantallas 3.1, 3.3 y 3.4, y sección de 3.2; (d) folio COMP-RX; (e) filas de conservación de 5.5. Complementa PL-11 (encargo del 19/12/2026).
- **Axia RH:** (a) excluir de la pregunta los casos de V7 y anular confirmaciones según 4.1; (b) atributo de puesto de V4 y alerta de cambio de puesto; (c) agrupar las preguntas por periodo (ER3) y exponer COMPLIANCE_RJ_CONFIRMACION en la corrección de 7.3 del módulo 9. Complementa RH-13 (encargo del 19/12/2026).
- **Axia CYA:** disparadores de 9.2. Complementa CYA-4 (encargo del 19/12/2026).

---

## 15. Choques con lo ya especificado

| # | Choque | Propuesta |
|---|---|---|
| 15.1 | Módulo 9, 4.1: la marca anticipada cuenta siempre como jornada | (v1.1) **Resuelto** en el módulo 9 v1.2 (RH-13 c). Mientras el cliente no deposite el RIT con la ventana, RIT_VENTANA_REGISTRO = No y la ventana mide 0; todo registro antes de la hora es «fuera del horario» y se pregunta (2.2) |
| 15.2 | C11: el art. 13.5 del RIT daba 5 días hábiles desde el cierre; la Disposición Sexta, 15 días desde el registro | (v1.1) **Resuelto** (RH-13 g): el art. 13.5 remite al plazo de la STPS. Regla permanente: la fecha límite es la de 5.3 y el módulo 9 no marca un registro como «Conforme» antes de PLAZO_ACLARACION_STPS_DIAS **días hábiles** desde su fecha, aunque el periodo ya esté exportado (las aclaraciones posteriores al cierre generan ajuste del periodo siguiente, módulo 9, 8.3) |
| 15.3 | Módulo 9, PN-09: lo no corregido antes de «Validado» se paga; una respuesta «No» posterior no puede descontar en automático | Se respeta: 2.2, paso 4, remite al art. 28 del RIT |
| 15.4 | RIT, art. 13 y conducta 3: «cada persona trabajadora registrará» | (v1.1) **Resuelto** (RH-13 i): el art. 13 tiene la salvedad. Rige desde el depósito del RIT; antes no se ofrece la exención (1.3) |
| 15.5 | Modo Solo archivo: sin efectos en otros módulos | Sin confirmaciones ni conteo (1.1) |
| 15.6 (v1.1) | RIT, art. 9: el tiempo de colocarse o retirarse uniforme o equipo de protección obligatorio es jornada, también dentro de la ventana. COMP-RJ v1.1 (que quitó su 2.3) y TXT-RJ-PREGUNTA no lo mencionan | Decisión del usuario del 21/12/2026 (J6): no se menciona. No cambia el derecho: si la persona lo aclara, se paga conforme al RIT |

---

## 16. Casos de prueba

Calendario: el 01/01/2027 es viernes. Días hábiles de lunes a viernes. Turno de 09:00 a 17:30 con 30 minutos de comida; TOLERANCIA_MIN 10; periodo semanal de lunes a domingo; DIAS_ACLARACION_REGISTRO 5; COMPLIANCE_RJ_VENTANA_MIN 15; COMPLIANCE_RJ_REGISTROS_EXPEDIENTE 3; PRENOMINA_MODO Conectado; política acusada el 04/01/2027.

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | RIT_VENTANA_REGISTRO = Sí; entrada 08:50 el lunes 11/01/2027 | Dentro de la ventana: se computa desde 09:00; sin pregunta ni PN-09 |
| 2 | Misma persona, entrada 08:30 | Fuera del horario: pregunta; el tiempo de 08:30 a 09:00 queda como PN-09 hasta la respuesta |
| 3 | RIT_VENTANA_REGISTRO = No; entrada 08:50 | Fuera del horario (ventana 0): pregunta |
| 4 | Salida 17:40 con ventana | Dentro: se computa hasta 17:30; sin pregunta |
| 5 | Salida 18:10 con TE_ORDEN capturada a las 16:00 por 1 hora | Sin pregunta (V7); PN-08 |
| 6 (v1.1) | Registro del lunes 11/01/2027 | Fecha límite: mayor entre 02/02/2027 (15 días hábiles; el lunes 01/02/2027 es descanso obligatorio y no cuenta) y 22/01/2027 (cierre domingo 17/01 + 5 hábiles) = 02/02/2027 |
| 7 | La persona responde «No» al caso 2 | RH puede corregir con «permanencia sin labor acreditada»; recordatorio TXT-RJ-RECORDATORIO; conteo 1 |
| 8 | Tercera respuesta «No» el 25/01/2027, con las otras el 11 y el 18/01 | Conteo 3 en 30 días: expediente sugerido por la conducta 21, sin recordatorio; conteo a 0 (ER5) |
| 9 | Igual que 8, pero la persona no ha firmado la política | Sin expediente (V8); recordatorio |
| 10 | La persona responde «Sí» | Se paga; tarea a la jefatura con TXT-RJ-JEFATURA; PN-09 propone conducta 5 a la jefatura |
| 11 (v1.1) | La persona no responde al 02/02/2027 | Sin respuesta: se paga; no cuenta |
| 12 | Periodo validado el 19/01 con pregunta pendiente; «No» el 21/01 | Ya se pagó; no hay descuento automático; RH sigue el art. 28 |
| 13 | Día con PN-07 en el centro | Sin preguntas ese día |
| 14 | Jefatura abre su bandeja | Ve solo las «Sí» por explicar; no ve las «No» ni el conteo |
| 15 | RH marca exención a una persona con puesto «Auxiliar administrativo», de base y con PUESTO_MANDO = No | Bloqueo V4 |
| 16 | Exención de una «Gerente de ventas»; RH acepta la advertencia; la persona firma el 15/01/2027 | Desde el 15/01 sin PN-01 a PN-04 ni preguntas; antes, todo igual |
| 17 | Persona exenta registra 08:00 por su cuenta | Registro visible; sin pregunta; no cuenta |
| 18 | Persona exenta pasa a «Analista» | Alerta a RH para revocar |
| 19 | Equipo con 12 registros fuera del horario en 100 días trabajados | 12 % ≥ 10 %: TXT-RJ-EQUIPO a la dirección del área y a RH |
| 20 | Versión nueva que solo cambia el apartado 9 | Acuses vigentes (ER1); CMP-RJ-02 no baja |
| 21 | RIT con ventana depositado | Borrador de versión nueva automático; al publicarse cambia el apartado 3 y se piden firmas nuevas |
| 22 (v1.2) | Empresa de 120 personas en tres centros de 40 | CMP-RJ-07: los tres, «Obligatorio desde el 1/01/2030»; aviso de recomendación desde el 1/01/2029 |
| 23 | Empresa con PRENOMINA_MODO Solo archivo | COMP-RJ y acuse; sin preguntas ni conteo automáticos (v1.7: ver el caso 34) |
| 24 | COMP-RJ publicada con CHECADOR_REGISTRA_COMIDA = No | Imprime la segunda versión del 2.2; sin marca AEXIS ni Axia; Arial |
| 25 (v1.1) | RIT depositado con ventana de 15; Consultoría AEXIS intenta poner 20 | Bloqueo V9 con TXT-RJ-VENTANA; COMP-RJ sigue imprimiendo 15 |
| 26 (v1.2) | Empresa de 300 personas: centro A con 260, B con 32 y C con 8 | A: 1/05/2027. B: 1/01/2030. C: «Exceptuado». Aviso de recomendación desde el 1/05/2027 |
| 27 (v1.2) | Empresa de 120 personas en un solo centro | 1/01/2029, sin aviso: la fecha del centro es la misma que la de la Empresa |
| 28 (v1.2) | Empresa de 9 personas en dos centros | Los dos, «Exceptuado»; sin aviso, porque REGISTRO_ELECTRONICO_RECOMENDADO_FECHA está vacía |
| 29 (v1.6) | REGISTRO_GEOLOC pasa de No a Sí con COMP-RJ y COMP-TI publicadas | Dos borradores automáticos y un aviso. COMP-RJ no pide firma nueva; COMP-TI sí, porque cambia su apartado 9 |
| 30 (v1.7) | Persona que se negó a firmar COMP-RJ el 11/01/2027, con dos testigos | Acuse vigente desde ese día; cuentan solo los registros posteriores; sin falta por negarse |
| 31 (v1.7) | Persona que firmó COMP-RJ v1.2; se publica el texto de la v1.3 | Sin acuse vigente hasta que firme o conste su negativa; mientras tanto, solo recordatorios |
| 32 (v1.7) | RIT_VENTANA_REGISTRO = No y ventana de 15; salidas a las 17:32, 17:40 y 17:44, con respuesta «No» | Tres preguntas, un recordatorio por periodo y conteo 0: sin expediente |
| 33 (v1.7) | Misma configuración; salidas a las 17:50, 17:55 y 18:00 en 30 días, con «No» | Conteo 3: expediente sugerido |
| 34 (v1.7) | PRENOMINA_MODO = Solo archivo; entrada 08:20 | RH pregunta por escrito y carga la respuesta; sin conteo automático |
| 35 (v1.7) | La persona responde «No» y después aclara, con correos, que sí laboró | Se paga; ese «No» deja de contar; aviso a RH para revisar si hubo presión |
| 36 (v1.7) | Sismo a las 17:20; la persona sale a las 19:00 y RH captura al día siguiente la orden «Siniestro» | Sin pregunta, o se anula la creada; se paga conforme a 4.2 del módulo 9 |
| 37 (v1.7) | Entrada 09:25, después de la tolerancia | Se registra 09:25; retardo (conducta 1); nunca conducta 21 |
| 38 (v1.7) | REGISTRO_BIOMETRICO = No, REGISTRO_GEOLOC = No y REPSE_EMPRESA = No | COMP-RJ 2.3, 6.2, 8.1 y Anexo 1 no mencionan servicios especializados, biométricos ni ubicación |
| 39 (v1.7) | RH exime a la primera persona de la Empresa con COMP-RJ publicada | COMP-RX a firma; sin versión nueva de COMP-RJ |

---

## 17. Qué puede cambiar cada cliente (tabla de marcas; aprobada el 22/12/2026)

Rige `Cambios del cliente a las políticas - Regla común.md`. COMP-RJ entra al primer grupo (opciones, agregar, cambiar y quitar). COMP-RX, solo opciones. El motivo completa la frase «Este punto no se puede cambiar porque…». Las letras después del guion dividen un numeral en frases. Las claves «RJ-2.1» no son el módulo de capacitación RJ-2.

Casi todo es fijo porque el registro lo exige la Ley y la nómina se calcula con él.

| Clave | Contenido | Marca | Motivo en pantalla, variable o nota |
|---|---|---|---|
| RJ-1.1 | Para qué sirve | Fijo | explica cómo se relaciona esta política con el Reglamento |
| RJ-1.2-a | A quién aplica | Fijo | la Ley pide registrar la jornada de las personas trabajadoras |
| RJ-1.2-b | Personas exentas | Con opciones | REGISTRO_JORNADA_EXENTO, por persona (2.3). (v1.7) La frase se imprime siempre; sin exentos, no tiene efectos. Solo puestos que las disposiciones permiten (V4) |
| RJ-1.3 | El registro refleja el tiempo real | Fijo | es la prueba de la jornada para la persona y la Empresa |
| RJ-2.1-a | Registro personal de entrada y salida | Fijo | así lo pide el Reglamento |
| RJ-2.1-b | Sistema de registro | Con opciones | SISTEMA_REGISTRO_NOMBRE, en Axia RH |
| RJ-2.2 | Registro de comida y de salidas autorizadas | Con opciones | CHECADOR_REGISTRA_COMIDA, en Axia RH |
| RJ-2.3 | Jornada fuera del centro de trabajo | Fijo | aplica el Reglamento y el contrato |
| RJ-2.3-b (v1.7) | Servicios especializados | Con opciones | REPSE_EMPRESA, en Axia RH; con No, se omite |
| RJ-2.4 | Capacitación | Fijo | las disposiciones sobre el registro electrónico la exigen |
| RJ-3.1 | Minutos antes y después | Con opciones | COMPLIANCE_RJ_VENTANA_MIN (0 a 30). Si el Reglamento depositado ya trae los minutos, se cambian con una versión nueva del Reglamento (V9) |
| RJ-3.2 | Qué pasa en esos minutos | Fijo | es la regla del Reglamento. Pedir trabajo en ese tiempo obliga a pagarlo |
| RJ-3.3-a | Dónde se espera al llegar antes | **Modificable** | Se puede señalar otro lugar. Parámetro (abajo). No procede dejarlo sin lugar: la persona debe poder registrar a tiempo |
| RJ-3.3-b | Permanencia fuera de ese tiempo | Fijo | el Reglamento pide autorización |
| RJ-3.4 | Orden de tiempo extraordinario | Fijo | el Reglamento la exige antes del tiempo extra |
| RJ-3.5, RJ-3.6 (v1.7) | Horario del día y hora real | Fijo | el registro solo sirve de prueba si dice la hora real |
| RJ-4.1 a RJ-4.5 | Lo que nadie puede hacer | Fijo | protege el pago del tiempo trabajado |
| RJ-5.1 a RJ-5.3 | Registros fuera del horario | Fijo | así se pregunta y se calcula el plazo que fija la autoridad |
| RJ-5.4-a | Primero solo hay un recordatorio | Fijo | así lo aplica la plataforma antes de llegar a una falta |
| RJ-5.4-b | Registros que abren un expediente | Con opciones | COMPLIANCE_RJ_REGISTROS_EXPEDIENTE (2 o más). (v1.7) Los minutos que no cuentan son los de RJ-3.1 |
| RJ-6.1-a | Avisar un olvido el mismo día | **Modificable** | Se puede dar más tiempo o precisar el medio. No procede quitar el derecho a aclarar después: esa frase (v1.7) es fija |
| RJ-6.1-b | Recursos Humanos corrige con soporte | Fijo | así lo pide el Reglamento |
| RJ-6.2, RJ-6.3 | Fallas y registro manual | Fijo | aplica el Reglamento y conserva la hora real. (v1.7) La frase sobre biométricos depende de REGISTRO_BIOMETRICO, en Axia RH |
| RJ-7.1 | Responsabilidades de las personas | **Modificable** | Repite obligaciones de los apartados 3 a 5, que no cambian |
| RJ-7.2 | Responsabilidades de las jefaturas | Fijo | otro punto de la política las aplica a las personas exentas |
| RJ-7.3 | Recursos Humanos corrige y revisa por área | Fijo | la plataforma prepara esa revisión en cada periodo. El porcentaje de alerta se ajusta con COMPLIANCE_RJ_UMBRAL_EQUIPO_PCT, sin cambiar el texto |
| RJ-8.1-a, RJ-8.2 y RJ-8.3 (antes, RJ-8-a) | Datos personales, accesos y conservación | Fijo | los plazos y accesos los fijan la ley y el Reglamento |
| RJ-8.1-b (antes, RJ-8-b) | Ubicación de cada registro y datos biométricos (v1.7) | Con opciones | REGISTRO_GEOLOC y REGISTRO_BIOMETRICO, en Axia RH; con No, se omiten |
| RJ-9.2 (antes, RJ-9-a) | Cuándo se revisa | **Modificable** | Se pueden agregar fechas o causas. No procede quitar la revisión por cambios de la Ley o del Reglamento |
| RJ-9.1 (antes, RJ-9-b) | Acuse, negativa a firmar y cambios que piden firma | Fijo | sin acuse la política no se puede exigir |

**El texto y el sistema deben decir lo mismo.** Un solo numeral tiene parámetro:

| Clave | Variable | Parámetro | Valor base | Valores admitidos | Dónde se aplica |
|---|---|---|---|---|---|
| RJ-3.3-a | COMPLIANCE_RJ_AJUSTES | Lugar de espera | las áreas comunes | Texto de hasta 60 caracteres, con artículo | TXT-RJ-RECORDATORIO, en lugar de «las áreas comunes» |

**Notas para el generador.**
- Remisiones internas: 1.2 → 3.4, 4.2 a 4.5, 7.2, 8 y 9; 4.3 → 3.4; 5.1 → 3.1; 7.1 → 5; 7.2 → 5.2; 9.1 → 3, 4 y 5; y las del Anexo 1 (v1.7). Ninguna apunta a un numeral modificable.
- Las variables de Axia RH (sistema, comida y exención) no se capturan aquí: la pantalla lleva a su lugar.
- **Firma nueva** (5.1): si cambian los apartados 3, 4 o 5, y siempre que la regla nueva imponga una obligación.
- El apartado final «Reglas propias de la Empresa» va después del 9 y antes de la firma.

**Peticiones de prueba.**

| Petición | Resultado |
|---|---|
| «Que esperen en la caseta, no en el comedor» | Procede (RJ-3.3-a); cambia también el recordatorio |
| «Que lleguen 15 minutos antes para preparar su puesto» | No procede (RJ-3.2): es tiempo de trabajo. Alternativa: orden de tiempo extraordinario o cambio de horario |
| «Descontar el día a quien olvide registrar» | No procede: la Ley limita los descuentos y el tiempo trabajado se paga |
| «Que el olvido se avise a más tardar al día siguiente» | Procede (RJ-6.1-a) |
| «Eximir del registro a todo el personal administrativo» | No procede: solo los puestos de V4. Alternativa: eximir por persona a quien cumpla |
| «Que no se pague lo que no confirmen en tres días» | No procede (RJ-5.2): la falta de respuesta no quita el derecho al pago |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_RJ_ACUSE, COMPLIANCE_RJ_ACUSE_VIGENTE | Evento / calculada (persona) | Fecha, versión y tipo (Firma · Constancia de negativa, v1.7) / Sí-No | 5.1 (ER1) | Ninguno impreso; V8 y CMP-RJ-02 |
| COMPLIANCE_RJ_APARTADOS_CAMBIADOS | Evento (versión) | Lista | Calculada | Ninguno; 5.1 y Axia CYA |
| COMPLIANCE_RJ_CONFIRMACION | Evento (registro) | Estado y respuesta | 4.1 | TXT-RJ-PREGUNTA, TXT-RJ-RECORDATORIO, TXT-RJ-JEFATURA |
| COMPLIANCE_RJ_UMBRAL_EQUIPO_PCT | Configuración propia (empresa) | Porcentaje | 1 a 100; 10 | TXT-RJ-EQUIPO |
| COMPLIANCE_RJ_EXENCION_RIESGO | Evento (persona) | Aceptación | 2.3 | TXT-RJ-EXENCION-RIESGO; habilita COMP-RX |
| COMPLIANCE_RJ_AJUSTES (v1.4) | Configuración propia (empresa), solo Consultoría | Tabla: clave del numeral y valor | Lista cerrada de 17; cambia solo con un cambio aceptado | COMP-RJ 3.3 y TXT-RJ-RECORDATORIO |
| REGISTRO_BIOMETRICO, REPSE_EMPRESA (existentes; v1.7) | Empresa (Axia RH) | Sí/No | Las de Axia RH | COMP-RJ 6.2, 8.1 y Anexo 1; COMP-RJ 2.3 |
| COMPLIANCE_RJ_VENTANA_MIN (existente; v1.7) | Configuración propia (empresa) | Entero | V1, V9 y V10 | También COMP-RJ 5.4, con RIT_VENTANA_REGISTRO = No |
