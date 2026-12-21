# NOM-017 — Modelo de selección del equipo de protección personal (NOM017-SE)

Conversación NOM-017 · 04/12/2026 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: **revisado por el usuario el 05/12/2026 (aprobado, provisional)**. Membrete: DOC_MEMBRETE = Empresa.

Base: NOM-017-STPS-2024, 5.3 y 5.4 (cotejados literalmente el 04/12/2026); RFSST, art. 51, fr. III. Decisiones aplicadas: P4 (recomendación del responsable y la comisión, sin veto), P5 (catálogo con certificado o ficha) y C15 (sin marca).

---

## 1. Reglas del modelo

1. **Qué decide.** El análisis (NOM017-AR) dice **qué tipo** de equipo usa cada puesto o área. La selección dice **qué modelo** concreto se compra y se entrega, y por qué cumple el 5.3 y el 5.4.
2. **Una selección por centro, ligada a una versión del análisis.** Cuando el análisis cambia un tipo de equipo, la selección pasa a «Por revisar».
3. **Solo modelos del catálogo con documento.** Un modelo sin certificado vigente (cuando existe NOM de producto) o sin ficha del fabricante (cuando no existe) no aparece como opción (5.4; RFSST 51, fr. III).
4. **Elementos del 5.3 a).** Por cada modelo se marca cada elemento como «Considerado» (con su fuente) o «No aplica» (con motivo):
   1) el análisis;
   2) las NOMs de la actividad: el sistema las propone desde el motor;
   3) las hojas de datos de seguridad y las etiquetas: obligatorio si el riesgo es químico;
   4) la recomendación del responsable de la NOM-030 y de la comisión;
   5) las indicaciones del fabricante.
5. **Recomendación (P4).**
   - Antes de firmar, la selección se envía al responsable de la NOM-030 y a los integrantes de la comisión.
   - Cada quien responde en la plataforma: «Sin observaciones», «Recomiendo con cambios» (con texto) o «No recomiendo» (con motivo).
   - Pasado el plazo interno NOM017_DIAS_RECOMENDACION sin respuesta, se puede firmar y queda constancia del envío.
   - Si la Empresa no sigue una recomendación, anota por qué. No es veto: la decisión es de la Empresa. La anotación prueba que la recomendación «se consideró».
   - Si el responsable de la NOM-030 es quien hizo la selección, su recomendación se tiene por incluida y solo se consulta a la comisión.
6. **Uso compartido (5.3 d).** El sistema impide marcar como compartible un tipo de EPP_NO_COMPARTIBLE: guantes, calzado, mascarillas, tapones auditivos, ropa de protección y equipos con riesgo de contagio. El equipo compartible lleva su regla de limpieza en el procedimiento.
7. **Talla, compatibilidad y características de la persona (5.3 c y e).** La selección fija las tallas disponibles y la compatibilidad general del modelo con anteojos graduados, auxiliares auditivos o prótesis. La verificación individual se hace **en cada entrega** (NOM017-RE). Los ajustes por características físicas o discapacidad se registran sin datos de salud (EPP_AJUSTE_PERSONA).
8. **Aire comprimido (5.3 f).** Si el modelo usa suministro de aire, se exige el estudio de calidad del aire vigente. Los límites viven en NOM017_AIRE_LIMITES y el texto no los repite.
9. **Visitantes y emergencias.** La selección indica qué modelos se usan para visitantes de áreas de uso obligatorio (5.5 a) y para la atención de emergencias (5.5 b; plan de la NOM-002). Las existencias mínimas se calculan con el personal expuesto (RFSST 51, fr. IV) y con el plan de emergencias.
10. **Estados.** Borrador · En recomendación · Firmada · Por revisar. Al firmarse, se habilitan las entregas de esos modelos y se generan las fichas por modelo del procedimiento (NOM017-PU).

---

## 2. Modelo NOM017-SE

**SELECCIÓN DEL EQUIPO DE PROTECCIÓN PERSONAL**

Empresa: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}
Versión: {{NOM017_SE_VERSION}} · Fecha: {{NOM017_SE_FECHA}}
Análisis de riesgos que la sustenta: versión {{NOM017_AR_VERSION}} del {{NOM017_AR_FECHA_EVALUACION}}

**1. Objeto.** Este documento registra los modelos de equipo de protección personal que la Empresa proporciona a las personas trabajadoras del centro de trabajo y los elementos que se consideraron para seleccionarlos, conforme a la Norma Oficial Mexicana NOM-017-STPS-2024 y al Reglamento Federal de Seguridad y Salud en el Trabajo.

**2. Equipo seleccionado.**

