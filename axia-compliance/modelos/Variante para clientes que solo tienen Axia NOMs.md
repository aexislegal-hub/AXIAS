# Variante para clientes que solo tienen Axia NOMs

Hilo 1 de Axia Compliance (canal de denuncias y protocolo), con autorización del Cerebro de Axia Compliance · 14/12/2026 · Versión 1.5 (23/12/2026) · Estado: **aprobado por el usuario en revisión final el 15/12/2026**; la 1.2.1, aceptada por el usuario el 23/12/2026 (revisión cruzada), agrega al COMP-CD 4 el acceso limitado del subcomité; la 1.3 (Nota de Cerebro, DR-1) lleva a los anexos las sustituciones ya aprobadas; la 1.4, aprobada por el usuario el 23/12/2026 con el acta de cierre, dice a quién propone la medida el acta de cierre, porque estas empresas no tienen Comité; la 1.5, **pendiente de aprobación del usuario**, quita al Comité del protocolo por la misma razón.

**Cambios de la v1.5 (23/12/2026, Nota de Cerebro):** filas nuevas de COMP-PR 6 ter.2, 7.5, 7.7 y Anexo 1, solo si la Empresa tampoco tiene Axia RH. Con Axia RH, su Reglamento prevé el Comité y el texto no cambia. COMP-PR sigue en la v1.5: solo cambia lo que se sustituye en esta variante. **Donde ya se acordó esta variante sin Axia RH, pide un acuerdo nuevo y firma** (COMP-PR 10).

**Origen:** corte 7 del hilo 1, sección VII.4.4 (`axia-compliance/cortes/Corte - Canal de denuncias y protocolo.md`, PR 2). Se publica en main por el encargo de Axia Plataforma del 14/12/2026 para que la plataforma genere el documento. El análisis, los escenarios y el impacto en el sistema siguen en el corte.

**Nombres de variables:** los del diccionario v1.24 (encargo de Axia Plataforma del 14/12/2026): COMPLIANCE_FOLIO → EXP_FOLIO_CANAL; CC_* → COMPLIANCE_CC_*; ACTA_* → COMPLIANCE_ACTA_*; COMPLIANCE_PLANTILLA_TOTAL → PLANTILLA_NUM. REF_ART_84 se sustituyó por el número fijo del artículo del RIT (84); desde el 18/12/2026 el texto ya no cita números de artículo del RIT. Las referencias internas a P, Q y numerales remiten al corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen.

**Cambios de la v1.2 (18/12/2026, a petición del usuario: sin referencias cruzadas a artículos, capítulos ni anexos del RIT, mismo criterio que COMP-CE):** la fila «Referencias al Anexo C» (se conserva el nombre porque la especificación del canal la cita así) se ajusta a la nueva redacción de COMP-CD, COMP-PR y COMP-AC, que ya dicen «catálogo de conductas del Reglamento» en lugar de «Anexo C». La correspondencia con el RIT se conserva en esta nota y en la especificación, no en el texto que se imprime.

**Cambios de la v1.1 (14/12/2026, aprobados por el usuario):** padrón insuficiente y Empresa sin el Reglamento de Axia RH (encargo de Axia Plataforma del 14/12/2026).

---

**Condición:** la Empresa tiene Axia NOMs activa y no tiene Axia Compliance. Se generan COMP-CD y COMP-PR con estas sustituciones; todo lo demás es igual.

