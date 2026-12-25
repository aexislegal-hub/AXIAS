# Modelo - Planes y programas de capacitación, adiestramiento y productividad

Línea: Axia CYA (módulo 4, Planes y programas). Versión 3.4 del 25/12/2026 · **v3.2 aprobada por el usuario el 06/12/2026 y v3.3 (decisión E10 del expediente único, varios planes por empresa), el 07/12/2026. La v3.4 agrega el apéndice de documentos de referencia, aprobado por el usuario el 25/12/2026.** Fuente de decisiones: «Corte - Planes y programas» (07/12/2026, duodécima versión). Especificación para programación: «Especificación - Planes y programas» v1.3 (07/12/2026).

**Cambios de la versión 2:** (1) el usuario aprobó la firma del sindicato cuando no hay Comisión, el orden por omisión de los criterios de selección y los valores técnicos; (2) DC-2 cotejado con el formato oficial, anverso y reverso; (3) apartado de productividad obligatorio (Acuerdo STPS, arts. 10, fr. VII, y 12, fr. III); (4) cursos de proveedores de bienes o servicios, de instructores extranjeros o en el extranjero (Acuerdo STPS, art. 10, fr. VIII).

**Cambios de la versión 3 (encargo 10 del mapa: cotejo con el rubro 8 de «Referencia - Inspección en capacitación»):** (1) normas técnicas de competencia laboral en I.4 y en cada curso (art. 153-H, fr. V, LFT; Acuerdo STPS, art. 10, fr. VI); (2) plan anterior en la carátula y aviso de continuidad entre planes, para acreditar la oportunidad del plan; (3) autodiagnóstico del rubro 8 para el expediente único.

**Cambios de la versión 3.1 (decisión del usuario, 06/12/2026):** se retira la nota sobre incentivos de productividad y nómina, porque respondía a un hallazgo particular de la empresa del acta y no a un requisito del plan; se confirma la fecha de publicación del DC-2 en el DOF.

**Cambios de la versión 3.2 (decisión 15 precisada por el usuario, 06/12/2026):** el plan existe aunque la Comisión no sesione o el sindicato no firme. Variantes de I.1 «sin sesión» y «sin firma», constancia de solicitud oportuna, firmas condicionadas al resultado y variante equivalente en el PPC-4.

**Cambios de la versión 3.3 (decisión E10 del usuario en el expediente único, 06/12/2026; modifica la decisión 5):** la Empresa puede tener varios planes vigentes, por centro, por área o por tema, cada uno con su vigencia, etapas, vía del acuerdo y DC-2. Se agregan el alcance del plan (carátula, título e I.4), la remisión a los demás planes, la cobertura de todos los puestos entre planes (validación 12) y el plazo del primer plan por centro; el Anexo B y el apartado I.11 no van en los planes por tema.

**Cambios de la versión 3.4 (encargo CYA-23; registro, K21):** apéndice «Documentos de referencia» al final del PPC-1. El texto del plan no cambia. **Impacto en el sistema:** ninguna variable nueva; PPC_DNC_FOLIO y PPC_VIA_ACUERDO activan además un renglón cada una.

Convenciones: variables en MAYÚSCULAS_CON_GUION_BAJO y, dentro del texto, entre llaves dobles: {{VARIABLE}}. Texto condicional: [SI condición] … [FIN SI]. Las marcas, las notas de sistema y las notas de uso nunca se imprimen. «la Empresa»; «las personas trabajadoras» en los documentos colectivos y «la Persona Trabajadora» en la copia individual del PPC-3; denominación legal de la Comisión. Sin marca del sistema. Arial 12; carta. La Parte II y el Anexo A del PPC-1 se imprimen en orientación horizontal. Cuerpo del texto justificado; títulos, subtítulos, tablas y bloques de firma conservan su alineación. El DC-2 conserva el formato oficial.

---

## 0. Notas para el sistema (no se imprimen)

**Documentos del modelo**

| Núm. | Documento | Se genera cuando |
|---|---|---|
| PPC-1 | Plan y programas de capacitación, adiestramiento y productividad, con Anexo A (calendario por puesto) y Anexo B (programas de capacitación inicial vigentes) | Uno por alcance y periodo de vigencia; la Empresa puede tener varios vigentes a la vez (alcance, abajo) |
| DC-2 | Formato oficial «Elaboración del plan y programas de capacitación, adiestramiento y productividad» | Con cada PPC-1 aprobado |
| PPC-3 | Programa de capacitación inicial del puesto; copia individual con acuse | Por puesto, antes de la primera alta con capacitación inicial; la copia individual, en cada alta con PRUEBA_OPCION = Capacitación inicial |
| PPC-4 | Modificación del plan | Por evento (sección 4) |

**Alcance del plan (PPC_ALCANCE; decisión E10)**

| Alcance | Comprende | Cobertura de puestos (art. 153-H, fr. II) | Anexo B e I.11 |
|---|---|---|---|
| General (por omisión) | Todos los centros de la Empresa y todos sus puestos | Todos los puestos con personas activas en los centros (validación 1) | Sí, con MOD_PRUEBA = Sí |
| Centro | Uno o varios centros (PPC_ALCANCE_CENTROS) y todos sus puestos | Todos los puestos de esos centros (validación 1) | Sí, con MOD_PRUEBA = Sí |
| Área | Una o varias áreas (PPC_ALCANCE_AREAS) de uno o varios centros | Todos los puestos de esas áreas en esos centros (validación 1) | Sí, con MOD_PRUEBA = Sí |
| Tema | Una materia de capacitación (PPC_ALCANCE_TEMA; por ejemplo, la que exigen las normas de seguridad y salud) para los puestos destinatarios de sus cursos, en uno o varios centros | Solo los puestos destinatarios; la cobertura de los demás la dan otros planes (validación 12) | No |

- Los planes General, Centro y Área no se traslapan: un mismo centro y área solo puede estar en uno de ellos a la vez ⚑. Los planes por tema pueden coexistir con cualquiera.
- Cada plan tiene su folio, vigencia, etapas, vía del acuerdo, firmas, DC-2, PPC-4 y calendario, y se aprueba por separado.
- Entre todos los planes vigentes, todo puesto con personas activas en cada centro debe estar en al menos un plan (validación 12; alerta «Puesto sin curso en un programa vigente»).
- La DNC sigue siendo una por ciclo para toda la Empresa; cada necesidad se programa o se justifica en un solo plan.

**Vía del acuerdo (PPC_VIA_ACUERDO, calculada al generar el PPC-1 y cada PPC-4 sustantivo)**

| Condición | Vía | Quién firma el PPC-1 además de la Empresa |
|---|---|---|
| Comisión en estado Instalada o En renovación | Comisión | Coordinación y secretaría de la Comisión; el acuerdo consta en el F-1 |
| Sin Comisión y SINDICATO = Sí | Sindicato | Representación del sindicato |
| Sin Comisión y SINDICATO = No | Empresa | Nadie más; el plan se notifica a las personas trabajadoras por el sistema |

**Resultado del acuerdo (PPC_ACUERDO).** Vía Comisión: Sí (F-1 con acuerdo) · No (F-1 con el asunto sin acuerdo) · Sin sesión (vencido PPC_PLAZO_CONSTANCIA_DIAS sin F-1 ligado, o con F-1 de sesión sin quórum). Vía Sindicato: Sí (plan firmado por el sindicato) · Sin firma (vencido PPC_PLAZO_CONSTANCIA_DIAS sin el plan firmado). Con No, Sin sesión o Sin firma, firma solo la Empresa. El plazo se cuenta en días hábiles desde la entrega del proyecto (PPC_CONSTANCIA_FECHA_ENTREGA). Mientras corre, el sistema alerta a RH, a la coordinación y al equipo de acompañamiento de Axia para que la sesión o la firma ocurran (decisión 15).

**Recomendación de la Comisión (decisión del usuario, 06/12/2026).** Si PLANTILLA_NUM > CMPCA_PLANTILLA_RECOMENDADA (10 por omisión) y no hay Comisión, el sistema muestra al generar el plan: «Le recomendamos integrar la Comisión Mixta de Capacitación, Adiestramiento y Productividad. Con ella, el plan se acuerda con la representación de las personas trabajadoras y la Empresa cuenta con su opinión en los periodos de prueba y de capacitación inicial.» No bloquea. Con 10 personas o menos no se muestra. La integración voluntaria entre 11 y 50 personas sin MOD_PRUEBA se pide al Cerebro (el modelo de la Comisión hoy solo se activa con más de 50 personas o MOD_PRUEBA = Sí).

**Plazos y alertas**

