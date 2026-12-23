# Carátula de las políticas

Hilo «Diseñar carátula de las políticas» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.0 · Estado: **diseño aprobado por el usuario el 22/12/2026**.

**Origen:** corte 3 (`axia-compliance/cortes/Corte - Carátula de las políticas.md`, PR 130). Muestra visual en Word sobre COMP-PF: carpeta del proyecto, `caratula/revision/`.

**Qué es:** la única definición de la carátula, el encabezado, el pie y el historial de cambios de las políticas de la línea. Cada modelo solo guarda sus datos (título, clave, versión, vigencia y a quién aplica) en la nota con que empieza su texto. No se copia en cada modelo.

**Dónde va:** COMP-CE, COMP-AN, COMP-TI, COMP-EM, COMP-RJ, COMP-HJ, COMP-VS, COMP-PF, COMP-VH, COMP-VT, COMP-PA, COMP-TF, COMP-PR, COMP-CD, COMP-IN, COMP-CI (sin su Anexo 1, que se emite y se firma aparte) y COMP-PO-035. (COMP-VH y COMP-VT se agregaron el 22/12/2026, al cerrar los hilos 11 y 12, COMP-PA, al cerrar el hilo 13, COMP-TF, el mismo día, al separarse de COMP-HJ, y COMP-IN, al aprobarse.) **No va** en formatos, constancias, avisos de privacidad, cuestionarios ni en COMP-CN.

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

3.2. **La fecha de vigencia se fija antes de firmar.** Se captura antes de «Listo para firma», porque ya se imprime en el documento que se firma. No puede ser anterior a la firma: si la firma llega después de esa fecha, el sistema pide otra y regenera el documento. La publicación no la escribe. En COMP-PO-035 sigue siendo la fecha de firma, como fija NOM035-PO.

3.3. **«Revisó».** Es el usuario de la Empresa que marca «Revisada» antes de la firma; el sistema toma su nombre, su puesto y la fecha. Se omite si es el mismo representante legal que firma.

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
