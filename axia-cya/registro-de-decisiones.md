# AXIA CYA — Registro de decisiones (Capacitación y adiestramiento)

Creado el 27/11/2026 por el Cerebro de Axia RH como arranque de la línea, con las decisiones que Axia CYA hereda del registro de Axia RH (secciones 4.5, 4.6, 5.2 y 6). **Desde esta fecha lo escribe solo el Cerebro de Axia CYA.** En el conocimiento del proyecto se llama «AXIA CYA - Registro de decisiones».

La arquitectura general (niveles de captura, atributos de puesto, pantallas de eventos) y las convenciones de redacción **no se repiten aquí**: rigen `base-comun/arquitectura-y-convenciones.md` y el diccionario único `base-comun/diccionario-variables.md`. Este registro solo contiene lo propio de la línea.

Estados: **provisional** (decisión tomada en conversación, sujeta a revisión final), **aprobada** (el usuario la aprobó expresamente; sigue siendo revisable en la revisión final), **propuesta** (planteada por un Cerebro, sin decisión del usuario).

---

## 1. Catálogo de documentos y módulos

| Módulo / documento | Se activa cuando | Estado |
|---|---|---|
| Comisión Mixta de Capacitación, Adiestramiento y Productividad: oficio al sindicato (con sindicato) o designación por las personas trabajadoras; acta de integración e instalación con Bases de Funcionamiento | PLANTILLA_NUM > 50, o la Empresa usa periodo de prueba o capacitación inicial (MOD_PRUEBA = Sí) | **Cerrado; aprobado por el usuario en revisión final el 06/12/2026.** Modelo: «Modelo - Comisión mixta de capacitación» (06/12/2026). Especificación para programación v1.0 (06/12/2026), con Nota de Cerebro del 06/12/2026 y reglas ⚑ pendientes (mapa, sección 4). Corte: 06/12/2026 |
| F-1 acta de sesión · F-2 opinión sobre el periodo de prueba o de capacitación inicial · F-3 firma digitalizada · F-4 sustitución · F-5 informe anual | Según el evento | Cerrados con el modelo (06/12/2026) |
| Elección opcional de representantes: D-01 y D-02 del kit de PTU (Axia RH), comunes a las comisiones de PTU y de capacitación, con boleta separada por comisión | DESIGNACION_OBRERA = Elección | Redactados en Axia RH; esta línea solo los usa |
| Módulo opcional de productividad (Base 17) | CMPCA_MOD_PRODUCTIVIDAD = Sí | Cerrado con el modelo (06/12/2026). Las funciones de productividad de la Base 3 (numerales 11 a 13) van siempre (sección 3) |
| Constancia de competencias o de habilidades laborales (DC-3) | Cada curso concluido | Formato oficial; flujo de autentificación definido (sección 3) |
| Expediente de la capacitación impartida (capacitación inicial) | Cada capacitación inicial que imparte la Empresa | Decidido (02/12/2026, sección 3); se diseña en «Constancias y SIRCE» |
| Lista de constancias y exportación para el SIRCE | Cada periodo de reporte | **Falta**; plazos verificados el 06/12/2026 (sección 3) |
| DC-1 | Por definir | En esta línea (confirmado el 02/12/2026, sección 4) |
| Diagnóstico de necesidades de capacitación (DNC) | Por definir | Por diseñar |
| Planes y programas (DC-2) | Por definir | Por diseñar; verificar el formato vigente |
| Gestión de cursos: instructores o agentes capacitadores, asistencia, evaluación y evidencias | Cada curso | Por diseñar |
| Cursos tomados en la plataforma | — | Etapa futura (idea del usuario, 26/10/2026) |

---

## 2. Arquitectura propia de la línea y puntos de contacto