- **Primer plan, por centro:** CENTRO_INICIO_OPERACIONES de cada centro + el plazo de la tabla normativa (hoy 60 días hábiles; el art. 153-H LFT cuenta el plazo desde que inician las operaciones en el centro de trabajo; art. 9 del Acuerdo STPS). Se cumple con un plan General, Centro o Área aprobado que comprenda el centro. Si la empresa ya opera sin plan al contratar Axia CYA, alerta inmediata «Plan fuera de plazo», semanal hasta que se apruebe.
- **Siguiente plan:** debe aprobarse antes de PPC_FECHA_FIN y su PPC_FECHA_INICIO debe ser el día siguiente al PPC_FECHA_FIN del plan anterior del mismo centro y área (validación 10). Alerta PPC_ALERTA_DIAS días naturales antes, semanal. La DNC del siguiente periodo debe estar aprobada antes; si no, el plan se genera con la constancia de la sección I.5. Un plan por tema no necesita sucesor.
- **Centro nuevo:** al darse de alta un centro, dentro del plazo de la tabla normativa contado desde su CENTRO_INICIO_OPERACIONES, PPC-4 que lo agregue a un plan General o Centro vigente, o un plan nuevo con alcance Centro.
- **Aviso de cada curso:** PPC_AVISO_DIAS días hábiles antes de la primera sesión (I.9).

**Validaciones del PPC-1 (avisos no bloqueantes, salvo las marcadas)**

1. Con alcance General, Centro o Área: todo puesto con al menos una persona activa en el alcance tiene al menos un curso, propio o común (art. 153-H, fr. II). **Bloqueante.** Con alcance Tema, no aplica (ver validación 12).
2. Toda necesidad A de la DNC base vinculada a un curso de este plan está en la etapa 1, salvo plazo propio registrado, o tiene justificación. **Bloqueante.**
3. Con alcance General, Centro o Área: toda necesidad A o B del alcance que no esté programada ni justificada en otro plan tiene curso en este o justificación (se imprime en II.B). **Bloqueante.** Con alcance Tema, solo se exige para las necesidades que RH vinculó al plan.
4. Todo curso tiene objetivo, contenido, puestos destinatarios, horas, modalidad, agente, tipo de agente y criterio de aprobación (Acuerdo STPS, art. 12, fr. II). **Bloqueante.**
5. PPC_VIGENCIA_MESES no excede el tope de la tabla normativa (hoy 24 meses). **Bloqueante.**
6. Agente externo sin registro ante la STPS capturado: aviso (art. 153-A, párrafo tercero; la validación completa es de gestión de cursos).
7. Curso con PPC_CURSO_JORNADA = Fuera por convenio: aviso de que requiere convenio con cada persona (gestión de cursos).
8. Objetivos del DC-2 con jerarquía 1 a 5 sin repetir. **Bloqueante.**
9. El apartado de productividad (I.12) tiene al menos una acción en la primera o la segunda materia (Acuerdo STPS, art. 7, fr. II o III). **Bloqueante.**
10. **Continuidad** (General, Centro o Área). Por cada centro del alcance, el día anterior a PPC_FECHA_INICIO está cubierto por un plan General, Centro o Área. Si hay un hueco, aviso: «Entre el plan anterior y este hay un periodo sin plan vigente en {{CENTRO_NOMBRE}} (del … al …). En una inspección se revisa que la Empresa tenga plan en todo momento.» No bloquea. Con alcance Tema, no aplica.
11. **Normas de competencia.** Todo curso tiene PPC_CURSO_NORMA capturada o marcada «No aplica»; por omisión, «No aplica». Si un tema del mapa del puesto o de la matriz de Axia NOMs trae un estándar de competencia asociado y el curso dice «No aplica», aviso. No bloquea.
12. **Cobertura entre planes.** Al aprobar el plan, el sistema revisa, con este plan y los demás aprobados o vigentes a su PPC_FECHA_INICIO, que todo puesto con personas activas en cada centro esté en al menos un plan. Si falta alguno, aviso con la lista de puestos y centros, y PPC_COBERTURA_COMPLETA = No. No bloquea; la alerta «Puesto sin curso en un programa vigente» sigue hasta que se corrija.

**Autodiagnóstico del rubro 8 (para el expediente único; registro, sección 4, decisión del 06/12/2026)**

El módulo entrega al expediente único de inspección, por cada inciso del rubro «Planes y programas» de la «Referencia - Inspección en capacitación», el resultado calculado y el documento que lo acredita:

| Inciso | Se califica «Cuenta» cuando | Documento |
|---|---|---|
| a) Existencia | El plan está aprobado y vigente a la fecha | PPC-1 y DC-2 |
| b) Elaborado en plazo | Primer plan de cada centro del alcance aprobado dentro del plazo desde su CENTRO_INICIO_OPERACIONES, o plan sin hueco con el anterior (validación 10). Con alcance Tema, «No aplica» | PPC-1 (carátula: plan anterior) y DC-2 (fecha de elaboración) |
| c) Vigencia no mayor de dos años | Validación 5 | PPC-1, I.3; DC-2 |
| d) Todos los puestos y niveles | Validación 1. Con alcance Tema, «No aplica» | PPC-1, I.4 y Anexo A |
| e) Etapas | PPC_TOTAL_ETAPAS ≥ 1 y etapas que cubren la vigencia | PPC-1, I.3 |
| f) Procedimiento de selección | I.6 con criterios | PPC-1, I.6 |
| g) Normas de competencia | Validación 11 sin avisos pendientes | PPC-1, I.4 y Parte II |
| h) Modalidad y establecimientos | Siempre (modalidad específica; centros en la carátula) | PPC-1, carátula; DC-2, anverso y reverso |
| i) Acciones de productividad | Validación 9 | PPC-1, I.12 |
| j) Cursos de proveedores, de instructores extranjeros o en el extranjero | «Cuenta» si hay cursos de ese tipo y están identificados; «No aplica» si no los hay | PPC-1, I.7 y Parte II |

«No cuenta» cuando no se cumple la condición; el expediente muestra el motivo. El autodiagnóstico se calcula por plan. El expediente único califica por centro los incisos a) a d) con todos los planes vigentes que lo comprenden (la unión de sus puestos para el inciso d) y agrega los incisos e) a j) de cada plan (especificación del expediente único, §6.1).

---

## 1. PPC-1 · Plan y programas

**PLAN Y PROGRAMAS DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD DE {{PATRON_RAZON_SOCIAL}}[SI PPC_ALCANCE ≠ General], {{PPC_ALCANCE_TITULO}}[FIN SI], PERIODO {{PPC_PERIODO}}**

Folio: {{PPC_FOLIO}}

| Dato | Valor |
| --- | --- |
| Razón social | {{PATRON_RAZON_SOCIAL}} |
| RFC | {{PATRON_RFC}} |
| Domicilio | {{PATRON_DOMICILIO}} |
| Actividad | {{PATRON_ACTIVIDAD}} |
| Alcance | [SI PPC_ALCANCE = General] Todos los centros de trabajo y puestos de la Empresa [FIN SI][SI PPC_ALCANCE = Centro] Todos los puestos de los centros de trabajo señalados [FIN SI][SI PPC_ALCANCE = Área] Todos los puestos de las áreas {{PPC_ALCANCE_AREAS}} en los centros de trabajo señalados [FIN SI][SI PPC_ALCANCE = Tema] Capacitación en materia de {{PPC_ALCANCE_TEMA}}, para los puestos señalados en la Parte II, en los centros de trabajo señalados [FIN SI] |
| Centros de trabajo en que rige, con su registro patronal | {{CENTRO_NOMBRE}} · {{CENTRO_REGISTRO_PATRONAL}} (una fila por centro) |
| Personas trabajadoras consideradas | {{PPC_PERSONAS_TOTAL}} (mujeres: {{PPC_PERSONAS_MUJERES}}; hombres: {{PPC_PERSONAS_HOMBRES}}) |
| Vigencia | Del {{PPC_FECHA_INICIO}} al {{PPC_FECHA_FIN}} |
| Etapas | {{PPC_TOTAL_ETAPAS}} |
| Modalidad | Plan y programas específicos de la Empresa |
| [SI PPC_PLAN_ANTERIOR_FOLIO con dato] Plan anterior | {{PPC_PLAN_ANTERIOR_FOLIO}}, vigente del {{PPC_PLAN_ANTERIOR_INICIO}} al {{PPC_PLAN_ANTERIOR_FIN}} (una fila por plan anterior de los centros y áreas comprendidos) [FIN SI] |

### PARTE I. BASES DEL PLAN

**I.1. Formulación.**

[SI PPC_VIA_ACUERDO = Comisión Y PPC_ACUERDO = Sí] La Empresa y la Comisión Mixta de Capacitación, Adiestramiento y Productividad (la «Comisión») formularon de común acuerdo este plan y sus programas en la sesión {{PPC_SESION_NUM}} del {{PPC_SESION_FECHA}}, según consta en el acta {{PPC_F1_FOLIO}}, con fundamento en los artículos 153-A y 153-H de la Ley Federal del Trabajo y 9 y 10 del Acuerdo por el que se dan a conocer los criterios administrativos, requisitos y formatos para realizar los trámites y solicitar los servicios en materia de capacitación, adiestramiento y productividad de los trabajadores (DOF 14/06/2013). [FIN SI]

