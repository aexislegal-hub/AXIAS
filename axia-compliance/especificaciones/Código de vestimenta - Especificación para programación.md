# AXIA COMPLIANCE — CÓDIGO DE VESTIMENTA

**Especificación para programación v1.3** · 26/12/2026 (v1.2, 23/12/2026; v1.1 y v1.0, 22/12/2026) · Hilo 9 de Axia Compliance (código de vestimenta)

**Estado.** El modelo maestro está aprobado en revisión final (COMP-VS y COMP-VA v1.0, 22/12/2026; PR 124). Esta especificación sale de ese modelo. El usuario la aprobó el 22/12/2026 («Aprobados»), con los puntos propios EV1 a EV3 (sección 13) y los textos de 11.2, todos con la recomendación. La redactó el hilo 9 y se integró en `axia-compliance/especificaciones/` con autorización del Cerebro (PR 140). Lo demás aplica decisiones ya tomadas (W1 a W6, carátula, regla común de cambios del cliente).

**Cambios de la v1.3 (26/12/2026, Nota de Cerebro; revisión final, aprobada por el usuario el 26/12/2026; PR 207).** Van marcados «(v1.3)». COMP-VS v1.1 y COMP-VA v1.1: negativa a firmar y qué cambios piden firma (2.1, 5.1, V15); día casual solo con estándar Formal o Casual de negocios (V13); causas para negar un ajuste (2.2, V8); orientación que se agrega a un procedimiento (2.3); contenido que agrede o discrimina, al canal (2.4 y V14); constancia de la devolución (2.5); documentos de referencia (11.1); casos 25 a 38. Corrige la lista de 2.3: el 5.2 b) es de seguridad o higiene y no lleva orientación. Pide firma nueva (apartados 3 a 7 y 9). Análisis: `cortes/Corte - Revisión final del código de vestimenta.md`.

**Cambios de la v1.2 (23/12/2026, Nota de Cerebro; respuesta de Axia RH a RH-33 a RH-36).** Van marcados «(v1.2)». La publicación junto con el aviso de privacidad se comprueba en AVISO_PRIVACIDAD_PUBLICACION (1.3, 2.1 y 12.1); caso nuevo. Ningún texto cambia.

**Cambios de la v1.1 (22/12/2026, Nota de Cerebro; respuesta de Axia RH a RH-19 y RH-28).** El aviso de privacidad para personas trabajadoras ya cubre las solicitudes de ajuste (paquete de contratación, cambio 45; aprobado por el usuario) y RH-19 está atendido: cambian 1.3, 15.1 y 15.3. El consentimiento se sigue pidiendo en la solicitud (TXT-VS-CONSENTIMIENTO). Ningún texto cambia.

**Qué cubre y qué no.**
- **Cubre** lo que es propio de Axia Compliance:
  - la configuración, generación, revisión, firma, publicación y acuse de COMP-VS, con la carátula común;
  - la solicitud y la respuesta de ajustes (COMP-VA);
  - el registro de orientaciones y su paso a Recursos Humanos;
  - los avisos de flexibilización temporal;
  - las tareas de entrega y devolución de uniforme hacia Axia RH;
  - la tabla de marcas para que cada Empresa adapte su código (regla común);
  - el informe semestral, el tablero de la categoría «Código de vestimenta» y las integraciones.
- **No cubre:**
  - el resguardo del uniforme, el daño o la pérdida y los descuentos: son del RIT y de Axia RH;
  - el expediente disciplinario y la medida por la conducta 13: los lleva Axia RH; esta especificación solo abre la tarea y le entrega los datos;
  - el equipo de protección personal: NOM-017 de Axia NOMs y las instrucciones de seguridad de la Empresa;
  - las quejas por aplicación desigual: entran por el canal de denuncias (especificación del canal).
- **Precedencia.**
  - Accesos, perfiles, firma, bitácora, conservación y notificaciones: mandan las especificaciones de Axia Plataforma.
  - Carátula, encabezado, pie e historial: manda `modelos/Carátula de las políticas.md`.
  - Cómo adapta la Empresa el texto: manda `especificaciones/Cambios del cliente a las políticas - Regla común.md`; esta especificación solo aporta su tabla de marcas (sección 5.6).
  - Expediente disciplinario y resguardo: manda Axia RH.
  - Procedimiento, estados, plazos, validaciones y textos de este código: manda esta.
  - Si chocan, el programador no elige: reporta a AEXIS. Los choques conocidos están en la sección 15.

**Fuente normativa** (verificada en el corte del hilo 9; [PV] = por verificar).
- LFT: arts. 56, 110, 132, frs. III y VI, 133, frs. I, IV, V y XIV, 134, frs. II y VI, 135, fr. X, 423, fr. X, y 517, fr. I (última reforma DOF 14/05/2026) [V: 26/12/2026]; arts. 3o. y 516 [S].
- LGIPD, art. 2, fr. II: ajustes razonables que no impongan una carga desproporcionada o indebida [V: 26/12/2026].
- LFPED, art. 1, frs. I, III y III Bis, y art. 9, frs. XVI, XXII Ter y XXV (última reforma DOF 14/11/2025, cotejada el 26/12/2026): discriminación es la distinción que «no sea objetiva, racional ni proporcional», con la apariencia física entre los motivos [V].
- SCJN, Primera Sala, ADR 4865/2018 (30/10/2019): tatuaje protegido; restricción válida de contenido de odio con actuación gradual [V].
- LFPDPPP (2025), arts. 2, fr. VI, 8, 9 y 12: los datos sobre religión, salud, origen étnico e identidad de género son sensibles y requieren consentimiento expreso y por escrito [V: 26/12/2026].
- NOM-017-STPS-2024 (equipo de protección) [S].
- RIT de Axia RH v2.1: arts. 4, 44 a 46, 27, 49, 73 y 74, transitorio quinto; conductas 13, 21, 29, 30, 36 y 39.

---

## 0. Convenciones

- **Variables.** Nombres canónicos del diccionario único v1.31. Las del corte del hilo 9 (sección VIII) están pedidas a Axia Plataforma (PL-17, 22/12/2026); las nuevas de esta especificación están en 12.3. Mientras no se registren, se programan con el nombre propuesto.
- **Textos.** `{{VARIABLE}}` y `[SI …] … [FIN SI]`. Las marcas y las notas entre corchetes de los modelos nunca se imprimen. Los numerales que se citan son los de COMP-VS v1.1 (v1.3); son los mismos de la v1.0.
- **Días.** «Días hábiles» son los de la Empresa (notificaciones de Axia Plataforma). «Mes» es mes calendario.
- **Jefatura.** PERSONA_JEFATURA del puesto de la persona en la fecha del hecho. **Dirección del área:** DIRECTOR_AREA. **RH:** usuario con perfil de Recursos Humanos de la Empresa.
- **Arial** en todos los documentos generados. Ningún documento que recibe la Empresa lleva marca AEXIS ni Axia.

---

## 1. Arquitectura

### 1.1 Activación

| Condición | Qué se genera |
|---|---|
| LINEA_ESTADO de Axia Compliance = Activa y RIT_ESTADO ≠ vacío | COMP-VS (por empresa y versión); COMP-VA (por solicitud); orientaciones, avisos de flexibilización y tareas de uniforme |
| LINEA_ESTADO de Axia Compliance = Activa y RIT_ESTADO vacío | Se puede configurar, pero no generar: el código desarrolla el RIT (V1) |
| LINEA_ESTADO de Axia Compliance ≠ Activa | Nada de este bloque. Axia RH sigue con la alerta del transitorio quinto y no ofrece la conducta 13 (RH-19 e) |

