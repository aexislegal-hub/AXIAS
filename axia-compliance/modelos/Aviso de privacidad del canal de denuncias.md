# Aviso de privacidad del canal de denuncias

Hilo 1 de Axia Compliance (canal de denuncias y protocolo), con autorización del Cerebro de Axia Compliance · 14/12/2026 · Versión 1.4 (23/12/2026) · Estado: **aprobado por el usuario en revisión final**: v1.0, el 15/12/2026; v1.1, el 21/12/2026; v1.2, el 23/12/2026; v1.3, aceptada por el usuario el 23/12/2026 (revisión cruzada). La v1.4 es **definitiva**: el usuario terminó su revisión final el 23/12/2026 (tarjeta, «Sí, fusionar; quedan definitivos»).

**Cambios de la v1.4 (23/12/2026, Nota de Cerebro; revisión final):** (1) aviso integral, 3, y simplificado: dicen que las finalidades no requieren consentimiento (LFPDPPP, arts. 15, fr. III, y 16, fr. II). (2) Aviso integral, 8: cómo retirar el consentimiento para revelar la identidad (art. 7, último párrafo). (3) Aviso integral, 9: versión y fecha. Cotejo literal con la LFPDPPP vigente (Cámara de Diputados; última reforma, DOF 14/11/2025). Variables nuevas: COMPLIANCE_AVISO_VERSION y COMPLIANCE_AVISO_FECHA.

**Cambio de la v1.3 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** solo el apartado 5 del aviso integral: el subcomité también conoce el acta de audiencia (COMP-PR 6 ter.4), y con menos de 15 personas trabajadoras el aviso no menciona al subcomité. Hallazgo 3.

**Cambio de la v1.2 (23/12/2026, Nota de Cerebro; pedido por el usuario):** solo el apartado 8 del aviso integral. Dice qué acompaña una solicitud de derechos, que puede presentarla un representante, que es gratuita y que la identificación no llega a la Empresa. Cotejo literal con la LFPDPPP vigente (Cámara de Diputados; última reforma, DOF 14/11/2025), arts. 15, frs. IV y V, 28, 31, 33 y 34. Sin variables nuevas en el texto.

**Cambio de la v1.1 (21/12/2026, Nota de Cerebro):** solo el aviso simplificado (VII.3.1): domicilio, datos que se tratan y cómo limitar su uso, que también pide el simplificado por medios electrónicos (LFPDPPP, art. 16, fr. II, en relación con el art. 15, fr. I, II y IV; cotejo de Axia NOMs, sin cotejo literal con el PDF). Limitar el uso se pide en el propio canal y no en AVISO_CORREO_DATOS, que suele atender RH (P8). Sin variables nuevas.

**Origen:** corte 7 del hilo 1, sección VII.3 (`axia-compliance/cortes/Corte - Canal de denuncias y protocolo.md`, PR 2). Se publica en main por el encargo de Axia Plataforma del 14/12/2026 para que la plataforma genere el documento. El análisis, los escenarios y el impacto en el sistema siguen en el corte.

**Nombres de variables:** los del diccionario v1.24 (encargo de Axia Plataforma del 14/12/2026): COMPLIANCE_FOLIO → EXP_FOLIO_CANAL; CC_* → COMPLIANCE_CC_*; ACTA_* → COMPLIANCE_ACTA_*; COMPLIANCE_PLANTILLA_TOTAL → PLANTILLA_NUM. REF_ART_84 se sustituyó por el número fijo del artículo del RIT (84). Las referencias internas a P, Q y numerales remiten al corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen.

---

**Por qué existe.** El canal lo puede usar cualquier persona (art. 74 del RIT; COMP-CD 2). El aviso de personas trabajadoras no cubre a externos ni explica el tratamiento de denuncias, y el aviso de reportes por QR (Axia RH) solo cubre reportes de seguridad y salud. Las denuncias contienen datos sensibles (vida sexual, salud, origen, otras categorías de discriminación) de quien denuncia y de terceros.

**Base del tratamiento (LFPDPPP, arts. 8 y 9, fr. I [V]; reglamento no publicado).** No se pide consentimiento: el tratamiento es necesario para cumplir obligaciones legales de la Empresa (LFT, art. 132, fr. XXXI, y art. 133, fr. XIII; NOM-035, 8.1 b). Los datos sensibles de la persona que denuncia los aporta ella misma. Si al publicarse el reglamento se exige consentimiento expreso para datos sensibles aun en este supuesto, se añade una casilla al formulario. Responsable: la Empresa. La Unidad de Atención (AEXIS en el sistema) actúa como encargada, por cuenta de la Empresa (contrato AEXIS–cliente, encargo ya pedido a Axia Plataforma). El aviso no nombra a la encargada, para no llevar marca.

**Variables:** `PATRON_RAZON_SOCIAL`, `PATRON_DOMICILIO` y `AVISO_CORREO_DATOS` (empresa), `CANAL_DENUNCIAS` y `COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS`. Desde la v1.4, `COMPLIANCE_AVISO_VERSION` y `COMPLIANCE_AVISO_FECHA` (nombres propuestos, PL-38).

**Punto delicado (P8).** El correo de datos personales (`AVISO_CORREO_DATOS`) suele atenderlo RH. Una solicitud de acceso sobre una denuncia no puede llegar a RH. El aviso dirige esas solicitudes al propio canal, con el folio.

