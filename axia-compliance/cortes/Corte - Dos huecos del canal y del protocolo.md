# Corte: dos huecos del canal y del protocolo

Hilo «Corregir huecos del canal y el protocolo» · 27/12/2026 · Corte 1, versión final · Estado: **aprobado por el usuario** el 27/12/2026 (tarjeta, «Sí, fusionar; quedan definitivos»; PR 217). Definitivos: COMP-CD v1.5, COMP-PR v1.6 y variante para clientes que solo tienen Axia NOMs v1.6.

**Encargo del usuario (27/12/2026):** corregir los dos huecos que detectaron las revisiones finales de COMP-PA (PR 208) y de COMP-AC (PR 161), antes de que más empresas acuerden el protocolo.

**Nomenclatura:** HU1 y HU2.

## I. HU1. Quien recibe una denuncia que lo señala (COMP-CD 3)

- **Problema.** El numeral 3 obliga a toda persona que recibe una denuncia a registrarla ese mismo día, sin prever que la denuncia sea en su contra. COMP-PA 5.2 e) sí lo prevé, pero esa política es opcional.
- **Riesgo.** La persona señalada puede discutir los hechos, no registrarlos o quedarse con la clave y seguir la denuncia en su contra. Eso inhibe denunciar, facilita represalias y debilita el mecanismo «seguro y confidencial» de la NOM-035, 8.1 b).
- **Cambio.** Segundo párrafo nuevo: no discute ni se defiende en ese momento; ofrece el canal u otra persona; si no se usan, registra ese mismo día y entrega solo el folio.
- **Por qué no se le prohíbe registrar.** Si nadie más recibe la denuncia, prohibirlo la dejaría sin registrar. Es mejor un registro con un aviso a la Unidad de Atención.
- **Carácter:** recomendable. Misma regla que COMP-PA 5.2 e), para que las dos digan lo mismo.

## II. HU2. Dos firmantes que no coinciden (COMP-PR 6 ter.7)

- **Problema.** Sin Subcomité (menos de 15 personas trabajadoras, 6 ter.5, o padrón insuficiente, 6 ter.6) cierran dos personas, y el protocolo no dice qué pasa si no coinciden. La regla existe desde el 23/12/2026 solo en COMP-AC y en la especificación, que la Empresa y su personal no acuerdan ni ven.
- **Riesgo.** El caso se detiene mientras corre el mes para disciplinar (LFT, art. 517, fr. I), o se cierra con una regla que el protocolo acordado no contiene y que cualquiera de las partes puede impugnar.
- **Cambio.** Numeral 6 ter.7: tercera persona ese mismo día; mayoría; si no vota a tiempo o no hay mayoría, lo más favorable a la persona señalada; voto en contra asentado; plazos sin cambio.
- **Precisiones frente a COMP-AC v1.4:**
  1. Las dos personas hacen las funciones del Subcomité también con padrón insuficiente. El 6 ter.5 lo decía; el 6 ter.6, no.
  2. Se prevé que tampoco haya mayoría entre tres, por ejemplo, con tres medidas distintas.
  3. Si no coinciden sobre una medida de protección, continúa y se revisa a los 30 días. Sin esto, la opción «más favorable a la persona señalada» podría retirar la protección a la persona afectada.
- **Carácter:** estratégico. Es la misma regla que ya rige al Comité (COMP-IN 10.3).

## III. Efecto en otros documentos

| Documento | Efecto |
|---|---|
| Variante para clientes que solo tienen Axia NOMs | v1.6. COMP-CD 3 se imprime igual. En 6 ter.7, la tercera persona la designa quien designó a la investigadora |
| Diagramas del protocolo | El pie menciona 6 ter.7. El del canal no cambia |
| COMP-AC | El texto del acta no cambia. Su regla del sistema remite ahora a COMP-PR 6 ter.7 |
| Especificación del canal | v1.11: 2.1, 2.2, 5.4, 9.3, V24, V25 y casos 49 a 55. Sin variables nuevas |
| COMP-PA, COMP-IN, COMP-CC, COMP-CI, COMP-PO-035 y aviso del canal | Sin cambio; coinciden |
| RIT | Sin cambio. El deber de registrar viene del art. 81.1 |

## IV. Acuerdo y acuse

| Documento | Acuerdo con el personal | Acuse |
|---|---|---|
| COMP-CD v1.5 | No (Q3) | Registro de lectura, sin firma |
| COMP-PR v1.6 | **Sí**, por su numeral 10 y la LFT, art. 132, fr. XXXI | Firma de todo el personal (Q6) |

La v1.4 del protocolo ya pedía un acuerdo nuevo. La empresa que no lo ha tomado hace uno solo, sobre la v1.6. La que ya acordó la v1.4 o la v1.5 necesita otro. La que aún no acuerda ninguna adopta directamente la v1.6.

**Cursos.** Se repiten CP-4 (quienes reciben denuncias) y CP-3 (consejeras, padrón, enlace y Comité). No se repiten CP-1 ni CP-2, que toma todo el personal, porque no enseñan la parte que cambia. Las preguntas siguen siendo correctas.

## V. Escenarios revisados

Denuncia escrita contra quien la recibe; persona anónima que se queda sin clave y quiere agregar datos; integrante de la comisión de seguridad e higiene señalado; persona consejera señalada (6 bis.3 ya lo resuelve: se elige a otra); dos firmantes que no coinciden en los hechos, en la conducta, en la medida o en una medida de protección; tercera persona que no vota a tiempo; tres posturas distintas; persona señalada de la Dirección en la variante; folios abiertos al publicarse la versión nueva; empresa que tiene pendiente el acuerdo de la v1.4.

## VI. Verificación

No se agregan afirmaciones legales. LFT, arts. 132, fr. XXXI, y 517, fr. I: se usan como se cotejaron el 23/12/2026 (corte de la revisión final del aviso, la carta y el acta, VII).

## Impacto en el sistema

Sin variables nuevas.

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_QUEJA_REGISTRA_SENALADO (pedida en PL-56) | Evento (registro en el canal) | Sí/No | Obligatoria al registrar por otra persona, tenga o no la Empresa puertas abiertas; V24 | TXT-PA-SENALADO; ninguno impreso |
| COMPLIANCE_ACTA_FIRMANTES | Evento (folio) | Lista | Dos personas; tres si no coinciden | COMP-AC, encabezado |
| COMPLIANCE_ACTA_MEDIDAS_FIN | Evento (folio) | Fecha | V25 | COMP-AC, 5 |