### 1.2 Bloques

1. **Implantación** (por empresa, una vez y en cada versión): configuración, generación, revisión, firma, publicación y acuse (2.1; pantalla 3.1).
2. **Ajustes** (por persona): COMP-VA (2.2; pantallas 3.2 y 3.4).
3. **Orientaciones** (por hecho): registro, aviso a la persona y paso a RH (2.3 y 2.4; pantallas 3.3 y 3.4).
4. **Uniforme:** tareas de entrega y devolución hacia el resguardo de Axia RH (2.5).
5. **Flexibilización temporal:** avisos generales (2.6).
6. **Cumplimiento:** informe semestral, tablero y plan anual (2.7; sección 8).

### 1.3 Dependencias

| Necesita | De | Si no está |
|---|---|---|
| Firma electrónica con código | Axia Plataforma | Firma autógrafa con escaneo cargado |
| Carátula, «Revisada» e historial (COMPLIANCE_POL_*) | Axia Plataforma (PL-19) y Axia RH (RH-21) | El documento se genera sin carátula y con la línea de versión al inicio del texto; nunca se publica sin versión ni fecha |
| Registro de políticas y acuses; alerta del transitorio quinto | Axia RH (RH-19 a) | El tablero calcula el porcentaje de firmas por su cuenta (CMP-VS-02) |
| Conducta 13 ligada a COMP-VS y bloqueada sin acuse | Axia RH (RH-19 b y e) | El botón «Iniciar procedimiento» (2.4) solo se muestra con acuse vigente (5.2) y abre el expediente sin conducta precargada |
| Resguardo con prendas y devolución sin bloqueo del finiquito | Axia RH (RH-19 d) | Las tareas de 2.5 se muestran a RH como recordatorio, sin enlace al resguardo |
| Variables de configuración y formulario COMP-VA | Axia Plataforma (PL-17) | Se programan con el nombre propuesto |
| Aviso de privacidad que cubra los datos sensibles de COMP-VA | Axia RH (RH-28 c; atendido, v1.1) | COMP-VS se publica junto con el aviso ajustado, con registro de lectura; así queda siempre antes de la primera COMP-VA. (v1.2) El sistema lo comprueba en AVISO_PRIVACIDAD_PUBLICACION («ajustes de vestimenta»). A quien no lo haya leído se le muestra al abrir la solicitud, sin impedírsela. El consentimiento expreso de 2.2, paso 1, se pide siempre |
| Guía para jefaturas | Axia CYA (CYA-7) | El indicador CMP-VS-05 se muestra «Sin dato» |
| Tabla de marcas y «Pedir un cambio» | Axia Plataforma (PL-22) | Rige la regla común, 2.3: solo opciones y agregar |

---

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Configuración: COMPLIANCE_VS_ESTANDAR, COMPLIANCE_VS_DIA_LIBRE (v1.3: solo con Formal o Casual de negocios, V13), COMPLIANCE_VS_PUESTOS_UNIFORME, COMPLIANCE_VS_APARIENCIA (al elegir «Cubrir en atención a terceros», TXT-VS-APARIENCIA y COMPLIANCE_VS_PUESTOS_ATENCION obligatoria), COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE y COMPLIANCE_VS_MESES_ORIENTACION | Consultoría AEXIS con el Administrador de la Empresa | Variables con fecha y usuario; si eligió la segunda opción de apariencia, quién vio TXT-VS-APARIENCIA y cuándo |
| 2 | Generación de COMP-VS en Borrador, con la carátula | Sistema | Documento en Borrador |
| 3 | Fecha de vigencia (COMPLIANCE_VS_FECHA), resumen del cambio desde la versión 2, «Revisada» y firma del representante legal (carátula, 3.2 a 3.4) | Administrador de la Empresa; firma REP_NOMBRE | COMPLIANCE_POL_REVISO_*; estado Firmada por la Empresa |
| 4 | Publicación en el portal de todas las Personas Trabajadoras activas. (v1.2) Si la versión vigente de AVISO_PRIVACIDAD_PUBLICACION no incluye «ajustes de vestimenta», el aviso ajustado se publica en el mismo acto | Sistema | Estado Publicada |
| 5 | Acuse con firma de todas las personas (W6; excepción de EV3; v1.3: qué cambios piden firma, 5.1) o constancia de negativa (v1.3) | Cada persona en su portal; RH, la constancia | COMPLIANCE_VS_ACUSE por persona y versión |

- **Negativa a firmar (v1.3; COMP-VS 12.1).** RH la registra con fecha y dos testigos, con el bloque común de negativa de Axia RH (RIT, 4.6); el documento queda a disposición de la persona en su portal. Vale como acuse desde su fecha, nunca hacia atrás (5.1). Negarse no es falta ni abre expediente. Si la persona firma después, se conservan los dos registros y rige la primera fecha.
- **Altas nuevas:** COMP-VS llega como pendiente de firma con el paquete de bienvenida.
- **Versión nueva:** todo cambio de configuración que cambie el texto impreso genera un Borrador de versión nueva (COMPLIANCE_VS_VERSION + 1) y guarda los apartados que cambiaron (COMPLIANCE_VS_APARTADOS_CAMBIADOS). Lo mismo con los cambios aceptados por la regla común. Todas las variables de configuración de 2.1 se imprimen (apartados 3, 5, 7, 8.3 y 10.3), así que cualquier cambio de configuración genera versión.
- **Puesto nuevo o dado de baja en el organigrama:** si estaba en una de las listas, el sistema avisa a RH y al Administrador que la lista impresa ya no coincide, y propone el Borrador. No lo genera solo.

### 2.2 Solicitud y respuesta de ajuste (COMP-VA)

| Paso | Qué pasa | Quién |
|---|---|---|
| 1 | Solicitud en el portal: motivo (lista cerrada de COMP-VA), ajuste (texto, hasta 300 caracteres, con TXT-VS-MOTIVO), duración (temporal con fecha o permanente) y, si el motivo es Salud, constancia médica (archivo obligatorio). Antes de enviar, la persona acepta TXT-VS-CONSENTIMIENTO; sin aceptarlo no se envía | Persona Trabajadora |
| 2 | El sistema fija la fecha límite (5.4), asigna la respuesta a RH (V9) y marca el ajuste «En trámite». La jefatura ve en «Vestimenta del equipo» el ajuste pedido, sin el motivo (TXT-VS-AJUSTE-EQUIPO) | Sistema |
| 3 | Mientras está En trámite, la persona puede usar el ajuste (COMP-VS 8.3). Si la jefatura considera que choca con una regla de seguridad, lo informa a RH desde la misma pantalla; RH puede marcar «Suspendido por seguridad mientras se responde» (COMPLIANCE_VA_SUSPENSION), lo que se notifica a la persona y a la jefatura | Jefatura y RH |
| 4 | Respuesta: Autorizado · Autorizado con alternativa (texto obligatorio) · No autorizado (v1.3: causa, explicación y alternativas revisadas, obligatorias). Firma de RH | RH |
| 5 | La persona firma de recibido. Sin firma en 5 días hábiles, la respuesta surte efecto igual y queda la constancia de notificación | Persona Trabajadora |
| 6 | Ajuste temporal: vence el día indicado; 5 días antes, aviso a la persona (TXT-VS-VENCE). Para seguir, presenta una solicitud nueva | Sistema |

