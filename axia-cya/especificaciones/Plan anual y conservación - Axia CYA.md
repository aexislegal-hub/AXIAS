# AXIA CYA — Plan anual de cumplimiento y tabla de conservación (filas de Axia CYA)

Versión 1.0 · 07/12/2026 · Cerebro de Axia CYA, encargos de Axia Plataforma del 07/12/2026 (`axia-plataforma/encargos-para-axia-cya.md`): plan anual de cumplimiento (especificación del plan anual v1.0, secciones 2 y 3) y tabla única de conservación (bitácora y conservación v1.0, secciones 4 y 5).

**Estado:** propuesta del Cerebro **aprobada por el usuario el 07/12/2026** (mapa de Axia CYA, sección 4, puntos 25 y 26). Nota de Cerebro del 09/12/2026: CYA-DNC usa DNC_FECHA_TOPE y salida «No aplica» (corrida 4, A4.25 y A4.27; `axia-cya/revision-corrida-4.md`). Axia Plataforma carga las filas de la sección 1 en el plan anual y las de la sección 2 en TABLA_CONSERVACION sin cambiarlas.

---

## 1. Plan anual de cumplimiento

### 1.1 Criterio

Entran solo las obligaciones de la Empresa que fija la ley o el Acuerdo de la STPS y que se regularizan con un acto concreto (integrar, firmar, aprobar, entregar, presentar). No entran:

- las periodicidades que se cumplen a tiempo y se programan en su módulo (sesiones de la Comisión, cursos del plan, recordatorios);
- lo que la línea diseñó como control interno sin fuente legal propia (F-5, alertas de cierre de cursos, faltas a cursos);
- la capacitación obligatoria por NOM vencida de una persona (es periodicidad de la matriz de Axia NOMs, que ya la excluye del plan);
- la DNC vencida cuando la empresa tiene Axia NOMs: ya entra como fila N035-16 y no se duplica.

### 1.2 Obligaciones que entran

| Identificador (PAC_ID de Axia CYA) | Categoría | Centro | Título con verbo | Entra con el estado | Referencia para advertir | «Resolver» | Responsables |
|---|---|---|---|---|---|---|---|
| CYA-CMPCA-INT | Comisión | Toda la empresa | Integra la Comisión Mixta de Capacitación, Adiestramiento y Productividad | Comisión obligatoria (CMPCA_OBLIGATORIA = Verdadero) en No integrada, En integración, Disuelta o con la prórroga agotada | **Vigente** (art. 153-E LFT; la ley no fija plazo) | Pantalla de la Comisión, «Integrar Comisión» | RH |
| CYA-DC1 | Comisión | Toda la empresa | Firma el DC-1 de la Comisión | DOC-2 firmado sin DC-1 firmado | **Vigente** (Acuerdo STPS, art. 8) | Módulo de constancias, DC-1 | RH |
| CYA-PPC-PRIMER-{centro} | Planes y programas | Centro | Aprueba el plan y programas de capacitación del centro | Centro sin plan General, Centro o Área aprobado | **Plazo normativo** con PPC_FECHA_LIMITE_PRIMER (art. 153-H LFT); si ya pasó, **Vigente** | «Nuevo plan» con el centro | RH |
| CYA-PPC-SUCESOR-{plan} | Planes y programas | Centros del plan | Aprueba el plan que sustituye al {PPC_FOLIO} | Plan General, Centro o Área que vence sin sucesor aprobado (alerta «Siguiente plan» o «Sin plan vigente») | **Plazo normativo** con PPC_FECHA_FIN del plan que vence; vencido, **Vigente** | «Nuevo plan» con su alcance | RH |
| CYA-PPC-PUESTO-{centro} | Planes y programas | Centro | Incluye en un plan los puestos que no tienen cursos | Alerta «Puesto sin curso en un programa vigente» del centro | **Vigente** (art. 153-H, fr. II) | PPC-4 desde la alerta | RH |
| CYA-DC3-{curso} | Constancias | Centro del curso | Entrega las constancias del curso {nombre} | Constancias del curso con DC3_FECHA_LIMITE_ENTREGA vencida sin entregar | **Plazo normativo** con la DC3_FECHA_LIMITE_ENTREGA más próxima del curso | Constancias del curso | RH |
| CYA-SIRCE-{periodo} | Constancias | Toda la empresa | Presenta en el SIRCE la lista de constancias del periodo {inicio}–{fin} | Periodo del SIRCE Abierto con SIRCE_FECHA_LIMITE próxima, o Vencido | **Plazo normativo** con SIRCE_FECHA_LIMITE (Acuerdo STPS, art. 26); vencido, **Vigente** | Periodo del SIRCE, archivo de carga y CSI-5 | RH |
| CYA-DNC | DNC | Toda la empresa | Aprueba el diagnóstico de necesidades de capacitación | Solo si la empresa **no** tiene Axia NOMs: DNC vencida o primera DNC sin aprobar | **Plazo normativo** con DNC_FECHA_TOPE: DNC_FECHA_CIERRE de la última DNC aprobada + tope de la tabla normativa (hoy 24 meses; NOM-035, 8.2 i) 3), «al menos cada dos años»). DNC_FECHA_SIGUIENTE es plazo interno y no es la referencia; sin DNC previa, **Vigente** | «Abrir diagnóstico» | RH |

