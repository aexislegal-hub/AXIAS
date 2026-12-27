# AXIA RH — Plazos de conservación de documentos (filas de Axia RH para TABLA_CONSERVACION)

Versión 1.2 · 27/12/2026 (cierre fiscal, encargo de Axia Plataforma) · Versión 1.1 · 21/12/2026 (fila 24, cuadro general de antigüedades) · Versión 1.0 · 07/12/2026 · Cerebro de Axia RH, encargo de Axia Plataforma del 07/12/2026 (bitácora y conservación v1.0, secciones 4 y 5).

Axia Plataforma carga estas filas en `TABLA_CONSERVACION` sin cambiarlas (bitácora y conservación, 4.2, regla 1). Sustituye la lista «Por agregar» del registro de Axia RH, 5.6. Las variables de conservación de Axia RH no cambian de nombre ni de valor por omisión.

**Estado:** propuesta de Cerebro aplicada; aprobación del usuario provisional hasta su revisión final. Los plazos marcados «Criterio» no los fija la ley: son decisión de Axia RH para cubrir la prueba y el plazo legal más largo que aplica.

---

## 1. Fuentes verificadas

| Fuente | Qué dice | Verificación |
|---|---|---|
| LFT, art. 804 | La Empresa conserva y exhibe en juicio: I. contratos individuales; II. listas de raya, nómina o recibos de salario; III. controles de asistencia; IV. comprobantes de pago de PTU, vacaciones, aguinaldo, primas y cuotas de seguridad social; V. los demás que señalen las leyes. Plazos: fr. I, durante la relación y hasta un año después; fr. II a IV, durante el último año y un año después de terminada la relación; fr. V, lo que digan esas leyes | LFT, última reforma DOF 14-05-2026 |
| LFT, art. 805 | Si no se conservan, se presumen ciertos los hechos de la demanda sobre esos documentos | Ídem |
| LFT, arts. 516 a 519 | Prescripción: un año en general; un mes para disciplinar y descontar; dos meses para el despido; dos años para indemnizaciones por riesgo de trabajo (desde que se determina el grado de incapacidad) y para los beneficiarios en caso de muerte por riesgo de trabajo | Ídem |
| LFT, art. 784 | La Empresa prueba, entre otros, ingreso, antigüedad, faltas, causa de rescisión, jornada, pagos y vacaciones | Ídem |
| CFF, art. 12 | Si el último día del plazo es inhábil, o es viernes y hay que pagar en un banco, se recorre al siguiente día hábil | Texto de la Cámara de Diputados, última reforma DOF 09-04-2026 (27/12/2026) |
| CFF, art. 30 | La contabilidad y la documentación relacionada se conservan cinco años desde que se presentaron o debieron presentarse las declaraciones con ellas relacionadas; si los efectos se prolongan, desde la declaración del último ejercicio en que se produjeron | Cotejado en el texto de la Cámara de Diputados, última reforma DOF 09-04-2026 (25/12/2026) |
| LSS, art. 15, fr. II | Nóminas y listas de raya con días trabajados y salarios: cinco años siguientes al de su fecha | Cotejado en el texto de la Cámara de Diputados, última reforma DOF 15-01-2026 (25/12/2026) |
| RACERF, arts. 32 y 34 | Revisión anual de la siniestralidad (febrero) y registro pormenorizado de los riesgos de trabajo hasta su terminación | Fuentes secundarias, por cotejar; el reglamento no fija un plazo propio de conservación |
| LFPDPPP | Los datos se conservan solo el tiempo necesario para sus finalidades y las obligaciones legales; después, bloqueo y supresión (aviso de privacidad, apartado 7) | Art. 10 (supresión, previo bloqueo, al concluir el plazo de conservación) y art. 2, fr. III (bloqueo); texto de la Cámara de Diputados, última reforma DOF 14-11-2025 (25/12/2026) |

---

## 2. Reglas comunes