- **Sin respuesta en plazo:** el día límite, aviso a RH; al vencer, aviso al Administrador de la Empresa. El ajuste sigue «En trámite» y la persona puede seguir usándolo (8.3). No hay autorización ni negativa tácitas.
- **Cancelación:** la persona puede retirar su solicitud mientras está En trámite. La baja de la persona cancela las que estén En trámite.
- **Solicitud presentada en papel:** RH la captura con el escaneo firmado; (v1.3) COMP-VA ya trae impreso el consentimiento y la firma lo acredita.
- **Cambio de puesto o de tareas (v1.3):** si la persona tiene un ajuste permanente, tarea a RH para revisar si choca con las reglas de seguridad del puesto nuevo. Mientras tanto, el ajuste sigue vigente.

### 2.3 Orientación (COMP-VS 10.1 a 10.3 y 10.7)

| Paso | Qué pasa | Quién |
|---|---|---|
| 1 | Si se corrigió en el momento, no se registra nada (10.2) | Jefatura |
| 2 | Si no se pudo corregir y no es de seguridad ni de higiene, registro el mismo día: persona, numeral del código (lista: 3.1, 3.2, 4.1, 4.2, 4.3, 4.4, 5.2 a, 5.3, 7.3, 7.5, 9.1, 9.2, 9.3), descripción breve (hasta 300 caracteres, con TXT-VS-ORIENTACION) y si la persona se negó a corregir. **Sin campo de archivo ni de imagen** (10.7) | PERSONA_JEFATURA, DIRECTOR_AREA o RH |
| 3 | Si la persona tiene un ajuste Autorizado, Autorizado con alternativa o En trámite, el sistema muestra TXT-VS-AJUSTE-AVISO y pide confirmar que la orientación no se refiere al ajuste (V5) | Sistema |
| 4 | Aviso a la persona en su portal (TXT-VS-AVISO-PERSONA) con la regla y la descripción; puede agregar un comentario en 5 días hábiles, que se guarda con la orientación (EV1) | Sistema y Persona Trabajadora |
| 5 | La orientación queda Vigente por COMPLIANCE_VS_MESES_ORIENTACION meses y luego se borra (5.5) | Sistema |

- **Antes de que la persona firme el código:** se puede registrar la orientación, pero no pasa a RH como reincidencia ni habilita el procedimiento (5.2; transitorio quinto).
- **Seguridad o higiene de la tarea (6.2 y 5.2 b; v1.3):** no se registra aquí. La jefatura da la prenda u otra tarea, sin descuento. Si la persona se niega, el caso es de equipo de protección y va por la ruta del RIT (conducta 29, o 30 si es cabello, joyas o ropa suelta cerca de maquinaria), fuera de este bloque.
- **Otra tarea ese día (v1.3; 10.3):** es decisión de la jefatura; no se registra como cambio de puesto ni afecta el salario.

### 2.4 Reincidencia y negativa (COMP-VS 10.6)

| Disparador | Qué pasa |
|---|---|
| Segunda orientación por el mismo numeral mientras la primera está Vigente | La orientación nueva queda «Turnada a RH» y RH recibe TXT-VS-REINCIDENCIA |
| Orientación con «Se negó a corregir» = Sí | Igual, el mismo día |
| Negativa a cubrir un contenido del 5.2 a | (v1.3) El sistema pregunta a la jefatura si el contenido agrede o discrimina a otras personas. **Sí:** muestra TXT-VS-CANAL-JEFATURA con el enlace al canal; la orientación pasa a «Se atiende por el canal» y no se turna a RH. **No:** igual que la fila anterior, con TXT-VS-CONTENIDO |

RH resuelve con uno de tres botones (v1.3):
- **«Iniciar procedimiento»** (solo con COMPLIANCE_VS_ACUSE_VIGENTE = Sí; si no, TXT-VS-SINACUSE): abre el expediente disciplinario de Axia RH con EXP_ORIGEN = «Código de vestimenta», la conducta 13 precargada (RH puede cambiarla) y EXP_FECHA_CONOCIMIENTO_JEFATURA = fecha de la orientación turnada. Las orientaciones vigentes se adjuntan como **prueba de que la persona conocía la regla**, nunca como antecedente disciplinario ni para graduar la medida. La orientación pasa a «Procedimiento iniciado».
- **«Se atiende por el canal» (v1.3):** si RH advierte que el contenido agrede o discrimina a otras personas. No guarda el folio de la denuncia ni abre expediente. El sistema no permite un expediente de la conducta 13 por esa misma orientación.
- **«No iniciar»**, con una nota breve obligatoria. La orientación pasa a «Sin procedimiento» y sigue su plazo.

(v1.3) No resuelve quien registró la orientación ni la persona orientada: lo hace otro usuario de RH o, si no hay, el Administrador de la Empresa, que en ese caso ve solo esa orientación (V14).

Sin resolución de RH en 5 días hábiles, aviso al Administrador de la Empresa con la fecha límite de prescripción que calcule Axia RH.

### 2.5 Uniforme (COMP-VS 7.2 y 7.6)

- **Entrega:** cuando una persona entra a un puesto de COMPLIANCE_VS_PUESTOS_UNIFORME (alta o cambio de puesto), tarea a RH «Entregar uniforme y firmar resguardo» (TXT-VS-ENTREGA), enlazada al resguardo de Axia RH.
- **Devolución:** al registrarse la baja, o el cambio a un puesto fuera de la lista, tarea a RH «Recibir uniforme» (TXT-VS-DEVOLUCION). (v1.3) Al cerrarla, la persona recibe la constancia que emite el resguardo de Axia RH. La tarea **no bloquea el finiquito ni genera descuento**; si queda abierta, se registra como pendiente del resguardo.
- **Nada de este bloque calcula costos, cobros ni descuentos** (W4).

### 2.6 Flexibilización temporal (COMP-VS 11)

RH o el Administrador de la Empresa publica un aviso general con fecha de inicio, fecha de fin (obligatoria, máximo 6 meses) y la regla relajada, con la plantilla TXT-VS-FLEX. Se notifica en el portal; no pide firma, no genera versión ni entra al historial de la carátula. Se retira solo al vencer. Puede haber un aviso vigente a la vez.

### 2.7 Informe semestral (COMP-VS 12.3)

Por semestre cerrado, para RH y el Administrador de la Empresa: orientaciones por numeral, área y sexo (TRAB_SEXO); turnadas a RH; procedimientos iniciados y no iniciados; ajustes pedidos, autorizados, con alternativa y no autorizados, en total (el desglose por motivo solo a nivel Empresa); tiempo medio de respuesta. Celdas con menos de 3 personas se muestran «<3». Sin nombres. RH lo marca como revisado (COMPLIANCE_VS_REVISION_SEMESTRE); si una regla se aplica de forma desigual, el sistema le ofrece pedir un cambio del código (regla común) o una nueva versión de la configuración.

---

## 3. Pantallas

### 3.1 «Código de vestimenta» (implantación; Consultoría AEXIS y Administrador de la Empresa)
Configuración de 2.1, paso 1, con vista previa del texto; estado del documento; historial de versiones; «Pedir un cambio» junto a cada numeral (regla común); avisos de flexibilización; informe semestral agregado; tablero.

### 3.2 «Mi código de vestimenta» (portal de la Persona Trabajadora)
El código vigente y su firma; el aviso de flexibilización vigente; «Pedir un ajuste» y mis ajustes con su estado y vigencia; mis orientaciones vigentes con su comentario (EV1); enlace al canal de denuncias (CANAL_DENUNCIAS) con TXT-VS-CANAL.

