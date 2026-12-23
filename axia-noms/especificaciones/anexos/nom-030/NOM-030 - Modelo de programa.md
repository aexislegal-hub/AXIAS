# NOM-030 — Modelo de programa de seguridad y salud en el trabajo

Conversación NOM-030 · 27/11/2026 · Estado: aprobado por el usuario el 02/12/2026; **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas).

Un solo modelo para todos los centros (decisión P3). Sustituye el programa y la relación de acciones anteriores del usuario.

---

## 1. Depuración de los documentos anteriores del usuario (programa y relación de acciones)

Aplican también los puntos 1, 6, 7 y 8 de la depuración del diagnóstico: el documento lo emitía la comisión como acta, traía definiciones copiadas, repartía mal las responsabilidades y usaba firmas manuscritas. Además:

| # | Qué tiene el documento | Problema | Cambio |
|---|---|---|---|
| 1 | Fundamento: RFSST 7, fr. I, VII, XXI y XXII; 44, fr. II y 48, fr. I. | El 44 solo enumera temas; el 48, fr. I y el 7, fr. I son del diagnóstico; las fr. VII, XXI y XXII del 7 no tratan el programa. | NOM-030, 4.4 y capítulo 7; RFSST 7, fr. II y 48, fr. II y III. |
| 2 | Objetivo: «identificar los riesgos». | Ese es el objetivo del diagnóstico. El programa instrumenta las acciones. | Objeto propio del programa. |
| 3 | Tabla de acciones sin responsable por acción. Al final, el responsable de seguridad y salud es el «responsable de liderar» todas las acciones y de supervisar todas las NOMs. | El 7.1 e) exige un responsable de ejecución **por acción**. Concentrarlo todo en una persona no acredita el inciso. Con AEXIS como externo, además la haría ejecutora, cuando no lo es (decisión de límites). | Cada acción lleva su responsable de ejecución: persona del organigrama o proveedor. En centros con menos de 100 es opcional, pero el sistema lo sugiere. |
| 4 | Las acciones no se ligan a lo que encontró el diagnóstico. | El 7.1 a) pide una acción «por cada aspecto identificado». Sin la liga no se puede demostrar. | Cada acción cita el número del aspecto (DX-n). El sistema no emite el programa si queda un aspecto sin acción. |
| 5 | Tabla de «cursos» de salud: exámenes médicos, adicciones, violencia laboral, semana de la salud. | Los exámenes médicos no son un curso. El 7.1 b) pide acciones «que recomienden o dicten las autoridades competentes», y la tabla no dice quién las recomienda. La violencia laboral es materia de la NOM-035. | Acciones tomadas del catálogo de autoridades (P4), con fuente y vigencia. Lo psicosocial remite al programa de intervención de la NOM-035. |
| 6 | Varias páginas de instrucciones para sismo, incendio y contingencia sanitaria («recopila los documentos de tu familia…», «Emergencias: 911»), con un párrafo en inglés («After») y otro amarrado al giro de muebles de madera. | Son instrucciones de un plan de emergencia (NOM-002), no acciones con fecha y responsable. El teléfono es un dato fijo dentro del texto. La clasificación de riesgo de contagio es de una contingencia pasada. | El programa lista **acciones** de emergencia con fecha y responsable, y remite al plan de emergencia y al procedimiento de respuesta inmediata (5.3). Las medidas sanitarias solo entran si una autoridad tiene medidas vigentes en el catálogo. |
| 7 | Fechas «a partir del desarrollo de los recorridos». | No es una fecha. El 7.1 d) pide inicio y término programados. | Fechas concretas. Las acciones permanentes se programan por ciclo, por ejemplo cada recorrido. |
| 8 | «Contamos con menos de cien trabajadores, por eso se rige por el 7.2». | Pone una cifra en el texto y hay dos documentos distintos. | Un solo formato; el tramo no se menciona. |

Lo que **se conserva**: la tabla de acciones por área, la programación de simulacros y los recorridos de la comisión como acción preventiva recurrente.

---

## 2. Reglas del modelo

- Un programa por centro, versionado, con vigencia anual. La duración vive en la tabla de plazos y el texto no la menciona.
- Se emite después de un diagnóstico **Confirmado** y cita su versión. Si el diagnóstico cambia, el programa queda «Por actualizar».
- **Cobertura.** Debe tener al menos una acción por cada aspecto del diagnóstico, es decir:
  - por cada fila DX de los apartados 3 a 5;
  - por cada requisito con estado distinto de «Cumple»;
  - por cada «Por determinar». En ese caso, la acción es determinar: hacer el estudio o reunir la información.

  Si la cobertura no está completa, el sistema no deja emitir el programa.
