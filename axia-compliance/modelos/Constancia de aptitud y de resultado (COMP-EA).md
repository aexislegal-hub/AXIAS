# Constancia de aptitud y de resultado (COMP-EA)

Hilo 4 de Axia Compliance (exámenes médicos y alcohol y drogas), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.1 (21/12/2026) · Estado: v1.0 **aprobada por el usuario en revisión final el 15/12/2026**; el cambio de la v1.1 es **provisional** hasta su revisión final.

**Origen:** corte 3, versión final, del hilo 4, sección VII.3 (`axia-compliance/cortes/Corte - Política de exámenes médicos y alcohol y drogas.md`, PR 18). El análisis, los escenarios, el impacto en el sistema y las decisiones M1 a M6 siguen en el corte.

**Cambio de la v1.1 (21/12/2026, Nota de Cerebro):** el motivo de la prueba admite «Antes de iniciar el servicio» (COMP-EM v1.1, 7.3 bis). Solo se emite COMP-EA cuando la prueba diaria da positivo; los días «Sin alcohol» no generan constancia.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-7) y pueden cambiar al registrarse.

**Uso:** formato de COMP-EM, 5.1 y 9.1. La emite el servicio médico o el laboratorio; es la única pieza de salud que recibe la Empresa (RIT, art. 61).

---

**CONSTANCIA DE APTITUD Y DE RESULTADO**

La emite el servicio médico o el laboratorio. No contiene diagnósticos, padecimientos, medicamentos ni valores de laboratorio.

| Dato | Contenido |
|---|---|
| Persona trabajadora | {{COMPLIANCE_EA_PERSONA}}, {{COMPLIANCE_EA_PUESTO}} |
| Tipo | {{COMPLIANCE_EA_TIPO}} (Examen de ingreso · periódico · de retorno · específico · de egreso · Prueba de alcohol y drogas) |
| Motivo de la prueba (solo pruebas) | {{COMPLIANCE_EA_MOTIVO}} (Aleatoria · Sospecha razonable, folio {{COMPLIANCE_ES_FOLIO}} · Accidente o incidente grave[SI RIT_ALCOHOL_DEPOSITADO = Sí] · Antes de iniciar el servicio[FIN SI]) |
| Fecha | {{COMPLIANCE_EA_FECHA}} |

**Aptitud:** ☐ Apto ☐ Apto con restricciones ☐ No apto temporal ☐ No apto para el puesto

[SI COMPLIANCE_EA_APTITUD = Apto con restricciones] Tareas que no debe realizar: {{COMPLIANCE_EA_RESTRICCIONES}} [FIN SI]
[SI COMPLIANCE_EA_APTITUD = No apto temporal] Nueva valoración: {{COMPLIANCE_EA_REVALORACION}} [FIN SI]

[SI COMPLIANCE_EA_TIPO = Prueba de alcohol y drogas]
**Resultado confirmado:** ☐ Negativo o justificado por prescripción médica ☐ Positivo confirmado sin prescripción médica ☐ Sin resultado válido
Fecha de confirmación: {{COMPLIANCE_EA_FECHA_CONFIRMACION}} · Contraanálisis: {{COMPLIANCE_EA_CONTRAANALISIS}}
[FIN SI]

{{COMPLIANCE_EA_MEDICO}}, cédula profesional {{COMPLIANCE_EA_CEDULA}} · {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}}[SI COMPLIANCE_EA_TIPO = Prueba de alcohol y drogas] · {{COMPLIANCE_LABORATORIO_NOMBRE}}[FIN SI]

[Regla de generación: la jefatura inmediata solo ve la aptitud y las restricciones, sin el tipo ni el resultado. El resultado confirmado solo lo ven Recursos Humanos con DATOS_SENSIBLES_ACCESO y, en un procedimiento, el Comité.]
