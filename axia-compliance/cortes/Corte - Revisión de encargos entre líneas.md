# Corte — Revisión de encargos entre líneas

Hilo «Revisar encargos pendientes entre líneas» · Corte 2 · 27/12/2026 · Sustituye al corte 1 del mismo día (PR 219; commit d57658e). Ningún texto impreso cambia.

**Encargos del usuario (27/12/2026):** «Cuando termines de armar el catalogo revisa los encargos, tanto los que nosotros tenemos pendientes como los que otras líneas tienen pendientes de nosotros» y, más tarde, «revisa tus encargos».

**Qué se revisó:** los archivos de encargos de las cinco líneas en `main` al 27/12/2026 (commit 2ebb1e1), la columna Estado de cada respuesta y las especificaciones que cita.

---

## I. Resumen

| | Corte 1 | Corte 2 |
|---|---|---|
| Recibidos sin atender | 0 de 50 | 0 de 54: llegaron cuatro y se atendieron (V) |
| Enviados sin respuesta | 49, más PL-64 | 0 de esos 50. Nuevos: RH-58 y PL-65 |
| Asuntos detenidos | 6 | 0 (III) |

## II. Lo que nosotros pedimos: atendido

| Línea | Cuáles | Dónde quedó |
|---|---|---|
| Axia Plataforma (17) | PL-47, PL-48 y PL-50 a PL-64 | Diccionario v1.39; usuarios v1.23; reglas v1.16; notificaciones v1.12; bitácora v1.13; plan anual v1.9; entrevista v1.6; prompt maestro (PR 220) |
| Axia RH (15) | RH-42 a RH-54, RH-56 y RH-57 | RIT v3.1 y v3.2; módulo 5 v1.9; módulo 9 v1.10; permisos v2.4; paquete, cambio 48 (PR 223 y 224) |
| Axia CYA (10) | CYA-29 a CYA-35, CYA-37, CYA-38 y CYA-40 | Catálogo POLCAP v1.7 (PR 225) |
| Axia NOMs (8) | Tres avisos del 25 y 26/12 y cinco del 27/12/2026 | NOM-035 v1.5; NOM-017 v1.5; notas en NOM-019 y NOM-037 (PR 221) |

## III. Lo que estaba detenido

| # | Asunto | Cómo quedó |
|---|---|---|
| 1 | **Protección de quien denuncia:** la persona señalada podía ver el folio y la clave | Usuarios, 7.2 (9): se pregunta siempre «¿Los hechos te señalan a ti?». Con Sí, nunca ve la clave. También en el botón «Canalizar» de la comisión (NOM-019) |
| 2 | **Política de riesgos psicosociales** | NOM-035, 3.12: COMP-PO-035 se genera de su propio texto, con la condición que pedimos |
| 3 | **Teletrabajo sin Axia NOMs** | NOM-037, 3.5 bis, y usuarios, 13 |
| 4 | **Suspensión por falta leve con reincidencia** | RIT, 4.3: ya no pide la fecha del aviso al Comité. FD-1 y FD-3 ajustados con aprobación del usuario |
| 5 | **Entrega a personas de nuevo ingreso** | Paquete de contratación, cambio 48 |
| 6 | **Accesos nuevos** | Usuarios, 4, 7.2 (12, 14, 15, 17 y 22), 11 y 12 bis. **PL-51 c, confirmado:** la marca de conflicto cubre también a quien decide, da el visto bueno o revisa |

## IV. Respuestas que ajustan algo de esta línea

| Respuesta | Qué cambia aquí |
|---|---|
| Plataforma, PL-63 a: si Axia RH se suspende, el canal sigue atendiendo denuncias y folios | Catálogo v1.1, 6.1 |
| Plataforma y Axia RH, PL-55 c: la conservación fiscal cuenta desde la fecha más tardía entre el 30 de abril y la presentación de la declaración | Especificación de viáticos v1.3.1, 5.9. COMP-VT 11.2 no cambia: si la declaración se presentó antes del 30 de abril, el sistema guarda unas semanas más, nunca menos |
| NOMs y Plataforma, PL-59: el enlace del contratista sigue activo hasta CT_FIN | Especificación de COMP-CN v1.0.1, X1 resuelta |
| CYA-40: CP-1 y CP-2 no se repiten por COMP-CD v1.5 | Nada: es lo que se pidió |

