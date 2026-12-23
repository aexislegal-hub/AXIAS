# Especificaciones para programación — Axia REPSE

Versión 1.7 de la base común y 1.8 de F2 (23/12/2026, C-19: cuerpo justificado, tablas a la izquierda); 1.7 de F4 (23/12/2026, C-18); 1.4 de F5 y F6; 1.3 de F1; 1.3 de F7 (22/12/2026, C-17); 1.2 de F3 (21/12/2026) · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final** (instrucciones del proyecto, sección 12). Las redacta el hilo a partir de las decisiones integradas por el Cerebro (registro, mapa y cortes de `axia-repse/`); el Cerebro las integra y, desde entonces, las mantiene.

**Nota de Cerebro (21/12/2026, C-4).** El modelo de contrato de la prestadora (CS-1) es ahora el contrato base del usuario, aprobado por él. F2 lo transcribe completo; F3 lo refleja en CC-1, y la base común, F1, F4, F5 y F6 ajustan sus remisiones a cláusulas y anexos. Las decisiones de cada función no cambian.

**Nota de Cerebro (21/12/2026, C-5).** El usuario eliminó el Anexo REPSE de la prestadora (CS-2): el contrato que impone un Cliente se carga y se revisa, sin anexo. Los textos de la contratante (CC-1 y CC-2) son de la segunda etapa (D1) y no se programan ni se revisan ahora.

**Nota de Cerebro (21/12/2026, C-7 a C-9).** Encargos de otras líneas atendidos: la asignación de personas a contratos se lee de Axia RH y se retira la captura provisional; las entregas al Cliente cumplen el aviso de privacidad (F4, 4.5); el autodiagnóstico adopta las mejoras del motor de Axia NOMs (F7, 1.1); la cláusula de seguridad para contratistas entra en los textos de la contratante (F3, 10; segunda etapa). No cambia ningún texto del contrato ni de los convenios de la prestadora.

**Nota de Cerebro (21/12/2026, C-10).** La cédula del SUA limitada se ofrece como entrega adicional al Cliente (F4, 4.5).

**Nota de Cerebro (21/12/2026, C-12).** Lo que ninguna ley exige y lleva datos de personas (lista del personal, cédula limitada) solo incluye a quien lo autorizó en el aviso de privacidad de Axia RH (F4, 4.5; F5, 8). La carpeta para la inspección del Cliente ya no lleva la cédula completa del SUA (F6, 6). El Anexo C de CS-1 suma un párrafo aprobado por el usuario (F2, 10.1).

**Nota de Cerebro (23/12/2026, C-18).** Ningún documento de esta línea lleva hoy diagrama ni documentos de referencia (base común, 0). F4 recoge las respuestas de Axia RH y Axia Plataforma sobre los archivos del ICSOE y del SISUB.

## Orden de lectura

1. `base-comun/contexto.md`, `base-comun/arquitectura-y-convenciones.md` y `base-comun/diccionario-variables.md` (sección 14: variables de Axia REPSE).
2. `00-base-comun-axia-repse.md`: lo que comparten todas las funciones (posiciones, responsables, notificaciones de autoridad, revisión mensual, lector de XML, tablas con vigencia, envíos, panel general, plan anual, calendario, conservación y dependencias).
3. La especificación de la función que se vaya a programar.
4. Para resolver dudas: `axia-repse/registro-de-decisiones.md` y el corte de la función (`axia-repse/cortes/`). **La especificación manda** sobre el registro, el mapa y los cortes en el detalle de programación; una contradicción se reporta a AEXIS.

## Índice

| Archivo | Función | Prioridad | Versión | Orden de programación | Depende de |
|---|---|---|---|---|---|
| `00-base-comun-axia-repse.md` | Base común de la línea | — | 1.7 | 1 | Axia Plataforma (usuarios, notificaciones, calendario, plan anual, conservación, firma) |
| `F1-registro.md` | F1. Registro REPSE de la Empresa prestadora | A | 1.3 | 2 | Axia RH (F1-1, F1-2: atendidos) |
| `F2-contratos.md` | F2. Contratos de servicios especializados (entidad única, dos posiciones; modelo y convenios de la prestadora) | A | 1.8 | 3 | F1; Axia RH (F2-9, F2-2, variables CLIENTE_: atendidos); catálogo de proveedores de F3 (sección 2) |
| `F4-obligaciones-periodicas.md` | F4. Carga mensual, ICSOE y SISUB (archivos de carga oficiales, 3.4), paquete por Cliente y mes de cobro | A | 1.7 | 4 | F2; Axia RH (ASIGNACION_CONTRATOS y datos del aviso de privacidad: atendidos); Axia Plataforma (F-4, F-5) |
| `F5-materialidad.md` | F5. Expediente por contrato y mes, dos posiciones | A | 1.4 | 5 | F2, F4 |
| `F6-inspecciones.md` | F6. Variantes del expediente, tablero de preparación, diligencias, carpetas | B | 1.4 | 6 | F1 a F5; Axia CYA, Axia RH (P11), Axia NOMs |
| `F3-contratante.md` | F3. Verificación de proveedores (posición de contratante; segunda etapa, D1) | A | 1.2 | 7 (el catálogo de proveedores, con F2) | F2, F5; Axia RH (PATRON_OBJETO_SOCIAL: atendido); Axia Compliance (cláusula de contratistas: atendido) |
| `F7-autodiagnostico.md` | F7. Autodiagnóstico público y gratuito (D6) | C | 1.3 | Independiente; reutiliza el motor de Axia NOMs | Axia Plataforma (AUTODIAG_PRODUCTO); Axia NOMs (enlaces) |

## Marcas