### 3.3 «Vestimenta del equipo» (jefaturas y dirección del área)
Registrar orientación; orientaciones que registré, con su estado; ajustes vigentes y en trámite de mi equipo, solo con el ajuste y su vigencia; «Informar a RH que este ajuste choca con una regla de seguridad».

### 3.4 «Vestimenta» (RH)
Bandeja de COMP-VA con fecha límite; orientaciones turnadas por resolver; todas las orientaciones vigentes; tareas de uniforme; avisos de flexibilización; informe semestral.

---

## 4. Estados

### 4.1 Documento COMP-VS
Los comunes de las políticas: Borrador → Revisada → Firmada por la Empresa → Publicada → Sustituida (al publicarse la versión siguiente).

### 4.2 Solicitud COMP-VA (COMPLIANCE_VA_ESTADO)

| Estado | Entra cuando | Sale a |
|---|---|---|
| En trámite | Se envía | Autorizado; Autorizado con alternativa; No autorizado; Cancelado |
| Autorizado / Autorizado con alternativa | RH responde y firma | Vencido (temporal); Cancelado (baja) |
| No autorizado | RH responde y firma | — |
| Vencido | Llega la fecha del ajuste temporal | — |
| Cancelado | La persona la retira o causa baja | — |

COMPLIANCE_VA_SUSPENSION (Sí/No, con fecha y usuario) solo existe En trámite y se borra con la respuesta.

### 4.3 Orientación (COMPLIANCE_VS_ORIENTACION_ESTADO)

| Estado | Entra cuando | Sale a |
|---|---|---|
| Vigente | Se registra | Turnada a RH; Se atiende por el canal (v1.3); Vencida |
| Turnada a RH | Reincidencia o negativa (2.4) | Procedimiento iniciado; Sin procedimiento; Se atiende por el canal (v1.3) |
| Se atiende por el canal (v1.3) | La jefatura o RH señala que el contenido agrede o discrimina a otras personas | Vencida |
| Procedimiento iniciado | RH abre el expediente | — (la copia sigue al expediente) |
| Sin procedimiento | RH decide no iniciar | Vencida |
| Vencida | Pasan COMPLIANCE_VS_MESES_ORIENTACION meses desde el registro | Se borra (5.5) |

---

## 5. Reglas de cálculo

### 5.1 Acuse vigente
(v1.3) COMPLIANCE_VS_ACUSE_VIGENTE(persona) = Sí si la persona firmó la versión Publicada vigente, **o** una anterior y desde entonces ninguna versión cambió los apartados 3 a 7 o 9 ni agregó una obligación en otro (COMP-VS 12.1). Si una versión agrega una obligación en otro apartado, lo dice COMPLIANCE_CAMBIO_OBLIGA (regla común, 6.5) o lo marca Consultoría al publicarla. Un cambio de razón social o de la lista de referencias no pide firma (carátula, 3.13 y 4.5).

- **Excepción (EV3):** si lo único que cambió en esos apartados es la lista de puestos de 7.1, conserva su acuse quien firmó la anterior y no está en un puesto agregado o quitado.
- **Constancia de negativa (v1.3):** esta regla la admite. Con fecha, dos testigos y archivo cuenta como acuse de esa versión desde su fecha, también para las conductas 13 y 21, CMP-VS-02 y el transitorio quinto. En pantallas, tablero y exportaciones nunca aparece como firma.
- Los apartados se identifican por su clave de plantilla, no por el número impreso: si no se imprime el 7, los siguientes se renumeran.

### 5.2 Conducta 13 y conducta 21
- Axia RH solo ofrece la conducta 13 (no portar la vestimenta conforme al código) cuando COMPLIANCE_VS_ACUSE_VIGENTE = Sí (RH-19 e).
- El uso del uniforme fuera del trabajo (7.5) no es la conducta 13: es la conducta 21 (incumplir una política con acuse), con la misma condición.
- Una regla propia de la Empresa que imponga una obligación nueva exige firma nueva (regla común, 6.5).

### 5.3 Quién responde un ajuste
RH. Si quien pide el ajuste tiene perfil de RH, responde otro usuario de RH o el Administrador de la Empresa (V9).

### 5.4 Fechas límite
- Respuesta de COMP-VA: fecha de envío + COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE días hábiles.
- Comentario de la persona a una orientación: fecha del aviso + 5 días hábiles.
- Resolución de RH de una orientación turnada: fecha en que se turnó + 5 días hábiles.
- Vigencia de la orientación: fecha de registro + COMPLIANCE_VS_MESES_ORIENTACION meses.

### 5.5 Conservación (TABLA_CONSERVACION; EV2)

| Documento | Plazo | Inicio |
|---|---|---|
| COMP-VS y sus acuses | Mientras esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años después de sustituida | Fecha de sustitución |
| COMP-VA autorizada (con o sin alternativa) | Mientras dure el ajuste y 1 año después | Vencimiento, cancelación o baja |
| COMP-VA no autorizada o cancelada | 1 año | Fecha de la respuesta o de la cancelación |
| Constancia médica de COMP-VA | Igual que su COMP-VA | — |
| Orientación | COMPLIANCE_VS_MESES_ORIENTACION meses; la que pasó a procedimiento sigue al expediente de Axia RH | Fecha de registro |
| Aviso de flexibilización | 1 año | Fecha de fin |
| Aceptación de TXT-VS-APARIENCIA | Mientras la opción esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años después | Cambio de la opción |
| Informe semestral (agregado) | Mientras exista la Empresa | — |

Al vencer, se borra o se anonimiza conforme a la especificación de conservación de Axia Plataforma.

### 5.6 Tabla de marcas (cambios del cliente; regla común, sección 2)

Las opciones (cambiar una variable dentro de su rango) siempre se pueden usar, aunque el numeral sea fijo. Esta tabla viene del corte de la regla común (VI.1), aprobado con el PR 133; aquí se le asignan claves y motivos.

| Clave | Numeral | Marca | Motivo que ve la Empresa (si es fijo) |
|---|---|---|---|
| VS-OBJ | 1.1 | Fijo | Dice que el código desarrolla el Reglamento y no lo modifica |
| VS-AMB | 1.2 | Modificable | — |
| VS-EPP | 1.3 | Fijo | Protege la seguridad: el equipo de protección se rige por sus propias instrucciones |
| VS-IGU, VS-RAZ, VS-NOOB, VS-PRIV | 2.1 a 2.4 | Fijo | Protege la igualdad de trato y la dignidad de las personas |
| VS-EST | 3.1, cuál estándar | Con opciones | — |
| VS-EST-PR | 3.1, prendas de cada estándar | Modificable | — |
| VS-CAS | 3.2 | Con opciones | — |
| VS-UNI-SUS | 3.3 | Con opciones | — |
| VS-COM-1 | 4.1 | Modificable | — |
| VS-COM-2 | 4.2 | Fijo | Protege a las demás personas de mensajes ofensivos o discriminatorios |
| VS-COM-3, VS-COM-4 | 4.3 y 4.4 | Modificable | — |
| VS-APA-1, VS-APA-2, VS-APA-3 | 5.1, 5.2 y 5.3 | Con opciones | — |
| VS-SEG-1, VS-SEG-2 | 6.1 y 6.2 | Fijo | Protege la seguridad de las personas |
| VS-UNI-1 | 7.1 | Con opciones | — |
| VS-UNI-2 | 7.2 | Fijo | Aplica el resguardo del Reglamento y la igualdad en las variantes |
| VS-UNI-3 | 7.3 | Modificable | — |
| VS-UNI-4 | 7.4 | Fijo | Aplica el Reglamento en daño y pérdida |
| VS-UNI-5 | 7.5 | Modificable | — |
| VS-UNI-6 | 7.6 | Fijo | Aplica el resguardo del Reglamento |
| VS-AJU-1 a VS-AJU-5 | 8.1 a 8.5 | Fijo | Protege los derechos de no discriminación y la confidencialidad de datos sensibles |
| VS-CLI-1 | 9.1 | Fijo | Protege a las personas frente a reglas discriminatorias de terceros |
| VS-CLI-2, VS-CLI-3 | 9.2 y 9.3 | Modificable | — |
| VS-APL-1 a VS-APL-8 | 10.1 a 10.8 | Fijo | Describe lo que ejecuta la plataforma y aplica el Reglamento; evita sanciones fuera del catálogo |
| VS-FLX | 11.1 | Modificable | — |
| VS-DIF-1 a VS-DIF-3 | 12.1 a 12.3 | Fijo | Aplica el Reglamento (firma y obligatoriedad) |

