# Protocolo (COMP-PR)

Hilo 1 de Axia Compliance (canal de denuncias y protocolo), con autorización del Cerebro de Axia Compliance · 14/12/2026 · Versión 1.6 (27/12/2026) · Estado: **aprobado por el usuario en revisión final el 15/12/2026**; v1.4, aceptada por el usuario el 23/12/2026 (revisión cruzada); v1.5, **definitiva**: el usuario terminó su revisión final el 23/12/2026 (tarjeta, «Sí, fusionar; quedan definitivos»), con los anexos que pidió ese día (DR-1); v1.6, **definitiva** por decisión del usuario del 27/12/2026 (tarjeta, «Sí, fusionar; quedan definitivos»; PR 217).

**Origen:** corte 7 del hilo 1, sección VII.2 (`axia-compliance/cortes/Corte - Canal de denuncias y protocolo.md`, PR 2). Se publica en main por el encargo de Axia Plataforma del 14/12/2026 para que la plataforma genere el documento. El análisis, los escenarios y el impacto en el sistema siguen en el corte.

**Nombres de variables:** los del diccionario v1.24 (encargo de Axia Plataforma del 14/12/2026): COMPLIANCE_FOLIO → EXP_FOLIO_CANAL; CC_* → COMPLIANCE_CC_*; ACTA_* → COMPLIANCE_ACTA_*; COMPLIANCE_PLANTILLA_TOTAL → PLANTILLA_NUM. REF_ART_84 se sustituyó por el número fijo del artículo del RIT (84); desde el 18/12/2026 el texto ya no cita números de artículo del RIT. Las referencias internas a P, Q y numerales remiten al corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen.

**Cambio de la v1.6 (27/12/2026, Nota de Cerebro; el usuario pidió corregirlo ese día):** 6 ter.7, nuevo: qué pasa si no coinciden las dos personas que emiten el acta de cierre (6 ter.5 y 6 ter.6). Es la regla que COMP-AC v1.4 ya aplicaba en el sistema, ahora en el texto acordado. El pie del Anexo 1 la menciona. Lo demás no cambia. **Donde el protocolo ya se acordó, pide acuerdo y firma nuevos (numeral 10);** si falta tomar el acuerdo que pide la v1.4, se toma uno solo sobre la v1.6. Análisis: `axia-compliance/cortes/Corte - Dos huecos del canal y del protocolo.md`.

**Cambios de la v1.5 (23/12/2026, Nota de Cerebro; decisión DR-1 del usuario):** se agregan el Anexo 1 (diagrama, en dos versiones según PLANTILLA_NUM) y el Anexo 2 (documentos de referencia). Los numerales 1 a 10 no cambian. Donde haya que tomar el acuerdo nuevo que pide la v1.4, se toma ya sobre la v1.5. Regla común: `Carátula de las políticas.md`, sección 4.

**Cambios de la v1.4 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** 7.3, la Empresa tampoco designa a quien investiga si la persona señalada es de Recursos Humanos (igual que RIT, art. 81.1, y COMP-IN 5.3); 9, remite solo al numeral 10 de COMP-CD; 6 ter.2, el plazo corre desde la clasificación del caso; 6 bis.1 y 6 ter.1, las personas consejeras y el padrón se designan por acuerdo, sin atarlo al que aprobó el protocolo; 6 ter.1 a 6 ter.4 se imprimen solo con 15 o más personas trabajadoras, y 6 ter.5 aclara a quién se refieren las menciones al Subcomité. Hallazgos 9, 17, 20, 21 y 22. **Donde el protocolo ya se acordó, la v1.4 pide un acuerdo nuevo con las personas trabajadoras (numeral 10).**

