# Corte - F3 Contratante

Fecha: 20/12/2026 · Hilo de F3 de Axia REPSE: «Verificación de proveedores (posición de contratante)» · Estado: **función decidida: el usuario aprobó F3-1 a F3-7 el 20/12/2026 («Todas, como se recomiendan»; provisionales hasta la revisión final, instrucciones, sección 12).** Las recomendaciones R1 a R11 se integran a las reglas. La sección VI contiene las reglas decididas: base de la especificación para programación, que se redacta cuando el Cerebro integre este corte y el usuario la pida. Los nombres de datos son propuestas al Cerebro; no se crean variables.

**Convenciones de este corte** (las mismas de los cortes anteriores).

- Carácter: **[H]** hallazgo jurídico · **[R]** recomendación · **[E]** decisión estratégica para el usuario.
- Verificación: **✔** fuente oficial (SIDOF o texto del decreto publicado por el IMSS) · **◐** solo en parte, en fuente secundaria o por interpretación · **✘** por verificar. Nada marcado ◐ o ✘ pasa a una regla sin cerrarse (VII).
- Niveles de materialidad: **(a)** ley laboral, de seguridad social o del registro · **(b)** requisito fiscal para deducir o acreditar · **(c)** evidencia de que el servicio existió y tiene razón de negocios.
- En este corte **«la Empresa» es la contratante (beneficiaria)** y **«el Proveedor»** es la prestadora de servicios u obras especializadas que la Empresa contrata. En los modelos rigen las convenciones de `base-comun/`.

---

## 0. Lo que aplica del registro, del mapa y de los cortes anteriores

- **D1:** la línea se diseñó primero para la prestadora; F3 es la segunda etapa y reutiliza lo decidido sin duplicar datos cuando la Empresa también es prestadora.
- **D3 (parcial, 16/12/2026):** «El proveedor no sube nada a la plataforma. Se descarta el acceso o enlace de carga para proveedores; lo que la Empresa reciba de un tercero lo carga ella.» F3 se diseña sobre esa regla; no se replantea.
- **D4:** validación manual con bitácora; automática solo donde el programador confirme factibilidad (padrón, CFDI, opiniones: preguntas F-1 a F-5 de la corrida 7 de Axia Plataforma).
- **D5:** bloquea solo por registro o actividad; F3 aplica el mismo criterio del lado contratante (F3-2).
- **D7:** catálogo único de proveedores en esta línea; la NOM-017 lo lee para el contratista de tipo «Servicios u obras especializadas». Sin Axia REPSE, la NOM-017 captura en la misma tabla y con los mismos nombres. Este corte fija esos nombres (VI.9) y atiende el encargo de Axia NOMs del 19/12/2026.
- **F1:** REPSE_REVISIONES (revisión mensual con bitácora, F1-4) y REPSE_NOTIFICACIONES (todas las autoridades, C-1; diligencias, F6-3).
- **F2:** REPSE_CONTRATOS como entidad, sus estados, la verificación del objeto y la actividad preponderante (F2-3), la lista de revisión del contenido mínimo y el Anexo REPSE (F2-1). F2-4: el tercero de «servicio distinto» entra al catálogo de proveedores y su verificación es de F3.
- **F4:** carga mensual y lectura de XML sin consulta al SAT (F4-1), fecha de cobro desde el XML (F4-3), confirmación en lote y nunca envío automático (F4-5).
- **F5:** expediente por contrato y mes (F5-1), niveles Base y Reforzado (F5-2), evidencia que no se edita ni se fecha hacia atrás (R1).
- **F6:** carpeta para la inspección del Cliente con NSS solo si hay inspección (F6-4); tablero de preparación, indicador 19 «Prestadoras que la Empresa contrata», hoy «Fuera de Axia REPSE hasta F3»; conservación C1 a C8 (F6-5).
- **Autodiagnóstico (AD-1, AD-4):** la ruta de contratante (K1 a K8) pasa a F3 como plan de arranque, sin entrar como «Cuenta».
- **Hilo 1:** II.5 y II.6 (documentación de LISR y LIVA; responsabilidad solidaria), VI.2 (lo que la contratante exige) y T1, T8.

---

## I. Diagnóstico ejecutivo

1. **[H] Para la contratante, el registro del Proveedor es requisito de la deducción y del acreditamiento, no solo de legalidad laboral.** La LISR (27 fr. V, tercer párrafo) y la LIVA (5o. fr. II, segundo párrafo) obligan a la Empresa a **verificar que el Proveedor cuente con el registro** y a **obtener** la documentación del personal y de los impuestos ✔. Sin eso, el pago no es deducible y el IVA no es acreditable (T8). Ninguna de las dos fija cada cuánto se verifica el registro ◐.
2. **[H] La documentación llega después del pago, no antes.** El IVA que el Proveedor declara es el del periodo en que la Empresa pagó, y el Proveedor tiene hasta el último día del mes siguiente para entregarlo ✔. Por eso «bloquear el pago hasta tener los documentos de ese pago» es imposible. **[R]** Lo que sí se puede condicionar es el pago siguiente: registro vigente con la actividad, documentación de los pagos anteriores al corriente y recepción del servicio (F3-3).
3. **[H] Si la Empresa no obtiene la documentación del IVA, debe presentar declaración complementaria disminuyendo el acreditamiento** (LIVA 5o. fr. II) ✔. Es una consecuencia con fecha, que el sistema puede convertir en tarea para el área fiscal (F3-4).
4. **[H] La Empresa contratante responde solidariamente** por las obligaciones laborales (LFT 14), de seguridad social (LSS 15-A, previo requerimiento al Proveedor) y de vivienda (Ley del INFONAVIT 29 Bis) del personal que le prestó el servicio ✔, y fiscalmente si contrató en contravención del art. 15-D (CFF 26 fr. XVI) ✔. La multa de la LFT 1004-C alcanza también a la beneficiaria ✔ (autodiagnóstico, AD-3).
5. **[H] El límite de fondo es de la Empresa, no del Proveedor:** el servicio no debe formar parte del objeto social ni de la actividad económica preponderante de la beneficiaria (LFT 13) ✔. Desde la posición contratante, la Empresa se verifica **a sí misma**. Si la Empresa también es prestadora, el sistema ya conoce sus actividades registradas (REPSE_ACTIVIDADES) y puede advertir la coincidencia sin captura (R4).
6. **[H] La inspección a la beneficiaria pide lo que la Empresa no genera** (Protocolo, anexo 3; corte F6, II.3) ✔: lista de **todas** las personas del Proveedor puestas a disposición en su centro con nombre, puesto, actividad, empleador y NSS «y/o» fecha de nacimiento; el contrato con su contenido; y la inscripción al IMSS de esas personas. Casi todo eso viaja ya en la documentación de LISR que la Empresa debe obtener (CFDI de nómina con NSS y comprobante de cuotas). **[R]** Basta ordenarlo, no pedir más (F3-7).
7. **[H] Ninguna norma pide a la contratante opiniones de cumplimiento del Proveedor** ✔ (hilo 1, II.5). Sirven para administrar la responsabilidad solidaria, no para deducir. **[R]** Pedirlas solo donde el riesgo lo justifica (nivel Reforzado, F3-5).
8. **[H] El catálogo único ya tiene tres puertas de entrada:** alta directa en F3, el tercero de «servicio distinto» de F2-4 y el contratista de tipo «Servicios u obras especializadas» de la NOM-017 (D7). **[R]** Una sola tabla con nombres canónicos (VI.9), que la NOM-017 lee.
9. **[E] El riesgo más frecuente no es el Proveedor sin registro, sino el servicio que en los hechos no lo requería o que sí lo requería y nadie lo detectó.** Comprar bienes o rentar equipo sin operador no es subcontratación; un servicio con personal del Proveedor ejecutado en beneficio de la Empresa sí lo es (LFT 12 a 15) ◐ en los casos intermedios. El sistema no puede decidirlo: pregunta, aplica el criterio conservador ante la duda y registra quién concluyó qué (F3-1).

