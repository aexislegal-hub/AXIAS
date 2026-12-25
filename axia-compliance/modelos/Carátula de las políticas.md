# Carátula de las políticas

Hilo «Diseñar carátula de las políticas» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.4 (23/12/2026) · Estado: **diseño aprobado por el usuario el 22/12/2026**; la sección 4, según su decisión DR-1 del 23/12/2026, y el texto justificado (3.20), según su decisión TJ-1 del mismo día.

**Cambios de la v1.4 (23/12/2026, Nota de Cerebro; TJ-1):** nueva regla 3.20, texto justificado, para todos los documentos de la línea. La carátula no cambia.

**Cambios de la v1.3 (23/12/2026, Nota de Cerebro; encargo de Axia NOMs del mismo día):** la llevan también NOM035-PO y NOM037-PT, cuyo texto es de Axia NOMs (Dónde va, 3.2, 3.3 y 4.2). El diseño no cambia.

**Cambios de la v1.2 (23/12/2026, Nota de Cerebro; aprobada por el usuario el 23/12/2026 («Aprobados»; PR 167)):** 4.2, una tabla de la ruta puede hacer las veces de diagrama (COMP-IN, Anexo 1).

**Cambios de la v1.1 (23/12/2026, Nota de Cerebro; DR-1):** nueva sección 4, anexos comunes. La carátula no cambia.

**Origen:** corte 3 (`axia-compliance/cortes/Corte - Carátula de las políticas.md`, PR 130). Muestra visual en Word sobre COMP-PF: carpeta del proyecto, `caratula/revision/`.

**Qué es:** la única definición de la carátula, el encabezado, el pie y el historial de cambios de las políticas de la línea. Cada modelo solo guarda sus datos (título, clave, versión, vigencia y a quién aplica) en la nota con que empieza su texto. No se copia en cada modelo.

**Dónde va:** COMP-CE, COMP-AN, COMP-TI, COMP-EM, COMP-RJ, COMP-HJ, COMP-VS, COMP-PF, COMP-VH, COMP-VT, COMP-PA, COMP-TF, COMP-PR, COMP-CD, COMP-IN, COMP-CI (sin su Anexo 1, que se emite y se firma aparte) y COMP-PO-035. (COMP-VH y COMP-VT se agregaron el 22/12/2026, al cerrar los hilos 11 y 12, COMP-PA, al cerrar el hilo 13, COMP-TF, el mismo día, al separarse de COMP-HJ, y COMP-IN, al aprobarse.) (v1.3) También NOM035-PO y NOM037-PT, de Axia NOMs, con esas claves: su vigencia es la fecha de firma y no llevan «Revisó». **No va** en formatos, constancias, avisos de privacidad, cuestionarios ni en COMP-CN.

