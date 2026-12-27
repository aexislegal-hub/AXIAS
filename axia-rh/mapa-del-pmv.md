# Axia RH — Mapa del PMV

Actualizado: 27 de diciembre de 2026, con los encargos RH-42 a RH-57 de Axia Compliance y el de conservación de Axia Plataforma (RIT v3.3, módulo 5 v1.9, módulo 9 v1.10, permisos v2.4, paquete hasta el cambio 48); antes, 25 de diciembre de 2026, con las horas de cada día para la NOM-037 (módulo 9 v1.9, encargo de Axia NOMs); con el cambio 47 del paquete aprobado por el usuario (teletrabajo por horas, propiedad intelectual y Anexo T3) y los puntos abiertos del registro cotejados (sección 7 del registro); con los arts. 79 y 80 del RIT aprobados por el usuario (RIT v3.0) y el encargo RH-41 de Axia Compliance (RIT v2.9); antes, 23 de diciembre de 2026, con los encargos RH-33 a RH-40 de Axia Compliance (RIT v2.8, módulo 5 v1.8, módulo 9 v1.8, permisos v2.3, paquete hasta el cambio 46); antes, 22 de diciembre de 2026, con los encargos RH-19 a RH-32 de Axia Compliance (RIT v2.5, módulo 4 v1.8, módulo 5 v1.7, módulo 9 v1.7, permisos v2.2, paquete hasta el cambio 45); antes, el mismo día, con el registro electrónico por centro (módulo 9 v1.5); antes, 21 de diciembre de 2026, con los números de versión vigentes de las especificaciones (RIT v2.1, permisos v2.0, módulo 9 v1.2); antes, 5 de diciembre de 2026, con los encargos de Axia Plataforma y de Axia NOMs y la corrida 3; antes, 3 de diciembre de 2026, con la primera corrida de los módulos 6 a 11 y las disposiciones de bipedestación (RIT v1.9)

Este documento muestra qué necesita cada módulo del PMV, qué ya existe, qué falta, qué choca entre conversaciones y qué debe hacer cada una. Complementa al «AXIARH - Registro de decisiones», que guarda las decisiones.

**Cómo se coordina:** cada conversación trabaja un documento y, al cerrar decisiones, hace un corte de estado. El corte se trae a Cerebro, que lo integra al registro, revisa que no choque con otros documentos y actualiza este mapa. Cerebro no ve las otras conversaciones: solo sabe lo que está en el registro, en este mapa y lo que se le trae. (21/11/2026, decisión del usuario) Cuando una decisión de Cerebro cambia otro documento, Cerebro la aplica directamente en la especificación (proyecto y GitHub) con una nota de Cerebro, en lugar de dejar un encargo; la conversación de ese documento la incorpora en su siguiente versión y no la revierte.

Prioridad: **A** = sin esto el módulo no funciona o queda expuesto en una inspección · **B** = necesario para el PMV · **C** = puede esperar a la siguiente versión.

---

## Alcance del PMV

| # | Módulo | Qué debe lograr |
|---|---|---|
| 1 | Kit de contratación | Generar el contrato de cualquier tipo y todos los documentos de ingreso |
| 2 | RIT y su comisión mixta | Generar el reglamento, integrar la comisión, documentar su difusión y depósito, y operar el procedimiento disciplinario |
| 3 | PTU y su procedimiento | Generar la comisión mixta de PTU, el proyecto de reparto y la evidencia de pago |
| 4 | Terminación y finiquito | Generar el convenio, el recibo y los documentos de respaldo, y el precálculo neto estimado del finiquito |
| 5 | Modificación de condiciones | Documentar cada cambio de condiciones de trabajo |
| 6 | Validación de pago de PTU y aguinaldo | Alertar plazos y guardar la evidencia del pago. (03/12/2026) Sin pantalla propia: sus pantallas van dentro de PTU y de Aguinaldo |
| 7 | ~~Capacitación: comisión mixta y SIRCE~~ | (15/11/2026) Sale del PMV de Axia RH y pasa al proyecto de Axia CYA |
| 8 | Fonacot | Documentar la afiliación del centro de trabajo y controlar retenciones y bajas |
| 9 | Análisis de jornada | Validar jornadas, descansos y tiempo extra contra la ley y lo pactado |
| 10 | Permisos y licencias (pantalla de eventos) | Registrar permisos, licencias, incapacidades y suspensiones como fuente única de ausencias para nómina, IMSS, PTU, vacaciones, finiquito y análisis de jornada; alertar faltas y patrón de ausentismo |
| 11 | Vacaciones y aguinaldo (pantalla de eventos) | Calcular días, prima y aguinaldo; registrar solicitudes y disfrute de vacaciones como segunda fuente de ausencias justificadas; emitir VAC-2 en cada aniversario |

### Avance por módulo

| Módulo | Documentos redactados | Faltan | Situación |
|---|---|---|---|
| 1. Kit de contratación | Paquete completo (contrato A-D rev. 507, biblioteca rev. 91, kit integrado con adenda y asignación de correo) | Dar estructura a las 34 variables usadas sin definir; correr la versión del 21/11 en el software; republicar el visor | Versión para programación regenerada el 21/11/2026 (205 variables), con los encargos 6 a 8; **no cerrado**. **Aprobación final del usuario, 21/12/2026** |
| 2. RIT y su comisión | RIT (rev. 1488), formatos FD-1 a FD-7, FR-1 y FR-2 (rev. 126), acta de la CMRIT (rev. 41); especificación v3.3 (27/12/2026; cambios 14 a 36 sobre la v1.9). **Aprobados (aprobación final del usuario, 21/12/2026)** | Correr la v3.3 en el software; verificaciones legales hechas (21/12/2026); propuestas 11.1 confirmadas (01/12/2026) | Documentos aprobados; en corrido; **no cerrado** |
| 3. PTU | Kit D-01 a D-14, reglas R-1 a R-5 (precálculo neto), visor; especificación v1.6 (22/12/2026: SALARIO_SINDICALIZADO_MAX y sección «Antes de calcular tu PTU»; la v1.5, del 21/12/2026: cuadro de antigüedades en la jornada común; la v1.4, del 19/12/2026: validación del contador por correo; la v1.3, del 01/12/2026: ajustes del corrido: carga de la declaración, fechas automáticas, actas solo de la Comisión, 45 variables calculadas) | Correr la v1.6; SINDICATO_REPRESENTANTE en la pantalla de la empresa y quitar AUTORIDAD_INSPECCION; firma electrónica con varios firmantes | Modelo maestro terminado (rev. 97, 01/12/2026); **no cerrado**. **Aprobación final del usuario, 21/12/2026** |
| 7. Capacitación | — | — | **Pasa a Axia CYA (15/11/2026)** |
| 4. Terminación | Convenio único por mutuo consentimiento, recibo, comunicados de respaldo, beneficiarios, constancia de servicios; precálculo neto; especificación v1.4 cargada y v1.8 (22/12/2026; incluye de la v1.5 a la v1.7) | plazo de Infonavit verificado (5 días hábiles, 21/12/2026); cargar la v1.8 (22/12/2026; la 1.7 trae la notificación de terminación de temporada) | **Cerrado por el usuario y cargado en el software (12/11/2026)** — único módulo cerrado. **Aprobación final del usuario, 21/12/2026** |
| 5. Modificación | MOD-1, MOD-2, MOD-4, MOD-5, MOD-6, ACT-1; especificación v1.8 (23/12/2026) con 37 casos de prueba | Correr la v1.8 en el software (la primera corrida fue con la v1.1) | Diseño terminado (15/11/2026); **no cerrado**. **Aprobación final del usuario, 21/12/2026** |
| 6. Validación de pagos | Obligaciones de pago con evidencia cotejada (CFDI o dispersión); especificación v1.2 (19/12/2026; validación del contador por correo; PAGO_CLAVES_SAT como tabla única) | Correr en el software; claves 002 y 003 confirmadas en documento del SAT (25/12/2026) | Diseño terminado (15/11/2026); **no cerrado**. **Aprobación final del usuario, 21/12/2026** |
| 8. Fonacot | Afiliación, cédula mensual, incidencias, retención en el finiquito, FON-1; especificación v1.2 (con el módulo 6) | Aprobar en el sistema el calendario oficial de cédulas (cargado en la especificación el 21/12/2026) | Diseño terminado (15/11/2026); **no cerrado**. **Aprobación final del usuario, 21/12/2026** |
| 9. Análisis de jornada | Motor de análisis con visor de pre-nómina (modos Conectado y Solo archivo), importación del checador, catálogo PN-01 a PN-18, aclaraciones, salida a nómina, personas con baja; especificación v1.9 (25/12/2026; horas de cada día para la NOM-037, entrada recorrida, descanso corto, tope diario de la orden, viaje autorizado, horario autorizado, consulta previa y registro electrónico por centro) con 49 casos de prueba | Correr en el software; disposiciones de la STPS incorporadas (sección 16); lecturas propias por confirmar (sección 17) | Diseño terminado (20/11/2026); **no cerrado**. **Aprobación final del usuario, 21/12/2026** |
| 10. Permisos y licencias | Catálogo de 18 eventos en cuatro familias, siete documentos y dos registros digitales; cadena de autorización; especificación v2.3 (23/12/2026) con lógica y textos | Verificaciones legales hechas y lactancia decidida (21/12/2026) | Diseño terminado (12/11/2026); especificación lista; **no cerrado**. **Aprobación final del usuario, 21/12/2026** |
| 11. Vacaciones y aguinaldo | VAC-1, VAC-2, VAC-3, avisos N-1 a N-6; periodos de solicitud por antigüedad, días bloqueados y cupos; especificación v1.5 (19/12/2026) y textos (sexta versión) | Verificaciones legales hechas y base de prima y aguinaldo decidida (21/12/2026) | Diseño terminado (17/11/2026); **no cerrado**. **Aprobación final del usuario, 21/12/2026** |
| Cuadro general de antigüedades (complemento del módulo 11) | CGA-1 acta de la comisión, CGA-2 cuadro, CGA-3 resolución de objeción; especificación v1.2 (21/12/2026) con 6 casos de prueba | Registrar las variables en Axia Plataforma; correr en el software | **Aprobado por el usuario, 21/12/2026**; **no cerrado** |
| Autodiagnóstico laboral y de capacitación (con Axia CYA; producto público de AEXIS) | Cuestionario, resultado e informe; especificación v1.4 (22/12/2026) con 18 casos de prueba | Registrar las variables en Axia Plataforma; correr en el software | **Aprobado por el usuario, 21/12/2026**; **no cerrado** |

---

## Módulo 1. Kit de contratación

**Actualización 18/11/2026:** contrato rev. 501 y biblioteca rev. 91; adenda de confidencialidad y asignación de correo redactadas; encargos 1 a 5 aplicados (13 y 17/11). La versión para programación del 15/11 no incluye los cambios del 17/11 y se regenera cuando el usuario lo pida. Decisiones en el registro, 4.1 y 4.3 bis.

**Actualización 31/10/2026:** el paquete de contratación está cerrado por el usuario (contrato rev. 473, biblioteca rev. 80, visor integrado v8) y tiene versión para programación. La tabla siguiente queda como historial; la fuente vigente es el registro de decisiones.

| Documento | Estado | Prioridad |
|---|---|---|
| Contrato por tiempo indeterminado con carátula (v. 312) y biblioteca de módulos R, C, T y H (v. 33) | En revisión por el usuario | A |
| Variantes de temporalidad B (obra determinada), C (tiempo determinado) y D (temporada) | Notas de diseño en el contrato; **por incorporar** | A |
| Capacitación inicial como contrato autónomo | **Por decidir** | B |
| Perfil de puesto y lineamientos para generarlo con IA | Borrador | A |
| Aviso de privacidad para personas trabajadoras | Borrador | A |
| Aviso de privacidad para candidatos | Borrador | B |
| Convenio de confidencialidad + Anexo A | Borrador | B |
| Carta responsiva de herramientas físicas y digitales + inventario | Borrador (visor del kit v6) | A |
| Designación de beneficiarios | Borrador | A |
| Acuerdo de descuento | Borrador (otra conversación) | C |
| Constancia de recibo del RIT | **Falta** | A |
| Asignación de correo institucional | **Falta**; necesaria siempre que INTRANET = Sí | B |
| Designación del sistema de registro de jornada | Existe como sección B del Anexo 3; falta unificar con el kit | B |
| Oficio de asignación REPSE | Modelo propuesto | B |
| Adenda de confidencialidad | **Falta** | B |

