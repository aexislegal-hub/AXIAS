# AXIA CYA — Mapa (Capacitación y adiestramiento)

Creado el 27/11/2026 por el Cerebro de Axia RH como arranque de la línea. **Desde esta fecha lo escribe solo el Cerebro de Axia CYA.** En el conocimiento del proyecto se llama «AXIA CYA - Mapa». Las decisiones viven en `registro-de-decisiones.md`; aquí solo alcance, avance, dependencias, contradicciones, encargos y orden de trabajo.

Prioridad: **A** = sin esto el módulo no funciona o queda expuesto en una inspección · **B** = necesario para el PMV de la línea · **C** = puede esperar.

---

## 1. Alcance de la línea

**Entra:** Comisión Mixta de Capacitación, Adiestramiento y Productividad (integración, Bases, sesiones, opinión sobre los periodos, informe anual); diagnóstico de necesidades de capacitación (DNC); planes y programas; gestión de cursos, instructores y evidencias; constancias DC-3; DC-1 y reporte al SIRCE (confirmado el 02/12/2026); expediente de la capacitación impartida en la capacitación inicial; módulo opcional de productividad.

**Se queda en Axia RH:** cláusula de prueba o capacitación inicial del contrato; art. 41 del RIT; comunicado de respaldo del módulo 4; exigencia de evidencia para terminar la capacitación inicial; D-01 y D-02 (elección común), que viven en el kit de PTU.

**No entra por ahora:** impartir los cursos en la plataforma (etapa futura); los estudios técnicos y la matriz de NOM (Axia NOMs); las políticas (Axia Compliance).

---

## 2. Catálogo y avance

| # | Módulo | Documentos y funciones | Estado | Prioridad |
|---|---|---|---|---|
| 1 | Comisión mixta | Oficio al sindicato o designación; acta de integración e instalación con Bases; F-1 a F-5 | **Cerrado** (aprobado el 06/12/2026). Especificación v1.0 con Nota de Cerebro (decisiones 8 a 10 aplicadas); falta que Axia RH y Axia Plataforma atiendan sus encargos | A |
| 2 | Constancias y reporte | DC-3 con su autentificación; lista de constancias y exportación al SIRCE; DC-1 | DC-3: flujo definido. SIRCE: falta. DC-1: en esta línea (02/12/2026). Se trabaja después de gestión de cursos (orden del 06/12/2026) | A |
| 3 | DNC | DNC-0 a DNC-5: análisis organizacional, mapa del puesto, cuestionario a cada persona, evaluación de la jefatura, revisión de la comisión, necesidades por evento; aprobación (DNC-1) | **Cerrado** (aprobado el 06/12/2026). Especificación v1.0 con Nota de Cerebro en `especificaciones/` (reglas ⚑ aprobadas); falta que las otras líneas atiendan sus encargos | A (la NOM-035 la exige en todo centro) |
| 4 | Planes y programas | PPC-1 con calendario (Anexo A) y capacitación inicial (Anexo B), DC-2, PPC-3 por puesto, PPC-4 | **Cerrado** (aprobado el 06/12/2026). Especificación v1.1 con Nota de Cerebro en `especificaciones/`; faltan las decisiones 17 y 18 de la sección 4 y que las otras líneas atiendan sus encargos | A |
| 5 | Gestión de cursos | Catálogo de cursos, instructores o agentes capacitadores, convocatoria, asistencia, evaluación, evidencias; expediente de la capacitación impartida en la capacitación inicial (movido aquí el 06/12/2026) | Por diseñar | A (por el expediente que usa Axia RH) |
| 6 | Productividad | Base 3.11 y Base 17 de la comisión | Provisional | C |
| 7 | Cursos en la plataforma | — | Etapa futura | C |

**Dónde están los documentos de la comisión** (06/12/2026): en el conocimiento del proyecto, «Modelo - Comisión mixta de capacitación», «Corte - Comisión mixta de capacitación» y «Especificación - Comisión mixta de capacitación». En el repositorio, la especificación en `especificaciones/` y la copia del corte en `cortes/`.

---

## 3. Dependencias

