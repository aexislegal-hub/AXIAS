# Especificaciones para programación — Axia REPSE

Versión 1.0 de todas las especificaciones · 20/12/2026 · Hilo «Redactar especificaciones para programación» de Axia REPSE. **Aprobaciones del usuario provisionales hasta su revisión final** (instrucciones del proyecto, sección 12). Las redacta el hilo a partir de las decisiones integradas por el Cerebro (registro, mapa y cortes de `axia-repse/`); el Cerebro las integra y, desde entonces, las mantiene.

## Orden de lectura

1. `base-comun/contexto.md`, `base-comun/arquitectura-y-convenciones.md` y `base-comun/diccionario-variables.md` (sección 14: variables de Axia REPSE).
2. `00-base-comun-axia-repse.md`: lo que comparten todas las funciones (posiciones, responsables, notificaciones de autoridad, revisión mensual, lector de XML, tablas con vigencia, envíos, panel general, plan anual, calendario, conservación y dependencias).
3. La especificación de la función que se vaya a programar.
4. Para resolver dudas: `axia-repse/registro-de-decisiones.md` y el corte de la función (`axia-repse/cortes/`). **La especificación manda** sobre el registro, el mapa y los cortes en el detalle de programación; una contradicción se reporta a AEXIS.

## Índice

| Archivo | Función | Prioridad | Versión | Orden de programación | Depende de |
|---|---|---|---|---|---|
| `00-base-comun-axia-repse.md` | Base común de la línea | — | 1.0 | 1 | Axia Plataforma (usuarios, notificaciones, calendario, plan anual, conservación, firma) |
| `F1-registro.md` | F1. Registro REPSE de la Empresa prestadora | A | 1.0 | 2 | Axia RH (F1-1, F1-2) |
| `F2-contratos.md` | F2. Contratos de servicios especializados (entidad única, dos posiciones; modelo y Anexo REPSE de la prestadora) | A | 1.0 | 3 | F1; Axia RH (F2-9, F2-2, variables CLIENTE_); catálogo de proveedores de F3 (sección 2) |
| `F4-obligaciones-periodicas.md` | F4. Carga mensual, ICSOE y SISUB, paquete por Cliente y mes de cobro | A | 1.0 | 4 | F2; Axia RH (P2; mientras tanto, asignación provisional); Axia Plataforma (F-4, F-5) |
| `F5-materialidad.md` | F5. Expediente por contrato y mes, dos posiciones | A | 1.0 | 5 | F2, F4 |
| `F6-inspecciones.md` | F6. Variantes del expediente, tablero de preparación, diligencias, carpetas | B | 1.0 | 6 | F1 a F5; Axia CYA, Axia RH (P11), Axia NOMs |
| `F3-contratante.md` | F3. Verificación de proveedores (posición de contratante; segunda etapa, D1) | A | 1.0 | 7 (el catálogo de proveedores, con F2) | F2, F5; Axia RH (PATRON_OBJETO_SOCIAL); Axia Compliance (cláusula de contratistas) |
| `F7-autodiagnostico.md` | F7. Autodiagnóstico público y gratuito (D6) | C | 1.0 | Independiente; reutiliza el motor de Axia NOMs | Axia Plataforma (AUTODIAG_PRODUCTO); Axia NOMs (enlaces) |

## Marcas

- **[DEPENDE …]**: la regla depende de otra línea, de una factibilidad técnica o de un pendiente de validación; la especificación dice qué se programa mientras tanto. Se programa como está y se revisa después.
- **Pendientes que no bloquean**: sección «Pendientes» de cada especificación.
- **Casos de prueba**: al final de cada especificación.

## Lo que estas especificaciones agregan a lo decidido (para la revisión final del usuario)

Ninguna cambia una decisión del registro. Estas precisiones llenan huecos que los cortes dejaron para la especificación:

| # | Precisión | Dónde |
|---|---|---|
| P-1 | Texto completo del modelo de contrato de la prestadora (carátula, declaraciones y cláusulas 5, 7, 8, 13 a 18), Anexos A a D y convenios CS-3 a CS-5. Plazos contractuales nuevos: seis meses en la no contratación (14), treinta días naturales de pago (8) y quince días naturales de aviso por incumplimiento grave (16 e) | F2, 10 |
| P-2 | Texto completo del modelo de contrato de la contratante (CC-1) y del Anexo REPSE del contratante (CC-2, cláusulas A1 a A13). Plazos contractuales nuevos: diez días hábiles para pagar lo retenido (A6) y treinta días naturales de pago (14) | F3, 10 |
| P-3 | Variables nuevas REPSE_PROVEEDOR_DOMICILIO, REPSE_PROVEEDOR_REP_NOMBRE y REPSE_PROVEEDOR_REP_CARACTER, sin las cuales no se generan CC-1 ni CC-2 | F3, Impacto |
| P-4 | En posición Contratante, «Vigente» exige el Proveedor verificado al pasar a Vigente; después, la verificación pendiente del mes solo retiene el visto bueno, sin sacar al contrato de Vigente cada día 1 | F3, 3.2 y 4.2 |
| P-5 | Un contrato en Reforzado por causa calculada baja a Base el mes siguiente a que la causa desaparezca, salvo que la Empresa lo haya subido manualmente | F5, 2.3 |
| P-6 | Mientras no exista la firma con varios firmantes en la plataforma, los contratos, anexos, convenios y actas con dos firmantes van en papel con carga del escaneo (condición de Axia Plataforma del 19/12/2026); la e.firma por enlace de F2-10 queda para cuando exista | Base común, 7; F2, 7 |
| P-7 | Textos de los correos (aviso de renovación, aviso pactado de cancelación, paquete, solicitud de confirmación, solicitud de documentación al Proveedor) y de los modelos de evidencia EV-1 a EV-3 | F1, F2, F3, F4, F5 |
| P-8 | Textos de las secciones 1, 9 y 10 del informe del autodiagnóstico (pendiente VII.7 de su corte) y nombres T1_MIN_PESOS y T1_MAX_PESOS | F7, 5 |
| P-9 | Textos cerrados de las alertas de Axia REPSE en el panel general (REPSE-PG-01 a 08) | Base común, 8 |
| P-10 | La recepción tácita del área usuaria se cuenta desde el último día del mes, como dice la cláusula A9 del Anexo del contratante | F5, 5.2 |

## Encargos que derivan de estas especificaciones (los escribe el Cerebro)

- **Axia Plataforma:** registrar en el diccionario REPSE_PROVEEDOR_DOMICILIO, REPSE_PROVEEDOR_REP_NOMBRE, REPSE_PROVEEDOR_REP_CARACTER, T1_MIN_PESOS y T1_MAX_PESOS; tipos de documento CS-1 a CS-5, CC-1, CC-2 y EV-1 a EV-3 con su forma de firma; filas C1 a C11 de conservación (base común, 11), que su especificación de bitácora y conservación espera recibir con estas especificaciones; tipos de evento del calendario y PAC_ID de la base común, 10.
- Los encargos ya enviados a Axia RH, Axia NOMs, Axia Compliance, Axia CYA y Axia Plataforma siguen como están (base común, 12).