- **Responsable de ejecución:**
  - Obligatorio con TRAMO030 = ≥100 (7.1 e) y sugerido en todos los centros.
  - Puede ser una persona trabajadora (del alta), un puesto del organigrama o un proveedor.
  - No puede ser el responsable externo, salvo que el contrato incluya la ejecución.
- **Fechas.** La de término debe ser igual o posterior a la de inicio. Una acción que pase la vigencia del programa se marca como «Multianual» y se arrastra a la versión siguiente.
- **Salud, adicciones y contingencias sanitarias** (7.1 b y c): se precargan del catálogo ACCIONES_AUTORIDAD_SALUD (P4), con su fuente. Se pueden agregar acciones propias, marcadas como «De la Empresa».
- Lo firman el responsable, que lo elabora, y la Empresa, que lo aprueba, porque compromete recursos y asigna responsables.
- Al firmarse se generan la tarea de comunicación (N030-12; P5): acuse de la comisión dentro del propio documento y comunicado CO-2 a las personas trabajadoras. También se abre el seguimiento por acción (P6).

---

## 3. Modelo PR — Programa de seguridad y salud en el trabajo

**PROGRAMA DE SEGURIDAD Y SALUD EN EL TRABAJO**

Empresa: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}
Versión: {{NOM030_PROG_VERSION}} · Vigencia: del {{NOM030_PROG_INICIO}} al {{NOM030_PROG_FIN}}
Diagnóstico de referencia: versión {{NOM030_DIAG_VERSION}} del {{NOM030_DIAG_FECHA}}

**1. Objeto y fundamento.** Este programa establece las acciones preventivas y correctivas que la Empresa instrumentará en el centro para atender lo identificado en el diagnóstico de referencia. Incluye también las acciones de promoción de la salud, prevención integral de las adicciones y atención de emergencias y contingencias sanitarias. Se elabora conforme a la Norma Oficial Mexicana NOM-030-STPS-2009 y al Reglamento Federal de Seguridad y Salud en el Trabajo, y se actualiza con la periodicidad que señala la norma o antes, si cambia el diagnóstico.

**2. Acciones preventivas y correctivas.** Por cada aspecto identificado en el diagnóstico, en orden de prioridad:

| N.º | Aspecto | Área | Acción | Tipo | Prioridad | Inicio | Término | Responsable de ejecución | Evidencia de cumplimiento |
|---|---|---|---|---|---|---|---|---|---|
| {{ACC_ID}} | {{ACC_DX_REF}} | {{ACC_AREA}} | {{ACC_ACCION}} | {{ACC_TIPO}} | {{ACC_PRIORIDAD}} | {{ACC_INICIO}} | {{ACC_TERMINO}} | {{ACC_RESPONSABLE}} | {{ACC_EVIDENCIA}} |

**3. Promoción de la salud y prevención integral de las adicciones.** Acciones y programas que recomiendan o dictan las autoridades competentes, y los que adopta la Empresa:

| N.º | Acción o programa | Fuente | Inicio | Término | Responsable de ejecución | Evidencia de cumplimiento |
|---|---|---|---|---|---|---|
| {{SAL_ID}} | {{SAL_ACCION}} | {{SAL_FUENTE}} | {{SAL_INICIO}} | {{SAL_TERMINO}} | {{SAL_RESPONSABLE}} | {{SAL_EVIDENCIA}} |

[SI CENTRO_MEDICINA_MODALIDAD = Interna]
Estas acciones cuentan con la opinión del servicio preventivo de medicina del trabajo del centro, emitida el {{NOM030_OPINION_MEDICA_FECHA}}.
[FIN SI]
[SI COMPLIANCE_POLITICA_ADICCIONES]
Las medidas de prevención del consumo de alcohol y drogas se rigen por la política de la Empresa en la materia.
[FIN SI]

**4. Atención de emergencias y contingencias sanitarias.**

| N.º | Acción | Emergencia que atiende | Fuente | Inicio | Término | Responsable de ejecución | Evidencia de cumplimiento |
|---|---|---|---|---|---|---|---|
| {{EM_ID}} | {{EM_ACCION}} | {{EM_TIPO}} | {{EM_FUENTE}} | {{EM_INICIO}} | {{EM_TERMINO}} | {{EM_RESPONSABLE}} | {{EM_EVIDENCIA}} |

La actuación ante cada emergencia se rige por el plan de atención a emergencias del centro y por el procedimiento de respuesta inmediata ante riesgos graves e inminentes.

[SI no hay acciones vigentes de contingencia sanitaria en el catálogo]
A la fecha de este programa no hay medidas para contingencias sanitarias recomendadas o dictadas por las autoridades competentes que deban incorporarse. Si se emiten, el programa se actualiza para incluirlas.
[FIN SI]