---

## II. Análisis jurídico

### II.1 Fuentes revisadas en este hilo

| Fuente | Qué se confirmó | Estado |
|---|---|---|
| Decreto de reforma, DOF 23/04/2021 (texto publicado por el IMSS), ya leído en el hilo 1 y en F2 | LFT 12 a 15 y 1004-C (multa también a la beneficiaria); LSS 15-A; Ley del INFONAVIT 29 Bis; CFF 15-D y 26 fr. XVI; LISR 27 fr. V, tercer párrafo, y 28 fr. XXXIII; LIVA 5o. fr. II, segundo párrafo | ✔ en contenido (hilo 1, II.1) |
| Decreto de reforma a la LISR, DOF 13/11/2026 (SIDOF, docFuente 5803758), en vigor el 01/01/2027 | Reforma el art. 27 fr. V **párrafo primero** (pagos al extranjero) y fr. XVIII (anticipos); en el texto leído, el tercer párrafo de la fr. V (servicios especializados) y el art. 28 fr. XXXIII no cambian | ✔ en lo leído (los últimos 20,000 caracteres del documento no se leyeron; VII.1) |
| LIVA 5o. fr. II, segundo párrafo (paráfrasis de IDC, 08/05/2026) | Verificar el registro al pagar; obtener copia de la declaración del IVA y del acuse de pago del periodo en que se pagó; el Proveedor entrega a más tardar el último día del mes siguiente; sin la documentación, complementaria que disminuye el acreditamiento | ✔ en contenido (coincide con el hilo 1); ◐ en literalidad del plazo para la complementaria (VII.3) |
| LIVA 1-A fr. IV (retención del 6 % por servicios con personal) | Derogada por el decreto de 23/04/2021, con efectos desde la entrada en vigor de las disposiciones fiscales (prórroga al 01/09/2021) | ◐ (fuentes secundarias concordantes: IDC, El Contribuyente) |
| Protocolo de Inspección (STPS, septiembre de 2025), anexo 3, ya leído en F6 | Lo que se pide a la beneficiaria: lista de personas puestas a disposición, contrato y acreditación de su inscripción al IMSS | ✔ (corte F6, II.3) |
| Resolución Miscelánea Fiscal 2026 | Ninguna facilidad localizada para la contratante (corte F4, VII.1). La RMF 2027 no se había publicado al 20/12/2026 | ◐ (VII.2) |
| CFF 69-B (listas de contribuyentes con operaciones presuntamente inexistentes) | Riesgo para quien dio efectos a CFDI de un emisor en la lista definitiva; texto y plazos vigentes tras la reforma de 07/11/2025 no revisados en este hilo | ✘ (VII.4) |

### II.2 Cuándo la Empresa necesita que el Proveedor tenga registro (F3-1)

- **[H]** Se requiere registro cuando el Proveedor presta servicios u obras especializados **con personal propio** en beneficio de la Empresa (LFT 13 y 15; disposiciones, definiciones) ✔. La subcontratación de personal (poner personas a disposición) está prohibida en cualquier caso (LFT 12) ✔.
- **[H]** No es subcontratación comprar bienes, arrendar equipo sin operador, licenciar software ni recibir un servicio en que no interviene personal del Proveedor en beneficio de la Empresa (corte F2, II.4) ◐. Los casos intermedios (servicios profesionales ocasionales, mantenimiento por evento, servicios prestados desde las instalaciones del Proveedor) no tienen criterio oficial localizado en este hilo ✘ (VII.5).
- **[R]** La pregunta se hace **por contrato**, no por proveedor: un mismo Proveedor puede vender bienes y además prestar un servicio con personal. Se redacta sobre personas, no sobre «proveedores», para no producir falsos positivos (criterio de F2-4).
- **[E]** Ante la duda, el criterio conservador (tratarlo como especializado y verificar el registro) cuesta una consulta al padrón; el criterio contrario puede costar la deducción, el acreditamiento y la multa del 1004-C. El responsable puede concluir lo contrario con un análisis registrado (F3-1).

### II.3 Verificación previa (F3-2)

- **[H] Registro y actividad.** La LISR y la LIVA piden verificar que el Proveedor «cuente con el registro» ✔; el Décimo Octavo pide que el contrato cite «el registro y folio de la actividad … vigente» ✔. Un registro vigente que no ampara la actividad contratada no sirve: el servicio prestado sería una actividad no registrada (causa de cancelación del Proveedor, Décimo Quinto; para la Empresa, servicio sin registro para efectos de LFT 1004-C) ◐.
- **[H] Fuente.** El padrón público muestra Folio REPSE, número y fecha del aviso, vigencia como fecha de vencimiento y actividades numeradas sin folio propio (corte F1, II.8) ✔. La consulta automática depende de la factibilidad (F-2); mientras tanto, captura de lo que muestra el padrón con archivo de la consulta y bitácora (D4).
- **[H] Objeto social y actividad preponderante de la Empresa.** Ni la LFT ni las disposiciones los definen (corte F2, II.3) ✔. La fuente de la actividad es la constancia de situación fiscal de la Empresa (PATRON_ACTIVIDAD, de la entrevista inicial); la del objeto social, el acta (documento ACTA de la entrevista inicial), sin variable de texto hoy (V, encargo propuesto). El sistema no decide: registra fuente, análisis y quién concluyó (criterio de F2-3).
- **[H] Empresa que también es prestadora.** Si la actividad contratada coincide con una actividad que la Empresa tiene registrada, forma parte de su objeto social y de lo que ella misma presta: el servicio no sería especializado respecto de ella (LFT 13; corte F2, II.4) ◐ por interpretación. **[R]** Cruce automático con REPSE_ACTIVIDADES (R4), que obliga al análisis del responsable y, si se trata del mismo servicio que la Empresa presta a un cliente, remite a la alerta de F2-4.
- **[H] Grupo empresarial.** Los servicios complementarios o compartidos dentro del grupo son especializados con la misma condición (LFT 13, segundo párrafo) ✔. Son el caso típico que revisa una autoridad por simulación: factor de Reforzado (F3-5).

### II.4 Documentación de cada pago (F3-4)

| Documento | Fuente | Para qué | Cuándo | Consecuencia si falta |
|---|---|---|---|---|
| CFDI de nómina del personal que prestó el servicio | LISR 27 fr. V ✔ | Deducir | Sin plazo legal ✔; plazo interno igual al del IVA | No deducible (T8) |
| Recibo bancario del entero de las retenciones de ese personal | Ídem ✔ | Deducir | Ídem | Ídem |
| Comprobante del pago de cuotas al IMSS | Ídem ✔ | Deducir | Ídem | Ídem |
| Comprobante del pago de aportaciones al INFONAVIT | Ídem ✔ | Deducir | Ídem | Ídem |
| Declaración del IVA del periodo en que la Empresa pagó y acuse de pago | LIVA 5o. fr. II ✔ | Acreditar | A más tardar el último día del mes siguiente al pago ✔ | Complementaria que disminuye el acreditamiento ✔ |
| Verificación del registro | LISR 27 fr. V; LIVA 5o. fr. II ✔ | Deducir y acreditar | Al pagar ◐ (la LIVA lo liga al pago; ninguna fija frecuencia) | Ídem |