[SI PPC_VIA_ACUERDO = Comisión Y PPC_ACUERDO = No] La Comisión Mixta de Capacitación, Adiestramiento y Productividad (la «Comisión») revisó este plan en la sesión {{PPC_SESION_NUM}} del {{PPC_SESION_FECHA}} sin llegar a un acuerdo; la posición de cada representación consta en el acta {{PPC_F1_FOLIO}}. Como la falta de acuerdo no suspende la obligación de proporcionar capacitación (Base 13 de las Bases de Funcionamiento de la Comisión), la Empresa emite el plan, que se ajustará mediante modificación cuando la Comisión llegue a un acuerdo. [FIN SI]

[SI PPC_VIA_ACUERDO = Sindicato Y PPC_ACUERDO = Sí] La Empresa y {{SINDICATO_NOMBRE}}, titular del contrato colectivo de trabajo, formularon de común acuerdo este plan y sus programas, con fundamento en los artículos 153-A y 153-H de la Ley Federal del Trabajo y 9 y 10 del Acuerdo STPS de 14/06/2013. [FIN SI]

[SI PPC_VIA_ACUERDO = Comisión Y PPC_ACUERDO = Sin sesión] La Empresa entregó el proyecto de este plan y sus programas a la Comisión Mixta de Capacitación, Adiestramiento y Productividad (la «Comisión») el {{PPC_CONSTANCIA_FECHA_ENTREGA}}, para su revisión y acuerdo. Transcurridos {{PPC_PLAZO_CONSTANCIA_DIAS}} días hábiles sin que la Comisión lo revisara en sesión, la Empresa aprueba y aplica este plan para cumplir su obligación de proporcionar capacitación, con fundamento en los artículos 153-A y 153-H de la Ley Federal del Trabajo y 9 y 10 del Acuerdo STPS de 14/06/2013, y en la Base 13 de las Bases de Funcionamiento de la Comisión, conforme a la cual la falta de acuerdo no suspende esa obligación. La solicitud oportuna consta al final de este plan. Las observaciones que la Comisión formule después se atenderán mediante modificación del plan. [FIN SI]

[SI PPC_VIA_ACUERDO = Sindicato Y PPC_ACUERDO = Sin firma] La Empresa entregó el proyecto de este plan y sus programas a {{SINDICATO_NOMBRE}}, titular del contrato colectivo de trabajo, el {{PPC_CONSTANCIA_FECHA_ENTREGA}}, para formularlo de común acuerdo. Transcurridos {{PPC_PLAZO_CONSTANCIA_DIAS}} días hábiles sin que el sindicato lo suscribiera, la Empresa aprueba y aplica este plan para cumplir su obligación de proporcionar capacitación, con fundamento en los artículos 153-A y 153-H de la Ley Federal del Trabajo y 9 y 10 del Acuerdo STPS de 14/06/2013. La solicitud oportuna consta al final de este plan. Las observaciones que el sindicato formule después se atenderán mediante modificación del plan. [FIN SI]

[SI PPC_VIA_ACUERDO = Empresa] La Empresa emite este plan y sus programas con fundamento en los artículos 153-A y 153-H de la Ley Federal del Trabajo y 9 y 10 del Acuerdo STPS de 14/06/2013, y los da a conocer a las personas trabajadoras el {{PPC_NOTIFICACION_FECHA}} por el sistema de gestión de personal. Las personas trabajadoras pueden presentar a Recursos Humanos, en cualquier momento de la vigencia, propuestas sobre la capacitación; las que se acepten se incorporan mediante modificación del plan. [FIN SI]

**I.2. Objetivos.** El plan tiene por objetivo general: {{PPC_OBJETIVO_GENERAL}}. Sus objetivos, en orden de importancia, son:

| Orden | Objetivo |
| --- | --- |
| {{PPC_OBJ_ACTUALIZAR}} | Actualizar y perfeccionar los conocimientos y habilidades de las personas trabajadoras y proporcionarles información sobre la aplicación de nueva tecnología |
| {{PPC_OBJ_RIESGOS}} | Prevenir riesgos de trabajo |
| {{PPC_OBJ_PRODUCTIVIDAD}} | Incrementar la productividad |
| {{PPC_OBJ_EDUCATIVO}} | Mejorar el nivel educativo de las personas trabajadoras |
| {{PPC_OBJ_VACANTES}} | Preparar a las personas trabajadoras para ocupar vacantes o puestos de nueva creación |

> Nota de sistema: la tabla se imprime ordenada por la columna «Orden». El sistema propone el orden según el origen de las necesidades programadas (NOM → prevenir riesgos; funciones, sistemas y cambios → actualizar; productividad → productividad; desarrollo → vacantes; apoyos para estudios → nivel educativo); RH lo confirma. Los mismos valores llenan el DC-2.

**I.3. Vigencia y etapas.** El plan rige del {{PPC_FECHA_INICIO}} al {{PPC_FECHA_FIN}}. Se ejecuta en las etapas siguientes, en las que se capacitará a la totalidad de las personas trabajadoras comprendidas:

| Etapa | Del | Al |
| --- | --- | --- |
| {{PPC_ETAPA_N}} | {{PPC_ETAPA_INICIO_N}} | {{PPC_ETAPA_FIN_N}} |

Antes de que concluya su vigencia, la Empresa formulará el plan del periodo siguiente en la forma prevista en el apartado I.1.

**I.4. Puestos, niveles y normas de competencia.** [SI PPC_ALCANCE = General O PPC_ALCANCE = Centro] El plan comprende todos los puestos y niveles de los centros de trabajo señalados en la carátula. [FIN SI][SI PPC_ALCANCE = Área] El plan comprende todos los puestos y niveles de las áreas {{PPC_ALCANCE_AREAS}} en los centros de trabajo señalados en la carátula. [FIN SI][SI PPC_ALCANCE = Tema] El plan comprende la capacitación en materia de {{PPC_ALCANCE_TEMA}} para los puestos a los que se dirigen los cursos de la Parte II, en los centros de trabajo señalados en la carátula. [FIN SI] El Anexo A relaciona cada puesto con los cursos que le corresponden y su calendario.

[SI PPC_OTROS_PLANES con dato Y PPC_COBERTURA_COMPLETA = Sí] Este plan se complementa con {{PPC_OTROS_PLANES}}; en conjunto, comprenden todos los puestos y niveles de trabajo de la Empresa. [FIN SI][SI PPC_OTROS_PLANES con dato Y PPC_COBERTURA_COMPLETA = No] Este plan se complementa con {{PPC_OTROS_PLANES}}. [FIN SI]

> Nota de sistema: PPC_OTROS_PLANES lista, con folio, alcance y vigencia, los demás planes aprobados o vigentes a PPC_FECHA_INICIO; se congela al aprobar. La afirmación de que en conjunto comprenden todos los puestos solo se imprime si la validación 12 no encontró faltantes.

[SI PPC_NORMAS_IDENTIFICADAS = Sí] Los cursos que se basan en normas técnicas de competencia laboral o en estándares de competencia aplicables a los puestos se identifican en la Parte II con la norma o el estándar correspondiente. [FIN SI]

[SI PPC_NORMAS_IDENTIFICADAS = No] La Empresa no identificó normas técnicas de competencia laboral ni estándares de competencia que los puestos comprendidos requieran; los programas se basan en las funciones, requisitos y riesgos de cada puesto. [FIN SI]

> Nota de sistema: PPC_NORMAS_IDENTIFICADAS = Sí si al menos un curso tiene PPC_CURSO_NORMA con dato (art. 153-H, fr. V, LFT; Acuerdo STPS, art. 10, fr. VI). Validación 11.

**I.5. Origen de las necesidades.**

[SI PPC_DNC_FOLIO con dato] Los programas atienden las necesidades del diagnóstico de necesidades de capacitación {{PPC_DNC_FOLIO}}, aprobado el {{PPC_DNC_FECHA}}, y las necesidades registradas después por evento hasta la fecha de este plan. Cada curso de la Parte II indica la necesidad que atiende. [FIN SI]

[SI PPC_DNC_FOLIO sin dato] A la fecha de este plan el diagnóstico de necesidades de capacitación del periodo está en elaboración. Los programas se formulan con la capacitación que exigen las normas oficiales mexicanas aplicables, los programas de capacitación inicial vigentes y la información disponible de los puestos, y se ajustarán mediante modificación al aprobarse el diagnóstico. [FIN SI]

Incluye la capacitación que exigen las normas oficiales mexicanas aplicables a los centros y puestos comprendidos[SI PPC_VIA_ACUERDO = Comisión], en coordinación con la Comisión de Seguridad e Higiene[FIN SI].

**I.6. Procedimiento de selección.** Cuando no sea posible capacitar al mismo tiempo a todas las personas de un mismo puesto y categoría, el orden se determina con los criterios siguientes, aplicados en este orden:

1. Las personas que deban recibir una capacitación exigida por una norma oficial mexicana o por la ley y no la tengan vigente.
2. {{PPC_CRITERIO_2}}
3. {{PPC_CRITERIO_3}}
4. {{PPC_CRITERIO_4}}

