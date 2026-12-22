# Corte — Canal de denuncias y protocolo

Hilo 1 de Axia Compliance · Corte 8, versión final · 15/12/2026 · Estado: **aprobado por el usuario en revisión final el 15/12/2026**.

**Cambios del corte 8 (14/12/2026):** los textos de VII se publicaron en main como modelos (`axia-compliance/modelos/`, PR 7 y PR 8), con autorización del Cerebro y a petición del usuario. En VII se aplican los nombres del diccionario v1.24 (EXP_FOLIO_CANAL, COMPLIANCE_CC_*, COMPLIANCE_ACTA_*, PLANTILLA_NUM; el art. 84 del RIT con número fijo). Respuestas a los encargos de Axia Plataforma del 14/12/2026, aprobadas por el usuario: COMP-PR 6 ter.6 (padrón insuficiente: primero se pide ampliarlo y, si no se amplía a tiempo, cierran dos personas de la Unidad de Atención de distinto sexo); carta compromiso con firma electrónica de la plataforma con código, autógrafa o e.firma, folio COMP-CC y conservación mientras dure la función y COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS años más; acta de cierre con folio COMP-AC; variante solo Axia NOMs para la Empresa sin el RIT de Axia RH; instalación del subcomité en dos días hábiles fijos (COMPLIANCE_DIAS_SUBCOMITE es el plazo del acta). Las secciones VIII y IX conservan los nombres con que se pidieron.

**Cambios del corte 7 (13/12/2026):** piezas que faltaban para cerrar el modelo maestro (apartado VII.4): carta compromiso (VII.4.1), acta de cierre del subcomité (VII.4.2), formato de queja (VII.4.3), variante para clientes que solo tienen Axia NOMs (VII.4.4) y preguntas de comprobación de las capacitaciones (VII.4.5). Variables nuevas en VIII y encargos 23 a 27 en IX.

**Cambios del corte 6 (13/12/2026):**
- Respuestas de Axia RH (RIT, cambio 13) y Axia Plataforma (usuarios v1.8, 7.2; diccionario v1.22 y v1.23) aplicadas: nombres definitivos `DENUNCIAS_ENLACE`, `DENUNCIAS_ENLACE_SUPLENTE`, `CANAL_DENUNCIAS_PLATAFORMA`, `COMPLIANCE_FECHA_RECEPCION` y `COMPLIANCE_FECHA_LIMITE_NOTIFICACION`; FD-6 y `FD6_CONFORMIDAD`; acta 6.11 del RIT.
- Atendidos los cuatro encargos de Axia RH para esta línea (sección XI).
- C4 se cierra: el art. 4 del RIT sí contiene la regla del acuse.
- `COMPLIANCE_DIAS_MARGEN_CIERRE` se retira: `COMPLIANCE_DIAS_MARGEN_COMITE` ya está registrada, así que se conserva su nombre y se pide cambiar su valor a 10 (de 8 a 14).
- Encargos nuevos derivados de los cortes 4 y 5 (subcomité y persona consejera), que todavía no llegaban a las otras líneas (IX).
- Verificaciones de Q7 (II.1 y X).

**Cambios del corte 5 (13/12/2026):** el usuario confirmó Q8 (en Empresas con menos de 15 personas trabajadoras no hay subcomité y cierran el caso dos personas de la Unidad de Atención, distintas de quien investigó) y Q9 (subcomité de 3 integrantes hasta 100 personas trabajadoras y de 5 a partir de 101).

**Cambios del corte 4 (13/12/2026):** decisión del usuario: coexisten con el Comité de Integridad y Disciplina una **persona consejera** y un **subcomité paritario** que se instala solo para cada caso del protocolo, no es permanente y cuyos integrantes cambian (P18 a P20). Cotejo con el texto oficial del Modelo de Protocolo de la STPS (marzo de 2020), que el usuario cargó (P21). Corregida la definición de hostigamiento sexual: es la de la LGAMVLV que adopta el modelo, no la del art. 3o. Bis de la LFT. Nueva definición de acoso laboral. Plazos de P4 reajustados para que quepa la sesión del subcomité. Aviso de privacidad, 5, ajustado.

**Cambios del corte 3 (13/12/2026):** el usuario confirmó Q5 (conservación de 5 años después del cierre; capacitación de todo el personal al ingreso y cada año) y aprobó el ajuste de COMP-PO-035, 6.2 (ruta de entorno organizacional sin efectos disciplinarios). No quedan preguntas abiertas al usuario en este corte; siguen las verificaciones [PV] de Q7.

**Cambios del corte 2 (13/12/2026):** el usuario confirmó Q1 (clientes solo de Axia NOMs), Q2 (plazo desde la recepción en el canal), Q3 (acuerdo en la Comisión del RIT o con el sindicato), Q4 (aviso de privacidad propio del canal) y Q6 (firma del protocolo). Nuevo apartado VII.3 con el aviso de privacidad del canal. `RAZON_SOCIAL` sustituida por el nombre canónico `PATRON_RAZON_SOCIAL`. Q5 quedó abierta (resuelta en el corte 3).

Base: registro de decisiones v1.1 (D1 a D5), mapa v1.1, `base-comun/`, RIT v1.9 (arts. 4, 9, 11, 22, 49 a 51, 59 a 61, 70 a 86, transitorio quinto, Anexo C y tablas 9 y 9.1), versión propia de la política psicosocial (COMP-PO-035), especificación NOM-035 v1.2 (secciones 10, 11, 14 y caso 43) y Axia Plataforma (decisión 37; notificaciones 5.1; bitácora 2.4; componentes de campo 3.2).

Marcas: **[S#]** supuesto mío, por confirmar · **[V]** fuente verificada en este corte · **[PV]** por verificar · **[OBL]** obligación legal · **[BP]** buena práctica · **[EST]** decisión estratégica.

---

## I. Diagnóstico ejecutivo

1. **Lo que exige la ley y hoy no existe en la familia Axia.** El protocolo del art. 132, fr. XXXI, de la LFT y el mecanismo de quejas de la NOM-035 (8.1 b) son obligaciones vigentes para toda empresa. El RIT ya remite a ambos (arts. 71, 72, 74 y 85), y la NOM-035 deja N035-14 «Por determinar» hasta que esta línea lo resuelva. Sin estos documentos, las remisiones del RIT quedan vacías y las conductas 52 a 55 del Anexo C no tienen procedimiento.
2. **El riesgo más serio es de plazo, no de redacción.** La acción para disciplinar prescribe en un mes desde que el patrón conoce la falta (LFT, art. 517, fr. I) [V], y existe un criterio de tribunales colegiados según el cual la investigación interna no suspende ese plazo [PV]. Como la denuncia llega a AEXIS, que opera el canal por cuenta de la Empresa, un tribunal puede tomar la fecha de recepción en el canal como fecha de conocimiento. El diseño debe caber en ese mes contado desde la recepción (propuesta P4).
3. **El protocolo debe acordarse con las personas trabajadoras.** El art. 132, fr. XXXI, dice «implementar, en acuerdo con los trabajadores» [V]. Un protocolo emitido solo por la Empresa es impugnable en una inspección. Propongo acreditarlo con un acta de la Comisión del RIT (P15).
4. **Hay obligación nueva desde el 16/01/2026.** La reforma de igualdad sustantiva (DOF 15/01/2026, reforma 51 de la LFT) [V] añadió al art. 16 que las personas empleadoras deben capacitar a su personal para prevenir y eliminar las violencias contra las mujeres, y reformó los arts. 2, 3 y 56. Entró en vigor al día hábil siguiente de su publicación [V]. Esto convierte en obligación una capacitación que antes era buena práctica (encargo para Axia CYA).
5. **Arquitectura propuesta:** dos documentos para el cliente y un canal único.
   - **Procedimiento del canal de denuncias** (COMP-CD): reglas comunes a toda denuncia, categorías, ruta ordinaria y ruta de entorno organizacional.
   - **Protocolo para prevenir la discriminación y atender la violencia laboral, el acoso y el hostigamiento sexual** (COMP-PR): prevención (con el lineamiento contra la discriminación de la NOM-035, 8.2 a 2), atención, investigación, medidas de protección y cierre. Es el «procedimiento de actuación y seguimiento» de la NOM-035, 8.2 g 2.
   - Separarlos permite que solo el protocolo pase por el acuerdo con las personas trabajadoras, y que el canal se ajuste sin reabrir ese acuerdo.
6. **La versión propia de la política psicosocial (COMP-PO-035) necesita un ajuste:** las quejas por prácticas opuestas al entorno organizacional favorable (carga de trabajo, falta de reconocimiento, comunicación) no son faltas disciplinarias. Hoy el 6.2 las manda «conforme al procedimiento del canal» sin distinguir. Propongo una ruta de entorno organizacional que termina en acciones del programa de la NOM-035, no en sanciones (P2 y apartado VI.3).
7. **Contradicción nueva (C5 propuesta):** el art. 81.1 del RIT y la conducta 43 obligan a la jefatura a reportar las faltas graves «a Recursos Humanos y al Comité» al día siguiente. En los casos del protocolo eso choca con D1 y con la decisión 37, porque Recursos Humanos no debe conocer el expediente. Propuesta en P3.

---

## II. Análisis jurídico (Etapa 1)

### II.1 Fuentes y lo que exigen

| Fuente | Qué exige | Tipo | Estado de la verificación |
|---|---|---|---|
| LFT, art. 132, fr. XXXI | Implementar, en acuerdo con los trabajadores, un protocolo para prevenir la discriminación por razones de género y atender casos de violencia y acoso u hostigamiento sexual | [OBL] | [V] texto vigente (última reforma de la LFT, DOF 14/05/2026) |
| LFT, art. 133, fr. XII y XIII | Prohibido al patrón o sus representantes realizar actos de hostigamiento o acoso sexual, y permitirlos o tolerarlos en el centro de trabajo | [OBL] | [V]. La fr. XIII es la que hace exigible una atención efectiva: no basta tener el protocolo |
| LFT, art. 3o. Bis | Definiciones de hostigamiento (con subordinación) y acoso sexual (sin subordinación, con ejercicio abusivo de poder) | [OBL] | [V]. El protocolo las usa tal cual |
| LFT, arts. 2, 3, 16 y 56 (DOF 15/01/2026) | Entorno libre de violencias y discriminación; igualdad sustantiva; **capacitar al personal para prevenir y eliminar las violencias contra las mujeres** (art. 16) | [OBL] | [V] reforma 51 de la LFT; vigente desde el día hábil siguiente a su publicación. No encontré un plazo de adecuación para los particulares |
| LFT, art. 47, fr. VIII; art. 51, fr. II | Rescisión por hostigamiento o acoso sexual (de la persona trabajadora o del patrón y sus representantes) | [OBL] | [V] |
| LFT, art. 517, fr. I | La acción para despedir y para disciplinar prescribe en un mes, desde el día siguiente a que el patrón conoce la causa o la falta | [OBL] | [V] |
| Criterio de tribunales colegiados: «Prescripción de un mes para sancionar a los trabajadores, si el patrón debe realizar una investigación administrativa. Iniciará al día siguiente de que el patrón conozca la falta, y no hasta que la investigación concluya» | Que la investigación no suspende el plazo | Criterio judicial | [PV] Tras una segunda búsqueda, solo aparece el rubro en una base privada (vLex), sin registro digital ni tribunal; el Semanario Judicial no abre desde este entorno. El diseño ya no depende de él: el usuario decidió contar el plazo desde la recepción (Q2), que es el escenario más estricto |
| LFT, art. 994, fr. VI | Multa al patrón que cometa actos de discriminación, realice actos de hostigamiento sexual o **tolere o permita** actos de acoso u hostigamiento sexual, entre otros supuestos | Sanción | [V] en fuente secundaria (mley.mx) y citada por el modelo oficial de la STPS. **Corrección:** no sanciona la falta del protocolo, sino la tolerancia; por eso importa que el protocolo funcione. La falta del protocolo (art. 132, fr. XXXI) cae en la multa general del art. 1002 [PV, fuente periodística]. No se fijan cifras en el texto |
| NOM-035-STPS-2018, 5.7 a a d | Difundir la política, las medidas contra prácticas opuestas al entorno favorable y la violencia laboral, y los mecanismos para quejas y denuncias | [OBL] | [V] |
| NOM-035, 8.1 b | Disponer de **mecanismos seguros y confidenciales** para recibir quejas por prácticas opuestas al entorno organizacional favorable y para denunciar actos de violencia laboral | [OBL] | [V] |
| NOM-035, 8.2 a 2 | Lineamientos para prohibir la discriminación y fomentar la equidad y el respeto | [OBL] | [V] |
| NOM-035, 8.2 g 1 a 3 | Sensibilizar sobre la violencia laboral; **procedimientos de actuación y seguimiento y capacitar a quien los aplica**; informar cómo denunciar | [OBL] | [V] |
| LGAMVLV, hoy «Ley General de Acceso de las Mujeres a una Vida Libre de Violencias» (última reforma DOF 15/01/2026) | Violencia laboral (art. 10) y sus conductas (art. 11); hostigamiento y acoso sexual (art. 13) | Definiciones | [V] texto vigente. COMP-PR, 3 a) y c), las toma de aquí |
| NOM-035, 4.12 | Definición de violencia laboral: hostigamiento, acoso o malos tratos que pueden dañar la integridad o la salud | Definición | [V]. COMP-PR usa la de la LGAMVLV, más amplia y que incluye la de la NOM |
| Modelo de Protocolo de la STPS (marzo de 2020) | Principios (dignidad, ambiente saludable, igualdad de oportunidades, confidencialidad, debida diligencia, no revictimización); persona consejera (3.6); Comité de Atención y Seguimiento según tamaño, con al menos 40 % de un mismo sexo (3.7); derecho de la presunta víctima a elegir la vía (3.8); medidas de protección (3.9) y de modificación de conducta (3.10); acta de cierre (3.11) | Modelo que propone la STPS «para facilitar» el cumplimiento del art. 132, fr. XXXI (cap. 2); no es norma obligatoria | [V] texto oficial cargado por el usuario el 13/12/2026. Cotejo en P21. Cita como fundamento el art. 994, fr. VI, de la LFT |
| Convenio 190 de la OIT | Violencia y acoso en el trabajo, incluidos terceros | Tratado | En vigor para México desde el 06/07/2023 [V en fuentes secundarias: OIT México, despachos]. Lo cita el modelo de la STPS (3.2) para incluir a terceros |
| RIT, arts. 70, 71, 74, 79, 81 a 85 y Anexo C (conductas 27, 28, 42, 52 a 55) | Igualdad; protocolo; canal con acuse en DIAS_ACUSE_DENUNCIA; Comité; ruta grave; medidas provisionales con goce; plazo de 30 días naturales; el Comité solo impone la medida en casos del protocolo | Instrumento interno | [V] |
| LGRA, art. 25 (política de integridad de personas morales) | Sistemas adecuados de denuncia hacia el interior y hacia las autoridades, y procesos disciplinarios con consecuencias concretas | Atenuante en responsabilidad administrativa por faltas graves de particulares; no es obligación general | [V] fracción IV (mley.mx, fuente secundaria) |
| LFPDPPP (DOF 20/03/2025; última reforma DOF 14/11/2025) | Art. 8: consentimiento expreso y por escrito para datos sensibles. Art. 9: excepciones al consentimiento, entre ellas la disposición jurídica (fr. I) y la orden de autoridad (fr. VII). Autoridad: Secretaría Anticorrupción y Buen Gobierno (art. 2, fr. XV) | [OBL] | [V] texto vigente (diputados.gob.mx). El art. 9 no excluye los datos sensibles de sus excepciones, pero tampoco lo dice expresamente: la base sin consentimiento del aviso es sostenible, no indiscutible. No encontré publicado el reglamento |
| CNPP, art. 222 | Toda persona que conozca un hecho probablemente delictivo debe denunciarlo; la sanción expresa es para servidores públicos | Por valorar | [V] (mley.mx). No hay sanción concreta para particulares. El protocolo informa y acompaña; no obliga a la persona afectada a denunciar ni lo hace por ella sin su consentimiento |

