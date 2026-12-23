# Informe anual de causas y mejoras (COMP-RA)

Hilo «Unificar procedimiento de investigación» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.1 (23/12/2026) · Estado: v1.0 **aprobada por el usuario en revisión final el 22/12/2026**; v1.1, **definitiva**: el usuario terminó su revisión final el 23/12/2026 («aprobados»; PR 169).

**Cambios de la v1.1 (23/12/2026, Nota de Cerebro; revisión final):** ejemplar aparte para las recomendaciones sobre la propia Dirección (COMP-IN 14.6); explicación de las cifras; primer informe, sin correcciones anteriores; fecha para responder; cierre, que ya no contradice la columna de responsables. Análisis: `axia-compliance/cortes/Corte - Revisión final de los formatos de la investigación.md`.

**Origen:** corte 4, versión final, sección VII.2.3 (`axia-compliance/cortes/Corte - Procedimiento de investigación y resolución de faltas.md`, PR 137). Formato del 14.3 de COMP-IN. No se confunde con COMP-IA, que es el informe anual del canal, ni con el informe del programa de integridad (COMP-AN 11.1 f).

**Convenciones:** las de COMP-IN. Variables nuevas pedidas a Axia Plataforma (PL-25).

---

[Sin carátula. Folio automático.]

**[SI COMPLIANCE_RA_EJEMPLAR = Dirección]INFORME ANUAL DEL COMITÉ A LA DIRECCIÓN: CAUSAS Y MEJORAS[FIN SI][SI COMPLIANCE_RA_EJEMPLAR = Órgano de administración]RECOMENDACIONES DEL COMITÉ SOBRE LA DIRECCIÓN[FIN SI]**

{{PATRON_RAZON_SOCIAL}} · Folio: {{COMPLIANCE_RA_FOLIO}} · Año: {{COMPLIANCE_RA_ANIO}} · Fecha: {{COMPLIANCE_RA_FECHA}}

[SI COMPLIANCE_RA_CASOS ≥ 5 y COMPLIANCE_RA_EJEMPLAR = Dirección]

**1. Causas más frecuentes**

| Causa | Casos |
|---|---|
| {{COMPLIANCE_RA_CAUSA}} | {{COMPLIANCE_RA_CAUSA_NUM}} |

Un caso puede tener varias causas. «Menos de cinco» agrupa de uno a cuatro casos.

[FIN SI]

[SI COMPLIANCE_RA_CASOS < 5 y COMPLIANCE_RA_EJEMPLAR = Dirección]

**1. Causas.** El número de casos del año no permite informar cifras ni causas sin riesgo de identificar a alguien. Este informe contiene solo recomendaciones generales.

[FIN SI]

[SI COMPLIANCE_RA_EJEMPLAR = Dirección]

**2. Avance de las correcciones anteriores**

[FIN SI]

[SI COMPLIANCE_RA_EJEMPLAR = Dirección y COMPLIANCE_RA_PREVIA = vacío]No hay correcciones acordadas en informes anteriores.[FIN SI]

[SI COMPLIANCE_RA_EJEMPLAR = Dirección y COMPLIANCE_RA_PREVIA ≠ vacío]

| Corrección | Responsable | Fecha acordada | Estado |
|---|---|---|---|
| {{COMPLIANCE_RA_PREVIA}} | {{COMPLIANCE_RA_PREVIA_RESPONSABLE}} | {{COMPLIANCE_RA_PREVIA_FECHA}} | {{COMPLIANCE_RA_PREVIA_ESTADO}} |

[FIN SI]

**3. Propuestas y respuesta.** Se contestan por escrito a más tardar el {{COMPLIANCE_RA_FECHA_LIMITE}}.

| Propuesta del Comité o de la Unidad de Atención | ¿Se adopta? | Responsable y fecha, o razón para no adoptarla |
|---|---|---|
| {{COMPLIANCE_RA_PROPUESTA}} | ☐ Sí ☐ No | {{COMPLIANCE_RA_RESPUESTA}} |

Este informe no identifica casos ni a las personas que intervinieron en ellos. Solo lleva los nombres de quienes lo firman y de los responsables de cada corrección. No se usa para sancionar ni evaluar a nadie.

Por el Comité, al menos dos integrantes: {{COMPLIANCE_RA_FIRMA_COMITE}}

[SI COMPLIANCE_RA_EJEMPLAR = Dirección]Por la Dirección[FIN SI][SI COMPLIANCE_RA_EJEMPLAR = Órgano de administración]Por el órgano de administración o los socios no involucrados[FIN SI], fecha de respuesta: {{COMPLIANCE_RA_RESPUESTA_FECHA}} · {{COMPLIANCE_RA_FIRMA_DIRECCION}}

*[Notas, no se imprimen: (1) El ejemplar para el órgano de administración lleva solo el punto 3, con las recomendaciones que se refieren a la Dirección. La Dirección no ve que existe. (2) «Ninguna causa de la organización» no es una causa y no se lista en el 1. (3) Los responsables de una corrección se nombran por su función en la mejora; nunca se dice si intervinieron en un caso. (4) Los puntos se numeran corridos al imprimir.]*