En igualdad de condiciones, se forman grupos con parte del personal de cada área, de modo que la operación no quede desatendida.

> Nota de sistema: el criterio 1 es fijo. Los criterios 2 a 4 salen de PPC_CRITERIOS_SELECCION (configuración), cuyo orden por omisión (aprobado por el usuario el 06/12/2026) es: (2) las personas con una necesidad de prioridad A del diagnóstico; (3) las personas de nuevo ingreso o que cambiaron de puesto, en el tema de su nuevo puesto; (4) las personas con menor antigüedad en el puesto. RH puede reordenarlos o sustituirlos por: mayor antigüedad en el puesto; resultado más bajo en la evaluación del tema.

**I.7. Agentes capacitadores.** La capacitación se imparte por personal de la Empresa o por instructores, instituciones u organismos especializados. Los agentes externos deberán contar con la autorización y el registro de la Secretaría del Trabajo y Previsión Social. [SI PPC_PREFERENCIA_INTERNOS = Sí] Se preferirá a personal de la Empresa con experiencia en el tema, salvo en temas especializados o nuevos, para los que se contratará a un agente externo. [FIN SI]

[SI algún curso con PPC_CURSO_TIPO_AGENTE = Proveedor de bienes o servicios] El plan incluye los cursos que imparten las empresas de las que la Empresa adquirió bienes o servicios, identificados como tales en la Parte II. [FIN SI]

[SI algún curso con PPC_CURSO_TIPO_AGENTE = Instructor extranjero O En el extranjero] El plan incluye los cursos que imparten instructores extranjeros a personas trabajadoras en territorio nacional o que las personas trabajadoras reciben en el extranjero, identificados como tales en la Parte II. [FIN SI]

> Nota de sistema: los dos párrafos condicionales atienden el art. 10, fr. VIII, del Acuerdo STPS de 14/06/2013 («incluir, en su caso»). Solo se imprimen si hay al menos un curso de ese tipo.

**I.8. Horario.** La capacitación se imparte dentro de la jornada de trabajo. Solo se imparte fuera de ella cuando, por la naturaleza de los servicios, la Empresa y la persona trabajadora lo convengan, o cuando la persona trabajadora solicite capacitarse en una actividad distinta a la de su ocupación.

**I.9. Avisos y obligaciones de las personas capacitadas.** La Empresa da aviso de cada curso, por el sistema de gestión de personal, a las personas de los puestos a los que va dirigido, con su fecha, horario, lugar o medio y duración, al menos {{PPC_AVISO_DIAS}} días hábiles antes de la primera sesión. Las personas avisadas están obligadas a asistir puntualmente, atender las indicaciones de quien imparta la capacitación y cumplir el programa, y presentar los exámenes de evaluación que se les requieran, en términos del artículo 153-D de la Ley Federal del Trabajo. El incumplimiento se rige por el Reglamento Interior de Trabajo.

**I.10. Evaluación y constancias.** Cada curso tiene la evaluación y el criterio de aprobación señalados en la Parte II. A quien lo apruebe se le expide la constancia de competencias o habilidades laborales dentro del plazo que fijan las disposiciones de la Secretaría del Trabajo y Previsión Social.

[SI MOD_PRUEBA = Sí Y PPC_ALCANCE ≠ Tema]
**I.11. Capacitación inicial.** Los programas de capacitación inicial de los puestos comprendidos en este plan, relacionados en el Anexo B, forman parte de él. Cuando la Empresa apruebe un programa nuevo o una nueva versión, rige desde su aprobación y se incorpora a este plan mediante modificación, que se informa en la siguiente sesión de la Comisión[SI PPC_VIA_ACUERDO ≠ Comisión] o se da a conocer en la misma forma que este plan[FIN SI].
[FIN SI]

**I.12. Productividad.** En los términos de los artículos 10, fracción VII, y 12, fracción III, del Acuerdo STPS de 14/06/2013, durante la vigencia de este plan se realizarán las acciones de productividad siguientes:

| Materia | Acción | Responsable | Fecha o periodicidad |
| --- | --- | --- | --- |
| Cambios en maquinaria, equipo, organización del trabajo y relaciones laborales que incrementen la productividad | {{PPC_PROD_ACCION_CAMBIOS}} | {{PPC_PROD_RESP_CAMBIOS}} | {{PPC_PROD_FECHA_CAMBIOS}} |
| Medidas para impulsar la capacitación, medir y elevar la productividad y garantizar el reparto equitativo de sus beneficios | {{PPC_PROD_ACCION_MEDIDAS}} | {{PPC_PROD_RESP_MEDIDAS}} | {{PPC_PROD_FECHA_MEDIDAS}} |
| [SI PPC_PROD_ACUERDOS = Sí] Vigilancia del cumplimiento de los acuerdos de productividad | {{PPC_PROD_ACCION_VIGILANCIA}} | {{PPC_PROD_RESP_VIGILANCIA}} | {{PPC_PROD_FECHA_VIGILANCIA}} |
| Atención de las objeciones de las personas trabajadoras a la distribución de los beneficios de la productividad | {{PPC_PROD_ACCION_OBJECIONES}} | {{PPC_PROD_RESP_OBJECIONES}} | {{PPC_PROD_FECHA_OBJECIONES}} [FIN SI] |

[SI PPC_PROD_ACUERDOS = No] A la fecha de este plan la Empresa no tiene acuerdos de productividad vigentes. Si se celebran durante la vigencia, [SI PPC_VIA_ACUERDO = Comisión] la Comisión vigilará su cumplimiento y resolverá las objeciones a la distribución de sus beneficios conforme a sus Bases de Funcionamiento[FIN SI][SI PPC_VIA_ACUERDO ≠ Comisión] se incorporarán a este plan mediante modificación[FIN SI]. [FIN SI]

> Nota de sistema. Propuesta del sistema, editable por RH: con vía Comisión, fila 1: «Revisión, en cada sesión ordinaria de la Comisión, de las propuestas de cambio que reciba o formule», responsable la coordinación, periodicidad CMPCA_SESIONES_PERIODICIDAD (registro, sección 4: puntos de productividad en cada F-1); fila 2: «Seguimiento de los indicadores de los puestos capacitados (PERFIL_INDICADORES) antes y después de la capacitación», responsable Recursos Humanos, periodicidad por etapa; filas 3 y 4, con PPC_PROD_ACUERDOS = Sí: la Comisión, conforme a la Base 3, numerales 12 y 13 (y la Base 17 si CMPCA_MOD_PRODUCTIVIDAD = Sí). Sin Comisión, el responsable por omisión es Recursos Humanos. La materia sale del art. 7, fr. II a V, del Acuerdo, al que remiten los arts. 10, fr. VII, y 12, fr. III. El programa para elevar la productividad que revisó el inspector en el acta de referencia (rubro 9) está fuera de esta línea (expediente único, decisión E2); este apartado no lo sustituye. Todos los planes llevan este apartado, también los de alcance Tema, porque el expediente único agrega el inciso i) de cada plan.

[SI PPC_APOYO_ESTUDIOS = Sí]
**I.13. Apoyo para estudios.** La Empresa apoya a las personas trabajadoras para iniciar, continuar o completar estudios en los términos siguientes: {{PPC_APOYO_ESTUDIOS_TERMINOS}}. Este apoyo no está sujeto a la vigencia del plan.
[FIN SI]

**I.{{N}}. Seguimiento y modificaciones.** El calendario del Anexo A se actualiza con los cursos realizados. [SI PPC_VIA_ACUERDO = Comisión] La Comisión vigila su ejecución en sus sesiones ordinarias. [FIN SI] Los cambios que agreguen o supriman cursos o cambien sus destinatarios se formulan en la misma forma que este plan. Los cambios de fecha, horario, instructor o agente equivalente y los ajustes de grupos los registra Recursos Humanos[SI PPC_VIA_ACUERDO = Comisión] y los informa a la Comisión en la siguiente sesión ordinaria[FIN SI].

**I.{{N}}. Conservación y datos personales.** Este plan, sus programas, sus modificaciones y el formato DC-2 se conservan a disposición de la Secretaría del Trabajo y Previsión Social. Los datos personales de las personas capacitadas se tratan conforme al aviso de privacidad para personas trabajadoras. Este plan no contiene nombres de personas trabajadoras.

> Nota de sistema: los apartados se numeran de forma consecutiva según los condicionales activos.

### PARTE II. PROGRAMAS

**A. Cursos**