[SI NOM035_PROGRAMA_VIGENTE]
**5. Factores de riesgo psicosocial.** Las acciones para los factores de riesgo psicosocial identificados en el centro están en el programa de intervención de la Empresa del {{NOM035_PROGRAMA_FECHA}}, que forma parte de este programa por remisión.
[FIN SI]

**[SI NOM035_PROGRAMA_VIGENTE]6[FIN SI][SI NO NOM035_PROGRAMA_VIGENTE]5[FIN SI]. Procedimientos e instructivos.** Para cumplir este programa se aplican:

| Procedimiento o instructivo | Acciones a las que sirve |
|---|---|
| {{PROC_NOMBRE}} | {{PROC_ACCIONES}} |

**[SI NOM035_PROGRAMA_VIGENTE]7[FIN SI][SI NO NOM035_PROGRAMA_VIGENTE]6[FIN SI]. Seguimiento.** El responsable de seguridad y salud en el trabajo:
a) Registra el avance de cada acción con su evidencia.
b) Informa por escrito a la Empresa de los resultados, con la periodicidad que señala la norma.
c) Verifica que las acciones cumplan su objeto y propone los ajustes al diagnóstico o al programa.

Las personas responsables de ejecución informan al responsable el avance de sus acciones y le entregan la evidencia.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________          ______________________________
{{NOM030_RESPONSABLE_NOMBRE}}               {{REP_NOMBRE}}
Elabora: Responsable de seguridad             Aprueba por {{PATRON_RAZON_SOCIAL}}
y salud en el trabajo

[SI CSH_ACUSES]
**Recepción por la comisión de seguridad e higiene.** Este documento se entregó a los integrantes de la comisión de seguridad e higiene del centro por la plataforma. Cada integrante acusó recibo como sigue:

| Nombre | Representación | Acuse de recibo | Observaciones |
|---|---|---|---|
| {{CSH_INTEGRANTE_NOMBRE}} | {{CSH_INTEGRANTE_REPRESENTACION}} | {{CSH_ACUSE_FECHA}} | {{CSH_ACUSE_OBSERVA}} |
[FIN SI]

#### Anexo. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica este programa.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y normas** | |
| NOM-030-STPS-2009, Servicios preventivos de seguridad y salud en el trabajo-Funciones y actividades (DOF 22/12/2009) | Contenido, actualización, procedimientos y seguimiento del programa (1 a 4, [SI NOM035_PROGRAMA_VIGENTE]6[FIN SI][SI NO NOM035_PROGRAMA_VIGENTE]5[FIN SI] y [SI NOM035_PROGRAMA_VIGENTE]7[FIN SI][SI NO NOM035_PROGRAMA_VIGENTE]6[FIN SI]) |
| Reglamento Federal de Seguridad y Salud en el Trabajo (DOF 13/11/2014) | Obligación de contar con el programa (1) |
| [SI NOM035_PROGRAMA_VIGENTE]NOM-035-STPS-2018, Factores de riesgo psicosocial en el trabajo-Identificación, análisis y prevención (DOF 23/10/2018) | Factores de riesgo psicosocial (5)[FIN SI] |
| **Documentos de la Empresa** | |
| Diagnóstico de seguridad y salud en el trabajo | Aspectos que atienden las acciones (1, 2) |
| Plan de atención a emergencias | Actuación ante cada emergencia (4) |
| Procedimiento de respuesta inmediata ante riesgo grave e inminente | Riesgos graves e inminentes (4) |
| [SI COMPLIANCE_POLITICA_ADICCIONES]Política de exámenes médicos y de prevención del consumo de alcohol y drogas | Prevención de las adicciones (3)[FIN SI] |
| [SI NOM035_PROGRAMA_VIGENTE]Programa de intervención de factores de riesgo psicosocial | Acciones que forman parte de este programa por remisión (5)[FIN SI] |

La fuente de cada acción de salud y de emergencia está en la columna «Fuente» de los apartados 3 y 4.

> **Nota de Cerebro (23/12/2026, diagrama y documentos de referencia; decisión DR-1 del usuario).** Se agrega un anexo de documentos de referencia, después de las firmas y de la recepción por la comisión. No lleva diagrama: es un programa con acciones y fechas, no un procedimiento. El anexo no cuenta como acción ni sustituye las columnas que pide el capítulo 7 de la norma. Los apartados no cambian. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4. Los anexos entran con la siguiente versión del documento; por sí solos no obligan a emitir de nuevo uno ya firmado.

---

## 4. Notas de redacción