**Cambios de la v1.3 (18/12/2026, a petición del usuario: sin referencias cruzadas a artículos, capítulos ni anexos del RIT, mismo criterio que COMP-CE):** 1, «desarrolla los artículos 70, 71 y 85 del Reglamento» → «desarrolla el Reglamento […] en materia de discriminación, violencia laboral, acoso y hostigamiento sexual» (arts. 70, 71 y 85); 7.4 c), 7.6 (dos veces) y 7.7, «Anexo C» → «catálogo del Reglamento» (Anexo C); 7.5, «el plazo del artículo 83» → «el plazo que fija el Reglamento» (art. 83); 7.7, «conforme al artículo 84» → «conforme al Reglamento» (art. 84). La correspondencia con el RIT se conserva en esta nota y en la especificación, no en el texto que se imprime.

**Cambios de la v1.2 (15/12/2026, Nota de Cerebro; decisión K4 del usuario en el hilo 2):** 7.7, el Comité de Integridad y Disciplina tampoco modifica la conducta del Anexo C que el acta de cierre tuvo por acreditada; solo gradúa la medida (lineamientos del Comité, COMP-CI 7.2).

**Cambios de la v1.1 (14/12/2026, aprobados por el usuario):** nuevo 6 ter.6, padrón insuficiente (encargo de Axia Plataforma del 14/12/2026; usuarios 7.2 (12)): primero se pide ampliar el padrón y, si no se amplía a tiempo, cierran dos personas de la Unidad de Atención de distinto sexo. La instalación del subcomité sigue en dos días hábiles fijos (6 ter.2); COMPLIANCE_DIAS_SUBCOMITE es el plazo del acta (7.5 y 7.6).

**Nota de Cerebro (22/12/2026, carátula aprobada por el usuario):** el título pasa a la carátula común (`Carátula de las políticas.md`), que agrega la versión y la fecha de vigencia. El texto no cambia y conserva su versión.

---

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Protocolo para prevenir la discriminación y atender la violencia laboral, el acoso y el hostigamiento sexual
- Clave: COMP-PR
- Versión: {{COMPLIANCE_PROTOCOLO_VERSION}} · Vigente desde: {{COMPLIANCE_PR_FECHA}}
- Aplica a: Todas las personas trabajadoras, en cualquier puesto o modalidad]

**1. Objeto y fundamento.** Este protocolo da cumplimiento al artículo 132, fracción XXXI, de la Ley Federal del Trabajo y desarrolla el Reglamento Interior de Trabajo de {{PATRON_RAZON_SOCIAL}} (la «Empresa») en materia de discriminación, violencia laboral, acoso y hostigamiento sexual. Es también el procedimiento de actuación y seguimiento ante la violencia laboral y el lineamiento contra la discriminación de la política de prevención de riesgos psicosociales de la Empresa. Fue acordado con las personas trabajadoras el {{COMPLIANCE_PROTOCOLO_ACUERDO_FECHA}}[SI SINDICATO = Sí] con {{SINDICATO_NOMBRE}}, titular del contrato colectivo,[FIN SI][SI SINDICATO = No] en la Comisión prevista en el Reglamento Interior de Trabajo[FIN SI].

**2. Alcance.** Aplica a todas las personas trabajadoras, cualquiera que sea su puesto o modalidad, incluido el teletrabajo, y a los hechos ocurridos en el centro de trabajo, en comisiones, en traslados por motivo del trabajo, en eventos organizados por la Empresa y por medios digitales. También aplica, en lo que corresponda, a hechos en los que intervengan personas externas: contratistas, proveedores, clientes o visitantes.

