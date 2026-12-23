# Corte: revisión final de los formatos de la investigación

Hilo «Revisar versión final de Comité e investigación» · 23/12/2026 · Corte 1, versión final · Estado: **aprobado por el usuario** el 23/12/2026 («aprobados»; PR 169); quedan definitivos COMP-AE v1.2, COMP-II v1.1 y COMP-RA v1.1.

**Encargo (23/12/2026):** seguir la revisión final del usuario con los tres formatos de COMP-IN: acta de entrevista, informe de investigación e informe anual de causas y mejoras.

## I. Diagnóstico

Los tres formatos son útiles y breves. Se aprobaron el 22/12/2026, antes de la versión definitiva de COMP-IN, y no cubrían todos los casos que ese procedimiento prevé: personas externas, relación terminada, ampliación y recomendaciones sobre la propia Dirección. Ninguna ley obliga a tenerlos con estos nombres; su valor es probatorio. El único punto que pide la ley es el medio de contacto en el aviso del acta.

## II. Cambios desde la última aprobación del usuario

- **COMP-AE (v1.1, aprobada el 23/12/2026):** ninguno.
- **COMP-II y COMP-RA (v1.0, aprobadas el 22/12/2026):** ninguno.

## III. Propuestas

| # | Formato | Problema | Cambio | Tipo |
|---|---|---|---|---|
| 1 | COMP-AE, 1 | Reserva sin excepción, contra COMP-IN 4.2 | Defenderse, asesorarse, denunciar o declarar | Error |
| 2 | COMP-AE, 1 | Al testigo externo se le dice que su declaración puede mostrarse; el 6 le deja decidirlo | Solo si lo acepta en el 6 | Error |
| 3 | COMP-AE, 1 | Habla de audiencia a la persona señalada externa, que no la tiene (COMP-IN 2.3) | Texto propio | Error |
| 4 | COMP-AE, aviso | No menciona el medio de contacto que sí dice el aviso integral | Se agrega; no se imprime el dato | Obligatorio (LFPDPPP, arts. 15, fr. II, y 16, fr. II) |
| 5 | COMP-AE, 5 | Pregunta a la persona señalada si confirmaría el acta | Solo a quien declara sobre otra persona | Recomendable |
| 6 | COMP-AE, 2 | La pregunta da por ciertos los hechos | Pregunta neutra, con «no le consta» | Recomendable |
| 7 | COMP-AE, cierre | Sin declaración libre ni salida para quien no puede leer o firmar | Se agregan; huella digital (LFT, art. 802) | Recomendable |
| 8 | COMP-AE, encabezado | Puesto a quien no trabaja en la Empresa; acompañante siempre | Relación con la Empresa; acompañante si lo hay | Recomendable |
| 9 | COMP-II, fecha límite, 3, 5 y cierre | Supone siempre audiencia y medida | Textos para cuando no procede una medida (COMP-IN 2.3 y 7.8) | Error |
| 10 | COMP-II | Sin texto para el informe complementario (COMP-IN 8.4) | A cuál complementa y qué se pidió | Error |
| 11 | COMP-II, investigó | «Sin conflicto de interés declarado» es ambiguo | «Que declaró no tener conflicto de interés» | Error de redacción |
| 12 | COMP-II, 1 | No pide pruebas a favor | «En contra y a favor» | Recomendable |
| 13 | COMP-II, 4 | La causa puede usarse en juicio contra la Empresa | Aclaración de su alcance | Estratégico |
| 14 | COMP-RA | Sin ejemplar para el órgano de administración (COMP-IN 14.6) | Ejemplar aparte, que la Dirección no ve | Error |
| 15 | COMP-RA, cierre | Niega tener datos de personas, pero pide responsables | Dice qué nombres lleva | Error |
| 16 | COMP-RA, 2 | El primer informe saldría con la tabla vacía | Texto propio | Error |
| 17 | COMP-RA, 1 | Imprime una instrucción de llenado | Explica las cifras | Recomendable |
| 18 | COMP-RA, 3 | Sin fecha para responder | Se imprime (COMP-IN 14.3) | Recomendable |

**Diagrama y referencias:** ninguno los lleva (carátula, 4.1).

## IV. Riesgo que permanece (propuesta 13)

COMP-IN 8.2 pide que el informe diga qué facilitó la falta. Si el informe se exhibe en un juicio, la otra parte puede alegar falta de capacitación o de supervisión para restar gravedad a la falta. La aclaración reduce el riesgo, no lo elimina. Alternativa: guardar la causa solo en el sistema, lo que exige cambiar el 8.2 de COMP-IN. Se recomienda conservarla con la aclaración.

## V. Escenarios revisados

Testigo externo que no firma, que no acepta que se muestre lo que declaró o que menciona su salud; persona que no puede leer; entrevista por videollamada; proveedor señalado; persona que renuncia durante la investigación; fecha límite vencida; persona sin identificar; ampliación; primer informe anual; año con menos de cinco casos; recomendación sobre la Dirección. Se comprobó que los tres formatos se leen bien en todas las combinaciones de sus condiciones: 48 el acta, 4 el informe y 8 el informe anual.

## VI. Verificación

Leídos el 23/12/2026 en los PDF de la Cámara de Diputados: LFPDPPP, arts. 7, 8, 15 y 16 (última reforma, DOF 14/11/2025), y LFT, art. 802. El reglamento de la LFPDPPP sigue sin cotejarse porque no consta su publicación.

## VII. Decisión del usuario (23/12/2026)

Aprobados los tres formatos; quedan definitivos. El informe conserva la causa, con la aclaración de la propuesta 13.

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_AE_CONTACTO | Evento (acta) | Correo o teléfono | Obligatoria con personas externas | Ninguno impreso |
| COMPLIANCE_AE_LEIDA | Evento (acta) | Sí/No | Con Sí, dos testigos (V12) | COMP-AE, cierre |
| COMPLIANCE_II_SIN_MEDIDA | Evento (informe), calculada | No, o una de cuatro causas | V29 | COMP-II, fecha límite, 3, 5 y cierre |
| COMPLIANCE_II_COMPLEMENTA | Evento (informe) | Folio | Solo con ampliación | COMP-II, encabezado |
| COMPLIANCE_RA_EJEMPLAR | Evento, calculada | Dirección · Órgano de administración | El segundo, si hay propuestas reservadas | COMP-RA, título, 1, 2 y firmas |

Reutilizadas con uso nuevo: COMPLIANCE_AE_CARACTER, COMPLIANCE_AE_ACOMPANANTE, COMPLIANCE_IN_AMPLIACION, COMPLIANCE_RA_PREVIA y COMPLIANCE_RA_FECHA_LIMITE.