| Con | Qué | Dirección |
|---|---|---|
| Axia RH, módulo 4 | F2_EMITIDA, F2_FECHA, F2_SENTIDO (Favorable · Desfavorable · Sin acuerdo), F2_SOLICITUD_FECHA; PERIODO_FIN y la fecha de firma de la terminación (que este módulo lee) | Axia CYA entrega los F2_; Axia RH entrega PERIODO_FIN |
| Axia RH, módulo 4 | Evidencia de la capacitación impartida (CAPACITACION_EVIDENCIA) para el comunicado de respaldo de la capacitación inicial: el expediente de la capacitación impartida o la carga manual. Relación con la evaluación final (EVAL_FECHA, EVAL_RESUMEN) por definir (encargo del 02/12/2026) | Axia CYA entrega; Axia RH lee |
| Axia RH, configuración de la empresa | MOD_PRUEBA, SINDICATO, SINDICATO_NOMBRE, DESIGNACION_OBRERA, NUM_REPRESENTANTES_POR_PARTE, REPRESENTANTES_SUPLENTES; PLANTILLA_NUM (calculada) | Axia RH entrega; Axia CYA lee |
| Axia RH, organigrama y alta | Puestos, CLASIFICACION (confianza no puede ser representante obrero), perfiles de puesto (requisitos y capacitación del puesto, PERFIL_CAPACITACION), centros, TRAB_ESCOLARIDAD | Axia RH entrega; Axia CYA lee |
| Axia RH, kit de PTU | D-01 y D-02 para la elección común | Axia RH mantiene |
| Axia RH, RIT | Art. 41 remite a la opinión de la Comisión | Axia RH mantiene |
| Axia NOMs | Matriz de capacitación por puesto o centro (incluido teletrabajo); incidentes y accidentes y resultados de la NOM-035 por área, sin nombres; aviso al cliente sin Axia CYA. La DNC de la NOM-035 la hace Axia CYA | Por encargo (`encargos-para-axia-noms.md`) |
| Axia Compliance | Catálogo de capacitaciones por política para la DNC (destinatarios, periodicidad, si deriva de una obligación legal); posible fuente de misión, visión y valores | Por encargo (`encargos-para-axia-compliance.md`) |
| Axia Plataforma | Diccionario único (desde el 05/12/2026); firma electrónica (desde el 02/12/2026): tipos de documento de la comisión y firma digitalizada del F-3; función «Integrante de comisión mixta» y acceso a los F-2; acceso por producto contratado; folios | Por encargo (`encargos-para-axia-plataforma.md`) |

---

## 4. Contradicciones y decisiones que necesita el usuario

(02/12/2026) El usuario aprobó las propuestas 1 a 5; quedan en el registro (secciones 2, 3 y 4). (06/12/2026) La 7 quedó resuelta en el modelo de la comisión. La 6 sigue abierta en «Constancias y SIRCE». Las 8 a 10 son nuevas, de la especificación de la comisión. (06/12/2026) El usuario aprobó la 8, la 9 y la 10. La 11 es una observación del Cerebro, sin decisión pendiente. Las 17 y 18, de la especificación de planes y programas, las resolvió el usuario el 06/12/2026. Las 12 y 13, de la especificación de la DNC, las aprobó el usuario el 06/12/2026. Las 14 a 16 salen del acta de inspección real que aportó el usuario el 06/12/2026 («Referencia - Inspección en capacitación» (documento del proyecto; en el repositorio, `referencias/Inspección en capacitación - lo que revisa la STPS.md`)). El usuario aprobó la 14, la 15 y la 16 (esta, con la propuesta revisada).