- **[H]** La ley dice «obtener», no «exigir antes de pagar» ✔. El plazo del IVA lo corre el pago de la Empresa: la Empresa conoce esa fecha (a diferencia de la prestadora en F4-3); sale de su propio registro de pagos.
- **[H]** No hay facilidad vigente que sustituya esa documentación por los acuses del ICSOE o del SISUB (corte F4, VII.1) ◐. Mientras no aparezca, se pide lo que exige la ley.
- **[H] Momento de la deducción.** La documentación de la fr. V se exige como requisito de la deducción; si basta reunirla al cierre del ejercicio (LISR 27 fr. XVIII) o debe tenerse en el mes en que se deduce en pagos provisionales no se confirmó ✘ (VII.6). **[R]** El sistema avisa al área fiscal por pago, con plazo interno igual al del IVA, y deja el riesgo de la deducción en rojo hasta completarla.

### II.5 Responsabilidad solidaria (F3-7)

| Materia | Fuente | Cuándo responde la Empresa | Lo que la protege |
|---|---|---|---|
| Laboral | LFT 14 ✔ | Si el Proveedor incumple con las personas que le prestaron el servicio | Contrato con la indemnidad del Proveedor; prueba de pagos (CFDI de nómina); que el personal no reciba instrucciones de la Empresa |
| Seguridad social | LSS 15-A ✔ (previo requerimiento al Proveedor ◐ en literalidad, hilo 1, VII.7) | Cuotas del personal que le prestó el servicio | Comprobantes de pago de cuotas por periodo; aviso del requerimiento al Proveedor |
| Vivienda | Ley del INFONAVIT 29 Bis ✔ | Aportaciones de ese personal | Comprobantes de aportaciones por bimestre |
| Fiscal | CFF 26 fr. XVI ✔ | Si contrató en contravención del 15-D (subcontratación de personal o servicio no especializado) | Que el servicio sea especializado, con registro y actividad, y que no forme parte de su objeto (F3-1, F3-2) |
| Multa laboral | LFT 1004-C ✔ | Subcontratación de personal o sin registro | Ídem |

- **[H]** Sin requerimiento al Proveedor, el IMSS no puede cobrar a la Empresa como solidaria (LSS 15-A) ◐. Un requerimiento recibido por la Empresa es un hecho con plazo: entra a REPSE_NOTIFICACIONES (C-1).
- **[R]** La plataforma **no estima montos** de exposición (no tiene la información y sería una cifra sin sustento); muestra por Proveedor el **estado del riesgo** con sus causas (VI.7).

### II.6 Datos personales de terceros (O23 desde la otra posición)

- **[H]** La Empresa recibe datos de personas trabajadoras del Proveedor (RFC, CURP, NSS, salario) porque la ley la obliga a obtenerlos (LISR 27 fr. V); el tratamiento por obligación legal no requiere consentimiento (LFPDPPP 2025, arts. 9 fr. I y 36 fr. I; corte F4, II.5) ✔.
- **[R]** Minimización: no pedir listas con domicilios, teléfonos, fotografías ni expedientes; acceso solo para el responsable de proveedores y los perfiles que ya ven nómina; conservación por el régimen fiscal (C9 a C11 propuestas, VI.8). El NSS ya viaja en el CFDI de nómina; la fecha de nacimiento no se pide (criterio de F6-4).

### II.7 Inspección a la Empresa como beneficiaria (anexo 3)

- **[H]** El inspector pide a la beneficiaria enlistar a **todas** las personas puestas a disposición en el centro, exhibir el contrato y acreditar la inscripción al IMSS (corte F6, II.3) ✔. La IS puede iniciar en la beneficiaria (corte F6, II.2) ✔.
- **[R]** Carpeta del beneficiario por centro, generada de lo que existe: proveedores con personal en ese centro, contrato vigente con su contenido, aviso de registro verificado, lista de personas (de la NOM-017 o de los CFDI de nómina recibidos) y comprobantes de cuotas del último periodo. Es una variante más del expediente de F6 (F6-1), no un expediente nuevo.

---

## III. Depuración

| Lo que no aporta | Por qué | Consecuencia de quitarlo |
|---|---|---|
| Pedir al Proveedor su acta constitutiva, poder y comprobante de domicilio | La ley pide verificar el registro, no reexpedientar al Proveedor; el padrón y el aviso acreditan el registro | Menos datos de terceros; el contrato identifica a las partes |
| Opiniones de cumplimiento mensuales de todos los proveedores | No son requisito legal (II.1, I.7); para la mayoría es carga sin efecto | Solo en Reforzado (F3-5); en Base, si el contrato lo pacta |
| Acuses del ICSOE y del SISUB del Proveedor | No sustituyen la documentación de LISR y LIVA (II.4) y traen datos de personas de otros clientes del Proveedor | Solo si el contrato lo pacta, limitados al contrato de la Empresa |
| Lista del personal con fecha de nacimiento, domicilio o fotografía | El anexo 3 se cumple con el NSS (F6-4) | Ninguna |
| Un catálogo de proveedores en la NOM-017 y otro en F3 | Contradice D7 | Una tabla (VI.9) |
| Un segundo registro de contratos para la posición contratante | Duplica número, fechas, actividades, lugares, documentos, estado y conservación de REPSE_CONTRATOS | Una entidad con posición (R1) |
| Una revisión mensual separada para proveedores | La Empresa prestadora ya tiene la de F1-4 | Una sola tarea mensual con renglones por proveedor (R2) |
| Estimación del monto de la responsabilidad solidaria | Sin datos de nómina completa ni de adeudos del Proveedor, sería una cifra inventada | Estado del riesgo con causas (II.5) |
| «Constancia de no adeudo» o carta del Proveedor de que cumple | Declaración sin valor probatorio frente a la autoridad; aparenta cumplimiento | Ninguna: la prueba son los comprobantes de pago |
| Enlace de carga para el Proveedor | Descartado por D3 | La Empresa carga lo que recibe; la solicitud mensual sale por correo (F3-4) |

---

## IV. Matriz de propuestas y escenarios

### IV.1 Decisiones del usuario (aprobadas el 20/12/2026, todas como se recomendaron)