| N.º del análisis | Puesto o área | Tipo de equipo | Fabricante y modelo | Protege contra | Certificación o información del fabricante | Uso | Tallas disponibles |
|---|---|---|---|---|---|---|---|
| {{AR_ID}} | {{SE_PUESTO_AREA}} | {{AR_EPP_TIPO}} | {{EPP_FABRICANTE}} {{EPP_MODELO}} | {{EPP_PROTECCION}} | {{SE_CERTIFICACION}} | {{SE_USO_PERSONAL}} | {{EPP_TALLAS}} |

[SI hay modelos para visitantes o emergencias]
**3. Equipo para visitantes y para emergencias.**

| Destino | Área o brigada | Fabricante y modelo | Existencia mínima |
|---|---|---|---|
| {{SE_DESTINO}} | {{SE_DESTINO_AREA}} | {{EPP_FABRICANTE}} {{EPP_MODELO}} | {{SE_EXISTENCIA_MINIMA}} |
[FIN SI]

**4. Elementos considerados en la selección.** Para cada modelo se consideró lo siguiente:

| Fabricante y modelo | Análisis de riesgos | Normas de la actividad | Hojas de datos de seguridad y etiquetas | Recomendación del responsable y de la comisión | Indicaciones del fabricante |
|---|---|---|---|---|---|
| {{EPP_FABRICANTE}} {{EPP_MODELO}} | {{SE_C1}} | {{SE_C2}} | {{SE_C3}} | {{SE_C4}} | {{SE_C5}} |

**5. Condiciones de uso.**
a) Cada modelo provee la protección requerida contra el tipo y grado de riesgo del puesto o área en que se usa, según la información de su certificación o de su fabricante.
b) El equipo se entrega en la talla y medidas de cada persona trabajadora. Al entregarlo se verifica que no genere riesgos por sí mismo y que sea compatible con el trabajo y con los anteojos, auxiliares auditivos, prótesis u otros aparatos que use la persona.
c) Cuando las características físicas o una discapacidad de la persona lo requieran, se proporciona el equipo adaptado que corresponda.
d) [SI todos los modelos son de uso personal]Todo el equipo es de uso personal.[FIN SI][SI hay modelos compartibles]Es de uso personal, salvo {{SE_COMPARTIBLES}}, que pueden usar varias personas siempre que se conserven limpios y en condiciones correctas de uso y funcionamiento, conforme al procedimiento.[FIN SI]
[SI hay modelos con suministro de aire]e) El equipo con suministro de aire comprimido se usa solo con aire que cumple las especificaciones de calidad aplicables, según el estudio del {{SE_AIRE_ESTUDIO_FECHA}}.[FIN SI]

**6. Recomendaciones recibidas.** La propuesta de selección se envió al responsable de seguridad y salud en el trabajo del centro y a los integrantes de la comisión de seguridad e higiene:

| Nombre | Calidad | Envío | Respuesta | Recomendación | Cómo se atendió |
|---|---|---|---|---|---|
| {{SE_REC_NOMBRE}} | {{SE_REC_CALIDAD}} | {{SE_REC_ENVIO}} | {{SE_REC_FECHA}} | {{SE_REC_TEXTO}} | {{SE_REC_ATENCION}} |

[SI alguna fila sin respuesta]Las personas sin fecha de respuesta no emitieron recomendación en el plazo previsto.[FIN SI]

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________          ______________________________
{{NOM017_SE_ELABORO_NOMBRE}}                   {{REP_NOMBRE}}
Realizó la selección                             Por {{PATRON_RAZON_SOCIAL}}

---

## 3. Notas de redacción

1. **Fabricante y modelo sí se imprimen.** La selección identifica el equipo concreto (5.4). La regla de «sin marca» es para AEXIS y Axia (C15), no para el fabricante del EPP.
2. **Certificación (SE_CERTIFICACION):** «Certificado {{número}} de {{organismo}}, vigente hasta {{fecha}}, conforme a {{NOM de producto}}», o «Información del fabricante: {{ficha}}» cuando no exista NOM de producto. El certificado y la ficha se anexan al expediente; el texto solo los cita.
3. **Columnas SE_C1 a SE_C5:** «Considerado» con la fuente (p. ej., «NOM-018: hoja de datos de {{sustancia}}») o «No aplica» con motivo. La columna 4 dice «Considerada» cuando hubo envío, aunque no hubiera respuesta.
4. **Uso (SE_USO_PERSONAL):** «Personal» o «Compartible».
5. **Calidad (SE_REC_CALIDAD):** «Responsable de seguridad y salud en el trabajo» o «Comisión de seguridad e higiene, representación de la Empresa / de las personas trabajadoras».
6. **Sin cifras.** Ni existencias ni límites de aire en el texto fijo: salen de variables.
7. **La comisión no firma.** Su intervención consta en el apartado 6, con fecha y hora de cada respuesta.