### II.2 Lo que el diseño debe resolver para ser acreditable

- **Existencia y validez del protocolo:** acuerdo con las personas trabajadoras (P15), difusión con acuse (RIT, art. 4, segundo párrafo, y conducta 21; C4 cerrada el 13/12/2026), capacitación de quien lo aplica (NOM-035, 8.2 g 2).
- **Eficacia:** plazos que quepan en el mes del art. 517 (P4); audiencia de la persona denunciada dentro de la investigación, para que el Comité no tenga que repetirla (P5).
- **Seguridad y confidencialidad del mecanismo:** acceso solo de la Unidad de Atención y bitácora (decisión 37; bitácora 2.4); seguimiento de denuncias anónimas sin revelar identidad (P8).
- **Prueba en juicio o inspección:** acuse con folio y fecha, acta de audiencia firmada, informe de investigación y acta de cierre motivados, constancia de medidas de protección, constancia de difusión y estadística anual.

### II.3 Diferencias entre lo que declaran los instrumentos y lo que debe ejecutarse

| Instrumento | Declara | Falta para ejecutarlo |
|---|---|---|
| RIT, art. 74 | Acuse en DIAS_ACUSE_DENUNCIA días hábiles | Quién acusa, cómo se acusa a un anónimo, qué pasa después del acuse |
| RIT, art. 71 | Medidas de protección inmediatas | Catálogo, quién las decide, quién las ejecuta, con qué límites |
| RIT, art. 85 | El Comité solo impone la medida | Con qué documento, si repite la audiencia, en qué plazo |
| RIT, art. 81.1 | La jefatura reporta a RH y al Comité | Qué hace cuando la falta es de las del protocolo (C5) |
| RIT, art. 83 | 30 días naturales desde que la jefatura conoce | Cómo se computa cuando la falta llega por el canal y nadie con mando la conocía (P4) |
| COMP-PO-035, 6.2 | Las demás quejas, por el canal | Que las quejas de entorno organizacional no son disciplinarias (P2) |

---

## III. Depuración (Etapa 2)

No hay texto previo del usuario para este documento; la depuración se aplica a lo que **no** propongo incluir:

| Contenido habitual en protocolos | Decisión | Por qué |
|---|---|---|
| Comité de Atención y Seguimiento paritario del modelo STPS | **Se incluye, ajustado** (decisión del usuario, 13/12/2026; corte 1 lo excluía) | Como subcomité que se instala para cada caso, con integrantes tomados de un padrón y sin funciones que dupliquen a la persona investigadora (investiga) ni al Comité de Integridad y Disciplina (impone la medida disciplinaria). Ver P19 y P20 |
| Persona consejera del modelo STPS | **Se incluye** (decisión del usuario, 13/12/2026) | Primer contacto y acompañamiento dentro del centro de trabajo, con el tacto que una unidad externa no tiene. No investiga ni resuelve. Ver P18 |
| Declaraciones de «cero tolerancia» sin consecuencia | **No se incluye** | Promesa sin mecanismo; si no se cumple, se usa en contra de la Empresa. Se sustituye por la consecuencia concreta: conductas 52 a 55 del Anexo C y rescisión cuando proceda |
| Definiciones de cada tipo de violencia de la LGAMVLV | **Solo las que operan** | Se usan las del art. 3o. Bis de la LFT y una definición funcional de violencia laboral y discriminación. Las demás no cambian la ruta ni la medida |
| Sanciones propias del protocolo | **No se incluye** | Las sanciones solo salen del Anexo C (RIT, art. 77). El protocolo remite |
| Plazos de investigación de 30 a 90 días que traen muchos modelos | **Se rechaza** | Rebasan el mes del art. 517 y dejan a la Empresa sin acción disciplinaria (P4) |
| Obligación de la víctima de denunciar penalmente o de «agotar» el protocolo | **Se rechaza** | Contraria a sus derechos; el protocolo informa y acompaña, no condiciona |

---

## IV. Matriz de propuestas (Etapa 3)

### P1. Unidad de Atención del Canal [EST, deriva de la decisión 37]
- **Problema:** los documentos que recibe el cliente no llevan marca AEXIS, pero la persona que denuncia debe saber quién recibe su denuncia y que es independiente de la Empresa.
- **Cambio:** el texto crea la figura «Unidad de Atención del Canal» («la Unidad de Atención»), que opera por encargo de la Empresa una persona o entidad independiente de su estructura. En el sistema, la Unidad de Atención es AEXIS (perfil de la decisión 37). La Empresa conserva la obligación de implementar el protocolo y atender los casos.
- **Beneficio:** independencia acreditable sin nombre comercial en el documento; si la Empresa cambia de operador, el texto no cambia.

### P2. Categorías y rutas [EST, D1]
| Categoría | Contenido | Ruta | Termina en |
|---|---|---|---|
| A. Violencia y acoso | Violencia laboral, acoso laboral, acoso y hostigamiento sexual, discriminación (conductas 27, 28, 52, 53, 54 cuando el hecho es de esta naturaleza) | **Protocolo** (COMP-PR) | Informe de conclusión al Comité, que solo impone la medida (art. 85) |
| B. Entorno organizacional | Prácticas opuestas al entorno organizacional favorable de la NOM-035 que no son una conducta del Anexo C (cargas, jornadas, falta de reconocimiento, comunicación, conflictos sin violencia) | **Entorno organizacional** (COMP-CD) | Acciones del programa de la NOM-035 o respuesta motivada; nunca sanción |
| C. Incumplimiento del RIT o de políticas | Cualquier otra conducta del Anexo C | **Ordinaria** (RIT, arts. 80 y 81) | Paquete de hechos a la persona de enlace; la Empresa sigue el FD-1 o el FD-4 |
| D. Integridad y anticorrupción | Conflictos de interés no declarados, regalos, fraude, probidad, trato con autoridades (conductas 40, 41, 56, 58, 59) | **Ordinaria** con verificación preliminar | Paquete de hechos; aviso a la Dirección si puede haber responsabilidad de la persona moral |
| E. Represalias | Represalia contra quien denunció o colaboró (conducta 55) | **La misma ruta del caso de origen**, vinculada a su folio, con prioridad | Medida de protección inmediata y paquete o informe |
| — Consulta | Preguntas sobre políticas o derechos, sin hecho denunciado | Respuesta de la Unidad de Atención | Cierre como consulta |

La persona que denuncia elige la categoría; la Unidad de Atención la reclasifica con motivo y deja constancia. Una denuncia puede tener hechos de dos categorías: se divide en dos folios vinculados.

### P3. Puertas de entrada y conflicto con el art. 81.1 (C5) [OBL + EST]
- **Puertas:** formulario de la plataforma (portal y enlace público para personas externas), código QR del área (componentes de campo 3.2), escrito ante Recursos Humanos, comisión de seguridad e higiene, jefatura que recibe un relato verbal. Toda puerta distinta del formulario registra la denuncia en el canal el mismo día, sin revisarla, y no conserva copia (D1).
- **Problema C5:** el art. 81.1 del RIT obliga a la jefatura a reportar «a Recursos Humanos y al Comité» las faltas graves al día siguiente, y la conducta 43 sanciona no hacerlo. Si la falta es de acoso, ese reporte expone a la víctima ante RH y contradice la decisión 37.
- **Propuesta (encargo para Axia RH):** cuando la falta sea de la categoría A, el registro en el canal a más tardar al día siguiente cumple el art. 81.1 y excluye la conducta 43. Redacción sugerida para el art. 81.1: «… Cuando los hechos sean de los que atiende el protocolo del artículo 71, el reporte se hace por el canal de denuncias, con lo que se cumple este numeral.»
- **Riesgo si no se corrige:** jefaturas sancionadas por proteger la confidencialidad, o víctimas expuestas por cumplir el RIT.

### P4. Plazos y prescripción [OBL, el punto más delicado]
- **Problema:** un mes desde que el patrón conoce la falta (art. 517, fr. I) [V]; la investigación no suspende el plazo según un criterio de colegiados [PV]; el art. 83 del RIT da 30 días naturales desde que la jefatura o quien tenga mando conoce. La denuncia llega a AEXIS, que actúa por cuenta de la Empresa.
- **Alternativas:**
  1. *Contar desde que la persona de enlace recibe el informe.* Da más tiempo a la investigación, pero un tribunal puede considerar que el conocimiento de quien opera el canal por encargo de la Empresa es conocimiento de la Empresa. Si pierde ese argumento, la Empresa pierde la medida disciplinaria y la rescisión.
  2. **Contar desde la recepción en el canal (recomendada).** Escenario conservador: todo el procedimiento cabe en el mes.
- **Diseño recomendado:**
  - **Fecha de recepción** (FR): la que registra el canal, sea cual sea la puerta.
  - **Límite de notificación** (LN): el menor entre FR + 30 días naturales y el mismo día del mes siguiente a FR (la misma regla que ya usa el RIT, 4.3, solo que desde FR).
  - **Acuse:** automático con folio en el momento de la recepción; acuse de admisión con categoría y siguiente paso dentro de DIAS_ACUSE_DENUNCIA días hábiles (art. 74).
  - **Clasificación y valoración de riesgo:** a más tardar el día hábil siguiente a FR. Si hay riesgo para una persona, la Unidad de Atención pide medidas de protección ese mismo día.
  - **Ruta ordinaria (C y D):** paquete de hechos a la persona de enlace dentro de COMPLIANCE_DIAS_PAQUETE (3 días hábiles) desde FR. Si la denuncia necesita verificación preliminar, el plazo no puede rebasar LN − 15 días naturales, para que quepan FD-1, audiencia y FD-3.
  - **Protocolo (A) (ajustado en el corte 4):** el informe de la persona investigadora se entrega al subcomité a más tardar en LN − COMPLIANCE_DIAS_MARGEN_COMITE (10 días naturales; corte 6: se conserva el nombre registrado y se pide subir el valor de 7 a 10). El subcomité emite el acta de cierre dentro de COMPLIANCE_DIAS_SUBCOMITE (3 días hábiles), y el Comité emite y notifica el FD-3 dentro de LN. En la práctica, la investigación dispone de unos 20 días naturales.
  - **Si la investigación no puede concluir a tiempo** (persona denunciada incapacitada, testigos no localizables, hechos complejos): la Unidad de Atención entrega en la fecha límite un informe en el estado en que esté, con la conclusión que permitan las pruebas. Si no hay elementos para acreditar la falta, lo dice. La Empresa conserva las medidas que no son disciplinarias (reorganización sin perjuicio, capacitación, medidas de no repetición), que no prescriben con el art. 517.
- **Encargo para Axia RH:** que el expediente disciplinario acepte origen «Canal de denuncias», con `EXP_FECHA_RECEPCION_CANAL` = FR (antes, `EXP_FECHA_CONOCIMIENTO`, que no existe; Nota de Cerebro del 21/12/2026, encargo de Axia RH del 19/12/2026) y el límite de notificación calculado desde FR; que el art. 83 diga «… o desde que la denuncia se recibió en el canal, lo que ocurra primero».
- **Decisión del usuario (13/12/2026, Q2):** se cuenta desde la recepción en el canal.
- **Riesgo residual:** el mes es corto para investigaciones complejas de acoso. Es un límite legal, no de diseño. Lo explico una vez y no vuelvo a plantearlo salvo hecho nuevo.

### P5. Audiencia en la investigación del protocolo; el Comité no la repite [OBL, RIT arts. 76, 81 y 85]
- **Problema:** el art. 81 exige FD-1 y audiencia ante el Comité en faltas graves; el art. 85 dice que en casos del protocolo el Comité solo impone la medida. Si el Comité repite la audiencia, revictimiza y consume el plazo; si nadie da audiencia, la medida es impugnable (art. 76: ninguna medida sin escuchar antes).
- **Cambio:** la persona investigadora entrega a la persona denunciada un **aviso de hechos del protocolo** (equivalente al FD-1: hechos, conductas que podrían actualizarse, pruebas que se le pueden mostrar, fecha de audiencia entre 1 y 5 días naturales, derecho a pruebas, testigos y a acompañarse de una persona trabajadora de su confianza) y levanta el **acta de audiencia del protocolo** (equivalente al FD-2). El Comité emite el FD-3 con base en el acta de cierre del subcomité (P19).
- **Encargo para Axia RH:** confirmar que en casos del protocolo el FD-3 se genera sin FD-1 ni FD-2 propios, con referencia al folio del canal, y que el art. 81 lo prevea.

### P6. Persona investigadora [OBL en cuanto a capacitación; D3]
- AEXIS investiga por omisión. La Empresa puede designar por excepción a una persona propia que cumpla: capacitación en violencia laboral y perspectiva de género, sin relación jerárquica ni personal con las personas involucradas, sin interés en el resultado, y carta de confidencialidad.
- **Siempre investiga AEXIS** cuando la persona denunciada es integrante de la Dirección, del órgano de administración, el Administrador de la Empresa, la persona de enlace o integrante del Comité.
- Si la persona denunciada o denunciante es de AEXIS, investiga otra persona de AEXIS (decisión 37).
- La persona investigadora se excusa si surge un conflicto; la Unidad de Atención la sustituye el mismo día hábil y el plazo no se reinicia.
- **Por verificar:** fuente formal de la formación con perspectiva de género. No encontré una norma que fije contenido u horas para particulares; el art. 16 reformado exige capacitar a todo el personal y la NOM-035, 8.2 g 2, a quien aplica el procedimiento.

### P7. Medidas de protección [OBL, RIT arts. 71 y 82]
- **Criterios:** se consultan con la persona afectada; no le causan desventaja (si alguien cambia de área o turno, es preferentemente la persona denunciada, salvo que la afectada pida otra cosa); no son sanciones ni afectan salario, categoría o prestaciones; son temporales y se revisan al cerrar.
- **Catálogo:** reasignación temporal de área, turno, funciones o supervisión; cambio de la cadena de reporte; separación del centro con goce de salario; trabajo a distancia temporal si el puesto lo permite y la persona afectada lo acepta; restricción de contacto y de comunicaciones; acompañamiento a servicios de atención (IMSS u otros); restricción de acceso a una persona externa.
- **Ejecución:** la Unidad de Atención pide la medida a la persona de enlace diciendo qué medida y a qué persona, sin el motivo (D2). La Empresa la ejecuta como medida provisional del art. 82 dentro de un día hábil y confirma en el sistema.
- **Encargo para Axia RH (ya pedido, 13/12/2026, inciso c):** que el art. 82 aplique también antes de que se abra el procedimiento disciplinario.

