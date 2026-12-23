# Informe de investigación (COMP-II)

Hilo «Unificar procedimiento de investigación» de Axia Compliance, con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.1 (23/12/2026) · Estado: v1.0 **aprobada por el usuario en revisión final el 22/12/2026**; v1.1, **definitiva**: el usuario terminó su revisión final el 23/12/2026 («aprobados»; PR 169).

**Cambios de la v1.1 (23/12/2026, Nota de Cerebro; revisión final):** textos para los casos en que no hay medida disciplinaria (COMP-IN 2.3 y 7.8); informe complementario (COMP-IN 8.4); pruebas a favor; declaración de quien investigó; 4, aclaración. Análisis: `axia-compliance/cortes/Corte - Revisión final de los formatos de la investigación.md`.

**Origen:** corte 4, versión final, sección VII.2.2 (`axia-compliance/cortes/Corte - Procedimiento de investigación y resolución de faltas.md`, PR 137). Formato del apartado 8 de COMP-IN. Sustituye al «paquete de hechos» como documento impreso y precarga el FD-1. Lo que no puede mostrarse a la persona señalada y la identidad de quien denunció quedan en el expediente de la Unidad de Atención, nunca en este informe.

**Convenciones:** las de COMP-IN. Variables nuevas pedidas a Axia Plataforma (PL-25).

---

[Sin carátula. Folio automático.]

**INFORME DE INVESTIGACIÓN**

{{PATRON_RAZON_SOCIAL}} · Folio: {{COMPLIANCE_II_FOLIO}} · Expediente o folio del canal: {{COMPLIANCE_II_CASO}}

[SI COMPLIANCE_II_COMPLEMENTA ≠ vacío]Complementa el informe {{COMPLIANCE_II_COMPLEMENTA}}. Se pidió aclarar: {{COMPLIANCE_IN_AMPLIACION}}[FIN SI]

| | |
|---|---|
| Persona señalada, y puesto o relación con la Empresa | {{COMPLIANCE_II_SENALADA}} |
| Recepción del reporte o denuncia | {{COMPLIANCE_II_RECEPCION}} |
| Conocimiento por la jefatura, si fue antes | {{COMPLIANCE_II_CONOCIMIENTO}} |
| **[SI COMPLIANCE_II_SIN_MEDIDA = No]Fecha límite para notificar la medida[FIN SI][SI COMPLIANCE_II_SIN_MEDIDA ≠ No]Medida disciplinaria[FIN SI]** | [SI COMPLIANCE_II_SIN_MEDIDA = No]{{COMPLIANCE_II_LIMITE}}[FIN SI][SI COMPLIANCE_II_SIN_MEDIDA ≠ No]No procede: {{COMPLIANCE_II_SIN_MEDIDA}}[FIN SI] |
| Investigó | {{COMPLIANCE_II_INVESTIGADOR}}, que declaró no tener conflicto de interés |

**1. Hechos y pruebas**

| Hecho (qué, cuándo, dónde) | Pruebas que pueden mostrarse, en contra y a favor | Resultado |
|---|---|---|
| {{COMPLIANCE_II_HECHO}} | {{COMPLIANCE_II_PRUEBA}} | ☐ Con respaldo ☐ En parte ☐ Sin respaldo |

**2. Lo que no pudo comprobarse o quedó pendiente:** {{COMPLIANCE_II_PENDIENTE}}

**3. Conducta del catálogo del Reglamento que podría actualizarse:** [SI COMPLIANCE_II_SIN_MEDIDA = No]{{COMPLIANCE_II_CONDUCTA}}[FIN SI][SI COMPLIANCE_II_SIN_MEDIDA ≠ No]No aplica.[FIN SI]

**4. Qué facilitó los hechos** (regla, capacitación, supervisión, control, condiciones de trabajo o ninguna): {{COMPLIANCE_II_CAUSA}}. Se anota para prevenir; no justifica los hechos ni valora la responsabilidad de nadie.

**5. Conclusión:** [SI COMPLIANCE_II_SIN_MEDIDA = No]☐ Hay elementos para citar a audiencia ☐ Falta leve ☐ No hay elementos: se propone archivar[FIN SI][SI COMPLIANCE_II_SIN_MEDIDA ≠ No]☐ Hay elementos: la Empresa decide lo que proceda ☐ No hay elementos: se propone archivar[FIN SI]

Este informe no afirma que la persona sea responsable ni propone una medida[SI COMPLIANCE_II_SIN_MEDIDA = No]: todavía no se le escucha en audiencia[FIN SI].

Fecha: {{COMPLIANCE_II_FECHA}} · Firma de quien investigó: {{COMPLIANCE_II_FIRMA}}

*[Notas, no se imprimen: (1) COMPLIANCE_II_SIN_MEDIDA la calcula el sistema: No · la persona no trabaja en la Empresa · terminó la relación de trabajo · venció la fecha límite · no se identificó a la persona. (2) La casilla de posible responsabilidad de la persona moral (especificación, 9.2) solo está en pantalla; nunca se imprime aquí. (3) El 4 es prevención (COMP-IN 14.1). Si el informe se exhibe en un juicio, la otra parte puede usarlo para restar gravedad a la falta; por eso se aclara su alcance.]*