| # | Asunto | Propuesta del Cerebro de Axia RH |
|---|---|---|
| 1 | ✔ Resuelta (02/12/2026; prefijo cambiado a CMPCA_ el 06/12/2026, registro sección 2). **PERIODICIDAD.** Los pendientes de la comisión usan PERIODICIDAD (sesiones de la comisión); en Axia RH, PERIODICIDAD es la periodicidad de pago, atributo del puesto (decisión P9 del 21/11/2026) | Renombrar en esta línea (por ejemplo, CMCAP_SESIONES_PERIODICIDAD). Revisar igual PERIODO_CARGO, ANOS_CONSERVACION, DIAS_OBJECION y DIAS_RESOLUCION contra el diccionario único antes de darlas de alta. (27/11/2026, Cerebro de Axia CYA) Propuesta concreta: prefijo CMCAP_, paralelo al CMRIT_ de la comisión del RIT (diccionario 1.8): CMCAP_SESIONES_PERIODICIDAD, CMCAP_DURACION_CARGO_ANIOS, CMCAP_ANIOS_CONSERVACION, CMCAP_DIAS_OBJECION, CMCAP_DIAS_RESOLUCION. No usar el prefijo COMISION_: en el diccionario es de las comisiones por ventas (módulo C; COMISION_OBJECION_DIAS ya existe) |
| 2 | ✔ Resuelta (02/12/2026). **SIRCE y DC-1.** Pasaron a esta línea «por omisión» el 15/11/2026, sin confirmación expresa | Confirmar que quedan en Axia CYA |
| 3 | ✔ Resuelta (02/12/2026). **DC-3 de la capacitación inicial.** Axia RH la exige como evidencia, pero no la genera | Que esta línea la genere cuando la capacitación inicial la imparta la Empresa, y que admita cargar constancias externas. (27/11/2026, Cerebro de Axia CYA) Matiz: la DC-3 acredita competencias o habilidades adquiridas (por verificar en el acuerdo vigente); en el caso que importa a Axia RH, la terminación porque la persona no las adquirió, no habría DC-3. La evidencia que debe entregar esta línea es el expediente de la capacitación impartida (programa, asistencia, evaluación con su resultado y DC-3 solo si aprobó) |
| 4 | ✔ Resuelta (02/12/2026). **Configuración propia de la línea** | Aprobar el mismo criterio que Axia NOMs: configuración por empresa y por centro, ligada a Axia RH, sin duplicar sus datos |
| 5 | ✔ Resuelta (02/12/2026). **Normalización de los documentos de la comisión** (términos, marcas y referencia a la «Cláusula Cuarta») | Aplicarla al traer el modelo, en la misma conversación de la comisión |
| 6 | (27/11/2026, Cerebro de Axia CYA) **Autentificación de la DC-3 con 50 personas o menos.** El registro (sección 3) dice que con plantilla de 50 o menos la autentifica la Empresa, pero la comisión también se integra con MOD_PRUEBA = Sí aunque la plantilla sea menor. No está dicho quién autentifica en ese caso | Que autentifique la comisión siempre que exista; la Empresa solo cuando no haya comisión. Resolver en «Constancias y SIRCE» después de verificar el acuerdo vigente. (06/12/2026) Dato de la comisión: el art. 153-T LFT no fija umbral; el de 50 sale del art. 24 del Acuerdo STPS. La Base 15 del modelo quedó con nota de sistema y la especificación pide programar la condición como parámetro |
| 7 | ✔ Resuelta (06/12/2026, Base 19 y alerta de integración; registro sección 3). **Plantilla que cruza el umbral de 50.** La comisión se activa con PLANTILLA_NUM > 50, que es calculada y cambia | Definir en la conversación de la comisión qué pasa al subir de 50 (alerta y plazo para integrarla) y al bajar (la comisión integrada no se disuelve sola) |
| 8 | ✔ Resuelta (06/12/2026, registro sección 3). **Firma del F-2 y de la terminación el mismo día.** La especificación (§4.4) bloquea la firma de la terminación si su fecha es igual o anterior a F2_FECHA. Pero el F-2 se genera junto con la terminación al vencer el periodo (decisión del 26/10/2026), así que lo normal es que ambos se firmen el mismo día, y la regla bloquearía el caso ordinario. Además, la regla se ejecuta en el módulo 4 de Axia RH, que desde el 10/11/2026 no bloquea por requisitos | Permitir la misma fecha y exigir solo que el F-2 firmado se cargue antes que la terminación firmada (orden por hora de carga). Si el F-2 tiene fecha posterior a la terminación, aviso no bloqueante y no se genera el comunicado de respaldo. Encargo a Axia RH del 06/12/2026, sujeto a esta decisión |
| 9 | ✔ Resuelta (06/12/2026, registro sección 3). **Reglas ⚑ con efecto jurídico** de la especificación: (a) omitir los apartados 3 y 4 del F-2 cuando la comisión no emitió opinión (§4.4); (b) los F-2 solo los ven RH, la coordinación y la secretaría vigentes (§7) | Aprobar ambas. (a) Evita imprimir un análisis y una opinión vacíos junto a la constancia de solicitud oportuna. (b) Los F-2 contienen evaluaciones y datos personales; limitar el acceso es coherente con la Base 18 y con el aviso de privacidad |
| 11 | (06/12/2026, Cerebro de Axia CYA; observación) **Fuente de la Base 3, numeral 1, de la comisión.** El registro dice que el objeto de la comisión se reduce a sus funciones legales, pero detectar necesidades no está en el art. 153-E LFT ni en el art. 7 del Acuerdo STPS (verificado por la conversación «DNC» y por el Cerebro). La Base 3, numeral 1, es participación acordada en las Bases, no función legal | No cambiar el modelo: la participación es útil, la comisión no decide y la DNC (D4) la regula. Solo se precisa en el registro que ese numeral es convencional. Si se revisa el modelo, valorar si conviene decirlo |
| 12 | ✔ Resuelta (06/12/2026, registro sección 6). **Reglas ⚑ de la DNC con efecto en datos personales.** (a) La persona no ve en el sistema la evaluación que hizo su jefatura (§11.1). (b) Las respuestas, evaluaciones y brechas de la DNC no se exponen a los módulos de disciplina, terminación ni evaluación del desempeño (§11.2). (c) La jefatura ve la DNC-1 en solo lectura y los integrantes de la comisión la ven al aprobarse (§11.1); la DNC-1 no lleva nombres | (a) Aprobar, con una precisión: ocultarla en la pantalla no elimina el derecho de acceso de la persona a sus datos personales (LFPDPPP), y la evaluación de la jefatura es un dato suyo. Si la pide por esa vía, se le entrega. Hoy ninguna línea tiene un procedimiento de derechos de acceso, rectificación, cancelación y oposición; se pidió a Axia Plataforma. (b) Aprobar: protege la finalidad declarada en el aviso de privacidad y evita que un cuestionario de capacitación termine usado como prueba en un despido. (c) Aprobar |
| 13 | ✔ Resuelta (06/12/2026, registro sección 6). **Reglas ⚑ operativas de la DNC:** estados y alertas; plazo en día inhábil que no se recorre; enviar cuestionarios con la DNC-0 sin terminar; folios solo para DNC-0, 1, 4 y 5; unir temas duplicados; congelar el mapa al enviar; sin sección A para puestos sin perfil; reenvío del cuestionario; reapertura por incapacidad o vacaciones; destino de la DNC-3 con jefatura vacante; regla 1 sin historial de cursos; discrepancias que bloquean la DNC-1; sugerencias automáticas de la DNC-0 (3 faltas o 2 incidentes); copia de las necesidades pendientes al ciclo siguiente; tablero a 90 días; valores mínimos de DNC_MAX_PREGUNTAS y DNC_EQUIPO_GRANDE; DNC-5 propuesto 5 días hábiles antes de cada sesión; conservación sin borrado automático; sugerencias de corrección al perfil de puesto | Aprobarlas como están |
| 14 | ✔ Resuelta (06/12/2026, registro sección 4). **Expediente único para inspección.** En el acta, todo lo que no se mostró durante la visita quedó «NO CUENTA», incluso una comisión que existía de hecho. Hoy cada módulo tiene su propio botón de expediente | Un expediente único de la línea, generado en segundos y ordenado por los rubros del acta (capacitación, cláusulas, comisión, planes y programas, productividad, constancias, lista de constancias), con un índice de autodiagnóstico «cuenta / no cuenta / no aplica». Se especifica con el último módulo; los botones de cada módulo se conservan |
| 15 | ✔ Resuelta (06/12/2026, registro sección 4). **Productividad.** El inspector revisó cuatro tipos de sesiones de productividad de la comisión, un «programa para elevar la productividad» con diagnóstico, y que el plan incluya acciones de productividad «conforme al Acuerdo». La línea dejó la productividad para el final | (a) Que el plan (PPC-1) incluya un apartado de acciones de productividad (encargo a «Planes y programas», que sigue abierta). (b) Que el sistema proponga en cada sesión ordinaria los puntos de productividad de la Base 3 (numerales 4, 11 y 12), para que los F-1 dejen evidencia aunque no haya acuerdos (Nota de Cerebro en la especificación de la comisión). (c) Hacer el módulo de productividad justo después de constancias y SIRCE, separado de los cursos en la plataforma, verificando primero el fundamento del rubro 9 |
| 16 | ✔ Resuelta (06/12/2026, registro sección 4). **La comisión interviene en la inspección.** Según el acta, los inspectores pidieron la intervención de un representante de cada parte ante la comisión (art. 32 del Reglamento General de Inspección del Trabajo y Aplicación de Sanciones), y ambos firmaron el acta. El modelo de la comisión, ya cerrado, no lo prevé | (06/12/2026, propuesta revisada) No cambiar el modelo: la obligación de auxiliar al inspector viene del reglamento, no de las Bases, y la Base 18 ya hace del tiempo de la comisión tiempo de trabajo. Resolverlo en el sistema: cuando RH registra una visita de inspección, avisa a la coordinación y la secretaría y les da acceso al expediente único; y el sistema propone en la siguiente sesión el punto «Visita de inspección del [fecha]» para dejar constancia en el F-1 |
| 17 | ✔ Resuelta (06/12/2026, registro sección 7, decisión 15): el plan debe existir aunque no haya sesión o firma; se adopta la alternativa. **Plan bloqueado si la comisión no sesiona o el sindicato no firma.** Decisión 15 de planes y programas: el sistema no aprueba el plan sin F-1 o sin la firma del sindicato, y confía en el acompañamiento de Axia para que la sesión o la firma ocurran. Riesgo: tener el plan es obligación de la Empresa (art. 153-H LFT), y el art. 153-S sanciona no tenerlo o no aplicarlo. Si la comisión no sesiona o el sindicato se niega a firmar, el plan queda bloqueado por un tercero y, en una inspección, el rubro de planes queda «NO CUENTA». La propia línea ya resolvió casos iguales sin bloquear: la Base 13 de la comisión dice que la falta de acuerdo no suspende la obligación de capacitar, y la DNC-4 tiene una constancia de entrega oportuna cuando la comisión no sesiona | Mantener el F-1 o la firma como camino normal y la alerta al equipo de acompañamiento, pero agregar una salida: vencido un segundo plazo (por ejemplo, el doble de PPC_COMISION_DIAS) sin F-1 o sin firma, RH puede aprobar el plan por la Empresa con una constancia de solicitud oportuna (fecha de entrega del proyecto, a quién y que no hubo sesión o firma). Requiere una variante breve en I.1 del PPC-1, que redactaría la conversación «Planes y programas». Si el usuario mantiene la decisión 15, se respeta y no se vuelve a plantear |
| 18 | ✔ Resuelta (06/12/2026). **Reglas ⚑ de la especificación de planes y programas:** estados del plan y reinicio de la revisión si se edita; necesidades C sin destino; cursos sugeridos por NOM con repeticiones y sin eliminación sin justificación; temas del PPC-3 sin duplicar como cursos; personas del curso congeladas al aprobar; sesión extraordinaria si no hay ordinaria en plazo; firmas de la coordinación y secretaría vigentes a la fecha del F-1; constancia de difusión regenerable; DC-2 con campo en blanco y aviso; semana 1 y celda «mes» del calendario; «R» con al menos una persona del puesto; PPC-3 aprobado por un usuario de RH y PPC-4 automático; lectura del plan por todas las personas trabajadoras y por la jefatura; DC-2 visible para la comisión; conservación sin borrado automático | Aprobarlas como están |
| 10 | ✔ Resuelta (06/12/2026, registro sección 3). **Reglas ⚑ operativas** de la especificación: folios `CMPCA-{TIPO}-{AAAA}-{n}`; repetición de la alerta de integración (mitad del plazo, 5 días hábiles antes y semanal); alertas de renovación (30 días naturales), prórroga y sesión (5 días hábiles); CMPCA_CENTROS_ALCANCE y CMPCA_OFICIO_ACUSE_FECHA; una comisión por empresa; DOC-2 de renovación; F-1 extraordinario para no conservar la comisión; sesión sin quórum imprimible; Anexo B como hoja simple; avisos no bloqueantes; imagen de firma PNG de 1 MB; registro de objeciones; conservación sin borrado automático; «Expediente para inspección» | Aprobarlas como están, salvo los folios: usar el folio de documento de Axia Plataforma (DOC_FOLIO) con el prefijo CMPCA como tipo, para que no haya dos sistemas de folios (encargo a Axia Plataforma) |