- **Apartados que se pueden quitar completos (regla común, 2.4):** ninguno; el 11 tiene un solo numeral modificable y puede quitarse.
- **Preguntas de la revisión que más se activan aquí:** la 3 (crear una sanción o un descuento), la 4 (trasladar el costo del uniforme), la 5 (trato distinto por sexo, religión o apariencia) y la 6 (fotografías). Un cambio que agregue reglas de apariencia más allá de las dos opciones se revisa con la 5: si es una prohibición general, es «No procede»; si es discutible, «Procede con advertencia».
- **COMP-VA:** solo opciones (regla común, sección 3).

---

## 6. Validaciones

| # | Regla | Efecto |
|---|---|---|
| V1 | Generar COMP-VS sin RIT_ESTADO o sin COMPLIANCE_VS_ESTANDAR | Bloqueo |
| V2 | COMPLIANCE_VS_APARIENCIA = Cubrir en atención a terceros con COMPLIANCE_VS_PUESTOS_ATENCION vacía, o sin haber visto TXT-VS-APARIENCIA | Bloqueo |
| V3 | Un puesto de las listas que ya no existe o no está vigente | Aviso y propuesta de Borrador (2.1) |
| V4 | Orientación para una persona inactiva, para uno mismo o por quien no es su jefatura, su dirección del área ni RH | Bloqueo |
| V5 | Orientación a una persona con ajuste vigente o en trámite | Aviso TXT-VS-AJUSTE-AVISO y confirmación obligatoria |
| V6 | Descripción de la orientación con palabras de salud, embarazo, religión u orientación sexual (lista mantenida por AEXIS) | Aviso TXT-VS-DESCRIPCION; no bloquea |
| V7 | COMP-VA por Salud sin constancia, o sin aceptar TXT-VS-CONSENTIMIENTO | Bloqueo del envío |
| V8 | (v1.3) «No autorizado» sin causa, explicación o alternativas revisadas; «Autorizado con alternativa» sin alternativa | Bloqueo |
| V9 | Quien responde un COMP-VA es quien lo pidió | Reasignación (5.3) |
| V10 | «Iniciar procedimiento» sin acuse vigente | Bloqueo con TXT-VS-SINACUSE |
| V11 | Aviso de flexibilización sin fecha de fin, con más de 6 meses o encimado con otro vigente | Bloqueo |
| V12 | Ajuste temporal con fecha anterior a la solicitud | Bloqueo |
| V13 (v1.3) | COMPLIANCE_VS_DIA_LIBRE con estándar Casual o Libre con mínimos | No se ofrece; si ya estaba capturada, se conserva sin imprimirse y se avisa |
| V14 (v1.3) | Quien resuelve una orientación turnada es quien la registró o la persona orientada | Reasignación (2.4) |
| V15 (v1.3) | Constancia de negativa sin fecha, con fecha futura, sin dos testigos distintos entre sí y de la persona, o sin archivo | Bloqueo |

---

## 7. Plazos y avisos

| Aviso | A quién | Cuándo |
|---|---|---|
| Código publicado, pendiente de firma | Todas las personas | Al publicar; recordatorio a los 5 y 10 días hábiles |
| Firmas pendientes | RH | A los 15 días hábiles de publicado, con la lista |
| Nueva solicitud de ajuste | RH | Al enviarse |
| Respuesta por vencer / vencida | RH / Administrador de la Empresa | El día límite / al día siguiente |
| Respuesta de ajuste | Persona y jefatura (solo el ajuste) | Al firmar RH |
| Ajuste temporal por vencer | Persona | 5 días antes (TXT-VS-VENCE) |
| Orientación registrada | Persona | Al registrarse (TXT-VS-AVISO-PERSONA) |
| Orientación turnada | RH | El mismo día (TXT-VS-REINCIDENCIA) |
| Orientación sin resolver | Administrador de la Empresa | 5 días hábiles después de turnada |
| Entrega o devolución de uniforme | RH | Al alta, cambio de puesto o baja |
| Lista de puestos desactualizada | RH y Administrador | Al cambiar el organigrama (V3) |
| Aviso de flexibilización | Todas las personas | Al publicarse |
| Informe semestral listo | RH y Administrador | Primer día hábil del semestre siguiente |

---

## 8. Tablero de cumplimiento y plan anual

**Categoría:** «Código de vestimenta».

| ID | Obligación | Fuente | Cumple con | Regularizable (plan anual) | Referencia del plan |
|---|---|---|---|---|---|
| CMP-VS-01 | Código publicado | RIT, arts. 49 y 73; transitorio quinto [OBL para aplicar la conducta 13] | COMP-VS Publicado | Sí | 1 mes |
| CMP-VS-02 | Firmas | RIT, art. 73 [OBL]; W6 | 100 % de personas con COMPLIANCE_VS_ACUSE_VIGENTE (cuenta la constancia de negativa, v1.3); ámbar desde 90 % | Sí | 1 mes |
| CMP-VS-03 | Ajustes respondidos en plazo | COMP-VS 8.3 | Ningún COMP-VA En trámite con la fecha límite vencida | No (operativa) | — |
| CMP-VS-04 | Revisión semestral | COMP-VS 12.3 [REC] | Informe del último semestre marcado como revisado por RH | Sí | 1 mes |
| CMP-VS-05 | Guía para jefaturas | CYA-7 [REC] | Dato de Axia CYA | No (la programa Axia CYA) | — |

Los ajustes, motivos y orientaciones **no entran** al tablero más que como conteo.

---

## 9. Integraciones

### 9.1 Axia RH
- **Registro de políticas (RH-19 a):** COMP-VS con versión, fecha y acuses por persona, incluidas las constancias de negativa (v1.3); cuenta para el transitorio quinto y para la conducta 21.
- **Expediente disciplinario (RH-19 b y e):** recibe la apertura de 2.4 (EXP_ORIGEN, conducta 13 precargada, EXP_FECHA_CONOCIMIENTO_JEFATURA y las orientaciones como prueba de conocimiento); lee COMPLIANCE_VS_ACUSE_VIGENTE.
- **Resguardo (RH-19 d):** recibe las tareas de 2.5; la devolución pendiente no bloquea el finiquito.
- **Lee:** PUESTO, AREA, TRAB_SEXO, PERSONA_JEFATURA, DIRECTOR_AREA, el organigrama vigente, BAJA_FECHA y RIT_ESTADO.

