# Procedimiento del canal de denuncias (COMP-CD)

Hilo 1 de Axia Compliance (canal de denuncias y protocolo), con autorización del Cerebro de Axia Compliance · 14/12/2026 · Versión 1.5 (27/12/2026) · Estado: **aprobado por el usuario en revisión final el 15/12/2026**; v1.3, aceptada por el usuario el 23/12/2026 (revisión cruzada); v1.4, **definitiva**: el usuario terminó su revisión final el 23/12/2026 (tarjeta, «Sí, fusionar; quedan definitivos»), con los anexos que pidió ese día (DR-1); v1.5, **definitiva** por decisión del usuario del 27/12/2026 (tarjeta, «Sí, fusionar; quedan definitivos»; PR 217).

**Origen:** corte 7 del hilo 1, sección VII.1 (`axia-compliance/cortes/Corte - Canal de denuncias y protocolo.md`, PR 2). Se publica en main por el encargo de Axia Plataforma del 14/12/2026 para que la plataforma genere el documento. El análisis, los escenarios y el impacto en el sistema siguen en el corte.

**Nombres de variables:** los del diccionario v1.24 (encargo de Axia Plataforma del 14/12/2026): COMPLIANCE_FOLIO → EXP_FOLIO_CANAL; CC_* → COMPLIANCE_CC_*; ACTA_* → COMPLIANCE_ACTA_*; COMPLIANCE_PLANTILLA_TOTAL → PLANTILLA_NUM. REF_ART_84 se sustituyó por el número fijo del artículo del RIT (84); desde el 18/12/2026 el texto ya no cita números de artículo del RIT. Las referencias internas a P, Q y numerales remiten al corte.

**Cambio de la v1.5 (27/12/2026, Nota de Cerebro; el usuario pidió corregirlo ese día):** 3, segundo párrafo, nuevo: qué hace quien recibe una denuncia que lo señala. Misma regla que COMP-PA 5.2 e). Los demás numerales y los anexos no cambian. No pide acuerdo; se difunde con registro de lectura. Análisis: `axia-compliance/cortes/Corte - Dos huecos del canal y del protocolo.md`.

**Cambios de la v1.4 (23/12/2026, Nota de Cerebro; decisión DR-1 del usuario):** se agregan el Anexo 1 (diagrama) y el Anexo 2 (documentos de referencia). Los numerales 1 a 13 no cambian. Regla común: `Carátula de las políticas.md`, sección 4.

**Cambios de la v1.3 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** 3, el registro en el canal cumple el reporte en los mismos casos que el RIT v2.5 (art. 81.1); con un RIT anterior, u otro reglamento, se imprime la frase anterior. 4, se reconoce el acceso limitado del subcomité (COMP-PR 6 ter.4), solo con 15 o más personas trabajadoras. Hallazgos 1 y 3.

**Cambios de la v1.2 (22/12/2026, Nota de Cerebro; COMP-IN, aprobado por el usuario el mismo día):** 7.3 remite a COMP-IN. El texto anterior se conserva para las empresas que no tienen COMP-IN, incluidas las que solo tienen Axia NOMs (`Variante para clientes que solo tienen Axia NOMs.md`).

**Cambios de la v1.1 (18/12/2026, a petición del usuario: sin referencias cruzadas a artículos, capítulos ni anexos del RIT, mismo criterio que COMP-CE):** 1, «el artículo 74 del Reglamento» → «el Reglamento» (art. 74); 7.3, «la conducta del Anexo C» → «la conducta del catálogo del Reglamento», «el procedimiento del Capítulo XII» → «el procedimiento disciplinario» (arts. 76 a 86) y «el plazo del artículo 83» → «el plazo que fija el Reglamento» (art. 83); 10, «conforme al Anexo C» → «conforme al catálogo de conductas» (Anexo C). La correspondencia con el RIT se conserva en esta nota y en la especificación, no en el texto que se imprime.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen.

**Nota de Cerebro (22/12/2026, carátula aprobada por el usuario):** el título pasa a la carátula común (`Carátula de las políticas.md`), que agrega la versión y la fecha de vigencia. El texto no cambia y conserva su versión.

---

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Procedimiento del canal de denuncias
- Clave: COMP-CD
- Versión: {{COMPLIANCE_CD_VERSION}} · Vigente desde: {{COMPLIANCE_CD_FECHA}}
- Aplica a: Cualquier persona que denuncie y quienes reciben o atienden denuncias]