- (27/11/2026, regla heredada) **Datos compartidos.** Personas, puestos, centros, plantilla, sindicato y demás datos de empresa, organigrama y alta se leen de Axia RH con su nombre canónico (`base-comun/diccionario-variables.md`). Esta línea no los captura de nuevo; lo que le falte lo pide en `encargos-para-axia-rh.md`.
- (02/12/2026, **aprobada**; antes propuesta del Cerebro de Axia RH del 27/11/2026) **Configuración propia de Axia CYA**, por empresa y por centro, ligada a la empresa y a los centros de Axia RH, para los datos que solo usa esta línea (catálogo de cursos e instructores o agentes capacitadores, parámetros de la comisión, calendario de reporte al SIRCE). Aplica la regla transversal del 17/11/2026 (base común): no duplica datos de Axia RH; lo que use otra línea o se capture en el organigrama o el alta se pide por encargo.
- (06/12/2026, **aprobada**; sustituye el prefijo CMCAP_ aprobado el 02/12/2026) **Variables de la comisión.** Prefijo **CMPCA_** para toda la configuración propia de la comisión y sufijo **_CMPCA** para las personas integrantes (INTEGRANTE_EMPRESA_CMPCA_n, INTEGRANTE_TRAB_CMPCA_n, SUPLENTE_EMPRESA_CMPCA_n, SUPLENTE_TRAB_CMPCA_n y sus PUESTO_), para distinguirlas de las de otras comisiones. No se usa el prefijo COMISION_, que en el diccionario es de las comisiones por ventas. Alta en el diccionario único pedida a Axia Plataforma (06/12/2026). Fuente: corte de la comisión del 06/12/2026.
- (06/12/2026, **aprobada**) **Valores por omisión de la configuración propia de la comisión:** CMPCA_DURACION_CARGO_ANIOS 2; CMPCA_SESIONES_PERIODICIDAD trimestral; CMPCA_ANIOS_CONSERVACION 5, sujeto a la tabla transversal de conservación; CMPCA_DIAS_OBJECION 10 días hábiles; CMPCA_DIAS_RESOLUCION 15 días hábiles; CMPCA_PRORROGA_DIAS 30 días hábiles; CMPCA_MODALIDAD_SESIONES Presencial; CMPCA_FIRMA_DC3 Autógrafa; CMPCA_MOD_PRODUCTIVIDAD No; CMPCA_PLAZO_DESIGNACION_DIAS 10 días hábiles; CMPCA_PLAZO_INTEGRACION_DIAS 30 días hábiles; CMPCA_SUBCOMISIONES No (con CMPCA_LISTA_SUBCOMISIONES).
- (06/12/2026, **aprobada**, decisión comercial del usuario) **Disponibilidad.** La comisión y sus documentos solo existen para el cliente que contrata Axia CYA. Un cliente de Axia RH con MOD_PRUEBA = Sí sin Axia CYA no tiene el F-2; la terminación al vencer el periodo sigue «Continuar sin requisitos», y Axia RH le muestra que la comisión es obligatoria y se integra con Axia CYA (encargo a Axia RH del 06/12/2026). Riesgo informado una vez y asumido: sin la opinión de la comisión, la terminación del art. 39-A o 39-B queda más expuesta a impugnarse como despido. No se vuelve a plantear.
- **Variables comunes de las comisiones** (nivel empresa en Axia RH, diccionario 1.8): SINDICATO, SINDICATO_NOMBRE, DESIGNACION_OBRERA, NUM_REPRESENTANTES_POR_PARTE, REPRESENTANTES_SUPLENTES. CONFORMIDAD_FIRMAS es dato del acta (evento). MOD_PRUEBA es pregunta de la configuración de la empresa en Axia RH (decisión P6 del 21/11/2026), sin valor por omisión; esta línea la lee para activar la comisión. PLANTILLA_NUM es calculada por el sistema.
- **Lo que Axia RH lee de esta línea** (no cambiar sin avisar al Cerebro de Axia RH):
  - F2_EMITIDA, F2_FECHA, F2_SENTIDO y F2_SOLICITUD_FECHA, que usa el comunicado de respaldo del módulo 4 al terminar el periodo de prueba o de capacitación inicial. (06/12/2026) F2_SENTIDO tiene tres valores: Favorable, Desfavorable y Sin acuerdo (encargo a Axia RH del 06/12/2026).
  - La evidencia de la capacitación impartida (CAPACITACION_EVIDENCIA en el módulo 4), que Axia RH pide para el comunicado de respaldo al terminar la capacitación inicial. (02/12/2026) Esta línea la entrega como expediente de la capacitación impartida (sección 3); encargo a Axia RH del 02/12/2026.
