# Corte — Carátula de las políticas

Hilo «Diseñar carátula de las políticas» de Axia Compliance · Corte 3 · 22/12/2026 · Estado: **aprobado por el usuario el 22/12/2026** («ya vi como se ve, está bien»). Aplicado por el hilo con autorización del Cerebro.

**Cambios del corte 3 (22/12/2026):** CAR-1 y CAR-3 aprobadas con el diseño. El modelo de la carátula y sus reglas viven en `modelos/Carátula de las políticas.md`, que prevalece sobre las secciones II y V de este corte. Al aplicarla se precisó:
- COMP-PR, COMP-CD y COMP-CI no los firma el representante legal: no imprimen «Autoriza». El protocolo imprime la fecha del acuerdo con las personas trabajadoras; los otros dos, quién revisó.
- La copia de COMP-CD y COMP-PR de la página pública del canal sale sin nombres.
- COMP-CE, COMP-AN y COMP-RJ no traían bloque de firma, aunque su especificación pide la firma del representante legal; lo aporta la carátula.
- COMP-PO-035 conserva su regla: la vigencia es la fecha de firma.

**Cambios del corte 2 (22/12/2026):** el usuario decidió CAR-2: el logo se imprime a todos los clientes de Axia Compliance que lo carguen.

**Encargo del usuario (22/12/2026):** adoptar la estructura de unas políticas que adjuntó, «sobre todo la carátula que te permite identificar la fecha, versión y los datos de las actualizaciones», como la de recursos humanos, y con el logo de la empresa, como la de Orange.

**Fuentes leídas:** los cinco documentos adjuntos (solo por su estructura); `modelos/` de la línea; diccionario v1.31 (búsqueda de LOGO, MEMBRETE, _VERSION, _FECHA, APARTADOS_CAMBIADOS, POLITICA); `reglas-de-pantallas-y-documentos.md` (1.9, 1.9 bis, 1.10 y 1.11); `firma-electronica.md` (estados y 6.1); especificaciones de TI, exámenes médicos, código de ética y canal (generación y publicación); LFT, art. 153-E (Cámara de Diputados, última reforma DOF 14/05/2026, consultada el 22/12/2026).

**Muestra en Word:** `Muestra de carátula - Política de prevención de la fatiga.docx` (carpeta del proyecto, `caratula/revision/`). Lleva el texto aprobado de COMP-PF v1.0 sin cambios, con una empresa, un logo, fechas e historial **de ejemplo**.

**Marcas:** [OBL] requisito legal o condición para que el mecanismo valga; [REC] recomendación; [EST] decisión estratégica.

---

## I. Qué se toma y qué no de los documentos adjuntos

| Documento | Se toma | No se toma, y por qué |
|---|---|---|
| Política de recursos humanos | Carátula con título, versión, fecha, páginas, quién revisa y quién autoriza; historial de revisiones con descripción, secciones afectadas y fecha | El historial en una segunda hoja casi vacía: cabe en la carátula. «Originado por» (III, CAR-3). El domicilio: su cambio obligaría a reemitir sin cambiar ninguna regla |
| Uso de vehículos (Orange) | Logo de la empresa en todas las páginas | La emisión como «dictamen» de la comisión mixta de capacitación. El art. 153-E de la LFT le encarga capacitación y productividad; la faculta para proponer cambios en la organización del trabajo, no para emitir políticas de vehículos o de ventas. La política la emite la Empresa y obliga por el acuse |
| Políticas de ventas (CKG) | Nada adicional | Lo mismo, y no tiene fecha, versión ni logo |
| Promoción de puesto y atracción de talento (Ancona) | Encabezado en cada página con logo, título y fecha; dato de a quién aplica | «Será sancionado con la baja inmediata o acta administrativa»: las sanciones salen solo del catálogo de conductas del RIT. Cuatro firmas (elaboró, revisó, visto bueno y autorizó) que en la práctica quedan en blanco |

**Hallazgo.** Los adjuntos muestran la falla que la carátula debe evitar: la promoción de puesto dice 09/07/2018 en la primera página y 19/01/2017 en la segunda; la de atracción de talento dice 29/04/2019 en el encabezado y vigencia desde el 09/07/2018 en el texto. Ante un juicio, no se puede acreditar cuál versión conoció la persona. Por eso la versión y la fecha salen de un solo dato en la carátula, el encabezado y el acuse.

## II. Diseño

1. **Carátula, una página:** logo; razón social; título; cuadro de control (clave, versión, vigente desde, páginas, a quién aplica, quién revisó y quién autoriza); historial de cambios.
2. **Encabezado desde la segunda página:** logo pequeño, título, versión y fecha de vigencia. Una hoja suelta se identifica sola.
3. **Pie en todas las páginas:** razón social, clave y «Página X de Y».
4. **Colores:** grises y negro; el único color es el del logo, para que combine con cualquier empresa. Arial.
5. El texto empieza en la página 2. Las dos líneas de inicio de cada modelo (título con la razón social, y «Versión … · Vigente desde el …») **pasan a la carátula y se quitan del texto**. Nada más cambia. La firma de la Empresa sigue al final.