**Faltantes**
- **A — Variantes de temporalidad.** El formulario debe exigir la causa de la temporalidad; sin ella, la relación se presume por tiempo indeterminado. El sistema necesita alertas de vencimiento y control de renovaciones sucesivas. Periodo de prueba solo en relaciones por tiempo indeterminado o por tiempo determinado de más de 180 días. Las labores discontinuas o de temporada son por tiempo indeterminado (art. 39-F, ya verificado por la conversación del contrato).
- **A — Unificar el Anexo 3 del contrato con el kit:** acuse de políticas, aceptación del registro de asistencia (sección B) y bloque de ubicación.
- **B — Integración pendiente de cláusulas del layout:** notificaciones, lugar de trabajo, prestaciones y perfil de puesto. Jornada, teletrabajo, híbrido y REPSE ya están integrados.

---

## Módulo 2. RIT y su comisión mixta

| Documento | Estado | Prioridad |
|---|---|---|
| Reglamento Interior de Trabajo (89 artículos, Anexo A de 60 conductas y escala, Anexo B de horarios, Anexos C y D opcionales) | **Aprobado (aprobación final del usuario, 21/12/2026)**; especificación v1.9 | A |
| Acta de integración de la CMRIT | **Aprobada (aprobación final del usuario, 21/12/2026)** | A |
| Constancia de recibo del RIT por persona trabajadora (FR-1) | **Aprobada (aprobación final del usuario, 21/12/2026)**; en la especificación | A |
| Constancia de difusión (FR-2) | **Aprobada (aprobación final del usuario, 21/12/2026)**; en la especificación | A |
| Depósito ante el CFCRL | Autoridad verificada; falta el formato de solicitud o el registro de la constancia en el sistema | A |
| Formatos disciplinarios FD-1 a FD-7 (declaraciones manuscritas) | **Aprobados (aprobación final del usuario, 21/12/2026)**; en la especificación | A |

**Resuelto (12/11/2026):** formatos disciplinarios en borrador; el Anexo B se deposita de nuevo cuando cambia (art. 88); días en casa y horarios flexibles pasan a la política de trabajo híbrido (art. 22); traslado entre clientes REPSE en el art. 9.

**Dependencia del módulo 10 (permisos y licencias):** la conducta 60 (ausentismo reiterado) solo se puede seleccionar con la alerta de patrón del módulo de permisos, y la regla de evidencia no entregada del art. 31 (permisos de la tabla II) la ejecuta ese módulo con la casilla EVIDENCIA_DESCUENTO. COMISION_GOCE (fila fija de comisiones de la tabla I) se captura en el evento.

**Faltantes**
- **A — Acta de la CMRIT:** aplicar el criterio común del 02/11/2026.
- **B — Retroalimentación de la especificación v1.1** (sus propuestas 11.1 las confirmó el usuario el 01/12/2026).

---

## Módulo 3. PTU y su procedimiento

**Actualización 20/11/2026:** modelo maestro terminado (rev. 87) y especificación v1.0 («AXIARH - Kit de PTU - Especificación para programación»), con D-14 (recibo), R-1 (layout de importación), R-3 (PTU no cobrada) y el reparto por persona. La matriz siguiente queda como historial.

| Documento | Estado | Prioridad |
|---|---|---|
| Kit D-01 a D-13 (integración, declaración, proyecto, observaciones, pago y contingencias; dictamen A, B o C) | Borrador completo, pendiente de revisión | A |
| Constancia de entrega de la declaración (D-05) | Borrador | A |
| Proyecto de reparto y constancia de exhibición (D-08, D-09) | Borrador | A |
| Acta de resolución de objeciones (D-10) | Borrador | B |
| Aviso sin cantidad repartible o con excepción legal (módulos A y C del dictamen) | Borrador | B |
| Constancia de pago (D-11) | Borrador; cubre parcialmente | A |
| Recibo individual de PTU | **Falta** | A |
| Control de PTU no cobrada | **Falta** como regla del sistema | B |
| Layout de importación de nómina | **Falta** | A |

**Regla del sistema que falta definir — A:** en la vía de captura, el reparto individual y el tope individual exigen días trabajados y salario devengado **por persona**. Con totales globales no se puede generar el Anexo 1 del dictamen. Propuesta en el punto 9 de las decisiones.

---

## Módulo 4. Terminación y precálculo de finiquito

**Actualización 15/11/2026:** terminado y cargado en el software con la especificación v1.4 (12/11/2026): convenio único por mutuo consentimiento, precálculo neto estimado, aviso de rescisión como servicio aparte. Ver registro 4.8.

**Actualización 31/10/2026:** el módulo tiene conversación propia y especificación para programación v1.0 («AXIARH - Modulo 4 - Especificacion para programacion»). Sus decisiones están en el registro, apartados 4.8 y 5.5. No se genera renuncia: toda salida voluntaria va por convenio, módulo B. La tabla siguiente queda como historial.

| Documento | Estado | Prioridad |
|---|---|---|
| Terminación al vencer el periodo de prueba o de capacitación | **Falta**; su candado exige el formato F-2 de la comisión | A |
| Terminación por vencimiento del plazo u obra (contratos determinados) | **Falta** | A |
| Renuncia voluntaria | **Falta** | A |
| Convenio de terminación por mutuo consentimiento | **Falta** | A |
| Aviso de rescisión | **Falta** | A |
| Acta administrativa de hechos | No se crea: la cubren FD-1, FD-2 y FD-5 del RIT (31/10/2026) | — |
| Recibo de finiquito | **Falta** | A |
| Constancia de salida | Borrador (otra conversación) | B |
| Acta de devolución y entrega de herramientas y cierre de accesos | **Falta**; documento formal propio (decisión 13) | B |
| Pago a beneficiarios por fallecimiento | **Falta**; debe seguir las reglas de reparto proporcional, abstención ante controversia y pago a menores del registro (4.3) | C |

**Conceptos del precálculo (bruto)**

| Concepto | Procede en |
|---|---|
| Salarios devengados | Siempre |
| Aguinaldo proporcional | Siempre |
| Vacaciones no disfrutadas y prima vacacional (con el porcentaje del RIT, PRIMA_VACACIONAL_PCT) | Siempre |
| PTU pendiente | Si hay reparto pendiente; ligado a D-08 B y D-11 |
| Prima de antigüedad | Despido o rescisión, con o sin causa; renuncia solo con 15 años o más |
| Indemnización constitucional y 20 días por año | Solo como escenario de negociación o de despido injustificado |

El precálculo dice «antes de impuestos y deducciones»; el recibo remite al CFDI de nómina. Cualquier descuento por daño a herramientas sigue la regla única del art. 46 del RIT (decisión 12). La devolución de herramientas se documenta con el acta, pero **no condiciona el pago del finiquito**: retenerlo por falta de devolución sería un riesgo.

**Faltantes**
- **A — Convenios y renuncias:** definir si el sistema prepara la ratificación ante el Centro de Conciliación.
- **A — Aviso de rescisión:** control del plazo y de la forma de entrega, con alerta de 5 días hábiles.
- **B — Alertas de baja ante el IMSS y ante Fonacot** (persona con crédito vigente).

---

## Módulo 5. Modificación de condiciones de trabajo

**Actualización 17/11/2026:** diseño terminado con la especificación v1.0 (registro 4.12). La matriz siguiente queda como historial; rige la sección 2 de la especificación. (20/11/2026) Especificación v1.1 con los encargos 1 y 2.

| Documento | Estado | Prioridad |
|---|---|---|
| Convenio modificatorio (salario, puesto, jornada, modalidad) | **Falta** | A |
| Comunicado de cambio de centro de trabajo | Propuesto | B |
| Comunicado de aumento de salario | **Falta** | B |
| Convenio de cambio a teletrabajo o de regreso a modalidad presencial (y de paso a o desde híbrido) | **Falta** | B |
| Comunicado de modificación de días en casa del híbrido | **Falta**; con TELE_AVISO_DIAS | B |
| Constancia de entrega del perfil de puesto actualizado | **Falta**; con PERFIL_AVISO_DIAS (cláusula 1.4) | B |
| Oficio de asignación REPSE (cada rotación) | Modelo propuesto | B |
| Actualización anual de datos y de beneficiarios (coincide con la revisión anual de perfiles) | **Falta** | B |
| Aviso de sustitución patronal | **Falta** | C |

**Matriz de cambios (ajustada con el contrato el 26/10/2026)**

| Cambio | Cómo se documenta |
|---|---|
| Aumento de salario | Comunicado |
| Cambio de centro dentro del ámbito geográfico | Comunicado |
| Actualización del perfil sin cambiar la naturaleza del puesto | Aviso con PERFIL_AVISO_DIAS y constancia (cláusula 1.4) |
| Rotación REPSE con lugar de trabajo del cliente | Oficio de asignación |
| Modificar o revocar días en casa del **híbrido** | Comunicado con TELE_AVISO_DIAS (M-H.8: la base es presencial y los días son revocables) |
| Cambio a **teletrabajo** (más de 40%) o regreso a presencial desde teletrabajo | Convenio firmado |
| Cambio de puesto, funciones de distinta naturaleza o categoría superior | Convenio firmado (cláusula 1.4); sin nuevo periodo de prueba ni de capacitación |
| Cambio de jornada u horario fuera de lo pactado | Convenio firmado |
| Cualquier reducción | Convenio firmado |

---

## Módulo 6. Validación de pago de PTU y aguinaldo

- Calendario de alertas: aguinaldo con AGUINALDO_FECHA_PAGO (a más tardar el 19 de diciembre; cálculo provisional 30 días antes y validación del contador, módulo 11); PTU con las fechas calculadas del kit de PTU.
- (15/11/2026) El módulo 11 registra el pago del aguinaldo aquí, con el CFDI como evidencia; D-14 de PTU toma el UUID del estado Pagada.
- **Resuelto (15/11/2026):** ver registro 4.13. Texto anterior — **A — Definir «validar»:** el cliente marca «pagado» y sube el CFDI de nómina o la dispersión bancaria, por persona o por lote. D-11 de PTU debe usar la misma evidencia.
- Personal que ya salió: el aguinaldo va en el finiquito; la PTU del ejercicio se le debe aunque ya no trabaje (EX_TRABAJADORES del kit de PTU).
- Conservación de los comprobantes como evidencia para inspección.

---

## Módulo 7. Capacitación: comisión mixta y SIRCE

| Documento | Estado | Prioridad |
|---|---|---|
| Juego de cuatro instrumentos (convocatoria u oficio al sindicato, constancia de publicación, acta de la jornada de elección, acta de integración e instalación con Bases) | En revisión por el usuario | A |
| F-2 Opinión sobre el periodo de prueba o de capacitación | Redactado | A |
| F-1, F-3, F-4, F-5 (sesión, firma digitalizada, sustitución, informe anual) | Redactados | B |
| DC-3 (constancia de competencias) | Formato oficial; flujo de autentificación definido | A |
| Plan y programa de capacitación (DC-2) | Fuera del PMV: Axia Capacitación | — |
| Exportación para el SIRCE | **Falta**; plazos ya identificados (DC-3 en 20 días hábiles, SIRCE en 60) | B |

**Límite vigente (15/11/2026, confirmado el 02/12/2026):** todo el módulo (comisión mixta, F-1 a F-5, DC-1, DC-3, SIRCE, DNC, planes y programas y gestión de cursos) está en Axia CYA. La DC-3 solo existe si la persona aprobó; en la terminación por no acreditar, la prueba es el expediente de la capacitación impartida (GC-5), que lee el módulo 4. ~~Límite del 26/10/2026: Axia RH cubría el SIRCE, la comisión mixta y el DC-1.~~

---

## Módulo 8. Fonacot

**Actualización 17/11/2026:** diseño terminado con la especificación de los módulos 6 y 8 (registro 4.13). La «constancia de afiliación» no se genera: la sustituye la ficha de afiliación con el convenio del Instituto. La tabla siguiente queda como historial.

| Documento o función | Estado | Prioridad |
|---|---|---|
| Constancia de afiliación del centro de trabajo | **Falta** | A |
| Alerta para la afiliación de empresas nuevas | **Falta** | A |
| Control de retenciones y entero | **Falta** | B |
| Aviso de baja de personas con crédito vigente | **Falta**; se conecta con el módulo 4 | B |

Decidido (26/10/2026): el PMV solo alerta y guarda evidencia; no calcula retenciones. Verificar en las reglas vigentes del Instituto Fonacot los plazos antes de fijar las alertas.

---

## Módulo 9. Análisis de jornada

