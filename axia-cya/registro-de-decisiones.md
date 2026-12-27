# AXIA CYA — Registro de decisiones (Capacitación y adiestramiento)

Creado el 27/11/2026 por el Cerebro de Axia RH como arranque de la línea, con las decisiones que Axia CYA hereda del registro de Axia RH (secciones 4.5, 4.6, 5.2 y 6). **Desde esta fecha lo escribe solo el Cerebro de Axia CYA.** En el conocimiento del proyecto se llama «AXIA CYA - Registro de decisiones».

La arquitectura general (niveles de captura, atributos de puesto, pantallas de eventos) y las convenciones de redacción **no se repiten aquí**: rigen `base-comun/arquitectura-y-convenciones.md` y el diccionario único `base-comun/diccionario-variables.md`. Este registro solo contiene lo propio de la línea.

Estados: **provisional** (decisión tomada en conversación, sujeta a revisión final), **aprobada** (el usuario la aprobó expresamente; sigue siendo revisable en la revisión final), **propuesta** (planteada por un Cerebro, sin decisión del usuario).

---

## 1. Catálogo de documentos y módulos

| Módulo / documento | Se activa cuando | Estado |
|---|---|---|
| Comisión Mixta de Capacitación, Adiestramiento y Productividad: oficio al sindicato (con sindicato) o designación por las personas trabajadoras; acta de integración e instalación con Bases de Funcionamiento | PLANTILLA_NUM > 50, o la Empresa usa periodo de prueba o capacitación inicial (MOD_PRUEBA = Sí) | **Cerrado; aprobado por el usuario el 06/12/2026; v1.1 del 07/12/2026 aprobada.** Modelo v1.1 y especificación v1.1 (Notas de Cerebro 1 a 17 integradas; Nota de Cerebro del 07/12/2026). Corte: 07/12/2026 |
| F-1 acta de sesión · F-2 opinión sobre el periodo de prueba o de capacitación inicial · F-3 firma digitalizada · F-4 sustitución · F-5 informe anual | Según el evento | Cerrados con el modelo (06/12/2026) |
| Elección opcional de representantes: D-01 y D-02 del kit de PTU (Axia RH), comunes a las comisiones de PTU y de capacitación, con boleta separada por comisión | DESIGNACION_OBRERA = Elección | Redactados en Axia RH; esta línea solo los usa |
| Módulo opcional de productividad (Base 17) | CMPCA_MOD_PRODUCTIVIDAD = Sí | Cerrado con el modelo (06/12/2026). Las funciones de productividad de la Base 3 (numerales 11 a 13) van siempre (sección 3) |
| Constancias y SIRCE: DC-3, CSI-1 a CSI-6, archivo de carga del SIRCE y DC-1 | DC-3 por persona aprobada en cada curso cerrado; aviso por periodo del plan; DC-1 al instalar o renovar la comisión | **Cerrado; aprobado por el usuario en revisión final el 06/12/2026.** Modelo v1.0; especificación v1.0 con Nota de Cerebro; reglas ⚑ aprobadas (mapa, sección 4, punto 19). Corte: 06/12/2026 (quinta versión). Decisiones en la sección 8; reglas ⚑ aprobadas |
| Expediente de la capacitación impartida (capacitación inicial) | Cada capacitación inicial que imparte la Empresa | **Cerrado** como GC-5 de gestión de cursos (06/12/2026, sección 9) |
| Diagnóstico de necesidades de capacitación (DNC): DNC-0 a DNC-5 | Una por ciclo del plan; necesidades por evento entre ciclos | **Cerrado; aprobado por el usuario en revisión final el 06/12/2026.** Modelo: «Modelo - DNC». Especificación para programación v1.0 (06/12/2026), con Nota de Cerebro y reglas ⚑ pendientes (mapa, sección 4, puntos 12 y 13). Corte: 06/12/2026 (novena versión) |
| Planes y programas: PPC-1 con anexos, DC-2, PPC-3 (capacitación inicial por puesto) y PPC-4 (modificaciones) | Uno o varios planes por periodo (12 meses por omisión), por empresa, centro, área o tema (E10); PPC-3 por puesto | **Cerrado.** Modelo v3.3 y especificación v1.3 (07/12/2026) con varios planes (E10), **aprobados por el usuario el 07/12/2026** con sus reglas ⚑. Corte: 07/12/2026 (duodécima versión). Decisiones en la sección 7 |
| Gestión de cursos: GC-1 a GC-7 (cursos, agentes, asistencia, resultados, expediente de la capacitación inicial, satisfacción, historial), vista «Mi capacitación» y capacitación externa | Cada curso; GC-5 por persona con capacitación inicial | **Cerrado; aprobado el 06/12/2026.** Modelo v1.1 y especificación v1.1 (07/12/2026) con G10 (cuatro modalidades); reglas ⚑ nuevas aprobadas el 07/12/2026. Corte: 07/12/2026 (séptima versión). Decisiones en la sección 9 |
| Expediente único para inspección: EXP-1 a EXP-4 (índice y secciones, autodiagnóstico, registro de la visita, expediente de la persona entrevistada) | Cada emisión, por centro; cada visita de inspección | **Cerrado; aprobado por el usuario el 06/12/2026**, con sus reglas operativas. Modelo v1.0; especificación v1.0 con Nota de Cerebro. Corte: 06/12/2026 (novena versión). Decisiones en la sección 10 |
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
- **Axia NOMs:** indica qué capacitación exige cada NOM; esta línea la programa y la acredita. NOM-035, numeral 8.2 inciso i): verificado el 06/12/2026 en la conversación «DNC» (subincisos 1 a 3; aplica a todo centro; evidencias al menos un año, 10.4). La DNC de la NOM-035 la hace Axia CYA (sección 6).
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
- Objeto reducido a las funciones legales. (06/12/2026, precisión del Cerebro) La Base 3, numeral 1 (participar en la detección de necesidades), es participación acordada en las Bases, no función del art. 153-E LFT (mapa, observación 11). (24/10/2026) La Base 2 excluye expresamente la disciplina, las sanciones, la terminación, el salario y la nómina.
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
- (06/12/2026, **aprobada**; propuesta del Cerebro; ampliada el 07/12/2026 por el usuario) Si la comisión no emitió opinión (F2_EMITIDA = No), el F-2 no imprime los apartados 3 a 5 ni las firmas de las representaciones; imprime los datos y la constancia de solicitud oportuna como apartado 3, firmada por un usuario de RH (F2_FIRMANTE_RH, firma, no aprobación interna) y la coordinación.
- (06/12/2026, **aprobada**; propuesta del Cerebro) **Acceso a los F-2.** Solo los ven Recursos Humanos, la coordinación y la secretaría vigentes, porque contienen evaluaciones y datos personales (Base 18). Los demás integrantes ven el resto del expediente de la comisión en solo lectura.
- (06/12/2026, **aprobada**; propuesta del Cerebro) **Reglas operativas de la especificación** (⚑ de alertas, plazos, avisos, estados, archivo e inspección) aprobadas como están. Los folios usan el folio de documento de Axia Plataforma (DOC_FOLIO) con el tipo CMPCA, no un sistema propio.
- (06/12/2026, **aprobada**) **Fórmula de la opinión (F-2, apartado 4) según PRUEBA_OPCION:** periodo de prueba, «satisfacer los requisitos y conocimientos necesarios» (art. 39-A); capacitación inicial, «acreditar competencia» para la actividad (art. 39-B). El apartado 5 agrega que la Empresa considera también la naturaleza de la categoría o puesto.

