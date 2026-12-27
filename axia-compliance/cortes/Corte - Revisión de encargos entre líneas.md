# Corte — Revisión de encargos entre líneas

Hilo «Revisar encargos pendientes entre líneas» · Corte 1 · 27/12/2026 · Ningún texto impreso cambia.

**Encargo del usuario (27/12/2026):** «Cuando termines de armar el catalogo revisa los encargos, tanto los que nosotros tenemos pendientes como los que otras líneas tienen pendientes de nosotros».

**Qué se revisó:** los archivos de encargos de las cinco líneas en `main` al 27/12/2026 (commit 35633da), los pedidos de vuelta escritos en la columna Estado, y los mapas y registros de las otras líneas.

---

## I. Lo que otras líneas nos pidieron: nada pendiente

| Línea | Encargos | Pendientes |
|---|---|---|
| Axia RH | 19 | 0 |
| Axia NOMs | 13 | 0 |
| Axia Plataforma | 11 | 0 |
| Axia CYA | 6 | 0 |
| Axia REPSE | 1 | 0 |
| **Total** | **50** | **0** |

- Se cotejó contra los modelos y las especificaciones una muestra de 17 puntos, no los 50. Los 17 están aplicados.
- **Un pendiente fuera de los archivos de encargos:** el mapa de Axia Plataforma (tabla de pendientes, fila 6) espera que esta línea confirme sus preguntas de la entrevista inicial. Son las ocho del catálogo, 2.2. Se confirma en PL-64 (b).

## II. Lo que nosotros pedimos: 49 sin respuesta

Todos se escribieron entre el 25 y el 27/12/2026. Lo último que las otras líneas atendieron es PL-49.

| Línea | Pendientes | Cuáles |
|---|---|---|
| Axia Plataforma | 16 | PL-47, PL-48 y PL-50 a PL-63 |
| Axia RH | 15 | RH-42 a RH-54, RH-56 y RH-57 (RH-55 no existe) |
| Axia CYA | 10 | CYA-29 a CYA-35, CYA-37, CYA-38 y CYA-40 (CYA-36 y CYA-39 no existen) |
| Axia NOMs | 8 | Tres avisos del 25 y 26/12 y cinco del 27/12/2026 |
| Axia REPSE | 0 | — |

**Vigencia.** Los 49 siguen vigentes: ninguno quedó sustituido ni choca con una decisión posterior, tampoco con CP1. Algunos conviene atenderlos juntos:

- PL-58 con PL-60: la especificación que anunciaba PL-58 (e) ya existe.
- PL-56 (b) con PL-62 (a): la misma pregunta; el segundo la extiende a toda empresa con el canal.
- RH-53 con RH-54, y su parte del registro de políticas con RH-57 (a).
- Los dos encargos a Axia NOMs sobre riesgos psicosociales del 27/12/2026.
- El tipo «Constancia de negativa» en los acuses: PL-47, PL-48, PL-50 a PL-57, PL-60 y PL-63 (g).

## III. Los que detienen algo

Criterio: el prompt maestro ordena dejar sin programar todo punto en que dos especificaciones choquen, y en accesos, firma, bitácora y conservación manda Axia Plataforma. Una variable que falta en el diccionario **no** detiene: se usa el nombre de la especificación.

| # | Qué se detiene | Por qué | Encargos |
|---|---|---|---|
| 1 | **Protección de quien denuncia.** Quien recibe una denuncia en su contra y la registra puede ver el folio y la clave | Usuarios, 7.2 (9), muestra los dos a quien captura cuando la persona no quiere identificarse; falta la pregunta «¿Los hechos te señalan a ti?» | PL-56 (b), PL-62 (a); Axia NOMs, canal y protocolo (b) |
| 2 | **Política de riesgos psicosociales (COMP-PO-035)** | La NOM-035, 3.12, todavía la arma con NOM035-PO y tres apartados sustituidos; la v2.0 tiene texto propio | PL-58, PL-60; Axia NOMs, los dos de riesgos psicosociales |
| 3 | **Política de teletrabajo sin Axia NOMs** (CP2) | Hoy solo la genera Axia NOMs | PL-63 (e); Axia NOMs, teletrabajo |
| 4 | **Suspensión por falta leve con reincidencia** | El RIT, 4.3, exige la fecha del aviso al Comité, que en estos casos ya no existe | RH-44 (a) |
| 5 | **Entrega a personas de nuevo ingreso** | La lista del paquete de bienvenida no nombra la política de registro de jornada, el documento del Comité ni la de riesgos psicosociales | RH-57 (c), RH-53 (a) |
| 6 | **Accesos nuevos** de los textos definitivos: tercera persona que firma el acta, persona de guardia, persona externa que ordena una revisión, marca de conflicto ampliada | Los concede Axia Plataforma; en PL-51 (c) se le pide confirmar | PL-47 (e), PL-48 (c) y (d), PL-51 (c), PL-52 (b), PL-60 (d) y (e), PL-62 (b) |

**No detienen:**

- **La negativa a firmar en Axia RH** (RH-42, RH-43 y RH-45 a RH-52). El RIT, sección 5, ya la acepta cuando la regla de la política la admite, y las nuestras la admiten. Falta el resto de cada encargo: conductas, asistencia y nómina.
- **Axia CYA.** Las versiones nuevas de los cursos se piden solas al cambiar los apartados. Lo más urgente es corregir tres respuestas: la 6 de EM-2 (CYA-29) y la 7 y la 9 de VH-1 (CYA-35).
- **Los tres avisos a Axia NOMs** del 25 y 26/12/2026.

**Orden sugerido:** Axia Plataforma, Axia NOMs, Axia RH y Axia CYA.

## IV. Hallazgo: tres especificaciones que el programador no cargaría

El prompt maestro de Axia Plataforma (23/12/2026) lista los archivos de cada paquete. Es anterior a tres documentos y no los nombra: la especificación de COMP-PO-035, la de COMP-CN y el catálogo de políticas por cliente. Las versiones atrasadas de los demás no son problema, porque ordena usar la de `main`. Lo que no está en la lista, en cambio, puede quedarse sin programar. **Encargo PL-64.**

## V. Pendientes de esta línea

- Se cierran en el registro, sección 5: encargos recibidos; texto justificado (PL-45, atendido el 25/12/2026); diagrama y referencias, en nuestros documentos y en las demás líneas; y la frase corregida de las instrucciones del proyecto, que ya está puesta.
- La política de ergonomía sigue en espera de la NOM-036-1 de Axia NOMs. No hay encargo que atender.

## VI. Impacto en el sistema

Sin variables ni condiciones nuevas. Encargo nuevo: PL-64.