**3. Definiciones.**
a) *Hostigamiento sexual:* el ejercicio del poder, en una relación de subordinación real de la víctima frente a la persona agresora en el ámbito laboral, que se expresa en conductas verbales, físicas o ambas, relacionadas con la sexualidad de connotación lasciva.
b) *Acoso sexual:* una forma de violencia en la que, si bien no existe la subordinación, hay un ejercicio abusivo del poder que conlleva a un estado de indefensión y de riesgo para la víctima, independientemente de que se realice en uno o varios eventos.
c) *Violencia laboral:* la que ejercen las personas que tienen un vínculo laboral, independientemente de la relación jerárquica, consistente en un acto o una omisión en abuso de poder que daña la autoestima, salud, integridad, libertad y seguridad de la víctima, e impide su desarrollo y atenta contra la igualdad. Puede consistir en un solo evento dañino o en una serie de eventos cuya suma produce el daño. Incluye el acoso laboral, el hostigamiento sexual y el acoso sexual.
c bis) *Acoso laboral:* forma de violencia que se presenta en una serie de eventos que tienen como objetivo intimidar, excluir, opacar, aplanar, amedrentar o consumir emocional o intelectualmente a la víctima, causando un daño físico, psicológico, económico y laboral-profesional. Puede presentarse entre compañeros, de superiores hacia subordinados o de subordinados hacia superiores, en el centro de trabajo o fuera de él siempre que esté vinculado a la relación laboral.
d) *Discriminación:* toda distinción, exclusión o restricción que, por cualquiera de los motivos que prohíbe la ley, tenga por efecto impedir o anular el reconocimiento o el ejercicio de los derechos y la igualdad real de oportunidades.
e) *Persona afectada, persona señalada y persona investigadora:* quien presuntamente sufrió los hechos, a quien se le atribuyen y quien investiga, respectivamente.
f) *Persona consejera:* persona designada conforme al numeral 6 bis que orienta y acompaña a la persona afectada, si esta lo decide.
g) *Subcomité:* el Subcomité de Atención y Seguimiento que se instala para cada caso conforme al numeral 6 ter.
*[Nota de redacción, no se imprime (corregida en el corte 4): a) es la definición de la LGAMVLV que adopta el modelo de la STPS, porque la del art. 3o. Bis, inciso a), de la LFT no se limita a lo sexual; b) reproduce el art. 3o. Bis, inciso b), de la LFT; c) es la de la LGAMVLV que cita el modelo; c bis) es la del modelo, con base en el amparo directo 47/2013 de la Primera Sala. Corte 6 [V]: a) es el art. 13, primer párrafo, y c) el art. 10 de la «Ley General de Acceso de las Mujeres a una Vida Libre de Violencias» (nombre vigente desde la reforma del DOF 15/01/2026); b) coincide con el art. 3o. Bis, inciso b), como lo transcribe el modelo oficial.]*

**4. Principios.** La atención se rige por la dignidad, la confidencialidad, la debida diligencia, la presunción de inocencia, la imparcialidad, la no revictimización y la perspectiva de género. A la persona afectada no se le pide relatar los hechos más veces de las indispensables, no se le confronta con la persona señalada y no se cuestiona su vida privada.

**5. Prevención y lineamiento contra la discriminación.**
5.1. En la Empresa están prohibidas la discriminación, la violencia laboral, el acoso y el hostigamiento sexual, por cualquier persona y contra cualquier persona.
5.2. Las decisiones sobre contratación, salario, ascensos, capacitación, evaluación y terminación se toman con criterios objetivos relacionados con el puesto, que se documentan.
5.3. La Empresa hace los ajustes razonables que requiera una persona con discapacidad, y no pide certificados de no embarazo ni información sobre la vida privada que no sea indispensable para la relación de trabajo.
5.4. La Empresa capacita a todo su personal para prevenir y eliminar las violencias contra las mujeres y difunde cada año este protocolo y la forma de denunciar.
5.5. Las jefaturas deben actuar cuando presencien o conozcan una conducta de las que regula este protocolo, registrándola en el canal de denuncias a más tardar el día siguiente.

**6. Presentación de la queja.** La queja se presenta por {{CANAL_DENUNCIAS}}, incluso de forma anónima, o por los demás medios del procedimiento del canal de denuncias, que la registran en el canal el mismo día. La puede presentar la persona afectada o cualquier persona que conozca los hechos. No hay plazo para presentarla, sin perjuicio de los plazos que la ley fija a la Empresa para imponer medidas disciplinarias.