**Actualización 20/11/2026:** diseño terminado con la especificación v1.0 («AXIARH - Módulo 9 - Especificación para programación»; registro 4.14). El visor de pre-nómina es este módulo. Layout de importación y formatos definidos (sección 2 de la especificación); los límites del tiempo extra de la reforma de 2026 quedaron en la tabla TE_LIMITES. Lo siguiente queda como historial.

- Validar la jornada pactada y la real contra el máximo por tipo de jornada y año, el descanso semanal y en jornada continua, el tiempo extra, la prima dominical, los descansos y festivos trabajados, y el tiempo de comida que cuenta como jornada.
- Reglas ya fijadas por el RIT: horas extra solo con orden previa (el tiempo sin orden se paga); tolerancia TOLERANCIA_MIN. (12/11/2026) El usuario retiró la regla del efecto del retardo.
- (12/11/2026) Las ausencias sin evento del checador alimentan las alertas de faltas y de patrón de ausentismo del módulo 10; la lactancia reduce la jornada esperada.
- **Verificar** si la reforma de 2026 cambió los límites del tiempo extra y esperar las disposiciones de la STPS del registro electrónico (vigencia: 1 de enero de 2027).
- **Decidido (26/10/2026):** los datos salen del archivo del reloj checador del cliente. **A — Falta** definir el layout de importación (persona, fecha, entradas y salidas) y qué formatos de checador se aceptan.

---

## Módulo 10. Permisos y licencias