| Núm. | Curso y objetivo | Contenido | Dirigido a | Necesidad que atiende | Modalidad y duración | Etapa, fecha y horario | Agente | Evaluación y criterio de aprobación |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| {{PPC_CURSO_CLAVE}} | **{{PPC_CURSO_NOMBRE}}**. {{PPC_CURSO_OBJETIVO}} [SI PPC_CURSO_NOM con dato] Exigido por {{PPC_CURSO_NOM}}. [FIN SI] [SI PPC_CURSO_NORMA con dato] Basado en {{PPC_CURSO_NORMA}}. [FIN SI] | {{PPC_CURSO_CONTENIDO}} | {{PPC_CURSO_PUESTOS}} · {{PPC_CURSO_PERSONAS}} personas | {{PPC_CURSO_NECESIDADES}} | {{PPC_CURSO_MODALIDAD}} · {{PPC_CURSO_HORAS}} h en {{PPC_CURSO_SESIONES}} sesión(es) | Etapa {{PPC_CURSO_ETAPA}} · {{PPC_CURSO_FECHAS}} · {{PPC_CURSO_HORARIO}} [SI PPC_CURSO_JORNADA ≠ Dentro] ({{PPC_CURSO_JORNADA}}) [FIN SI] | {{PPC_CURSO_AGENTE}} ({{PPC_CURSO_TIPO_AGENTE}}) | {{PPC_CURSO_EVALUACION}}. Aprueba con {{PPC_CURSO_CRITERIO}} |

> Nota de uso: la fecha puede ser exacta o un mes de la etapa; en este caso, la fecha exacta se fija en el aviso del curso. «Necesidad que atiende» usa los números de la DNC (C-n, P-n, O-n, o el tema de las necesidades individuales) o «Capacitación inicial», «NOM» o «Propuesta».

[SI hay necesidades A o B sin programar]
**B. Necesidades del diagnóstico no incluidas en este plan**

| Necesidad | Prioridad | Personas | Motivo |
| --- | --- | --- | --- |
| {{DNC_NECESIDAD_NUM}} | {{DNC_PRIORIDAD}} | {{DNC_PERSONAS}} | {{DNC_JUSTIFICACION}} |
[FIN SI]

### Firmas

{{CENTRO_MUNICIPIO_ESTADO}}, a {{PPC_FECHA_APROBACION}}.

| Por | Nombre | Cargo | Firma |
| --- | --- | --- | --- |
| La Empresa | {{REP_NOMBRE}} | {{REP_CARACTER}} | |
| [SI PPC_VIA_ACUERDO = Comisión Y PPC_ACUERDO = Sí] La Comisión, representación de la Empresa | {{INTEGRANTE_EMPRESA_CMPCA_1}} | Coordinación | |
| La Comisión, representación de las personas trabajadoras | {{INTEGRANTE_TRAB_CMPCA_1}} | Secretaría | [FIN SI] |
| [SI PPC_VIA_ACUERDO = Sindicato Y PPC_ACUERDO = Sí] {{SINDICATO_NOMBRE}} | {{PPC_SINDICATO_FIRMANTE}} | {{PPC_SINDICATO_CARGO}} | [FIN SI] |

> Nota de sistema: con PPC_ACUERDO = No, Sin sesión o Sin firma, la tabla solo lleva la fila de la Empresa.

[SI PPC_ACUERDO = Sin sesión O PPC_ACUERDO = Sin firma]
**Constancia de solicitud oportuna.** La Empresa hace constar que solicitó oportunamente la formulación de común acuerdo de este plan:

| Dato | Valor |
| --- | --- |
| Proyecto entregado a | {{PPC_CONSTANCIA_DESTINATARIOS}} |
| Fecha de entrega | {{PPC_CONSTANCIA_FECHA_ENTREGA}} |
| Medio y acuse | {{PPC_CONSTANCIA_MEDIO}} |
| Plazo transcurrido | {{PPC_PLAZO_CONSTANCIA_DIAS}} días hábiles, vencido el {{PPC_CONSTANCIA_FECHA_VENCIMIENTO}} |
| Resultado | [SI PPC_ACUERDO = Sin sesión Y PPC_F1_FOLIO sin dato] La Comisión no celebró sesión para revisarlo. [FIN SI][SI PPC_ACUERDO = Sin sesión Y PPC_F1_FOLIO con dato] La sesión convocada para revisarlo no tuvo quórum, según el acta {{PPC_F1_FOLIO}}. [FIN SI][SI PPC_ACUERDO = Sin firma] El sindicato no entregó el plan firmado. [FIN SI] |

Firma la Empresa: {{REP_NOMBRE}}, {{REP_CARACTER}}.
[FIN SI]

[SI PPC_VIA_ACUERDO = Empresa]
**Constancia de difusión.** El {{PPC_NOTIFICACION_FECHA}} este plan se notificó por el sistema a {{PPC_NOTIFICADAS}} personas trabajadoras de los centros comprendidos. Al {{PPC_CORTE_LECTURA}}, {{PPC_LEIDAS}} registraron su lectura. El registro de notificación y lectura por persona se conserva en el sistema.
[FIN SI]

### Anexo A. Calendario por puesto

Encabezado: meses y semanas de la vigencia; una columna por curso en la semana de su fecha. Filas: puestos del alcance (con alcance Tema, los puestos destinatarios), agrupados por área. Celda: «P» cuando el curso está programado para el puesto; «R» cuando se realizó. Pie: «Elaboró: {{PPC_ELABORA}} · Fecha de corte: {{PPC_FECHA_CORTE_CALENDARIO}}».

> Nota de sistema: al aprobarse el plan, el anexo sale solo con «P». Durante la vigencia, RH puede imprimir el «Calendario de avance» (mismo formato, con «R» según los cursos cerrados en gestión de cursos) para las sesiones de la Comisión, el F-5 y el expediente único. Un curso pasa a «R» cuando gestión de cursos lo cierra con lista de asistencia.

### Anexo B. Programas de capacitación inicial vigentes [SI MOD_PRUEBA = Sí Y PPC_ALCANCE ≠ Tema]

| Puesto | Versión | Fecha de aprobación | Duración del programa | Folio |
| --- | --- | --- | --- | --- |
| {{PUESTO}} | {{PPC3_VERSION}} | {{PPC3_FECHA_APROBACION}} | {{PPC3_SEMANAS}} semanas | {{PPC3_FOLIO}} |

### Apéndice. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica este plan.

| Documento | Para qué se usa y en qué apartado |
| --- | --- |
| **Leyes, acuerdos y normas** | |
| Ley Federal del Trabajo (DOF 01/04/1970) | Obligación de capacitar y formulación del plan (I.1), horario (I.8) y obligaciones de las personas capacitadas (I.9) |
| Acuerdo por el que se dan a conocer los criterios administrativos, requisitos y formatos para realizar los trámites y solicitar los servicios en materia de capacitación, adiestramiento y productividad de los trabajadores (DOF 14/06/2013) | Formulación y contenido del plan (I.1, I.4), agentes capacitadores (I.7), constancias (I.10) y productividad (I.12) |
| Normas oficiales mexicanas aplicables a los centros de trabajo comprendidos | Capacitación que exigen (I.5); se identifican en cada curso de la Parte II |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Datos de las personas capacitadas («Conservación y datos personales») |
| **Documentos de la Empresa** | |
| [SI PPC_DNC_FOLIO con dato] Diagnóstico de necesidades de capacitación {{PPC_DNC_FOLIO}} | Necesidades que atienden los programas (I.5) [FIN SI] |
| [SI PPC_VIA_ACUERDO = Comisión] Bases de Funcionamiento de la Comisión Mixta de Capacitación, Adiestramiento y Productividad | Formulación del plan (I.1), productividad (I.12) y vigilancia de su ejecución («Seguimiento y modificaciones») [FIN SI] |
| Reglamento Interior de Trabajo | Incumplimiento de las obligaciones de las personas capacitadas (I.9) |
| Aviso de privacidad para personas trabajadoras | Tratamiento de los datos personales («Conservación y datos personales») |

> Nota de sistema: en página nueva y vertical, después del último anexo que se imprima. No lleva diagrama: el plan fija reglas y programas, y el Anexo A ya muestra su ejecución en el tiempo. Forma parte del plan que se firma. Un cambio solo en esta lista no genera PPC-4 ni pide acuerdo o firma: entra en el plan siguiente. El DC-2, el PPC-3 y el PPC-4 no lo llevan.

---

## 2. DC-2 · Formato oficial

> Nota de sistema: cotejado el 06/12/2026 con el formato oficial (anverso y reverso, versión publicada en gob.mx que aportó el usuario). El sistema llena el formato sin rediseñarlo. El formato pide «llenar a máquina o con letra de molde»: el llenado por sistema lo cumple.

**Anverso**