### P8. Anonimato, confidencialidad y derecho de defensa [OBL + escenario crítico]
- La denuncia anónima recibe folio y una clave para dar seguimiento y responder preguntas por el mismo canal, sin revelar identidad (requisito para Axia Plataforma).
- **Tensión:** la persona denunciada tiene derecho a conocer los hechos y las pruebas para defenderse. Si los hechos solo pueden mostrarse revelando a quien denunció, la Unidad de Atención pide su consentimiento. Sin consentimiento:
  - se investiga con las demás pruebas (testigos, documentos, registros);
  - si no bastan, el informe concluye «no acreditado con pruebas que puedan mostrarse a la persona denunciada», sin sanción;
  - las medidas de prevención y protección siguen procediendo.
- El aviso a la persona denunciada nunca dice quién denunció, aunque se acrediten los hechos.

### P9. Denuncia falsa y denuncia no acreditada [OBL]
- Solo la denuncia falsa **a sabiendas** es falta (conducta 42). La falta de pruebas, el error o la percepción distinta no lo son. El informe debe decirlo expresamente para evitar el efecto inhibidor.
- La denuncia falsa a sabiendas se trata como un folio nuevo de categoría C, con su propio paquete de hechos.

### P10. Represalias y seguimiento [OBL + BP]
- Prohibición del art. 74 y conducta 55 (muy grave).
- **[BP]** La Unidad de Atención contacta a la persona afectada (si se identificó) a los 30 y a los 90 días del cierre para preguntar si ha sufrido represalias. Esto crea evidencia de debida diligencia ante una inspección.

### P11. Informe a la Empresa (desarrollo de D2) [EST]
- **Tablero de la persona de enlace:** folio, categoría, estado y fechas límite; sin nombres ni hechos hasta el informe.
- **Momento 1, medidas de protección (FD-6 del RIT, 6.10):** qué medida, a quién, desde cuándo, hasta cuándo si se fija, y si la persona a quien se aplica la pidió o la acepta (`FD6_CONFORMIDAD`). La Unidad de Atención no pide medidas que cambien las condiciones de quien denunció sin su conformidad (RIT, art. 82).
- **Momento 2, cierre:**
  - ruta ordinaria: paquete de hechos (hechos imputados, conducta del Anexo C, persona denunciada, pruebas que se le pueden mostrar, FR);
  - protocolo: acta de cierre del subcomité (P19) con hechos acreditados o no, pruebas, conducta del Anexo C, medida propuesta dentro del rango, medidas de no repetición y la fecha límite LN;
  - **contenido mínimo para abrir el expediente en Axia RH (encargo de Axia RH del 13/12/2026):** persona denunciada; hechos con fecha, hora y lugar si constan; conductas del Anexo C; pruebas que se le pueden mostrar; folio del canal; fecha de recepción; ruta (protocolo u ordinaria) y, en la del protocolo, fechas del aviso de hechos y de la audiencia del protocolo.
- **Nunca:** identidad de quien denuncia sin su consentimiento; datos sensibles innecesarios (salud, vida sexual) más allá de lo que exige describir la conducta.
- **Informe anual agregado [BP]** a la Dirección: número de folios por categoría, tiempos, medidas, sin datos que identifiquen. Sirve como evidencia de N035-14, del tablero de cumplimiento y de una política de integridad (LGRA, art. 25, fr. IV).
- **A quien denunció:** acuse, admisión, y al cierre si los hechos se acreditaron o no y si se adoptaron medidas, sin el detalle de la sanción (protección de datos de la persona sancionada).

### P12. Personas externas [OBL, art. 74 «cualquier persona»; Convenio 190, en vigor desde el 06/07/2023]
- **Denuncia de una persona externa** (contratista, proveedor, cliente, visitante, candidata): se recibe igual. Su aviso de privacidad es el del canal (P16).
- **Persona denunciada externa:** la Empresa no la disciplina. Medidas: restricción de acceso o de contacto, aviso a su empleador o contratante, y lo que permita el contrato. Se liga a la cláusula de contratistas (D4) para que el contrato prevea retirar a la persona.

### P13. Renuncia, baja o incapacidad durante la investigación [escenario]
- **Renuncia de la persona denunciada:** la investigación sigue hasta el informe para decidir medidas de no repetición y dejar constancia; no hay FD-3. El expediente se conserva.
- **Renuncia de la persona afectada:** la investigación sigue si hay elementos; se le ofrece seguir participando.
- **Incapacidad de la persona denunciada:** la audiencia se reprograma una vez; si no cabe en el plazo, se aplica la regla de P4.

### P14. Persona denunciada en la cúspide [escenario]
- Si es la persona física titular de la Empresa o quien controla la persona moral, el Comité y la persona de enlace están subordinados. El protocolo prevé:
  - investigación siempre por AEXIS;
  - informe al órgano de administración o a los socios, si existen y no están involucrados;
  - si no hay órgano independiente: medidas de protección posibles e información a la persona afectada sobre sus derechos (rescisión del art. 51, fr. II, inspección del trabajo, Procuraduría de la Defensa del Trabajo, vía penal).
- Debe decirse con claridad: el protocolo no puede sancionar al patrón persona física.

### P15. Acuerdo con las personas trabajadoras (art. 132, fr. XXXI) [OBL]
- **Confirmado por el usuario (13/12/2026, Q3).** El acuerdo se acredita con un acta de la Comisión del RIT (RIT, art. 87; módulo CMR de Axia RH), que ya tiene representación de las personas trabajadoras. Con contrato colectivo, con el sindicato titular.
- Las modificaciones posteriores al protocolo requieren el mismo acuerdo; los ajustes del procedimiento del canal (COMP-CD) no.
- **Alternativa:** consulta abierta con constancia de comentarios. Más débil: «acuerdo» no es «consulta».
- **Por verificar con Axia RH:** que el acta de la Comisión del RIT pueda incluir este punto, o si se necesita un formato propio.

### P16. Datos personales y conservación [OBL]
- Acceso mínimo: solo la Unidad de Atención y, por excepción, la persona investigadora designada en su caso (encargo ya pedido a Axia Plataforma). Bitácora de cada consulta.
- **Aviso de privacidad del canal:** las personas externas y las anónimas no están cubiertas por el aviso de personas trabajadoras. El aviso de reportes por QR (Axia RH) cubre a externos, pero solo en reportes del área. **Confirmado por el usuario (13/12/2026, Q4):** aviso propio del canal, en el apartado VII.3.
- **Conservación (confirmada por el usuario el 13/12/2026, Q5):** el expediente de denuncia se conserva COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS (5) años desde el cierre, y el paquete o informe que recibe la Empresa sigue la regla del expediente disciplinario (ANIOS_CONSERVACION_DISCIPLINARIOS). Fila para la tabla de conservación de Axia Plataforma.

### P17. Capacitación (encargo de Axia CYA) [OBL]
| Capacitación | Destinatarios | Periodicidad | Fuente | Tipo |
|---|---|---|---|---|
| Prevención de las violencias contra las mujeres y del acoso y hostigamiento sexual | Todo el personal | Al ingreso y cada año (confirmado por el usuario el 13/12/2026) | LFT, art. 16 (DOF 15/01/2026) | [OBL] (periodicidad: [BP]) |
| Sensibilización sobre violencia laboral | Personas trabajadoras, directivos, gerentes y supervisores | Con la difusión de la política | NOM-035, 8.2 g 1 | [OBL] |
| Aplicación del protocolo | Persona investigadora designada por la Empresa, persona de enlace, integrantes del Comité | Antes de actuar y cada dos años [S4] | NOM-035, 8.2 g 2 | [OBL] |
| Recepción de denuncias sin revictimizar | Jefaturas, RH, comisión de seguridad e higiene (puertas de entrada) | Anual [S4] | Protocolo modelo STPS | [BP] |

Las periodicidades de las otras tres filas siguen como propuesta [S4]; Axia CYA puede ajustarlas en su catálogo. Preguntas de comprobación: las propone el siguiente corte, cuando el usuario apruebe el texto.

### P18. Persona consejera [decisión del usuario, 13/12/2026; modelo STPS 3.6]
- **Por qué:** la Unidad de Atención es externa e independiente, pero no está en el centro de trabajo. La persona afectada necesita a alguien cercano, con tacto y conocimiento del lugar, que la oriente y la acompañe. El modelo de la STPS la prevé como «actor estratégico».
- **Designación:** al menos dos por Empresa, preferentemente de distinto sexo, y al menos una por centro de trabajo cuando la plantilla lo permita. Se nombran en el acta de acuerdo del protocolo (P15) y se pueden sustituir de la misma forma. Perfil del modelo (3.6.1): capacitación en igualdad, no discriminación y atención de violencia laboral; escucha activa; sin antecedentes de las conductas del protocolo. Firman carta compromiso (Anexo 1 del modelo, adaptado).
- **Funciones:**
  - primer contacto y orientación sobre las vías: el protocolo, la Procuraduría Federal de la Defensa del Trabajo, los Centros de Conciliación, los tribunales laborales y las vías penal y civil (modelo 3.8);
  - ayudar a la persona afectada a registrar su queja en el canal, o registrarla ella misma el mismo día si la persona se lo pide, sin conservar copia (D1). Esto sustituye el plazo de cinco días hábiles del modelo, 3.6.2 g: es más estricto;
  - acompañar a la persona afectada, si esta lo pide, en su entrevista y en las comunicaciones con la Unidad de Atención;
  - verificar en el centro de trabajo que se cumplan las medidas de protección y avisar a la Unidad de Atención de cualquier incumplimiento o represalia.
- **Lo que no hace:** no investiga, no integra el subcomité del caso en que acompaña, no vota y no recibe el expediente. Solo conoce lo que la persona afectada le comparte y, con su autorización, el estado del folio.
- **Conflicto de interés:** la persona afectada elige a otra persona consejera. Si todas tienen conflicto, o la persona señalada es su superior jerárquico (escenario que advierte el modelo, 3.6.2), la Unidad de Atención cumple esa función.
- **Clasificación:** [BP] respaldada por el modelo de la STPS; [EST] por decisión del usuario.

### P19. Subcomité de Atención y Seguimiento [decisión del usuario, 13/12/2026; modelo STPS 3.7 y 3.11]
- **Por qué:** el usuario advierte que el Comité de Integridad y Disciplina puede tener un sesgo de género. Un órgano paritario y con equilibrio de sexos, que se instala solo para cada caso, reduce ese riesgo y acerca el protocolo al modelo de la STPS, que es el referente de una inspección.
- **Padrón:** en el acta de acuerdo del protocolo (P15) se aprueba un padrón de personas capacitadas. La mitad la propone la representación de las personas trabajadoras y la otra mitad la Empresa, con al menos 40 % de cada sexo (modelo 3.7.1). El padrón se renueva cuando se renueve el acuerdo y se puede ampliar en cualquier momento por la misma vía. Quienes integran el padrón firman la carta compromiso y reciben la capacitación del 8.2 g 2 de la NOM-035 antes de actuar.
- **Instalación por caso:** al admitir una queja de la categoría A, la Unidad de Atención instala el subcomité dentro de los dos días hábiles siguientes, con integrantes del padrón sin relación con los hechos ni con las personas involucradas:
  - 3 integrantes en Empresas de hasta 100 personas trabajadoras y 5 en las de más de 100 (confirmado por el usuario el 13/12/2026, Q9; simplifica el modelo, que fija la integración por centro de trabajo);
  - con representación de las personas trabajadoras y de la Empresa y, cuando el padrón lo permita, con integrantes de ambos sexos;
  - no pueden integrarlo: la persona consejera que acompaña el caso, la persona investigadora, la persona de enlace del canal, quienes integran el Comité de Integridad y Disciplina, ni la jefatura de cualquiera de las partes;
  - se disuelve al emitir el acta de cierre. Cada caso puede tener integrantes distintos.
- **Funciones (las del modelo que no duplican a otros órganos):**
  1. ratificar, modificar o levantar las medidas de protección que la Unidad de Atención pidió de urgencia, y proponer otras (modelo 3.9). La Unidad de Atención las sigue pidiendo de inmediato, sin esperar al subcomité;
  2. recibir el informe de la persona investigadora y, si lo considera necesario, pedir una sola vez que se amplíe, por ejemplo con más testigos (modelo, diagrama 2, «mayor información»), sin rebasar los plazos de P4;
  3. emitir el **acta de cierre** (modelo 3.11): hechos que se tienen o no por acreditados y sus razones; medidas de modificación de conducta que no son disciplinarias (cursos de sensibilización, reubicación o cambio de horario sin perjuicio salarial) y medidas de clima organizacional para el área (modelo 3.10.2); la conducta del Anexo C que se actualiza y la medida disciplinaria que propone dentro de su rango; y, si procede, la recomendación de que la Empresa valore la rescisión (RIT, art. 84).
- **Reglas de funcionamiento:** la Unidad de Atención es la secretaría técnica (convoca, levanta el acta y la resguarda). Sesiona con todos sus integrantes; si alguien se excusa o falta, la Unidad de Atención lo sustituye con otra persona del padrón ese mismo día hábil. Resuelve por mayoría y el voto disidente se asienta en el acta. No entrevista a la persona afectada ni la confronta con la señalada (no revictimización, modelo 3.8 y diagrama 2).
- **Acceso a la información:** solo el informe de investigación, el acta de audiencia y las pruebas que pueden mostrarse a la persona señalada, en la plataforma, con bitácora y sin descarga. Nunca la identidad de un tercero que denunció sin su consentimiento. Es una **excepción a la decisión 37** que necesita encargo a Axia Plataforma.
- **Empresas con menos de 15 personas trabajadoras (confirmado por el usuario el 13/12/2026, Q8):** el modelo no exige comité en ese caso (3.7.1). Con plantillas tan pequeñas, un subcomité interno expone a todas las partes. Propongo que el acta de cierre la emitan dos personas de la Unidad de Atención, de distinto sexo cuando sea posible, distintas de quien investigó, y que la persona consejera siga acompañando. 

### P20. Cómo encaja con D3 y con los arts. 71, 79 y 85 del RIT (reparto de funciones)
| Función | Quién | Fundamento |
|---|---|---|
| Primer contacto, orientación y acompañamiento | Persona consejera | P18; modelo 3.6 |
| Recepción, acuse, valoración de riesgo, medidas urgentes, secretaría técnica | Unidad de Atención | D1; decisión 37; RIT, art. 74 |
| Investigación y audiencia de la persona señalada | Persona investigadora (AEXIS por omisión) | D3; RIT, arts. 71 y 76 |
| Hechos acreditados, medidas no disciplinarias, propuesta de medida disciplinaria | Subcomité de Atención y Seguimiento | P19; modelo 3.11 |
| Imposición de la medida disciplinaria del Anexo C (FD-3) | Comité de Integridad y Disciplina, sin revisar los hechos | RIT, arts. 79 y 85 |
| Rescisión | La Empresa | RIT, arts. 77.4 y 84 |
| Ejecución de medidas de protección y no disciplinarias | La Empresa, por la persona de enlace | D2; RIT, art. 82 |