**Constancias y reporte**
- (24/10/2026; **confirmada** el 06/12/2026, sección 8, C1-A) La DC-3 se autentifica con al menos una firma de cada representación. La firma digitalizada solo procede por acuerdo unánime (F-3) y se revoca al sustituir al firmante. Con plantilla de 50 o menos, la Empresa autentifica la DC-3, aunque exista comisión.
- (02/12/2026, **aprobada**) **Evidencia de la capacitación inicial.** Esta línea genera el expediente de la capacitación impartida cuando la imparte la Empresa: programa, asistencia, evaluación con su resultado y DC-3 solo si la persona aprobó. Admite cargar constancias de capacitadores externos. Motivo: la DC-3 acredita competencias o habilidades adquiridas (verificado el 06/12/2026: art. 153-V LFT, la constancia acredita haber llevado y aprobado un curso; sección 8); en la terminación porque la persona no las adquirió no habría DC-3, y la prueba es el expediente.
- (24/10/2026; **confirmada** el 06/12/2026, sección 8) La Empresa firma y conserva el DC-1. La lista de constancias se presenta por SIRCE. Plazos: DC-3 dentro de 20 días hábiles y presentación en SIRCE dentro de 60 días hábiles.
- (06/12/2026, verificado en la conversación de la comisión) El «Acuerdo por el que se establecen acciones de simplificación para trámites que se realizan ante la STPS» (DOF 04/04/2025) solo cambia el trámite STPS-04-002: la lista de constancias pasa a ser un aviso de cumplimiento por formulario en línea en el SIRCE y el formato DC-4 queda sin efectos. No modifica el Acuerdo del 14/06/2013 ni toca DC-1, DC-2, DC-3, comisiones mixtas ni los plazos de 20 y 60 días hábiles. Cotejo con la LFT vigente (Cámara de Diputados, última reforma DOF 14-05-2026) de los arts. 39-A a 39-E, 132 fr. XV y XXVIII, 153-A, 153-D, 153-E, 153-F, 153-F Bis, 153-H, 153-T, 153-U, 153-V y 183.
- (06/12/2026, dato de la conversación de la comisión para «Constancias y SIRCE») El art. 153-T LFT atribuye la autentificación de constancias a la comisión de la empresa sin umbral; el de 50 personas proviene del art. 24 del Acuerdo STPS. Apoya que autentifique la comisión siempre que exista (contradicción 6 del mapa).
- (06/12/2026, verificado por el Cerebro en el SIDOF, nota 5788734; hallazgo de la conversación «Gestión de cursos») «Acuerdo por el que se establecen acciones de simplificación para trámites que se realizan ante la STPS», firmado el 18/05/2026 y publicado el 27/05/2026 (fecha según fuente secundaria): elimina el trámite STPS-04-004 (constitución de la comisión mixta de capacitación), sin eliminar la obligación de integrarla (art. 153-E LFT); quita el formato DC-5 de los requisitos del registro de agente capacitador externo (STPS-04-003); cambia el servicio STPS-04-017 (instructor interno). No menciona DC-1, DC-2, DC-3 ni el SIRCE. El DC-1 se mantiene: no se presenta; se conserva y se exhibe (Acuerdo de 2013, art. 8). **Resuelta de otro modo por el usuario el 06/12/2026 (sección 8, C1-A):** se sigue el art. 24, fr. II, del Acuerdo.

---

## 4. Decisiones de alcance