**Alta en el mapa (12/11/2026).** Es la pantalla de eventos que el registro ya reconocía (26/10/2026). Conversación propia, separada del RIT. Diseño: «AXIARH — Módulo de permisos y licencias (diseño)» (https://claude.ai/artifact/CzspqdB6hqBzpXk5r9UgKB). Especificación para programación: «AXIARH - Módulo de permisos y licencias - Especificación para programación», v2.0 del 21/12/2026, con lógica y textos. Cadena de autorización y firma de la Empresa por RH designado: registro 4.9. Estado y decisiones: «Corte - Módulo de permisos y licencias».

| Documento o función | Estado | Prioridad |
|---|---|---|
| Catálogo de 18 eventos: A permisos, B licencias, C incapacidades del IMSS, D suspensiones del art. 42 | Terminado | A |
| Registros digitales SP-1 (permiso) y SUS-3 (reincorporación); notificación LIC-2 con acuse | Terminado | A |
| Documentos LIC-1 (lactancia), LIC-3 (licencia sin goce), INC-1 (aviso de accidente), INC-2 (transferencia de semanas prenatales), SUS-1 y SUS-2 (suspensiones) | Terminado | A |
| Alertas de faltas (ventana de 30 días) y de patrón de ausentismo | Terminado | A |

**Regla central:** el evento es la única fuente de ausencias para nómina, IMSS, PTU, vacaciones, finiquito y análisis de jornada.

**Lo que depende de este módulo**
- **RIT:** la conducta 60 del catálogo de conductas y la regla de evidencia no entregada del art. 31.
- **PTU:** días computables (registro 4.7), en lugar de los «eventos de incidencias» que el kit de PTU dejó como dependencia.
- **Módulo 4:** situaciones protegidas como alerta crítica con doble confirmación (agrega B3 y SITUACION_PROTEGIDA_TIPO), doble confirmación de la baja con B4 vigente y aviso de rescisión por SUS-2 vencido (fr. XIV Bis).
- **Módulo 9:** ausencias sin evento del checador y jornada reducida por lactancia.
- **Módulo 5:** reubicación en D4 (MOD-5) en lugar de SUS-2 mientras dure; INCAPACIDAD_PARCIAL al cerrar C2.
- **Firma electrónica:** SP-1, SUS-3 y el acuse de LIC-2 se apoyan en el «Corte - Firma electrónica». Resuelto: la especificación de firma electrónica admite al firmante de RH designado desde la v1.1.
- **RIT:** la cadena de autorización incluye los permisos legales, sin opción de negarlos. Resuelto en el RIT v1.3 (arts. 30 y 16 y tabla II).

**Pendientes:** verificaciones legales hechas el 21/12/2026; lactancia decidida, desde el regreso al trabajo.

---

## Módulo 11. Vacaciones y aguinaldo

**Alta en el mapa (15/11/2026).** Pantalla de eventos con conversación propia. Especificación: «AXIARH - Módulo de vacaciones y aguinaldo - Especificación para programación», v1.4 (21/11/2026), con los textos (sexta versión). Decisiones: registro 4.10 y «Corte - Módulo de vacaciones y aguinaldo».

**Lo que depende de este módulo**
- **Permisos (módulo 10):** VAC-1 es la segunda fuente de ausencias justificadas; un solo evento por día; la incapacidad prevalece e interrumpe las vacaciones. AGUINALDO_COMPUTA lo administra este módulo. (Aplicado en la especificación de permisos v1.6.)
- **RIT:** art. 36 con VAC_PROGRAMACION_MODO (aplicado en la v1.4; tres modos y párrafo de bloqueos y cupos en la v1.5; redacción final del párrafo nuevo en la v1.6, 18/11/2026).
- **Módulo 4:** saldos, proporcionales y prescritos (solo informativos); no duplicar el aguinaldo ya pagado.
- **Módulo 6:** registro del pago del aguinaldo con CFDI.

---

## Hilos que deben ir en el mismo sentido en todas las conversaciones

| Hilo | Documentos que toca | Regla común |
|---|---|---|
| Perfil de puesto | Contrato, lineamientos, periodo de prueba, terminación, modificación, RIT, comisión de capacitación | Versionado; generado por IA con validación humana; el firmado no cambia; es la base de la evaluación y de la detección de necesidades de capacitación |
| Comisión Mixta de Capacitación | Contrato (Cláusula Tercera, 3.1 a 3.4), formato F-2, terminación, DC-3, SIRCE | Su opinión (o la constancia de que se solicitó) es requisito de la terminación al vencer el periodo; el contrato no regula la opinión |
| Comisiones mixtas (RIT, capacitación, PTU) | Las tres actas de integración | Misma estructura de instalación más bases; mismo criterio de designación y número de representantes (decisión 3) |
| Temporalidad | Contratos de todo tipo, alertas, terminación, PTU (eventuales) | La causa de la temporalidad se captura siempre; las renovaciones se controlan |
| Procedimiento disciplinario | RIT, Anexo A, formatos disciplinarios, aviso de rescisión, carta responsiva, módulo de permisos | Mismos formatos para sanción, para determinación de responsabilidad por daño y para la propuesta de rescisión; la conducta 60 nace de la alerta de patrón del módulo de permisos |
| Beneficiarios | Kit, cláusula 19, actualización anual, fallecimiento, finiquito | Una sola designación vigente; suma 100%; reparto proporcional si fallece una persona designada |
| Confidencialidad | Contrato (cláusula 14), RIT (conductas 36, 39, 56 y 58), convenio, adenda, terminación | Cláusula base para todos; convenio solo para acceso calificado; misma definición de reproducción y extracción |
| Jornada | Contrato, RIT (Anexo B), registro electrónico, análisis de jornada, finiquito | El contrato fija lo pactado; las reglas operativas van en el RIT; los horarios salen de un solo catálogo (decisión 5) |
| Datos personales | Aviso de privacidad, Anexo 3, RIT, comisiones, PTU | Un solo aviso que cubre salud, pruebas, biométricos, ubicación, nómina para PTU y firmas de conformidad (decisión 7) |
| Firma y evidencia | Todos | FIRMA_MODALIDAD y la misma cláusula de firma electrónica en todos los documentos |
| Notificaciones | Todos | Correo personal de la carátula; lo legalmente formal (rescisión) sigue su propia forma |

---

## Decisiones que necesita el usuario

Contradicciones entre conversaciones, con la propuesta de Cerebro. Responder «aprobado» por número, o indicar otra solución.

**Resueltas el 26/10/2026:**
- Aprobadas como se proponen: 1, 2, 3, 7, 9, 10, 11, 12, 16, 17 y 18.
- 5: el software ya tiene catálogo de horarios; el Anexo B y la cláusula de jornada salen de él.
- 6: la periodicidad de pago viene del perfil de puestos, no del alta.
- 8: sin alerta automática ni variable de días; el F-2 se imprime junto con los documentos de terminación.
- 13: **cambia la propuesta**: habrá un acta formal de devolución y entrega como documento propio del módulo 4.
- 14: el sistema exige 100%, pero el documento conserva la regla de partes iguales con fines informativos.
- 18: el logo del cliente se ofrece en otro nivel de servicio.

- 4: resuelta; el software ya maneja los eventos en pantallas propias (baja, permisos y licencias, contratos, PTU, vacaciones y aguinaldo).

**Pendiente:** 15 (el usuario lo revisará).

**Resuelta el 15/11/2026 — 19 (aprobada como se propone).** Situaciones protegidas en la baja. El módulo 4 v1.4 (decisión del usuario del 10 y 12/11) eliminó el bloqueo por situaciones protegidas y su mensaje. El módulo de permisos (decisión 6 del usuario, 12/11) envía SITUACION_PROTEGIDA para bloquear la baja (incapacidad en curso, maternidad, lactancia, Declaración Especial de Ausencia y licencia por hijo con cáncer) y pide doble confirmación con comisión permanente vigente (BAJA_CONFIRMACION_B4). **Propuesta de Cerebro:** respetar la decisión del módulo 4 (sin bloqueo) y convertir SITUACION_PROTEGIDA en una alerta crítica que exige doble confirmación con registro de quién confirma, igual que B4. Así no se impide operar, pero queda constancia de que la Empresa conocía la situación y decidió continuar.

| # | Contradicción | Propuesta de Cerebro |
|---|---|---|
| 1 | **Marca de variables en el texto.** El registro fija MAYÚSCULAS sin delimitador; el RIT y la PTU usan {{MAYÚSCULAS}}; las condiciones aparecen como [SI], ⟦SI⟧, [[SI]] u «Opcional —». | Nombre en MAYÚSCULAS_CON_GUION_BAJO y, dentro del texto, entre llaves dobles: {{REGISTRO_GEOLOC}}. Condiciones siempre [SI condición] … [FIN SI]. Las llaves le permiten al ingeniero localizar cada variable sin ambigüedad. |
| 2 | **Términos definidos en instrumentos colectivos.** El RIT, la comisión de capacitación y la PTU usan «el patrón» y «personas trabajadoras» en minúscula. | «la Empresa» en todos los documentos, salvo citas legales y denominaciones legales de las comisiones. En instrumentos colectivos, «las personas trabajadoras» en plural y minúscula; «la Persona Trabajadora» queda para documentos individuales. |
| 3 | **Designación de representantes obreros.** La CMRIT es por designación sin elecciones; la comisión de capacitación y la de PTU, por votación secreta. El número de representantes también difiere. | Votación para capacitación y PTU, porque sus actos afectan a cada persona (terminación del periodo y reparto) y su legitimidad será impugnada; **una sola jornada de elección** para ambas comisiones. La CMRIT conserva la designación con conformidad, o se elige en la misma jornada si el cliente quiere. Número: una variable común de representantes por parte (mínimo 1), igual en las tres. El personal de confianza vota y no es candidato en las tres. |
| 4 | **Datos que no caben en los tres niveles:** elecciones, sesiones, opiniones, ejercicio de PTU, terminaciones y modificaciones. | Agregar un **cuarto nivel: procedimientos y eventos**, que captura RH o consultoría cada vez que ocurren y que usa los datos de los niveles 1 a 3 sin repetirlos. |
| 5 | **Horarios.** El registro los define por puesto; el Anexo B del RIT, por centro y turno. | Catálogo de turnos en la configuración de la empresa (centro, nombre, tipo de jornada, días, entrada, salida, comida, descanso). Cada puesto se liga a uno o varios turnos. El Anexo B y la cláusula de jornada salen del mismo catálogo. |
| 6 | **Periodicidad de pago.** El registro la captura por persona; el RIT, como variable de empresa. | La empresa habilita las periodicidades y los días de pago; el alta elige entre las habilitadas (solo semanal en trabajo material); el RIT lista las habilitadas. |
| 7 | **Biométricos y ubicación.** El kit decidió que no dependen del consentimiento; el Anexo 3 del contrato da opción de negarse y un medio alterno; el registro habla de consentimiento separado. | Riesgo, explicado una vez: los datos biométricos pueden ser datos sensibles que requieren consentimiento expreso conforme a la LFPDPPP 2025 (verificar el texto vigente). Propuesta: la **ubicación** sin opción de negarse, fundada en la relación de trabajo y el registro de jornada; los **biométricos** con consentimiento expreso y un medio alterno (PIN o tarjeta) mientras se verifica la ley. El aviso y el Anexo 3 deben decir lo mismo. |
| 8 | **Alertas de la comisión de capacitación.** DIAS_AVISO es configurable en la Base 14; el registro fija alertas no configurables. | Sin variable: la Base 14 dice que la Empresa solicita la opinión con la anticipación que fija el sistema, y el sistema la solicita con la alerta de 3 semanas antes del vencimiento. |
| 9 | **PTU por captura.** Con totales globales no se calcula el reparto individual ni el tope. | La vía de captura pide, por persona, días trabajados y salario devengado del ejercicio; no se admiten solo totales globales. |
| 10 | **Pendientes de diseño de la PTU.** | El personal de confianza vota (igual que en capacitación); el tiempo en cualquier comisión mixta es tiempo de trabajo con goce de salario; el dictamen tiene una versión publicable sin salario diario (nombre, días computables y monto), y la versión completa queda a disposición de la comisión y de cada persona respecto de sus propios datos. |
| 11 | **Procedimiento previo a la rescisión.** El RIT lo deja facultativo, pero lo lista como pendiente. | Facultativo, como está. Un procedimiento obligatorio autoimpuesto puede volverse en contra de la Empresa si no se sigue; confirmar con la búsqueda de criterios judiciales que ya está en pendientes. |
| 12 | **Descuentos por daño.** La carta responsiva prohíbe compensar con salario o finiquito; el art. 46 del RIT permite el descuento con autorización previa firmada en el resguardo. | Una sola regla: el descuento procede solo si el Comité determina la negligencia con audiencia, existe la autorización previa firmada y se respetan los límites legales. La carta responsiva remite al art. 46 en lugar de prohibir. |
| 13 | **Acta de devolución de equipo.** El mapa la tenía como documento faltante; el inventario ya tiene fila de devolución y cancelación de accesos. | (Sustituida) Acta formal de devolución y entrega como documento propio; no condiciona el pago del finiquito. |
| 14 | **Beneficiarios.** El formulario exige que sumen 100%; el documento prevé partes iguales si no suman 100%. | Quitar del documento la regla de partes iguales; el sistema no permite generar una designación que no sume 100%. Se conserva el reparto proporcional por fallecimiento. |
| 15 | **Lineamientos frente al perfil de puesto.** Los lineamientos regulan 10 apartados, piden «a quién reporta», dicen «hasta 180 días» y activan teletrabajo desde el perfil. | Manda el formato del perfil (8 apartados, sin «Reporta a»). Los lineamientos se ajustan: periodo fijo según el atributo del puesto, y el perfil solo indica si el puesto admite días en casa (TELE_APTO); el módulo lo activa el alta. |
| 16 | **Repeticiones de la ley en el RIT** (reposo de 30 minutos, cómputo del tiempo de comida). | Aceptarlas como excepción operativa, porque el RIT debe poder aplicarse sin consultar la ley. Agregar la excepción a la convención de la sección 10 de las instrucciones. |
| 17 | **Coordinación de la comisión de capacitación.** El registro la fija como patronal; la Base 9 permite que la secretaría la supla. | La secretaría puede suplir solo para convocar y conducir una sesión, sin cambiar la titularidad de la coordinación. |
| 18 | **Marca en los documentos.** Algunos títulos dicen «AEXIS» y el registro usa «AXIARH». | Los documentos generados para el cliente no llevan marca del sistema. AEXIS o AXIARH solo en notas internas. |

---

## Revisión de las pantallas del software (26/10/2026)

Hallazgos para el ingeniero, de mayor a menor riesgo.

**Respuestas del usuario (26/10/2026):** 1, alerta y nueva firma del perfil cuando cambie, extendida a jornada, salario y prestaciones (aprobada); 3, máximos por año aceptados; 7, salario fijo por puesto; 4, catálogo de clientes REPSE (aprobado; abajo); 10 y 11, aceptados; 12, la comisión de seguridad e higiene se quita por ahora.

**Propuesta para el hallazgo 4 (centro de trabajo REPSE):** eliminar el centro genérico «Instalaciones del beneficiario»; crear en la configuración de la empresa un catálogo de clientes REPSE (razón social, RFC, domicilio de cada instalación, fecha y número del contrato de servicios, actividad REPSE que se presta); en el alta, con REPSE = Sí y lugar Cliente, el centro de trabajo se elige de las instalaciones de ese catálogo, su domicilio se imprime en el contrato y se genera el oficio de asignación; cada reasignación es un nuevo oficio desde el módulo 5.

**Jurídicos**
1. **Cambios al catálogo que alteran contratos vigentes.** «Si cambias una jornada, se actualizan los puestos que la usan» (y lo mismo al editar un puesto, sus prestaciones o el tabulador). Para las personas ya contratadas eso es una modificación de condiciones de trabajo: debe aplicarse solo a altas nuevas, o disparar el módulo 5 (comunicado o convenio según la matriz) para cada persona afectada, nunca cambiar en silencio sus condiciones.
2. **Motivo «Despido injustificado» en la baja.** Registrarlo en el sistema de la empresa es una confesión. Los motivos deben ser las formas legales de terminación; la indemnización se muestra como escenario de negociación.
3. **Límites de jornada fijos.** La pantalla «Lo que marca la LFT» muestra 48, 42 y 45 horas. Desde el 1 de enero de 2027 el máximo diurno es 46; debe usarse la tabla por año del registro (5.4).
4. **«Instalaciones del beneficiario del servicio» como centro de trabajo sin domicilio.** Con REPSE_LUGAR_TIPO = Cliente, el centro es el domicilio del cliente del oficio de asignación; un centro genérico no se puede imprimir en el contrato.
5. **Seguro de vida como prestación.** Si existe, la designación de beneficiarios debe advertir que los del seguro se designan en el formato de la aseguradora.
6. **Comisión mixta de capacitación:** la leyenda dice «obligatoria con más de 50»; también lo es si la empresa usa periodo de prueba o capacitación inicial.
7. **Tabulador por rango (mínimo y máximo) frente a «salario predeterminado».** Pendiente de decisión. Si hay rango, conviene documentar el criterio para ubicar a cada persona (antigüedad, desempeño) por el principio de igual salario por trabajo igual; el puesto de prueba ya muestra $315.04 a $872.73 para el mismo puesto.

**Del sistema**
8. Horario y horas por semana se escriben a mano: deben calcularse de los días y horas de entrada y salida, y el descanso semanal validarse contra los días laborados (el puesto de prueba dice 46 horas con «9 a 5» de lunes a sábado medio día, y descanso rotativo con días fijos).
9. El mínimo de 30 minutos de descanso aplica a la jornada continua; la leyenda lo exige siempre.
10. Faltan en «Agregar puesto»: periodicidad de pago (decidido: viene del puesto), sistemas y plataformas, información confidencial, propiedad intelectual del catálogo, puesto crítico para la seguridad y áreas con riesgo para embarazo, lactancia o menores.
11. Faltan en «Alta de la empresa»: folio, vigencia y actividades REPSE, correo para datos personales, dominio de correo institucional, forma y día de pago, afiliación a Fonacot, autoridad de inspección (federal o local) y la opción de varios registros patronales.
12. La comisión de seguridad e higiene aparece como pendiente en Axia RH, pero es materia de Axia NOMs (NOM-019). Decidir si en el PMV solo se alerta.
13. Sin validación de dígito verificador en registros anteriores (CURP de «amir»), y la ficha muestra «Forma de pago: Semanal» (es la periodicidad).

---

## Encargos vigentes (actualizado el 20/11/2026)

Cada conversación lee aquí lo que le toca cuando el usuario le dice «revisa el registro».

**RIT y CMRIT**
- Cumplidos según el corte del 15/11/2026: encargos 1 a 11 (incluidos el acta de la CMRIT con el criterio común, días computables, art. 30, art. 16 y tabla II, y firma de FR-1).
- (21/11, decisión P6 del diccionario; aplicada por Cerebro en la v1.7 del proyecto y de GitHub) MOD_PRUEBA es pregunta de la configuración de la empresa, no dato del paquete (8.1 y 10). El texto del art. 41 no cambia.
12. **Cumplido (v1.5).** (15/11) El documento del Comité de Integridad y Disciplina se redacta en Axia Compliance; el RIT solo conserva la remisión del art. 79 y COMITE_INTEGRANTES como catálogo interno.
13. **Cumplido (v1.5); ver el 15.** (17/11, encargo del usuario desde vacaciones) **Art. 36**: primer párrafo condicionado a los tres valores de VAC_PROGRAMACION_MODO (Calendario anual, texto vigente; Periodos de solicitud por antigüedad; A solicitud) y párrafo nuevo para todos los modos sobre días bloqueados y cupos, con la redacción propuesta en la sección 4 del «Corte - Módulo de vacaciones y aguinaldo». Conservar el disfrute continuo del periodo mínimo, la distribución del resto, la prohibición de compensar con dinero y la remisión al art. 30. Cambiar el modo con el RIT depositado exige nuevo depósito.
14. **Cumplido (v1.5).** (17/11, del módulo 5) Especificación 2.6: el comunicado de horarios ajustados por reducción legal es MOD-2 «Ajuste legal de jornada» del módulo 5; el anexo de horarios lee la jornada de cada persona solo para el resumen.
15. **Cumplido (v1.6, 18/11).** (18/11, de vacaciones) Art. 36, párrafo nuevo: la v1.5 dice «sin mover las ya autorizadas sin su conformidad». Sustituir por la redacción final del «Corte - Módulo de vacaciones y aguinaldo» (sección 4): «Esas medidas no modifican, sin la conformidad de la persona trabajadora, las vacaciones que haya solicitado o que se le hayan autorizado antes de que la Empresa las dé a conocer.» (prevalece lo que se registra primero). Si el RIT pregunta VAC_PROGRAMACION_MODO en su pantalla, debe leer y escribir el mismo campo que el módulo de vacaciones.
16. **Cumplido (v1.6, 18/11).** (18/11, del paquete) DIAS_EN_CASA_EMPRESA ya no puede derivarse de TELE_APTO (eliminada el 13/11): definir su origen. Resuelto por el usuario: pregunta de la empresa, sin valor por omisión, con alerta si un alta tiene DIAS_EN_CASA_ACTIVO = Sí y la empresa dice No (registro 4.4).
17. **Cumplido (v1.6, 18/11).** (18/11, del paquete) Anexo de horarios: contemplar el descanso rotativo (DIAS_TRABAJO_SEMANA, sin días fijos) y no imprimir «Rotativa» como tipo de jornada; ya no existe PUEDE_SALIR.
18. **Cumplido (v1.7, 18/11; maestro rev. 1388, formatos rev. 39).** (18/11, decisión del usuario) **Plazos del expediente disciplinario en días naturales.** Cambiar de días hábiles a días naturales: arts. 80, fr. 4 (revisión de la falta leve), y 81, frs. 1, 2 y 4 (reporte de la jefatura, audiencia, notificación e inicio de la suspensión); conducta 43; FD-1 (audiencia), FD-2 (cierre), FD-4 (revisión); especificación 0 («Días hábiles del RIT») y 4.3. El art. 83 ya está en días naturales. La definición de días hábiles del art. 5 se conserva para los demás plazos del RIT (justificación de ausencias, aclaraciones, nómina, denuncias, permisos). (18/11, aprobado por el usuario) Reglas complementarias: si la audiencia o el inicio de la suspensión caen en un día de descanso de la persona, pasan a su siguiente día laborable; si el plazo de revisión de la persona vence en su día de descanso, se extiende a su siguiente día laborable; la duración de la suspensión (1 a 8 días) se cuenta en días laborables del turno. Las fechas exactas las decide RH: el sistema las propone con estas reglas y RH puede cambiarlas, con las validaciones de plazo de 4.3. Proponer cómo se redacta en los arts. 80 y 81 sin perder la remisión a la decisión de RH.
19. (03/12/2026, aprobado por el usuario; aplicado por Cerebro en la especificación v1.9, proyecto y GitHub) **Disposiciones de bipedestación (DOF 03/12/2026).** Pasar al maestro el art. 54 nuevo, el numeral 1 del art. 11 y el art. 88 condicionados a HAY_BIPEDESTACION, y el Anexo D «Trabajo de pie», con el texto de la nota de Cerebro de la v1.9. No revertirlo. Revisar si el formato FR-2 o el dictamen necesitan mencionar el Anexo D.

**Paquete de contratación**
- Cumplidos según el corte del 20/11/2026: encargos 1, 2 y 5 (17/11), 3 (13/11), 4 (versión para programación regenerada el 20/11/2026) y **6 y 7 (20/11/2026, contrato rev. 506; versión para programación de 204 variables regenerada después de la decisión 32)**.
8. **Cumplido (21/11, decisión 33; contrato rev. 507, 205 variables).** (20/11, del módulo 9) Agregar al diccionario del kit la variable del consentimiento biométrico del registro de jornada con el nombre **BIOMETRICO_JORNADA_CONSENT**.
9. **Cancelado (21/11, decisión del usuario; registro 4.3 bis).** La casilla de biométricos del registro de jornada se imprime siempre; no hay nada que cambiar en el paquete.
- (21/11, decisiones P1, P3 a P7, P9 y P10 del diccionario; aplicadas por Cerebro en «Paquete de contratación — Variables y dependencias», proyecto y GitHub) PATRON_REG_PATRONAL derivada del centro; SALARIO_PERSONA con PUESTO_SALARIO_BASE y la zona del centro o de la instalación; propiedad intelectual con PI_ACTIVAR = Sí y PUESTO_PI con filas (desde el 25/12/2026, solo con PI_ACTIVAR = Sí); alerta de PRUEBA_OPCION frente a MOD_PRUEBA; REPSE_APLICA en el alta; PERIODICIDAD del puesto; edad y sexo de la CURP. (22/11) Cerebro aplicó también las decisiones en el texto completo («AEXIS - Paquete de contratación - VERSIÓN FINAL.txt», proyecto y GitHub `paquete-de-contratacion-version-final.txt`), incluido el marcador de la cláusula décima quinta [SI PI_ACTIVAR = Sí Y PUESTO_PI tiene filas]. La conversación del paquete no tiene tareas pendientes por estas decisiones; no debe revertirlas.

**Comisión de capacitación:** (15/11/2026) sale de Axia RH y pasa al proyecto de Axia CYA, que hereda los encargos pendientes (criterio común de comisiones, corte pendiente desde el 26/10, SIRCE). Axia RH solo necesita que Axia CYA mantenga las variables F2_* que lee el módulo 4. (27/11/2026) Proyecto «AXIA CAPACITACIÓN» configurado; sus encargos viven en `axia-cya/mapa.md`.

**Kit de PTU**
- Cumplidos 1 a 3 (modelo rev. 87 y especificación v1.0, 20/11/2026) y 4 (rev. 89 y especificación v1.1, 21/11/2026). La v1.2 (rev. 92, 21/11/2026) agrega FIRMA_COMISION.
5. **Aplicado por Cerebro en GitHub y en la especificación del proyecto (21/11, autorizado por el usuario).** (21/11, decisión del usuario; registro 4.10) Quitar la frase «el descanso proporcional que el módulo 9 descuenta en nómina (art. 72 LFT)», que sigue en la tabla de cambios (cambio 3) y al final de R-4 (5.2), y la misma frase del corte. El módulo 9 v1.1 ya no descuenta el descanso. Redacción sugerida: «Cada falta confirmada o día sin goce resta solo su propio día; ninguno resta el día de descanso». La regla de PTU_COMPUTA no cambia.
4. **Cumplido (v1.1, 21/11).** (20/11, del módulo 9) Con VIA_CALCULO = Automático, contar como no computables solo las faltas **confirmadas** del módulo 9; las «por confirmar» no descuentan días. Confirmar que R-4 ya lo dice o agregarlo en la tabla PTU_COMPUTA.
1. (17/11, de los módulos 6 y 8) Regla R-3: «Pagada» = CFDI o dispersión cotejados en el módulo 6; la firma de D-14 deja de ser condición del estado (D14_FIRMADO, alerta sin revertir). D-14 toma UUID_CFDI, FECHA_PAGO, FORMA_PAGO y REFERENCIA_DISPERSION de la obligación en «Pagada»; con dispersión sin UUID se genera sin el folio fiscal y se versiona al cargarlo.
2. (17/11) D-11, Parte 2: su Anexo 1 sale del módulo 6, sin cambio de texto.
3. (17/11, del módulo 5) Leer SALARIO_PERSONA y la versión de condiciones de cada persona.

**Módulo 4 (terminación)**
- (20/11, al integrar) Cumplidos 1 a 11 en la especificación v1.5 (17/11/2026; «Corte - Módulo 4», actualización 7) y 12 a 14 en la misma v1.5 con los agregados del 20/11/2026 (actualización 10).
15. **Cumplido (v1.5, cambio 18, 21/11).** (20/11, del módulo 9) Precargar en «Otros devengados» el tiempo extra pendiente a BAJA_FECHA (validado y no exportado, y ajustes pendientes) con sus tipos Tiempo extra, Prima dominical, Descanso laborado y Festivo laborado, como sugerencia editable (sección 10 de la especificación del módulo 9). Sustituye la dependencia «Tiempo extra pendiente y tasas vigentes» de la sección 9.
1. (15/11, decisión 19) Recibir SITUACION_PROTEGIDA del módulo de permisos como alerta crítica, sin bloqueo, con doble confirmación y registro de usuario, fecha y hora (BAJA_CONFIRMACION_PROTEGIDA, nueva, evento de baja); B4 con la misma mecánica (BAJA_CONFIRMACION_B4). Nunca se imprime. (17/11) El texto de la alerta usa SITUACION_PROTEGIDA_TIPO, que envía el módulo de permisos.
2. (15/11) Adoptar la sección 11 de la especificación de vacaciones (saldos, proporcionales y prescritos solo informativos) y no duplicar el aguinaldo ya pagado en el año.
3. (15/11) Sección 7.7, regla 2 del acta de devolución: actualizarla al art. 46 vigente del RIT (investigación por los arts. 80 y 81; descuento con reconocimiento en FD-5 o determinación en FD-3, conforme al art. 27).
4. (15/11) Referencias al «Anexo A» del RIT como catálogo de conductas: decir «catálogo de conductas del RIT», sin letra.
5. (12/11) SUS-2 vencido (art. 47, fr. XIV Bis) es antecedente del aviso de rescisión, que es servicio aparte.
6. (17/11, de los módulos 6 y 8) Enviar al módulo 6 la evidencia del pago capturada en el cierre de la baja (comprobante del Anexo 2 y CFDI), con su cotejo; lo que el módulo 4 exige para cerrar no cambia.
7. (17/11) Renglón automático «Crédito Fonacot»: solo la amortización del último periodo de salario pagado (FONACOT_RETENCION_FINIQUITO), con aviso si supera la retención mensual de la cédula. En fallecimiento, sin renglón de Fonacot y con alerta del aviso de defunción (15 días hábiles).
8. (17/11) FONACOT_AVISO_DIAS = 5 días hábiles por omisión (convenio, cláusula Quinta); quitar «pendiente de verificar». La alerta es la misma incidencia de baja del módulo 8.
9. (17/11) Con FONACOT_AVISO_PERSONA = Sí y FONACOT_CREDITO = Sí, agregar FON-1 al paquete de baja (salvo fallecimiento).
10. (17/11, de vacaciones) Al dar de baja, liberar el cupo de los bloques de vacaciones que se cancelan.
11. (17/11, del módulo 5) Leer SALARIO_PERSONA y la versión de condiciones de la persona en el precálculo.
12. (18/11, del paquete) Otras deducciones: los renglones automáticos de Infonavit y Fonacot pueden precargarse con INFONAVIT_DESCUENTO_VALOR y FONACOT_DESCUENTO_MONTO como sugerencia editable; en Fonacot rige además el encargo 7.
13. (18/11, del paquete) Acta de devolución: DEV_BIENES puede precargar el valor de reposición por bien de la carta responsiva.
14. (18/11, decisión del usuario) Acta de devolución: admite firma electrónica o autógrafa, según se haga la entrega; testigos solo con negativa (registro 4.11).

**Módulo 10 (permisos y licencias)**
- (01/12, decisión del usuario; aplicado por Cerebro en la v1.9 del proyecto y de GitHub) INC-1 se dirige a «la Inspección del Trabajo competente» con texto fijo; AUTORIDAD_INSPECCION eliminada. Solo incorporarlo en la siguiente versión.
- Cumplidos 1 a 6 (especificaciones v1.7 y v1.8, 17/11/2026) y 7 y 8 (v1.9, 21/11/2026).
- (21/11, aplicado por Cerebro en la v1.9 del proyecto y de GitHub) INC-1 usa SALARIO_PERSONA en lugar de SALARIO_DIARIO, y AUTORIDAD_INSPECCION guarda solo el nombre de la autoridad (decisión P2 del diccionario). Solo incorporarlo en la siguiente versión.
7. **Cumplido (v1.9).** (20/11, del módulo 9) Recibir las ausencias sin evento como «falta por confirmar» y «falta confirmada»: las por confirmar solo alimentan las alertas preventivas y de patrón, etiquetadas; la alerta de cuarta falta (art. 47, fr. X) usa solo confirmadas. Una falta confirmada que después recibe evento justificado se borra (validación 1).
8. **Cumplido (v1.9; DATOS_SENSIBLES_ACCESO).** (20/11, del paquete, decisión 32) Las constancias de detención o arresto y la Declaración Especial de Ausencia (D5) son **datos sensibles**: acceso solo para el personal de RH autorizado, sin mostrarlas a jefaturas ni en reportes generales. Revisar si la especificación las trata como datos laborales y corregirlo.

**Módulo 11 (vacaciones y aguinaldo)**
- Cumplidos 1 a 3 (especificación v1.2, 17/11/2026) y 4 (v1.3, 21/11/2026).
5. **Cumplido (v1.4, 21/11).** (21/11) Corregir la nota de 10.3 que dice que «el módulo 9 descuenta en nómina el descanso proporcional».
4. **Cumplido (v1.3).** (20/11, del módulo 9) AGUINALDO_COMPUTA cuenta como no computables solo las faltas **confirmadas** del módulo 9; las «por confirmar» no descuentan días.

**Módulo 6 (validación de pagos)**
1. **Cumplido (v1.1, 21/11).** (20/11, del módulo 9) El cotejo del CFDI usa PAGO_CLAVES_SAT, única tabla de claves; CONCEPTO_CLAVE_NOMINA solo liga conceptos a ella. No hace falta otra tabla.

**Módulo 5 (modificación de condiciones)**
- Cumplidos 1 y 2 (especificación v1.1, 20/11/2026).
1. (18/11, del módulo de permisos) MOD-5 por «Falta de documentos» aceptada: devolver al módulo de permisos D4_REUBICACION = Sí y D4_REUBICACION_FIN; quitar «verificar con el módulo de permisos» de la nota de MOD-5; agregar al texto de MOD-5, en esa causa, que la reasignación no modifica el plazo legal para regularizar la situación.
2. (18/11, del paquete) SALARIO_PERSONA_LETRA con la fórmula «… pesos NN/100 M.N.», la misma de la carátula del contrato; si MOD-1 o MOD-2 usan otra, unificar.
- TELE_AVISO_DIAS queda confirmada como variable de empresa (registro, sección 2).

**Módulo 9 (análisis de jornada)**
- Cumplidos 1 y 2 (especificación v1.0, 20/11/2026, secciones 3.1 y 14.3) y 3 a 5 (v1.1, 21/11/2026; sección 8.4 nueva y caso 19).
3. **Cumplido (v1.1).** (20/11, de Cerebro) Renombrar BIOMETRICO_CONSENTIMIENTO a **BIOMETRICO_JORNADA_CONSENT** (registro 4.14); quitar «confirmar el nombre con el kit».
4. **Cumplido (v1.1).** (21/11, decisión del usuario desde vacaciones; registro 4.10 y 4.14) **Quitar el descuento del descanso proporcional.** La falta confirmada y el día sin goce descuentan solo el salario de su propio día, nunca la parte proporcional del descanso (se elimina la fórmula «salario × días no laborados ÷ días laborables de la semana» de 4.5 y su renglón «Descanso proporcional (art. 72)» de la salida a nómina, 8.1). Revisar los casos de prueba 6 y 18 (el 6 queda en $480.00).
5. **Cumplido (v1.1, 8.4).** (21/11, del módulo 4; aprobado por el usuario el 21/11, registro 4.14) Sin aviso del módulo 4: los conceptos pendientes que el finiquito precarga en «Otros devengados» siguen como pendientes en el módulo 9. Para evitar el doble pago dentro de este mismo módulo, una persona con baja no se exporta en periodos posteriores a BAJA_FECHA y sus pendientes quedan con la etiqueta «Revisar en el finiquito», sin entrar a la salida a nómina. Si la conversación lo ve inviable, proponer otra solución sin pedir datos al módulo 4.
1. (17/11, del módulo 5) La jornada esperada se toma de la versión de condiciones de cada persona y de las constancias MOD-5 vigentes.
2. (18/11, del paquete) El catálogo de jornadas ya no indica si la persona puede salir durante el descanso (PUEDE_SALIR eliminada); con descanso rotativo, DIAS_TRABAJO_SEMANA sin tabla de días y el art. 69 solo se valida con descanso fijo.

**Primera corrida de los módulos 1 a 5: hecha (observaciones del usuario del 01/12/2026). Segunda corrida: lista para cargar** con `axia-rh/especificaciones/corrida-2-modulos-1-a-5.md` (paquete corte del 01/12, RIT v1.8, módulo 5 v1.3, PTU v1.3 y módulo 4 v1.5 sin cambios de texto).

**Retroalimentación de la prueba del software (01/12/2026), aplicada por Cerebro**
- **Paquete de contratación (texto completo y variables, proyecto y GitHub):** trabajadores REPSE en el cliente con centro de adscripción y lugar de prestación; carátula, M-R.3, reglas y validaciones ajustadas. No revertirlo.
- **RIT (GitHub y proyecto):** art. 9, validación 2.5, vista previa del acta de la CMRIT y «Descargar todos» (0.1, reglas 9 y 10). Pasarlo al maestro en la siguiente versión.
- **Módulo 5 (v1.3, proyecto y GitHub):** sin MOD_ORIGEN; casilla MOD_READAPTACION; módulo de centro de MOD-1 con adscripción y lugar de prestación; MOD-4 solo para pasar de la Empresa a un cliente; variante de MOD-2 para el regreso (MOD_CAMBIA_ADSCRIPCION). La v1.3 une la v1.2 de la conversación del módulo 5 (30/11) con estos cambios; la conversación del módulo 5 debe tomarla como base y pasar al maestro los textos de MOD-1 y MOD-2.
- **Todas las especificaciones:** vista previa y «Descargar todos» son reglas de pantalla de todo el sistema (registro 5.0; PROGRAMACION.md).
- **Kit de PTU (corte del 01/12, actualización 6; v1.3 copiada a GitHub con nota de Cerebro):** integrado al registro (catálogo, sección 2 y 4.7) y al diccionario 1.4 (SINDICATO_REPRESENTANTE; AUTORIDAD_INSPECCION solo para INC-1). Formato de moneda $1,000.00 y «solo se pregunta lo que el sistema no sabe» pasan a reglas de todo el sistema (registro 5.0; PROGRAMACION.md). Los ajustes de coherencia de la nota de Cerebro (EJERCICIO calculada, sección 4, FECHA_CONFIRMACION_CALCULO) se incorporan en el maestro en la siguiente versión.
- **AUTORIDAD_INSPECCION eliminada (01/12/2026, decisión del usuario):** INC-1 dice «la Inspección del Trabajo competente» con texto fijo (nota de Cerebro en la especificación de permisos, proyecto y GitHub). Programador: quitar el campo de la pantalla de la empresa. **Aviso para Axia NOMs:** la tenía listada como variable de Axia RH para documentos dirigidos a la autoridad; debe usar el mismo criterio de texto fijo.
- **Módulo 5:** el usuario aprobó el 01/12/2026 los ajustes de Cerebro de la v1.3 (MOD-4 solo para pasar a un cliente, variante de MOD-2 para el regreso, alerta IMSS solo por cambio de adscripción).

**Disposiciones de bipedestación (03/12/2026, aprobado por el usuario)**
- RIT v1.9 con art. 54 nuevo y Anexo D; diccionario v1.5 con PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO, CENTRO_DESCANSO_BIPEDESTACION y CENTRO_DESCANSO_UBICACION; alerta de nuevo depósito antes del 3 de marzo de 2027. Para el programador: corrida del RIT con la tabla de cambios respecto de la 1.8; **se carga con la segunda corrida de los módulos 6 a 11** (la de 1 a 5 no se reabre).
- **Aviso para Axia NOMs (el usuario lo traslada; decisión del 03/12/2026, registro 4.4):** crear una ficha de cumplimiento de trabajo de pie por centro de trabajo, con casilla y evidencia para cinco puntos: (1) trabajo de pie incluido en el diagnóstico y en el programa de la NOM-030; (2) señalización de las áreas de descanso; (3) información a las personas trabajadoras sobre los riesgos de trabajar de pie; (4) canalización médica de quien presente molestias; (5) asientos adecuados y seguimiento de las fallas reportadas a la comisión de seguridad e higiene. Debe leer de Axia RH, sin recapturar, PUESTO_BIPEDESTACION y PUESTO_ASIENTO_EN_PUESTO (organigrama) y CENTRO_DESCANSO_BIPEDESTACION y CENTRO_DESCANSO_UBICACION (catálogo de centros), y mostrar si el RIT con el art. 54 nuevo está depositado. Las medidas que deben constar en el RIT (art. 54 y Anexo D) no se duplican en la ficha. Vigencia de las disposiciones: 3 de marzo de 2027.

**Primera corrida de los módulos 6 a 11 (03/12/2026; observaciones del usuario, registro 4.15), aplicada por Cerebro**
- **Menú:** PTU (con sus pagos), Aguinaldo (pantalla propia, con sus pagos) y Vacaciones y permisos (una sola pantalla); desaparece «Pagos de PTU y Aguinaldo». Notas de Cerebro en las especificaciones de los módulos 6 y 8, del kit de PTU, de vacaciones y aguinaldo y de permisos.
- **Carga de CFDI por arrastre** en PTU, Aguinaldo y el cierre de la baja, con el resultado del cotejo antes de confirmar.
- **Expediente completo** de la persona, por año, con descarga en ZIP e índice (registro 4.15).
- **Calendario** de vacaciones y permisos con el aspecto de Google Calendar y los días de descanso obligatorio con su nombre.
- **Pedidos a Axia Plataforma:** pantallas sin nombres técnicos; proveedores de correo y SMS; acceso a «Firmas electrónicas» desde el panel general.
- **Encargo de Axia NOMs del 03/12 atendido:** RIT_MODELO_VERSION y RIT_BIPEDESTACION_DEPOSITADO (RIT v1.9, cambio 7; diccionario v1.6).
- **Resuelto por el usuario (03/12):** zona de carga de Vacaciones y permisos con evidencia de eventos y CFDI de vacaciones y prima vacacional; checador con archivo de ejemplo (notas de Cerebro en las especificaciones de vacaciones, permisos, módulos 6 y 8 y módulo 9).
- **Observaciones para el programador (van en la segunda corrida):** la ventana de preferencias del calendario anual aparece «del 17 dic 2025 al 31 dic 2025» con el calendario publicado el 03/12/2026 (debe ser del año que se programa); «Faltan datos para generar su contrato: Horario, Horas por semana» no se pide a la persona: sale de la jornada del puesto, y si el puesto no tiene jornada el aviso debe decirlo y llevar al puesto.
- **Segunda corrida de los módulos 6 a 11: lista para cargar** con `axia-rh/especificaciones/corrida-2-modulos-6-a-11.md` (incluye el RIT v1.9 y el expediente completo).
- **Encargos de Axia NOMs del 02/12/2026 (NOM-019):** atendidos el 05/12/2026; el sindicato por centro, por decisión del usuario, es solo de la NOM-019 (lo captura Axia NOMs).

**Encargos de Axia Plataforma (05/12/2026, corte de «Usuarios y perfiles») y de Axia NOMs (02/12/2026), atendidos por Cerebro el 05/12/2026**
- Paquete (texto completo, cambios 7 a 12): entrega del ejemplar por puesta a disposición en el portal (17.1, 22.4, 23 y párrafo de firma del kit); PORTAL_DESCARGA eliminada; aviso de privacidad, apartados 4 (fotografías en medios internos) y 8 (acceso); nadie genera su propia contratación. La conversación del paquete lo pasa al maestro y no lo revierte.
- Módulo 5: nadie modifica sus propias condiciones (nota de Cerebro). RIT v1.9, cambio 8: art. 11 sobre el diagnóstico. Permisos: RT_RESULTADO al cerrar C2 (nota de Cerebro).
- Diccionario v1.7: variables de la plataforma (sección 11), DATOS_SENSIBLES_ACCESO, EMPRESA_MEMBRETE, CENTRO_FECHA_INICIO_OPERACIONES, CENTRO_NUM_TURNOS, PERSONA_CLASIFICACION_HISTORIAL, RT_RESULTADO. Registro, sección 2: quién captura la configuración y el organigrama.
- **Encargo a las conversaciones del módulo 4, del kit de PTU, de vacaciones y aguinaldo y de los módulos 6 y 8:** el contador es un contacto externo sin usuario que aprueba u observa por botones en el correo (CONTADOR_NOMBRE, CONTADOR_CORREO); armonizar CALCULO_VALIDADO, PTU_CALCULO_VALIDADO, AGUINALDO_VALIDADO y la bandeja de observadas en la siguiente versión.
- **Entrevista inicial (encargo 7 de Axia Plataforma):** por decisión del usuario del 05/12/2026 la prepara Axia Plataforma, también para Axia RH (encargo en `axia-rh/encargos-para-axia-plataforma.md`). Axia RH revisa las preguntas de los datos con efecto jurídico.
- **Diccionario único (05/12/2026, decisión del usuario):** pasa al Cerebro de Axia Plataforma, que lo mantiene para todas las líneas desde la v1.8. Axia RH le pide variables por encargo; Plataforma avisa a Axia RH antes de cambiar una variable que usan sus documentos. Cerebro de Axia RH solo actualiza la copia del proyecto «AXIARH - Diccionario único de variables» desde GitHub cuando revisa el registro.
- **Encargos de Axia CYA (02 y 06/12/2026), atendidos el 06/12/2026.** Notas de Cerebro en el módulo 4 (evaluación de registro único, `CAPACITACION_RESUMEN`, `F2_SENTIDO` con tres valores, orden del F-2, leyenda sin Axia CYA, evento y estadística de bajas), el paquete (cambios 14 y 15: cláusula 3.2, Anexo 3 y programa de capacitación inicial en el alta; aviso de privacidad con la DNC), el RIT (cambio 10: tabla 9.1 de conducta y artículo, incidencias de cursos, lecturas y estadística sin nombres), permisos (consulta de ausencias con tipo genérico) y módulo 5 (evento de cambio de puesto). Van en la **siguiente corrida** de Axia RH, no en la corrida 3. Las variables nuevas se pidieron a Axia Plataforma.
- **Resuelto por el usuario (06/12/2026):** (a) el aviso de privacidad no menciona el SIRCE (comunicación de datos genérica); (b) `PUESTO_DIRECCION_TECNICO` pasa a cuatro valores y la capacitación inicial de 6 meses solo procede con dirección o administración o con labores profesionales especializadas (paquete, cambio 16; módulo 5); (c) la regla de orden del F-2 con la terminación no bloquea (Axia CYA corrige su §4.4).
- **Entrevista inicial: revisión de Axia RH entregada (06/12/2026)** en `axia-rh/revision-entrevista-inicial.md`; Axia Plataforma la aplica (encargo del 06/12).
- **Encargos de Axia NOMs (NOM-017 y accidentes para la DNC) y de Axia CYA (expediente para inspección), atendidos el 07/12/2026:** paquete, cambio 17; RIT, cambio 11; notas de Cerebro en módulos 4 y 5 y permisos. Van en la siguiente corrida.
- **Resuelto por el usuario (07/12/2026):** descuento por equipo de protección solo por pérdida o daño por dolo o negligencia, en equipo reutilizable y con autorización firmada por separado en el registro de entrega. Encargo a Axia NOMs en `axia-rh/encargos-para-axia-noms.md` (texto de la autorización y `RE_AUTORIZA_DESCUENTO`).
- **Corrida 4 de Axia RH: lista para cargar (07/12/2026)** con `axia-rh/especificaciones/corrida-4-modulos-axia-rh.md`, junto con la corrida 4 de la plataforma. Incluye el salario mínimo 2027 (tabla oficial de la CONASAMI).
- **Resuelto por el usuario (07/12/2026):** se validan los salarios mínimos profesionales con `PUESTO_OFICIO_CONASAMI` en el organigrama, que capturan Consultoría, Administración AEXIS, RH y el Administrador de la Empresa (corrección del usuario del mismo día; paquete, cambio 18; módulo 5; corrida 4).
- **Encargos de Axia Plataforma (07/12/2026), atendidos el mismo día:** tabla de conservación de Axia RH (`axia-rh/especificaciones/parametros/conservacion-axia-rh.md`, 23 filas; `PAGO_CONSERVACION_ANIOS` desde el cierre fiscal); aviso de privacidad con medios de aviso, fotografías y reportes por QR (paquete, cambio 19); corrida 4 con diccionario v1.17. Encargo a Axia Plataforma para cargar las filas. (07/12/2026, decisión del usuario) Expediente con acceso restringido al cerrarse la baja (RH, Consultoría, Administrador y AEXIS), con encargo a Axia Plataforma.
- **Revisión de la corrida 4 (09/12/2026):** claves de Axia RH respondidas (A2.1 a A2.6, N2.3 y P1) y encargos de Axia NOMs del 07 y 08/12/2026 atendidos (NOM-037 y NOM-035). **Corrida 5 de Axia RH lista** con `axia-rh/especificaciones/corrida-5-modulos-axia-rh.md`, junto con la corrida 5 de la plataforma. Variables pedidas a Axia Plataforma. (07/12/2026, decisión del usuario) Aviso de privacidad para reportes por QR (`axia-rh/especificaciones/aviso-privacidad-reportes-qr.md`), con encargo a Axia Plataforma.
- **Encargos de Axia REPSE (16 al 21/12/2026):** atendidos los nueve el 21/12/2026: paquete (cambios 23 a 25), módulo 5 v1.5, nota en el módulo 4, plan anual y registro, sección 2. Van en la siguiente corrida.
- **Encargos de Axia Compliance (13 al 17/12/2026), Axia NOMs (13 y 19/12/2026) y Axia CYA (19/12/2026):** atendidos los 28 el 21/12/2026: RIT (cambios 17 a 20), paquete (cambios 26 a 31), módulo 5 v1.6 y notas en los módulos 4, 9 y permisos; registro, sección 2. Variables pedidas a Axia Plataforma. Van en la siguiente corrida. El RIT es un modelo sin depositar: los cambios entran en la primera versión que se deposite.
- **Encargo de Axia REPSE (21/12/2026, C-7 y C-10):** atendido el mismo día: aviso de privacidad, apartado 6 (paquete, cambio 38), y datos del aviso para clientes. Casilla de consentimiento para las relaciones contractuales, por decisión del usuario (cambio 39), y texto reducido (cambio 40).
- **Encargo de Axia REPSE (22/12/2026, C-16):** atendido el mismo día: `CLIENTE_REGISTRO_PATRONAL` y el administrador único en `PATRON_ACTA_DATOS`, para el archivo del SISUB. Variables pedidas a Axia Plataforma; ningún documento de Axia RH cambia.
- **Encargos RH-19 a RH-26 de Axia Compliance (22/12/2026):** atendidos el mismo día (registro, sección 2). Los ajustes de texto del RIT, del aviso de privacidad y del contrato, y el acta nueva, los aprobó el usuario ese día y están aplicados. Van en la siguiente corrida.
- **Encargos RH-27 a RH-32 de Axia Compliance (22/12/2026):** reglas internas atendidas el mismo día (registro, sección 2): investigación antes del FD-1, orígenes del expediente, entrada recorrida, orden de tiempo extra y viaje autorizado. Los cinco ajustes de texto los aprobó el usuario ese día y están aplicados (RIT, art. 81.1 y conducta 43; FD-5; aviso de privacidad). Van en la siguiente corrida.
- **Encargos RH-42 a RH-54, RH-56 y RH-57 de Axia Compliance (25 al 27/12/2026; el RH-55 no existe):** atendidos el 27/12/2026 con reglas internas (registro, sección 2): cuadro único de políticas y negativas, conductas, días que se pagan completos, emergencias familiares, días en casa y paquete de bienvenida. Ningún texto aprobado cambió. Van en la siguiente corrida. Tres ajustes de texto (FD-1, FD-3 y art. 18), aprobados por el usuario el mismo día (v3.2, cambio 35). RH-58, acuse por apartado en COMP-PF y COMP-PA: atendido el mismo día (v3.3, cambio 36).
- **Encargo de Axia Plataforma (27/12/2026):** desde cuándo cuenta `PAGO_CONSERVACION_ANIOS`; atendido el mismo día (conservación v1.2; módulos 6 y 8, sección 8). Va en la siguiente corrida.
- **Encargo RH-41 de Axia Compliance (23/12/2026):** atendido el 25/12/2026 con reglas internas (RIT v2.9, cambio 32): firma y negativa del código de ética y de la política anticorrupción, conductas 40, 41 y 59, y plazo de la declaración inicial de intereses. Ningún texto aprobado cambió. Va en la siguiente corrida.
- **Encargos RH-38 a RH-40 de Axia Compliance (23/12/2026):** atendidos: reglas internas (RIT v2.7, cambio 30) y cuatro ajustes de texto en FD-1, FD-2 y FD-3, aprobados por el usuario (v2.8, cambio 31). Van en la siguiente corrida. Los arts. 79 y 80, faltas leves con reincidencia, los aprobó el usuario el 25/12/2026 (RIT v3.0, cambio 33).
- **Encargo RH-37 de Axia Compliance (23/12/2026):** regla de diagrama y documentos de referencia anotada en la base común (registro, secciones 2 y 3). Ningún documento vigente de Axia RH cambia. El RIT tampoco los lleva (decisión del usuario, 23/12/2026).
- **Encargos RH-33 a RH-36 de Axia Compliance (22 y 23/12/2026):** atendidos el 23/12/2026 (registro, sección 2): puertas abiertas, trabajo flexible, orden de los avisos de privacidad y revisión cruzada. Ningún texto aprobado cambió. Van en la siguiente corrida.
- **Encargo de Axia Plataforma (21/12/2026, entrevista inicial):** los cuatro puntos resueltos el 22/12/2026 (registro, sección 2): qué vencimientos bloquean, SALARIO_SINDICALIZADO_MAX en lugar de SINDICALIZADO, apertura de «Antes de calcular tu PTU» (kit de PTU v1.6) y precarga del puesto en el alta. La frase de CGA-1, Quinto, sobre el voto de la propia objeción la aprobó el usuario el mismo día (cuadro de antigüedades v1.2).
- **Encargos de Axia NOMs y de Axia Compliance (21/12/2026):** atendidos los dos el mismo día: avisos simplificados (paquete, cambio 37, y aviso de reportes por QR v1.1, con aprobación final del usuario, 21/12/2026) y prueba diaria de alcohol sin función en la plataforma (RIT v2.1, cambio 23).
- **Encargos de Axia Compliance (13/12/2026):** atendidos los ocho (canal de denuncias, persona de enlace, expediente con origen en el canal, plazo desde la recepción, medidas provisionales y FD-6, ruta del protocolo, acuerdo del protocolo en la Comisión del RIT y C4). RIT, cambio 13. Variables pedidas a Axia Plataforma; encargos nuevos a Axia Compliance (`axia-rh/encargos-para-axia-compliance.md`). Entran en la siguiente corrida.
- **Revisión de la corrida 5 (13/12/2026):** puntos de Axia RH respondidos en `axia-rh/revision-corrida-5.md` (orden de las causas sin descuento del FD-3; votación por comisión en D-01 y D-02, encargo a Axia CYA). Entran en la siguiente corrida.
- **Plan anual de cumplimiento (encargo de Axia Plataforma del 07/12/2026):** el usuario lo trabaja directamente con Axia Plataforma; Cerebro no lo atiende mientras el usuario no se lo pida.
- **Para valorar (informativo de Axia CYA, inspección de capacitación):** constancia de entrega del recibo de nómina (la bitácora del envío al correo de la cláusula 8.3 o el acuse en el portal), que todo bono o incentivo se pague y timbre en la nómina (cláusula 8.5 y cotejo del módulo 6) y coherencia entre lo que la persona dice ganar y lo que se reporta al IMSS.
- **Resuelto por el usuario (05/12):** (a) el sindicato por centro es solo de la NOM-019; (b) con negativa a firmar, el documento se pone a disposición en el portal y al correo solo va un aviso; los documentos de la baja conservan su forma de entrega (notas de Cerebro en el RIT, permisos, módulo 5, vacaciones y módulo 9).
- **Corrida 3 de Axia RH: lista para cargar** con `axia-rh/especificaciones/corrida-3-ajustes-plataforma-y-noms.md` (paquete, RIT, módulos 5, 9, 10 y 11 y diccionario v1.8). Requiere el portal y las reglas sobre lo propio de «Usuarios y perfiles» de Axia Plataforma.
- **Resuelto por el usuario (05/12):** los recibos de nómina y los CFDI sí se envían al correo personal (8.3 sin cambio); la cláusula 18.3, inciso f), ya no envía copias al correo (cambio 13 del paquete, en la corrida 3).