| Campo del formato | Fuente |
| --- | --- |
| Fecha de publicación del formato en el DOF (recuadro superior izquierdo del anverso) | Dato fijo de la tabla normativa: 14/06/2013, fecha en que el Acuerdo STPS publicó los formatos DC-1 a DC-3. El acuerdo de 2015 solo modificó los formatos DC-4 y DC-5, y el de simplificación de 2025 no tocó el DC-2 |
| Homoclave del formato | «DC-2» (impresa en el formato) |
| Denominación o razón social | PATRON_RAZON_SOCIAL |
| Registro federal de contribuyentes con homoclave | PATRON_RFC |
| Registro patronal del IMSS | CENTRO_REGISTRO_PATRONAL de PPC_CENTRO_PRINCIPAL |
| CURP (en caso de persona física) | Vacío si la empresa es persona moral; en persona física, la CURP de la persona titular (dato por confirmar en Axia RH) |
| Calle, número exterior, número interior, colonia, municipio, entidad federativa, código postal | Domicilio por campos de PPC_CENTRO_PRINCIPAL (nombres canónicos por confirmar; encargo a Axia RH) |
| Teléfono(s) | Teléfono de la empresa (nombre canónico por confirmar; encargo a Axia RH) |
| Correo electrónico (no obligatorio) | Correo de la empresa, si existe |
| Fax (no obligatorio) | Vacío |
| Actividad o giro principal | PATRON_ACTIVIDAD |
| Número de trabajadores considerados en el plan: total; mujeres y hombres (no obligatorios) | PPC_PERSONAS_TOTAL; PPC_PERSONAS_MUJERES; PPC_PERSONAS_HOMBRES |
| Objetivos del plan, del 1 al 5 | PPC_OBJ_ACTUALIZAR, PPC_OBJ_RIESGOS, PPC_OBJ_PRODUCTIVIDAD, PPC_OBJ_EDUCATIVO, PPC_OBJ_VACANTES |
| Modalidad de la capacitación | «X» en «Plan y programas específicos de la empresa» |
| Número de establecimientos en que rige el plan, contando el señalado en el anverso | PPC_CENTROS_NUM |
| Número de etapas del plan | PPC_TOTAL_ETAPAS |
| Periodo de vigencia (no mayor de dos años) | PPC_FECHA_INICIO al PPC_FECHA_FIN (DD/MM/AAAA) |
| Nombre y firma del patrón o representante legal | REP_NOMBRE |
| Lugar y fecha de elaboración | CENTRO_MUNICIPIO_ESTADO de PPC_CENTRO_PRINCIPAL; PPC_FECHA_APROBACION |

**Reverso: establecimientos adicionales**

| Campo | Fuente |
| --- | --- |
| Número consecutivo | 1, 2, 3… por centro distinto de PPC_CENTRO_PRINCIPAL |
| Domicilio (con los datos del anverso) | Domicilio por campos del centro |
| RFC con homoclave | PATRON_RFC |
| Registro patronal del IMSS | CENTRO_REGISTRO_PATRONAL del centro |

Si los centros no caben en un reverso, el sistema imprime los reversos necesarios (instrucción 1 del formato). Con un solo centro, el reverso se imprime vacío.

**Uso.** Cada plan tiene su DC-2: los centros, las personas y la vigencia son los de su alcance; un centro puede aparecer en el DC-2 de varios planes. El DC-2 se genera al aprobarse el PPC-1, lo firma la Empresa y se conserva con el plan. No se presenta a la autoridad salvo requerimiento. Las instrucciones del formato piden conservarlo con el nombre y los objetivos de los cursos, sus contenidos, los puestos a los que se dirigen, el procedimiento de selección y las acciones de productividad: todo eso está en el PPC-1, por lo que ambos se archivan y se exhiben juntos. Un PPC-4 que cambie la vigencia, las etapas o los centros, o el número de personas en más de {{PPC_DC2_VARIACION_PCT}} %, genera un DC-2 actualizado.

---

## 3. PPC-3 · Programa de capacitación inicial del puesto

> Nota de sistema (fuentes de los temas, regla D6): en este orden, el primero que tenga datos: (1) PERFIL_CAPACITACION; (2) PERFIL_FUNCIONES y PERFIL_CONEXAS; (3) ACTIVIDADES_PRINCIPALES; (4) captura de RH o de la jefatura del puesto. El programa nunca se bloquea por falta de perfil. Cada tema guarda el vínculo con el elemento de origen; si la fuente cambia de versión, aviso a RH «Revisar el programa de capacitación inicial del puesto», sin cambio automático.
>
> Validaciones: (a) al menos un tema con horas; (b) criterio de aprobación obligatorio; (c) PPC3_SEMANAS no excede el tope del art. 39-B LFT de la tabla normativa (hoy tres meses; seis para puestos de dirección, gerenciales o de labores profesionales especializadas, con PUESTO_DIRECCION_TECNICO = Sí) — **bloqueante**; (d) la evaluación final queda al menos PPC3_MARGEN_EVALUACION_DIAS días hábiles antes del fin del periodo, para poder solicitar la opinión de la Comisión (F-2) — aviso.
>
> Versiones: cada aprobación crea una versión. La copia individual conserva la versión vigente en la fecha de alta; una versión nueva no cambia los programas ya entregados.

**PROGRAMA DE CAPACITACIÓN INICIAL DEL PUESTO {{PUESTO}}**

{{PATRON_RAZON_SOCIAL}} · Folio: {{PPC3_FOLIO}} · Versión {{PPC3_VERSION}}, aprobada el {{PPC3_FECHA_APROBACION}}

**1. Datos del programa**

| Dato | Valor |
| --- | --- |
| Puesto | {{PUESTO}} |
| Área | {{AREA}} |
| Duración del programa | {{PPC3_SEMANAS}} semanas, contadas desde la fecha de ingreso |
| Responsable de coordinar el programa | {{PPC3_RESPONSABLE_PUESTO}} |

**2. Objetivo.** Que la persona trabajadora adquiera los conocimientos o habilidades necesarios para desempeñar la actividad del puesto. [SI PPC3_OBJETIVO con dato] En particular: {{PPC3_OBJETIVO}}. [FIN SI]

**3. Temas y calendario**

| Núm. | Tema | Objetivo | Horas | Semana(s) | Modalidad | Imparte |
| --- | --- | --- | --- | --- | --- | --- |
| {{PPC3_TEMA_NUM}} | {{PPC3_TEMA}} | {{PPC3_TEMA_OBJETIVO}} | {{PPC3_TEMA_HORAS}} | {{PPC3_TEMA_SEMANAS}} | {{PPC3_TEMA_MODALIDAD}} | {{PPC3_TEMA_IMPARTE}} |

Total: {{PPC3_HORAS_TOTAL}} horas.

**4. Evaluación.** [SI PPC3_EVAL_INTERMEDIA = Sí] En la semana {{PPC3_EVAL_INTERMEDIA_SEMANA}} se aplica una evaluación de avance: {{PPC3_EVAL_INTERMEDIA_INSTRUMENTO}}. [FIN SI] En la semana {{PPC3_EVAL_FINAL_SEMANA}} se aplica la evaluación final: {{PPC3_EVAL_FINAL_INSTRUMENTO}}. Se considera que la persona trabajadora acredita competencia cuando {{PPC3_CRITERIO}}. El resultado se registra con su fecha y queda en el expediente de la capacitación impartida.

**5. Horario y obligaciones.** La capacitación se imparte dentro de la jornada de trabajo. La persona trabajadora debe asistir puntualmente, atender las indicaciones de quien imparta la capacitación y presentar las evaluaciones previstas en este programa.

[SI copia individual]
**6. Recepción**

La Persona Trabajadora recibe copia de este programa al inicio de su relación de trabajo.

| Persona Trabajadora | Fecha de ingreso | Firma | Fecha de recepción |
| --- | --- | --- | --- |
| {{TRAB_NOMBRE}} | {{FECHA_INICIO}} | | {{PPC3_FECHA_RECEPCION}} |
[FIN SI]

> Nota de uso: la copia individual la genera y entrega Axia RH en el alta con PRUEBA_OPCION = Capacitación inicial, con el acuse en su flujo de firma. El programa del puesto (sin sección 6) no lleva nombres.

---

## 4. PPC-4 · Modificación del plan

> Nota de sistema. Disparadores: necesidades nuevas de la DNC-5 que RH decida programar; PPC-3 nuevo o nueva versión; centro nuevo; acuerdo o propuesta de la Comisión; propuesta aceptada de las personas trabajadoras; acuerdo de productividad celebrado durante la vigencia; reprogramación. Clasificación: **sustantiva** (agrega o suprime cursos, cambia sus destinatarios, cambia la vigencia, las etapas o los centros, o las acciones de productividad) u **operativa** (fecha, horario, instructor o agente equivalente, grupos). La sustantiva se formula por la misma vía que el plan (I.1); la operativa la aprueba RH y se informa a la Comisión en la siguiente sesión ordinaria. El PPC-3 nuevo rige desde su aprobación y se informa; genera un PPC-4 en cada plan General, Centro o Área vigente que comprenda el puesto. Cambiar el alcance de un plan (agregar o quitar centros o áreas, o cambiar su tipo) es sustantivo; quitar un centro o área exige que quede comprendido en otro plan desde el día siguiente ⚑.

**MODIFICACIÓN {{PPC4_NUM}} AL PLAN Y PROGRAMAS DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD {{PPC_FOLIO}}**

Folio: {{PPC4_FOLIO}} · Fecha: {{PPC4_FECHA}} · Tipo: {{PPC4_TIPO}}

**1. Cambios**

| Curso o apartado | Antes | Después | Motivo | Origen |
| --- | --- | --- | --- | --- |
| {{PPC4_ELEMENTO}} | {{PPC4_ANTES}} | {{PPC4_DESPUES}} | {{PPC4_MOTIVO}} | {{PPC4_ORIGEN}} |