- **D3 se conserva:** sigue investigando una persona investigadora capacitada y el Comité de Integridad y Disciplina solo impone la medida. El subcomité se coloca entre ambos: valora lo investigado, pero no investiga ni sanciona.
- **Art. 85 del RIT:** dice que el Comité impone la medida «con base en el resultado de esa investigación». El resultado pasa a ser el acta de cierre del subcomité. El texto del RIT admite esa lectura sin reforma; conviene que Axia RH lo confirme (encargo).
- **Art. 79 del RIT:** la regla de excusa del Comité se mantiene. Además, nadie del Comité integra el subcomité, para que la misma persona no valore los hechos y después imponga la medida.
- **Diferencia con el modelo que se conserva:** en el modelo, el comité decide también la terminación de la relación (3.10.2 e) y sus decisiones son «definitivas y obligatorias» (3.3 y 3.11). Aquí la medida disciplinaria sale solo del Anexo C y la impone el Comité (RIT, art. 77), y la rescisión la decide la Empresa (art. 84). El subcomité propone; no puede imponer sanciones que el RIT no prevé. Lo mismo aplica al «apercibimiento privado» del modelo (3.10.2 f): equivale a una amonestación, así que solo procede como medida del Anexo C.

### P21. Cotejo con el texto oficial del modelo de la STPS
| Punto del modelo | Corte 3 | Ajuste del corte 4 |
|---|---|---|
| Definición de hostigamiento sexual: la de la LGAMVLV, con «connotación lasciva», porque la del art. 3o. Bis de la LFT no lo limita a lo sexual (cap. 1, B) | Atribuía la definición al art. 3o. Bis | Se cita la LGAMVLV, art. 13 (nombre vigente: «… a una Vida Libre de Violencias»; verificado en el corte 6) |
| Definición de acoso laboral con base en el amparo directo 47/2013 de la Primera Sala (cap. 1, B, y 3.5) | No existía | Se agrega |
| Alcance: incluye a proveedores, contratistas o clientes como sujetos activos (3.2) | Ya previsto (P12) | Sin cambio |
| Derecho de la presunta víctima a elegir la vía y a acudir a PROFEDET, Centros de Conciliación o tribunales (3.8) | Solo se mencionaba la vía penal | Se agrega a la orientación de la persona consejera y a COMP-PR 7.1 |
| Canalización a la institución de seguridad social si hay daño físico o psicológico (diagrama 2) | Previsto como medida | Se agrega como paso de la atención |
| Persona señalada que reconoce su responsabilidad (3.8, después del diagrama) | No previsto | Se agrega: el subcomité puede emitir el acta de cierre sin esperar a que concluya la investigación |
| Medidas de protección, incluido cambiar a la presunta víctima si lo pide, y conminar a la persona señalada (3.9) | Previsto, salvo conminar | Se agrega conminar a abstenerse |
| Medidas de modificación de conducta y de clima organizacional (3.10) | Solo «medidas de no repetición» | Se desarrollan en el acta de cierre (P19) |
| Plan de trabajo de sensibilización y capacitación (Anexo 2) | P17 | Sin cambio; lo concreta Axia CYA |
| Guías de entrevista y formato de queja (Anexos 3 y 4) | No previsto | Insumo para la persona investigadora y para el formulario del canal (Axia Plataforma); no se imprimen en el protocolo |
| El comité «emite y adopta» el protocolo (3.7.2) | No aplica | No se adopta: el protocolo se acuerda en la Comisión del RIT o con el sindicato (Q3). Un subcomité por caso no puede emitirlo |

### P22. Pruebas para defender la medida en juicio [OBL; encargo de Axia RH del 13/12/2026]
- **Problema:** en la ruta del protocolo, la Empresa impone la medida o rescinde sin tener el expediente, que conserva la Unidad de Atención. Ante una demanda, a la Empresa le corresponde probar la causa. Sin las pruebas, pierde.
- **Cambio:** cuando la Empresa necesite defender una medida disciplinaria o una rescisión derivadas de una denuncia, la Unidad de Atención entrega a la persona que la Empresa designe para su defensa, o directamente a la autoridad que lo requiera, las constancias y pruebas indispensables: aviso de hechos, acta de audiencia, informe de investigación, acta de cierre y pruebas que se mostraron a la persona señalada. Las reglas:
  - la identidad de quien denunció y de testigos que no consintieron se entrega solo si es indispensable para la defensa y con su consentimiento, o por orden de autoridad (LFPDPPP, art. 9, fr. VII);
  - si se necesita el testimonio de la persona afectada o de testigos, la Unidad de Atención les pide su conformidad y les informa de sus derechos;
  - la entrega queda en la bitácora, con lo entregado y a quién;
  - lo entregado a la Empresa no se integra al expediente laboral fuera de lo que exija el juicio.
- **Contrato AEXIS–cliente:** esta obligación debe constar en él (Axia Plataforma, usuarios 7.2 (8)).
- **Riesgo residual:** si la persona afectada no consiente en declarar y no hay otras pruebas, la medida puede caer en juicio. Es la tensión entre proteger a la víctima y probar la causa. El diseño la reduce pidiendo, desde la investigación, pruebas que no dependan solo de su testimonio (P8).

---

## V. Escenarios (Etapa 4)

| Escenario | Qué prevé el diseño | Dónde |
|---|---|---|
| Denuncia anónima | Folio y clave para seguimiento; investigación con otras pruebas; sin consentimiento, no acreditado si no hay prueba mostrable | P8; COMP-CD, 5 |
| Denuncia falsa a sabiendas | Folio nuevo categoría C; conducta 42; no acreditado no es falso | P9 |
| Persona denunciada es jefatura | Medida de protección sobre la línea de reporte; investigación por AEXIS si es de Dirección | P6, P7 |
| Persona denunciada integra el Comité | Se excusa (art. 79); investiga AEXIS | P6 |
| Integrante del padrón del subcomité involucrado o con relación con las partes | No se le convoca; se sustituye con otra persona del padrón el mismo día hábil | P19 |
| Persona consejera con conflicto o subordinada a la persona señalada | La persona afectada elige otra; si no hay, la Unidad de Atención cumple esa función | P18 |
| Persona señalada reconoce los hechos | Acta de cierre anticipada | P21; COMP-PR 7.4 |
| Persona involucrada es de AEXIS | Otra persona de AEXIS; retiro de acceso (decisión 37) | P6 |
| Persona denunciada es la cúspide | Órgano de administración o información de derechos | P14 |
| Represalias | Folio vinculado con prioridad; seguimiento a 30 y 90 días | P10 |
| Conflicto de interés de quien investiga | Excusa y sustitución el mismo día hábil, sin reinicio del plazo | P6 |
| Falta de evidencia | «No acreditado», con medidas preventivas | P4, P8 |
| Prescripción | Todo cabe en el mes contado desde FR; informe en el estado que guarde | P4 |
| Renuncia durante la investigación | Sigue hasta el informe; sin FD-3 | P13 |
| Inspección | Acta de acuerdo, constancias de difusión, capacitación, estadística anual, bitácora | P11, P15, P17 |
| Requerimiento de autoridad | AEXIS lo comunica a la Empresa y entrega lo que la autoridad pida en sus términos, sin ampliar (contrato AEXIS–cliente) | Encargo ya pedido a Axia Plataforma |
| Hechos posiblemente delictivos | Información a la persona afectada sobre la vía penal y acompañamiento; no se condiciona el protocolo | COMP-PR, 7.8 |
| Queja de entorno organizacional que revela una conducta | Reclasificación a A o C con constancia | P2 |
| Denuncia contra persona externa | Restricción de acceso, aviso a su empleador, contrato | P12 |
| Cambio normativo | Revisión del protocolo con el mismo acuerdo; el canal se ajusta solo | P15 |

---

## VI. Estrategia documental (Etapa 5)

| Instrumento | Qué regula | Qué toma de este hilo |
|---|---|---|
| RIT (Axia RH) | Conductas y medidas (Anexo C), ruta disciplinaria, Comité | Remisión de los arts. 71, 74 y 85; ajustes de 81.1 (C5), 83 (FR) y 82 (antes del procedimiento) |
| COMP-CD | Toda denuncia: puertas, categorías, confidencialidad, anonimato, represalias, ruta ordinaria y de entorno | Nuevo |
| COMP-PR | Prevención, lineamiento contra la discriminación, atención de la categoría A, investigación, medidas y cierre | Nuevo; requiere acuerdo con las personas trabajadoras |
| COMP-PO-035 | Política psicosocial | Ajuste de 6.2 (VI.3) |
| Documento del Comité (hilo 2) | Integración, excusa, sesión válida con dos | Debe prever la imposición de la medida con el acta de cierre del subcomité, sin nueva audiencia ni revisión de los hechos (P5, P20) |
| Política de TIC (hilo 3) | Supervisión del correo y cuentas | La investigación puede pedir información de cuentas institucionales solo conforme a esa política |
| Cláusula con contratistas (D4) | Contratistas | Retiro de la persona externa denunciada (P12) |
| Axia CYA | Capacitación | P17 |
| Axia Plataforma | Canal, perfiles, bitácora, conservación, avisos | Seguimiento anónimo, tablero del enlace, reglas de plazo |

### VI.3 Ajuste propuesto a COMP-PO-035, 6.2

Sustituir el tercer guion («las demás quejas se atienden conforme al procedimiento del canal de denuncias;») por:

> - las quejas por prácticas opuestas al entorno organizacional favorable que no constituyan una falta se analizan de forma confidencial y se atienden con acciones de prevención y control, sin efectos disciplinarios para nadie; la persona que se quejó recibe respuesta en {{COMPLIANCE_DIAS_RESPUESTA_ENTORNO}} días hábiles;
> - las demás denuncias se atienden conforme al procedimiento del canal de denuncias;

Y añadir al primer guion: «… en {{DIAS_ACUSE_DENUNCIA}} días hábiles». **Aprobado por el usuario el 13/12/2026.** Lo aplica el Cerebro en `modelos/`; el hilo no modifica ese archivo.

---

## VII. Redacción propuesta (Etapa 6)

Convenciones: Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA; las marcas no se imprimen.

### VII.1 Procedimiento del canal de denuncias (COMP-CD)

**PROCEDIMIENTO DEL CANAL DE DENUNCIAS**

**1. Objeto.** Este procedimiento regula cómo se presentan, reciben, clasifican y atienden las denuncias y quejas que prevé el artículo 74 del Reglamento Interior de Trabajo de {{PATRON_RAZON_SOCIAL}} (la «Empresa») y el mecanismo para recibir quejas y denuncias de su política de prevención de riesgos psicosociales. Desarrolla el Reglamento y no lo modifica; en caso de duda, rige el Reglamento.

**2. Quién puede denunciar y qué.** Cualquier persona, sea o no trabajadora de la Empresa, puede denunciar:
a) conductas contrarias al Reglamento Interior de Trabajo, a las políticas de la Empresa o a la ley;
b) actos de violencia laboral, acoso, hostigamiento sexual o discriminación, que se atienden conforme al protocolo de la Empresa;
c) prácticas contrarias a un entorno organizacional favorable;
d) represalias contra quien denunció o colaboró en una investigación.
También puede hacer consultas sobre las políticas de la Empresa.

**3. Medios.** Las denuncias se presentan por {{CANAL_DENUNCIAS}}, que está disponible en todo momento. También pueden presentarse por escrito ante Recursos Humanos, ante la comisión de seguridad e higiene o ante cualquier jefatura. Quien reciba una denuncia por estos medios la registra en el canal ese mismo día, tal como la recibió, sin revisarla ni investigarla, y no conserva copia. Cuando se trate de hechos de los que atiende el protocolo, el registro en el canal sustituye cualquier otro reporte.

**4. Unidad de Atención.** El canal lo opera, por encargo de la Empresa, una Unidad de Atención independiente de su estructura (la «Unidad de Atención»). Solo la Unidad de Atención tiene acceso a las denuncias y a sus expedientes; ninguna persona de la Empresa los consulta, salvo la persona investigadora que se designe en un caso concreto conforme al protocolo. Cada consulta queda registrada. La Empresa conserva la obligación de atender las denuncias y de aplicar las medidas que procedan.

**5. Denuncia anónima.** La denuncia puede presentarse sin identificarse. El canal entrega un folio y una clave con los que la persona puede consultar el estado de su denuncia, aportar información y responder preguntas sin revelar su identidad. La clave se muestra una sola vez y no puede recuperarse; si se pierde, la persona puede presentar otra denuncia citando el folio. La Unidad de Atención no intentará identificar a quien denunció de forma anónima.

**6. Acuse y clasificación.**
6.1. Al presentar la denuncia, el canal entrega en ese momento un folio con la fecha y hora de recepción.
6.2. Dentro de los {{DIAS_ACUSE_DENUNCIA}} días hábiles siguientes, la Unidad de Atención acusa recibo e informa a la persona la categoría asignada y el siguiente paso.
6.3. La Unidad de Atención clasifica la denuncia a más tardar el día hábil siguiente a su recepción y valora si hay riesgo para alguna persona. Puede cambiar la categoría que eligió quien denunció, dejando constancia del motivo. Si una denuncia contiene hechos de distinta naturaleza, se separan en folios vinculados.

**7. Rutas.**
7.1. *Violencia, acoso, hostigamiento sexual y discriminación:* conforme al protocolo de la Empresa.
7.2. *Entorno organizacional:* la Unidad de Atención analiza la queja de forma confidencial y propone a la Empresa acciones de prevención o control, sin identificar a quien se quejó. Estas quejas no tienen efectos disciplinarios para ninguna persona. La persona que se quejó recibe respuesta dentro de los {{COMPLIANCE_DIAS_RESPUESTA_ENTORNO}} días hábiles siguientes a la recepción. Si de la queja resulta una conducta sancionable, se atiende por la ruta que corresponda.
7.3. *Incumplimientos del Reglamento, de las políticas o de la ley:* la Unidad de Atención verifica los hechos indispensables y entrega a la persona que la Empresa designe como enlace un informe con los hechos imputados, la conducta del Anexo C que podría actualizarse, la persona señalada, las pruebas que pueden mostrársele y la fecha de recepción, para que la Empresa siga el procedimiento del Capítulo XII del Reglamento. El informe se entrega en un plazo que permita notificar la medida dentro del plazo del artículo 83 del Reglamento, contado desde la recepción de la denuncia en el canal.
7.4. *Represalias:* se atienden con prioridad, vinculadas al folio de origen, y por la ruta que corresponda a este.

**8. Confidencialidad.** La identidad de quien denuncia, de la persona afectada y de los testigos, y el contenido de las denuncias, son confidenciales. La identidad de quien denuncia no se revela a la persona señalada ni a la Empresa sin su consentimiento expreso. Los avisos que envíe el canal nunca contienen información de la denuncia. Quienes intervengan en la atención de una denuncia guardan reserva aun después de concluida.

**9. Derecho de defensa.** La persona señalada conoce los hechos que se le imputan y las pruebas en que se basan, y es escuchada antes de que se le imponga cualquier medida disciplinaria. Si los hechos no pueden darse a conocer sin revelar la identidad de quien denunció y esta persona no consiente, la denuncia se resuelve con las demás pruebas disponibles.