**Proyecto Axia Plataforma (02/12/2026, decisión del usuario)**
- Usuarios y perfiles, firma electrónica, acceso por producto, datos sensibles, reglas generales de pantallas y documentos, notificaciones y bitácora salen de Axia RH al proyecto «AXIA PLATAFORMA» (`axia-plataforma/`). La base común sigue en Axia RH.
- Lo que Axia RH pide a la plataforma: `axia-rh/encargos-para-axia-plataforma.md`. Lo que la plataforma pide a Axia RH (registrar sus variables en el diccionario, cambios en la cláusula 22 o en el aviso de privacidad): `axia-plataforma/encargos-para-axia-rh.md`.
- Pendiente del usuario: crear el proyecto en claude.ai con `axia-plataforma/arranque.md`.

**Encargos recibidos de Axia NOMs (30/11/2026; `axia-noms/encargos-para-axia-rh.md`), aplicados por Cerebro**
- **Módulo 5:** PERSONA_CENTRO_HISTORIAL al quedar Vigente cada cambio de centro, reasignación REPSE o reasignación temporal (nota de Cerebro en GitHub, secciones 5 y 9). Incorporarlo en la siguiente versión.
- **Módulo 4:** la baja cierra PERSONA_CENTRO_HISTORIAL con BAJA_FECHA; no requiere cambio de texto (registro, sección 2).
- **Firma electrónica:** designaciones NOM030-D1, D2 y D3 y regla del firmante externo (nota de Cerebro en GitHub, sección 11). Incorporarlas en la siguiente versión junto con el encargo 8.
- **RIT:** art. 61 sin plazo propio; remite a la norma sanitaria y RH solo conserva el dictamen de aptitud y el resultado confirmado de las pruebas (nota de Cerebro en GitHub). Incorporarlo en el maestro en la siguiente versión; cierra el punto 61 de 11.2.
- **Paquete de contratación:** aviso de privacidad, apartado 7, con el mismo criterio del art. 61 (nota de Cerebro en el texto completo, proyecto y GitHub). No revertirlo.
- **Base común y diccionario v1.2:** empresas sin Axia RH, acceso por producto contratado, CLIENTE_AVISO_PROPIO, CENTRO_PLANTILLA_NUM y criterio de conteo de PLANTILLA_NUM.