**2. Formulación.**

[SI PPC4_TIPO = Sustantiva Y PPC_VIA_ACUERDO = Comisión Y PPC4_ACUERDO = Sí] Acordada por la Comisión en la sesión {{PPC4_SESION_NUM}} del {{PPC4_SESION_FECHA}}, acta {{PPC4_F1_FOLIO}}. [FIN SI]
[SI PPC4_TIPO = Sustantiva Y PPC_VIA_ACUERDO = Comisión Y PPC4_ACUERDO = No] La Comisión la revisó en la sesión {{PPC4_SESION_NUM}} del {{PPC4_SESION_FECHA}} sin llegar a un acuerdo (acta {{PPC4_F1_FOLIO}}); la Empresa la emite conforme a la Base 13. [FIN SI]
[SI PPC4_TIPO = Sustantiva Y PPC_VIA_ACUERDO = Sindicato Y PPC4_ACUERDO = Sí] Acordada con {{SINDICATO_NOMBRE}}. [FIN SI]
[SI PPC4_TIPO = Sustantiva Y (PPC4_ACUERDO = Sin sesión O PPC4_ACUERDO = Sin firma)] La Empresa entregó el proyecto de esta modificación [SI PPC_VIA_ACUERDO = Comisión] a la Comisión [FIN SI][SI PPC_VIA_ACUERDO = Sindicato] a {{SINDICATO_NOMBRE}} [FIN SI] el {{PPC4_CONSTANCIA_FECHA_ENTREGA}}; transcurridos {{PPC_PLAZO_CONSTANCIA_DIAS}} días hábiles sin [SI PPC4_ACUERDO = Sin sesión] sesión para revisarla[FIN SI][SI PPC4_ACUERDO = Sin firma] su firma[FIN SI], la Empresa la aprueba y aplica para cumplir su obligación de proporcionar capacitación. Las observaciones posteriores se atenderán mediante otra modificación. [FIN SI]
[SI PPC4_TIPO = Sustantiva Y PPC_VIA_ACUERDO = Empresa] Emitida por la Empresa y notificada a las personas trabajadoras el {{PPC4_NOTIFICACION_FECHA}}. [FIN SI]
[SI PPC4_TIPO = Operativa O PPC4_ORIGEN = Capacitación inicial] Aprobada por la Empresa. [SI PPC_VIA_ACUERDO = Comisión] Se informa a la Comisión en la sesión ordinaria siguiente. [FIN SI] [FIN SI]

Las demás disposiciones del plan continúan vigentes.