Cada fila sale del plan como «Cumplida» solo con el acto que la regulariza (por ejemplo, DOC-2 firmado, plan aprobado, constancias entregadas, CSI-5 con acuse). Si sale porque la obligación dejó de aplicar (Comisión que deja de ser obligatoria, centro dado de baja, periodo anulado), sale como «No aplica», con motivo y fecha, y no cuenta como regularizada (Nota de Cerebro del 09/12/2026, corrida 4, A4.27). El motivo de «No aplica» queda en la bitácora; CYA-PPC-PUESTO-{centro} también sale como «No aplica» si los puestos de la alerta se quedan sin personas activas en el centro (Nota de Cerebro del 13/12/2026, corrida 5). El semáforo y los avisos de cada módulo no cambian.

---

## 2. Tabla de conservación (filas de Axia CYA para TABLA_CONSERVACION)

### 2.1 Fuentes

| Fuente | Qué dice | Verificación |
|---|---|---|
| Acuerdo STPS del 14/06/2013, art. 26, fr. III | Conservar la imagen de las constancias entregadas, al menos las del último año | Cotejado el 06/12/2026 (registro, sección 8) |
| Acuerdo STPS del 14/06/2013, arts. 8 y 12 | La Empresa conserva el DC-1, el DC-2, los objetivos y contenidos de los cursos y el procedimiento de selección, a disposición de la autoridad; no fijan plazo | Cotejado el 06/12/2026 |
| NOM-035-STPS-2018, numeral 10.4 | Evidencias de la NOM, entre ellas la detección de necesidades (8.2 i), al menos un año | Cotejado el 06/12/2026 (registro, sección 6) |
| LFT, arts. 516 a 519 | Prescripción: un año en general; dos meses para el despido | Cotejado por Axia RH el 07/12/2026 |
| Bases de la Comisión, Base 16; CMPCA_ANIOS_CONSERVACION | Vigencia del plan y cinco años posteriores, por omisión (decisión del usuario del 06/12/2026) | Criterio aprobado |
| LFPDPPP | Datos solo por el tiempo necesario; después, bloqueo y supresión | Principio; sin cita de artículo |

### 2.2 Reglas

1. **Criterio general (C):** CMPCA_ANIOS_CONSERVACION (5 años por omisión) desde el evento de inicio. Cubre el mínimo legal (un año) y deja margen para una inspección o un juicio. No es plazo legal: es decisión de la línea.
2. **Documentos de la terminación** al vencer la capacitación inicial (GC-5 y F-2): siguen la fila 7 de Axia RH (documentos de la terminación), porque prueban esa terminación.
3. **Datos de diagnóstico de cada persona** (respuestas, evaluaciones de la jefatura, brechas): un año (NOM-035, 10.4) desde el cierre de la DNC y luego **anonimizar**: se conservan los totales sin datos de persona (minimización).
4. Las evidencias siguen al documento (bitácora y conservación, 4.2, regla 2).
5. Retención por inspección o juicio: la registra la Empresa (bitácora y conservación, 5.4); el expediente único registra la visita y su plazo, pero no la deduce sola.

### 2.3 Filas