**Axia Compliance (fuera de Axia RH; se anota para no perderlo)**
- (20/11, del módulo 9) Política de registro de jornada: limitar las entradas anticipadas y regular el uso del checador, porque la jornada cuenta desde la marca de entrada (art. 9 del RIT).

**Firma electrónica** — (02/12/2026) Pasa al proyecto Axia Plataforma (`axia-plataforma/`). El encargo 8 pendiente (varios firmantes por documento para la Comisión de PTU) y la incorporación de las notas de Cerebro se trasladaron a `axia-rh/encargos-para-axia-plataforma.md`. Lo siguiente queda como historial.
- Cumplidos 1 a 7 (especificación v1.5, 21/11/2026). El sello visible (decisión 19 del corte) quedó **aprobado por el usuario el 21/11/2026**: anotarlo en el corte.
- (21/11, decisión P8 del diccionario; aplicada por Cerebro en la v1.5 del proyecto y de GitHub) PORTAL_DESCARGA pasa de la tabla del alta (3.2) a la configuración de la empresa (3.1). Solo incorporarlo en la siguiente versión.
8. (21/11, del kit de PTU; registro 4.7) **Varios firmantes por documento** para los documentos de la Comisión de PTU con FIRMA_COMISION = Electrónica: todos con usuario en la Plataforma, cada uno con su tipo de firma y su sello en la tabla de firmas; el documento queda «Firmado» cuando firman todos; si uno rechaza o falla la Plataforma, se regenera como Autógrafa con la misma fecha y contenido y la bitácora conserva la versión anterior. Quitar de la sección 11 «sus firmantes son varios y su modalidad está por confirmar» y del pendiente 12 la ampliación condicional. Proponer el orden de firma (simultáneo o secuencial) y qué firma por la Empresa en esos documentos (los propios integrantes de la representación de la Empresa, no FIRMA_EMPRESA_DOC).
1. (12/11) Cumplido en la v1.2: firmante de RH designado.
2. (13/11) **Cumplido en la v1.4 (18/11/2026).** Agregar a la lista de firma autógrafa obligatoria el RIT y el acta de la CMRIT (depósito), FD-1 a FD-5 y FR-2; confirmar que la FR-1 sigue FIRMA_MODALIDAD en sus tres momentos.
3. (17/11, del módulo 5) **Cumplido en la v1.4 (18/11/2026).** Tabla de la sección 11: MOD-5 «RH designado»; ACT-1 sin firma (registro digital); MOD-1 representante y MOD-2 y MOD-4 RH designado (ya previstos como convenios, comunicados y oficio de reasignación). FON-1: firma autógrafa de recibido.
4. (18/11, decisión del usuario) **Cumplido en la v1.4 (18/11/2026).** La verificación con INE y video es solo para la contratación: quitarla del cambio de correo o teléfono (secciones 5.7 y 5.9, encabezado de cambios de la v1.3 y guion de cambio de medio); ese cambio se verifica de forma presencial. Generar la v1.4.
5. (18/11) **Cumplido en la v1.4 (18/11/2026).** Aviso de privacidad: el encargo de agregar la finalidad y la casilla de consentimiento de la verificación con INE y video pasa al paquete de contratación (ver su encargo 6).
6. **Cumplido (v1.5, 6.1; aprobado por el usuario el 21/11).** (18/11, del paquete) Definir el sello visible de firma (FIRMA_SELLO_TRAB y FIRMA_SELLO_EMPRESA) y el texto «Pendiente de firma electrónica»; el párrafo de firma del final del contrato depende de FIRMA_MODALIDAD (sustituye lo dicho en el apartado 9 sobre ese párrafo). Si la especificación agrega datos a la bitácora, avisar para ampliar el inciso l) del aviso de privacidad.
7. **Cumplido (v1.5).** (18/11, decisión del usuario) Acta de devolución y entrega de herramientas: agregarla a la sección 11 como documento posterior que admite firma electrónica o autógrafa, según se haga la entrega; proponer quién firma por la Empresa (por omisión, RH designado). Testigos solo con negativa.