### 9.2 Axia NOMs
Sin integración de datos. Aviso del 22/12/2026: la ropa que es equipo de protección queda en la NOM-017; si su análisis de riesgos fija reglas de cabello, vello facial o joyería, se remite a ellas sin copiarlas.

### 9.3 Axia CYA
- CYA-7: guía para jefaturas al asumir la jefatura y con cada versión cuyo COMPLIANCE_VS_APARTADOS_CAMBIADOS incluya 2, 5 o 10. Sin curso para todo el personal.
- Lectura de constancias como en las demás políticas: POLCAP_VIGENCIA_ESTADO (Nota de Cerebro del 19/12/2026, CA6).

### 9.4 Axia Plataforma
- Firma electrónica (COMP-VS, acuses, COMP-VA).
- Carátula e historial (PL-19); «Pedir un cambio» y tabla de marcas (PL-22).
- Bitácora: cada consulta de un COMP-VA, de su constancia médica y de una orientación.
- Conservación (5.5). Notificaciones (sección 7).

---

## 10. Privacidad y accesos

| Quién | Ve | No ve |
|---|---|---|
| Persona Trabajadora | El código; sus ajustes con motivo y constancia; sus orientaciones (EV1) | Lo de otras personas |
| Jefatura y dirección del área | Ajustes vigentes y en trámite de su equipo, solo ajuste y vigencia; las orientaciones que registró | Motivo y constancia de los ajustes; orientaciones registradas por otras personas; informe semestral |
| RH | Todo COMP-VA con motivo y constancia; todas las orientaciones; informe semestral | — |
| Administrador de la Empresa | Configuración, documento, tablero, informe semestral agregado | Ajustes y orientaciones individuales |
| Consultoría AEXIS | Configuración, documento, tablero, informe agregado | Ajustes y orientaciones individuales, salvo soporte con bitácora |

- El motivo y la constancia de COMP-VA son **datos sensibles** (religión, salud, identidad de género, origen étnico): consentimiento expreso al enviar (TXT-VS-CONSENTIMIENTO), acceso mínimo, bitácora y conservación de 5.5. La constancia nunca debe traer diagnóstico; si lo trae, RH puede pedir otra sin diagnóstico y borrar la primera.
- Las orientaciones no llevan imágenes (10.7; V4 y 2.3, paso 2).

---

## 11. Documentos

### 11.1 Catálogo

| Código | Documento | Modelo | Genera | Firma o acuse | Folio | Conservación |
|---|---|---|---|---|---|---|
| COMP-VS | Código de vestimenta | `modelos/Código de vestimenta (COMP-VS).md`, con la carátula común y su Anexo 1, documentos de referencia (v1.3) | Sistema, por empresa y versión | Representante legal; firma de todas las personas (W6; 5.1) o constancia de negativa (v1.3) | No; versión | 5.5 |
| COMP-VA | Solicitud y respuesta de ajuste al código de vestimenta | `modelos/Solicitud y respuesta de ajuste al código de vestimenta (COMP-VA).md` | Sistema, por solicitud | Persona (solicitud y recibido); RH (respuesta) | COMP-VA | 5.5 |

### 11.2 Textos del sistema (plantillas cerradas; aprobados por el usuario el 22/12/2026)

| Clave | Texto |
|---|---|
| TXT-VS-APARIENCIA | «Con esta opción, en los puestos que elija, las personas deberán cubrir sus tatuajes visibles y retirar perforaciones mientras atienden a clientes o público. La ley considera discriminatoria la distinción por apariencia física que no sea objetiva, racional ni proporcional, y no hay un criterio judicial que respalde esta regla por imagen. Úsela solo en puestos con trato directo con terceros y aplíquela igual a todas las personas del puesto.» |
| TXT-VS-CONSENTIMIENTO | «Para atender tu solicitud, Recursos Humanos tratará el motivo que indicas y, en su caso, tu constancia médica. Son datos sensibles: solo los verá Recursos Humanos, tu jefatura solo conocerá el ajuste, y se conservarán el tiempo que fija la Empresa. Al enviar, das tu consentimiento expreso para ese tratamiento.» |
| TXT-VS-MOTIVO | «Describe el ajuste que necesitas, no tu condición. Si es por salud, basta una constancia médica que diga la necesidad y su duración, sin diagnóstico.» |
| TXT-VS-AJUSTE-EQUIPO | «{{TRAB_NOMBRE}} tiene un ajuste al código de vestimenta: {{ajuste}}, {{vigencia}}. Respétalo. Si crees que choca con una regla de seguridad, infórmalo a Recursos Humanos.» |
| TXT-VS-AJUSTE-AVISO | «Esta persona tiene un ajuste autorizado o en trámite. Confirma que tu observación no se refiere a ese ajuste.» |
| TXT-VS-ORIENTACION | «Describe solo la prenda o el detalle y la regla que no se cumple. No escribas opiniones, ni datos de salud, religión o vida personal. No se adjuntan fotografías.» |
| TXT-VS-DESCRIPCION | «Tu descripción menciona un dato personal sensible. Revísala: describe solo la prenda o el detalle.» |
| TXT-VS-AVISO-PERSONA | «Tu jefatura registró una orientación sobre el código de vestimenta ({{numeral}}): {{descripción}}. No es una sanción. Se borra el {{fecha}}. Si quieres, puedes agregar un comentario.» |
| TXT-VS-REINCIDENCIA | «{{TRAB_NOMBRE}} tiene una orientación sobre el mismo punto del código, o se negó a corregir. Decide si inicias el procedimiento del Reglamento o no.» |
| TXT-VS-CONTENIDO (v1.3) | «La negativa se refiere a un contenido ofensivo. Puedes iniciar el procedimiento sin esperar una segunda orientación. Si el contenido agrede o discrimina a otras personas, no lo inicies aquí: elige “Se atiende por el canal”.» |
| TXT-VS-CANAL-JEFATURA (v1.3) | «Reporta este caso hoy en el canal de denuncias. Se atenderá conforme al protocolo; no abras otro procedimiento ni lo comentes con otras personas.» |
| TXT-VS-SINACUSE | «Esta persona no tiene acuse del código. Mientras no lo firme, o no conste su negativa ante dos testigos, solo se registran orientaciones.» (v1.3) |
| TXT-VS-VENCE | «Tu ajuste al código de vestimenta termina el {{fecha}}. Si lo sigues necesitando, presenta una solicitud nueva.» |
| TXT-VS-ENTREGA | «{{TRAB_NOMBRE}} entra a un puesto con uniforme. Entrega el uniforme y registra el resguardo firmado.» |
| TXT-VS-DEVOLUCION | «{{TRAB_NOMBRE}} deja un puesto con uniforme. Recibe el uniforme y actualiza el resguardo. Esto no detiene el finiquito.» |
| TXT-VS-FLEX | «Del {{inicio}} al {{fin}}, por {{causa}}: {{regla}}. Después de esa fecha vuelve a aplicar el código de vestimenta completo.» |
| TXT-VS-CANAL | «Si crees que este código se te aplica de manera distinta que a otras personas, puedes presentar una queja en {{CANAL_DENUNCIAS}}. Nadie puede tomar represalias por ello.» |

---

## 12. Variables