---

## 5. Encargos por conversación

**Comisión mixta** (conversación traída del proyecto de Axia RH el 02/12/2026) — ✔ Cumplidos el 06/12/2026; modelo cerrado. Las decisiones 8 a 10 de la sección 4 las aplica el Cerebro en la especificación con Nota de Cerebro.
1. Aplicar el criterio común del 02/11/2026 (registro, sección 3): designación por omisión, sin votación secreta, CONFORMIDAD_FIRMAS opcional, elección solo con D-01 y D-02 del kit de PTU; quitar convocatoria, constancia y acta de elección propias.
2. Normalizar «la Empresa» y «las personas trabajadoras», `{{VARIABLES}}` y `[SI …] … [FIN SI]`.
3. Corregir la referencia a la «Cláusula Cuarta» del contrato (hoy cláusula tercera, apartados 3.1 a 3.4) y retirar la dependencia del aviso de privacidad sobre SIRCE.
4. Usar los nombres CMCAP_ aprobados el 02/12/2026 (registro, sección 2) y proponer sus valores por omisión.
5. Verificar los formatos y plazos de la sección 6.
6. Resolver la contradicción 7 (plantilla que cruza el umbral de 50).
7. Guardar «Corte - Comisión mixta de capacitación» y el texto vigente completo como «Modelo - Comisión mixta de capacitación» (02/12/2026: la conversación ya está en este proyecto).