## Encargos por conversación (historial del 26/10/2026)

Pegar en cada conversación después de que el usuario resuelva las decisiones anteriores.

**Contrato**
- Incorporar las variantes de temporalidad B, C y D con la causa obligatoria, y las reglas de prueba en tiempo determinado.
- Unificar el Anexo 3 con el kit (bloque de ubicación según la decisión 7).
- Integrar notificaciones, lugar de trabajo, prestaciones y perfil de puesto.
- Comparar la cláusula 19 con el documento de beneficiarios.
- Aplicar las decisiones 1, 5 y 6.

**Kit de contratación**
- Ajustar la carta responsiva: disparador con híbrido (ya en el registro) y remisión al art. 46 del RIT (decisión 12).
- Aviso de privacidad: cubrir datos de salud, pruebas de alcohol y drogas, exámenes médicos, firmas de conformidad de la CMRIT y uso de datos de nómina por la comisión de PTU; resolver biométricos (decisión 7).
- Ajustar lineamientos de perfiles (decisión 15) y beneficiarios (decisión 14).
- Redactar la asignación de correo institucional y la adenda de confidencialidad.

**RIT y CMRIT**
- Normalizar términos y marcas (decisiones 1 y 2); convertir los artículos 22, 34 y el transitorio segundo a [SI] … [FIN SI].
- Aplicar las decisiones 3, 5, 6, 11 y 16.
- Redactar los formatos disciplinarios, la constancia de recibo y la constancia de difusión.
- Regular días en casa, registro de jornada en días en casa y traslado entre clientes REPSE.