**6 bis. Personas consejeras.**
6 bis.1. La Empresa cuenta con al menos dos personas consejeras, preferentemente de distinto sexo, designadas por acuerdo con las personas trabajadoras: {{COMPLIANCE_PERSONAS_CONSEJERAS}}. Tienen conocimientos o capacitación en igualdad, no discriminación y atención de la violencia laboral; no tienen antecedentes de las conductas que regula este protocolo, y firman una carta compromiso de confidencialidad y apego a sus principios.
6 bis.2. La persona consejera: a) da el primer contacto y orienta a la persona afectada sobre las vías para atender su caso; b) le ayuda a registrar su queja en el canal de denuncias o, si la persona se lo pide, la registra ella misma el mismo día, sin conservar copia; c) la acompaña, si así lo pide, durante la atención de su caso; d) verifica que se cumplan las medidas de protección y avisa a la Unidad de Atención de cualquier incumplimiento o represalia.
6 bis.3. La persona consejera no investiga, no resuelve y no tiene acceso al expediente. Solo conoce lo que la persona afectada decide compartirle. La persona afectada puede elegir a cualquiera de las personas consejeras; si todas tienen un conflicto con el caso, la Unidad de Atención cumple sus funciones.

**6 ter. Subcomité de Atención y Seguimiento.**
[SI PLANTILLA_NUM ≥ 15]
6 ter.1. Por acuerdo con las personas trabajadoras se integra un padrón de personas capacitadas para formar subcomités, propuestas por partes iguales por las personas trabajadoras y por la Empresa, con al menos 40 % de personas de cada sexo.
6 ter.2. Para cada queja que se atienda conforme a este protocolo, la Unidad de Atención instala dentro de los dos días hábiles siguientes a que se clasifique como caso de este protocolo un Subcomité de Atención y Seguimiento de [SI PLANTILLA_NUM ≤ 100]tres[FIN SI][SI PLANTILLA_NUM > 100]cinco[FIN SI] integrantes del padrón, con representación de las personas trabajadoras y de la Empresa y, en lo posible, de ambos sexos. No lo integran quienes tengan relación con los hechos o con las personas involucradas, la persona consejera que acompaña el caso, la persona investigadora, la persona de enlace del canal, quienes integran el Comité de Integridad y Disciplina, ni la jefatura de cualquiera de las partes. El Subcomité se disuelve al emitir su acta de cierre.
6 ter.3. El Subcomité: a) ratifica, modifica o levanta las medidas de protección y puede proponer otras; b) recibe el informe de la persona investigadora y puede pedir, por una sola vez, que se amplíe; c) emite el acta de cierre conforme al numeral 7.6.
6 ter.4. El Subcomité resuelve por mayoría y asienta en el acta los votos disidentes. Solo conoce el informe de investigación, el acta de audiencia y las pruebas que pueden mostrarse a la persona señalada. No entrevista a la persona afectada ni la confronta con la persona señalada. Sus integrantes firman una carta compromiso de confidencialidad. La Unidad de Atención convoca, levanta el acta y la resguarda, y sustituye el mismo día hábil a quien se excuse o falte.
[FIN SI]
[SI PLANTILLA_NUM < 15]6 ter.5. Mientras la Empresa tenga menos de quince personas trabajadoras, no se instala Subcomité: el acta de cierre la emiten dos personas de la Unidad de Atención distintas de la persona investigadora, de distinto sexo cuando sea posible. Las menciones de este protocolo al Subcomité se entienden hechas a esas dos personas.[FIN SI]
[SI PLANTILLA_NUM ≥ 15]6 ter.6. Si, después de las exclusiones del numeral 6 ter.2, el padrón no alcanza para integrar el Subcomité o no queda al menos una persona propuesta por las personas trabajadoras y una propuesta por la Empresa, la Unidad de Atención pide a la Empresa, el mismo día hábil, que amplíe el padrón conforme al numeral 6 ter.1 dentro del plazo que le señale, que no puede comprometer el plazo del numeral 7.5. Si el padrón no se amplía a tiempo, el acta de cierre la emiten dos personas de la Unidad de Atención distintas de la persona investigadora y de distinto sexo, que dejan constancia de la causa.[FIN SI]
6 ter.7. Cuando el acta de cierre la emitan dos personas, estas hacen las funciones del Subcomité y deciden de común acuerdo. Si no coinciden, la Unidad de Atención llama ese mismo día a una tercera persona de su equipo, distinta de la persona investigadora y sin relación con los hechos ni con las personas involucradas, que revisa lo mismo que ellas antes de votar, y se resuelve por mayoría. Si esa persona no puede votar dentro del plazo del acta de cierre (numeral 7.5) o no se forma mayoría, prevalece la opción más favorable a la persona señalada en los hechos, la conducta o la medida disciplinaria en que no coincidan. El acta asienta el voto en contra, y el desacuerdo no amplía los plazos. Las medidas de protección no dependen de ese desacuerdo: siguen vigentes mientras se resuelve y, si es sobre ellas, continúan después del cierre y se revisan en el seguimiento de los 30 días (numeral 8).