**1. Objeto.** Este procedimiento regula cómo se presentan, reciben, clasifican y atienden las denuncias y quejas que prevé el Reglamento Interior de Trabajo de {{PATRON_RAZON_SOCIAL}} (la «Empresa») y el mecanismo para recibir quejas y denuncias de su política de prevención de riesgos psicosociales. Desarrolla el Reglamento y no lo modifica; en caso de duda, rige el Reglamento.

**2. Quién puede denunciar y qué.** Cualquier persona, sea o no trabajadora de la Empresa, puede denunciar:
a) conductas contrarias al Reglamento Interior de Trabajo, a las políticas de la Empresa o a la ley;
b) actos de violencia laboral, acoso, hostigamiento sexual o discriminación, que se atienden conforme al protocolo de la Empresa;
c) prácticas contrarias a un entorno organizacional favorable;
d) represalias contra quien denunció o colaboró en una investigación.
También puede hacer consultas sobre las políticas de la Empresa.

**3. Medios.** Las denuncias se presentan por {{CANAL_DENUNCIAS}}, que está disponible en todo momento. También pueden presentarse por escrito ante Recursos Humanos, ante la comisión de seguridad e higiene o ante cualquier jefatura. Quien reciba una denuncia por estos medios la registra en el canal ese mismo día, tal como la recibió, sin revisarla ni investigarla, y no conserva copia. [SI RIT_MODELO_VERSION del RIT vigente ≥ 2.5]El registro en el canal sustituye cualquier otro reporte cuando los hechos sean de los que atiende el protocolo, cuando la jefatura los conozca por una denuncia que otra persona le presente, o cuando señalen a una persona de Recursos Humanos, de la Dirección o del Comité de Integridad y Disciplina, o a quien sea el enlace de la Empresa con el canal.[FIN SI][SI RIT_MODELO_VERSION del RIT vigente < 2.5 o vacía]Cuando se trate de hechos de los que atiende el protocolo, el registro en el canal sustituye cualquier otro reporte.[FIN SI]

Si una denuncia señala a quien la recibe, esta persona no la discute ni se defiende en ese momento, y ofrece a quien denuncia presentarla directamente en el canal o ante otra persona de las que pueden recibirla. Si quien denuncia no lo hace en ese momento, quien la recibió la registra ese mismo día y le entrega solo el folio; el canal no le muestra la clave que prevé el numeral 5. Con el folio, quien denuncia puede completar su denuncia directamente en el canal.

**4. Unidad de Atención.** El canal lo opera, por encargo de la Empresa, una Unidad de Atención independiente de su estructura (la «Unidad de Atención»). Solo la Unidad de Atención tiene acceso a las denuncias y a sus expedientes. Ninguna persona de la Empresa los consulta, salvo la persona investigadora que se designe en un caso concreto conforme al protocolo[SI PLANTILLA_NUM ≥ 15] y, en los casos del protocolo, quienes integren el subcomité, que conocen únicamente lo que el protocolo señala[FIN SI]. Cada consulta queda registrada. La Empresa conserva la obligación de atender las denuncias y de aplicar las medidas que procedan.

**5. Denuncia anónima.** La denuncia puede presentarse sin identificarse. El canal entrega un folio y una clave con los que la persona puede consultar el estado de su denuncia, aportar información y responder preguntas sin revelar su identidad. La clave se muestra una sola vez y no puede recuperarse; si se pierde, la persona puede presentar otra denuncia citando el folio. La Unidad de Atención no intentará identificar a quien denunció de forma anónima.

**6. Acuse y clasificación.**
6.1. Al presentar la denuncia, el canal entrega en ese momento un folio con la fecha y hora de recepción.
6.2. Dentro de los {{DIAS_ACUSE_DENUNCIA}} días hábiles siguientes, la Unidad de Atención acusa recibo e informa a la persona la categoría asignada y el siguiente paso.
6.3. La Unidad de Atención clasifica la denuncia a más tardar el día hábil siguiente a su recepción y valora si hay riesgo para alguna persona. Puede cambiar la categoría que eligió quien denunció, dejando constancia del motivo. Si una denuncia contiene hechos de distinta naturaleza, se separan en folios vinculados.

