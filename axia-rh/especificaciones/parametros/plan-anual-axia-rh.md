# AXIA RH — Plan anual de cumplimiento (filas de Axia RH)

Versión 1.2 · 21/12/2026 (RH-CGA: cuadro general de antigüedades, aprobado por el usuario) · Versión 1.1 · 21/12/2026 (RH-REPSE-REN: la ventana de renovación sustituye a los 90 días y al vencimiento como plazo; origen, Axia REPSE, F1-2) · Versión 1.0 · 19/12/2026 · Cerebro de Axia RH, encargo de Axia Plataforma del 07/12/2026 (especificación del plan anual, secciones 2 y 3).

Axia Plataforma carga estas filas en el plan anual sin cambiarlas y sustituye «Por definir» de Axia RH en su sección 2.2. Mismo criterio que Axia CYA (`axia-cya/especificaciones/Plan anual y conservación - Axia CYA.md`, 1.1).

**Estado:** propuesta de Cerebro aplicada sin consulta, por instrucción del usuario del 19/12/2026 de pasar los encargos sin preguntarle. Aprobación provisional hasta su revisión final.

---

## 1. Criterio

Entran solo las obligaciones de la Empresa que fija la ley o una disposición de la STPS y que se regularizan con un acto concreto: depositar, fijar y repartir, firmar, entregar, integrar o publicar. No entran:

- **Los pagos a cada persona** (PTU, aguinaldo, vacaciones y prima, finiquitos y tiempo extra). Son créditos individuales con alertas propias (módulos 4 y 6, kit de PTU, vacaciones y aguinaldo). En el plan, un mes elegido se leería como un aplazamiento del pago, que la ley no permite.
- **Las periodicidades internas sin fuente legal propia:** la revisión anual del RIT (art. 87 del RIT), los recordatorios y las alertas de captura.
- **Lo que ya entra por otra línea:** el registro electrónico de jornada y las exenciones (Axia Compliance, CMP-RJ-01 a 07, incluida CMP-RJ-04, RIT con ventana); con Axia REPSE contratada, la renovación del registro REPSE (Axia REPSE, corte F1); la capacitación y sus comisiones (Axia CYA); las NOMs (Axia NOMs).
- **Que la Empresa no tenga RIT.** La ley regula cómo se forma y deposita el RIT (arts. 422 a 425), pero no ordena expresamente tenerlo. Sin RIT, la Empresa no tiene base para las medidas disciplinarias (art. 423, fr. X). Esto se muestra en el panel como riesgo, no como obligación del plan.
- Los expedientes disciplinarios y las incidencias individuales.

## 2. Obligaciones que entran