**7. Atención.**
7.1. *Primer contacto.* La Unidad de Atención del canal de denuncias acusa recibo, informa a la persona afectada sus derechos y opciones, le ofrece el acompañamiento de una persona consejera y valora el riesgo a más tardar el día hábil siguiente a la recepción. La persona afectada puede elegir no seguir este protocolo y acudir directamente a la Procuraduría Federal de la Defensa del Trabajo, a los Centros de Conciliación, a los tribunales laborales o a las vías civil o penal; seguir este protocolo no limita esos derechos. Si la persona afectada presenta un daño físico o psicológico, se le canaliza a la institución de seguridad social o al servicio de atención que corresponda.
7.2. *Medidas de protección.* Si hay riesgo, o lo pide la persona afectada, la Unidad de Atención pide a la Empresa las medidas de protección que correspondan, que la Empresa aplica dentro del día hábil siguiente. Las medidas:
a) se consultan con la persona afectada y no le causan desventaja; cuando se requiera cambiar a una persona de área, turno o supervisión, se cambia preferentemente a la persona señalada, salvo que la afectada pida otra cosa; ninguna medida modifica las condiciones de trabajo de quien denunció sin su conformidad;
b) no son sanciones ni prejuzgan sobre los hechos;
c) no afectan salario, categoría ni prestaciones de nadie;
d) pueden consistir en la reasignación temporal de área, turno, funciones o supervisión; la restricción de contacto o de comunicaciones; la separación del centro de trabajo con goce de salario; el trabajo a distancia temporal, si el puesto lo permite y la persona lo acepta; la restricción de acceso de una persona externa, y el acompañamiento a servicios de atención médica o psicológica;
e) se revisan cuando cambian las circunstancias y concluyen con el cierre, salvo que el acta de cierre disponga otra cosa;
f) pueden incluir que se conmine a la persona señalada a abstenerse de las conductas denunciadas y acciones de sensibilización en el área.
El Subcomité ratifica, modifica o levanta las medidas que se hayan pedido antes de su instalación.
7.3. *Persona investigadora.* Investiga una persona capacitada en violencia laboral y perspectiva de género, sin relación jerárquica, personal ni de interés con las personas involucradas. Por omisión, es la Unidad de Atención. La Empresa puede designar a otra persona que cumpla estos requisitos, salvo que la persona señalada pertenezca a la dirección, a los órganos de administración o a Recursos Humanos de la Empresa, sea integrante del Comité de Integridad y Disciplina o sea la persona que la Empresa designó como enlace del canal. Quien tenga un conflicto se excusa y es sustituida el mismo día hábil, sin que se reinicien los plazos.
7.4. *Investigación.* La persona investigadora:
a) entrevista a la persona afectada, si acepta, una sola vez y en privado, salvo que sea indispensable ampliar;
b) recaba las pruebas disponibles: testimonios, documentos, mensajes, registros y lo que aporten las partes;
c) entrega a la persona señalada un aviso con los hechos que se le atribuyen, las conductas del catálogo del Reglamento que podrían actualizarse, las pruebas que pueden mostrársele y la fecha de su audiencia, entre 1 y 5 días naturales después, con su derecho a presentar pruebas y testigos y a acompañarse de una persona trabajadora de su confianza;
d) escucha a la persona señalada en la audiencia, recibe sus pruebas y levanta un acta que firman los asistentes, de la que se le entrega copia; si alguien se niega a firmar, se hace constar con dos testigos; si la persona señalada no asiste sin causa justificada, la investigación continúa con lo que obre en el expediente;
e) nunca revela quién denunció sin su consentimiento.
Si la persona señalada reconoce los hechos, se asienta en el acta de audiencia y la persona investigadora entrega de inmediato su informe al Subcomité.
7.5. *Plazo.* La persona investigadora entrega su informe al Subcomité con la anticipación necesaria para que este emita el acta de cierre y el Comité de Integridad y Disciplina notifique la medida dentro del plazo que fija el Reglamento, contado desde que la queja se recibió en el canal. El Subcomité emite el acta de cierre dentro de los {{COMPLIANCE_DIAS_SUBCOMITE}} días hábiles siguientes a la recepción del informe. Si la investigación no puede concluir en ese plazo, la persona investigadora entrega el informe en el estado en que se encuentre, con la conclusión que permitan las pruebas reunidas.
7.6. *Informe y acta de cierre.* El informe de la persona investigadora expone las pruebas, los hechos que a su juicio se acreditan y la conducta del catálogo del Reglamento que podría actualizarse. Con base en él, el Subcomité emite un acta de cierre que señala: a) los hechos que se tienen o no por acreditados, con las pruebas y razones; b) las medidas de protección que subsisten; c) las medidas de modificación de conducta que no son disciplinarias, como cursos de sensibilización para la persona señalada o su reubicación o cambio de horario sin afectar su salario; d) las medidas para el área afectada, como acciones de sensibilización y difusión del protocolo; e) la conducta del catálogo del Reglamento que se actualiza y la medida disciplinaria que propone dentro de su rango, y f) en su caso, que la conducta puede ser causa de rescisión. Si los hechos no se acreditan, el acta lo dice expresamente y precisa que ello no implica que la queja sea falsa.
7.7. *Imposición de la medida.* El Comité de Integridad y Disciplina impone la medida disciplinaria que corresponda con base en los hechos que el acta de cierre tuvo por acreditados, sin repetir la audiencia ni la investigación y sin modificar esos hechos ni la conducta del catálogo que el acta tuvo por acreditada, y la notifica en los términos del Reglamento y de los lineamientos del Comité.*[Nota de Cerebro, 15/12/2026, no se imprime: K4 del hilo 2; antes decía «sin modificar esos hechos». El Comité solo gradúa la medida dentro del rango y motiva si se aparta de la propuesta (COMP-CI 7.2 y 7.3).]* La Empresa aplica las demás medidas del acta de cierre. Si la conducta puede ser causa de rescisión, la Empresa decide conforme al Reglamento. Quien integre el Comité y tenga relación con los hechos o con las personas involucradas se excusa.
7.8. *Hechos posiblemente delictivos.* Si los hechos pueden constituir un delito, se informa a la persona afectada de su derecho a denunciarlos ante el Ministerio Público y de las instituciones que pueden apoyarla. La atención conforme a este protocolo no depende de esa denuncia.
7.9. *Persona señalada externa.* Si la persona señalada no es trabajadora de la Empresa, la Empresa adopta las medidas a su alcance: restringir su acceso o su contacto con la persona afectada, informar a su empleador o contratante y ejercer los derechos que le den los contratos.
7.10. *Persona señalada en la dirección.* Si la persona señalada tiene el control de la Empresa, no se instala Subcomité y el informe se dirige a su órgano de administración o a sus socios no involucrados. Si no los hay, se aplican las medidas de protección posibles y se informa a la persona afectada de los derechos que le da la ley.