**10. Prohibición de represalias.** Está prohibida cualquier represalia contra quien denuncie de buena fe, contra la persona afectada o contra quien colabore en una investigación, incluidos el despido, la reducción de funciones o de salario, el cambio de condiciones, la exclusión o el trato hostil. La represalia es una falta muy grave conforme al Anexo C del Reglamento. Una denuncia que no llega a acreditarse no es, por ese solo hecho, una denuncia falsa; solo es falta la denuncia falsa presentada a sabiendas.

**11. Información a quien denunció.** Al concluir, la persona que denunció recibe información sobre si los hechos se acreditaron y si se adoptaron medidas, sin el detalle de la medida impuesta a otra persona.

**11 bis. Defensa de las medidas.** Si una medida derivada de una denuncia se impugna, la Unidad de Atención entrega a quien la Empresa designe para su defensa, o a la autoridad que lo requiera, las constancias y pruebas indispensables. La identidad de quien denunció o de testigos solo se revela si es indispensable, con su consentimiento o por orden de autoridad.

**12. Datos personales.** Los datos personales de las denuncias se tratan solo para atenderlas, conforme al aviso de privacidad del canal de denuncias, disponible en {{CANAL_DENUNCIAS}}, y se conservan durante {{COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS}} años después del cierre.

**13. Difusión.** Este procedimiento se da a conocer a las personas trabajadoras con acuse y está disponible para cualquier persona en {{CANAL_DENUNCIAS}}.

### VII.2 Protocolo (COMP-PR)

**PROTOCOLO PARA PREVENIR LA DISCRIMINACIÓN Y ATENDER LA VIOLENCIA LABORAL, EL ACOSO Y EL HOSTIGAMIENTO SEXUAL**

**1. Objeto y fundamento.** Este protocolo da cumplimiento al artículo 132, fracción XXXI, de la Ley Federal del Trabajo y desarrolla los artículos 70, 71 y 85 del Reglamento Interior de Trabajo de {{PATRON_RAZON_SOCIAL}} (la «Empresa»). Es también el procedimiento de actuación y seguimiento ante la violencia laboral y el lineamiento contra la discriminación de la política de prevención de riesgos psicosociales de la Empresa. Fue acordado con las personas trabajadoras el {{COMPLIANCE_PROTOCOLO_ACUERDO_FECHA}}[SI SINDICATO = Sí] con {{SINDICATO_NOMBRE}}, titular del contrato colectivo,[FIN SI][SI SINDICATO = No] en la Comisión prevista en el Reglamento Interior de Trabajo[FIN SI].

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
6 bis.1. La Empresa cuenta con al menos dos personas consejeras, preferentemente de distinto sexo, designadas en el mismo acuerdo que aprobó este protocolo: {{COMPLIANCE_PERSONAS_CONSEJERAS}}. Tienen conocimientos o capacitación en igualdad, no discriminación y atención de la violencia laboral; no tienen antecedentes de las conductas que regula este protocolo, y firman una carta compromiso de confidencialidad y apego a sus principios.
6 bis.2. La persona consejera: a) da el primer contacto y orienta a la persona afectada sobre las vías para atender su caso; b) le ayuda a registrar su queja en el canal de denuncias o, si la persona se lo pide, la registra ella misma el mismo día, sin conservar copia; c) la acompaña, si así lo pide, durante la atención de su caso; d) verifica que se cumplan las medidas de protección y avisa a la Unidad de Atención de cualquier incumplimiento o represalia.
6 bis.3. La persona consejera no investiga, no resuelve y no tiene acceso al expediente. Solo conoce lo que la persona afectada decide compartirle. La persona afectada puede elegir a cualquiera de las personas consejeras; si todas tienen un conflicto con el caso, la Unidad de Atención cumple sus funciones.

**6 ter. Subcomité de Atención y Seguimiento.**
6 ter.1. En el acuerdo que aprobó este protocolo se integra un padrón de personas capacitadas para formar subcomités, propuestas por partes iguales por las personas trabajadoras y por la Empresa, con al menos 40 % de personas de cada sexo.
6 ter.2. Para cada queja que se atienda conforme a este protocolo, la Unidad de Atención instala dentro de los dos días hábiles siguientes a su admisión un Subcomité de Atención y Seguimiento de [SI PLANTILLA_NUM ≤ 100]tres[FIN SI][SI PLANTILLA_NUM > 100]cinco[FIN SI] integrantes del padrón, con representación de las personas trabajadoras y de la Empresa y, en lo posible, de ambos sexos. No lo integran quienes tengan relación con los hechos o con las personas involucradas, la persona consejera que acompaña el caso, la persona investigadora, la persona de enlace del canal, quienes integran el Comité de Integridad y Disciplina, ni la jefatura de cualquiera de las partes. El Subcomité se disuelve al emitir su acta de cierre.
6 ter.3. El Subcomité: a) ratifica, modifica o levanta las medidas de protección y puede proponer otras; b) recibe el informe de la persona investigadora y puede pedir, por una sola vez, que se amplíe; c) emite el acta de cierre conforme al numeral 7.6.
6 ter.4. El Subcomité resuelve por mayoría y asienta en el acta los votos disidentes. Solo conoce el informe de investigación, el acta de audiencia y las pruebas que pueden mostrarse a la persona señalada. No entrevista a la persona afectada ni la confronta con la persona señalada. Sus integrantes firman una carta compromiso de confidencialidad. La Unidad de Atención convoca, levanta el acta y la resguarda, y sustituye el mismo día hábil a quien se excuse o falte.
[SI PLANTILLA_NUM < 15]6 ter.5. Mientras la Empresa tenga menos de quince personas trabajadoras, no se instala Subcomité: el acta de cierre la emiten dos personas de la Unidad de Atención distintas de la persona investigadora, de distinto sexo cuando sea posible.[FIN SI]
[SI PLANTILLA_NUM ≥ 15]6 ter.6. Si, después de las exclusiones del numeral 6 ter.2, el padrón no alcanza para integrar el Subcomité o no queda al menos una persona propuesta por las personas trabajadoras y una propuesta por la Empresa, la Unidad de Atención pide a la Empresa, el mismo día hábil, que amplíe el padrón conforme al numeral 6 ter.1 dentro del plazo que le señale, que no puede comprometer el plazo del numeral 7.5. Si el padrón no se amplía a tiempo, el acta de cierre la emiten dos personas de la Unidad de Atención distintas de la persona investigadora y de distinto sexo, que dejan constancia de la causa.[FIN SI]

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
7.3. *Persona investigadora.* Investiga una persona capacitada en violencia laboral y perspectiva de género, sin relación jerárquica, personal ni de interés con las personas involucradas. Por omisión, es la Unidad de Atención. La Empresa puede designar a otra persona que cumpla estos requisitos, salvo que la persona señalada pertenezca a la dirección o a los órganos de administración de la Empresa, sea integrante del Comité de Integridad y Disciplina o sea la persona que la Empresa designó como enlace del canal. Quien tenga un conflicto se excusa y es sustituida el mismo día hábil, sin que se reinicien los plazos.
7.4. *Investigación.* La persona investigadora:
a) entrevista a la persona afectada, si acepta, una sola vez y en privado, salvo que sea indispensable ampliar;
b) recaba las pruebas disponibles: testimonios, documentos, mensajes, registros y lo que aporten las partes;
c) entrega a la persona señalada un aviso con los hechos que se le atribuyen, las conductas del Anexo C del Reglamento que podrían actualizarse, las pruebas que pueden mostrársele y la fecha de su audiencia, entre 1 y 5 días naturales después, con su derecho a presentar pruebas y testigos y a acompañarse de una persona trabajadora de su confianza;
d) escucha a la persona señalada en la audiencia, recibe sus pruebas y levanta un acta que firman los asistentes, de la que se le entrega copia; si alguien se niega a firmar, se hace constar con dos testigos; si la persona señalada no asiste sin causa justificada, la investigación continúa con lo que obre en el expediente;
e) nunca revela quién denunció sin su consentimiento.
Si la persona señalada reconoce los hechos, se asienta en el acta de audiencia y la persona investigadora entrega de inmediato su informe al Subcomité.
7.5. *Plazo.* La persona investigadora entrega su informe al Subcomité con la anticipación necesaria para que este emita el acta de cierre y el Comité de Integridad y Disciplina notifique la medida dentro del plazo del artículo 83 del Reglamento, contado desde que la queja se recibió en el canal. El Subcomité emite el acta de cierre dentro de los {{COMPLIANCE_DIAS_SUBCOMITE}} días hábiles siguientes a la recepción del informe. Si la investigación no puede concluir en ese plazo, la persona investigadora entrega el informe en el estado en que se encuentre, con la conclusión que permitan las pruebas reunidas.
7.6. *Informe y acta de cierre.* El informe de la persona investigadora expone las pruebas, los hechos que a su juicio se acreditan y la conducta del Anexo C que podría actualizarse. Con base en él, el Subcomité emite un acta de cierre que señala: a) los hechos que se tienen o no por acreditados, con las pruebas y razones; b) las medidas de protección que subsisten; c) las medidas de modificación de conducta que no son disciplinarias, como cursos de sensibilización para la persona señalada o su reubicación o cambio de horario sin afectar su salario; d) las medidas para el área afectada, como acciones de sensibilización y difusión del protocolo; e) la conducta del Anexo C que se actualiza y la medida disciplinaria que propone dentro de su rango, y f) en su caso, que la conducta puede ser causa de rescisión. Si los hechos no se acreditan, el acta lo dice expresamente y precisa que ello no implica que la queja sea falsa.
7.7. *Imposición de la medida.* El Comité de Integridad y Disciplina impone la medida disciplinaria que corresponda con base en los hechos que el acta de cierre tuvo por acreditados, sin repetir la audiencia ni la investigación y sin modificar esos hechos, y la notifica en los términos del Reglamento. La Empresa aplica las demás medidas del acta de cierre. Si la conducta puede ser causa de rescisión, la Empresa decide conforme al artículo 84 del Reglamento. Quien integre el Comité y tenga relación con los hechos o con las personas involucradas se excusa.
7.8. *Hechos posiblemente delictivos.* Si los hechos pueden constituir un delito, se informa a la persona afectada de su derecho a denunciarlos ante el Ministerio Público y de las instituciones que pueden apoyarla. La atención conforme a este protocolo no depende de esa denuncia.
7.9. *Persona señalada externa.* Si la persona señalada no es trabajadora de la Empresa, la Empresa adopta las medidas a su alcance: restringir su acceso o su contacto con la persona afectada, informar a su empleador o contratante y ejercer los derechos que le den los contratos.
7.10. *Persona señalada en la dirección.* Si la persona señalada tiene el control de la Empresa, no se instala Subcomité y el informe se dirige a su órgano de administración o a sus socios no involucrados. Si no los hay, se aplican las medidas de protección posibles y se informa a la persona afectada de los derechos que le da la ley.

**8. Cierre y seguimiento.** Al cierre, la persona afectada y la persona señalada reciben información sobre si los hechos se acreditaron y si se adoptaron medidas, sin el detalle de las medidas impuestas a otra persona. La Unidad de Atención contacta a la persona afectada a los 30 y a los 90 días del cierre para verificar que no hay represalias ni repetición.

**9. Prohibición de represalias y denuncia falsa.** Rigen los numerales 10 y 9 del procedimiento del canal de denuncias.

**10. Revisión.** Este protocolo se revisa al menos una vez al año y cuando cambie la ley. Sus modificaciones se acuerdan con las personas trabajadoras en los mismos términos que el texto original y se difunden con acuse.

*[Nota de redacción: la difusión del numeral 10 y del 13 de COMP-CD usa el acuse de Axia Plataforma: aviso con registro de lectura (reglas generales, 4.8). El procedimiento del canal (COMP-CD) se acusa con registro de lectura. El protocolo se acusa con **firma** (decisión del usuario, 13/12/2026, Q6), porque las conductas 52 a 55 y el derecho de defensa se apoyan en que la persona lo conocía.]*

### VII.3 Aviso de privacidad del canal de denuncias

**Por qué existe.** El canal lo puede usar cualquier persona (art. 74 del RIT; COMP-CD 2). El aviso de personas trabajadoras no cubre a externos ni explica el tratamiento de denuncias, y el aviso de reportes por QR (Axia RH) solo cubre reportes de seguridad y salud. Las denuncias contienen datos sensibles (vida sexual, salud, origen, otras categorías de discriminación) de quien denuncia y de terceros.

**Base del tratamiento (LFPDPPP, arts. 8 y 9, fr. I [V]; reglamento no publicado).** No se pide consentimiento: el tratamiento es necesario para cumplir obligaciones legales de la Empresa (LFT, art. 132, fr. XXXI, y art. 133, fr. XIII; NOM-035, 8.1 b). Los datos sensibles de la persona que denuncia los aporta ella misma. Si al publicarse el reglamento se exige consentimiento expreso para datos sensibles aun en este supuesto, se añade una casilla al formulario. Responsable: la Empresa. La Unidad de Atención (AEXIS en el sistema) actúa como encargada, por cuenta de la Empresa (contrato AEXIS–cliente, encargo ya pedido a Axia Plataforma). El aviso no nombra a la encargada, para no llevar marca.

**Variables:** `PATRON_RAZON_SOCIAL`, `PATRON_DOMICILIO` y `AVISO_CORREO_DATOS` (empresa), `CANAL_DENUNCIAS` y `COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS`. Sin variables nuevas.

**Punto delicado (P8).** El correo de datos personales (`AVISO_CORREO_DATOS`) suele atenderlo RH. Una solicitud de acceso sobre una denuncia no puede llegar a RH. El aviso dirige esas solicitudes al propio canal, con el folio.

#### VII.3.1 Aviso simplificado (en el formulario, antes de «Enviar»)

**Aviso de privacidad.** {{PATRON_RAZON_SOCIAL}} es responsable de los datos de esta denuncia. Los usa solo para recibirla, investigarla, adoptar las medidas que correspondan y dar seguimiento, en cumplimiento de sus obligaciones legales. Puede denunciar sin identificarse. Su identidad no se revela a la persona denunciada ni a la Empresa sin su consentimiento. Incluya solo los datos de otras personas que sean necesarios para entender los hechos. Consulte el aviso de privacidad integral aquí [enlace].

#### VII.3.2 Aviso integral (página del enlace)

**Aviso de privacidad integral del canal de denuncias**

**1. Responsable.** {{PATRON_RAZON_SOCIAL}} (la «Empresa»), con domicilio en {{PATRON_DOMICILIO}}, es responsable del tratamiento de los datos personales que se recaben por su canal de denuncias, conforme a la Ley Federal de Protección de Datos Personales en Posesión de los Particulares. El canal lo opera, por cuenta de la Empresa, una Unidad de Atención independiente de su estructura, obligada a tratar los datos solo para este fin y a guardar confidencialidad.

**2. Datos que se tratan.**
a) El contenido de la denuncia: hechos, fechas, lugares, personas involucradas y las pruebas que se acompañen.
b) Si usted decide identificarse: su nombre, su medio de contacto y su relación con la Empresa.
c) Los datos de las personas denunciadas, afectadas y testigos que se mencionen o se obtengan en la investigación, en la medida en que sean necesarios para atenderla.
d) Datos personales sensibles, cuando formen parte de los hechos denunciados, como los relativos a la vida sexual, la salud, el origen étnico, las creencias o cualquier otro motivo de discriminación.
e) Datos técnicos del envío: fecha y hora, y un identificador técnico que se usa únicamente para evitar envíos abusivos y no para identificar a quien denuncia sin identificarse.