**DNC** (conversación abierta el 06/12/2026) — ✔ Cumplidos. Modelo cerrado y especificación v1.0 (06/12/2026); decisiones 12 y 13 aplicadas con Nota de Cerebro.
1. Definir la unidad del diagnóstico (persona, puesto, área o centro) y su periodicidad, ligada a la vigencia del plan (periodos no mayores de dos años, Base 3, numeral 2).
2. Fuentes de las necesidades, cada una con su evidencia: perfil de puesto (PERFIL_REQUISITOS y PERFIL_CAPACITACION, de Axia RH), capacitación que exige cada NOM (matriz de Axia NOMs), diagnóstico de la NOM-035 (verificar el numeral), evaluaciones, cambios de puesto, de equipo o de proceso, y propuestas e inconformidades recibidas por la comisión (Base 3, numerales 1 y 8).
3. Cómo participa la comisión (Base 3, numeral 1) y cómo consta: F-1 de la sesión en que se revisa el diagnóstico, sin que la comisión decida por la Empresa.
4. Salida: necesidades priorizadas que alimentan el plan y programas, con su origen.
5. Datos personales: resultados individuales de evaluaciones y quién los ve.
6. Variables: leer de Axia RH con su nombre canónico; lo que falte de empresa, organigrama o alta, por encargo a Axia RH; el alta en el diccionario, por encargo a Axia Plataforma. Prefijo propio por definir (no CMPCA_, que es de la comisión).
7. Guardar «Corte - DNC».

