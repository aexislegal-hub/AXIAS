# Declaración de intereses (COMP-DI)

Hilo 8 de Axia Compliance (código de ética y anticorrupción), con autorización del Cerebro de Axia Compliance · 18/12/2026 · Versión 1.2 (25/12/2026) · Estado: **aprobado por el usuario en revisión final el 18/12/2026**; v1.1, aceptada por el usuario el 23/12/2026 (revisión cruzada); v1.2, **definitiva** por decisión del usuario (25/12/2026; tarjeta, «Sí, fusionar; quedan definitivos»; PR 186).

**Origen:** corte 3, versión final, del hilo 8, sección X (`axia-compliance/cortes/Corte - Código de ética y política de integridad y anticorrupción.md`, PR 33). El análisis, los escenarios, el impacto en el sistema y las decisiones B1 a B7 siguen en el corte.

**Cambios de la v1.2 (25/12/2026, Nota de Cerebro; revisión final; ajuste a COMP-AN v1.3):** tipo «Inicial»; «hasta donde sé» y parientes definidos; la pregunta 1 no pide decir si es pareja o pariente, y la 4 sale solo cuando procede; las preguntas sobre servidores públicos se señalan como informativas; abstención y aviso antes de intervenir; aceptación expresa del uso de los datos; hoja de resolución para quien declara, en lugar de la nota interna de Recursos Humanos. Las declaraciones ya firmadas siguen vigentes. Análisis: `axia-compliance/cortes/Corte - Revisión final de los formatos de integridad.md`.

**Cambio de la v1.1 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** la pregunta 6 se limita a lo que COMP-AN 6.1 pide declarar; antes, «¿Existe otra situación que pueda influir en sus decisiones de trabajo?». Las declaraciones ya firmadas siguen vigentes. Hallazgo 7.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen. Los nombres de variables nuevas se piden a Axia Plataforma (PL-15, 18/12/2026) y pueden cambiar al registrarse.

**Firma:** de la persona que declara. **Folio:** tipo COMP-DI (pedido a Axia Plataforma, PL-15). **Cuándo:** al ingreso; inicial, para quien ya trabajaba; anual para puestos expuestos, y cuando surja la situación (COMP-AN 6.2; B3). **Acceso:** RH autorizado y, cuando le corresponde, el Comité o COMPLIANCE_ORGANO_CONTACTO; la jefatura solo ve la medida.

---

**DECLARACIÓN DE INTERESES**

Folio {{DOC_FOLIO}} · Tipo: ☐ Ingreso ☐ Inicial (ya trabajaba en la Empresa) ☐ Anual ☐ Situación nueva · Fecha: {{COMPLIANCE_DI_FECHA}}

Persona que declara: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}

Conforme al Reglamento Interior de Trabajo y al apartado 6 de la política de integridad y anticorrupción, declaro lo siguiente, hasta donde sé. Declarar un conflicto nunca es una falta. No se piden montos, saldos ni patrimonio; sobre otras personas, solo lo necesario para entender la situación.

«Pariente» es el cónyuge, la concubina o el concubinario, la pareja, y los parientes por consanguinidad hasta el cuarto grado o por afinidad hasta el segundo. Las preguntas sobre servidores públicos son informativas: omitir ese dato no es, por sí mismo, una falta.

| # | Pregunta | Sí / No | Si es «Sí»: con quién, qué interés, desde cuándo y en qué decisiones podría influir |
|---|---|---|---|
| 1 | ¿Tiene una relación de pareja o de parentesco con otra persona de la Empresa con quien exista relación jerárquica directa o que le supervise o a quien supervise? Basta el nombre: no necesita decir cuál de las dos es. | | |
| 2 | ¿Usted o algún pariente participa en el capital, ocupa un cargo o empleo, asesora o tiene un negocio o crédito fuera de condiciones de mercado con un cliente, proveedor o competidor de la Empresa? | | |
| 3 | ¿Tiene otro empleo o actividad remunerada para un cliente, proveedor o competidor de la Empresa? | | |
| 4 | [SI COMPLIANCE_DI_TIPO = Ingreso o Inicial]¿Fue servidor público en los doce meses anteriores a su ingreso? ¿En qué institución?[FIN SI] | | |
| 5 | ¿Algún pariente es servidor público con intervención en trámites de la Empresa? | | |
| 6 | ¿Usted o algún pariente tiene otro interés económico o personal en un cliente, proveedor o competidor de la Empresa? | | |

Declaro que la información es verdadera y completa hasta donde sé. Avisaré cualquier cambio dentro de los cinco días hábiles siguientes a que surja o lo advierta y, en todo caso, antes de intervenir en la decisión relacionada. Si declaré un conflicto, no intervendré en esa decisión mientras se resuelve; a mi jefatura solo le diré que tengo un impedimento.

Los datos se tratan conforme al aviso de privacidad para personas trabajadoras. Con mi firma acepto de forma expresa que la Empresa los use, incluidos los que puedan ser sensibles, solo para prevenir y resolver conflictos de interés.

Firma: ______________________

[SI COMPLIANCE_DI_ESTADO = Resuelta]
#### Resolución de la declaración {{DOC_FOLIO}}

Para: {{TRAB_NOMBRE}} · Resolvió: {{COMPLIANCE_DI_RESUELVE}} · Fecha: {{COMPLIANCE_DI_RESOLUCION_FECHA}}

Medida de organización: {{COMPLIANCE_DI_MEDIDA}}[SI COMPLIANCE_DI_MEDIDA_DESDE ≠ vacío] · Desde: {{COMPLIANCE_DI_MEDIDA_DESDE}}[FIN SI][SI COMPLIANCE_DI_MEDIDA_HASTA ≠ vacío] · Hasta: {{COMPLIANCE_DI_MEDIDA_HASTA}}[FIN SI]

Esta resolución organiza el trabajo. No es una sanción y no afecta su salario ni su categoría. La jefatura que deba aplicar la medida solo conoce la medida, no esta declaración ni su motivo. Si la situación cambia, presente una declaración nueva.
[FIN SI]

*[Notas de redacción, no se imprimen: (1) La hoja de resolución se genera aparte, con el mismo folio, cuando se registra la medida; no modifica la declaración ya firmada. Es la comunicación escrita que pide COMP-AN 6.4. (2) Con COMPLIANCE_DI_TIPO = Inicial, la pregunta 4 no se muestra a quien ingresó hace doce meses o más, porque la regla de COMP-AN 7.5 ya no le aplica. Si la pregunta 4 no sale, su renglón se omite y las demás se numeran corridas; el sistema conserva la clave de cada una. (3) Pregunta 1: saber que dos personas son pareja puede revelar un dato sensible (LFPDPPP, arts. 2, fr. VI, 8 y 12). La medida es la misma en los dos casos, por eso no se pide cuál es. (4) La recepción, el turno y el seguimiento se llevan en el sistema y no se imprimen.]*