**Convenciones:** Arial; sin marca AEXIS ni AXIA. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]`, las repeticiones `[POR CADA …]` y las notas entre corchetes no se imprimen. `COMPLIANCE_xx_…` es el prefijo de cada documento. Los nombres nuevos están pedidos a Axia RH (RH-21) y a Axia Plataforma (PL-19), y pueden cambiar al registrarse.

---

## 1. Carátula (página 1)

[SI EMPRESA_LOGO ≠ vacío]{{EMPRESA_LOGO}}[FIN SI]

{{PATRON_RAZON_SOCIAL}}

**[Título del documento]**

| Clave | Versión | Vigente desde | Páginas |
|---|---|---|---|
| [clave] | {{COMPLIANCE_xx_VERSION}} | {{COMPLIANCE_xx_FECHA}} | [total de páginas] |

| | |
|---|---|
| Aplica a | [texto de cada modelo] |
| [SI documento = COMP-PR] Acordado con las personas trabajadoras | {{COMPLIANCE_PROTOCOLO_ACUERDO_FECHA}} [FIN SI] |
| [SI se imprime «Revisó», regla 3.3] Revisó | {{COMPLIANCE_POL_REVISO_NOMBRE}}, {{COMPLIANCE_POL_REVISO_PUESTO}} · {{COMPLIANCE_POL_REVISO_FECHA}} [FIN SI] |
| [SI el documento lo firma el representante legal] Autoriza | {{REP_NOMBRE}}, {{REP_CARACTER}} (firma al final) [FIN SI] |

**Historial de cambios**

| Versión | Vigente desde | Qué cambió | Apartados | Autorizó |
|---|---|---|---|---|
| [POR CADA fila de COMPLIANCE_POL_HISTORIAL de este documento, de la más reciente a la más antigua, máximo 5] versión | fecha | resumen | apartados | quién autorizó [FIN POR CADA] |

[SI hay más de 5 versiones]Las versiones anteriores se consultan en la Plataforma.[FIN SI]

## 2. Encabezado, pie y cierre

- **Encabezado, desde la página 2:** logo a la izquierda; título al centro; a la derecha, «Versión {{COMPLIANCE_xx_VERSION}}» y «Vigente desde el {{COMPLIANCE_xx_FECHA}}», con la fecha en formato corto. Línea gris debajo.
- **Pie, en todas las páginas:** «{{PATRON_RAZON_SOCIAL}} · [clave]» a la izquierda y «Página X de Y» a la derecha. En COMP-CI se agrega su folio después de la clave.
- **El texto empieza en la página 2.**
- **Bloque de firma de la Empresa, al final del texto:** el de cada modelo. COMP-CE, COMP-AN y COMP-RJ no lo traen, aunque su especificación pide la firma del representante legal; en ellos se imprime este:

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}
{{REP_CARACTER}}
{{FIRMA_SELLO_EMPRESA}}

## 3. Reglas

3.1. **Un solo dato.** La versión y la fecha de la carátula, del encabezado, del historial y del acuse salen de las mismas variables. Nadie las escribe a mano.

3.2. **La fecha de vigencia se fija antes de firmar.** Se captura antes de «Listo para firma», porque ya se imprime en el documento que se firma. No puede ser anterior a la firma: si la firma llega después de esa fecha, el sistema pide otra y regenera el documento. La publicación no la escribe. En COMP-PO-035 y, desde la v1.3, en NOM035-PO y NOM037-PT, es la fecha de firma.

3.3. **«Revisó».** Es el usuario de la Empresa que marca «Revisada» antes de la firma; el sistema toma su nombre, su puesto y la fecha. Se omite si es el mismo representante legal que firma y, desde la v1.3, siempre en NOM035-PO y NOM037-PT.

3.4. **«Autoriza».** Solo en los documentos que firma el representante legal. No lleva fecha, porque la firma aún no existe al generarlos; la fecha queda en el sello del final. En COMP-PR se imprime el acuerdo con las personas trabajadoras. En COMP-CD, COMP-CI y COMP-IN, que nadie firma, se imprime siempre «Revisó».

3.5. **Columna «Autorizó» del historial:** quien firmó esa versión; en COMP-PR, «Acuerdo con las personas trabajadoras»; en COMP-CD, COMP-CI y COMP-IN, quien la revisó.

3.6. **«Elaboró» no existe.** No se agrega ni a petición de la Empresa con el nombre de quien no redactó el documento.

3.7. **Página pública del canal.** La copia pública de COMP-CD y COMP-PR se imprime sin «Revisó» y sin la columna «Autorizó», para no publicar nombres.

3.8. **Resumen del cambio.** Obligatorio desde la versión 2; hasta 160 caracteres. El sistema propone un texto con el valor anterior y el nuevo, y quien revisa lo confirma. Ayuda en pantalla: «Diga qué cambió, no por qué. Este texto lo leen las personas trabajadoras y puede exhibirse en un juicio o en una inspección.»

3.9. **Apartados.** Los de COMPLIANCE_xx_APARTADOS_CAMBIADOS. La versión 1 imprime «Emisión inicial.» y «Todos».

3.10. **La versión es la de la Empresa**, no la del modelo. La clave y el número de versión nunca muestran la versión de plantilla.

3.11. **La carátula es parte del documento firmado** y entra en su huella. No es un apartado: por sí sola nunca exige acuse nuevo.

3.12. **No generan versión nueva** los cambios de logo, de quien revisa o de representante legal; se reflejan en la versión siguiente. Un documento firmado conserva el logo con que se emitió.

3.13. **Cambio de razón social.** Genera versión nueva con el resumen «Cambio de denominación de la Empresa.» y apartados «Ninguno»; no exige acuse nuevo.

3.14. **La fecha de vigencia no es la fecha en que obliga a cada persona.** Para la conducta 21 del RIT cuenta el acuse. El expediente disciplinario toma la fecha del acuse, nunca la de la carátula.

3.15. **Revisión sin cambios.** Queda en la Plataforma y no se imprime. La carátula tampoco anuncia la próxima revisión.

3.16. **Logo.** Para todos los clientes de Axia Compliance que lo carguen (decisión del usuario, 22/12/2026). Sin logo, la carátula empieza con la razón social y el encabezado deja ese espacio vacío. Se ajusta sin deformarse: hasta 2.4 × 8 cm en la carátula y 0.95 × 3.6 cm en el encabezado.

3.17. **Sin hoja membretada.** En estos documentos DOC_MEMBRETE = Ninguno, para no repetir el logo.

3.18. **Formato.** Página carta; márgenes laterales de 2.5 cm; texto de 10.5 puntos; tablas con línea gris. Sin más color que el del logo. Título de 28 puntos; si tiene más de 60 caracteres, de 20 y a todo el ancho, con la mitad del espacio alrededor (probado con el título de COMP-PR y cinco versiones).

3.19. **La carátula nunca pasa de una página.** Si las cinco versiones no caben, se imprimen las más recientes que quepan, sin partir filas, y la nota de versiones anteriores.

3.20. **Texto justificado** (v1.4; decisión TJ-1 del usuario, 23/12/2026). Vale para todos los documentos de la línea, también para los que no llevan carátula: formatos, constancias, avisos, cuestionarios y COMP-CN.

a) Se imprime justificado el cuerpo: párrafos, numerales, incisos, viñetas y notas. El último renglón de cada párrafo queda a la izquierda.

b) Conservan su alineación los títulos y subtítulos, el encabezado, el pie y la carátula con su historial de cambios.

c) Tampoco se justifican el texto de las tablas, los renglones de datos, casillas o firmas, ni los diagramas: se abrirían huecos entre las palabras.

d) Es solo formato. No cambia ningún texto ni la versión de los documentos, y no pide firma, acuse ni acuerdo nuevos. Lo ya firmado no se vuelve a emitir.

## 4. Anexos comunes: diagrama y documentos de referencia

Decisión DR-1 del usuario (23/12/2026): «Referencias en todos; diagrama si aplica». Corte: `axia-compliance/cortes/Corte - Diagrama y documentos de referencia.md`, con la lista de los documentos que llevan diagrama. Cada documento los recibe en su revisión final.

4.1. **Dónde van.** Al final del texto, después de sus propios anexos y del bloque de firma, si lo hay. Primero el diagrama y luego las referencias, cada uno en página nueva. Los formatos, avisos y constancias no los llevan.

4.2. **Diagrama.** Solo en documentos con pasos, plazos y responsables. Cada paso cita su numeral. No crea pasos, plazos ni excepciones, y no imprime variables: si el plazo es una variable, remite al numeral. Cabe en una página, con letra de 7.5 puntos o más, en grises. Archivos: `modelos/diagramas/`; el de NOM037-PT, en `axia-noms/especificaciones/anexos/diagramas/` (v1.3). Si el documento ya tiene un anexo de una página que resume la ruta con pasos, responsables, plazos y constancias, ese anexo hace las veces de diagrama: cita sus numerales y lleva la primera frase de 4.4. Es una tabla de texto y sí imprime variables. Hoy, solo COMP-IN (Anexo 1).

4.3. **Documentos de referencia.** Tabla con el documento y para qué se usa, con su numeral. Solo entran fuentes usadas en el texto. Las leyes llevan su nombre oficial y la fecha de su publicación en el DOF, no la de su última reforma. Las guías no obligatorias van aparte, con ese título. El Reglamento se cita sin artículos.

4.4. **Rige el texto.** Los dos anexos lo dicen con estas frases: «Resume este […]. Los números entre paréntesis remiten a sus numerales. Si difiere del texto, rige el texto.» y «Se consultan en su texto vigente. Actualizar esta lista no modifica este […].»

4.5. **Cambios.** Si cambia un numeral que el diagrama cita, el diagrama se revisa en el mismo cambio. Un cambio solo en la lista de referencias genera versión nueva con apartados «Anexo de referencias»; no exige acuse nuevo ni, en COMP-PR, otro acuerdo.

4.6. **ISO.** Ningún documento cita normas ISO ni dice que las cumple mientras no se haya cotejado con ellas.