| # | Problema | Riesgo | Cambio propuesto | Carácter | Recomendación |
|---|---|---|---|---|---|
| **F3-1** [E] | No todo proveedor necesita registro y el sistema no puede decidirlo solo | Servicio especializado contratado como si no lo fuera: sin deducción, sin acreditamiento y multa del 1004-C a la Empresa | **Pregunta por contrato:** «¿Personas trabajadoras del Proveedor ejecutarán el servicio en beneficio de la Empresa, en sus instalaciones o fuera de ellas?» **Sí** → servicio especializado, F3 completo · **No** (bienes, arrendamiento sin operador, licencias) → el Proveedor queda en el catálogo, fuera de F3 · **No sé** → se trata como especializado mientras el responsable no registre un análisis con su fuente. Cambiar a «No» exige ese análisis (bitácora) | Obligatorio | Sí, con el criterio conservador ante la duda |
| **F3-2** [E] | Contratar sin verificar el registro, la actividad o el objeto propio | Pago no deducible ni acreditable; servicio prohibido si forma parte del objeto de la Empresa (LFT 13; CFF 15-D) | **Verificación previa por contrato:** (1) padrón: registro vigente y actividad que ampara cada servicio del contrato, con archivo de la consulta, quién y cuándo; (2) objeto social y actividad preponderante de la Empresa: fuente, cruce automático con REPSE_ACTIVIDADES si la Empresa es prestadora (R4) y análisis del responsable. **Bloqueo** (criterio de D5): con registro vencido o cancelado, actividad no amparada o conclusión «forma parte», el contrato no pasa a Vigente, no se genera el Anexo REPSE y no hay visto bueno de pago. Con renovación del Proveedor presentada y sin resolver, alerta roja sin bloqueo (criterio de D8), si la Empresa tiene el folio de ingreso | Obligatorio | Sí |
| **F3-3** [E] | La plataforma no paga, pero el pago es el momento de riesgo | Pagar a un Proveedor con registro cancelado o con documentación atrasada acumula pagos no deducibles | **Visto bueno de pago por CFDI recibido:** Liberado · Retenido (con causa) · Liberado por excepción. Requisitos: contrato Vigente; registro con la actividad verificado en el mes del pago; documentación de los pagos anteriores sin vencidos; recepción del servicio del periodo confirmada por el área usuaria (F3-5). **La excepción la autoriza un usuario distinto del responsable de proveedores** (por omisión, el Administrador), con motivo en bitácora. El área de pagos recibe el estado por notificación; el pago se ejecuta fuera de la plataforma | Recomendable | Sí, con autorizador distinto del responsable |
| **F3-4** [E] | La documentación llega después del pago y la Empresa debe obtenerla | Complementaria del IVA; pago no deducible | **Por Proveedor y mes de pago:** la plataforma prepara la solicitud al Proveedor con lo que falta y el responsable la confirma en lote (criterio de F4-5; nunca envío automático). La Empresa carga lo que recibe (D3); la plataforma lee los XML de nómina y cruza personas y periodo. Vencimiento: último día del mes siguiente al pago (IVA, legal; ISR, plazo interno igual). Al vencer sin el IVA: tarea al área fiscal «Presenta complementaria disminuyendo el acreditamiento de [mes]». Sin el ISR: marca «Deducción en riesgo» por pago, visible al área fiscal, hasta completarlo | Obligatorio | Sí |
| **F3-5** [E] | El mismo seguimiento para todos los proveedores es excesivo para unos e insuficiente para otros | Carga sin función o riesgo sin control | **Dos niveles**, sobre el mecanismo de F5-2. **Base** (todos): revisión mensual del padrón, documentación de cada pago, recepción mensual del servicio por el área usuaria (tácita a los diez días hábiles). **Reforzado** si: personal del Proveedor en un centro de la Empresa de forma continua; Proveedor del mismo grupo empresarial; análisis de F3-2 con coincidencia; documentación vencida o visto bueno por excepción en los últimos seis meses; requerimiento, visita o reclamación relacionada; o el Proveedor también es cliente de la Empresa. Reforzado agrega: opiniones de cumplimiento del Proveedor (SAT, IMSS, INFONAVIT) cada mes, lista mensual del personal en los centros de la Empresa, recepción expresa con un entregable y revisión trimestral de que el personal recibe instrucciones solo del Proveedor. La Empresa puede subir un contrato a Reforzado, no bajarlo | Recomendable | Sí |
| **F3-6** [E] | Sin pacto, la Empresa no puede retener pagos, exigir plazos ni pedir lo que necesita en una inspección | Responsabilidad solidaria sin recurso contractual; documentación tardía sin consecuencia | **Anexo REPSE del contratante**, generado por la plataforma, sin marca AEXIS ni AXIA, que se agrega al contrato del Proveedor o al de la Empresa (mismas dos vías de F2-1 y misma lista de revisión del contenido mínimo). Cláusulas: declaraciones del Proveedor (registro, actividades, objeto); objeto, lugares y número aproximado; entrega de la documentación de LISR y LIVA con sus plazos y el correo como medio; **retención de pagos** mientras haya documentación vencida; aviso de cancelación, negativa o baja de actividad en cinco días hábiles, con suspensión y terminación sin pena (espejo de F2-5); dirección exclusiva del Proveedor sobre su personal e identificación (Décimo Séptimo); información para una inspección de la Empresa (anexo 3); indemnidad laboral, de seguridad social, de vivienda y fiscal; datos personales; recepción del servicio; reglas de seguridad para contratistas (cláusula de Axia Compliance, NOM-017) | Obligatorio | Sí |
| **F3-7** [E] | La responsabilidad solidaria se descubre cuando llega el requerimiento | Pagar dos veces lo que el Proveedor no pagó | **Estado del riesgo por Proveedor** (verde · amarillo · rojo) con causas: documentación de cuotas o aportaciones faltante o vencida, opinión negativa (Reforzado), requerimiento a la Empresa como solidaria, reclamación de una persona del Proveedor, registro cancelado. Al entrar en rojo: tarea de requerir al Proveedor, retener conforme al Anexo (F3-6) y subir a Reforzado. **Carpeta del beneficiario** por centro para una inspección (anexo 3), generada de lo que existe, con NSS solo si se registra una inspección o requerimiento (criterio de F6-4) | Obligatorio | Sí |

### IV.2 Recomendaciones que no requieren decisión

| # | Recomendación | Por qué |
|---|---|---|
| R1 | **Una sola entidad de contratos con posición.** REPSE_CONTRATOS suma REPSE_CONTRATO_POSICION (Prestadora · Contratante) y REPSE_CONTRATO_PROVEEDOR (contraparte del catálogo de proveedores cuando la posición es Contratante). Comparten número, fechas, actividades (del aviso de la parte prestadora), lugares, personas, monto, documentos, estados, verificación y conservación; los datos propios de la prestadora (entregas, coordinador, no contratación, tercero) no aplican en posición Contratante | Una Empresa en las dos posiciones no duplica contratos, estados ni expedientes (instrucciones, sección 5). Cambia la entidad de F2: la aplica el Cerebro con nota |
| R2 | **Una sola revisión mensual** (F1-4, REPSE_REVISIONES) con un renglón por Proveedor con contrato Vigente: padrón, actividad y, en Reforzado, opiniones; también lista 69-B (manual, si se confirma VII.4) | Una tarea al mes, no dos; la ley no fija frecuencia y la mensual coincide con el ciclo de pagos |
| R3 | **El expediente de F5 sirve para la posición contratante.** Por contrato y mes: CFDI recibido, pago, documentación de F3-4, recepción del área usuaria (REPSE_CONFIRMACIONES con origen interno), evidencia del servicio (entregables, órdenes, actas) y personas del Proveedor | La materialidad de la deducción es de la Empresa (nivel c); el mecanismo ya existe |
| R4 | **Cruce automático con las actividades propias:** si la actividad contratada coincide con REPSE_ACTIVIDADES de la Empresa, el análisis de F3-2 es obligatorio y, si el contrato con el Proveedor está ligado a un contrato con un cliente, aplica la alerta de F2-4 | Detecta la subcontratación en cadena desde el lado contratante sin captura |
| R5 | **Proveedor que también es cliente** (mismo RFC en el catálogo de proveedores y en el de clientes REPSE): alerta amarilla y factor de Reforzado | Las operaciones cruzadas son patrón de simulación que revisa el SAT |
| R6 | **Área usuaria por contrato** (persona de la Empresa que recibe el servicio) confirma cada mes la recepción; tácita a los diez días hábiles en Base, expresa en Reforzado | Evidencia interna (nivel c) de quien recibió el servicio; control con responsable identificable |
| R7 | **Guía al área usuaria:** el personal del Proveedor recibe instrucciones solo de su coordinador; la Empresa comunica sus necesidades por escrito al coordinador | El Protocolo pregunta de quién recibe instrucciones el personal; es la diferencia con la subcontratación de personal |
| R8 | **Nombres canónicos del catálogo** (VI.9) avisados a Axia NOMs: CT_CONTRATISTA_RAZON_SOCIAL → REPSE_PROVEEDOR_RAZON_SOCIAL; CT_REPSE_FOLIO → REPSE_PROVEEDOR_FOLIO | Atiende el encargo de Axia NOMs del 19/12/2026 |
| R9 | **Plan de arranque del autodiagnóstico** (AD-4): K1 y K2 → verificación y revisión mensual; K3 → F3-2; K4 y K5 → F3-4; K6 → Anexo (F3-6); K7 → recepción y expediente (R3); K8 → R7 y Reforzado | Las respuestas pasan sin recaptura y nada entra como «Cuenta» |
| R10 | **Tablero de F6, indicador 19:** pasa de «Fuera de Axia REPSE» a calculado: «Cuenta» si todo contrato en posición Contratante está Vigente, con verificación del mes y sin documentación vencida | Cierra el hueco que F6 dejó a F3 |
| R11 | **Responsables:** REPSE_RESPONSABLE_PROVEEDORES opcional (por omisión REPSE_RESPONSABLE); destinatarios del área fiscal y del área de pagos configurables | Criterio de F4 (R3) |