**3. Finalidades.** Los datos se tratan para las finalidades siguientes, todas necesarias para cumplir las obligaciones legales de la Empresa en materia de prevención y atención de la violencia, el acoso, el hostigamiento sexual y la discriminación, de entorno organizacional y de cumplimiento de su reglamento interior de trabajo y sus políticas:
a) recibir la denuncia, acusar recibo y clasificarla;
b) investigar los hechos y escuchar a las personas involucradas;
c) adoptar medidas de protección y, en su caso, las medidas que procedan conforme al reglamento interior de trabajo y a la ley;
d) dar seguimiento y verificar que no haya represalias;
e) documentar la atención como evidencia ante las autoridades del trabajo o jurisdiccionales;
f) elaborar estadísticas sin datos que identifiquen a nadie.
Los datos no se usan para ninguna otra finalidad.

**4. Denuncias sin identificarse.** Puede denunciar sin dar su nombre. Al enviar, recibe un folio y una clave para consultar el estado de su denuncia y aportar información sin identificarse. No se intentará identificar a quien denuncia sin identificarse.

**5. Confidencialidad y acceso.** Solo la Unidad de Atención y, en su caso, la persona designada para investigar el caso concreto, tienen acceso a las denuncias. En las quejas de violencia, acoso, hostigamiento sexual o discriminación, quienes integran el subcomité que se instala para resolver el caso conocen solo el informe de investigación y las pruebas que pueden mostrarse a la persona denunciada, y la persona consejera solo lo que la persona afectada decida compartirle. Cada consulta queda registrada. La identidad de quien denuncia no se revela a la persona denunciada ni a la Empresa sin su consentimiento expreso. La Empresa recibe solo la información indispensable para aplicar las medidas que correspondan.

**6. Comunicación de datos.** Los datos solo se comunican, incluso a la Empresa para defender una medida derivada de la denuncia, sin requerir su consentimiento, en los supuestos de excepción que prevé la Ley, entre ellos cuando sea necesario para cumplir una obligación legal, para atender un requerimiento de autoridad competente, o para reconocer, ejercer o defender un derecho en un procedimiento. A la persona denunciada se le dan a conocer los hechos y las pruebas necesarios para su defensa, sin revelar la identidad de quien denunció. La plataforma del canal la provee un tercero que trata los datos por cuenta de la Empresa, con obligación de confidencialidad.

**7. Conservación.** Los expedientes de denuncia se conservan durante {{COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS}} años después de su cierre y, después, se suprimen. La información que forme parte de un expediente disciplinario se conserva conforme al reglamento interior de trabajo.

**8. Derechos.** Puede ejercer sus derechos de acceso, rectificación, cancelación y oposición respecto de una denuncia mediante el propio canal de denuncias, en {{CANAL_DENUNCIAS}}, indicando el folio. Para cualquier otro asunto sobre sus datos puede escribir a {{AVISO_CORREO_DATOS}}. El acceso no comprende los datos de otras personas ni la identidad de quien denunció. La cancelación de datos que deban conservarse como evidencia se sujeta al apartado 7. Si es persona trabajadora de la Empresa, rige además su aviso de privacidad para personas trabajadoras. Si considera vulnerado su derecho a la protección de datos personales, puede acudir ante la Secretaría Anticorrupción y Buen Gobierno.

**9. Cambios.** Los cambios a este aviso se publican en esta misma página.

*[Notas de redacción, no se imprimen: (1) Corte 6: se nombra a la Secretaría Anticorrupción y Buen Gobierno, como el aviso de QR, porque así lo dice la LFPDPPP vigente (art. 2, fr. XV) [V]. (2) El acceso a datos de la persona denunciada sobre su propio expediente se limita para proteger a quien denunció y a testigos [PV: criterio de la autoridad sobre las excepciones de la LFPDPPP de 2025].]*

### VII.4 Piezas complementarias del protocolo (corte 7)

Son anexos del protocolo o formatos de la plataforma. Siguen las convenciones de VII: Arial, «la Empresa», sin marca AEXIS ni AXIA, marcas que no se imprimen. Los textos usan las variables de VIII.

#### VII.4.1 Carta compromiso (Anexo 1 del protocolo)

**Por qué.** El modelo de la STPS (3.6.1 y Anexo 1) la pide a la persona consejera y a quienes integran el comité. La del modelo solo enumera principios. Esta añade lo que hace exigible el compromiso: confidencialidad que sobrevive al cargo, deber de excusa, prohibición de copias y consecuencia por incumplir. **Firma:** electrónica de la plataforma con código de un solo uso, o autógrafa; la e.firma solo si la persona la tiene y quiere usarla (firma electrónica de Axia Plataforma, Nota de Cerebro del 14/12/2026); una vez por persona y de nuevo con cada versión del texto. Sin ella, la persona no puede actuar (VIII: fechas en COMPLIANCE_PERSONAS_CONSEJERAS y COMPLIANCE_PADRON_SUBCOMITE).

**Folio:** tipo COMP-CC. **Conservación:** mientras la persona tenga la función y COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS años más (bitácora y conservación v1.4, 4.3).

> **CARTA COMPROMISO**
>
> {{COMPLIANCE_CC_NOMBRE}}, [SI COMPLIANCE_CC_CARACTER = Persona consejera]designada persona consejera[FIN SI][SI COMPLIANCE_CC_CARACTER = Padrón del subcomité]incorporada al padrón para integrar los subcomités de atención y seguimiento[FIN SI] del protocolo para prevenir la discriminación y atender la violencia laboral, el acoso y el hostigamiento sexual de {{PATRON_RAZON_SOCIAL}} (la «Empresa»), me comprometo a:
>
> 1. Actuar con dignidad, respeto, imparcialidad, confidencialidad, debida diligencia y perspectiva de género, y sin revictimizar a nadie.
> 2. Guardar absoluta reserva sobre las personas y los hechos que conozca con motivo de esta función, incluida la identidad de quien presente una queja. Solo comunicaré esa información a quien el protocolo autorice. Esta obligación continúa después de concluir el caso y de dejar la función o la Empresa.
> 3. No hacer copias, fotografías ni anotaciones fuera de la plataforma del canal de denuncias, ni comentar los casos con nadie, ni siquiera de forma anónima.
> 4. Excusarme de inmediato, en cuanto lo advierta, si tengo relación de parentesco, amistad, enemistad, interés o jerarquía con alguna de las personas involucradas, o si conocí los hechos de otra forma.
> 5. No tomar ni permitir represalias contra quien presente una queja o colabore en una investigación.
> 6. Asistir a la capacitación que me corresponda y mantenerla actualizada.
> 7. Avisar a la Unidad de Atención del canal de denuncias de cualquier acceso o uso indebido de la información.
>
> Sé que incumplir este compromiso puede constituir una falta conforme al Anexo C del Reglamento Interior de Trabajo y dar lugar a la responsabilidad que establezca la ley en materia de protección de datos personales. También sé que dejaré de ejercer esta función.
>
> {{COMPLIANCE_CC_LUGAR}}, a {{COMPLIANCE_CC_FECHA}}. Versión del texto: {{COMPLIANCE_CC_VERSION}}.
>
> Firma: ______________________

*[Nota, no se imprime: el punto final no crea una sanción. Remite a las conductas que ya existen: 58 (revelar información confidencial), 55 (represalias) y 21 (incumplir una política con acuse). La carta no se exige a la persona investigadora de AEXIS, que tiene su obligación en el contrato AEXIS–cliente. A la persona investigadora que designe la Empresa la cubre la aceptación de confidencialidad de la plataforma (usuarios 7.2 (6)).]*

#### VII.4.2 Acta de cierre del subcomité

**Por qué.** Es el documento con el que el Comité impone la medida (P20) y el que se ofrecerá en juicio (P22). Por eso debe motivar cada hecho con su prueba y dejar constancia de la audiencia. **Firma:** autógrafa o electrónica de quienes integran el subcomité; la Unidad de Atención la resguarda. A la Empresa llega por el tablero de la persona de enlace, sin el nombre de quien denunció. **Folio:** tipo COMP-AC.

> **ACTA DE CIERRE DEL SUBCOMITÉ DE ATENCIÓN Y SEGUIMIENTO**
>
> | Folio | {{EXP_FOLIO_CANAL}} |
> | Fecha de recepción de la queja | {{COMPLIANCE_FECHA_RECEPCION}} |
> | Fecha límite de notificación | {{COMPLIANCE_FECHA_LIMITE_NOTIFICACION}} |
> | Sesión | {{COMPLIANCE_ACTA_CIERRE_FECHA}}, de {{COMPLIANCE_ACTA_CIERRE_HORA_INICIO}} a {{COMPLIANCE_ACTA_CIERRE_HORA_CIERRE}} horas |
> | Integrantes | {{COMPLIANCE_SUBCOMITE_INTEGRANTES}} |
> | Persona señalada | {{COMPLIANCE_ACTA_PERSONA_SENALADA}}, {{COMPLIANCE_ACTA_PERSONA_PUESTO}} |
>
> 1. **Antecedentes.** La queja se recibió por el canal de denuncias de la Empresa el {{COMPLIANCE_FECHA_RECEPCION}}. La investigó {{COMPLIANCE_ACTA_INVESTIGADOR}}, que entregó a la persona señalada el aviso de hechos el {{EXP_PROTOCOLO_AVISO_FECHA}} y la escuchó en audiencia el {{EXP_PROTOCOLO_AUDIENCIA_FECHA}}[SI COMPLIANCE_ACTA_RECONOCIMIENTO = Sí], en la que reconoció los hechos[FIN SI]. El informe de investigación se recibió el {{COMPLIANCE_ACTA_INFORME_FECHA}}.[SI COMPLIANCE_ACTA_AMPLIACION = Sí] El subcomité pidió ampliar la investigación el {{COMPLIANCE_ACTA_AMPLIACION_FECHA}} y recibió la ampliación el {{COMPLIANCE_ACTA_AMPLIACION_RECEPCION}}.[FIN SI]
> 2. **Hechos.** Para cada hecho imputado se asienta: el hecho; si se tiene o no por acreditado; las pruebas en que se apoya, y las razones. {{COMPLIANCE_ACTA_HECHOS}}
> 3. **Defensa.** Lo que manifestó la persona señalada y las pruebas que ofreció, y por qué se acogen o no. {{COMPLIANCE_ACTA_DEFENSA}}
> 4. **Conclusión.** [SI COMPLIANCE_ACTA_RESULTADO = Acreditado]Los hechos acreditados actualizan la conducta {{COMPLIANCE_ACTA_CONDUCTAS}} del Anexo C del Reglamento Interior de Trabajo, clasificada como falta {{COMPLIANCE_ACTA_NIVEL}}. El subcomité propone al Comité de Integridad y Disciplina la medida {{COMPLIANCE_ACTA_MEDIDA_PROPUESTA}}, dentro del rango del Reglamento.[SI COMPLIANCE_ACTA_POSIBLE_RESCISION = Sí] La conducta puede constituir causa de rescisión; la Empresa lo valorará conforme al artículo 84 del Reglamento.[FIN SI][FIN SI][SI COMPLIANCE_ACTA_RESULTADO = No acreditado]Con las pruebas que pueden mostrarse a la persona señalada, los hechos no se tienen por acreditados. Esto no significa que la queja sea falsa.[FIN SI][SI COMPLIANCE_ACTA_RESULTADO = Acreditado en parte]Se acreditan solo los hechos señalados en el punto 2, que actualizan la conducta {{COMPLIANCE_ACTA_CONDUCTAS}} del Anexo C, clasificada como falta {{COMPLIANCE_ACTA_NIVEL}}; se propone la medida {{COMPLIANCE_ACTA_MEDIDA_PROPUESTA}}.[FIN SI]
> 5. **Medidas de protección.** {{COMPLIANCE_ACTA_MEDIDAS_PROTECCION}} (subsisten hasta {{COMPLIANCE_ACTA_MEDIDAS_FIN}} o se levantan con esta acta).
> 6. **Medidas de modificación de conducta y para el área.** Sin efectos disciplinarios ni salariales: {{COMPLIANCE_ACTA_MEDIDAS_NO_DISCIPLINARIAS}}.
> 7. **Votación.** {{COMPLIANCE_ACTA_VOTACION}}[SI COMPLIANCE_ACTA_VOTO_DISIDENTE ≠ vacío] Voto disidente: {{COMPLIANCE_ACTA_VOTO_DISIDENTE}}.[FIN SI]
>
> Firman quienes integran el subcomité. Levantó el acta la Unidad de Atención del canal de denuncias.

**Reglas del sistema.**
- COMPLIANCE_ACTA_RESULTADO: Acreditado · Acreditado en parte · No acreditado. Con «No acreditado» no se ofrecen COMPLIANCE_ACTA_CONDUCTAS, COMPLIANCE_ACTA_NIVEL ni COMPLIANCE_ACTA_MEDIDA_PROPUESTA.
- COMPLIANCE_ACTA_NIVEL se deriva de la conducta más grave, con la misma regla del RIT, 4.2; COMPLIANCE_ACTA_MEDIDA_PROPUESTA solo ofrece las medidas de ese nivel (RIT, 4.4), y la reincidencia la calcula Axia RH al abrir el expediente.
- COMPLIANCE_ACTA_POSIBLE_RESCISION se marca sola con la tabla 9 del RIT; el subcomité puede desmarcarla.
- Bloqueo: el acta no se firma después de COMPLIANCE_FECHA_LIMITE_NOTIFICACION − 3 días naturales sin confirmación de la Unidad de Atención, que deja constancia de la causa.
- Con la firma, el tablero de la persona de enlace recibe el contenido mínimo de P11 y el botón «Abrir expediente disciplinario» (RIT, cambio 13). Los puntos 2 y 3 viajan como `EXP_HECHOS`; las pruebas, solo las que pueden mostrarse.
- En Empresas con menos de 15 personas trabajadoras, el encabezado dice «Acta de cierre» y firman las dos personas de la Unidad de Atención (COMP-PR 6 ter.5).
- Con padrón insuficiente (COMP-PR 6 ter.6), el encabezado dice «Acta de cierre», firman las dos personas de la Unidad de Atención y los antecedentes asientan la causa.
- Si la Empresa no tiene el Reglamento de Axia RH, el acta sigue la variante para clientes que solo tienen Axia NOMs: conducta y medida en texto, sin Anexo C, nivel ni posible rescisión.

#### VII.4.3 Formato de queja (formulario del canal)

**Por qué.** Toma el Anexo 4 del modelo de la STPS, pero en formulario de la plataforma. Pide lo indispensable para clasificar y valorar el riesgo, nada que revictimice, y deja todo lo demás a la entrevista. **Dónde:** portal de la Persona Trabajadora, enlace público y QR (usuarios 7.2 (2)). Antes de «Enviar» se muestra el aviso simplificado (VII.3.1).