- **[DEPENDE …]**: la regla depende de otra línea, de una factibilidad técnica o de un pendiente de validación; la especificación dice qué se programa mientras tanto. Se programa como está y se revisa después.
- **Pendientes que no bloquean**: sección «Pendientes» de cada especificación.
- **Casos de prueba**: al final de cada especificación.

## Lo que estas especificaciones agregan a lo decidido (para la revisión final del usuario)

Ninguna cambia una decisión del registro. Estas precisiones llenan huecos que los cortes dejaron para la especificación:

| # | Precisión | Dónde |
|---|---|---|
| P-1 | *Nota de Cerebro (21/12/2026, C-4): sustituida.* El modelo de la prestadora (CS-1) es el contrato base del usuario adaptado, **aprobado el 21/12/2026** (versión 5, con sus correcciones; versión 6, con el párrafo final del Anexo C, C-12), con sus plazos (treinta días hábiles de aviso de terminación, 9.2 y 18.1; treinta días naturales de pago, 8.3; seis meses de no contratación, 15.2). CS-2 eliminado (C-5). Convenios de prórroga, modificatorio y de terminación aprobados el 21/12/2026 (C-6) | F2, 10 |
| P-2 | *Segunda etapa (D1): no se revisa ahora.* Modelo de contrato de la contratante (CC-1), desde el 21/12/2026 con la estructura de CS-1 y los ajustes a la posición de contratante (F3, 10.1), y Anexo REPSE del contratante (CC-2, cláusulas A1 a A13). Plazos contractuales nuevos: diez días hábiles para pagar lo retenido (CC-1, 6.4; A6), treinta días naturales de pago (CC-1, 8.3) y quince días naturales de aviso por incumplimiento (CC-1, 19.3) | F3, 10 |
| P-3 | *Segunda etapa (D1; C-13): no se revisa ahora; el encargo a Axia Plataforma reserva los nombres.* Variables nuevas REPSE_PROVEEDOR_DOMICILIO, REPSE_PROVEEDOR_REP_NOMBRE y REPSE_PROVEEDOR_REP_CARACTER, sin las cuales no se generan CC-1 ni CC-2 | F3, Impacto |
| P-4 | *Aprobada por el usuario el 21/12/2026 (C-11).* En posición Contratante, «Vigente» exige el Proveedor verificado al pasar a Vigente; después, la verificación pendiente del mes solo retiene el visto bueno, sin sacar al contrato de Vigente cada día 1 | F3, 3.2 y 4.2 |
| P-5 | *Aprobada por el usuario el 21/12/2026 (C-11).* Un contrato en Reforzado por causa calculada baja a Base el mes siguiente a que la causa desaparezca, salvo que la Empresa lo haya subido manualmente | F5, 2.3 |
| P-6 | *Aprobada por el usuario el 21/12/2026 (C-13).* Mientras no exista la firma con varios firmantes en la plataforma, los contratos, anexos, convenios y actas con dos firmantes van en papel con carga del escaneo (condición de Axia Plataforma del 19/12/2026); la e.firma por enlace de F2-10 queda para cuando exista | Base común, 7; F2, 7 |
| P-7 | *Aprobada por el usuario el 21/12/2026 (C-14).* Textos de los correos (aviso de renovación, aviso pactado de cancelación, paquete, solicitud de confirmación, solicitud de documentación al Proveedor) y de los modelos de evidencia EV-1 a EV-3 | F1, F2, F3, F4, F5 |
| P-8 | *Aprobada por el usuario el 21/12/2026 (C-14).* Textos de las secciones 1, 9 y 10 del informe del autodiagnóstico (pendiente VII.7 de su corte), cinco hallazgos y la nota «Por confirmar» (C-8) y nombres T1_MIN_PESOS y T1_MAX_PESOS | F7, 5 |
| P-9 | *Aprobada por el usuario el 21/12/2026 (C-14).* Textos cerrados de las alertas de Axia REPSE en el panel general (REPSE-PG-01 a 08) | Base común, 8 |
| P-10 | *Aprobada por el usuario el 21/12/2026 (C-11).* La recepción tácita del área usuaria se cuenta desde el último día del mes, como dice la cláusula A9 del Anexo del contratante | F5, 5.2 |

## Encargos que derivan de estas especificaciones (los escribe el Cerebro)

- **Axia Plataforma:** registrar en el diccionario REPSE_PROVEEDOR_DOMICILIO, REPSE_PROVEEDOR_REP_NOMBRE, REPSE_PROVEEDOR_REP_CARACTER, T1_MIN_PESOS y T1_MAX_PESOS; tipos de documento CS-1 a CS-5, CC-1, CC-2 y EV-1 a EV-3 con su forma de firma; filas C1 a C11 de conservación (base común, 11), que su especificación de bitácora y conservación espera recibir con estas especificaciones; tipos de evento del calendario y PAC_ID de la base común, 10.
- **Por C-4 (21/12/2026):** a Axia RH, siete variables de la Empresa y del Cliente; a Axia Plataforma, las diez de Axia REPSE, esas siete, los campos con nombre y la inserción de archivos en los anexos.
- **Por C-5 (21/12/2026):** a Axia Plataforma, retirar CS-2 de los tipos de documento y ajustar los valores de REPSE_CONTRATO_VIA.
- **Por C-6 (21/12/2026):** a Axia Plataforma, sumar CS-6 (convenio modificatorio) a los tipos de documento.
- **Por C-7 y C-8 (21/12/2026):** a Axia RH, dos datos y tres precisiones del aviso de privacidad; a Axia Plataforma, la asignación leída y el informe del autodiagnóstico en el servidor.
- Los encargos ya enviados a Axia RH, Axia NOMs, Axia Compliance, Axia CYA y Axia Plataforma siguen como están (base común, 12).