- (15/11/2026, decisión del usuario; sustituye la del 26/10) La Comisión Mixta de Capacitación, Adiestramiento y Productividad sale de Axia RH y pasa a Axia CYA, con sus formatos F-1 a F-5, junto con DNC, plan y programa, cursos y DC-3. Por omisión se iban también el SIRCE y el DC-1.
- (02/12/2026, **aprobada**) El SIRCE y el DC-1 quedan en Axia CYA.
- (02/12/2026, **aprobada**) La normalización de los documentos de la comisión (términos, marcas, referencia a la cláusula tercera del contrato y dependencia del aviso de privacidad) se aplica al traer el modelo, en la conversación «Comisión mixta».
- (15/11/2026, decisión del usuario) Cada línea Axia tiene su propio proyecto y su propio Cerebro, con la misma estructura de trabajo que Axia RH (registro, mapa, cortes).
- (26/10/2026, idea del usuario) Etapas: primero DNC, comisión mixta, plan y programa, gestión de capacitaciones y exportación para SIRCE; a futuro, tomar los cursos en la plataforma.
- (06/12/2026, **aprobada**; propuesta del Cerebro a partir del acta de inspección) **Expediente único para inspección** de toda la línea, generado en segundos y ordenado por los rubros que revisa el inspector (capacitación, cláusulas, comisión, planes y programas, productividad, constancias, lista de constancias), con índice de autodiagnóstico «cuenta / no cuenta / no aplica». Se especifica con el último módulo; los botones de expediente de cada módulo se conservan.
- (06/12/2026, **aprobada**; propuesta del Cerebro a partir del acta de inspección) **Productividad:** (a) el plan (PPC-1) incluye un apartado de acciones de productividad; (b) el sistema propone en cada sesión ordinaria de la comisión los puntos de productividad de la Base 3 (numerales 4, 11 y 12), para que los F-1 dejen evidencia aunque no haya acuerdos; (c) el módulo de productividad se hace justo después de constancias y SIRCE, separado de los cursos en la plataforma, verificando primero el fundamento del «programa para elevar la productividad» que revisa el inspector.
- (06/12/2026, **aprobada**; propuesta del Cerebro a partir del acta de inspección) **La comisión en las visitas de inspección:** sin cambio al modelo (la obligación de auxiliar al inspector viene del reglamento y la Base 18 ya cubre el tiempo). Regla del sistema: cuando RH registra una visita de inspección, el sistema avisa a la coordinación y la secretaría vigentes y les da acceso al expediente único; y propone en la siguiente sesión el punto «Visita de inspección del [fecha]» para dejar constancia en el F-1.
- (06/12/2026, **decisión del usuario**) **No hay módulo de productividad aparte.** El «programa para elevar la productividad» con diagnóstico que revisó el inspector era propio de esa inspección (mismo criterio que la decisión 14 de planes y programas). Lo de productividad queda en la comisión (Base 3, numerales 4 y 11 a 13; Base 17; F-5, apartado 7) y en el PPC-1. La siguiente conversación es el **expediente único para inspección**. Modifica el inciso (c) de la decisión de productividad de esta sección.
- (06/12/2026, **decisión del usuario**) **Entrega de los encargos acumulados el 06/12/2026**, antes de cerrar la línea, en este orden: Lenin (Cerebro de Axia RH), Giorgio (Axia Plataforma) y Minerva (Axia NOMs); Axia Compliance, después. Modifica la regla de entregarlos al terminar la línea; lo que agregue el expediente único irá en un mensaje adicional.
- (06/12/2026, **aprobada**, decisión del usuario) **La línea Axia CYA sale completa**, con gestión de cursos y todos sus módulos. Se eliminan los sustitutos para operar sin algún módulo (Notas de Cerebro en las especificaciones de la DNC, de la comisión y de planes y programas).
- (06/12/2026, **aprobada**, decisión del usuario) **Constancias y SIRCE antes de gestión de cursos.** Constancias define el contrato de datos que necesita de un curso cerrado; no lleva sustituto manual porque el usuario no lo lanzará sin gestión de cursos. **Los encargos a otras líneas se acumulan** y se entregan todos juntos al terminar la línea, para no enviar mensajes sueltos.
- (06/12/2026, **aprobada**; a propuesta del usuario; **orden modificado el mismo día** por la decisión «Constancias y SIRCE antes de gestión de cursos») **Orden de trabajo después de la comisión:** DNC → planes y programas (DC-2) → constancias DC-3 y SIRCE → gestión de cursos (incluye el expediente de la capacitación impartida en la capacitación inicial) → productividad. Sigue la trazabilidad que exige la ley: necesidad, plan, curso, constancia, reporte. Mientras tanto, Axia RH funciona con la carga manual de CAPACITACION_EVIDENCIA.
- (26/10/2026) La capacitación inicial es solo una cláusula del contrato (Axia RH), no un contrato autónomo.
- (06/12/2026, **aprobada**, decisión del usuario) **El programa de la capacitación inicial vive en Axia CYA**, como parte de planes y programas, uno por puesto. El perfil de puesto de Axia RH conserva PERFIL_CAPACITACION como la capacitación que requiere el puesto (insumo de la DNC), no como el programa. Axia RH lee el programa de Axia CYA para entregarlo con acuse al inicio de la relación (encargo del 06/12/2026). Consecuencias: el programa de cada puesto debe existir antes del alta, fuera del ciclo del plan; y un cliente con capacitación inicial sin Axia CYA necesita otra fuente del programa (propuesta en el encargo a Axia RH).
- (27/11/2026) Proyecto de claude.ai «AXIA CAPACITACIÓN» y su Cerebro configurados por el Cerebro de Axia RH (instrucciones en `instrucciones-del-proyecto.md`).
- (06/12/2026) El usuario aportó un acta real de inspección extraordinaria en materia de capacitación (2023). El Cerebro la resumió, sin datos de la empresa ni de personas, en `referencias/Inspección en capacitación - lo que revisa la STPS.md`; el acta no se guarda. De ella salen las propuestas 14 a 16 del mapa y encargos a planes y programas, gestión de cursos, constancias, Axia RH y Axia Compliance.
- (06/12/2026, **decisión del usuario**; corte del expediente único, E10; modifica la decisión 5 de planes y programas) **Varios planes por empresa**, por centro, área o tema, cada uno con su vigencia, etapas, vía del acuerdo, DC-2, PPC-4 y periodos del SIRCE; plazo del primer plan por centro (art. 153-H LFT, cotejado el 07/12/2026). Aplicado en planes y programas v3.3 y v1.3, aprobados por el usuario el 07/12/2026.
- (06/12/2026, **decisión del usuario**; contradicción C4 de Axia Plataforma) **Aprobación interna sin firma** (reglas generales 4.13 de Axia Plataforma) para la DNC-1, el PPC-3, el PPC-4 operativo y el GC-5: botón «Aprobar» con usuario, fecha, hora y huella; cualquier usuario de RH con permiso de autorizar, incluso quien elaboró. El enterado de la persona en el GC-5 y la constancia del F-2 sin opinión siguen siendo firmas. Aplicado con Notas de Cerebro en la DNC (8), planes (12) y gestión de cursos (11).
- (06/12/2026, **decisión del usuario** en Axia RH) **PUESTO_DIRECCION_TECNICO con cuatro valores** (No · Dirección o administración · Técnico especializado · Profesional especializado): el tope de seis meses del art. 39-B aplica con Dirección o administración o Profesional especializado. Aplicado en planes y programas (Nota de Cerebro 12). **Aviso de privacidad:** el usuario decidió no agregar la mención de la remisión de la lista de constancias a la STPS (Nota de Cerebro 9 de constancias).
- (07/12/2026, **decisión del usuario**) **Revisión de la línea: «revisado y aprobado».** Con los puntos 22 a 24 del mapa resueltos, el usuario aprobó el estado de la línea Axia CYA: comisión v1.1, DNC v1.0, planes y programas v3.3 y v1.3, constancias y SIRCE v1.0, gestión de cursos v1.1 y expediente único v1.0, con sus Notas de Cerebro. Texto del aviso de la DNC de la NOM-035 para el cliente sin Axia CYA aprobado (encargo a Axia NOMs).
- (07/12/2026, **aprobada** por el usuario; propuesta del Cerebro; encargos de Axia Plataforma) **Plan anual de cumplimiento y conservación** (`especificaciones/Plan anual y conservación - Axia CYA.md`). Al plan anual entran ocho obligaciones con fuente legal: integrar la comisión, firmar el DC-1, primer plan por centro, plan sucesor, puestos sin cursos, constancias vencidas por curso, aviso del SIRCE y la DNC solo si la empresa no tiene Axia NOMs. Conservación: 15 filas; por omisión CMPCA_ANIOS_CONSERVACION (5 años, criterio); GC-5 y F-2 siguen a los documentos de la terminación de Axia RH; respuestas, evaluaciones y brechas de la DNC y la GC-6 se anonimizan al año. Cierra el pendiente de la tabla de conservación (sección 5).
- (07/12/2026) El Cerebro de Axia CYA integró el corte del expediente único (novena versión) y las nuevas versiones de la comisión (v1.1), planes y programas (v1.3) y gestión de cursos (v1.1); revisó los encargos atendidos por Axia RH, Axia Plataforma y Axia NOMs.
- (06/12/2026) El Cerebro de Axia CYA integró el corte de gestión de cursos del 06/12/2026 (sexta versión). Especificación en `especificaciones/` y resumen en `cortes/`; el modelo vive en el proyecto («Modelo - Gestión de cursos»).
- (06/12/2026) El Cerebro de Axia CYA integró el corte de constancias y SIRCE del 06/12/2026 (quinta versión). Copias en `cortes/` y `especificaciones/`.
- (14/12/2026, **decisión del usuario**) **Corridas 4 y 5: revisado y aprobado.** El usuario aprobó las respuestas de Axia CYA en `revision-corrida-4.md` (con la corrección de A4.5 de la corrida 5) y `revision-corrida-5.md` (mapa, puntos 27 y 28).
- (13/12/2026) **Revisión de la corrida 5.** Respuestas en `revision-corrida-5.md`. A4.4: cada comisión se vota por separado; el acta toma las personas electas de la fila de Capacitación del D-02 (encargo de Axia RH atendido). A4.5: solo se protege la A calculada (corrige la respuesta de la corrida 4). A4.22: sin cifras fijas en las cláusulas modelo del expediente. Provisionales hasta la revisión final del usuario.
- (09/12/2026) **Revisión de la corrida 4.** Respuestas del Cerebro al paquete 4 en `revision-corrida-4.md`, con una nota en cada especificación afectada. A4.25: la referencia de CYA-DNC en el plan anual es DNC_FECHA_TOPE (cierre de la última DNC + 24 meses, NOM-035, 8.2 i) 3); DNC_FECHA_SIGUIENTE es plazo interno. A4.27: salida «No aplica» distinta de «Cumplida». Los seis «Modelo» los sube el usuario a `modelos/` (N4.1). Provisionales hasta la revisión final del usuario.
- (06/12/2026) El Cerebro de Axia CYA integró el corte de la comisión del 06/12/2026. Copias en el repositorio: `cortes/` y `especificaciones/`.
- (27/11/2026) El Cerebro de Axia CYA asume este registro y el mapa. Copias en el conocimiento del proyecto («AXIA CYA - Registro de decisiones» y «AXIA CYA - Mapa»), con el mismo contenido que estos archivos.

---

## 5. Pendientes heredados