### IV.3 Escenarios

| # | Escenario | Qué pasa jurídicamente | Qué hace el sistema |
|---|---|---|---|
| E1 | El Proveedor no está en el padrón o no ampara la actividad | Pago no deducible ni acreditable; multa del 1004-C a la Empresa si se presta | Bloqueo de F3-2: el contrato no pasa a Vigente; sin visto bueno de pago |
| E2 | Al Proveedor le cancelan el registro a media vigencia | Desde la cancelación, servicio sin registro | La revisión mensual lo detecta (o el aviso pactado); contrato «Suspendido por registro»; visto bueno Retenido; tarea de terminación; aviso al área usuaria y a la NOM-017 |
| E3 | Registro del Proveedor vencido con renovación presentada | Sin norma expresa sobre la vigencia mientras se resuelve (hilo 1, E2) | Con folio de ingreso del Proveedor: alerta roja sin bloqueo (D8); sin él, bloqueo |
| E4 | El Proveedor no entrega el IVA a tiempo | Complementaria que disminuye el acreditamiento | Al vencer, tarea al área fiscal; visto bueno de los pagos siguientes Retenido; nivel Reforzado |
| E5 | El Proveedor entrega CFDI de nómina de personas que no corresponden al contrato o de otro periodo | Documentación que no acredita el requisito | Cruce de los XML (personas y periodo) frente a la lista del Proveedor; amarillo por renglón y solicitud de corrección |
| E6 | Cuotas al IMSS impagas del personal del Proveedor | Responsabilidad solidaria previo requerimiento | Falta en la documentación; estado del riesgo en rojo; tarea de requerir al Proveedor y retener |
| E7 | Persona trabajadora del Proveedor demanda a la Empresa | LFT 14 | Registro del hecho (VI.7); estado en rojo; carpeta del contrato y de la persona (CFDI recibidos, comprobantes) exportable |
| E8 | Inspección de subcontratación en un centro de la Empresa | Anexo 3 | Carpeta del beneficiario de ese centro, con NSS al registrar la diligencia (F3-7) |
| E9 | El área usuaria da instrucciones directas al personal del Proveedor | Indicio de subcontratación de personal (LFT 12) | Pregunta trimestral en Reforzado; respuesta «A veces» o «Sí» → alerta roja al tablero general de compliance y tarea de corregir la práctica |
| E10 | Servicio contratado que coincide con una actividad que la Empresa tiene registrada | Posible servicio que forma parte de su objeto (LFT 13) | R4: análisis obligatorio; si se liga a un contrato con cliente, alerta de F2-4 |
| E11 | Contrato con «No» en F3-1 que después incorpora personal del Proveedor | Cambia a servicio especializado | La NOM-017 (contratista con personal en el centro) o el área usuaria lo hace visible; el responsable cambia la respuesta y empieza F3-2 |
| E12 | Revisión del SAT a la Empresa por pagos a un Proveedor | Materialidad y requisitos de deducción | Variante de F6 «revisión fiscal» por contratos y periodos en posición Contratante (R3) |
| E13 | El Proveedor aparece en la lista del 69-B | Riesgo de desconocimiento de efectos de los CFDI | Si se confirma VII.4: alerta roja, Reforzado y tarea al área fiscal |
| E14 | La Empresa paga por anticipado | El IVA se declara en el periodo del pago; el servicio aún no existe | Visto bueno con requisito de recepción del servicio no aplicable al anticipo; el pago siguiente exige la recepción |

---

## V. Integración con las líneas

| Línea o función | Qué decide F3 | Qué toma o pide | Ajuste propuesto |
|---|---|---|---|
| **Axia RH** | Nada de lo laboral individual | PATRON_ACTIVIDAD (constancia de situación fiscal); acta de la entrevista inicial | **Encargo propuesto al Cerebro:** PATRON_OBJETO_SOCIAL (nivel empresa, texto con fecha y archivo del acta) para F3-2 y para F1; hoy el objeto social de la Empresa solo existe como documento |
| **Axia NOMs** | Los nombres del catálogo único (VI.9) | NOM017_CONTRATISTA_PERSONAL (lista del personal del contratista por centro), como fuente de la lista de personas de la carpeta del beneficiario y de Reforzado | **Atiende su encargo del 19/12/2026** (lo marca el Cerebro): sustituir CT_CONTRATISTA_RAZON_SOCIAL y CT_REPSE_FOLIO por REPSE_PROVEEDOR_RAZON_SOCIAL y REPSE_PROVEEDOR_FOLIO. **Propuesta adicional:** que la NOM-017 muestre REPSE_PROVEEDOR_ESTADO junto al contratista de tipo «Servicios u obras especializadas» y que, sin Axia REPSE, capture también REPSE_PROVEEDOR_RFC. **Observación, no contradicción:** el enlace de un solo uso de la NOM-017 (NOM017_CT_ENLACE) recibe la lista del personal y sus constancias de seguridad; D3 rige solo la documentación REPSE, que en F3 no se recibe por ese enlace |
| **Axia Compliance** | Nada | Cláusula de seguridad para contratistas (NOM-017), que su mapa marca «por diseñar» | **Dependencia:** el Anexo REPSE del contratante (F3-6) la incorpora por remisión; mientras no exista, el Anexo remite a las reglas de seguridad que la Empresa entregue por escrito. El Cerebro decide si lo encarga |
| **Axia CYA** | Nada | — | Sin ajuste |
| **Axia Plataforma** | Nada | Usuarios (área usuaria, autorizador de excepciones), notificaciones (solicitud al Proveedor con NOTIF_ENVIO_EXTERNO y enlace de descarga; aviso al área de pagos y al área fiscal), plan anual, calendario, bitácora, conservación, generación de documentos sin marca, entrevista inicial (PATRON_OBJETO_SOCIAL) | Nombres para el diccionario (VI.9); filas C9 a C11 de conservación (VI.8) con la especificación; **factibilidad:** lectura de XML recibidos (la de F4-1), padrón (F-2) y, si se confirma VII.4, consulta de la lista del 69-B (pregunta nueva) |
| **F1** | — | REPSE_REVISIONES, REPSE_NOTIFICACIONES | **Cambios propuestos (decide el Cerebro):** REPSE_REVISIONES suma un renglón por Proveedor (R2); REPSE_NOTIFICACIONES suma el tipo «Requerimiento a la Empresa como responsable solidaria» y la liga al Proveedor |
| **F2** | — | REPSE_CONTRATOS, estados, REPSE_CONTRATO_VERIFICACION, REPSE_CONTRATO_REVISION, vías y Anexo REPSE | **Cambio propuesto (R1):** REPSE_CONTRATO_POSICION y REPSE_CONTRATO_PROVEEDOR en la entidad; en posición Contratante la verificación F2-3 es de la propia Empresa y las actividades salen del aviso del Proveedor. F2-4 «servicio distinto» da de alta al tercero aquí y crea su contrato en posición Contratante |
| **F4** | — | Lectura de XML y confirmación en lote | Sin cambio a F4: los CFDI recibidos y la documentación de proveedores son entidades de F3 (VI.9), con el mismo lector de XML |
| **F5** | — | REPSE_EXPEDIENTES, REPSE_EVIDENCIAS, REPSE_CONFIRMACIONES, REPSE_CONTRATO_FACTORES, REPSE_CONTRATO_NIVEL | **Cambio propuesto:** los factores de Reforzado de F3-5 se suman a REPSE_CONTRATO_FACTORES para la posición Contratante; REPSE_CONFIRMACIONES admite origen «Área usuaria» |
| **F6** | — | Variantes, tablero y conservación | **Cambio propuesto:** variante «Inspección a la Empresa como beneficiaria (anexo 3)» por centro; indicador 19 calculado (R10); filas C9 a C11 |
| **Autodiagnóstico** | — | Ruta de contratante K1 a K8 | Plan de arranque (R9) |