**Planes y programas** (después de la DNC) — ✔ Cumplidos (corte del 06/12/2026, novena versión). Modelo v3.1 cerrado y especificación v1.1.
11. (06/12/2026, decisión del usuario, mapa punto 17) Redactar en el PPC-1, apartado I.1, la variante «sin sesión de la Comisión o sin firma del sindicato»: la Empresa entregó el proyecto el {{PPC_COMISION_FECHA_ENTREGA}} a la Comisión (o al sindicato), no hubo sesión (o firma) dentro del plazo, y la Empresa aprueba y aplica el plan para cumplir su obligación, sin perjuicio de que la Comisión o el sindicato hagan observaciones que se atenderán por PPC-4. Añadir el apartado «Constancia de solicitud oportuna» con fecha de entrega, destinatarios y plazo transcurrido. Actualizar el corte y la especificación (§5.1, punto 5; §5.2; §5.4; caso de prueba nuevo). Las reglas del sistema ya están en la Nota de Cerebro 8 de la especificación.
1. Verificar el formato DC-2 vigente y sus campos (Acuerdo STPS del 14/06/2013) y los requisitos legales del plan y programas.
2. Plan formulado de común acuerdo con la comisión (Base 3, numeral 2), por periodos no mayores de dos años y por etapas; cómo consta el acuerdo y qué pasa si no hay acuerdo (Base 13: la falta de acuerdo no suspende la obligación de capacitar).
3. Liga con la DNC y con la capacitación que exigen las NOM.
4. Programa de la capacitación inicial por puesto (decisión del usuario del 06/12/2026: vive en Axia CYA). Diseñarlo como programa por puesto que existe antes del alta, independiente del ciclo del plan, con su vigencia y versiones; contenido mínimo que permita acreditar la capacitación impartida (objetivos, temas, horas, instructor, evaluación y criterio de aprobación); liga con PERFIL_CAPACITACION (lo que requiere el puesto) sin copiarlo; y qué recibe Axia RH para entregarlo con acuse.
5. Datos que leen otros documentos: acta de instalación (PLAN_VIGENTE, VIGENCIA_PLAN, FECHA_LIMITE_PLAN) y F-5, apartado 3 (INICIO_PLAN, FIN_PLAN, ETAPA_ACTUAL, TOTAL_ETAPAS).
6. Capacitación dentro o fuera de la jornada y efecto de la reducción gradual a 40 horas (2027-2030); verificar la fuente vigente.
7. Recibir de la DNC las necesidades con origen y prioridad (DNC_PLAN_DESTINO como referencia al plan): las A en la primera etapa salvo plazo propio; registrar la justificación de las A y B no programadas; calcular el plazo del DC-2 (60 días hábiles desde el inicio de operaciones, Acuerdo STPS, art. 9, con tabla con vigencia). Definir aquí o en gestión de cursos la forma de convocar a cada curso.
8. El programa de la capacitación inicial debe poder armarse sin perfil de puesto (DNC, D6).
10. (06/12/2026, acta de inspección) Cotejar el PPC-1 y el DC-2 contra el rubro 8 de «Referencia - Inspección en capacitación» (documento del proyecto; en el repositorio, `referencias/Inspección en capacitación - lo que revisa la STPS.md`). En particular: apartado de acciones en temas de productividad «conforme al Acuerdo» (verificar el artículo del Acuerdo STPS) y cursos por adquisición de bienes o servicios, de instructores extranjeros o en el extranjero, como texto condicional.
9. Guardar «Corte - Planes y programas».