- [x] Confirmar que el SIRCE y el DC-1 quedan en Axia CYA. Confirmado el 02/12/2026 (sección 4).
- [x] Confirmar si las constancias DC-3 de la capacitación inicial se generan en esta línea. Resuelto el 02/12/2026: esta línea genera el expediente de la capacitación impartida (sección 3).
- [x] Verificar en la fuente oficial los arts. 39-A, 39-B, 153-D y 183 LFT y el capítulo de productividad, formación y capacitación. Hecho el 06/12/2026 (sección 3).
- [x] Confirmar que no haya un acuerdo de la STPS posterior a abril de 2025 que modifique los formatos DC-1, DC-2 o DC-3; verificar la eliminación del DC-4 y los plazos de DC-3 y SIRCE. Hecho el 06/12/2026 (sección 3). «Constancias y SIRCE» lo volvió a revisar el 06/12/2026 (sección 8).
- [x] ~~Buscar criterios judiciales sobre procedimientos internos autoimpuestos.~~ Descartado el 06/12/2026: la comisión se limita a sus funciones legales (Base 3) y las materias ajenas quedan fuera (Base 2).
- [x] Fijar valores por omisión de los parámetros de la comisión. Hecho el 06/12/2026, con el prefijo CMPCA_ (sección 2).
- [x] Normalizar términos y marcas en los documentos de la comisión. Hecho (modelo del 06/12/2026).
- [x] Corregir la referencia a la «Cláusula Cuarta» del contrato y retirar la dependencia del aviso de privacidad sobre SIRCE. Hecho: el modelo del 06/12/2026 ya no cita apartados del contrato.
- [x] (07/12/2026, resuelto en la tabla de conservación de Axia CYA, sección 4) Tabla de conservación de documentos: alinear CMPCA_ANIOS_CONSERVACION (5 por omisión) con la tabla transversal que prepara Axia RH; y la DNC (al menos un año, NOM-035, 10.4).

---

## 6. Diagnóstico de necesidades de capacitación (DNC)

Fuente: corte de la conversación «DNC» del 06/12/2026. **Aprobadas** por el usuario en la revisión final del «Modelo - DNC» (06/12/2026).

**Verificación normativa (06/12/2026, conversación «DNC»)**
- El Acuerdo STPS del 14/06/2013 no regula un «diagnóstico» ni tiene formato de DNC. Art. 10, fr. I: los planes y programas toman en cuenta las necesidades de todos los puestos y niveles; fr. III: planes específicos, comunes o sistema general. Art. 12: la Empresa conserva el DC-2, los objetivos y contenidos de los cursos y el procedimiento de selección. Art. 9: DC-2 dentro de 60 días hábiles desde el inicio de operaciones. Art. 7: la detección de necesidades no es función expresa de la comisión. El Cerebro confirmó el 06/12/2026 que el art. 153-E LFT tampoco se la atribuye (vigila, instrumenta, opera y mejora los programas; propone cambios; productividad).
- NOM-035-STPS-2018, 8.2 i): obligatorio, subincisos 1) a 3); aplica a todo centro (numeral 2); evidencias al menos un año (10.4).
- LFT, art. 425: el RIT se imprime, reparte y fija en lugares visibles. Capacitar sobre el RIT es medida estratégica, no obligación legal.

**Decisiones**
- **D1. Unidad.** Necesidades por puesto y brechas individuales; área y centro son filtros y totales.
- **D2. Periodicidad.** Una DNC por ciclo del plan, cerrada antes de iniciarlo y nunca más de 24 meses después de la anterior (tope en tabla normativa con vigencia). Necesidades por evento entre ciclos (DNC-5). La primera DNC se liga al plazo del DC-2.
- **D3. Fuentes.** Ninguna es indispensable: la DNC nunca se bloquea y hace constar las fuentes no disponibles. Perfil de puesto (o actividades principales, o captura de la jefatura), matriz de NOM, RIT, filosofía empresarial, políticas de Compliance, eventos, consulta a las personas trabajadoras (cuestionario que llega directo a cada persona; no se puede desactivar), jefaturas, evaluaciones registradas en el sistema y propuestas de la comisión.
- **D4. Comisión.** Revisa el resumen por puesto y hace observaciones en F-1 dentro de 10 días hábiles; la Empresa aprueba y responde cada observación con motivo; sin sesión en plazo, constancia de entrega oportuna. Es la participación que prevé la Base 3, numeral 1, del modelo de la comisión; la comisión no decide.
- **D5. Salida.** DNC-1 con método, fuentes, necesidades con origen, prioridad, personas y plazo, observaciones y aprobación.
- **D6. Capacitación inicial.** Su programa no espera a la DNC; la DNC verifica que exista. Para «Planes y programas»: el programa debe poder armarse sin perfil de puesto.
- **D7. Datos personales.** Resultados individuales: RH, la jefatura inmediata (de su equipo) y la propia persona. Comisión: números exactos por puesto, sin nombres. Ningún impreso con nombres ni datos individuales. Áreas y puestos pequeños se muestran por separado, con totales exactos (decisión del usuario; no se usa mínimo de agregación).
- **D8. Prefijo DNC_.**
- **R1. Tres niveles de análisis:** organización (DNC-0), puesto (mapa del puesto) y persona (brecha).
- **R2. Cuestionario por secciones** (A a J) armado con el mapa del puesto, con escala de dominio de cuatro niveles; la jefatura evalúa los mismos temas (DNC-3).
- **R3. Preguntas de conocimiento** sobre el RIT y las políticas, activables en configuración y desactivadas por omisión. En el RIT, la respuesta correcta sale de su configuración vigente.
- **R4. Datos de otras líneas** para el nivel organizacional (incidentes y NOM-035, faltas por tipo, bajas por causa), por encargo y sin nombres. Sin datos de denuncias (decisión del usuario): la DNC pregunta si la persona conoce el procedimiento de denuncias (sección D).
- **Cuestionario a la medida.** RH edita, agrega o desactiva preguntas y secciones por empresa, puesto, área o centro (DNC_CUESTIONARIO_PERSONALIZADO, versionado). No se desactivan la sección G ni el envío a cada persona (NOM-035, 8.2 i) 1 y 2); los temas de A, B y C se cambian en el mapa del puesto; cada pregunta agregada define qué respuesta genera necesidad y pasa por el aviso de datos sensibles. Módulos de preguntas de RH reutilizables.
- **Consulta.** Plazo de 15 o 30 días naturales (15 por omisión); solo por el software (notificación en el usuario y aviso por correo), sin papel; respuesta asistida por RH dentro del sistema para quien no tenga dispositivo.
- **Prioridad.** A para la capacitación que exija una política derivada de una obligación legal. Toda necesidad A o B termina en el plan o con justificación registrada; indicador en el tablero de RH; la DNC-1 informa cómo se atendió el diagnóstico anterior.
- **Expediente para inspección:** DNC-1, constancia de notificación por persona sin contenido, DNC-4 con el F-1 y DNC-5. La DNC-0, las respuestas y las evaluaciones son internas. Riesgo probatorio de no exhibir las respuestas: informado y asumido; no se vuelve a plantear.
- **NOM-035.** La DNC la hace Axia CYA; al cliente con Axia NOMs sin Axia CYA, aviso en Axia NOMs.
- **Conservación:** al menos un año (NOM-035, 10.4), alineado con la tabla transversal.
- **Teletrabajo:** según la matriz de Axia NOMs.
- **Valores técnicos:** DNC_MAX_PREGUNTAS 40 (aviso); DNC_EQUIPO_GRANDE 10; DNC_DISCREPANCIA_NIVELES 2; DNC_UMBRAL_PUESTO_PCT 50. Eliminadas: DNC_MINIMO_AGREGADO y DNC_DENUNCIAS_AGREGADAS.

**Detalles técnicos (decididos por el usuario el 06/12/2026)**
- Preguntas que RH agrega o edita: el sistema detecta palabras de temas sensibles y pide confirmar antes de guardar; no bloquea. La lista de palabras la administra Axia Plataforma.
- Firma de la DNC-1: cualquier usuario de RH aprueba por la Empresa; quien elabora y quien aprueba pueden ser la misma persona.
- Tiempo estimado del cuestionario: cálculo automático por persona, 20 segundos por pregunta de opción y 1 minuto por pregunta abierta, redondeado hacia arriba a múltiplos de 5 minutos.
- Valores falsos de la pregunta de valores (sección F): el sistema los propone de un banco propio y RH puede cambiarlos.

