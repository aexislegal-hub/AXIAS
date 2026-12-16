# AXIA REPSE — Mapa

Creado el 15/12/2026 por el Cerebro de Axia Plataforma, a petición del usuario. **Desde que exista el Cerebro de Axia REPSE, lo escribe solo él.**

Actualizado: 16/12/2026 (Cerebro de Axia REPSE: D1, D6 y D7 resueltas, D3 acotada y contradicción C1 resuelta; Protocolo de Inspección cargado).

Prioridad: **A** = sin esto la Empresa queda expuesta en una inspección o una revisión · **B** = necesario para el producto mínimo · **C** = puede esperar.

---

## 1. Funciones de la línea (propuesta inicial, por confirmar)

Cliente objetivo (D1): la prestadora. F3 y la parte de contratante de F4 y F5 pasan a una segunda etapa.

| # | Función | Qué cubre | Prioridad |
|---|---|---|---|
| F1 | Registro REPSE de la Empresa prestadora | Folio, vigencia, actividades registradas, renovación, actualizaciones y cancelación; alertas y efectos en el módulo R de Axia RH | A |
| F2 | Contratos de servicios especializados | Modelo de contrato y sus anexos (contenido mínimo legal, actividades amparadas, número aproximado de personas, entregables, obligaciones de documentación y de seguridad) | A |
| F3 | Verificación de proveedores (contratante; segunda etapa, D1) | Catálogo único de proveedores, que lee la NOM-017 (D7); alta del proveedor, verificación del registro y de las actividades frente al servicio, revisión periódica y efectos de un registro vencido o cancelado | A |
| F4 | Obligaciones periódicas | Lo que debe hacer o recabar cada parte por periodo: informes ante el IMSS y el INFONAVIT, documentación para deducir y acreditar, vigencia del registro; en el plan anual y el calendario de la plataforma | A |
| F5 | Expediente de materialidad | Evidencia de que cada servicio existió y tiene razón de negocios, por contrato y periodo, proporcional al monto y al riesgo | A |
| F6 | Preparación para inspecciones y revisiones | Expediente exportable para la STPS, el IMSS, el INFONAVIT o el SAT; lo que revisan las inspecciones transversales | B |
| F7 | Autodiagnóstico | Producto público y gratuito, separado de la línea (D6). Diagnóstico de riesgos no evidentes, basado en el Protocolo de Inspección en Materia de Subcontratación (STPS, septiembre de 2025), como entrada de clientes | C |

## 2. Dependencias

- **Axia RH:** módulo R y sus variables (registro, sección 2); personas trabajadoras asignadas y su historial (PERSONA_CENTRO_HISTORIAL).
- **Axia NOMs:** instalaciones de clientes como lugar de trabajo.
- **Axia Compliance:** cláusula de contratistas (NOM-017).
- **Axia Plataforma:** plan anual, calendario, notificaciones, bitácora, conservación, expedientes, firma; entrega de documentación a los clientes de la prestadora (D3).

## 3. Decisiones pendientes del usuario

| # | Decisión | Opciones | Efecto |
|---|---|---|---|
| D2 | **Frontera con el módulo R de Axia RH** | Propuesta: Axia RH conserva los documentos laborales individuales (contrato, declaraciones, oficio de asignación); Axia REPSE lleva el registro de la Empresa, los contratos de servicios, las obligaciones periódicas y la materialidad, y lee las variables REPSE_ de Axia RH | Evita duplicar datos y documentos |
| D3 | **Entrega de documentación de la prestadora a sus clientes** (replanteada el 16/12/2026: el proveedor no sube nada) | (a) La prestadora descarga el paquete por cliente y periodo y lo envía ella; (b) la plataforma lo envía por correo al contacto del cliente, con acuse en bitácora; (c) el cliente lo descarga con un enlace | Decisión 41 de Axia Plataforma; (b) y (c) requieren funciones de la plataforma |
| D4 | **Validación de documentos** | (a) Manual, por Consultoría o la Empresa, con bitácora; (b) automática donde sea técnicamente posible (padrón público, CFDI, opinión de cumplimiento) | (b) requiere confirmar factibilidad con el programador |
| D5 | **Consecuencia de un incumplimiento de la prestadora** (replanteada el 16/12/2026) | (a) Solo alerta; (b) alerta y bloqueo de los documentos que genera la plataforma (contrato de servicios, oficio de asignación) cuando el registro está vencido o la actividad no está registrada; (c) alerta y aviso a la dirección | Define si la línea bloquea documentos |
| D6 | **Autodiagnóstico** | (a) Dentro de la línea, como primera pantalla para prospectos; (b) producto aparte, gratuito | Define F7 |

Resueltas el 16/12/2026: **D1** (la prestadora), **D6** (autodiagnóstico público y gratuito), **D3** en parte (el proveedor no sube nada) y **D7**, catálogo único de proveedores en esta línea (registro, sección 3).

### 3.1 Contradicciones con otras líneas

| # | Contradicción | Solución | Estado |
|---|---|---|---|
| C1 | La NOM-017 de Axia NOMs (especificación y diagnóstico) dice que la verificación de fondo del contratista REPSE es de Axia Compliance y captura su folio (CT_REPSE_FOLIO); la D4 de Axia Compliance manda el expediente de subcontratación a esta línea. Riesgo de dos catálogos de proveedores | D7: catálogo único en esta línea, que la NOM-017 lee | Resuelta por el usuario el 16/12/2026; encargo a Axia NOMs |

## 4. Orden de trabajo sugerido

1. El Cerebro presenta D1 a D6 al usuario.
2. Hilo «Marco normativo y mapa de obligaciones»: verifica las fuentes de la sección 13 de las instrucciones (el Protocolo de Inspección ya está en `axia-repse/referencias/`; el acuerdo de simplificación de la STPS firmado el 29/05/2026 se lee en el SIDOF) y arma la matriz de obligaciones por posición (prestadora, contratante), periodicidad, autoridad, evidencia y consecuencia. De ella salen F1 a F5.
3. Hilos por función, desde la posición de la prestadora (D1): F1, F2, F4 y F5; después F6, y en segunda etapa la posición de contratante (F3).

## 5. Encargos

- **Para otras líneas:** `axia-repse/encargos-para-[línea].md`.
- **Enviados:** Axia NOMs, 16/12/2026 (D7, catálogo único de proveedores).
- **Recibidos:** en los archivos `encargos-para-axia-repse.md` de cada línea. Ninguno al 16/12/2026.