**Gestión de cursos** (después de planes y programas)
1. Catálogo de cursos e instructores o agentes capacitadores (internos y externos con registro), convocatoria, asistencia, evaluación y evidencias.
2. Expediente de la capacitación impartida en la capacitación inicial (decisión del 02/12/2026; movido aquí desde «Constancias y SIRCE»): contenido, quién lo integra y cómo se entrega. El F-2 lo selecciona como EXPEDIENTE_CAPACITACION y lo publica a Axia RH como CAPACITACION_EVIDENCIA.
3. Datos del F-5, apartado 4 (cursos, agente, horas, personas aprobadas).
4. Historial de cursos y constancias por persona y tema, con vigencia, que lee la DNC (regla 1 de brechas y sección C del cuestionario).
5. (06/12/2026, acta de inspección) Vista de la persona con su historial de cursos y sus constancias: el inspector le pregunta qué cursos recibió, de quién, dónde, cuándo y de qué temas, y su respuesta debe coincidir con el expediente.
6. (06/12/2026, acta de inspección) Negativa de una persona a recibir capacitación: registro del certificado de competencia laboral o del examen de suficiencia ante la entidad instructora (verificar el art. 153-U LFT). El inspector lo revisa en el rubro de constancias.
7. (06/12/2026, de planes y programas) Lo que espera la especificación de planes y programas (§10.4 y §13, punto 7): catálogo de cursos y de agentes con registro STPS, con datos de proveedores, instructores extranjeros y estándar de competencia; avisos de curso a los puestos destinatarios PPC_AVISO_DIAS antes, con registro de lectura; formación de grupos con el procedimiento de selección (I.6); cierre con lista de asistencia que pasa el Anexo A de «P» a «R» y devuelve las personas capacitadas; evaluación de aprendizaje con criterio de aprobación; evaluación de satisfacción opcional; convenio para capacitación fuera de la jornada; validación contra la jornada de cada persona durante la reducción a 40 horas.
8. Guardar «Corte - Gestión de cursos».