1. **Tres regímenes.** Cada fila usa uno:
   - **RL (laboral):** durante la relación y el número de años indicado después de `BAJA_FECHA`.
   - **RF (nómina y fiscal):** cinco años contados desde el **cierre fiscal** del ejercicio que corresponda. **Cierre fiscal (1.2, 27/12/2026)** = la fecha más tardía de estas dos:
     - **Fecha límite:** el 30 de abril del año siguiente al ejercicio. Si es viernes o día inhábil, el siguiente día hábil (CFF 12). Vale para todas las empresas: las personas morales declaran en marzo, pero las personas físicas y algunas personas morales, en abril (LISR 9, 72, 74 y 150).
     - **Fecha de presentación** de la declaración anual de ese ejercicio, si consta en el kit de PTU (`FECHA_PRESENTACION`); con complementarias, la última. No se pregunta en otra pantalla.
     - Si la declaración o una complementaria se carga después, el sistema vuelve a calcular el plazo. Un plazo nunca se acorta. Nunca termina antes de un año después de `BAJA_FECHA` (LFT 804).
   - **RP (probatorio):** el plazo de una variable de Axia RH ya decidida.
2. **Documentos cuyos efectos duran toda la relación** (contrato, modificaciones, designaciones): su ejercicio es el de `BAJA_FECHA`, porque fijan el salario y las prestaciones hasta el último pago (CFF 30, efectos que se prolongan).
3. **Las evidencias siguen al documento** (bitácora y conservación, 4.2, regla 2): hoja de evidencias, bitácora de firma, video y resultado de la verificación de identidad, constancia NOM-151, puesta a disposición, negativa a firmar con testigos y consultas.
4. **Sin baja no corre el plazo** de las filas que cuentan desde `BAJA_FECHA`: quedan «Vigente».
5. **Reingreso:** cada relación sigue su propio plazo (decisión 42 de Axia Plataforma).
6. **Retención:** un juicio, una inspección, un requerimiento, una declaración complementaria o un medio de defensa fiscal detienen el plazo por la retención de la plataforma (5.4). La Empresa la registra; el sistema no la deduce.
7. **Nada se elimina solo** (5.3). La acción de la tabla es la que se propone al cumplirse el plazo.
8. **Alertas propias de los módulos.** Las alertas de depuración del RIT (4.7), del módulo 9 y de los módulos 6 y 8 se sustituyen por el ciclo de la plataforma (5.3) cuando esta lo programe. Las variables siguen siendo la fuente del plazo.

---

## 3. Filas

