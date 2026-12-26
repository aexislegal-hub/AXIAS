# Constancia de aptitud y de resultado (COMP-EA)

Hilo 4 de Axia Compliance (exámenes médicos y alcohol y drogas), con autorización del Cerebro de Axia Compliance · 15/12/2026 · Versión 1.2 (25/12/2026) · Estado: **definitiva** por decisión del usuario (26/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 203). Aprobadas antes: v1.0, el 15/12/2026; v1.1, el 21/12/2026.

**Cambios de la v1.2 (25/12/2026, Nota de Cerebro; revisión final):** folio y renglón de firma; fecha del examen o de la prueba y fecha de la constancia; casilla de la autorización firmada; resultado confirmado solo cuando ya existe; revaloración «al recibir el resultado»; laboratorio solo si está capturado; quién la emite. Análisis: `cortes/Corte - Revisión final de exámenes médicos y alcohol y drogas.md`.

**Origen:** corte 3, versión final, del hilo 4, sección VII.3 (`axia-compliance/cortes/Corte - Política de exámenes médicos y alcohol y drogas.md`, PR 18). El análisis, los escenarios, el impacto en el sistema y las decisiones M1 a M6 siguen en el corte.

**Cambio de la v1.1 (21/12/2026, Nota de Cerebro):** el motivo de la prueba admite «Antes de iniciar el servicio» (COMP-EM v1.1, 7.3 bis). Solo se emite COMP-EA cuando la prueba diaria da positivo; los días «Sin alcohol» no generan constancia.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 15/12/2026, PL-7) y pueden cambiar al registrarse.

**Uso:** formato de COMP-EM, 5.1 y 9.1. La emite el servicio médico; el laboratorio, solo si la persona trabaja en el servicio médico (E8 del corte de origen). Es la única pieza de salud que recibe la Empresa (RIT, art. 61).

---

**CONSTANCIA DE APTITUD Y DE RESULTADO**

Folio: {{COMPLIANCE_EA_FOLIO}}

La emite el servicio médico o, si la persona trabaja en él, el laboratorio. No contiene diagnósticos, padecimientos, medicamentos ni valores de laboratorio, y quien la llena no los agrega.

| Dato | Contenido |
|---|---|
| Persona trabajadora | {{COMPLIANCE_EA_PERSONA}}, {{COMPLIANCE_EA_PUESTO}} |
| Tipo | {{COMPLIANCE_EA_TIPO}} (Examen de ingreso · periódico · de retorno · específico · de egreso · Prueba de alcohol y drogas) |
| Motivo de la prueba (solo pruebas) | {{COMPLIANCE_EA_MOTIVO}} (Aleatoria · Sospecha razonable, folio {{COMPLIANCE_ES_FOLIO}} · Accidente o incidente grave[SI RIT_ALCOHOL_DEPOSITADO = Sí] · Antes de iniciar el servicio[FIN SI]) |
| Fecha del examen o de la prueba | {{COMPLIANCE_EA_FECHA_PRACTICA}} |
| Fecha de esta constancia | {{COMPLIANCE_EA_FECHA}} |
| Autorización | ☐ La persona trabajadora la firmó antes del examen o de la prueba. La conserva quien practicó el examen o la prueba |

**Aptitud**[SI COMPLIANCE_EA_TIPO = Prueba de alcohol y drogas] (solo si se valoró)[FIN SI]**:** ☐ Apto ☐ Apto con restricciones ☐ No apto temporal ☐ No apto para el puesto

[SI COMPLIANCE_EA_APTITUD = Apto con restricciones] Tareas que no debe realizar: {{COMPLIANCE_EA_RESTRICCIONES}} [FIN SI]
[SI COMPLIANCE_EA_APTITUD = No apto temporal] Nueva valoración: {{COMPLIANCE_EA_REVALORACION}} [FIN SI]

[SI COMPLIANCE_EA_TIPO = Prueba de alcohol y drogas y COMPLIANCE_EA_FECHA_CONFIRMACION ≠ vacío]
**Resultado confirmado:** ☐ Negativo o justificado por prescripción médica ☐ Positivo confirmado sin prescripción médica ☐ Sin resultado válido
Fecha del resultado: {{COMPLIANCE_EA_FECHA_CONFIRMACION}} · Contraanálisis: {{COMPLIANCE_EA_CONTRAANALISIS}}
[FIN SI]

{{COMPLIANCE_EA_MEDICO}}, cédula profesional {{COMPLIANCE_EA_CEDULA}} · {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}}[SI COMPLIANCE_EA_TIPO = Prueba de alcohol y drogas y COMPLIANCE_LABORATORIO_NOMBRE ≠ vacío] · Laboratorio: {{COMPLIANCE_LABORATORIO_NOMBRE}}[FIN SI]

Firma: ______________________________

Una constancia distinta de «Apto» nunca es una sanción. La persona trabajadora puede pedir una copia. Sus datos se tratan conforme al aviso de privacidad para personas trabajadoras o, si es candidata, para candidatos.

[Regla de generación: (v1.2) con «No apto temporal» mientras se confirma una prueba, Nueva valoración imprime «Al recibir el resultado», y Tipo y Motivo solo los ve Recursos Humanos con DATOS_SENSIBLES_ACCESO. La jefatura inmediata solo ve la aptitud y las restricciones, sin el tipo ni el resultado. El resultado confirmado solo lo ven Recursos Humanos con DATOS_SENSIBLES_ACCESO y, en un procedimiento, el Comité.]