**Constancias y SIRCE** (06/12/2026, decisión del usuario: se hace ahora, antes de gestión de cursos)
0. (06/12/2026, acta de inspección) Cotejar el diseño contra los rubros 10 y 11 de «Referencia - Inspección en capacitación» (documento del proyecto; en el repositorio, `referencias/Inspección en capacitación - lo que revisa la STPS.md`) (constancias del último año, autentificación, acuse de la lista).
1. Verificar los formatos DC-1, DC-2 y DC-3 vigentes y sus campos; listar los datos que exige cada uno y cuáles ya existen en el diccionario único. Los que falten de empresa, organigrama o alta se piden en `encargos-para-axia-rh.md`.
2. Diseñar el flujo DC-3: emisión, autentificación (sección 3 del registro), entrega, carga de constancias externas y salida hacia Axia RH. Usar CMPCA_FIRMA_DC3 y el F-3 de la comisión; no crear variables propias para la firma digitalizada.
3. Diseñar la exportación al SIRCE con su calendario de alertas.
4. Resolver la contradicción 6 (autentificación de la DC-3 con 50 personas o menos y comisión integrada por MOD_PRUEBA).
5. Dar los datos de los apartados 4 y 5 del F-5 (constancias entregadas a tiempo y acuses del SIRCE).
6. (06/12/2026, por ir antes de gestión de cursos) Definir el contrato de datos que este módulo necesita de un curso cerrado (curso del plan, agente y su registro, horas, fechas, lista de aprobados firmada por el instructor o agente) y el sustituto mientras gestión de cursos no exista: captura de RH del curso cerrado y carga de la lista firmada, como hicieron la DNC y planes y programas. Gestión de cursos heredará ese contrato.
7. Datos del DC-3 que dependan de catálogos oficiales (ocupación, área temática u otros): verificar en el formato vigente cuáles son y de dónde salen.
8. Revisar de nuevo, en la fuente vigente, el aviso de la lista de constancias en el SIRCE (acuerdo de simplificación del 04/04/2025) y los plazos de 20 y 60 días hábiles.
9. Constancias de capacitadores externos y negativa a capacitarse (art. 153-U, por verificar): registrar el certificado de competencia o el examen de suficiencia, si cabe en este módulo; si no, dejarlo como encargo para gestión de cursos.
10. Guardar «Corte - Constancias y SIRCE».

---

## 6. Vigilancia normativa

- Capítulo de productividad, formación y capacitación de la LFT y arts. 39-A a 39-F.
- Acuerdo de la STPS sobre criterios, requisitos y formatos de capacitación (DC-1, DC-2, DC-3) y sus reformas. (06/12/2026) Verificado: el acuerdo de simplificación (DOF 04/04/2025) dejó sin efectos el DC-4 y convirtió la lista de constancias en aviso por formulario en línea; no tocó DC-1 a DC-3 ni los plazos.
- Lineamientos del SIRCE y sus plazos (20 y 60 días hábiles, verificados el 06/12/2026; volver a revisar al diseñar el reporte).
- NOM-035 y NOM que exigen capacitación (vía Axia NOMs).
- LFPDPPP 2025 y su reglamento (datos de las personas capacitadas).

---

## 7. Orden de trabajo sugerido (27/11/2026; actualizado el 06/12/2026)

1. ~~Traer al proyecto el modelo maestro de la comisión y cumplir sus encargos.~~ Cerrado el 06/12/2026. Falta la decisión 9 b) de la sección 4.
2. ~~Resolver las decisiones 2 a 4 de la sección 4.~~ Resueltas el 02/12/2026.
3. (06/12/2026, decisión del usuario) DNC.
4. ~~Planes y programas (DC-2).~~ Cerrado el 06/12/2026.
5. (06/12/2026, decisión del usuario) Constancias DC-3 y SIRCE. Siguiente conversación.
6. Gestión de cursos, con el expediente de la capacitación inicial; hereda el contrato de datos que defina constancias.
6 bis. (06/12/2026, decisión del usuario) Los encargos a Axia RH, Axia Plataforma, Axia NOMs y Axia Compliance se acumulan y se entregan todos juntos al terminar la línea.
7. (06/12/2026, decisión del usuario) Productividad, verificando primero el fundamento del programa para elevar la productividad. Al especificar el último de estos módulos, el expediente único para inspección.
8. En una etapa posterior, cursos en la plataforma.