---

## VI. Reglas decididas (base de la especificación)

### VI.1 Pantalla «Proveedores»

Un tablero con una fila por Proveedor con contrato en posición Contratante: estado del registro verificado, nivel, documentación del último mes de pago, visto bueno de los CFDI pendientes y estado del riesgo. Arriba, lo que hay que hacer: «Verifica el registro de 3 proveedores este mes», «Confirma el envío de 5 solicitudes de documentación», «Retenido: [Proveedor] no ha entregado el IVA de octubre», «Presenta la complementaria del IVA de septiembre». Al abrir un Proveedor: lo que el sistema ya tiene (en gris) y lo que falta. Si la Empresa no tiene contratos en posición Contratante, la pantalla no se muestra.

### VI.2 Catálogo único de proveedores (D7)

- **Datos:** razón social, RFC, tipo de persona, correo para solicitudes, y de su registro: Folio REPSE, número y fecha del aviso, vigencia y actividades tal como aparecen en el padrón (criterio del corte F1, II.8); historial de verificaciones.
- **Puertas de entrada:** alta en F3; tercero de «servicio distinto» en F2-4; contratista «Servicios u obras especializadas» de la NOM-017. Siempre la misma tabla; el RFC es único.
- **Sin Axia REPSE:** la NOM-017 captura razón social, RFC y Folio REPSE en la misma tabla, sin verificación; al contratar la línea, se completan sin recaptura.
- **Clasificación (F3-1):** se responde por contrato; el Proveedor puede tener contratos de los dos tipos.

### VI.3 Verificación y estado del Proveedor (F3-2)

| Estado del Proveedor (calculado) | Cuándo | Efecto en sus contratos |
|---|---|---|
| Verificado | Consulta del mes con registro vigente | Se permiten Vigente y visto bueno, si cada actividad del contrato está amparada |
| Verificación pendiente | Sin consulta en el mes en curso | Amarillo; visto bueno Retenido hasta verificar |
| Vencido con renovación en trámite | Vencido y la Empresa tiene el folio de ingreso de la renovación | Rojo sin bloqueo (criterio de D8) |
| Sin registro vigente | Vencido sin renovación, cancelado o no localizado | Bloqueo: contrato «Suspendido por registro» o no pasa a Vigente; visto bueno Retenido |

- **Consulta:** fecha, actividades que muestra el padrón, archivo de la consulta (captura o PDF), quién; automática solo si se confirma F-2.
- **Actividad amparada:** cada actividad del contrato se liga a una actividad del aviso del Proveedor; el responsable hace la liga y queda en bitácora.
- **Verificación de la Empresa:** REPSE_CONTRATO_VERIFICACION en posición Contratante: fuente (PATRON_ACTIVIDAD, PATRON_OBJETO_SOCIAL), resultado del cruce de R4, conclusión (No forma parte · Forma parte), análisis si hay coincidencia, quién y cuándo. Se repite en cada prórroga y cuando cambien el objeto social o las actividades de la Empresa.

### VI.4 Contrato en posición Contratante (F3-6, R1)

- **Estados:** los de F2 (VI.2 del corte F2). **Vigente** = ejemplar firmado por ambas partes, Proveedor Verificado con las actividades amparadas, verificación de la Empresa «No forma parte», inicio llegado y término no vencido.
- *Nota de Cerebro (21/12/2026, C-4): el modelo de la Empresa toma la estructura del contrato base del usuario, con el contenido del Anexo acomodado en sus cláusulas (`axia-repse/especificaciones/F3-contratante.md`, 10.1).* *(C-9) La cláusula de seguridad para contratistas de Axia Compliance (COMP-CN v1.0) entra en 11.1.10 de CC-1 y en A12 de CC-2; cierra VII.8.*
- **Vías:** (a) modelo de la Empresa con el Anexo REPSE del contratante integrado; (b) contrato del Proveedor cargado, con la lista de revisión del contenido mínimo y el Anexo REPSE del contratante para cubrir lo que falte. Con «Con faltante de contenido mínimo», visto bueno solo por excepción.
- **Bloqueo de generación** del modelo o del Anexo: Proveedor «Sin registro vigente», actividad no amparada o conclusión «Forma parte».
- **Anexo REPSE del contratante: estructura** (la redacción se hace con la especificación, cuando la función esté decidida): 1 Declaraciones del Proveedor (Folio REPSE, número y fecha del aviso, actividades; objeto; registro patronal) · 2 Declaración de la Empresa (objeto y actividad preponderante) · 3 Objeto, actividades, lugares y número aproximado de personas · 4 Personal del Proveedor: dirección exclusiva, coordinador, identificación · 5 Documentación de LISR y LIVA: contenido, plazos, correo como medio · 6 Retención de pagos con documentación vencida · 7 Aviso de cancelación, negativa o baja de actividad en cinco días hábiles; suspensión y terminación sin pena · 8 Información para una inspección de la Empresa (lista con NSS, contrato, inscripción al IMSS) en dos días hábiles · 9 Recepción del servicio · 10 Indemnidad laboral, de seguridad social, de vivienda y fiscal · 11 Datos personales · 12 Seguridad para contratistas (remisión a la cláusula de Axia Compliance) · 13 Término y prórroga por convenio. Los plazos contractuales quedan fijos en el texto (criterio del corte F2, VI.5).

### VI.5 CFDI recibidos, pagos y visto bueno (F3-3)

- **Carga:** XML del CFDI del Proveedor (lote o uno por uno), con su contrato (si hay varios del Proveedor, el responsable elige) y el periodo de servicio que ampara.
- **Visto bueno, por CFDI:** se calcula al pedirlo y el día de pago programado, si se captura.

| Requisito | Fuente | Si falta |
|---|---|---|
| Contrato Vigente | VI.4 | Retenido |
| Proveedor Verificado en el mes y actividad amparada | VI.3 | Retenido |
| Documentación de pagos anteriores sin vencidos | VI.6 | Retenido |
| Recepción del servicio del periodo (tácita o expresa según el nivel) | VI.7 y R6 | Retenido (no aplica a anticipos, E14) |