- **Lo que se queda en Axia RH:** la cláusula de prueba o capacitación inicial del contrato (cláusula tercera); la remisión del art. 41 del RIT a la opinión de la Comisión; el comunicado de respaldo del módulo 4; la exigencia de evidencia para terminar la capacitación inicial.
- **Axia NOMs:** indica qué capacitación exige cada NOM; esta línea la programa y la acredita. La NOM-035 pide el diagnóstico de necesidades al menos cada dos años (según el README de esta carpeta, numeral 8.2 i) 3; por verificar).
- **Axia Compliance:** si una política exige capacitación o difusión, se coordina por encargo.

---

## 3. Decisiones heredadas — Comisión Mixta de Capacitación, Adiestramiento y Productividad

Fuente: registro de Axia RH, 4.6 y 4.5 (corte de la comisión del 26/10/2026 y criterio común del 02/11/2026).

**Criterio común de las tres comisiones (RIT, capacitación y PTU)**
- (02/11/2026, aprobada; sustituye el criterio del 26/10, que proponía votación secreta en capacitación y PTU) **En ninguna comisión hay votación secreta.** Por omisión, las personas trabajadoras designan a su representación; el documento hace constar la designación, la aceptación de los representantes y que la Empresa no intervino. Refuerzo opcional: relación de conformidad firmada (CONFORMIDAD_FIRMAS). Elección formal opcional (DESIGNACION_OBRERA = Elección), sin voto secreto, en una jornada común con D-01 y D-02 del kit de PTU. Con sindicato, la designa el sindicato. El usuario no obliga al cliente a celebrar elecciones ni a conservar sus evidencias; riesgo explicado una vez, se mantiene.
- (02/11/2026) Variables comunes: DESIGNACION_OBRERA (sustituye a CMRIT_INTEGRACION_MODO), NUM_REPRESENTANTES_POR_PARTE (mínimo 1) y REPRESENTANTES_SUPLENTES (Sí por omisión). El personal de confianza participa pero no puede ser representante. Una persona puede representar en más de una comisión.
- (26/10/2026, aprobada) El tiempo dedicado a cualquier comisión mixta es tiempo de trabajo con goce de salario.
- (26/10/2026) Representantes obreros: no pueden tener clasificación Confianza en el organigrama y deben pertenecer a uno de los centros.