---

## 4. Escenarios

| Escenario | Resultado |
|---|---|
| La comisión recomienda otro modelo y la Empresa lo acepta | Se cambia el modelo antes de firmar; la recomendación queda como «Atendida» |
| La comisión recomienda otro modelo y la Empresa no lo acepta (p. ej., por costo con igual protección) | Se firma; «Cómo se atendió» explica por qué el modelo elegido protege igual. No hay veto, pero queda la prueba de que se consideró |
| Nadie responde | Al vencer NOM017_DIAS_RECOMENDACION se puede firmar; la tabla muestra el envío sin respuesta |
| Certificado vencido de un modelo ya en uso | Alerta; la selección pasa a «Por revisar»; las entregas de ese modelo se advierten (no se bloquean, para no dejar a nadie sin equipo) hasta cargar el certificado nuevo o cambiar de modelo |
| Cambio de proveedor o de modelo | Nueva versión de la selección; refuerzo de capacitación a las personas de ese puesto (5.9 c) |
| Equipo con riesgo químico sin hoja de datos de seguridad cargada | La columna 3 queda «Pendiente» y no se puede firmar |
| Persona que usa lentes graduados y necesita protección ocular | La compatibilidad general está en la selección; en la entrega se registra el ajuste (p. ej., gafas sobre lentes graduados) |

---

## 5. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM017_SE_VERSION, NOM017_SE_FECHA | Evento (NOM017_SE) | Consecutivo / fecha | Encabezado |
| NOM017_SE_ESTADO | Evento | Borrador / En recomendación / Firmada / Por revisar | N017-03; habilita entregas |
| NOM017_SE_ELABORO | Evento | Referencia a RESPONSABLES_NOMS o persona del alta; obligatoria | Firma |
| SE_PUESTO_AREA | Derivada | Puesto o área de la fila AR | Apartado 2 |
| EPP_FABRICANTE, EPP_MODELO, EPP_PROTECCION, EPP_TALLAS | EPP_CATALOGO | Del catálogo | Apartados 2 y 3 |
| SE_CERTIFICACION | Derivada de EPP_CATALOGO | Texto armado del certificado o de la ficha; obligatorio | N017-08 |
| SE_USO_PERSONAL | Evento | Personal / Compartible; bloqueado en Personal para EPP_NO_COMPARTIBLE | N017-06; procedimiento |
| SE_COMPARTIBLES | Derivada | Lista de modelos compartibles | Apartado 5 d) |
| SE_DESTINO, SE_DESTINO_AREA, SE_EXISTENCIA_MINIMA | Evento | Visitantes / Emergencias; área o brigada; entero sugerido por el sistema y editable | NOM017_EXISTENCIAS; N017-09 y 10 |
| SE_C1 a SE_C5 | Evento | Considerado (fuente) / No aplica (motivo) / Pendiente; no se firma con Pendiente; SE_C3 obligatorio con riesgo químico | N017-03 |
| SE_AIRE_ESTUDIO_FECHA | Derivada (estudio de tercero) | Fecha del estudio vigente de calidad del aire | N017-07 |
| SE_REC_NOMBRE, SE_REC_CALIDAD, SE_REC_ENVIO, SE_REC_FECHA, SE_REC_TEXTO, SE_REC_ATENCION | Evento (NOM017_SE_RECOMENDACION) | Destinatarios: titular de NOM030_RESPONSABLE e integrantes vigentes de CSH_INTEGRANTES; respuesta de catálogo con texto; SE_REC_ATENCION obligatoria si la respuesta pide cambios o no recomienda | N017-04 |
| NOM017_DIAS_RECOMENDACION | Configuración NOMs (empresa) | Días naturales; propuesta: 5 (plazo corto, decisión del 04/12/2026) | Habilita la firma sin respuesta |
| Reutilizadas | — | PATRON_RAZON_SOCIAL, CENTRO_NOMBRE, CENTRO_DOMICILIO, REP_NOMBRE, LUGAR_FIRMA, FECHA_FIRMA, NOM017_AR_VERSION, NOM017_AR_FECHA_EVALUACION, AR_ID, AR_EPP_TIPO | — |

**Reglas:**
- La tarea de la comisión llega a la bandeja de cada integrante dentro de su turno (regla de la NOM-019) como «Opinión sobre selección de EPP» (encargo a la NOM-019).
- Firma electrónica: código NOM017-SE (quien hizo la selección y el representante), encargo a Axia Plataforma. Las respuestas de recomendación quedan con fecha y hora, sin firma.