**Reglas de la especificación (aprobadas por el usuario el 06/12/2026, a propuesta del Cerebro)**
- La persona no ve en el sistema la evaluación que hizo su jefatura. Es dato personal suyo: si la pide en ejercicio de su derecho de acceso (LFPDPPP), se le entrega por el procedimiento que defina Axia Plataforma (encargo del 06/12/2026).
- Las respuestas, evaluaciones y brechas de la DNC no se exponen a los módulos de disciplina, terminación ni evaluación del desempeño.
- La jefatura ve la DNC-1 en solo lectura; los integrantes de la comisión, al aprobarse. La DNC-1 no lleva nombres.
- Las reglas operativas ⚑ de la especificación v1.0 quedan aprobadas como están.
- (06/12/2026, **aprobada** por el usuario; propuesta del Cerebro) **Capacitación externa declarada por la persona.** Si en la sección C del cuestionario la persona dice haber recibido una capacitación que no está en su historial, RH carga la constancia externa (CSI-2 o certificación); mientras no se cargue, la necesidad sigue abierta. Aplicada en la especificación de la DNC (Nota de Cerebro 6).

---

## 7. Planes y programas

Fuente: corte de la conversación «Planes y programas» del 06/12/2026 (novena versión). **Aprobadas** por el usuario en la revisión final del modelo v3.1.

**Verificación normativa (06/12/2026, conversación «Planes y programas»)**
- LFT (última reforma DOF 14-05-2026): 153-A (cinco párrafos), 153-B segundo párrafo, 153-D, 153-E fr. I, 153-F Bis, 153-H (60 días hábiles; requisitos I a V), 153-S, 39-B y 39-C; 153-O, 153-P y 153-R derogados.
- Acuerdo STPS del 14/06/2013: arts. 7 (fr. II a V), 9, 10 (fr. I a VIII), 11, 12 (fr. I a III) y 13. Formato DC-2 cotejado con el oficial (anverso y reverso); fecha del formato en el DOF: 14/06/2013 (el acuerdo de 2015 solo tocó DC-4 y DC-5; el de 2025 no tocó el DC-2).
- Jornada: el art. 153-A consultado ya es posterior a la reforma de la jornada; el modelo no fija horas. El efecto de la reducción a 40 horas se resuelve en gestión de cursos.

**Modificación del 06/12/2026 (E10) y aprobación del 07/12/2026:** la decisión 5 se aplica por plan; la empresa puede tener varios planes (General · Centro · Área · Tema), sin traslape de pares centro–área entre los planes General, Centro y Área. Modelo v3.3 y especificación v1.3 aprobados por el usuario el 07/12/2026.

**Decisiones**
1. **Común acuerdo, opción B.** El plan se acuerda en la comisión y consta en el F-1; firman la Empresa, la coordinación y la secretaría. Sin acuerdo, la Empresa emite el plan con constancia (Base 13). Riesgo frente al art. 153-A informado y asumido; no se vuelve a plantear.
2. **Sin comisión.** Se recomienda integrarla a toda empresa con más de 10 personas (CMPCA_PLANTILLA_RECOMENDADA = 10; sin bloqueo). Con sindicato y sin comisión, el sindicato firma con la Empresa. Sin sindicato ni comisión, firma la Empresa y lo notifica por el sistema con constancia de difusión.
3. **Capacitación inicial dentro del plan:** los PPC-3 vigentes van como Anexo B; uno nuevo rige desde su aprobación y entra al plan por PPC-4 informado a la comisión.
4. **Alta con capacitación inicial sin PPC-3:** aviso no bloqueante en Axia RH. Riesgo informado y asumido.
5. **Vigencia de 12 meses por omisión** (hasta 24); una etapa; solo modalidad específica en el PMV.
6. **DNC anual**, alineada con el plan anual (DNC_PERIODICIDAD_MESES = 12 por omisión; aplicado en la especificación de la DNC con Nota de Cerebro). Idea del usuario para el futuro: una serie anual de cuestionarios.
7. **Avisos de curso** por el sistema a las personas de los puestos destinatarios, con registro de lectura; sin documento impreso; se operan en gestión de cursos.
8. **Presupuesto:** dato interno; no se imprime.
9. **Plan sin DNC aprobada:** permitido, con constancia (I.5).
10. **Prefijo PPC_.**
11. **Modelos de referencia:** uno de 2021 como base operativa (tabla de cursos y calendario por puesto con Programado/Realizado) y otro de 2023 como esqueleto de requisitos.
12. **Criterios de selección por omisión:** NOM o ley sin vigencia (fijo); prioridad A; nuevo ingreso o cambio de puesto; menor antigüedad en el puesto.
13. **Valores técnicos:** PPC_AVISO_DIAS 5 días hábiles; PPC_ALERTA_DIAS 60 días naturales; PPC3_MARGEN_EVALUACION_DIAS 5 días hábiles; PPC_DC2_VARIACION_PCT 20 %.
14. **Hallazgos particulares del acta de inspección:** no se trasladan a los modelos (se retiró el aviso sobre bonos fuera de nómina).
15. **Comisión que no sesiona y sindicato que no firma:** no se regulan en el modelo; el acompañamiento de Axia CYA asegura que la comisión sesione y que el sindicato firme. El sistema exige el F-1 o la firma del sindicato para aprobar el plan y, vencido PPC_COMISION_DIAS sin F-1, alerta a RH, a la coordinación y al equipo de acompañamiento de Axia. **Aplicada en el modelo v3.2 y la especificación v1.2, aprobados por el usuario el 06/12/2026, con dos reglas nuevas: el botón de aprobación con constancia solo se habilita si hay registro de lectura de la entrega o acuse físico cargado, y el sistema propone después en la comisión el punto «Revisión del plan aprobado con constancia».** **Precisada por el usuario el 06/12/2026 (mapa, punto 17):** lo que importa es que el plan exista aunque la comisión no sesione o el sindicato no firme. Se mantiene el F-1 o la firma como camino normal y la alerta al equipo de acompañamiento; vencido PPC_PLAZO_CONSTANCIA_DIAS (20 días hábiles desde la entrega del proyecto, por omisión) sin F-1 ligado o sin firma del sindicato, RH puede aprobar el plan por la Empresa con una constancia de solicitud oportuna. La variante de texto la redacta la conversación «Planes y programas».

**Precisiones del Cerebro (06/12/2026)**
- El tope de seis meses del art. 39-B se lee de PUESTO_DIRECCION_TECNICO, que ya existe en Axia RH; se elimina PPC3_PUESTO_TOPE_SEIS_MESES.
- El fin del periodo de capacitación inicial se lee de PERIODO_FIN.
- (06/12/2026, **aprobada** por el usuario) Las reglas ⚑ de la especificación v1.1 quedan aprobadas como están.

---

## 8. Constancias y SIRCE

Fuente: corte de la conversación «Constancias y SIRCE» del 06/12/2026 (quinta versión). **Aprobadas** por el usuario en la revisión final del modelo v1.0.

**Verificación normativa (06/12/2026, conversación «Constancias y SIRCE»)**
- LFT (última reforma DOF 14-05-2026): arts. 153-T, 153-U y 153-V (la constancia acredita haber llevado y aprobado un curso; cierra el «por verificar» de la sección 3).
- Acuerdo STPS del 14/06/2013: arts. 7, 8 (DC-1: se conserva y se exhibe si se requiere; no se presenta), 24 (fr. II: con más de 50 personas autentifica la comisión; con 50 o menos, la Empresa, y se omite la firma del representante de las personas trabajadoras), 25 (logotipos), 26 (lista: 60 días hábiles por cada año del plan y al finalizarlo; imagen de la constancia al menos por el último año) y 27 (reformado el 16/11/2017). DC-1 y DC-3 cotejados con los formatos oficiales. Guía y plantilla de carga del SIRCE aportadas por el usuario (21 columnas, A a U; catálogos).