| # | Campo | Tipo | Obligatorio | Nota |
|---|---|---|---|---|
| 1 | ¿Quieres identificarte? | Sí / No | Sí | Con No, se ocultan 2 y 3 y al enviar se muestran folio y clave (una sola vez) |
| 2 | Nombre y medio de contacto | Texto | Con 1 = Sí | Si entra desde el portal, se precarga y puede borrarse |
| 3 | Tu relación con la Empresa | Persona trabajadora · contratista · proveedor · cliente · visitante · otra | Con 1 = Sí | — |
| 4 | ¿Los hechos te ocurrieron a ti? | Sí · No, los presencié · No, me los contaron | Sí | Con «No», se pregunta si la persona afectada sabe que se presenta la queja |
| 5 | ¿Qué quieres reportar? | Categorías de P2 en lenguaje llano: «Violencia, acoso, hostigamiento sexual o discriminación» · «Algo del ambiente de trabajo que te afecta (cargas, trato, comunicación)» · «Incumplimiento de reglas o de la ley» · «Corrupción, regalos o conflictos de interés» · «Represalia por haber denunciado» · «Tengo una pregunta» | Sí | La Unidad de Atención puede reclasificar (COMP-CD 6.3) |
| 6 | ¿Qué pasó? | Texto libre | Sí | Ayuda: «Cuéntalo con tus palabras. No necesitas usar términos legales.» |
| 7 | ¿Quién o quiénes lo hicieron? | Texto | No | Ayuda: «Si no sabes el nombre, describe su puesto o área.» |
| 8 | ¿Cuándo y dónde? | Fecha aproximada, ¿sigue pasando? (Sí/No), lugar o medio (en persona, mensajes, llamada, redes) | No | — |
| 9 | ¿Alguien lo vio o lo sabe? | Texto | No | — |
| 10 | ¿Tienes pruebas? | Archivos (imagen, audio, PDF, capturas) | No | Límite de tamaño de la plataforma; aviso: «No compartas datos de otras personas que no sean necesarios» |
| 11 | ¿Te sientes en riesgo ahora? | Sí · No · Prefiero no decir | Sí (solo categoría «Violencia…») | Con Sí, alerta inmediata a la Unidad de Atención para valorar medidas el mismo día (COMP-PR 7.1) |
| 12 | ¿Quieres que te acompañe una persona consejera? | Lista de COMPLIANCE_PERSONAS_CONSEJERAS · No por ahora | No (solo categoría «Violencia…» y con 1 = Sí) | La elegida no recibe nada sin autorización de la persona (P18) |
| 13 | ¿Qué te gustaría que pasara? | Texto | No | Orienta las medidas; no obliga a la Empresa |

**Lo que el formulario no pregunta:** datos de salud, vida sexual, estado civil, vestimenta ni conducta previa de la persona afectada.

#### VII.4.4 Variante para clientes que solo tienen Axia NOMs (Q1)

**Condición:** la Empresa tiene Axia NOMs activa y no tiene Axia Compliance. Se generan COMP-CD y COMP-PR con estas sustituciones; todo lo demás es igual.

| Numeral | Sustitución | Por qué |
|---|---|---|
| COMP-CD 4 | «… El canal lo opera, por encargo de la Empresa, una Unidad de Atención independiente de su estructura, que recibe las denuncias, acusa recibo y las clasifica. La atención y la investigación corresponden a la persona que designe la Dirección de la Empresa para cada caso, conforme al protocolo; esa persona solo tiene acceso al expediente del caso que se le asigna…» | Q1: AEXIS recibe y acusa; investiga quien designe la Dirección (usuarios 7.2 (1) y (6)) |
| COMP-CD 7.2 y 7.3 | «la Unidad de Atención» → «la persona que designe la Dirección» en el análisis y la verificación; la Unidad de Atención solo turna | Ídem |
| COMP-PR 7.1 | El primer contacto y la valoración de riesgo los hace la Unidad de Atención; desde ahí, la persona designada | La valoración de riesgo no espera a la designación |
| COMP-PR 7.3 | «Investiga la persona que designe la Dirección de la Empresa, capacitada en violencia laboral y perspectiva de género, sin relación … Si la persona señalada pertenece a la Dirección, la designación la hace el órgano de administración o los socios no involucrados.» Se omite «Por omisión, es la Unidad de Atención» | Sin AEXIS como investigador por omisión |
| COMP-PR 6 ter.2 y 6 ter.5 | Se instala el subcomité igual. Con menos de 15 personas trabajadoras: «el acta de cierre la emite la persona designada por la Dirección junto con una segunda persona que designe la Dirección, sin relación con el caso». Con padrón insuficiente (6 ter.6), igual, con personas de distinto sexo | Sin especialistas externos contratados |
| Referencias al Anexo C (COMP-CD; COMP-PR 7.4 y 7.6; acta de cierre) [SI Axia RH no activa] | «las conductas del Anexo C del Reglamento Interior de Trabajo» → «las conductas del reglamento interior de trabajo de la Empresa». En el acta, la conducta (con su artículo) y la medida propuesta se capturan en texto conforme a ese reglamento, y se omiten COMPLIANCE_ACTA_NIVEL y COMPLIANCE_ACTA_POSIBLE_RESCISION | Sin el RIT de Axia RH no hay catálogo, nivel ni tabla de rescisión que citar (usuarios 7.2 (14)) |
| COMP-PR 8 | El seguimiento a 30 y 90 días lo hace la persona designada | Ídem |
| Aviso del canal, 5 | «… y, en su caso, la persona designada para atender e investigar el caso concreto…» | Coherencia con el acceso |

**Riesgos que conviene que el cliente conozca (en la entrega, no en el documento):** la persona que designa la Dirección es de la Empresa, así que la independencia es menor; en casos contra la Dirección depende de que exista un órgano de administración no involucrado. Ofrecer la investigación de AEXIS como servicio adicional resuelve ambos riesgos.

**Encargo:** que la generación elija la variante con LINEA_ESTADO (Axia Compliance no activa y Axia NOMs activa) y que COMPLIANCE_INVESTIGADOR_DESIGNADO sea obligatorio por folio en esta variante.

#### VII.4.5 Preguntas de comprobación de las capacitaciones (para Axia CYA)

Tres preguntas por capacitación, de opción múltiple, con la respuesta correcta marcada (✓). Se generan de la versión vigente del protocolo; si este cambia, Axia CYA las revisa.

**(1) Prevención de las violencias contra las mujeres y del acoso y hostigamiento sexual (todo el personal; LFT, art. 16).**
1. Un superior hace comentarios de connotación sexual a una persona que depende de él. Es: a) acoso laboral; b) ✓ hostigamiento sexual; c) una broma, si no hay contacto físico.
2. Si sufres o presencias acoso, puedes denunciarlo: a) solo con tu nombre y ante tu jefatura; b) ✓ por el canal de denuncias, incluso sin identificarte; c) solo si tienes pruebas escritas.
3. Si denuncias de buena fe y no se comprueban los hechos: a) ✓ no hay consecuencia para ti y la Empresa prohíbe represalias; b) se te sanciona por denuncia falsa; c) se te cambia de área.

**(2) Sensibilización sobre violencia laboral (personas trabajadoras, directivos, gerentes y supervisores; NOM-035, 8.2 g 1).**
1. La violencia laboral puede consistir en: a) solo agresiones físicas; b) ✓ un solo evento grave o una serie de actos que dañan a la persona; c) solo conductas de superiores.
2. Si como jefatura te enteras de un caso de acoso, debes: a) investigarlo tú; b) ✓ registrarlo en el canal de denuncias a más tardar al día siguiente, sin investigarlo; c) esperar a que la persona afectada lo denuncie.
3. Una medida de protección, como cambiar de turno a la persona señalada: a) es una sanción anticipada; b) ✓ no es sanción ni afecta salario y protege a la persona afectada mientras se atiende el caso; c) requiere que primero se compruebe la falta.

**(3) Aplicación del protocolo (persona investigadora designada por la Empresa, persona de enlace, Comité, personas consejeras y padrón del subcomité; NOM-035, 8.2 g 2).**
1. Quien integra el Comité de Integridad y Disciplina, en un caso del protocolo: a) repite la audiencia; b) ✓ impone la medida con los hechos que el acta de cierre tuvo por acreditados, sin modificarlos; c) puede integrar el subcomité del mismo caso.
2. El plazo para notificar la medida se cuenta desde: a) que concluye la investigación; b) ✓ que la queja se recibió en el canal; c) que el Comité sesiona.
3. La persona consejera: a) investiga el caso con la Unidad de Atención; b) vota en el subcomité si conoce a las partes; c) ✓ orienta y acompaña a la persona afectada, sin acceso al expediente.

**(4) Recepción de denuncias sin revictimizar (jefaturas, RH y comisión de seguridad e higiene; buena práctica).**
1. Si alguien te cuenta un caso de acoso, debes: a) pedirle detalles y pruebas para valorar si es grave; b) ✓ escucharla, explicarle el canal y registrar la queja ese mismo día tal como te la dio, sin conservar copia; c) hablar con la persona señalada para aclarar.
2. Una pregunta revictimizante es: a) «¿Quieres que te acompañe una persona consejera?»; b) ✓ «¿Qué hiciste para provocarlo?»; c) «¿Te sientes en riesgo ahora?».
3. Lo que te contó: a) se lo comentas a RH para que esté al tanto; b) ✓ es confidencial y solo se registra en el canal; c) se lo cuentas a tu jefatura.

Respuesta mínima aprobatoria y reintentos: los fija Axia CYA en su catálogo.

---

## VIII. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa | Estado |
|---|---|---|---|---|---|
| CANAL_DENUNCIAS | Empresa (Axia RH) | Texto; derivado por el sistema con canal de plataforma activo | Encargo ya pedido (naturaleza) | COMP-CD 3 y 13; COMP-PR 6; RIT, art. 74; COMP-PO-035, 6.1 | Existe |
| DIAS_ACUSE_DENUNCIA | Empresa (Axia RH) | Entero | 5; de 1 a 10 [S5] | COMP-CD 6.2; COMP-PO-035, 6.2 | Existe |
| DENUNCIAS_ENLACE, DENUNCIAS_ENLACE_SUPLENTE | Empresa (Axia RH) | Persona con relación vigente | Obligatorias con el canal de la plataforma; distintas entre sí; si ambas tienen relación con los hechos, recibe el representante legal | Destinatarias de medidas e informes; no se imprimen | Existen (RIT, cambio 13; diccionario v1.23) |
| CANAL_DENUNCIAS_PLATAFORMA | Configuración de la plataforma (la activa Administración AEXIS) | Sí/No | Con Sí, CANAL_DENUNCIAS y DIAS_ACUSE_DENUNCIA las escribe el sistema | Versión de COMP-CD y COMP-PR con Unidad de Atención | Existe |
| COMPLIANCE_FECHA_RECEPCION, COMPLIANCE_FECHA_LIMITE_NOTIFICACION | Calculadas, por folio | Fecha | FR y LN de este corte | Tablero del enlace; EXP_FECHA_RECEPCION_CANAL del RIT | Existen (diccionario v1.22) |
| COMPLIANCE_DIAS_PAQUETE | Configuración propia de Axia Compliance | Entero, días hábiles | 3; de 1 a 5 | Plazo interno de la ruta ordinaria; no se imprime | **Nueva** |
| COMPLIANCE_DIAS_MARGEN_COMITE | Configuración propia de Axia Compliance | Entero, días naturales | **Cambio:** 10 por omisión, de 8 a 14 (hoy 7, de 5 a 10). Descripción: el informe de investigación se entrega al subcomité a más tardar en LN menos este margen | Fecha límite del informe; no se imprime | Existe; cambio pedido (IX) |
| COMPLIANCE_DIAS_SUBCOMITE | Configuración propia de Axia Compliance | Entero, días hábiles | 3; de 1 a 5; además, acta ≤ LN − 3 días naturales | COMP-PR 7.5 | **Nueva** |
| COMPLIANCE_PERSONAS_CONSEJERAS | Configuración propia de Axia Compliance (empresa) | Lista de personas (nombre, centro, sexo, medio de contacto, fecha de carta compromiso, fecha de capacitación) | Al menos 2; sin conflicto registrado; aviso si son todas del mismo sexo | COMP-PR 6 bis.1 (se imprimen nombre y medio de contacto) | **Nueva** |
| COMPLIANCE_PADRON_SUBCOMITE | Configuración propia de Axia Compliance (empresa) | Lista de personas (nombre, sexo, propuesta por personas trabajadoras o por la Empresa, fecha de carta compromiso, fecha de capacitación) | Paridad de origen; ≥ 40 % de cada sexo (alerta, no bloqueo, si la plantilla no lo permite); solo actúa quien tenga carta y capacitación | COMP-PR 6 ter.1; no se imprime | **Nueva** |
| COMPLIANCE_SUBCOMITE_INTEGRANTES | Evento (folio) | Lista tomada del padrón | 3 o 5 según la plantilla; exclusiones de 6 ter.2; mezcla de origen | Acceso al informe del folio, con bitácora | **Nueva** |
| COMPLIANCE_PLANTILLA_TOTAL | Derivada | Entero | Personas activas de la Empresa (Axia RH o carga de plantilla de Axia NOMs); [PV] si ya existe una variable de plantilla total de la empresa en el diccionario | Condiciones de 6 ter.2 y 6 ter.5 | **Por confirmar** con Axia Plataforma; si existe una equivalente, se usa esa |
| COMPLIANCE_DIAS_RESPUESTA_ENTORNO | Configuración propia de Axia Compliance | Entero, días hábiles | 20; de 10 a 30 | COMP-CD 7.2; COMP-PO-035, 6.2 | **Nueva** |
| COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS | Configuración propia de Axia Compliance | Entero | 5; ≥ ANIOS_CONSERVACION_DISCIPLINARIOS | COMP-CD 12; aviso del canal, 7; fila de TABLA_CONSERVACION | **Nueva** (5 años confirmados el 13/12/2026) |
| COMPLIANCE_PROTOCOLO_ACUERDO_FECHA | Configuración propia de Axia Compliance (evento) | Fecha | Obligatoria para generar la versión final; ≤ hoy; la escribe el acta 6.11 del RIT o la constancia del sindicato | COMP-PR 1 | Existe (diccionario v1.22) |
| COMPLIANCE_PROTOCOLO_VERSION | Configuración propia de Axia Compliance (evento) | Texto | Versión del protocolo que se acuerda | Acta 6.11 del RIT | **Por registrar**: la usa el acta 6.11 y no la encontré en el diccionario |
| CC_NOMBRE, CC_CARACTER, CC_LUGAR, CC_FECHA, CC_VERSION (corte 7) | Evento (carta compromiso, por persona) | Texto; CC_CARACTER: Persona consejera · Padrón del subcomité; fecha ≤ hoy; versión del texto | Obligatorias; una carta por persona y por versión; sin carta vigente la persona no puede ser elegida | Carta compromiso (VII.4.1); alimenta las fechas de carta de COMPLIANCE_PERSONAS_CONSEJERAS y COMPLIANCE_PADRON_SUBCOMITE | **Nuevas** |
| COMPLIANCE_FOLIO (corte 7) | Calculada, por folio | Texto | Asignado por el canal | Acta de cierre; equivale a EXP_FOLIO_CANAL del RIT | **Por confirmar** el nombre canónico del folio con Axia Plataforma |
| ACTA_CIERRE_FECHA, ACTA_CIERRE_HORA_INICIO, ACTA_CIERRE_HORA_CIERRE, ACTA_PERSONA_SENALADA, ACTA_PERSONA_PUESTO, ACTA_INVESTIGADOR, ACTA_INFORME_FECHA, ACTA_RECONOCIMIENTO, ACTA_AMPLIACION, ACTA_AMPLIACION_FECHA, ACTA_AMPLIACION_RECEPCION, ACTA_HECHOS, ACTA_DEFENSA, ACTA_RESULTADO, ACTA_CONDUCTAS, ACTA_NIVEL, ACTA_MEDIDA_PROPUESTA, ACTA_POSIBLE_RESCISION, ACTA_MEDIDAS_PROTECCION, ACTA_MEDIDAS_FIN, ACTA_MEDIDAS_NO_DISCIPLINARIAS, ACTA_VOTACION, ACTA_VOTO_DISIDENTE (corte 7) | Evento (acta de cierre, por folio) | Fechas, horas, texto, Sí/No y listas según VII.4.2 | Reglas de VII.4.2; ACTA_CIERRE_FECHA ≤ COMPLIANCE_FECHA_LIMITE_NOTIFICACION − 3 | Acta de cierre; ACTA_CIERRE_FECHA alimenta EXP_PROTOCOLO_ACTA_CIERRE_FECHA (encargo 13) | **Nuevas**. Propongo registrarlas con prefijo COMPLIANCE_ACTA_ (por ejemplo COMPLIANCE_ACTA_RESULTADO) si Axia Plataforma exige el prefijo de la línea |
| Campos del formato de queja (corte 7) | Evento (folio) | Los de VII.4.3 | Los de VII.4.3 | Formulario del canal | Los nombra Axia Plataforma |
| COMPLIANCE_INVESTIGADOR_DESIGNADO | Evento (folio) | Usuario | Requisitos de COMP-PR 7.3; bloqueo si la persona señalada está en la lista de exclusión | Acceso excepcional al expediente | **Nueva**; depende del encargo de excepción a la decisión 37 |
| SINDICATO / SINDICATO_NOMBRE | Empresa (Axia RH) | Sí/No / texto | Existentes | Condición y nombre en COMP-PR 1 | Existen; sin cambios |
| Fechas FR y LN del folio | Evento (folio) | Fecha, calculadas | LN = min(FR + 30 naturales; mismo día del mes siguiente) | Alertas y fecha límite en el tablero del enlace | **Nuevas** (sistema) |

