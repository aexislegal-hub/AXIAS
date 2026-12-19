# Especificaciones para programación — Axia NOMs

La especificación manda sobre los documentos de diseño en el detalle. Los anexos contienen los textos que se programan literalmente.

| Archivo | Módulo | Versión | Estado |
|---|---|---|---|
| `NOM-035 - Especificación para programación.md` | NOM-035 | **v1.3** (18/12/2026; trae su tabla de cambios: instalaciones de clientes REPSE, AV-1 de la NOM-037, NOM035_PROGRAMA_ALCANCE, correo de NOM035_ENVIOS, N035-14 y evidencia común con Axia Compliance, ruta de entorno del canal como acción del programa). La v1.2 queda en el historial (commit d4065c4) | Aprobada (18/12/2026, provisional hasta la revisión final de la línea) |
| `NOM-030 - Especificación para programación.md` | NOM-030 (incluye matriz de obligaciones, motor de aplicabilidad y, desde la v1.2, matriz de exámenes médicos por NOM) | **v1.2** (18/12/2026; trae su tabla de cambios: NOM-017, NOM-037, instalaciones de clientes REPSE, MATRIZ_EXAMENES_NOM, ruta y pendientes). La v1.1 queda en el historial (commit d4065c4) | Aprobada (18/12/2026, provisional hasta la revisión final de la línea) |
| `NOM-019 - Especificación para programación.md` | NOM-019 | **v1.2** (18/12/2026; trae su tabla de cambios: representación de la Empresa sin justificación, NOM-017, NOM-037, instalaciones de clientes REPSE, corridas 4 y 5, CSH-11 y CSH-12, ruta y pendientes). La v1.1 queda en el historial (commit d4065c4) | Aprobada (18/12/2026, provisional hasta la revisión final de la línea) |
| `NOM-017 - Especificación para programación.md` | NOM-017 | **v1.2** (18/12/2026; reglas 12.5 b y c aprobadas el 19/12/2026; trae su tabla de cambios: autorización de descuento, corrida 4, DC-3 sin Axia CYA, catálogo único de proveedores de Axia REPSE, instalaciones de clientes). La v1.1 queda en el historial (commit d4065c4) | Aprobada (18 y 19/12/2026, provisional hasta la revisión final de la línea) |
| `NOM-037 - Especificación para programación.md` | NOM-037 | **v1.1** (18/12/2026; trae su tabla de cambios: corrida 5, instalaciones de clientes REPSE, fila N037-21, días del módulo 9 por tipo). La v1.0 queda en el historial (commit d4065c4) | Aprobada (18/12/2026, provisional hasta la revisión final de la línea) |

**Interfaces.** `interfaz-con-axia-cya.md` (v1.4, 09/12/2026): matriz de capacitación de las NOM con identificador estable (MATRIZ_CAPACITACION_NOM), datos sin nombres para la DNC y evidencia de la DNC de la NOM-035.

**Corridas.** `corrida-4-axia-noms.md` (07/12/2026; el 08/12/2026 se le agregaron la NOM-035 v1.2 y la NOM-037 v1.0): se corre después de la corrida 4 de Axia Plataforma y junto con la de Axia RH; trae la NOM-017 v1.1, la interfaz con Axia CYA v1.2 y los ajustes por las observaciones del 07/12/2026 (NOM-035, NOM-030 y NOM-019); pide cargar antes la corrida 2 si no se cargó. `corrida-2-experiencia-de-axia-noms.md` (06/12/2026): ancho completo, un paso por pantalla, jerarquía de botones, configuración dividida y como preguntas, NOM-019 sin justificación de la representación de la Empresa; se programa sobre la corrida 1. `corrida-1-experiencia-de-axia-noms.md` (05/12/2026): observaciones del usuario a la primera corrida de la NOM-030, la NOM-019 y la NOM-035 (tablero de control con gráfica y bandeja, acceso guiado por NOM). **Se programa antes de seguir con las funciones de cada NOM** y rige sobre la forma de las pantallas de las especificaciones; en el fondo rige cada especificación.

Anexos de textos: `anexos/nom-035/`, `anexos/nom-030/`, `anexos/nom-019/`, `anexos/nom-017/` y `anexos/nom-037/` (cada carpeta trae su lista y su estado).

**Autodiagnóstico NOMs.** No tiene especificación para programación todavía. Sus pantallas, informe y aviso de privacidad del prospecto (aprobados el 19/12/2026, provisional) están en `axia-noms/autodiagnostico/`; el banco de preguntas v1.1 vive en la hoja del proyecto (registro, 3.5).

Los archivos conservan el nombre de su documento del proyecto. Una versión nueva sustituye a la anterior en el mismo archivo; la versión vigente se anota aquí y la anterior queda en el historial del repositorio, con el commit indicado.
