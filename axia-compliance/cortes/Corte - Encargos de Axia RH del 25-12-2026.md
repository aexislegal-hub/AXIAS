# Corte — Encargos de Axia RH del 25/12/2026

Cerebro de Axia Compliance, desde el hilo «Atender encargos nuevos de Axia RH» · Corte 1 · 25/12/2026 · Estado: aplicado. Los encargos llegan aprobados y ninguno contradice una decisión de esta línea. **Solo un texto impreso cambia: COMP-IN 5.1 (ED2, b), con dos frases aprobadas por el usuario el 25/12/2026 (PR 201).**

**Encargos que se atienden** (`axia-rh/encargos-para-axia-compliance.md`): «Respuesta a RH-41», «RIT, arts. 79 y 80: faltas leves con reincidencia» y «COMP-HJ: el 40 % se mide por horas».

**Fuentes leídas (main, 25/12/2026, commit f560fe8):** RIT v3.0 (arts. 79 a 83; 4.2, 4.4, 4.9, 5 y 10), módulo 9 v1.9 (3.1), variables del paquete de contratación (cambio 47) y diccionario v1.37. El art. 330-A de la LFT se cita como lo registraron Axia RH y Axia NOMs; no se volvió a cotejar. **Nomenclatura:** ED1 a ED3.

---

## I. ED1. Respuesta a RH-41

| Punto | Qué se hizo | Dónde (especificación de ética v1.6) |
|---|---|---|
| Firma o constancia de negativa | COMPLIANCE_CE_ACUSE y COMPLIANCE_AN_ACUSE guardan el tipo. Las dos cuentan como acuse, pero la constancia nunca se muestra como firma. Si la persona firma después, se guardan las dos y rige la primera fecha | 2.2, 5.1, CMP-IN-03 y 12.3 |
| Declaración inicial de intereses | La constancia también abre los 10 días hábiles. El texto de COMP-AN 6.2 a) ya decía «primer acuse» | 2.3 |
| Conducta 40 | RH indica si se omitió el inciso a) o el b) de COMP-AN 6.1 | 5.2 |
| Conducta 41: si la persona lo pidió | El dato ya existe desde COMP-RG v1.1 (COMPLIANCE_RG_SOLICITADO). Es obligatorio en todo regalo recibido y se entrega al expediente, junto con la fecha en que se recibió, para saber si se registró en plazo | 5.2 y 9.1 |

**Precisión que agrega esta línea.** Un regalo prohibido no genera falta si se registró y se devolvió o se entregó. Faltaba decir cuándo consta. Con «Entregado para donar» basta que Recursos Humanos confirme que lo recibió: la donación ya no depende de la persona, y sin esta regla una demora de Recursos Humanos podría dejarla expuesta a una sanción.

## II. ED2. Faltas leves con reincidencia

**Regla del RIT v3.0.** Si una falta leve amerita suspensión por reincidencia, el caso sigue desde el aviso de hechos, sin el reporte del art. 81.1.

**a) Especificación de investigación (corregida, v1.5).** La pregunta 5 de 2.2 mandaba esos casos a la ruta completa: reporte, aviso al Comité y a la Unidad de Atención, investigación e informe. Ahora siguen desde el FD-1, y no se pide el motivo por no tener informe.

**b) COMP-IN 5.1 (texto impreso, aprobado por el usuario el 25/12/2026).**

- **Problema.** COMP-IN 2.1 incluye estos casos en el procedimiento, y 5.1 dice sin excepción que «quien conozca los hechos los reporta de inmediato […] a Recursos Humanos y al Comité». Leídos juntos, exigen el reporte.
- **Riesgo.** La persona suspendida podría alegar que la Empresa se saltó un paso de su propio procedimiento, y a una jefatura se le podría reprochar un reporte que el Reglamento no le pide. El numeral 1.2 (si algo difiere, rige el Reglamento) atenúa el riesgo, pero no lo quita.
- **Texto que se agrega al final de 5.1:** «Este reporte no es necesario si se trata de una falta leve con hechos claros. Si Recursos Humanos confirma que por reincidencia amerita suspensión, el caso sigue desde el aviso de hechos (9.1), que se entrega dentro de los dos días naturales siguientes a esa confirmación.»
- **Carácter:** recomendable. El plazo de dos días es el mismo de 9.1 y es interno (15.1): rebasarlo no invalida la medida si se respeta la fecha límite.
- **Efecto:** COMP-IN v1.4; lectura nueva, sin firma. Cambia el apartado 5, así que el curso IN-2 se repite donde ya se haya dado con la v1.3.

**c) Lo demás se revisó y no exige el reporte en estos casos:** COMP-CI 2.1 a) y COMP-IN 8.3 b) coinciden con el RIT; COMP-CE 4.4 y COMP-ES lo piden solo en faltas graves o muy graves; COMP-VS 10.6 solo pide avisar a Recursos Humanos, que decide. Las preguntas del curso IN-2 tratan de una falta grave y no cambian.

## III. ED3. El 40 % de los días en casa se mide por horas

**Dónde estaba.** El «5.5» y la «V7» del encargo son de la especificación. El texto de COMP-HJ no cambia: 1.3 y 5.4 ya hablan del 40 % «del tiempo de la jornada».

**Qué se hizo (especificación v1.7).** Miden por horas la solicitud (V7), el tope del mes (5.5) y los días ocasionales (V13), con las horas de cada día y sin redondear. Se quitó el ajuste manual.

**Efecto que el encargo no mencionaba: los intercambios (2.6 y V18).** Se decía que no mueven el porcentaje, y por horas no siempre es cierto: cambiar un viernes de 4 horas en casa por un jueves de 9 suma 5 horas. Ahora se validan contra el tope del mes. El texto de COMP-HJ 6.2 no cambia, porque 5.4 ya limita el total.

**Ejemplo.** Persona con 9 horas de lunes a jueves y 4 el viernes. Lunes y martes en casa son 40 % de los días, pero 45 % de las horas: es teletrabajo y se bloquea.

**Corrección de paso.** Los casos 14 y 15 contaban 20 días laborables en febrero de 2027. Son 19: el lunes 1 es descanso obligatorio.

## IV. Encargos que salen

- **Axia RH:** RH-44. **Axia Plataforma:** PL-49. Los números RH-42, RH-43, PL-47 y PL-48 los usan los hilos de COMP-EM y COMP-TI.
- **Axia NOMs y Axia CYA:** ninguno. NOM037_TELETRABAJO_DE_HECHO ya se mide por horas.

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| COMPLIANCE_CE_ACUSE y COMPLIANCE_AN_ACUSE (se amplían) | Evento, por persona y versión | Se agrega tipo: Firma · Constancia de negativa | La constancia exige dos testigos y archivo | Ninguno impreso; plazo de COMP-DI inicial, conductas 21 y 41 y CMP-IN-03 |
| COMPLIANCE_RG_SOLICITADO (sin cambio de nombre ni tipo) | Evento, por registro | Sí/No | Obligatoria con trámite «Recibido» | COMP-RG; «Registrado de buena fe» |
| PORC_TIEMPO_DOMICILIO (la define Axia RH) | Alta, calculada | Porcentaje por horas, sin ajuste manual | > 40 bloquea la solicitud (V7) | TXT-HJ-TELETRABAJO |

**No se crea ninguna variable.**