El aviso del canal (VII.3) usa además `PATRON_RAZON_SOCIAL`, `PATRON_DOMICILIO` y `AVISO_CORREO_DATOS`, que ya existen. Todos los nombres COMPLIANCE_ son propuestas: se registran en el diccionario por conducto de Axia Plataforma.

---

## IX. Lo que pido al Cerebro (encargos y registro)

**Para Axia RH**
1. C5: art. 81.1 y conducta 43 en casos del protocolo (P3).
2. Expediente con origen «Canal de denuncias»: fecha de conocimiento = FR; ajuste del art. 83 (P4).
3. FD-3 sin FD-1 ni FD-2 propios en casos del protocolo, con aviso y acta de audiencia del protocolo como equivalentes (P5).
4. Que el acta de la Comisión del RIT pueda acreditar el acuerdo del protocolo, o un formato propio (P15). El acta también designa a las personas consejeras y aprueba el padrón del subcomité (P18 y P19).
4 bis. Art. 85: confirmar que el «resultado de esa investigación» es el acta de cierre del subcomité, y que el FD-3 de los casos del protocolo se genera con los hechos que esa acta tiene por acreditados (P20).

**Para Axia Plataforma**
5. Clientes solo de Axia NOMs (Q1): el canal de la plataforma también para ellos, operado por AEXIS para recepción y acuse; investigación por la persona que designe la Dirección con el acceso excepcional caso por caso.
6. Seguimiento anónimo con folio y clave (P8).
7. Tablero de la persona de enlace con FR, LN y fecha límite del informe; reglas de cálculo (P4, P11).
8. Registro en el diccionario de las variables COMPLIANCE_ nuevas (VIII).
9. Fila de conservación de expedientes de denuncia (P16).
10 bis. Excepción a la decisión 37 para el subcomité: acceso de sus integrantes al informe, al acta de audiencia y a las pruebas que pueden mostrarse, solo del folio para el que se instaló, en pantalla y sin descarga, con bitácora y aceptación previa de confidencialidad (como la del contacto externo de la NOM-035, sección 11); el acceso termina con el acta de cierre. La persona consejera no tiene acceso al expediente; si la persona afectada lo autoriza, ve el estado del folio (P18 y P19).
10 ter. Formulario de queja y guías de entrevista: tomar como insumo los Anexos 3 y 4 del modelo de la STPS (P21).
10. Aviso de privacidad del canal (VII.3): mostrar el simplificado en el formulario antes de «Enviar», sin casilla; el integral en página pública por empresa; el identificador técnico del envío solo para limitar abusos; en el enlace de seguimiento con folio y clave, mismo aviso.

**Para Axia CYA**
11. Filas de capacitación de P17, en especial la obligación del art. 16 de la LFT desde el 16/01/2026. Se agregan las personas consejeras y el padrón del subcomité como destinatarios de la capacitación para aplicar el protocolo (NOM-035, 8.2 g 2), antes de actuar.

**Encargos nuevos del corte 6 (derivados de los cortes 4 y 5; las otras líneas aún no los conocen)**

*Para Axia RH*
13. **Art. 85 y FD-3:** donde dicen «el Comité resuelve con el informe de conclusión», que digan «con el acta de cierre del subcomité de atención y seguimiento previsto en el protocolo» (o «con el resultado de la investigación del protocolo», para no atarlo al nombre). El FD-3, antecedentes de la ruta del protocolo, debe mencionar el acta de cierre y su fecha (variable nueva `EXP_PROTOCOLO_ACTA_CIERRE_FECHA`, por folio). El Comité no modifica los hechos que el acta tiene por acreditados (P20).
14. **Acta 6.11:** además de acordar el protocolo, que designe a las personas consejeras (al menos dos) y apruebe el padrón del subcomité, propuesto por mitades por cada representación, con al menos 40 % de cada sexo; con sindicato, la constancia del sindicato cubre lo mismo. Las altas y bajas posteriores de consejeras y del padrón usan la misma acta como «modificación» (P18, P19).
15. **Rescisión:** si la Empresa rescinde en lugar de imponer una medida del Anexo C, el módulo devuelve al canal la fecha del aviso de rescisión, para cerrar el folio.

*Para Axia Plataforma*
16. **Excepción a la decisión 37 para el subcomité:** acceso de sus integrantes solo al informe, al acta de audiencia y a las pruebas que pueden mostrarse, del folio para el que se instaló, en pantalla y sin descarga, con bitácora y aceptación previa de confidencialidad (como en 7.2 (6)); termina con el acta de cierre. En 7.2 (6), «el Comité … impone la medida con el informe de conclusión» pasa a «con el acta de cierre del subcomité».
17. **Persona consejera:** sin acceso al expediente; si la persona afectada lo autoriza, ve el estado de su folio. Puede registrar quejas en el canal como puerta de entrada.
18. **Instalación del subcomité:** pantalla para que la Unidad de Atención elija integrantes del padrón con las exclusiones de COMP-PR 6 ter.2 y la composición por plantilla (3 hasta 100 personas trabajadoras, 5 desde 101; sin subcomité con menos de 15).
19. **Diccionario:** cambiar el valor de COMPLIANCE_DIAS_MARGEN_COMITE a 10 (de 8 a 14) y registrar COMPLIANCE_DIAS_SUBCOMITE, COMPLIANCE_PERSONAS_CONSEJERAS, COMPLIANCE_PADRON_SUBCOMITE, COMPLIANCE_SUBCOMITE_INTEGRANTES y COMPLIANCE_PROTOCOLO_VERSION (VIII). Confirmar si existe una variable de plantilla total de la empresa antes de crear COMPLIANCE_PLANTILLA_TOTAL.
20. **Contrato AEXIS–cliente:** agregar la entrega de pruebas para la defensa de la Empresa (P22).

*Para Axia CYA*
21. Agregar a la fila «Aplicación del protocolo» a las personas consejeras y al padrón del subcomité, antes de actuar.

*Encargos del corte 7*
23. **Axia Plataforma:** firma de la carta compromiso (VII.4.1) por persona y por versión, con bloqueo para elegir a quien no tenga carta vigente; acta de cierre como documento firmable por los integrantes del subcomité (VII.4.2) con sus reglas; formulario de queja de VII.4.3 con la alerta de riesgo inmediata; variables nuevas de VIII (CC_, ACTA_ y el nombre canónico del folio).
24. **Axia Plataforma:** generar la variante de VII.4.4 cuando la Empresa tenga Axia NOMs activa y no Axia Compliance; COMPLIANCE_INVESTIGADOR_DESIGNADO obligatorio por folio en esa variante.
25. **Axia RH:** que la carta compromiso remita a las conductas 21, 55 y 58 del Anexo C sin cambiarlas, y confirmar que la tabla 9.1 no necesita fila nueva.
26. **Axia CYA:** preguntas de comprobación de VII.4.5 para las cuatro capacitaciones del canal y el protocolo (atiende la parte del catálogo que quedó pendiente).
27. **Axia NOMs (aviso):** el formato de queja y la variante de VII.4.4 cubren el mecanismo de quejas de la NOM-035 (8.1 b) y el procedimiento de actuación (8.2 g 2) para los clientes que solo tienen Axia NOMs; con eso puede marcarse atendido su encargo del 08/12/2026.

*Para Axia NOMs (aviso)*
22. El 6.2 de COMP-PO-035 cambia por el subcomité (encargo 12 del corte 4); NOM035-PO no cambia.

**Para el registro de Axia Compliance**
12. C5 nueva. Ajuste de COMP-PO-035, 6.2 (VI.3), aprobado por el usuario el 13/12/2026. **Ajuste adicional por el corte 4:** en el segundo guion del 6.2, después de «… que puede pedir medidas de protección inmediatas para la persona afectada», agregar «; un subcomité de atención y seguimiento, paritario y que se instala para cada caso, resuelve sobre los hechos». En el último guion, cambiar «con base en el resultado de la investigación» por «con base en lo que ese subcomité tenga por acreditado». Las fuentes [V] de II.1 para la sección 7 del mapa (vigilancia normativa).

---

## XI. Encargos de Axia RH para esta línea (`axia-rh/encargos-para-axia-compliance.md`), atendidos en este corte

| Encargo | Cómo queda | Dónde |
|---|---|---|
| Pruebas para la defensa en juicio | Atendido: la Unidad de Atención entrega las constancias y pruebas indispensables, protegiendo la identidad | P22; COMP-CD 11 bis; aviso del canal, 6; encargo 20 |
| Contenido mínimo del informe de conclusión y del FD-6 | Atendido: contenido mínimo y `FD6_CONFORMIDAD`; sin medidas que cambien las condiciones de quien denunció sin su conformidad; copia del acta de audiencia | P11; COMP-PR 7.2 a) y 7.4 d) |
| C4: el art. 4 sí contiene la regla del acuse | Atendido: C4 se cierra sin corregir las instrucciones del proyecto | II.2; para el registro del Cerebro |
| Lo que devuelve Axia RH al canal | Confirmado: con el estado, la medida y la fecha de notificación del FD-3 (o la fecha del aviso de rescisión, encargo 15) se cierra el folio; con COMPLIANCE_PROTOCOLO_ACUERDO_FECHA se emite la versión final del protocolo. Falta que el acta 6.11 incluya consejeras y padrón (encargo 14) | Encargos 14 y 15 |

---

## X. Pendientes de validación (Etapa 7)

| # | Tema | Qué falta |
|---|---|---|
| Q1 | Clientes que solo tienen Axia NOMs | **Resuelta por el usuario el 13/12/2026 (opción recomendada):** AEXIS recibe y acusa (decisión 37 intacta) y la investigación la hace quien designe la Dirección (H.1 de NOM035-PO), con acceso caso por caso; AEXIS investiga solo si se contrata. Requiere que el acceso excepcional de la persona investigadora (encargo a Axia Plataforma) cubra también a estos clientes. En esa versión, COMP-PR 7.3 dice «la persona que designe la Dirección» y COMP-CD 4 conserva la Unidad de Atención |
| Q2 | Cómputo del plazo desde FR (P4) | **Confirmado** por el usuario el 13/12/2026 |
| Q3 | Acuerdo del protocolo en la Comisión del RIT o con el sindicato | **Confirmado** el 13/12/2026. Falta que Axia RH diga si basta el acta de la Comisión o se requiere formato propio (encargo 4) |
| Q4 | Aviso de privacidad propio del canal | **Confirmado** el 13/12/2026; redactado en VII.3 |
| Q5 | Conservación de 5 años y capacitación de todo el personal al ingreso y cada año | **Confirmado** el 13/12/2026. Las periodicidades de las demás capacitaciones (P17) quedan como propuesta para Axia CYA |
| Q6 | Acuse del protocolo por firma en lugar de registro de lectura | **Confirmado** el 13/12/2026 |
| Q8 | Empresas con menos de 15 personas trabajadoras sin subcomité (P19) | **Confirmado** el 13/12/2026 |
| Q9 | Tamaño del subcomité: 3 integrantes hasta 100 personas trabajadoras y 5 a partir de 101 (P19) | **Confirmado** el 13/12/2026 |
| Q10 | Revisión final del usuario de COMP-CD, COMP-PR, aviso del canal y piezas de VII.4 | Resuelta: aprobada el 15/12/2026. Ya puede generarse la especificación para programación |
| Q7 | Verificaciones | **Hechas en el corte 6:** art. 994, fr. VI (corregido su alcance); LGRA, art. 25, fr. IV; Convenio 190 (06/07/2023); NOM-035, 4.12; CNPP, art. 222; art. 3o. Bis (literal, por el modelo oficial); LGAMVLV (nombre y arts. 10, 11 y 13); LFPDPPP, arts. 2, 8 y 9. **Siguen pendientes:** registro digital del criterio sobre investigación y prescripción (ya no condiciona el diseño); art. 1002 de la LFT para la falta del protocolo; rangos de multa solo en fuentes secundarias; reglamento de la LFPDPPP (no encontré publicación) |

---

**Fuentes añadidas en el corte 6:** LGAMVLV vigente (diputados.gob.mx/LeyesBiblio/pdf/LGAMVLV.pdf); LFPDPPP vigente (diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf); art. 994 LFT, art. 25 LGRA y art. 222 CNPP en mley.mx; OIT México y Basham sobre el Convenio 190; NOM-035 (platiica.economia.gob.mx), 4.12; Modelo de Protocolo de la STPS, PDF oficial cargado por el usuario.

**Fuentes consultadas en el corte 1 (13/12/2026):** LFT vigente, última reforma DOF 14/05/2026 (diputados.gob.mx/LeyesBiblio/pdf/LFT.pdf); reforma 51 de la LFT, DOF 15/01/2026 (diputados.gob.mx/LeyesBiblio/ref/lft/LFT_ref51_15ene26.pdf); NOM-035-STPS-2018 (DOF 23/10/2018; copia de platiica.economia.gob.mx); art. 517 LFT (mley.mx); resúmenes del Modelo de Protocolo STPS de 2020 (IDC, Littler); rubro del criterio de colegiados sobre prescripción e investigación (vLex, sin datos de identificación).