**Decisiones**
- **C1-A. Autentificación.** Comisión con más de 50 personas a la fecha de término del curso; con 50 o menos, la Empresa por su representante legal, aunque exista comisión (integrada, por ejemplo, por MOD_PRUEBA). Resuelve la contradicción 6 del mapa. (07/12/2026, decisión del usuario en la conversación de la comisión; sustituye «la Base 15 queda como está») La Base 15 se imprime siempre, sin condición por PLANTILLA_NUM, con las dos reglas y remisión al art. 24, fr. II, del Acuerdo sin fijar la cifra.
- **C2.** Contrato de datos del curso cerrado (modelo, 0.2): lo debe entregar gestión de cursos; no hay captura manual.
- **C3.** Entrega por el sistema por omisión, con registro de lectura (CSI-1); impresa con acuse como alternativa.
- **C4.** Solicitud oportuna de autentificación (CSI-6) cuando vence el plazo de 20 días hábiles con firmas pendientes.
- **C5.** Las constancias no se editan: se reexpiden con folio nuevo y la anterior se anula y se conserva.
- **C6.** El sistema no envía nada a la STPS: genera el archivo de carga y RH presenta el aviso en el SIRCE y carga el acuse (CSI-5).
- **C7.** Revisión de la relación de constancias por la comisión (CSI-4) antes del aviso (SIRCE_REVISION_DIAS, 15 por omisión); nunca bloquea el aviso.
- **C8 y C9.** Constancia del agente externo con cotejo (CSI-2) y negativa del art. 153-U con documento o examen de suficiencia (CSI-3).
- **C10.** DC-1 generado al cargar el DOC-2 firmado y en cada renovación; lo firma la Empresa y se conserva.
- **R1 a R9.** Reglas de llenado: plantilla a la fecha de término (R1); ocupación del catálogo del SIRCE vigente a esa fecha (R2); entidad y municipio del centro de la persona (R3); diferencias del agente justificadas por escrito (R4); DC-3 por examen con la fecha del examen (R5); coordinación y secretaría ven la lista sin CURP (R6); registro patronal del centro principal en el DC-1 (R7); integrantes con suplentes (R8); ocupación propuesta por el sistema y confirmada una vez por puesto, y escolaridad capturada por la persona (R9).
- **REPSE.** La persona que trabaja en la instalación de un cliente se reporta con el centro de la Empresa que tiene el registro patronal asignado a esa instalación. Con el diccionario v1.3 de Axia RH, ese centro es su CT_DOMICILIO (Nota de Cerebro de la especificación).

**Precisiones del Cerebro (06/12/2026)**
- PLANTILLA_NUM ya es una función por fecha de corte en el diccionario único: no hace falta encargo ni sustituto.
- El correo de la Empresa para el DC-1 ya está pedido a Axia RH con los datos del DC-2. La mención de la remisión a la STPS va en el aviso de privacidad para personas trabajadoras (encargo a Axia RH).
- (06/12/2026, **aprobadas** por el usuario; propuesta del Cerebro) **Reglas ⚑ con efecto jurídico de la especificación v1.0** (mapa, punto 19): (a) con más de 50 personas y sin comisión integrada, la constancia queda detenida en autentificación y no se cambia a la Empresa (art. 24, fr. II, del Acuerdo); la alerta y el CSI-6 dejan constancia de que la Empresa gestionó las firmas. (b) En la entrega por el sistema, la fecha de entrega es la de publicación con aviso en el usuario y por correo; la lectura queda como evidencia adicional (art. 153-V LFT).
- (06/12/2026, **aprobadas** por el usuario) Las reglas ⚑ operativas de la especificación v1.0 quedan aprobadas como están (mapa, punto 19).

---

## 9. Gestión de cursos

Fuente: corte de la conversación «Gestión de cursos» del 06/12/2026 (sexta versión). **Aprobadas** por el usuario en la revisión final del modelo v1.0.

**Verificación normativa (06/12/2026, conversación «Gestión de cursos»)**
- LFT (última reforma DOF 14-05-2026): arts. 39-B (competencia a juicio de la Empresa, con la opinión de la Comisión y la naturaleza del puesto), 153-A (tercer párrafo: agentes, instructores independientes y su personal docente autorizados y registrados; quinto párrafo: capacitación dentro de la jornada, salvo convenio o actividad distinta), 153-D, 153-G, 153-U y 153-V.
- Jornada: reforma constitucional (DOF 03/03/2026) y reforma a la LFT (DOF 01/05/2026): 48 horas en 2026, 46 en 2027, 44 en 2028, 42 en 2029 y 40 en 2030.
- Acuerdo de simplificación de mayo de 2026: sección 3.

**Decisiones**
- **G1. Tipos de curso.** Cada curso del plan es independiente, con su evidencia y una DC-3 por curso aprobado. La capacitación inicial es un solo curso (el PPC-3 vigente del puesto, con sus temas como unidades) y lleva una sola DC-3 al final, solo si la persona acredita competencia.
- **G2.** En la capacitación inicial, la evaluación final es la evaluación de competencia del art. 39-B y decide la única DC-3. El expediente (GC-5) reúne los temas impartidos con su evidencia y la evaluación final; es el EXPEDIENTE_CAPACITACION del F-2 y la CAPACITACION_EVIDENCIA de Axia RH.
- **G3. Evaluación final de la capacitación inicial: un solo registro**, en Axia CYA (GC-5) o en el módulo 4 de Axia RH (EVAL_FECHA, EVAL_RESUMEN); la otra línea lo lee y no crea otro. Resuelve la relación con la evaluación final que estaba por definir (mapa, dependencias).
- **G4. Incidencias a Axia RH:** solo la falta injustificada a una sesión y el curso asincrónico no concluido en su ventana (con la regla de excusa: incapacidad, o vacaciones o permiso registrados después de la inscripción). No pasan evaluaciones ni resultados, salvo el de la capacitación inicial. Axia RH decide la consecuencia conforme al RIT.
- **G5. Capacitación fuera de la jornada:** se permite, sin convenio y sin validación contra la jornada. Riesgo explicado una vez (art. 153-A, quinto párrafo; art. 58; límite semanal decreciente); decisión del usuario, no se vuelve a plantear.
- **G6. Cursos asincrónicos** («En línea asincrónica», clave del SIRCE En línea), con ventana, reporte de la plataforma por persona y tutor en línea, impartidos en la plataforma del agente o de la Empresa.
- **G7.** La emisión automática en cursos en línea corresponde al módulo futuro de cursos en la plataforma.
- **G8.** PPC3_HORAS_TOTAL se redondea al entero superior en el curso de capacitación inicial, con aviso a RH. Riesgo explicado una vez; decisión del usuario.
- **G9.** Los temas de un curso no se editan: se da de baja y se da de alta otro.
- **Reglas aprobadas:** instructor de la DC-3 de capacitación inicial = PPC3_RESPONSABLE_PUESTO; GC_CIERRE_PLAZO_DIAS 5; GC_CORTE_ASINC_DIAS 10; GC_ASISTENCIA_MIN_PCT 80 (desactivable).
- **Consecuencia del art. 153-A, tercer párrafo:** el curso con agente externo no se cierra si el instructor no está en la plantilla registrada del agente.