### 12.1 Reutilizadas (sin cambios)
PATRON_RAZON_SOCIAL, REP_NOMBRE, REP_CARACTER, FIRMA_SELLO_EMPRESA, FIRMA_SELLO_TRAB, LUGAR_FIRMA, FECHA_FIRMA, EMPRESA_LOGO, TRAB_NOMBRE, TRAB_SEXO, PUESTO, AREA, PERSONA_JEFATURA, DIRECTOR_AREA, CANAL_DENUNCIAS, BAJA_FECHA, RIT_ESTADO, ANIOS_CONSERVACION_DISCIPLINARIOS, EXP_ORIGEN, EXP_FECHA_CONOCIMIENTO_JEFATURA, LINEA_ESTADO, AVISO_PRIVACIDAD_PUBLICACION (v1.2), COMPLIANCE_POL_* (carátula, PL-19) y COMPLIANCE_CAMBIO_* (regla común, PL-22).

### 12.2 Del corte (VIII), ya pedidas en PL-17
COMPLIANCE_VS_ESTANDAR, _DIA_LIBRE, _PUESTOS_UNIFORME, _APARIENCIA, _PUESTOS_ATENCION, _DIAS_RESPUESTA_AJUSTE, _MESES_ORIENTACION, _VERSION, _FECHA (prefijo COMPLIANCE_VS_) y COMPLIANCE_VA_AJUSTE, _HASTA, _MOTIVO, _ALTERNATIVA, _MOTIVO_NEGATIVA, _FECHA_SOLICITUD, _FECHA_RESPUESTA, _RESPONDE.

### 12.3 Nuevas de esta especificación (se piden a Axia Plataforma)

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| COMPLIANCE_VS_ACUSE | Evento (persona y versión) | Fecha, versión y huella; (v1.3) tipo: Firma · Constancia de negativa | Firma electrónica o escaneo; V15 | 5.1 |
| COMPLIANCE_VS_ACUSE_VIGENTE | Calculada (persona) | Sí/No | 5.1 (EV3) | 5.2; RH-19 e; CMP-VS-02 |
| COMPLIANCE_VS_APARTADOS_CAMBIADOS | Evento (versión) | Lista de apartados | Calculada | Historial de la carátula; 9.3 |
| COMPLIANCE_VS_APARIENCIA_AVISO | Evento (empresa) | Usuario, fecha y hora | Obligatorio para elegir la segunda opción | V2; 5.5 |
| COMPLIANCE_VS_ORIENTACION | Evento (persona) | Numeral, descripción (≤ 300), se negó (Sí/No), quién, fecha, comentario de la persona (≤ 300) | V4 a V6 | 2.3; 2.4 |
| COMPLIANCE_VS_ORIENTACION_ESTADO | Evento (orientación) | Catálogo de 4.3 | 4.3 | 2.4 |
| COMPLIANCE_VS_ORIENTACION_RESOLUCION | Evento (orientación turnada) | Iniciar · No iniciar · Se atiende por el canal (v1.3), nota, usuario y fecha | V10 | Expediente de Axia RH |
| COMPLIANCE_VS_FLEX_AVISO | Evento (empresa) | Inicio, fin, causa y regla | V11 | 2.6; TXT-VS-FLEX |
| COMPLIANCE_VS_REVISION_SEMESTRE | Evento (empresa) | Semestre, usuario y fecha | — | CMP-VS-04 |
| COMPLIANCE_VA_ESTADO | Evento (solicitud) | Catálogo de 4.2 | 4.2 | COMP-VA; avisos |
| COMPLIANCE_VA_CONSENTIMIENTO | Evento (solicitud) | Fecha, hora y huella | V7 | 2.2, paso 1 |
| COMPLIANCE_VA_CONSTANCIA | Evento (solicitud) | Archivo | Obligatoria con motivo Salud | 2.2; 10 |
| COMPLIANCE_VA_SUSPENSION | Evento (solicitud) | Sí/No, usuario y fecha | Solo En trámite | 2.2, paso 3 |
| COMPLIANCE_VA_CAUSA_NEGATIVA (v1.3) | Evento (solicitud) | Seguridad o higiene · Derechos de otras personas · Carga desproporcionada | Obligatoria con No autorizado (V8) | COMP-VA, respuesta |
| COMPLIANCE_VA_ALTERNATIVAS_REVISADAS (v1.3) | Evento (solicitud) | Texto (≤ 300) | Obligatorio con No autorizado (V8) | COMP-VA, respuesta |

COMP-VA imprime DOC_FOLIO, de tipo COMP-VA, ya registrado (v1.3).

---

## 13. Puntos propios de la especificación (aprobados por el usuario el 22/12/2026, con la recomendación)

| # | Punto | Opciones | Recomendación (aprobada) |
|---|---|---|---|
| **EV1** | **¿La persona ve sus orientaciones?** | (a) Sí: aviso en su portal y puede comentar en 5 días hábiles; (b) no: solo las ven quien las registró y RH | **(a).** La orientación sirve para probar que la persona conocía la regla. Si nunca se enteró de ella, no prueba nada, y una anotación oculta se parece a un expediente paralelo |
| **EV2** | **Conservación de COMP-VA** (5.5) | (a) Autorizada: mientras dure el ajuste y 1 año después; no autorizada o cancelada: 1 año; (b) todo sigue al expediente laboral | **(a).** El año cubre el plazo general de prescripción de la LFT (art. 516) para defender una negativa; guardar más tiempo datos de religión o salud aumenta el riesgo sin beneficio |
| **EV3** | **Firma cuando solo cambia la lista de puestos con uniforme** (5.1) | (a) Firman todas las personas en toda versión (W6 al pie de la letra); (b) si lo único que cambia es la lista de 7.1, firman solo las personas de los puestos agregados o quitados | **(b).** Cada puesto nuevo con uniforme obligaría a toda la plantilla a firmar otra vez un texto que no le cambió. Las demás versiones siguen pidiendo firma de todos, como decidiste en W6 |

Además, los textos de 11.2 (aprobados el 22/12/2026).

---

## 14. Encargos que derivan de esta especificación (escritos al cierre, 22/12/2026)

- **Axia Plataforma (PL-26):** variables de 12.3; pantallas 3.1 a 3.4; formulario de orientación sin campo de archivo; lista de palabras de V6 (mantenida por AEXIS); informe semestral con celdas «<3»; filas de conservación de 5.5; tabla de marcas de 5.6 en la plantilla (PL-22).
- **Axia RH (RH-28):** (a) apertura del expediente desde 2.4 con EXP_ORIGEN = «Código de vestimenta», conducta 13 precargada y las orientaciones como prueba de conocimiento, no como antecedente (15.2); (b) tareas de entrega y devolución de 2.5 en el resguardo; (c) **aviso de privacidad para personas trabajadoras:** agregar el tratamiento de datos sensibles de las solicitudes de ajuste al código de vestimenta (motivo y constancia médica), con consentimiento expreso (15.3); (d) lo pendiente de RH-19.
- **Axia CYA (CYA-14):** disparadores de CYA-7 con COMPLIANCE_VS_APARTADOS_CAMBIADOS (2, 5 o 10).
- **Axia NOMs:** sin encargo nuevo (sigue el aviso del 22/12/2026).

---

## 15. Choques con lo ya especificado