### Modelo de la carátula

[Condición de generación, no se imprime: en los documentos de la sección IV. {{COMPLIANCE_xx_…}} se sustituye por el prefijo de cada documento.]

[SI EMPRESA_LOGO ≠ vacío]{{EMPRESA_LOGO}}[FIN SI]

{{PATRON_RAZON_SOCIAL}}

**[Título del documento]**

| | | | |
|---|---|---|---|
| Clave: [clave del modelo] | Versión: {{COMPLIANCE_xx_VERSION}} | Vigente desde: {{COMPLIANCE_xx_FECHA}} | Páginas: [total] |

| | |
|---|---|
| Aplica a | [texto de la sección IV] |
| [SI COMP-PR] Acordado con las personas trabajadoras | {{COMPLIANCE_PROTOCOLO_ACUERDO_FECHA}} [FIN SI] |
| [SI quien revisa ≠ REP_NOMBRE] Revisó | {{COMPLIANCE_POL_REVISO_NOMBRE}}, {{COMPLIANCE_POL_REVISO_PUESTO}} · {{COMPLIANCE_POL_REVISO_FECHA}} [FIN SI] |
| Autoriza | {{REP_NOMBRE}}, {{REP_CARACTER}} (firma al final) |

**Historial de cambios**

| Versión | Vigente desde | Qué cambió | Apartados | Autorizó |
|---|---|---|---|---|
| [POR CADA versión de COMPLIANCE_POL_HISTORIAL, de la más reciente a la más antigua, máximo 5] versión | fecha | resumen | apartados | nombre [FIN POR CADA] |

[SI hay más de 5 versiones] Las versiones anteriores se consultan en la Plataforma. [FIN SI]

## III. Decisiones del usuario

| # | Decisión | Propuesta | Por qué |
|---|---|---|---|
| CAR-1 [EST] **Aprobada (22/12/2026)** | Diseño de la carátula, el encabezado y el pie | El de la muestra | Sección II |
| CAR-2 [EST] **Decidida (usuario, 22/12/2026)** | A qué clientes se les imprime el logo | A todos los de Axia Compliance que lo carguen. Sin logo, la carátula sale con la razón social | En Axia RH el logo se ofrece en otro nivel de servicio (decisión 18 del 26/10/2026). Esa regla es de los documentos de Axia RH y no cambia |
| CAR-3 [REC] **Aprobada (22/12/2026)** | Quiénes aparecen | «Revisó» y «Autoriza», sin «Elaboró» | «Elaboró» solo tendría dos respuestas: AEXIS, que no puede aparecer en documentos del cliente, o un área de la Empresa que no lo redactó. Un dato falso en la carátula debilita todo el documento |

## IV. En qué documentos va

| Documento | «Aplica a» |
|---|---|
| Código de ética (COMP-CE) | Todas las personas trabajadoras, incluidas la Dirección y las jefaturas |
| Política de integridad y anticorrupción (COMP-AN) | Todas las personas trabajadoras y, por contrato, los intermediarios ante autoridades |
| Política de tecnologías de la información (COMP-TI) | Las personas trabajadoras que usan herramientas digitales o información de la Empresa |
| Política de exámenes médicos y de alcohol y drogas (COMP-EM) | Todas las personas trabajadoras |
| Política de registro de jornada (COMP-RJ) | Las personas trabajadoras que registran su jornada |
| Política de trabajo híbrido y jornada flexible (COMP-HJ) | Quienes tienen o solicitan días en casa u horario flexible, y sus jefaturas (con las condiciones de su 1.2) |
| Código de vestimenta (COMP-VS) | Todas las personas trabajadoras |
| Política de prevención de la fatiga (COMP-PF) | Todas las personas trabajadoras |
| Protocolo (COMP-PR) | Todas las personas trabajadoras, en cualquier puesto o modalidad |
| Procedimiento del canal de denuncias (COMP-CD) | Cualquier persona que denuncie y quienes reciben o atienden denuncias |
| Lineamientos del Comité (COMP-CI) | Integrantes titulares y suplentes del Comité de Integridad y Disciplina |
| Política de vehículos (COMP-VH), en curso | La adopta su hilo, con la carátula aprobada |
| Política de prevención de riesgos psicosociales, versión propia | Todas las personas trabajadoras |

- **Sin carátula:** formatos y constancias (COMP-VA, HS, HR, TD, TR, ES, EA, DI, RG, CC y AC), avisos de privacidad, cuestionario y cláusula COMP-CN. Son de una o dos páginas o parte de otro documento.
- **Política de teletrabajo (NOM037-PT):** es de Axia NOMs y se adoptó sin cambios. La carátula se le ofrece por encargo; ellos deciden.
- El RIT y los documentos de Axia RH quedan fuera.

## V. Reglas y escenarios