#### VII.3.1 Aviso simplificado (en el formulario, antes de «Enviar»)

**Aviso de privacidad.** {{PATRON_RAZON_SOCIAL}}, con domicilio en {{PATRON_DOMICILIO}}, es responsable de los datos de esta denuncia: los hechos que describa, las pruebas que acompañe, los datos de las personas involucradas y, si decide identificarse, su nombre y su medio de contacto. Pueden incluir datos sensibles, como los relativos a la salud o la vida sexual. Los usa solo para recibirla, investigarla, adoptar las medidas que correspondan y dar seguimiento, en cumplimiento de sus obligaciones legales; para eso no se requiere su consentimiento. Puede denunciar sin identificarse. Su identidad no se revela a la persona denunciada ni a la Empresa sin su consentimiento. Incluya solo los datos de otras personas que sean necesarios para entender los hechos. Para limitar el uso o la divulgación de sus datos, pídalo por este mismo canal con su folio. Consulte el aviso de privacidad integral aquí [enlace].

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
Estas finalidades no requieren su consentimiento. Solo se le pide para revelar su identidad (apartado 5). Los datos no se usan para ninguna otra finalidad.

**4. Denuncias sin identificarse.** Puede denunciar sin dar su nombre. Al enviar, recibe un folio y una clave para consultar el estado de su denuncia y aportar información sin identificarse. No se intentará identificar a quien denuncia sin identificarse.

**5. Confidencialidad y acceso.** Solo la Unidad de Atención y, en su caso, la persona designada para investigar el caso concreto, tienen acceso a las denuncias. En las quejas de violencia, acoso, hostigamiento sexual o discriminación, [SI PLANTILLA_NUM ≥ 15]quienes integran el subcomité que se instala para resolver el caso conocen solo el informe de investigación, el acta de audiencia y las pruebas que pueden mostrarse a la persona denunciada, y [FIN SI]la persona consejera conoce solo lo que la persona afectada decida compartirle. Cada consulta queda registrada. La identidad de quien denuncia no se revela a la persona denunciada ni a la Empresa sin su consentimiento expreso. La Empresa recibe solo la información indispensable para aplicar las medidas que correspondan.

**6. Comunicación de datos.** Los datos solo se comunican, incluso a la Empresa para defender una medida derivada de la denuncia, sin requerir su consentimiento, en los supuestos de excepción que prevé la Ley, entre ellos cuando sea necesario para cumplir una obligación legal, para atender un requerimiento de autoridad competente, o para reconocer, ejercer o defender un derecho en un procedimiento. A la persona denunciada se le dan a conocer los hechos y las pruebas necesarios para su defensa, sin revelar la identidad de quien denunció. La plataforma del canal la provee un tercero que trata los datos por cuenta de la Empresa, con obligación de confidencialidad.

**7. Conservación.** Los expedientes de denuncia se conservan durante {{COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS}} años después de su cierre y, después, se suprimen. La información que forme parte de un expediente disciplinario se conserva conforme al reglamento interior de trabajo.

**8. Derechos.** Puede pedir el acceso, la rectificación o la cancelación de sus datos, oponerse a su uso o limitarlo. Si se trata de una denuncia, la solicitud se presenta en el propio canal, en {{CANAL_DENUNCIAS}}; para cualquier otro asunto sobre sus datos, puede escribir a {{AVISO_CORREO_DATOS}}. El trámite es gratuito y puede hacerlo usted o su representante. Indique su nombre, un medio para recibir la respuesta, el folio, si lo tiene, los datos de que se trata y lo que pide, y acompañe una copia de su identificación y, en su caso, el documento que acredite la representación. Si la solicitud se refiere a una denuncia, solo la Unidad de Atención conoce esa identificación: no se entrega a la Empresa ni a la persona denunciada. La respuesta se da dentro de los plazos de la ley y, si se niega algo, explica el motivo. El acceso no comprende los datos de otras personas ni la identidad de quien denunció. La cancelación de datos que deban conservarse como evidencia se sujeta al apartado 7. Si aceptó que se revelara su identidad, puede retirar ese consentimiento en cualquier momento por el propio canal; basta indicar su folio. El retiro no alcanza lo que ya se hubiera comunicado. Si es persona trabajadora de la Empresa, rige además su aviso de privacidad para personas trabajadoras. Si considera vulnerado su derecho a la protección de datos personales, puede acudir ante la Secretaría Anticorrupción y Buen Gobierno.

**9. Cambios.** Los cambios a este aviso se publican en esta misma página. Versión {{COMPLIANCE_AVISO_VERSION}}, vigente desde el {{COMPLIANCE_AVISO_FECHA}}.

*[Notas de redacción, no se imprimen: (1) Corte 6: se nombra a la Secretaría Anticorrupción y Buen Gobierno, como el aviso de QR, porque así lo dice la LFPDPPP vigente (art. 2, fr. XV) [V]. (2) El acceso a datos de la persona denunciada sobre su propio expediente se limita para proteger a quien denunció y a testigos [PV: criterio de la autoridad sobre las excepciones de la LFPDPPP de 2025]. (3) 8 (v1.2): la ley pide acreditar la identidad (arts. 28, fr. II, y 33, fr. I), también a quien denunció sin identificarse; por eso se aclara quién la conoce. Consultar el estado de la denuncia o aportar información no es una solicitud de derechos: bastan el folio y la clave.]*