**Comisión de capacitación**
- Normalizar términos y marcas (decisiones 1 y 2).
- Aplicar las decisiones 3, 8 y 17; corregir la referencia a la «Cláusula Cuarta» (ahora Tercera, 3.3 a 3.6) y retirar la dependencia del aviso de privacidad sobre SIRCE.
- Sin cláusula de opinión en el contrato: el vínculo vive en la Base 14, el F-2 y el candado del sistema.

**PTU**
- Normalizar términos y marcas (decisiones 1 y 2); renombrar TIPO_PATRON a EMPRESA_TIPO_PERSONA.
- Aplicar las decisiones 3, 9 y 10.
- Redactar el recibo individual, el control de PTU no cobrada y el layout de importación de nómina; ligar D-11 con la evidencia del módulo 6 y con el finiquito.

**Conversaciones por abrir:** terminación y finiquito (módulo 4), modificación de condiciones (módulo 5), y reglas del sistema para validación de pagos, Fonacot y análisis de jornada (módulos 6, 8 y 9).

---

## Pendientes transversales

- **Resuelto (12/11/2026) — Firma electrónica:** ver registro 4.11 y la especificación v1.2. Texto anterior: definir el tipo de firma y cómo se conserva la prueba de integridad y fecha (por ejemplo, constancia de conservación conforme a la NOM-151). Hoy se cotiza aparte. (12/11/2026) Ya existe «Corte - Firma electrónica» y el módulo 10 ya lo usa (registros SP-1 y SUS-3 y acuse de LIC-2): bitácora, hoja de evidencias, SHA-256, copia al correo personal, NOM-151 opcional y firma autógrafa si falla la Plataforma.
- **A — Tabla de conservación de documentos:** (30/11/2026) iniciada en el registro, 5.6, con el expediente clínico y el dictamen de aptitud. Antes: unificar plazos; el RIT ya fija variables para expedientes disciplinarios y clínicos y la comisión de capacitación tiene la suya.
- **B — Parámetros legales globales** (UMA, ISR, subsidio, salarios mínimos, cuotas, exenciones, duraciones legales): una sola tabla versionada con monitor y aprobación (módulo 4, 5.3), compartida por PTU, vacaciones y aguinaldo, permisos y jornada.
- **B — Registro electrónico de jornada:** el contrato obliga a usar el sistema que designe la Empresa, pero la app del colaborador es fase 2.
- **B — Diccionario de variables único: v1.1 (21/11/2026)** («AXIARH - Diccionario único de variables»; en GitHub, `base-comun/diccionario-variables.md`), con las decisiones P1 a P10 aplicadas. Historial: hay variables duplicadas con distinto nombre (SINDICATO en capacitación y PTU, CENTROS y TURNOS, N_REP y NUM_REP_TRAB, TIPO_PATRON y EMPRESA_TIPO_PERSONA), resueltas con la tabla de equivalencias.

## Decisiones de alcance

Tomadas el 26/10/2026: entran la comisión mixta de capacitación, todo tipo de contratos, Fonacot, SIRCE y análisis de jornada; la PTU se calcula por importación o captura; el finiquito se precalcula bruto.

Tomadas también el 26/10/2026:
- La capacitación inicial es solo una cláusula del contrato.
- ~~De capacitación, Axia RH cubre el SIRCE, la comisión mixta y el DC-1; lo demás queda en Axia Capacitación.~~ Sustituida el 15/11/2026: todo pasa a Axia CYA (confirmado el 02/12/2026 para el SIRCE y el DC-1).
- Fonacot: solo alertas y evidencia.
- Análisis de jornada: datos del reloj checador del cliente.

~~Pendiente de confirmar: si las constancias DC-3 de la capacitación inicial entran a Axia RH.~~ Resuelto (02/12/2026, Axia CYA): no entran; el candado de la terminación usa la evaluación final y el expediente de la capacitación impartida.

## Orden sugerido de trabajo (04/12/2026)

Las segundas corridas de los módulos 1 a 5 y 6 a 11 quedaron verificadas por el usuario el 04/12/2026 y pasan al beta tester; no se esperan más comentarios de esos módulos por ahora.

1. **Antes del 1 de enero de 2027 (con fecha):**
   - Parámetros 2027 en la tabla de parámetros, con aprobación: salarios mínimos (cotejados con el DOF del 21/12/2026), tarifa del ISR y subsidio (Anexo 8 de la RMF 2027, fin de diciembre) y UMA (enero). Módulo 4, 5.3; pendiente del registro, sección 7.
   - Jornada máxima de 46 horas: `JORNADA_MAXIMA` ya la tiene; a los clientes con turnos de más de 46 horas el sistema les genera el lote de MOD-2 «Ajuste legal de jornada» con `DIAS_AVISO_AJUSTE_HORARIO` días de anticipación (RIT 2.6).
   - Disposiciones de la STPS del registro electrónico de jornada (vigencia 1/01/2027; no publicadas al 1/12/2026): al publicarse, revisar la sección 16 del módulo 9 y los arts. 13 y 22 del RIT.
2. **Cerebro:** tabla de conservación de documentos (registro 5.6) y tabla única de parámetros legales.
3. **Conversaciones de documento** (cuando el usuario las abra): pasar al maestro las notas de Cerebro (RIT encargo 19 y notas del 01/12; módulo 5, textos de MOD-1 y MOD-2; kit de PTU, ajustes de coherencia; permisos, INC-1 (**cumplido el 19/12/2026**: notas de Cerebro del 21/11, 01/12, 05/12 y 07/12 pasadas al maestro y revisadas por el usuario; el visor no se republica; ver «Corte - Módulo de permisos y licencias», sección 2 bis); vacaciones, notas del 03/12).
4. **Redacción pendiente:** módulo 4 (notificación de terminación de temporada, **incorporada el 21/12/2026 en la v1.7**; apartado 3.2 del contrato por temporada, congruente con la terminación: aplicado el 21/12/2026, paquete, cambio 36; la terminación por incapacidad y la hoja interna quedan fuera por decisión del usuario, 21/12/2026); módulo 1 (módulo H y LIC-3 en la carta responsiva y Anexo A del convenio, **aprobados y aplicados el 21/12/2026**; apartado 3.2 por temporada, **aprobado y aplicado el 21/12/2026**; variables sin estructura); MOD-6 (prioridad C).
5. **Decisiones abiertas del usuario:** contradicción 15 (lineamientos de perfiles).
6. **Otras líneas con dependencia directa de Axia RH:** Axia Compliance (documento del Comité de Integridad y Disciplina al que remite el art. 79 del RIT y políticas a las que remite el RIT; transitorio quinto: 60 días desde la vigencia del RIT) y Axia Plataforma (varios firmantes, proveedores de correo y SMS, pantallas sin nombres técnicos, perfiles para el expediente completo).
7. Cierre de cada módulo por el usuario, después de correrlo en el software (hoy solo el módulo 4 está cerrado). La revisión final ya está: todos los módulos y el paquete tienen aprobación final desde el 21/12/2026.

## Orden sugerido de trabajo (20/11/2026; historial)

1. Correr en el software: módulos 5 (v1.1), 6 y 8 (v1.1), 9 (v1.1), vacaciones (v1.4), permisos (v1.9), firma electrónica (v1.5), kit de PTU (v1.2), módulo 4 (v1.5) y la versión del 21/11 del paquete (205 variables). Todas están copiadas en GitHub (`axia-rh/especificaciones/`), incluido desde el 21/11 el archivo de variables del paquete (`paquete-de-contratacion-variables.md`).
2. RIT: tercer corrido (especificación v1.7).
3. Encargos menores pendientes (no detienen el corrido): firma electrónica (8, trasladado a Axia Plataforma el 02/12/2026). El marcador de propiedad intelectual del contrato (P5) lo aplicó Cerebro el 22/11. El 5 del kit de PTU quedó aplicado por Cerebro en GitHub y en el proyecto. Cumplidos el 21/11: módulo 9 (3, 4 y 5), vacaciones (4 y 5), módulo 6 (1), paquete (8), firma electrónica (6 y 7), permisos (7 y 8), kit de PTU (4) y módulo 4 (15).
4. Cerebro: ~~diccionario único de variables~~ (v1.1, 21/11/2026, con P1 a P10 aplicadas), tabla única de parámetros legales y tabla de conservación de documentos.
5. Revisión final y cierre de cada módulo por el usuario (hoy solo el módulo 4 está cerrado).

Historial: el orden del 18/11 se cumplió en sus pasos 3 y 4 (paquete con encargos 6 y 7; módulo 9 con especificación). Historial: el orden del 26/10 se cumplió en sus pasos 1 a 5 y 7.