1. **La carátula forma parte del documento firmado** y entra en su huella. No es un apartado: por sí sola nunca exige una firma nueva.
2. **La fecha de vigencia se fija antes de firmar** [OBL para que la huella coincida]. Hoy las especificaciones escriben COMPLIANCE_xx_FECHA al publicar, después de la firma del representante legal, pero esa fecha ya se imprime en el texto firmado. Se captura antes de pasar a «Listo para firma»; si la firma llega después de esa fecha, el sistema pide otra y regenera.
3. **«Vigente desde» no es la fecha en que obliga a cada persona.** Obliga desde su acuse (RIT, art. 4; conducta 21). El expediente disciplinario usa la fecha del acuse, no la de la carátula.
4. **«Autoriza» no lleva fecha** porque la firma aún no existe al generar el documento; la fecha queda en el sello del final.
5. **Resumen del cambio:** obligatorio desde la versión 2, hasta 160 caracteres; lo propone el sistema con el valor anterior y el nuevo, y quien revisa lo confirma. Dice qué cambió, no por qué: frases como «se corrige una regla ilegal» son una admisión en un documento que se exhibe.
6. **Versión 1:** «Emisión inicial», apartados «Todos». El número es el de la Empresa, no el del modelo.
7. **No generan versión nueva:** cambiar el logo, a quien revisa o al representante legal. Se reflejan en la siguiente. Un documento firmado conserva el logo con que se emitió.
8. **Cambio de razón social:** sí genera versión nueva, con resumen «Cambio de denominación de la Empresa» y apartados «Ninguno»; no exige firma nueva.
9. **Revisión sin cambios:** queda en la Plataforma (COMPLIANCE_xx_REVISION_FECHA) y no se imprime. La carátula tampoco anuncia la próxima revisión: una fecha impresa y vencida es prueba contra la Empresa.
10. **Quien revisa es el representante legal:** se omite «Revisó».
11. **Logo y hoja membretada a la vez:** en estos documentos DOC_MEMBRETE = Ninguno, para no repetir el logo.
12. **Logo de baja calidad o muy alargado:** se ajusta sin deformar a un máximo de 2.4 cm de alto y 8 cm de ancho en la carátula, y de 0.95 cm por 3.6 cm en el encabezado.

## VI. Impacto en el sistema

Pedido el 22/12/2026 en RH-21, PL-19 y el aviso a Axia NOMs:

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| EMPRESA_LOGO (nueva; no existe en el diccionario v1.31) | Empresa. La decide Axia RH | Imagen con versión | Opcional; PNG, JPG o SVG; al menos 600 px de ancho | Logo de la carátula y del encabezado. EMPRESA_MEMBRETE es la hoja completa de fondo y no sirve para esto |
| COMPLIANCE_POL_HISTORIAL (nueva) | Evento, por documento y versión | Tabla: documento, versión, fecha de vigencia, resumen, apartados, quién autorizó | Una fila por versión; no se edita después de la firma | Historial de cambios |
| COMPLIANCE_POL_REVISO_NOMBRE, _PUESTO y _FECHA (nuevas) | Evento, por documento y versión | Texto, texto y fecha | Se toman del usuario de la Empresa que marca «Revisada»; no se escriben a mano | Renglón «Revisó» |
| COMPLIANCE_xx_FECHA (existente) | Sin cambio | Fecha | Se captura antes de «Listo para firma» (V.2) | Carátula y encabezado |
| COMPLIANCE_CD_FECHA, COMPLIANCE_PR_FECHA y COMPLIANCE_CI_FECHA (nuevas) | Configuración propia | Fecha | Igual que las demás | «Vigente desde» del canal, del protocolo y de los lineamientos, que hoy no tienen fecha de vigencia propia |
| COMPLIANCE_VS_APARTADOS_CAMBIADOS y COMPLIANCE_PF_APARTADOS_CAMBIADOS (nuevas) | Evento, por versión | Lista de apartados | La llena el sistema | Columna «Apartados». Las demás políticas ya la tienen |

- **Reutiliza:** PATRON_RAZON_SOCIAL, REP_NOMBRE, REP_CARACTER, COMPLIANCE_PROTOCOLO_ACUERDO_FECHA y las _VERSION y _APARTADOS_CAMBIADOS existentes.
- **Axia RH:** alta de EMPRESA_LOGO en la configuración de la empresa.
- **Axia Plataforma:** registro de las variables; plantilla de carátula, encabezado y pie; cambio de momento de COMPLIANCE_xx_FECHA; paso «Revisada» antes de la firma.
- **Axia NOMs:** aviso para NOM037-PT.

## VII. Cierre (22/12/2026)

1. Modelo único `modelos/Carátula de las políticas.md` v1.0, y sus datos en los 12 documentos de la sección IV. El texto no cambia.
2. Especificaciones ajustadas en la fecha de vigencia y el paso «Revisada»: canal v1.3, Comité v1.1, TI v1.2, exámenes médicos v1.2, registro de jornada v1.3, trabajo híbrido v1.2 y código de ética v1.1. Vestimenta y fatiga la toman al redactar la suya.
3. Registro v1.26 y mapa v1.25; encargos RH-21, PL-19 y aviso a Axia NOMs.
4. **Pendiente:** COMP-VH la adopta en su hilo.