- **Liberado por excepción:** solo el autorizador (REPSE_AUTORIZADOR_EXCEPCIONES; por omisión, el Administrador), que no puede ser el responsable que lo pidió; motivo obligatorio; bitácora; factor de Reforzado durante seis meses.
- **Pago:** fecha y monto del pago (captura del área de pagos o lectura del complemento que emita el Proveedor); abre el plazo de VI.6.
- **Aviso al área de pagos:** lista de CFDI con su estado, por notificación de la plataforma.

### VI.6 Documentación de cada pago (F3-4)

- **Nace** con el primer pago al Proveedor en el mes.
- **Contenido:** el de II.4, del periodo de servicio que ampara cada CFDI pagado, y la declaración del IVA del mes del pago con su acuse.
- **Solicitud:** del día 1 al 5 del mes siguiente al pago, la plataforma prepara una solicitud por Proveedor (al correo del catálogo, con la lista de lo que falta y el plazo) y el responsable las confirma en lote; recordatorio preparado diez días naturales antes del vencimiento.
- **Lectura y cruce:** de los XML de nómina, personas (CURP, NSS), periodo y patrón emisor; frente a la lista del Proveedor (NOM-017 o Reforzado) y al número aproximado del contrato. Amarillo por renglón si no coinciden.
- **Estados:** En espera → Completa · Incompleta (con faltantes) → Vencida (IVA) · Deducción en riesgo (ISR).
- **Vencimiento:** último día del mes siguiente al pago (REPSE_TABLA_PLAZOS, renglón nuevo). Al vencer: tarea al área fiscal (complementaria del IVA) y marca de deducción en riesgo.
- **Semáforo:** gris hasta el día 1 del mes siguiente al pago; amarillo mientras falte algo; rojo desde cinco días hábiles antes del vencimiento; «Vencida» después.

### VI.7 Estado del riesgo y carpeta del beneficiario (F3-7)

- **Causas de amarillo:** documentación incompleta no vencida; verificación pendiente; recepción con observaciones.
- **Causas de rojo:** documentación vencida de cuotas o aportaciones; opinión negativa (Reforzado); requerimiento a la Empresa como solidaria (REPSE_NOTIFICACIONES); reclamación de una persona del Proveedor (registro con fecha, persona, materia y archivo; sin más datos sensibles); registro sin vigencia; respuesta de E9.
- **Al entrar en rojo:** tarea de requerir al Proveedor (correo preparado, confirmación del responsable), retención conforme al Anexo y nivel Reforzado; el rojo va al tablero general de compliance.
- **Carpeta del beneficiario, por centro de la Empresa:** proveedores con personal en el centro, contrato Vigente con su contenido, verificación del registro del mes, lista de personas (nombre, puesto, actividad, Proveedor) y comprobante de cuotas del último periodo. **NSS solo si se registra una inspección o requerimiento** (criterio de F6-4). Es una variante de F6-1, con su folio y huella.

### VI.8 Plan anual, calendario y conservación

| Obligación (PAC_ID propuesto) | Calendario | Plan anual (si queda en ámbar o rojo) | Referencia |
|---|---|---|---|
| Documentación del Proveedor por mes de pago (REPSE-DOCPROV-proveedor-aaaa-mm) | Último día del mes siguiente al pago | Sí | Plazo normativo (IVA); plazo interno (ISR) |
| Complementaria del IVA (REPSE-COMPIVA-aaaa-mm) | Al vencer la documentación | Sí | Plazo normativo ◐ (VII.3) |
| Revisión mensual (la de F1-4, con renglones de proveedores) | La de F1 | La de F1 | Plazo interno |
| Recepción del servicio | Fecha de la aceptación tácita | No | Plazo interno |

Tipos de evento nuevos del calendario: «Documentación de proveedor» y «Complementaria del IVA», de fecha límite.

| # | Axia REPSE · documento o dato | Plazo | Evento de inicio | Fuente | Acción al cumplirse |
|---|---|---|---|---|---|
| C9 | Verificaciones del registro de proveedores y verificación de la Empresa en posición Contratante | RF (Axia RH) | Cierre fiscal del ejercicio del último pago al Proveedor | CFF 30 ◐; soporte de la deducción | Revisar y eliminar |
| C10 | CFDI recibidos, pagos, visto bueno, documentación de cada pago y solicitudes | RF | Cierre fiscal del ejercicio del pago | CFF 30 ◐; LISR 27 fr. V | Revisar y eliminar |
| C11 | Carpetas del beneficiario emitidas | Las de C7 y C8 de F6 | — | Minimización | Las de F6 |

Los contratos en posición Contratante siguen la fila C2 y el expediente de F5 la C5.

### VI.9 Impacto en el sistema (nombres propuestos al Cerebro; verificados contra el diccionario v1.27 y los cortes F1 a F6 y del autodiagnóstico: ninguno existe)

**Catálogo único de proveedores (D7; nombres canónicos que lee la NOM-017)**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_PROVEEDORES | Configuración propia de Axia REPSE (entidad; con o sin la línea contratada, criterio de D7) | Lista de proveedores | RFC único | Todo F3; NOM-017 (contratistas de tipo «Servicios u obras especializadas») |
| REPSE_PROVEEDOR_RAZON_SOCIAL | Del proveedor | Texto | Obligatoria | Anexo REPSE; NOM-017 (sustituye CT_CONTRATISTA_RAZON_SOCIAL) |
| REPSE_PROVEEDOR_RFC | Del proveedor | Texto | Obligatoria; formato de RFC | Asociación de CFDI recibidos; R5 |
| REPSE_PROVEEDOR_TIPO_PERSONA | Del proveedor | Moral · Física | Obligatoria | Texto condicional del Anexo |
| REPSE_PROVEEDOR_CORREO | Del proveedor | Correo | Obligatoria con contrato en posición Contratante | Solicitudes de F3-4; avisos de F3-7 |
| REPSE_PROVEEDOR_FOLIO | Del proveedor | Texto (Folio REPSE, como en el padrón) | Obligatoria si algún contrato es especializado (F3-1) | Anexo; NOM-017 (sustituye CT_REPSE_FOLIO) |
| REPSE_PROVEEDOR_AVISO_NUMERO, REPSE_PROVEEDOR_AVISO_FECHA, REPSE_PROVEEDOR_VIGENCIA | Calculadas (de la última verificación) | Texto y fechas | — | Anexo; estado |
| REPSE_PROVEEDOR_ACTIVIDADES | Calculada (de la última verificación) | Lista: descripción y folio si existe | — | Actividad amparada (VI.3) |
| REPSE_PROVEEDOR_VERIFICACIONES | Evento | Registro: fecha, resultado (Vigente · Vencido con renovación en trámite · Vencido · Cancelado · No localizado), actividades, folio de ingreso de la renovación si lo hay, archivo, quién, origen (manual · automática) | Archivo y resultado obligatorios | Estado; renglón de REPSE_REVISIONES (R2) |
| REPSE_PROVEEDOR_ESTADO | Calculada | Verificado · Verificación pendiente · Vencido con renovación en trámite · Sin registro vigente | — | Contrato, visto bueno, NOM-017 (propuesta) |
| REPSE_PROVEEDOR_RIESGO | Calculada | Verde · Amarillo · Rojo, con causas (VI.7) | — | Tareas; tablero general de compliance |
| REPSE_PROVEEDOR_RECLAMACIONES | Evento | Fecha, persona (nombre), materia, autoridad o tribunal, archivo, estado | Fecha y materia obligatorias | Estado del riesgo; Reforzado |