| Numeral | Sustitución | Por qué |
|---|---|---|
| COMP-CD 4 | «… El canal lo opera, por encargo de la Empresa, una Unidad de Atención independiente de su estructura, que recibe las denuncias, acusa recibo y las clasifica. La atención y la investigación corresponden a la persona que designe la Dirección de la Empresa para cada caso, conforme al protocolo; esa persona solo tiene acceso al expediente del caso que se le asigna[SI PLANTILLA_NUM ≥ 15] y, en los casos del protocolo, quienes integren el subcomité conocen únicamente lo que el protocolo señala[FIN SI]…» | Q1: AEXIS recibe y acusa; investiga quien designe la Dirección (usuarios 7.2 (1) y (6)) |
| COMP-CD 7.2 y 7.3 | «la Unidad de Atención» → «la persona que designe la Dirección» en el análisis y la verificación; la Unidad de Atención solo turna | Ídem |
| COMP-PR 7.1 | El primer contacto y la valoración de riesgo los hace la Unidad de Atención; desde ahí, la persona designada | La valoración de riesgo no espera a la designación |
| COMP-PR 7.3 | «Investiga la persona que designe la Dirección de la Empresa, capacitada en violencia laboral y perspectiva de género, sin relación … Si la persona señalada pertenece a la Dirección, la designación la hace el órgano de administración o los socios no involucrados.» Se omite «Por omisión, es la Unidad de Atención» | Sin AEXIS como investigador por omisión |
| COMP-PR 6 ter.2 y 6 ter.5 | Se instala el subcomité igual. Con menos de 15 personas trabajadoras: «el acta de cierre la emite la persona designada por la Dirección junto con una segunda persona que designe la Dirección, sin relación con el caso». Con padrón insuficiente (6 ter.6), igual, con personas de distinto sexo | Sin especialistas externos contratados |
| Referencias al Anexo C (COMP-CD; COMP-PR 7.4 y 7.6; acta de cierre) [SI Axia RH no activa] | «las conductas del catálogo del Reglamento» o «del catálogo de conductas del Reglamento Interior de Trabajo» (antes, «del Anexo C») → «las conductas del reglamento interior de trabajo de la Empresa». En el acta, la conducta (con su artículo) y la medida propuesta se capturan en texto conforme a ese reglamento, se omiten COMPLIANCE_ACTA_NIVEL y COMPLIANCE_ACTA_POSIBLE_RESCISION, y «Se propone al Comité de Integridad y Disciplina la medida» → «Se propone a la Empresa la medida» | Sin el RIT de Axia RH no hay catálogo, nivel ni tabla de rescisión que citar (usuarios 7.2 (14)) |
| COMP-PR 6 ter.2, exclusiones [SI Axia RH no activa] | «… la persona de enlace del canal, quienes decidan la medida conforme al numeral 7.7, ni la jefatura de cualquiera de las partes» | Sin Comité; quien decide la medida sigue sin resolver sobre los hechos |
| COMP-PR 7.5 [SI Axia RH no activa] | «… para que este emita el acta de cierre y la Empresa notifique la medida dentro del plazo que fija el Reglamento…» | Sin Comité |
| COMP-PR 7.7 [SI Axia RH no activa] | «La Dirección de la Empresa impone la medida disciplinaria que corresponda con base en los hechos que el acta de cierre tuvo por acreditados, sin repetir la audiencia ni la investigación y sin modificar esos hechos ni la conducta que el acta tuvo por acreditada, y la notifica en los términos del Reglamento. La Empresa aplica las demás medidas del acta de cierre. Si la conducta puede ser causa de rescisión, la Empresa decide conforme al Reglamento. Quien haya investigado el caso o tenga relación con los hechos o con las personas involucradas no interviene en la decisión; si se trata de la Dirección, decide el órgano de administración o los socios no involucrados.» | Sin Comité ni lineamientos, decide la Dirección. Se conserva la separación entre quien investiga y quien decide |
| COMP-PR 8 | El seguimiento a 30 y 90 días lo hace la persona designada | Ídem |
| Aviso del canal, 5 | «… y, en su caso, la persona designada para atender e investigar el caso concreto…» | Coherencia con el acceso |
| COMP-CD, Anexo 1 | En los recuadros 7.2 y 7.3, «La Unidad de Atención» → «La persona que designe la Dirección» | Coherencia con 7.2 y 7.3 |
| COMP-PR, Anexo 1 | Segunda columna: «Unidad de Atención y persona designada». Recuadro 8: «La persona designada informa a ambas partes y da seguimiento a los 30 y 90 días». Con menos de 15 personas trabajadoras, tercera columna: «Persona designada y otra persona que designe la Dirección (6 ter.5)» | Coherencia con 7.1, 7.3, 6 ter.5 y 8 |
| COMP-PR, Anexo 1 [SI Axia RH no activa] | Cuarta columna: «Empresa». Recuadro 7.7: «La Dirección impone la medida y la notifica. La Empresa aplica las demás del acta» | Coherencia con 7.7 |
| COMP-PR, Anexo 2 | Se omite el renglón de los lineamientos del Comité | COMP-CI no se genera sin Axia Compliance |

**Riesgos que conviene que el cliente conozca (en la entrega, no en el documento):** la persona que designa la Dirección es de la Empresa, así que la independencia es menor; en casos contra la Dirección depende de que exista un órgano de administración no involucrado. Ofrecer la investigación de AEXIS como servicio adicional resuelve ambos riesgos.

**Encargo:** que la generación elija la variante con LINEA_ESTADO (Axia Compliance no activa y Axia NOMs activa) y que COMPLIANCE_INVESTIGADOR_DESIGNADO sea obligatorio por folio en esta variante.