| # | Línea · documento o dato (clave del módulo) | Plazo | Evento de inicio | Fuente | Variable | Quién conserva | Acción al cumplirse | Evidencias |
|---|---|---|---|---|---|---|---|---|
| 1 | Axia RH · Contrato individual, carátula, módulos de la biblioteca y Anexos 1 a 4 (PAQ) | RF: 5 años | Cierre fiscal del ejercicio de `BAJA_FECHA` | LFT 804, fr. I (mínimo: un año); CFF 30 y LSS 15, fr. II (el contrato soporta el salario deducible y el salario base de cotización); cubre la confidencialidad de 3 años de la cláusula 14.4 | — | La Empresa en la plataforma | Revisar y eliminar | Todas las del documento |
| 2 | Axia RH · Documentos del kit firmados en el ingreso o durante la relación: carta responsiva e inventario, asignación de correo institucional, acuse de recepción (Anexo 3), FR-1, constancia de recibo del RIT, acta de devolución y entrega de herramientas (PAQ, RIT) | Igual que la fila 1 | Igual que la fila 1 | Siguen al contrato: prueban entrega de herramientas, conocimiento del RIT y devolución (LFT 784) | — | La Empresa | Revisar y eliminar | Todas |
| 3 | Axia RH · Aviso de privacidad firmado y sus consentimientos (biométricos, imagen, verificación de identidad) (PAQ) | Igual que la fila 1 | Igual que la fila 1 | Prueba del aviso y del consentimiento (LFPDPPP); la revocación queda en la bitácora | — | La Empresa | Revisar y eliminar | Todas, incluido el video de verificación |
| 4 | Axia RH · Convenio de confidencialidad y propiedad intelectual, su Anexo A y la adenda de confidencialidad (PAQ) | Mientras exista la Empresa | — | Criterio: prueba de la titularidad de la propiedad intelectual y de los secretos industriales, que no caducan con la relación (LFT 163; cláusula 14.4) | — | La Empresa | Conservar mientras exista la Empresa | Todas |
| 5 | Axia RH · Documentación de soporte del expediente: identificación, acta de nacimiento, comprobante de domicilio, constancia de situación fiscal, constancias de estudios, cédula, documento migratorio (alta) | RL: 1 año | `BAJA_FECHA` | Criterio de minimización (LFPDPPP): los datos que la nómina y el IMSS necesitan ya están en el alta y en los comprobantes | — | La Empresa | Revisar y eliminar | Bitácora de carga |
| 6 | Axia RH · Modificaciones de condiciones: MOD-1 a MOD-5, ACT-1, comunicados del lote de salario mínimo (M5) | Igual que la fila 1 | Igual que la fila 1 | Siguen al contrato (regla 2) | — | La Empresa | Revisar y eliminar | Todas |
| 7 | Axia RH · Documentos de la terminación: renuncia, convenio, finiquito o liquidación, aviso de rescisión y su notificación, terminación del periodo de prueba o de la capacitación inicial, constancias de entrega (M4) | Igual que la fila 1 | Igual que la fila 1 | LFT 784, frs. IV y V; LFT 516 a 518; CFF 30 (pago del finiquito y su tratamiento fiscal) | — | La Empresa | Revisar y eliminar | Todas, incluido el envío al correo de la baja |
| 8 | Axia RH · Comprobantes de pago de prestaciones y su evidencia: aguinaldo, PTU, vacaciones y prima vacacional, otros pagos del módulo 6; descuentos y constancias de Fonacot (M6, M8, AGU) | RF: `PAGO_CONSERVACION_ANIOS` (5) | Cierre fiscal del ejercicio del pago | LFT 804, frs. II y IV; CFF 30; LSS 15, fr. II | PAGO_CONSERVACION_ANIOS | La Empresa | Revisar y eliminar | Todas |
| 9 | Axia RH · Cálculo y validación del aguinaldo y de las vacaciones pagadas (AGU, VAC) | Igual que la fila 8 | Cierre fiscal del ejercicio del pago | Soporte del pago (CFF 30) | PAGO_CONSERVACION_ANIOS | La Empresa | Revisar y eliminar | Bitácora del cálculo |
| 10 | Axia RH · Solicitudes, autorizaciones, reprogramaciones y recordatorios de vacaciones; constancia anual de antigüedad y vacaciones (VAC) | RL: 1 año | `BAJA_FECHA` | LFT 784 (prueba del disfrute) y 516 | — | La Empresa | Revisar y eliminar | Registro de lectura de los recordatorios |
| 11 | Axia RH · Kit de PTU: integración de la comisión, proyecto, objeciones, listas, declaración anual y su acuse como anexos, actas (PTU) | RF: 5 años | Cierre fiscal del ejercicio del pago de la PTU | CFF 30 (la declaración y el pago de la PTU son documentación fiscal); LFT 804, fr. IV; LFT 516 | — | La Empresa | Revisar y eliminar | Todas |
| 12 | Axia RH · Registros de jornada: marcas, ubicación de cada registro, aclaraciones y correcciones (M9) | RL: `REGISTRO_CONSERVACION_ANIOS` (1) | `BAJA_FECHA` | LFT 804, fr. III, y 805 (la ley pide el último año; Axia RH conserva toda la relación, decisión del 20/11/2026) | REGISTRO_CONSERVACION_ANIOS | La Empresa | Revisar y eliminar | Bitácora del registro |
| 13 | Axia RH · Prenómina validada por periodo: días trabajados, faltas, tiempo extra, prima dominical, descansos y festivos laborados, y su exportación (M9) | RF: `PAGO_CONSERVACION_ANIOS` (5) | Cierre fiscal del ejercicio del periodo | LSS 15, fr. II (días trabajados y salarios); CFF 30 (soporte de la nómina y del tiempo extra exento) | PAGO_CONSERVACION_ANIOS | La Empresa | Revisar y eliminar | Validación y exportación |
| 14 | Axia RH · Expediente disciplinario: aviso de hechos, citatorio, acta de audiencia, declaraciones, resolución y medida (RIT) | RP: `ANIOS_CONSERVACION_DISCIPLINARIOS` (5) | `BAJA_FECHA` | Criterio ya decidido; mínimo legal LFT 516 a 518 y 784, fr. IV | ANIOS_CONSERVACION_DISCIPLINARIOS | La Empresa | Revisar y eliminar (las estadísticas ya son agregadas) | Todas |
| 15 | Axia RH · Reglamento interior: versiones, depósito, difusión, FR-2 y archivo de la comisión mixta del RIT (RIT, CMR) | RP: `CMRIT_ANIOS_CONSERVACION` (5) | Fin de la vigencia de esa versión del Reglamento | RIT, comisión, regla 8 | CMRIT_ANIOS_CONSERVACION | La Empresa | Revisar y eliminar | Todas |
| 16 | Axia RH · Permisos y licencias: solicitudes, autorizaciones, evidencia, constancias de suspensión (PER) | RL: 1 año | `BAJA_FECHA` | LFT 784 y 516; lo que afecta el pago ya está en la prenómina (fila 13) | — | La Empresa | Revisar y eliminar | Todas |
| 17 | Axia RH · Constancias de detención o arresto y Declaración Especial de Ausencia (PER; datos sensibles) | RL: 1 año | `BAJA_FECHA` | Aviso de privacidad, 2 m); minimización | — | La Empresa, acceso solo de RH autorizado | Revisar y eliminar | Todas |
| 18 | Axia RH · Incapacidades (folio, ramo, fechas y duración) y seguimiento de riesgos de trabajo hasta su terminación (PER) | RF: 5 años | Cierre fiscal del ejercicio en que termina la incapacidad o el riesgo; nunca antes de 2 años desde que se determina el grado de incapacidad | LSS 15, fr. II; RACERF 32 y 34 (siniestralidad); LFT 519 | — | La Empresa | Anonimizar (se conservan los conteos para la siniestralidad) | Todas |
| 19 | Axia RH · Dictamen de aptitud y resultado confirmado de las pruebas de alcohol y drogas (PAQ, RIT) | RL: 2 años | `BAJA_FECHA` | LFT 519 (defensa ante un riesgo de trabajo); registro 5.6; el expediente clínico lo conserva el servicio médico (NOM-004-SSA3-2012, 5.4) | — | La Empresa, separado del expediente | Revisar y eliminar | Todas |
| 20 | Axia RH · Designaciones de firmantes de RH y de integrantes de las comisiones del RIT y de la PTU | Lo de la plataforma | Fin de la designación | Bitácora y conservación, 4.2, regla 3: nunca menos que el documento más largo firmado con ella | — | La Empresa | Revisar y eliminar | Todas |
| 21 | Axia RH · Datos de candidatos no contratados (aviso de candidatos) | `CAND_PLAZO_CONSERVACION` | Cierre de la vacante | Aviso de privacidad para candidatos, apartado 7 | CAND_PLAZO_CONSERVACION | La Empresa | Revisar y eliminar | Consentimientos |
| 22 | Axia RH · Bolsa de trabajo (candidatos que la aceptaron) | `CAND_PLAZO_BOLSA` | Aceptación | Aviso de privacidad para candidatos, apartado 5 | CAND_PLAZO_BOLSA | La Empresa | Revisar y eliminar | Consentimiento |
| 23 | Axia RH · Plantilla biométrica del registro de jornada | Hasta la revocación del consentimiento o `BAJA_FECHA` | — | Aviso de privacidad, 2 f) y 9 | — | El sistema de registro designado por la Empresa (tercero) | Eliminar; la Empresa instruye al proveedor y guarda su constancia | Constancia del proveedor |
| 24 | Axia RH · Cuadro general de antigüedades: acta de la comisión, versiones del cuadro, objeciones y resoluciones (CGA) | RP: `CMRIT_ANIOS_CONSERVACION` (5) | Fecha en que una versión nueva sustituye al cuadro; el acta, al terminar el cargo de sus integrantes | Criterio: igual que el archivo de la comisión del RIT; prueba de la antigüedad (LFT 158 y 784, frs. I y II) | CMRIT_ANIOS_CONSERVACION | La Empresa | Revisar y eliminar | Todas |