Firmas: las mismas que el PPC-1 según la vía y el tipo; en la modificación operativa, solo la Empresa (RH).

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación u omisión | Qué activa |
| --- | --- | --- | --- | --- |
| PPC_VIGENCIA_MESES | Configuración propia de Axia CYA | Entero | 12; de 1 al tope de la tabla normativa (hoy 24) | PPC_FECHA_FIN; I.3; DC-2 |
| PPC_TOTAL_ETAPAS | Evento (plan) | Entero | 1 por omisión; etapas contiguas que cubren la vigencia | I.3; DC-2; F-5 |
| PPC_ETAPA_N, PPC_ETAPA_INICIO_N, PPC_ETAPA_FIN_N | Evento (plan) | Entero · fecha · fecha | Sin huecos ni traslapes | I.3; Parte II |
| PPC_FECHA_INICIO, PPC_FECHA_FIN | Evento · calculada | Fecha | Fin = inicio + vigencia − 1 día; inicio = día siguiente al fin del plan anterior (validación 10, aviso) | Carátula; DC-2; DNC_FECHA_SIGUIENTE |
| PPC_ALCANCE | Evento (plan) | General · Centro · Área · Tema | General por omisión; sin traslape entre planes General, Centro y Área del mismo centro y área ⚑ | Título; carátula; I.4; I.11; Anexo B; validaciones 1, 3, 10 y 12; autodiagnóstico b) y d) |
| PPC_ALCANCE_CENTROS | Evento (plan) | Lista de centros | Con General, todos los centros activos; con los demás, al menos uno | Carátula; DC-2; personas; Anexo A |
| PPC_ALCANCE_AREAS | Evento (plan) | Lista de áreas (AREA de Axia RH) | Obligatoria solo con Área | Carátula; I.4; título |
| PPC_ALCANCE_TEMA | Evento (plan) | Texto | Obligatorio solo con Tema | Carátula; I.4; título |
| PPC_ALCANCE_TITULO | Calculada | Texto | Centro: nombres de los centros; Área: nombres de las áreas; Tema: PPC_ALCANCE_TEMA | Título |
| PPC_OTROS_PLANES | Calculada; se congela al aprobar | Lista: folio · alcance · vigencia | Planes aprobados o vigentes a PPC_FECHA_INICIO, distintos de este | I.4 |
| PPC_COBERTURA_COMPLETA | Calculada al aprobar | Sí/No | Validación 12 | I.4 (afirmación de cobertura conjunta); alerta «Puesto sin curso en un programa vigente» |
| PPC_PLAN_ANTERIOR_FOLIO, PPC_PLAN_ANTERIOR_INICIO, PPC_PLAN_ANTERIOR_FIN | Calculadas | Lista: folio · fecha · fecha | Planes General, Centro o Área que comprendían los centros y áreas del alcance el día anterior a PPC_FECHA_INICIO; vacías en el primer plan y con alcance Tema | Carátula (fila condicional); validación 10; autodiagnóstico, inciso b) |
| PPC_PERIODO | Calculada | Texto | Año o «AAAA-AAAA» | Título |
| PPC_FOLIO, PPC3_FOLIO, PPC4_FOLIO | Calculada | DOC_FOLIO tipo PPC, subtipos PPC1, PPC3, PPC4 | Encargo a Axia Plataforma | Documentos |
| PPC_VIA_ACUERDO | Calculada | Comisión · Sindicato · Empresa | Sección 0 | I.1; I.12; firmas; PPC-4 |
| PPC_ACUERDO | Evento (plan) | Vía Comisión: Sí · No · Sin sesión. Vía Sindicato: Sí · Sin firma | Sin sesión o Sin firma solo después de PPC_CONSTANCIA_FECHA_VENCIMIENTO | I.1; firmas; constancia de solicitud oportuna |
| PPC_PLAZO_CONSTANCIA_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 20 por omisión; ≥ PPC_COMISION_DIAS + 1 | I.1 (variantes sin sesión y sin firma); constancia; PPC-4 |
| PPC_CONSTANCIA_FECHA_ENTREGA, PPC_CONSTANCIA_FECHA_VENCIMIENTO | Evento · calculada | Fecha · fecha | Entrega: fecha de «Enviar a la Comisión» o «Enviar al sindicato»; vencimiento: entrega + PPC_PLAZO_CONSTANCIA_DIAS días hábiles | I.1; constancia |
| PPC_CONSTANCIA_DESTINATARIOS, PPC_CONSTANCIA_MEDIO | Calculada · evento | Texto | Destinatarios: coordinación y secretaría vigentes (vía Comisión) o la representación del sindicato; medio: «Sistema, con registro de lectura del …» o «Entrega física con acuse del …» | Constancia |
| PPC4_ACUERDO, PPC4_CONSTANCIA_FECHA_ENTREGA | Evento (PPC-4 sustantivo) | Mismos valores que PPC_ACUERDO · fecha | Igual que en el plan | PPC-4, apartado 2 |
| PPC_SESION_NUM, PPC_SESION_FECHA, PPC_F1_FOLIO | Evento | Lectura del F-1 ligado | Obligatorias con vía Comisión y PPC_ACUERDO = Sí o No; PPC_F1_FOLIO opcional con Sin sesión (acta de sesión sin quórum) | I.1; constancia |
| PPC_SINDICATO_FIRMANTE, PPC_SINDICATO_CARGO | Evento | Texto | Obligatorias con vía Sindicato y PPC_ACUERDO = Sí | Firmas |
| PPC_NOTIFICACION_FECHA, PPC_NOTIFICADAS, PPC_LEIDAS, PPC_CORTE_LECTURA | Evento · calculadas | Fecha · entero · entero · fecha | Con vía Empresa | I.1; constancia de difusión |
| CMPCA_PLANTILLA_RECOMENDADA | Configuración propia de Axia CYA | Entero | 10 | Recomendación de integrar la Comisión (pedida al Cerebro) |
| PPC_PERSONAS_TOTAL, PPC_PERSONAS_MUJERES, PPC_PERSONAS_HOMBRES | Calculadas | Entero | Personas activas en el alcance a la fecha de aprobación (con Tema, las de los puestos destinatarios en los centros del plan); sexo de TRAB_SEXO | Carátula; DC-2 |
| PPC_CENTROS_NUM | Calculada | Entero | Centros del plan, incluido el principal | DC-2 |
| PPC_CENTRO_PRINCIPAL | Evento (plan) | Selección de un centro del plan | Por omisión, el centro con más personas ⚑ | DC-2: anverso (domicilio, registro patronal, lugar); reverso con los demás |
| PPC_OBJETIVO_GENERAL | Evento | Texto | Obligatorio | I.2 |
| PPC_OBJ_ACTUALIZAR, PPC_OBJ_RIESGOS, PPC_OBJ_PRODUCTIVIDAD, PPC_OBJ_EDUCATIVO, PPC_OBJ_VACANTES | Evento | Entero 1 a 5 | Sin repetir; propuesta del sistema | I.2; DC-2 |
| PPC_NORMAS_IDENTIFICADAS | Calculada | Sí/No | Sí si algún curso tiene PPC_CURSO_NORMA con dato | I.4 (párrafo condicional); autodiagnóstico, inciso g) |
| PPC_DNC_FOLIO, PPC_DNC_FECHA | Calculadas | Folio · fecha | Última DNC aprobada; vacías si no hay | I.5 |
| PPC_CRITERIOS_SELECCION, PPC_CRITERIO_2 a 4 | Configuración propia de Axia CYA | Lista ordenada | Criterio 1 fijo; orden por omisión aprobado (nota de I.6) | I.6 |
| PPC_PREFERENCIA_INTERNOS | Configuración propia de Axia CYA | Sí/No | No | I.7 |
| PPC_AVISO_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 5 (aprobado); ≥ 1 | I.9; aviso de cada curso (gestión de cursos) |
| PPC_ALERTA_DIAS | Configuración propia de Axia CYA | Entero (días naturales) | 60 (aprobado) | Alerta del siguiente plan |
| PPC_PROD_ACCION_*, PPC_PROD_RESP_*, PPC_PROD_FECHA_* (CAMBIOS, MEDIDAS, VIGILANCIA, OBJECIONES) | Evento (plan) | Texto · puesto o cargo · fecha o periodicidad | Al menos una acción en CAMBIOS o MEDIDAS (validación 9); propuesta del sistema en la nota de I.12 | I.12 |
| PPC_PROD_ACUERDOS | Evento (plan) | Sí/No | No por omisión | Filas 3 y 4 de I.12 y párrafo de acuerdos futuros |
| PPC_APOYO_ESTUDIOS, PPC_APOYO_ESTUDIOS_TERMINOS | Configuración propia de Axia CYA | Sí/No · texto | No | I.13 |
| PPC_PRESUPUESTO | Evento (plan y curso) | Moneda | Opcional; nunca se imprime | Tablero interno |
| PPC_CURSO_CLAVE, _NOMBRE, _OBJETIVO, _CONTENIDO, _PUESTOS, _PERSONAS, _NECESIDADES, _MODALIDAD, _HORAS, _SESIONES, _ETAPA, _FECHAS, _HORARIO, _AGENTE, _EVALUACION, _CRITERIO, _NOM | Evento (curso) | Varios | Validación 4 de la sección 0; _PERSONAS calculada por los puestos y centros | Parte II; Anexo A |
| PPC_CURSO_NORMA | Evento (curso) | Texto (norma técnica de competencia laboral o estándar de competencia, con su clave) o «No aplica» | «No aplica» por omisión; validación 11 | Parte II; I.4; autodiagnóstico, inciso g) |
| PPC_CURSO_TIPO_AGENTE | Evento (curso) | Interno · Externo registrado · Proveedor de bienes o servicios · Instructor extranjero · En el extranjero | Obligatorio | Parte II; párrafos condicionales de I.7 (Acuerdo STPS, art. 10, fr. VIII) |
| PPC_CURSO_JORNADA | Evento (curso) | Dentro · Fuera por convenio · Fuera por actividad distinta | Dentro por omisión | Parte II; aviso de convenio (gestión de cursos) |
| PPC_FECHA_APROBACION, PPC_ELABORA, PPC_FECHA_CORTE_CALENDARIO | Evento | Fecha · usuario · fecha | — | Firmas; Anexo A; DC-2 |
| PPC_DC2_VARIACION_PCT | Configuración propia de Axia CYA | Porcentaje | 20 (aprobado) | DC-2 actualizado |
| PPC_AUTODIAGNOSTICO | Calculada por plan | Tabla: inciso · Cuenta / No cuenta / No aplica · motivo · documento | Reglas de la sección 0 | Expediente único de inspección (incisos e) a j) por plan) |
| PPC_I12_PAGINA | Calculada al generar el PDF del PPC-1 | Entero, con marcador del PDF «I.12 Productividad» | Si el PDF firmado que se carga tiene otro número de páginas, RH confirma la página ⚑ | Expediente único, sección 5 (remisión a las acciones de productividad) |
| Fecha de publicación del DC-2 en el DOF | Tabla normativa | Fecha | 14/06/2013 | Recuadro del anverso del DC-2 |
| PPC3_VERSION, PPC3_FECHA_APROBACION, PPC3_SEMANAS, PPC3_RESPONSABLE_PUESTO, PPC3_OBJETIVO | Evento (programa del puesto) | Varios | PPC3_SEMANAS ≤ tope del art. 39-B (tabla normativa) | PPC-3; Anexo B; DNC-1 VII.D |
| PPC3_TEMA_NUM, _TEMA, _TEMA_OBJETIVO, _TEMA_HORAS, _TEMA_SEMANAS, _TEMA_MODALIDAD, _TEMA_IMPARTE, PPC3_HORAS_TOTAL | Evento | Varios | Al menos un tema | PPC-3, apartado 3 |
| PPC3_EVAL_INTERMEDIA, _SEMANA, _INSTRUMENTO; PPC3_EVAL_FINAL_SEMANA, _INSTRUMENTO; PPC3_CRITERIO | Evento | Sí/No · entero · texto | Criterio obligatorio; evaluación final con margen | PPC-3, apartado 4 |
| PPC3_MARGEN_EVALUACION_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 5 (aprobado) | Aviso de la validación (d) |
| PPC3_FECHA_RECEPCION | Evento (alta, Axia RH) | Fecha | — | Copia individual |
| PPC4_NUM, PPC4_FECHA, PPC4_TIPO, PPC4_ELEMENTO, PPC4_ANTES, PPC4_DESPUES, PPC4_MOTIVO, PPC4_ORIGEN, PPC4_SESION_NUM, PPC4_SESION_FECHA, PPC4_F1_FOLIO, PPC4_NOTIFICACION_FECHA | Evento | Varios | Sustantiva u Operativa | PPC-4 |
| CENTRO_INICIO_OPERACIONES | Catálogo de centros (Axia RH) | Fecha | **Encargo a Axia RH** | Plazo del primer plan y del centro nuevo; autodiagnóstico, inciso b) |
| Domicilio del centro por campos (calle, número exterior e interior, colonia, municipio, entidad, código postal); teléfono y correo de la empresa; CURP del titular si es persona física | Catálogo de centros y empresa (Axia RH) | Texto por campos | **Encargo a Axia RH**: confirmar nombres canónicos o crearlos | DC-2 |
| DNC_PLAN_DESTINO | Evento (DNC) | PPC_FOLIO + PPC_CURSO_CLAVE | La llena este módulo | Seguimiento de necesidades de la DNC |
| PLAN_VIGENTE, VIGENCIA_PLAN, FECHA_LIMITE_PLAN, INICIO_PLAN, FIN_PLAN, ETAPA_ACTUAL, TOTAL_ETAPAS (modelo de la Comisión) | Calculadas por este módulo | Equivalencias: PLAN_VIGENTE = hay al menos un PPC-1 vigente; VIGENCIA_PLAN = por cada plan vigente, «{{PPC_FOLIO}} ({{PPC_ALCANCE_TITULO}}), del PPC_FECHA_INICIO al PPC_FECHA_FIN», separados por punto y coma; FECHA_LIMITE_PLAN = la más próxima de los centros sin plan; INICIO_PLAN, FIN_PLAN, ETAPA_ACTUAL y TOTAL_ETAPAS = por plan vigente (una fila por plan en el F-5, apartado 3) | Alta de equivalencias en el diccionario (Axia Plataforma); repetición por plan en el F-5 (punto para el Cerebro) | Acta de instalación (SÉPTIMO); F-5, apartado 3 |

**Eliminada en la versión 2:** PPC_ACCIONES_PRODUCTIVIDAD (texto libre opcional), sustituida por la tabla de I.12.

**Leídas de Axia RH sin encargo nuevo:** PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_DOMICILIO, PATRON_ACTIVIDAD, REP_NOMBRE, REP_CARACTER, CENTRO_NOMBRE, CENTRO_REGISTRO_PATRONAL, CENTRO_MUNICIPIO_ESTADO, PLANTILLA_NUM, SINDICATO, SINDICATO_NOMBRE, MOD_PRUEBA, PUESTO, AREA, TRAB_SEXO, TRAB_NOMBRE, FECHA_INICIO, PRUEBA_OPCION, PERFIL_CAPACITACION, PERFIL_FUNCIONES, PERFIL_CONEXAS, PERFIL_INDICADORES, ACTIVIDADES_PRINCIPALES.