**Objeto y funcionamiento**
- (06/12/2026, **aprobada**) **Funciones de productividad.** Las del art. 153-E, fr. III a V, LFT (medidas de los comités de productividad, vigilancia de los acuerdos de productividad y resolución de objeciones al reparto de beneficios) son siempre parte de la Base 3 (numerales 11 a 13). CMPCA_MOD_PRODUCTIVIDAD solo activa el procedimiento con plazos de la Base 17. El apartado 7 del F-5 deja de ser condicional.
- (06/12/2026, **aprobada**) **Continuidad (Base 19).** La comisión no se disuelve al bajar de 50 personas: continúa hasta que termine el periodo del cargo y, al renovarse, la Empresa decide si la conserva y lo hace constar en acta.
- (06/12/2026, **aprobada**) **Alerta de integración.** Si la plantilla pasa de 50 o MOD_PRUEBA cambia a Sí sin comisión integrada, el sistema alerta a Recursos Humanos con plazo de CMPCA_PLAZO_INTEGRACION_DIAS días hábiles. Mientras exista la comisión, la opinión de la Base 14 se pide aunque la plantilla sea de 50 o menos.
- Objeto reducido a las funciones legales. (24/10/2026) La Base 2 excluye expresamente la disciplina, las sanciones, la terminación, el salario y la nómina.
- Coordinación fija patronal y secretaría obrera. (26/10/2026, aprobada) La secretaría puede suplir a la coordinación solo para convocar y conducir una sesión, sin cambiar su titularidad.
- (24/10/2026, provisional) Variante con sindicato (oficio de designación; sin convocatoria, constancia ni acta de elección) y variante sin sindicato.
- (02/11/2026) Instrumento base: acta de integración e instalación con Bases de Funcionamiento. La convocatoria, la constancia y el acta de elección propias se sustituyen por D-01 y D-02 del kit de PTU, solo si se elige el módulo de elección.
- (02/11/2026) Solo con el módulo opcional de elección: mesa de personas trabajadoras, votación sin voto secreto, publicación al menos 5 días hábiles en cada centro y por medio digital, válida con más del 50 % del padrón y segunda jornada dentro de 10 días hábiles sin umbral.
- (24/10/2026, provisional) Requisitos de candidatura: prestar servicios en el centro, no ocupar puesto de confianza y no formar parte de la representación patronal. Los representantes patronales se designan por nombramiento escrito.
- (24/10/2026, provisional) Quórum: mitad más uno de los propietarios y al menos uno de cada representación. Acuerdos por mayoría de cada representación, sin voto de calidad; sin acuerdo, el acta registra la posición de cada parte. Duración del cargo, cinco causas de sustitución y procedimiento para cubrir vacantes.
- (24/10/2026, provisional) Se usa la denominación legal de la comisión, con la aclaración de que es la misma de los periodos de prueba y capacitación inicial.

**Opinión sobre el periodo de prueba y la capacitación inicial**
- (24/10/2026, aprobada) La cláusula del periodo se trabaja en el contrato (Axia RH); la terminación va al kit; la comisión solo conserva la Base 14 y el formato F-2.
- (24/10/2026, provisional) La comisión emite **opinión, no dictamen**. Sin acuerdo, se registra la opinión de cada representación. Si no se emite a tiempo, se levanta constancia de que se solicitó oportunamente.
- (26/10/2026, aprobada) Sin alerta automática de solicitud de opinión ni variable de días de aviso: el F-2 se genera e imprime junto con los documentos de terminación al vencer el periodo.
- (10/11/2026, Axia RH) Los requisitos ya no bloquean la terminación en Axia RH: sin F-2 ni evidencia, «Continuar sin requisitos» permite la baja con convenio y solo deja de generarse el comunicado de respaldo.
- (06/12/2026, **aprobada**) **F2_SENTIDO** con tres valores: Favorable, Desfavorable y Sin acuerdo. Con «Sin acuerdo» el F-2 imprime la opinión de cada representación.
- (06/12/2026, **aprobada**; propuesta del Cerebro) **Orden de firma del F-2 y la terminación.** Pueden tener la misma fecha; el F-2 firmado debe cargarse antes que la terminación firmada. Si el F-2 tiene fecha posterior o se carga después, aviso no bloqueante y no se genera el comunicado de respaldo. Lo valida el módulo 4 de Axia RH (encargo del 06/12/2026). Sustituye la regla de la especificación v1.0, que bloqueaba la misma fecha.
- (06/12/2026, **aprobada**; propuesta del Cerebro) Si la comisión no emitió opinión (F2_EMITIDA = No), el F-2 no imprime los apartados 3 (análisis) y 4 (opinión); solo los datos y la constancia de solicitud oportuna.
- (06/12/2026, **aprobada**; propuesta del Cerebro) **Acceso a los F-2.** Solo los ven Recursos Humanos, la coordinación y la secretaría vigentes, porque contienen evaluaciones y datos personales (Base 18). Los demás integrantes ven el resto del expediente de la comisión en solo lectura.
- (06/12/2026, **aprobada**; propuesta del Cerebro) **Reglas operativas de la especificación** (⚑ de alertas, plazos, avisos, estados, archivo e inspección) aprobadas como están. Los folios usan el folio de documento de Axia Plataforma (DOC_FOLIO) con el tipo CMPCA, no un sistema propio.
- (06/12/2026, **aprobada**) **Fórmula de la opinión (F-2, apartado 4) según PRUEBA_OPCION:** periodo de prueba, «satisfacer los requisitos y conocimientos necesarios» (art. 39-A); capacitación inicial, «acreditar competencia» para la actividad (art. 39-B). El apartado 5 agrega que la Empresa considera también la naturaleza de la categoría o puesto.