| Identificador (PAC_ID de Axia RH) | Categoría | Centro | Título con verbo | Entra con el estado | Referencia para advertir | «Resolver» | Responsables |
|---|---|---|---|---|---|---|---|
| RH-RIT-DEP-{versión} | Reglamento Interior de Trabajo | Toda la empresa | Deposita el Reglamento Interior de Trabajo ante el Centro Federal de Conciliación y Registro Laboral | Versión en estado «Firmado» sin RIT_ACUSE_DEPOSITO (alerta «Depósito pendiente», RIT 3.2) | **Plazo normativo:** FECHA_EMISION + 8 días (art. 424, fr. II, LFT). Si la versión lleva las disposiciones de bipedestación (ver RH-RIT-ACT), la más próxima entre esa fecha y la de la tabla normativa. Vencido, **Vigente** | Pantalla del RIT, «Registrar depósito» (RIT_FECHA_DEPOSITO y acuse) | RH |
| RH-RIT-ACT | Reglamento Interior de Trabajo | Toda la empresa | Actualiza el Reglamento Interior de Trabajo con la Comisión Mixta | Alerta «RIT modificado: pendiente de depósito» o «Disposiciones de bipedestación: modifique y deposite el RIT» (RIT 3.2), mientras la versión nueva no esté «Firmada» | Con la alerta de bipedestación: **Plazo normativo** con la fecha de la tabla normativa de las disposiciones (DOF 03/12/2026; hoy 3/03/2027, la misma de la alerta del RIT). En otro caso: **Sin plazo** (el RIT debe reflejar horarios, lugares y días de pago y demás contenido del art. 423, LFT) | Pantalla del RIT, «Nueva versión» | RH |
| RH-RIT-DIF-{centro} | Reglamento Interior de Trabajo | Centro | Fija y reparte el Reglamento Interior de Trabajo vigente | Versión depositada sin fila de fijación del centro en FR-2 (FIJACION_*), o con personas activas del centro sin FR-1 de esa versión (alerta «Constancias FR-1 pendientes») | **Vigente** desde RIT_FECHA_DEPOSITO (art. 425, LFT: imprimirse, repartirse y fijarse; la ley no fija plazo) | FR-2 del centro, o lista de FR-1 pendientes del centro | RH |
| RH-CONT-{centro} | Contratación | Centro | Firma los contratos individuales de trabajo pendientes | Personas activas del centro con CONTRATO_FIRMADO = No, salvo las que el paquete no genera porque les aplica un contrato colectivo | **Vigente** (arts. 24 y 26, LFT: la falta del escrito se imputa a la Empresa) | Paquete de contratación, filtro «Sin firmar» del centro | RH |
| RH-PTU-COM | PTU | Toda la empresa | Integra la Comisión para la participación de utilidades | Ejercicio de PTU abierto sin D-03 firmado de una Comisión en funciones | **Vigente** (art. 125, fr. I, LFT; la ley no fija plazo, pero sin Comisión no se formula el proyecto) | Pantalla «Comisión» del kit de PTU (fase 0) | RH |
| RH-PTU-ENT-{ejercicio} | PTU | Toda la empresa | Entrega a las personas trabajadoras la copia de la declaración anual | Ejercicio con FECHA_PRESENTACION capturada y sin D-05 | **Plazo normativo:** FECHA_PRESENTACION + 10 días (art. 121, fr. I, LFT; el kit los cuenta como hábiles, art. 9 del Reglamento de los arts. 121 y 122). Vencido, **Vigente** | Ejercicio de PTU, D-04 y D-05 | RH |
| RH-PTU-PROY-{ejercicio} | PTU | Toda la empresa | Formula y fija el proyecto de reparto de utilidades | Ejercicio sin D-07 y D-08 firmados a FECHA_PUBLICACION | **Plazo interno:** FECHA_PUBLICACION (FECHA_LIMITE_PAGO menos 45 días hábiles; criterio preventivo del kit, 3). Pasada FECHA_LIMITE_PAGO, **Vigente** | Ejercicio de PTU, D-07 y D-08 | RH |
| RH-REPSE-REN | REPSE | Toda la empresa | Renueva el registro REPSE de la Empresa | Solo **sin** Axia REPSE contratada (LINEA_ESTADO): desde que abre la ventana de renovación (día 1 del tercer mes anterior al mes de REPSE_VIGENCIA; primera alerta del módulo R), o vencida | **Plazo normativo:** cierre de la ventana, último día del mes anterior al mes de REPSE_VIGENCIA (disposiciones del registro, Décimo Sexto, DOF 21/02/2024; verificado por Axia REPSE, corte F1). Cerrada la ventana, **Vigente**: solo procede una nueva inscripción | Perfil de la empresa, datos REPSE | RH |
| RH-CGA-{centro} | Antigüedades | Centro | Formula y publica el cuadro general de antigüedades | Centro con personas activas y sin CGA-2 firmado y publicado (CGA_FECHA_PUBLICACION). La actualización de cada año no entra: es periodicidad interna y tiene su propia alerta | **Vigente** (art. 158, LFT; la ley no fija plazo) | Pantalla del cuadro general de antigüedades (`cuadro-general-de-antiguedades.md`, 2) | RH |

- **Salida:** cada fila sale como «Cumplida» solo con el acto que la regulariza: acuse de depósito, versión firmada, FR-2 del centro y ninguna FR-1 pendiente, contratos firmados, D-03, D-05, D-07 y D-08 firmados, CGA-2 firmado y publicado, o REPSE_VIGENCIA renovada. Sale como «No aplica», con motivo y fecha en la bitácora, cuando la obligación deja de aplicar: centro dado de baja, ejercicio sin obligación de reparto (módulo C del dictamen, excepción legal) o Axia REPSE contratada (en ese caso, RH-REPSE-REN sale y entra la fila de Axia REPSE).
- **Texto de la advertencia:** el de la sección 3 de la especificación del plan, según el tipo de referencia. Para RH-PTU-PROY, antes de FECHA_LIMITE_PAGO, el de «Plazo interno».
- **Responsables:** RH; si la Empresa no tiene perfil RH, el Administrador de la Empresa (regla general del plan).
- **Las cifras y las fechas no se fijan aquí:** el plazo de las disposiciones de bipedestación y el de depósito salen de la tabla normativa o de la regla de su módulo, y el plan solo los compara con el mes elegido.

## 3. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| PAC_ID de Axia RH (RH-RIT-DEP-{versión}, RH-RIT-ACT, RH-RIT-DIF-{centro}, RH-CONT-{centro}, RH-PTU-COM, RH-PTU-ENT-{ejercicio}, RH-PTU-PROY-{ejercicio}, RH-REPSE-REN, RH-CGA-{centro}) | Sistema (contrato del plan anual) | Texto estable | Único por empresa | Filas de Axia RH en el plan anual |

No hay variables nuevas: las filas leen variables que ya existen en el RIT, el paquete, el kit de PTU, el módulo R y el cuadro general de antigüedades.