**Contrato (cambios a la entidad de F2; R1)**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_CONTRATO_POSICION | Del contrato | Prestadora · Contratante | Obligatoria; Prestadora por omisión | Campos y reglas que aplican |
| REPSE_CONTRATO_PROVEEDOR | Del contrato | Proveedor del catálogo | Obligatoria con Contratante | Verificación, visto bueno, documentación |
| REPSE_CONTRATO_PERSONAL_PROVEEDOR | Del contrato | Sí · No · No sé (F3-1) | Obligatoria con Contratante, sin valor por omisión; cambio de «No sé» a «No» con análisis en bitácora | Alcance de F3 |
| REPSE_CONTRATO_AREA_USUARIA | Del contrato | Usuario de la plataforma | Obligatoria con Contratante | Recepción del servicio (R6); guía (R7) |
| REPSE_CONTRATO_ACTIVIDADES (existente) | Del contrato | Con Contratante, cada actividad se liga a REPSE_PROVEEDOR_ACTIVIDADES | Al menos una amparada | Bloqueo de F3-2 |
| REPSE_CONTRATO_VERIFICACION (existente) | Evento del contrato | Con Contratante, verifica a la Empresa (VI.3) | Igual que F2 | Estado |
| REPSE_CONTRATO_FACTORES (existente, F5) | Del contrato | Suma los factores de F3-5 con Contratante | — | REPSE_CONTRATO_NIVEL |

**Pagos y documentación**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_CFDI_RECIBIDOS | Configuración propia de Axia REPSE (entidad) | Lista: UUID, proveedor, contrato, periodo de servicio, fecha, total, pagos (fecha, monto, fuente), visto bueno | UUID único; RFC emisor en el catálogo | VI.5, VI.6; expediente F5 |
| REPSE_PAGO_VISTO_BUENO | Evento (por CFDI) | Liberado · Retenido (causas) · Liberado por excepción (autorizador y motivo) | Autorizador distinto del solicitante | Aviso al área de pagos; Reforzado |
| REPSE_DOC_PROVEEDOR | Evento (por proveedor y mes de pago) | Contenido por renglón, archivos, XML leídos, cruces, solicitudes enviadas con acuse, estado (VI.6) | Vencimiento de REPSE_TABLA_PLAZOS | Visto bueno, estado del riesgo, tareas al área fiscal, plan anual |

**Configuración**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_RESPONSABLE_PROVEEDORES | Configuración propia (por Empresa) | Usuario | Opcional; por omisión REPSE_RESPONSABLE | Tareas de F3 (R11) |
| REPSE_AUTORIZADOR_EXCEPCIONES | Configuración propia (por Empresa) | Usuario | Por omisión el Administrador; distinto de REPSE_RESPONSABLE_PROVEEDORES | Visto bueno por excepción (F3-3) |
| REPSE_DESTINO_PAGOS, REPSE_DESTINO_FISCAL | Configuración propia (por Empresa) | Usuarios o correos internos | Al menos uno cada uno con contratos en posición Contratante | Avisos de VI.5 y VI.6 |
| REPSE_TABLA_PLAZOS (de F1; renglones nuevos) | Configuración propia (AEXIS) | Tabla con vigencia | — | Último día del mes siguiente al pago (IVA, legal; ISR, interno); recordatorio de diez días naturales; cinco días hábiles para el rojo; diez días hábiles de la recepción tácita; seis meses de la excepción como factor |

**Cambios a datos de otras funciones (decide el Cerebro):** REPSE_REVISIONES (renglón por Proveedor, R2); REPSE_NOTIFICACIONES (tipo «Requerimiento a la Empresa como responsable solidaria», liga al Proveedor); REPSE_CONFIRMACIONES (origen «Área usuaria»); variante de F6 y filas C9 a C11.

**Encargo propuesto a Axia RH:** PATRON_OBJETO_SOCIAL (nivel empresa; texto con fecha y archivo del acta; pregunta de la entrevista inicial con Axia Plataforma).

**Aviso a Axia NOMs (R8):** CT_CONTRATISTA_RAZON_SOCIAL → REPSE_PROVEEDOR_RAZON_SOCIAL; CT_REPSE_FOLIO → REPSE_PROVEEDOR_FOLIO; propuesta de leer REPSE_PROVEEDOR_ESTADO y capturar REPSE_PROVEEDOR_RFC sin Axia REPSE.

---

## VII. Pendientes de validación

1. **Reforma a la LISR, DOF 13/11/2026:** leer los últimos 20,000 caracteres del decreto (transitorios) y confirmar que el tercer párrafo del art. 27 fr. V y el 28 fr. XXXIII siguen sin cambio desde el 01/01/2027.
2. **RMF 2027:** cuando se publique, buscar facilidades para la contratante (sustitución de documentos, plazos). Si aparece una, se agrega como opción, sin quitar lo legal.
3. **Complementaria del IVA:** plazo para presentarla (LIVA 5o. fr. II no lo fija en lo leído) y si basta con la del mes en que se acreditó ◐. Mientras tanto, la tarea tiene plazo interno.
4. **CFF 69-B tras la reforma de 07/11/2025:** texto vigente, plazos del receptor y factibilidad de consultar la lista (pregunta nueva para Axia Plataforma). Hasta cerrarlo, E13 no entra a las reglas.
5. **Servicio que requiere registro (F3-1):** criterio oficial de la STPS sobre servicios profesionales ocasionales, por evento o prestados desde las instalaciones del Proveedor ✘.
6. **Momento de la documentación para deducir:** si basta reunirla al cierre del ejercicio (LISR 27 fr. XVIII) o debe tenerse para los pagos provisionales ✘; decide el texto de la marca «Deducción en riesgo».
7. **LSS 15-A y Ley del INFONAVIT 29 Bis literales:** el requerimiento previo al Proveedor (hilo 1, VII.7).
8. **Cláusula de seguridad para contratistas de Axia Compliance:** fecha en que estará diseñada (dependencia del Anexo, V).

---

## Impacto en el sistema (resumen)

- **Variables nuevas de Axia REPSE (propuestas):** REPSE_PROVEEDORES y las REPSE_PROVEEDOR_* de VI.9 (catálogo único, D7); REPSE_CONTRATO_POSICION, REPSE_CONTRATO_PROVEEDOR, REPSE_CONTRATO_PERSONAL_PROVEEDOR y REPSE_CONTRATO_AREA_USUARIA (entidad de F2); REPSE_CFDI_RECIBIDOS, REPSE_PAGO_VISTO_BUENO y REPSE_DOC_PROVEEDOR; REPSE_RESPONSABLE_PROVEEDORES, REPSE_AUTORIZADOR_EXCEPCIONES, REPSE_DESTINO_PAGOS y REPSE_DESTINO_FISCAL; renglones de REPSE_TABLA_PLAZOS.
- **Cambios a datos de F1, F2, F5 y F6:** los de V y VI.9; los aplica el Cerebro con nota si aprueba.
- **Otras líneas:** Axia NOMs (nombres canónicos; atiende su encargo del 19/12/2026); Axia RH (PATRON_OBJETO_SOCIAL); Axia Compliance (dependencia de la cláusula de contratistas); Axia Plataforma (diccionario, conservación C9 a C11, factibilidad del 69-B).
- **Sin cambios** a las variables REPSE_ de Axia RH ni a la frontera del módulo R (D2).