**Precisiones del Cerebro (06/12/2026)**
- F-5, apartado 4: gestión de cursos escribe CURSO_N, AGENTE_N, HORAS_N y APROBADAS_N; constancias, ENTREGA_OPORTUNA_N.
- El contrato de datos del curso cerrado admite fechas de inicio y término por persona (asincrónico y capacitación inicial); constancias calcula por persona plazo, plantilla y periodo del SIRCE.
- La DNC-5 por cambio de puesto la calcula la DNC con el historial de gestión de cursos; la de vencimiento la propone gestión de cursos como evento nuevo de la DNC.
- G8 se mantiene: no se exige en el PPC-3 que las horas sean enteras.
- (06/12/2026, **decisión del usuario**) **Textos del plan frente a G5** (mapa, punto 20): I.8 del PPC-1 y la sección 5 del PPC-3 se quedan como están (dentro de la jornada, art. 153-A). G5 es una permisión del sistema, no una política escrita.
- (06/12/2026, **aprobada** por el usuario; propuesta del Cerebro) **Faltas a una sesión** (mapa, punto 21 a): la incidencia «Falta a curso de capacitación» no sale el mismo día, sino al cerrar el grupo o el corte; antes, RH o el instructor puede marcar la falta como justificada con motivo y evidencia (por ejemplo, comisión de trabajo, cita médica o permiso no capturado). Sin marca ni incidencia de Axia RH que la cubra, se envía como injustificada.
- (06/12/2026, **aprobadas** por el usuario) Las demás reglas ⚑ de la especificación v1.0 quedan aprobadas como están.
- (07/12/2026, **decisión del usuario**) **G10. Todas las modalidades.** El módulo contempla por igual presencial, en línea sincrónica, en línea asincrónica y mixta (sesiones más unidades asincrónicas con su ventana; se aprueba con asistencia mínima en sesiones, todas las unidades concluidas y el criterio; se cierra por grupo; DC-3 de la primera a la última actividad de la persona). Vencimientos: primero un grupo ya programado de cualquier modalidad, luego uno asincrónico nuevo, luego uno nuevo de otra modalidad y, sin curso, la DNC-5. Modelo v1.1 y especificación v1.1; reglas ⚑ nuevas aprobadas por el usuario el 07/12/2026 (mapa, punto 22).

---

## 10. Expediente único para inspección

Fuente: corte de la conversación «Expediente único para inspección» del 06/12/2026 (novena versión). **Aprobadas** por el usuario el 06/12/2026 (modelo v1.0 y reglas operativas de la especificación v1.0).

**Verificación normativa**
- Art. 153-J LFT cotejado (última reforma de la ley DOF 14-05-2026; artículo sin cambio desde el DOF 30-11-2012): redacción impersonal («se elaborarán programas»); no hay obligación expresa de que cada empresa tenga un programa para elevar la productividad. Ese programa queda fuera de la línea (decisión del usuario del 06/12/2026).
- Plazo para observaciones y pruebas después de la visita: 5 días hábiles (art. 68 LFPA y art. 35 RGITAS, según el acta), contados desde el día hábil siguiente a la llegada de la inspección (confirmado por el usuario). Va en la tabla normativa con los días inhábiles de la autoridad.

**Decisiones**
- **E1. Dos salidas:** autodiagnóstico interno (Cuenta · No cuenta · No aplica, con motivo y faltante) y expediente exhibible con índice neutro, sin calificación ni datos informativos.
- **E2. Rubro 9:** fuera de la línea; sin calificación, con nota del fundamento; en el exhibible, sección «Productividad» solo con remisiones.
- **E3. Rubros de otras líneas:** rubro 6 con datos de Axia RH; rubros 1 a 3 y 5 solo en el autodiagnóstico, como «fuera de Axia CYA».
- **E4. Alcance:** por centro; corte el día de la generación; ejecución de los últimos 12 meses; documentos vigentes siempre; avisos del SIRCE de periodos vencidos.
- **E5. Formato:** índice, un PDF por sección y «todo en uno»; DC-3 agrupadas por curso; generación en segundos.
- **E6. Variante Comisión:** sin CURP, sin imágenes de DC-3, sin GC-3, GC-4, GC-5, F-2 ni GC-7; GC-5 y F-2 a demanda.
- **E7. Un documento, un lugar:** DC-1 en la sección de la Comisión; F-3 vigente en la de constancias.
- **E8. Modo visita:** expediente por persona entrevistada (EXP-4); emisiones con folio, fecha de corte y huella.
- **E9. Rubro 8 d):** organigrama contra programas; la DNC fuera del exhibible.
- **E10. Varios programas por empresa** (sección 4).
- **E11. DC-3 en el exhibible:** folio y fecha de término, sin fecha de entrega.
- **E12. Reglas de calificación** del autodiagnóstico (modelo, 0.6).
- **E13. Plazo para observaciones:** cinco días hábiles de la autoridad desde el día hábil siguiente a la llegada; alertas al registrar, a la mitad y el día hábil anterior; el acceso de la coordinación y la secretaría dura hasta la fecha límite.
- **Propuestas 1 a 7 del modelo y E14 (reglas operativas de la especificación):** aprobadas.

**Aplicación en otros documentos (corte, sección 4)**
- Comisión (efectos 1 y 2): aplicados por la conversación de la comisión en su v1.1.
- Planes y programas (efecto 5, E10): aplicado en v3.3 y v1.3, aprobados el 07/12/2026.
- Gestión de cursos (efecto 3), constancias (efectos 4 y 6) y DNC (efecto 7): aplicados por el Cerebro con Notas de Cerebro.
- Encargos a Axia RH y Axia Plataforma: mensaje adicional del 07/12/2026.

---

## 11. Capacitaciones que piden otras líneas

Fuente: encargos de Axia Compliance (13/12/2026 a 18/12/2026) y de Axia REPSE (16/12/2026). El usuario autorizó atenderlos el 19/12/2026. Documento: `especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md`.

**Verificación normativa**
- Disposiciones de la STPS sobre el registro electrónico de la jornada (DOF, nota 5807804; firmadas el 08/12/2026 y publicadas el 16/12/2026): la Décima Primera, fr. III, obliga a capacitar a todas las personas trabajadoras en el uso del sistema (registrar, generar incidencias, consultar). Vigentes desde el 1/01/2027; exigibilidad escalonada por tamaño (transitorio segundo). Leído en el DOF el 19/12/2026.
- Protocolo de Inspección de septiembre de 2025 (constancias acordes a la actividad), citado por Axia REPSE: no verificado por Axia CYA.