**8. Cierre y seguimiento.** Al cierre, la persona afectada y la persona señalada reciben información sobre si los hechos se acreditaron y si se adoptaron medidas, sin el detalle de las medidas impuestas a otra persona. La Unidad de Atención contacta a la persona afectada a los 30 y a los 90 días del cierre para verificar que no hay represalias ni repetición.

**9. Prohibición de represalias y denuncia falsa.** Rige el numeral 10 del procedimiento del canal de denuncias.

**10. Revisión.** Este protocolo se revisa al menos una vez al año y cuando cambie la ley. Sus modificaciones se acuerdan con las personas trabajadoras en los mismos términos que el texto original y se difunden con acuse.

#### Anexo 1. Diagrama del protocolo

Resume este protocolo. Los números entre paréntesis remiten a sus numerales. Si difiere del texto, rige el texto.

[SI PLANTILLA_NUM ≥ 15][Diagrama: `diagramas/COMP-PR con Subcomité.html`][FIN SI]
[SI PLANTILLA_NUM < 15][Diagrama: `diagramas/COMP-PR sin Subcomité.html`][FIN SI]

#### Anexo 2. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica este protocolo.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes, tratados y normas** | |
| Ley Federal del Trabajo (DOF 01/04/1970) | Obligación de contar con el protocolo (1), definición de acoso sexual (3) y capacitación (5.4) |
| Ley General de Acceso de las Mujeres a una Vida Libre de Violencias (DOF 01/02/2007) | Definiciones de hostigamiento sexual y de violencia laboral (3) |
| Ley Federal para Prevenir y Eliminar la Discriminación (DOF 11/06/2003) | Definición de discriminación y motivos prohibidos (3, 5) |
| Convenio 190 sobre la Eliminación de la Violencia y el Acoso en el Mundo del Trabajo, de la Organización Internacional del Trabajo (DOF 19/06/2023) | Alcance a personas externas (2, 7.9) |
| NOM-035-STPS-2018, Factores de riesgo psicosocial en el trabajo-Identificación, análisis y prevención (DOF 23/10/2018) | Procedimiento de actuación y seguimiento ante la violencia laboral (1, 5, 7) |
| **Guía no obligatoria** | |
| Modelo de Protocolo para prevenir, atender y erradicar la violencia laboral en los centros de trabajo (Secretaría del Trabajo y Previsión Social, 2020) | Definición de acoso laboral (3), personas consejeras (6 bis), Subcomité (6 ter) y medidas (7) |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Conductas, medidas y plazo (1, 7.4 a 7.7) |
| Procedimiento del canal de denuncias | Presentación de la queja y prohibición de represalias (6, 9) |
| Lineamientos de integración y funcionamiento del Comité de Integridad y Disciplina | Imposición de la medida (7.7) |
| Política de prevención de riesgos psicosociales | Prevención (1, 5) |

*[Nota de redacción: la difusión del numeral 10 y del 13 de COMP-CD usa el acuse de Axia Plataforma: aviso con registro de lectura (reglas generales, 4.8). El procedimiento del canal (COMP-CD) se acusa con registro de lectura. El protocolo se acusa con **firma** (decisión del usuario, 13/12/2026, Q6), porque las conductas 52 a 55 y el derecho de defensa se apoyan en que la persona lo conocía.]*