**Cotejo de variables.** Las 739 variables COMPLIANCE_ de nuestros documentos y especificaciones se buscaron en el diccionario v1.39 y v1.40, por nombre, por sufijo o por familia de formato. Faltan cinco, todas de exámenes médicos: PL-65. No detiene.

## V. Los cuatro encargos recibidos

**Axia RH, respuesta a RH-42 a RH-57:**

1. **Cuadro único del RIT, 5.1.** Se cotejó fila por fila con el catálogo y con la regla de acuse de cada especificación. Coinciden las 18 filas en versión, quién firma, quién lee, constancia de negativa y transitorio quinto. Dos precisiones, en RH-58: el acuse de COMP-PF se mide también por apartado, y en COMP-PA faltan los apartados que piden firma nueva (3, 5 y 7). El aviso cuando cambie una fila queda como regla del catálogo, 6.1.
2. **Fecha de aviso al Comité.** COMP-IN, COMP-AE, COMP-II y COMP-RA no la citan. COMP-IN 5.1 ya dice que el reporte no es necesario en una falta leve con hechos claros. Se precisa la especificación de investigación v1.5.2, 9.1.
3. **Edad para conducir.** Especificación de vehículos v1.4.1: solo «18 años cumplidos», Sí/No.
4. **Persona detenida.** Misma especificación, 2.8: el evento se propone con el aviso, pero la suspensión surte efectos desde que la persona acredita la detención. Verificado en la LFT, art. 43, fr. II (Cámara de Diputados, última reforma DOF 14/05/2026). COMP-VH 7.2 no cambia: remite a la ley y dice que la ausencia no se registra de entrada como falta injustificada.

**Axia RH, textos del art. 18, el FD-1 y el FD-3.** Ningún documento ni especificación cita «laborado y registrado»; solo lo mencionan tres cortes y RH-45, que son historial. Los documentos que piden un modelo mínimo del RIT (2.3 o 2.5) funcionan con el 2.7.

**Axia NOMs, respuesta del 27/12/2026:**

1. **NOM035-PO.** El Anexo 1 de COMP-PO-035 v2.0 ya lleva la ley de datos personales y el aviso de privacidad de la evaluación. Sin cambio.
2. **Aviso antes de firmar la política de teletrabajo.** Se usa completo, con «La Empresa debe cumplirlas por su cuenta.» (catálogo v1.1, 6.1). Es un texto de pantalla.
3. **Medios que ofrece la política.** Catálogo v1.1, 3.2 y 6.1: mensaje escrito a Recursos Humanos; la violencia familiar, solo al contacto designado. También qué datos se piden para generarla.
4. NOM037-PT, 4.4: sin cambio.

**Axia Plataforma, conservación de COMP-VT y COMP-VC** (llegó el mismo día, PR 226): un solo cálculo, el cierre fiscal de Axia RH. Especificación de viáticos v1.3.1, 5.9. En el mismo cambio, Axia Plataforma registró PORTAL_MENSAJE_RH para los mensajes a Recursos Humanos de la política de teletrabajo; ya lo cita el catálogo, 6.1.

## VI. Pendientes de esta línea

- RH-58 y PL-65. No detienen nada.
- La política de ergonomía sigue en espera de la NOM-036-1 de Axia NOMs. No hay encargo que atender.

## VII. Impacto en el sistema

Sin variables ni condiciones nuevas, y sin cambio en textos impresos. PL-65 registra cinco que ya usa la especificación de exámenes médicos.

| Dato | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| «18 años cumplidos» (lo entrega Axia RH) | Alta | Sí/No, derivado | Sin fecha de nacimiento | V23 de vehículos |
| Cierre fiscal (regla de Axia RH) | Empresa, por ejercicio | Fecha calculada | La más tardía entre el 30 de abril, o el siguiente día hábil, y la presentación | Inicio de la conservación de COMP-VT y COMP-VC |