1. **«Con la periodicidad que señala la norma».** El texto no fija plazos (convención). La vigencia anual y la del informe se leen de la tabla de plazos con vigencia y se ven en las fechas del encabezado.
2. **Fuente de cada acción** (SAL_FUENTE y EM_FUENTE): autoridad y documento del catálogo, o «De la Empresa». Así queda probado el «que recomienden o dicten» de los incisos b) y c).
3. **Acciones de emergencia típicas** que precarga el sistema. Salen del módulo NOM-002 y de los peligros circundantes del diagnóstico (PC_*): simulacros, capacitación de brigadas, revisión de extintores y botiquines, actualización del plan. Solo se precarga lo que corresponde al centro.
4. **Responsable de ejecución:**
   - Si es persona o puesto, se imprime el puesto y el nombre.
   - Si es un proveedor, se imprime su razón social y la persona de la Empresa que lo supervisa.
5. **Los apartados se numeran** según exista o no el programa de intervención de la NOM-035. En la versión para programación, el motor de plantillas numera solo.
6. **Sin datos fijos.** No hay teléfonos de emergencia ni instrucciones genéricas de conducta: viven en el plan de emergencia (NOM-002).

---

## 5. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM030_PROG_VERSION, NOM030_PROG_INICIO, NOM030_PROG_FIN | Evento (NOM030_PROGRAMA) | Consecutivo / fechas; FIN = INICIO + vigencia de la tabla de plazos | Encabezado; alerta de actualización (N030-06) |
| ACC_* (ID, ORIGEN, DX_REF, AREA, ACCION, TIPO, PRIORIDAD, INICIO, TERMINO, RESPONSABLE, EVIDENCIA) | Evento (filas) | ORIGEN: Diagnóstico / Comisión (medida aceptada o alternativa de la NOM-019, ligada a CSH_MEDIDA y con el mismo estado) / Riesgo grave / Informe anual / Empresa (02/12/2026, encargo de la NOM-019); DX_REF obligatorio con ORIGEN = Diagnóstico; TIPO Preventiva/Correctiva; PRIORIDAD heredada del aspecto y editable; RESPONSABLE: persona del alta, puesto del organigrama o proveedor (obligatorio con TRAMO030 = ≥100); EVIDENCIA esperada (texto) | Cobertura; seguimiento por acción (P6) |
| SAL_* (ID, ACCION, FUENTE, INICIO, TERMINO, RESPONSABLE, EVIDENCIA) | Evento (filas) | Precarga de ACCIONES_AUTORIDAD_SALUD (tipo salud o adicciones); FUENTE obligatoria | 7.1 b) |
| EM_* (ID, ACCION, TIPO, FUENTE, INICIO, TERMINO, RESPONSABLE, EVIDENCIA) | Evento (filas) | Precarga del módulo NOM-002, de los PC_* del diagnóstico y de ACCIONES_AUTORIDAD_SALUD (tipo emergencia sanitaria) | 7.1 c) |
| CSH_ACUSE_FECHA, CSH_ACUSE_OBSERVA | Evento (acuse por integrante de la comisión) | Igual que en el diagnóstico | Bloque de recepción; N030-12 (comisión) |
| PROC_NOMBRE, PROC_ACCIONES | Evento (filas) | Procedimientos del sistema o cargados por la Empresa | 5.6 (N030-11) |
| NOM030_OPINION_MEDICA_FECHA | Evento | Fecha; obligatoria con CENTRO_MEDICINA_MODALIDAD = Interna | RFSST 49, fr. II |
| COMPLIANCE_POLITICA_ADICCIONES | Derivada de Axia Compliance | Sí/No: existe la política de alcohol y drogas vigente | Remisión del apartado 3 |
| NOM035_PROGRAMA_VIGENTE, NOM035_PROGRAMA_FECHA | Derivadas del módulo NOM-035 | Sí/No / fecha | Apartado 5 |

Reglas:
- **Bloqueo de emisión:** queda un aspecto del diagnóstico sin acción, falta un responsable con TRAMO030 = ≥100, o hay una fecha de término anterior a la de inicio.
- **Programa firmado:** pone N030-06 en «Cumple» (y N030-07 con TRAMO030 = ≥100) y abre el seguimiento de cada acción.
- **Acción vencida sin evidencia:** pasa a «Vencida», con alerta a su responsable y al responsable de seguridad y salud. Sin evidencia no cuenta como cumplida («Declarada sin evidencia»).
- **Catálogo de autoridades:** si cambia y una acción del programa queda sin vigencia o aparece una nueva obligatoria, el programa se marca «Por actualizar».
- **Dependencia:** COMPLIANCE_POLITICA_ADICCIONES la debe exponer Axia Compliance. Es una lectura entre líneas, no una variable de Axia RH. Se avisa en el corte.