**Constancias y reporte**
- (24/10/2026, provisional) La DC-3 se autentifica con al menos una firma de cada representación. La firma digitalizada solo procede por acuerdo unánime (F-3) y se revoca al sustituir al firmante. Con plantilla de 50 o menos, la Empresa autentifica la DC-3.
- (02/12/2026, **aprobada**) **Evidencia de la capacitación inicial.** Esta línea genera el expediente de la capacitación impartida cuando la imparte la Empresa: programa, asistencia, evaluación con su resultado y DC-3 solo si la persona aprobó. Admite cargar constancias de capacitadores externos. Motivo: la DC-3 acredita competencias o habilidades adquiridas (por verificar en el acuerdo vigente); en la terminación porque la persona no las adquirió no habría DC-3, y la prueba es el expediente.
- (24/10/2026, provisional) La Empresa firma y conserva el DC-1. La lista de constancias se presenta por SIRCE. Plazos: DC-3 dentro de 20 días hábiles y presentación en SIRCE dentro de 60 días hábiles.
- (06/12/2026, verificado en la conversación de la comisión) El «Acuerdo por el que se establecen acciones de simplificación para trámites que se realizan ante la STPS» (DOF 04/04/2025) solo cambia el trámite STPS-04-002: la lista de constancias pasa a ser un aviso de cumplimiento por formulario en línea en el SIRCE y el formato DC-4 queda sin efectos. No modifica el Acuerdo del 14/06/2013 ni toca DC-1, DC-2, DC-3, comisiones mixtas ni los plazos de 20 y 60 días hábiles. Cotejo con la LFT vigente (Cámara de Diputados, última reforma DOF 14-05-2026) de los arts. 39-A a 39-E, 132 fr. XV y XXVIII, 153-A, 153-D, 153-E, 153-F, 153-F Bis, 153-H, 153-T, 153-U, 153-V y 183.
- (06/12/2026, dato de la conversación de la comisión para «Constancias y SIRCE») El art. 153-T LFT atribuye la autentificación de constancias a la comisión de la empresa sin umbral; el de 50 personas proviene del art. 24 del Acuerdo STPS. Apoya que autentifique la comisión siempre que exista (contradicción 6 del mapa).

---

## 4. Decisiones de alcance