| # | Línea · documento (DOC_FOLIO_TIPO) | Plazo | Evento de inicio | Fuente | Variable | Acción al cumplirse |
|---|---|---|---|---|---|---|
| 1 | Axia CYA · Comisión: DOC-1, DOC-2 con anexos, F-4 y DC-1 (CMPCA OFI, ACT, F4; DC1) | C: 5 años | Fin de la integración a la que pertenecen (renovación o disolución) | Acuerdo, art. 8; Base 16 | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 2 | Axia CYA · Comisión: F-1, F-3, F-5 y registro de objeciones (CMPCA F1, F3, F5) | C: 5 años | Fecha del documento (F-3: fin de su vigencia) | Base 16 | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar; las imágenes de firma del F-3 se eliminan al revocarse (comisión, §4.5) |
| 3 | Axia CYA · F-2 (CMPCA F2) | Igual que la fila 7 de Axia RH | Igual que la fila 7 de Axia RH | Regla 2 | — | Revisar y eliminar |
| 4 | Axia CYA · DNC-1, DNC-4 con el F-1 ligado y DNC-5 (DNC1, DNC4, DNC5) | C: 5 años | DNC_FECHA_CIERRE (DNC-5: su fecha) | NOM-035, 10.4 (mínimo un año); criterio | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 5 | Axia CYA · DNC-0, cuestionarios (DNC-2), evaluaciones de la jefatura (DNC-3) y brechas (DNC0, DNC2, DNC3) | 1 año | DNC_FECHA_CIERRE | NOM-035, 10.4; minimización | — | Anonimizar (totales sin datos de persona); la constancia de la consulta sigue a la DNC-1 |
| 6 | Axia CYA · Planes: PPC-1 con anexos, DC-2, PPC-4 y constancia de difusión o de solicitud oportuna (PPC1, PPC4) | C: 5 años | PPC_FECHA_FIN del plan | Acuerdo, art. 12; Base 16 | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 7 | Axia CYA · PPC-3 (todas las versiones) y copias individuales con acuse (PPC3) | Versión: C, 5 años desde que se sustituye. Copia individual: igual que la fila 1 de Axia RH (sigue al contrato) | Sustitución de la versión; cierre fiscal del ejercicio de BAJA_FECHA | Acuerdo, art. 12; regla 2 | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 8 | Axia CYA · Cursos: GC-1 (versiones), GC-2 y consultas al padrón, GC-3, GC-4 (versiones) y reportes de plataforma (GC 1 a 4) | C: 5 años | Cierre del grupo o corte (GC-1 y GC-2: baja del curso o del agente) | Acuerdo, art. 12; criterio | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 9 | Axia CYA · GC-5 (GC 5) | Igual que la fila 7 de Axia RH | Igual que la fila 7 de Axia RH | Regla 2 | — | Revisar y eliminar |
| 10 | Axia CYA · GC-6, evaluación de satisfacción (GC 6) | 1 año | Cierre del grupo | Minimización | — | Anonimizar |
| 11 | Axia CYA · Historial por persona, capacitación externa y GC-7 (GC 7) | C: 5 años | BAJA_FECHA | Criterio (prueba de la capacitación recibida) | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 12 | Axia CYA · DC-3 (imagen firmada), CSI-1, CSI-2, CSI-3, CSI-6 y certificaciones (DC3; CSI 1, 2, 3, 6) | C: 5 años | DC3_FECHA_ENTREGA (CSI-3: su fecha) | Acuerdo, art. 26, fr. III (mínimo el último año); criterio | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 13 | Axia CYA · Periodos del SIRCE: CSI-4, archivos de carga, CSI-5 y acuses (CSI 4, 5) | C: 5 años | SIRCE_FECHA_PRESENTACION | Acuerdo, art. 26; criterio | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 14 | Axia CYA · Expediente único: emisiones EXP-1, EXP-2 y EXP-4 (EXP 1, 2, 4) | C: 5 años | Fecha de la emisión | Criterio | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |
| 15 | Axia CYA · Visita de inspección: EXP-3, acta, escrito de observaciones y acuse (EXP 3) | C: 5 años | Fecha de la visita; con procedimiento abierto, retención (regla 5) | Criterio | CMPCA_ANIOS_CONSERVACION | Revisar y eliminar |

---

## 3. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| PAC_ID de Axia CYA (CYA-CMPCA-INT, CYA-DC1, CYA-PPC-PRIMER-{centro}, CYA-PPC-SUCESOR-{plan}, CYA-PPC-PUESTO-{centro}, CYA-DC3-{curso}, CYA-SIRCE-{periodo}, CYA-DNC) | Sistema (contrato del plan anual) | Texto estable | Único por empresa | Plan anual de cumplimiento |
| Filas 1 a 15 de TABLA_CONSERVACION | Tabla con vigencia (Axia Plataforma) | — | Las carga Administración AEXIS | Ciclo de conservación |

No se crean variables nuevas de conservación: se usa CMPCA_ANIOS_CONSERVACION (CMCAP_ANIOS_CONSERVACION queda como alias, según Axia Plataforma).