**Fuera de esta tabla:** el expediente clínico (servicio médico, registro 5.6), las grabaciones de videovigilancia (se sobrescriben; las de un incidente siguen la retención) y los documentos de Axia CYA y Axia NOMs, que fijan sus propias filas.

---

## 4. Cambios en las especificaciones de Axia RH

| Especificación | Cambio |
|---|---|
| Módulos 6 y 8, sección 8 | El plazo de `PAGO_CONSERVACION_ANIOS` cuenta desde el cierre fiscal del ejercicio del pago, no desde la fecha del pago (Nota de Cerebro del 07/12/2026). Con «desde el pago», un comprobante de enero quedaba hasta 16 meses por debajo del plazo de CFF 30 |
| Módulo 9 | La prenómina validada sigue el régimen RF de la fila 13; las marcas siguen con `REGISTRO_CONSERVACION_ANIOS` (Nota de Cerebro del 07/12/2026) |
| Módulos 6 y 8, sección 8 (27/12/2026) | El cierre fiscal es la fecha más tardía entre el 30 de abril del año siguiente, o el día hábil que siga, y la presentación de la declaración anual |
| RIT, 4.7, y artículo 43 | Sin cambio de texto |

---

## 5. Pendientes de validación

1. ~~Cotejar CFF 30 y LSS 15, fr. II, con la publicación oficial vigente.~~ Hecho (25/12/2026): los plazos no cambian. El evento de inicio se precisó el 27/12/2026 (sección 2, regla 1).
2. ~~Confirmar la numeración vigente de la LFPDPPP para citar el principio de calidad y el bloqueo.~~ Hecho (25/12/2026): arts. 5 y 10, y 2, fr. III.
3. **Bloqueo después de la baja.** El aviso de privacidad (apartado 7) dice que, terminada la relación, los datos «quedan bloqueados y solo se usan» para fines legales. La plataforma solo pasa a «Bloqueado» al cumplirse el plazo. Hoy se cumple en lo esencial porque la persona dada de baja pierde el portal y su expediente solo se usa para obligaciones y defensa, pero no hay restricción de acceso propia. **Resuelto (07/12/2026, decisión del usuario):** al cerrarse la baja en el módulo 4 (cierre con la evidencia de pago o «Cerrar seguimiento»), el expediente de Axia RH de la persona pasa a acceso restringido: solo lo ven RH, Consultoría, el Administrador de la Empresa y Administración AEXIS, y cada consulta queda en la bitácora; las jefaturas y los demás perfiles dejan de verlo. Las estadísticas sin nombres no cambian. En un reingreso, el expediente de la relación anterior sigue restringido (encargo a Axia Plataforma).

---

## 6. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| PAGO_CONSERVACION_ANIOS (cambia el evento de inicio) | Empresa | Entero | 5 por omisión; nunca menos que LFT 804 | Filas 8, 9 y 13; cuenta desde el cierre fiscal del ejercicio |
| REGISTRO_CONSERVACION_ANIOS, ANIOS_CONSERVACION_DISCIPLINARIOS, CMRIT_ANIOS_CONSERVACION, CAND_PLAZO_CONSERVACION, CAND_PLAZO_BOLSA | Sin cambio | — | — | Filas 12, 14, 15, 21 y 22 |
| Cierre fiscal | Regla de cálculo de la tabla, no variable | Fecha | La más tardía: 30 de abril del año siguiente al ejercicio (o el siguiente día hábil) o `FECHA_PRESENTACION` de la declaración anual, si consta | Filas con régimen RF |