- (15/11/2026, decisión del usuario; sustituye la del 26/10) La Comisión Mixta de Capacitación, Adiestramiento y Productividad sale de Axia RH y pasa a Axia CYA, con sus formatos F-1 a F-5, junto con DNC, plan y programa, cursos y DC-3. Por omisión se iban también el SIRCE y el DC-1.
- (02/12/2026, **aprobada**) El SIRCE y el DC-1 quedan en Axia CYA.
- (02/12/2026, **aprobada**) La normalización de los documentos de la comisión (términos, marcas, referencia a la cláusula tercera del contrato y dependencia del aviso de privacidad) se aplica al traer el modelo, en la conversación «Comisión mixta».
- (15/11/2026, decisión del usuario) Cada línea Axia tiene su propio proyecto y su propio Cerebro, con la misma estructura de trabajo que Axia RH (registro, mapa, cortes).
- (26/10/2026, idea del usuario) Etapas: primero DNC, comisión mixta, plan y programa, gestión de capacitaciones y exportación para SIRCE; a futuro, tomar los cursos en la plataforma.
- (06/12/2026, **aprobada**; a propuesta del usuario) **Orden de trabajo después de la comisión:** DNC → planes y programas (DC-2) → gestión de cursos (incluye el expediente de la capacitación impartida en la capacitación inicial) → constancias DC-3 y SIRCE. Sigue la trazabilidad que exige la ley: necesidad, plan, curso, constancia, reporte. Mientras tanto, Axia RH funciona con la carga manual de CAPACITACION_EVIDENCIA.
- (26/10/2026) La capacitación inicial es solo una cláusula del contrato (Axia RH), no un contrato autónomo.
- (06/12/2026, **aprobada**, decisión del usuario) **El programa de la capacitación inicial vive en Axia CYA**, como parte de planes y programas, uno por puesto. El perfil de puesto de Axia RH conserva PERFIL_CAPACITACION como la capacitación que requiere el puesto (insumo de la DNC), no como el programa. Axia RH lee el programa de Axia CYA para entregarlo con acuse al inicio de la relación (encargo del 06/12/2026). Consecuencias: el programa de cada puesto debe existir antes del alta, fuera del ciclo del plan; y un cliente con capacitación inicial sin Axia CYA necesita otra fuente del programa (propuesta en el encargo a Axia RH).
- (27/11/2026) Proyecto de claude.ai «AXIA CAPACITACIÓN» y su Cerebro configurados por el Cerebro de Axia RH (instrucciones en `instrucciones-del-proyecto.md`).
- (06/12/2026) El Cerebro de Axia CYA integró el corte de la comisión del 06/12/2026. Copias en el repositorio: `cortes/` y `especificaciones/`.
- (27/11/2026) El Cerebro de Axia CYA asume este registro y el mapa. Copias en el conocimiento del proyecto («AXIA CYA - Registro de decisiones» y «AXIA CYA - Mapa»), con el mismo contenido que estos archivos.

---

## 5. Pendientes heredados

- [x] Confirmar que el SIRCE y el DC-1 quedan en Axia CYA. Confirmado el 02/12/2026 (sección 4).
- [x] Confirmar si las constancias DC-3 de la capacitación inicial se generan en esta línea. Resuelto el 02/12/2026: esta línea genera el expediente de la capacitación impartida (sección 3).
- [x] Verificar en la fuente oficial los arts. 39-A, 39-B, 153-D y 183 LFT y el capítulo de productividad, formación y capacitación. Hecho el 06/12/2026 (sección 3).
- [x] Confirmar que no haya un acuerdo de la STPS posterior a abril de 2025 que modifique los formatos DC-1, DC-2 o DC-3; verificar la eliminación del DC-4 y los plazos de DC-3 y SIRCE. Hecho el 06/12/2026 (sección 3). «Constancias y SIRCE» debe volver a revisarlo al diseñar el reporte.
- [x] ~~Buscar criterios judiciales sobre procedimientos internos autoimpuestos.~~ Descartado el 06/12/2026: la comisión se limita a sus funciones legales (Base 3) y las materias ajenas quedan fuera (Base 2).
- [x] Fijar valores por omisión de los parámetros de la comisión. Hecho el 06/12/2026, con el prefijo CMPCA_ (sección 2).
- [x] Normalizar términos y marcas en los documentos de la comisión. Hecho (modelo del 06/12/2026).
- [x] Corregir la referencia a la «Cláusula Cuarta» del contrato y retirar la dependencia del aviso de privacidad sobre SIRCE. Hecho: el modelo del 06/12/2026 ya no cita apartados del contrato.
- [ ] Tabla de conservación de documentos: alinear CMPCA_ANIOS_CONSERVACION (5 por omisión) con la tabla transversal que prepara Axia RH.