**Decisiones** (provisionales; las marcadas como propuesta esperan aprobación, mapa, punto 29)
- **K1. Catálogo POLCAP** con identificador estable, como CAP_ID de Axia NOMs; contenido de Axia Compliance; vigencia, aprobación y prioridad de Axia CYA. Provisional.
- **K2. Sin módulo nuevo:** las capacitaciones de políticas usan la DNC, planes y programas, gestión de cursos y constancias; tres eventos nuevos en la DNC-5. Provisional.
- **K3. Versión nueva del curso** solo si cambian los apartados que fija Axia Compliance por fila. Provisional.
- **K4. Entrega a Axia Compliance:** por persona y POLCAP_ID, solo fecha de la última constancia, estado de vigencia y versión. Provisional.
- **K5. Prioridad:** regla §7.4 de la DNC; RJ-1 es A solo si la empresa ya está obligada al registro electrónico o lo opera; TI-1 es B. Provisional.
- **K6. Reglas operativas, ajustes a filas y preguntas de comprobación** de Axia CYA: **aprobadas** por el usuario el 19/12/2026 (grupo en 10 días hábiles para «antes de actuar»; 80 % de aciertos y 2 reintentos; CP-2 al ingreso, EM-2 sin vencimiento, AN-2 al ocupar el puesto expuesto; preguntas de la sección 4, sujetas a validación de Axia Compliance).
- **K7. Axia REPSE:** GC_REPSE_ACTIVIDADES opcional por curso, no impreso en la DC-3; consulta por actividad. **Decisión del usuario** del 19/12/2026: se conserva.
- **K10. TI-2** (módulo para quien autoriza o ejecuta revisiones): se ofrece al designarse, pero no es obligatorio ni bloquea la revisión; prioridad B. **Decisión del usuario** del 19/12/2026.
- **K9. Jefaturas y Recursos Humanos** como destinatarios: los define cada empresa por puesto (POLCAP_PUESTOS_JEFATURA y POLCAP_PUESTOS_RH), con sugerencia del sistema. **Decisión del usuario** del 19/12/2026.
- **K8. EXP-3 ↔ COMPLIANCE_TA_REGISTRO:** enlace y precarga; Axia CYA no lee la casilla del pago. Provisional.
- **K11. Catálogo POLCAP v1.1** (21/12/2026): integra las respuestas de Axia Compliance, Axia Plataforma y Axia RH. Eventos COMPLIANCE_EVENTO_FUNCION_INICIO, COMPLIANCE_EVENTO_FUNCION_FIN (cierra la necesidad abierta con «La persona dejó la función») y COMPLIANCE_EVENTO_HIBRIDO_INICIO; apartados de versión nueva de CP, CI y RJ; preguntas validadas por Axia Compliance con sus ajustes. HJ-2 se divide en HJ-2C (días en casa) y HJ-2F (horario flexible). Provisional.
- **K12. Persona investigadora designada** (decisión Y1 del usuario en Axia Compliance, 19/12/2026): no genera evento a Axia CYA; RH captura a las candidatas de CP-3 a mano y Axia Compliance valida POLCAP_VIGENCIA_ESTADO al designarla. Aprobada.
- **K13. Rubros 2 y 3 del expediente único** (encargo de Axia REPSE del 19/12/2026, contradicción C3): son de Axia REPSE. Con Axia REPSE contratada, el autodiagnóstico los calcula con REPSE_PREPARACION (rubro 2: indicadores 10, 15, 16 y 17; rubro 3: 4 y 14; «Manifestación» cuenta como «No cuenta» con motivo) y el exhibible puede insertar la variante 3 del expediente de Axia REPSE. Provisional.
- **K14. COMP-EM v1.1 y COMP-RJ v1.1** (22/12/2026): sin curso nuevo por la prueba diaria de alcohol (decisión del usuario del 21/12/2026); la pregunta 2 de EM-1 la menciona con condición; COMPLIANCE_RJ_APARTADOS_CAMBIADOS confirmado. Provisional.
- **K15. RJ-1 por centro** (22/12/2026; decisión del usuario en Axia RH: el tamaño para el registro electrónico se cuenta por centro de trabajo): prioridad A para las personas de un centro ya obligado o si la Empresa opera un sistema electrónico; B en los demás. Aprobada.
- **K16. Área de Capacitación del autodiagnóstico conjunto** (22/12/2026): **aprobada por el usuario con F-6**: el expediente de la capacitación impartida durante la capacitación inicial (peso 2, no evidente). El usuario pidió que Axia CYA la incorporara en la especificación de Axia RH, que quedó en la v1.2. Es una excepción para este cambio a la regla de no modificar axia-rh/.
- **K17. LFT 994 fr. IV** (multa de capacitación por incumplir el art. 132 fr. XV): confirmado por el usuario en la fuente oficial el 22/12/2026; Axia RH lo cotejó el mismo día en el texto de la Cámara de Diputados (autodiagnóstico RH y CYA, sección 10).
- **K18. Catálogo POLCAP v1.4** (23/12/2026): filas VS-1, PF-1 a PF-3, VH-1, VH-2, PA-1, TF-1, IN-1 e IN-2 (encargos CYA-7 a CYA-23 de Axia Compliance). Forma «Guía» (POLCAP_FORMA): lectura confirmada, sin evaluación ni DC-3. La Empresa que cambia su política ve una nota propia en el curso (POLCAP_NOTA_EMPRESA) y se suspenden las preguntas del apartado; la vigencia de TI-1 se lee de COMPLIANCE_TIC_AJUSTES. Provisional.
- **K19. IN-1 anual** (personas investigadoras internas): **decisión del usuario** del 23/12/2026 («certificación anual»), en lugar de los dos años que proponía Axia Compliance.
- **K20. TF-1 en fila propia:** **decisión del usuario** del 23/12/2026. El contenido de trabajo flexible para jefaturas no va en HJ-1, que queda solo para trabajo híbrido; HJ-2F pasa a COMP-TF.
- **K21. Diagrama y documentos de referencia** (CYA-23): los documentos generales de Axia CYA los agregan en su siguiente versión, con la revisión del usuario, empezando por las Bases de la comisión mixta (**aprobado por el usuario** el 23/12/2026; mapa, punto 31).
- **K23. Apéndices de las Bases** (25/12/2026; modelo y especificación de la comisión v1.2): Apéndice 1, diagrama en dos partes (sesiones y acuerdos; opinión de la Base 14), y Apéndice 2, documentos de referencia. **Aprobados por el usuario** el 25/12/2026 (tarjeta, «Sí, aprobar y fusionar»; PR 187). El texto de las Bases no cambia. Se llaman «Apéndice» porque las Bases ya son el Anexo Único del acta. Las Comisiones ya instaladas no firman de nuevo; los reciben en su siguiente renovación o reforma. Es una excepción a la base común, que excluye las actas «con sus estatutos o bases» (encargo a Axia RH de la misma fecha).
- **K24. Documentos de referencia del plan y de la DNC** (25/12/2026; modelos v3.4 y v2.1, especificaciones v1.4 y v1.1): el PPC-1 y la DNC-1 llevan un apéndice con la tabla. **Aprobados por el usuario** el 25/12/2026 (tarjeta, «Sí, aprobar y fusionar»; PR 192). Sin diagrama: el plan fija reglas y programas, y ya tiene calendario; la DNC-1 es un informe. Un cambio solo en la lista no genera PPC-4 ni otra aprobación. Los demás documentos de la línea son formatos, actas, constancias, documentos individuales o expedientes y no llevan anexos. Con esto queda aplicado CYA-23.
- **K22. Catálogo POLCAP v1.5** (23/12/2026; CYA-24 a CYA-27 de Axia Compliance): preguntas de PF-1, PF-2, VH-1, PA-1, TF-1, IN-1 e IN-2 y cambios a CI-1, aprobadas por el usuario en Axia Compliance, se cargan desde su corte sin copiarse; opciones en orden aleatorio; apartados de VH por clave del modelo; IN-1 se revisa al designar; exclusiones y vencimientos no publican fin de función. Provisional.

---

## 12. Formato de los documentos

- **T1. Cuerpo del texto justificado** (23/12/2026). En todos los documentos que genera Axia CYA, los párrafos, bases, numerales, incisos y listas van justificados; los títulos y subtítulos conservan su alineación. **Decisión del usuario** del 23/12/2026.
- **T2. Alcance de T1** (23/12/2026, criterio del Cerebro). Las tablas y los bloques de firma conservan su alineación, porque justificar celdas angostas separa demasiado las palabras. El DC-1, el DC-2 y la DC-3 conservan el formato oficial de la STPS. Los documentos que se insertan en el expediente único no se modifican. Provisional.
- Aplicado en las seis especificaciones (regla de formato, caso de prueba y Nota de Cerebro) y en las convenciones de los seis modelos. La regla general de la plataforma (reglas de pantallas y documentos, 1.2) no menciona la alineación: encargo a Axia Plataforma de la misma fecha.
- **K23. Catálogo POLCAP v1.6** (25/12/2026; CYA-28 de Axia Compliance): contenido y tres preguntas de AN-1 y AN-2 según COMP-CE v1.2 y COMP-AN v1.3; versión nueva de los dos cursos, que absorbe el ajuste de CYA-22. Provisional.
- **K24. Catálogo POLCAP v1.7** (27/12/2026; CYA-29 a CYA-35, CYA-37, CYA-38 y CYA-40 de Axia Compliance): contenido de las revisiones finales, una sola versión nueva por curso, preguntas ajustadas (EM-2, RJ-2, HJ-1, VH-1), PF-1 antes de conducir y excepción de repetición por versión (POLCAP_EXCEPCION_VERSION; primer caso: CP-1 y CP-2 con COMP-CD v1.5). Provisional.