| # | Choque | Propuesta |
|---|---|---|
| 15.1 | RH-19 (registro, conducta 13, resguardo) sigue pendiente en Axia RH | **Resuelto** (v1.1): RIT v2.2, 4.1 y 5. Las reglas de respaldo de 1.3 quedan solo para cuando el módulo no esté programado |
| 15.2 | El expediente disciplinario de Axia RH solo conoce antecedentes y pruebas; la orientación no es una medida del RIT | Se adjunta con la etiqueta «Prueba de conocimiento de la regla» y el módulo no la cuenta para graduar la medida (RH-28 a) |
| 15.3 | El aviso de privacidad para personas trabajadoras no cubre los datos sensibles de COMP-VA, y el texto aprobado de COMP-VA no trae casilla de consentimiento | Consentimiento expreso en pantalla (TXT-VS-CONSENTIMIENTO, V7) sin cambiar el formato aprobado; encargo a Axia RH (RH-28 c). **C18** en el registro. **Resuelto** (v1.1): aviso de Axia RH, 2 y 10; el consentimiento sigue en la solicitud. (v1.3) COMP-VA v1.1 ya lo trae impreso, también para la solicitud en papel |
| 15.4 | La tabla de marcas del corte de la regla común (VI.1) trata 3.1 como un solo numeral con dos marcas | Se divide en dos claves (VS-EST y VS-EST-PR), como pide la regla común, 2.2. El texto impreso no cambia |

---

## 16. Casos de prueba

Calendario: el 01/02/2027 es lunes. Días hábiles de lunes a viernes. COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE = 5; COMPLIANCE_VS_MESES_ORIENTACION = 12.

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Generar COMP-VS sin estándar | Bloqueo V1 |
| 2 | Elegir «Cubrir en atención a terceros» sin puestos | Bloqueo V2 |
| 3 | Elegir esa opción con puestos | TXT-VS-APARIENCIA; se guarda quién lo vio; el 5.3 se imprime |
| 4 | Agregar un puesto a la lista de uniformes | Borrador de versión nueva; con EV3 (b), firman solo las personas de ese puesto |
| 5 | Cambiar el estándar de Casual a Formal | Versión nueva; firma de todas las personas |
| 6 | Persona pide ajuste por Salud sin constancia | Bloqueo V7 |
| 7 | Ajuste por religión enviado el lunes 01/02 | Fecha límite: lunes 08/02; la jefatura ve solo el ajuste |
| 8 | La jefatura informa que el ajuste choca con seguridad; RH marca la suspensión | Aviso a la persona y a la jefatura; la suspensión se borra con la respuesta |
| 9 | RH responde «No autorizado» sin causa o sin alternativas revisadas (v1.3) | Bloqueo V8 |
| 10 | Ajuste temporal hasta el 26/02 | Aviso el 21/02; Vencido el 26/02 |
| 11 | Orientación a una persona con ajuste vigente | Aviso TXT-VS-AJUSTE-AVISO y confirmación |
| 12 | La jefatura intenta adjuntar una foto | No existe el campo |
| 13 | Segunda orientación por el 4.1 dentro de los 12 meses | Turnada a RH con TXT-VS-REINCIDENCIA |
| 14 | RH pulsa «Iniciar procedimiento» y la persona no ha firmado la versión vigente | Bloqueo V10 con TXT-VS-SINACUSE |
| 15 | RH inicia el procedimiento con acuse vigente | Expediente con conducta 13 precargada, fecha de conocimiento de la orientación y orientaciones como prueba de conocimiento |
| 16 | Negativa a cubrir un tatuaje con contenido obsceno, que no agrede a nadie en particular (v1.3) | Turnada el mismo día con TXT-VS-CONTENIDO; RH puede iniciar sin segunda orientación |
| 17 | Orientación sin turnar a los 12 meses | Vencida y borrada |
| 18 | Baja de una persona con uniforme | Tarea «Recibir uniforme»; el finiquito no se bloquea; ningún descuento |
| 19 | Aviso de flexibilización sin fecha de fin | Bloqueo V11 |
| 20 | El Administrador abre una solicitud de ajuste individual | No tiene acceso |
| 21 | La Empresa pide cambiar el 10.5 (no enviar a casa ni descontar) | Numeral fijo: muestra el motivo y solo ofrece agregar |
| 22 | La Empresa pide agregar «no se permiten tatuajes visibles en la cara» en el apartado 5 | Revisión: pregunta 5 en Sí; prohibición general: No procede, con la alternativa de la segunda opción de apariencia |
| 23 | Persona que es RH pide un ajuste | Responde otro usuario de RH o el Administrador (V9) |
| 24 (v1.2) | AVISO_PRIVACIDAD_PUBLICACION no incluye «ajustes de vestimenta» | El aviso ajustado y COMP-VS se publican en el mismo acto. Si ya lo incluye, solo se publica el código |
| 25 (v1.3) | Persona se niega a firmar; constancia con dos testigos el 02/02/2027 | Acuse tipo «Constancia de negativa» desde el 02/02/2027; no se propone expediente por negarse; la conducta 13 queda disponible por hechos posteriores |
| 26 (v1.3) | Constancia con un solo testigo | Bloqueo V15 |
| 27 (v1.3) | Versión nueva por cambio de razón social, o solo de la lista de referencias | Sin firma nueva; aviso |
| 28 (v1.3) | Versión nueva que solo cambia los días de respuesta (8.3) | Aviso, sin firma |
| 29 (v1.3) | Versión nueva que agrega una obligación en el apartado 10 | Firma de todas las personas |
| 30 (v1.3) | Estándar Formal con viernes casual | El 3.2 describe la vestimenta casual |
| 31 (v1.3) | Estándar Casual con días casuales capturados antes | El 3.2 no se imprime; aviso V13 |
| 32 (v1.3) | Negativa a cubrir un símbolo de odio | La jefatura contesta Sí; TXT-VS-CANAL-JEFATURA; la orientación pasa a «Se atiende por el canal»; sin expediente de la conducta 13 |
| 33 (v1.3) | La orientación turnada la registró la misma persona de RH que la va a resolver | Reasignación V14 |
| 34 (v1.3) | Ajuste negado por carga desproporcionada, con alternativas revisadas | Se guarda; COMP-VA imprime causa, explicación y alternativas |
| 35 (v1.3) | Persona con ajuste permanente cambia a un puesto con maquinaria | Tarea a RH para revisarlo; el ajuste sigue vigente mientras tanto |
| 36 (v1.3) | Jefatura intenta registrar una orientación por el 5.2 b) | No está en la lista; el sistema remite al 6.2 |
| 37 (v1.3) | Solicitud en papel firmada | Se acepta sin pedir el consentimiento otra vez en pantalla |
| 38 (v1.3) | Empresa sin puestos con uniforme | No se imprimen 3.3 ni el apartado 7; se renumeran los siguientes, las remisiones, el 12.1 y el Anexo 1 |

---

## Impacto en el sistema

Variables nuevas: las de 12.3, todas de nivel evento o calculadas, salvo COMPLIANCE_VS_APARIENCIA_AVISO y COMPLIANCE_VS_FLEX_AVISO y COMPLIANCE_VS_REVISION_SEMESTRE, que son eventos de empresa. Ninguna cambia el texto impreso de COMP-VS ni de COMP-VA, salvo COMPLIANCE_VA_CAUSA_NEGATIVA y COMPLIANCE_VA_ALTERNATIVAS_REVISADAS (v1.3), que se imprimen en COMP-VA. No se proponen variables de empresa, organigrama ni alta (esas las decide Axia RH). Las del corte siguen pedidas en PL-17. El registro de todas se pide a Axia Plataforma al cerrar la especificación; las de la v1.3, en PL-57.