**7. Rutas.**
7.1. *Violencia, acoso, hostigamiento sexual y discriminación:* conforme al protocolo de la Empresa.
7.2. *Entorno organizacional:* la Unidad de Atención analiza la queja de forma confidencial y propone a la Empresa acciones de prevención o control, sin identificar a quien se quejó. Estas quejas no tienen efectos disciplinarios para ninguna persona. La persona que se quejó recibe respuesta dentro de los {{COMPLIANCE_DIAS_RESPUESTA_ENTORNO}} días hábiles siguientes a la recepción. Si de la queja resulta una conducta sancionable, se atiende por la ruta que corresponda.
7.3. *Incumplimientos del Reglamento, de las políticas o de la ley:* [SI COMPLIANCE_IN_VERSION ≠ vacío]la Unidad de Atención los investiga y entrega su informe a la persona que la Empresa designe como enlace, conforme al procedimiento de investigación y resolución de faltas.[FIN SI][SI COMPLIANCE_IN_VERSION = vacío]la Unidad de Atención verifica los hechos indispensables y entrega a la persona que la Empresa designe como enlace un informe con los hechos imputados, la conducta del catálogo del Reglamento que podría actualizarse, la persona señalada, las pruebas que pueden mostrársele y la fecha de recepción, para que la Empresa siga el procedimiento disciplinario del Reglamento. El informe se entrega en un plazo que permita notificar la medida dentro del plazo que fija el Reglamento, contado desde la recepción de la denuncia en el canal.[FIN SI]
7.4. *Represalias:* se atienden con prioridad, vinculadas al folio de origen, y por la ruta que corresponda a este.

**8. Confidencialidad.** La identidad de quien denuncia, de la persona afectada y de los testigos, y el contenido de las denuncias, son confidenciales. La identidad de quien denuncia no se revela a la persona señalada ni a la Empresa sin su consentimiento expreso. Los avisos que envíe el canal nunca contienen información de la denuncia. Quienes intervengan en la atención de una denuncia guardan reserva aun después de concluida.

**9. Derecho de defensa.** La persona señalada conoce los hechos que se le imputan y las pruebas en que se basan, y es escuchada antes de que se le imponga cualquier medida disciplinaria. Si los hechos no pueden darse a conocer sin revelar la identidad de quien denunció y esta persona no consiente, la denuncia se resuelve con las demás pruebas disponibles.

**10. Prohibición de represalias.** Está prohibida cualquier represalia contra quien denuncie de buena fe, contra la persona afectada o contra quien colabore en una investigación, incluidos el despido, la reducción de funciones o de salario, el cambio de condiciones, la exclusión o el trato hostil. La represalia es una falta muy grave conforme al catálogo de conductas del Reglamento. Una denuncia que no llega a acreditarse no es, por ese solo hecho, una denuncia falsa; solo es falta la denuncia falsa presentada a sabiendas.

**11. Información a quien denunció.** Al concluir, la persona que denunció recibe información sobre si los hechos se acreditaron y si se adoptaron medidas, sin el detalle de la medida impuesta a otra persona.

**11 bis. Defensa de las medidas.** Si una medida derivada de una denuncia se impugna, la Unidad de Atención entrega a quien la Empresa designe para su defensa, o a la autoridad que lo requiera, las constancias y pruebas indispensables. La identidad de quien denunció o de testigos solo se revela si es indispensable, con su consentimiento o por orden de autoridad.

**12. Datos personales.** Los datos personales de las denuncias se tratan solo para atenderlas, conforme al aviso de privacidad del canal de denuncias, disponible en {{CANAL_DENUNCIAS}}, y se conservan durante {{COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS}} años después del cierre.

**13. Difusión.** Este procedimiento se da a conocer a las personas trabajadoras con acuse y está disponible para cualquier persona en {{CANAL_DENUNCIAS}}.

#### Anexo 1. Diagrama del procedimiento

Resume este procedimiento. Los números entre paréntesis remiten a sus numerales. Si difiere del texto, rige el texto.

[Diagrama: `diagramas/COMP-CD.html`]

#### Anexo 2. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica este procedimiento.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y normas** | |
| Ley Federal del Trabajo (DOF 01/04/1970) | Plazo para imponer medidas disciplinarias (7.3) |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Confidencialidad y datos personales (8, 12) |
| Ley General de Responsabilidades Administrativas (DOF 18/07/2016) | Sistema de denuncia de la política de integridad (2, 7.3) |
| NOM-035-STPS-2018, Factores de riesgo psicosocial en el trabajo-Identificación, análisis y prevención (DOF 23/10/2018) | Mecanismo seguro y confidencial para recibir quejas y denuncias (1, 7.2, 8) |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Conductas, medidas y procedimiento disciplinario (1, 7.3, 10) |
| Protocolo para prevenir la discriminación y atender la violencia laboral, el acoso y el hostigamiento sexual | Atención de esos casos (4, 7.1) |
| Política de prevención de riesgos psicosociales | Entorno organizacional (1, 7.2) |
| [SI COMPLIANCE_IN_VERSION ≠ vacío]Procedimiento de investigación y resolución de faltas | Investigación de las demás faltas (7.3)[FIN SI] |
| Aviso de privacidad del canal de denuncias | Datos personales (12) |
