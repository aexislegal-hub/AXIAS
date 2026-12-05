# Segunda corrida de los módulos 6 a 11 — qué cargar

Preparado por Cerebro el 03/12/2026. Los módulos 6, 8, 9, 10 y 11 ya se corrieron una vez en el software (primera corrida). Este archivo reúne lo que cambió por las observaciones del usuario (registro, 4.15) y agrega dos piezas que no dependen de estos módulos: el RIT v1.9 (trabajo de pie) y el expediente completo de la persona. **Solo hay que aplicar estos cambios**; lo demás de cada especificación ya está cargado.

## 1. Qué cargar por módulo

| Módulo | Archivo | Versión | Qué aplicar |
| --- | --- | --- | --- |
| Menú de Axia RH | Esta sección 2 | — | Nuevo orden de pantallas |
| 3. PTU | `kit-de-ptu.md` | 1.3 | Nota de Cerebro del 03/12/2026: el registro y la validación del pago son la última fase de «Ejercicio PTU», con zona para soltar CFDI |
| 6 y 8. Validación de pagos y Fonacot | `modulos-6-y-8-pagos-fonacot.md` | 1.1 | Nota de Cerebro del 03/12/2026: el módulo 6 no tiene pantalla propia; zona para soltar CFDI; fila «Prima vacacional» en `PAGO_CLAVES_SAT`. Fonacot no cambia |
| 9. Análisis de jornada | `modulo-9-jornada-prenomina.md` | 1.1 | Nota de Cerebro del 03/12/2026: configuración del checador con archivo de ejemplo y etiquetas en lenguaje común |
| 10. Permisos y licencias | `permisos-y-licencias.md` | 1.9 | Notas de Cerebro del 01/12/2026 (INC-1 sin `AUTORIDAD_INSPECCION`) y del 03/12/2026 (pantalla compartida con vacaciones y zona de carga de evidencia) |
| 11. Vacaciones y aguinaldo | `vacaciones-y-aguinaldo.md` | 1.4 | Nota de Cerebro del 03/12/2026: Aguinaldo como pantalla propia; vacaciones dentro de «Vacaciones y permisos»; calendario tipo Google Calendar; zona de carga (CFDI de vacaciones y prima, y evidencia); ventana de preferencias corregida |
| 2. RIT | `rit.md` | 1.9 | Tabla «Cambios respecto de la versión 1.8» (7 cambios: art. 54 nuevo, Anexo D, validaciones, alertas de depósito y `RIT_MODELO_VERSION` / `RIT_BIPEDESTACION_DEPOSITADO`). Las disposiciones entran en vigor el 3 de marzo de 2027 |
| Expediente de la persona | Esta sección 3 | — | Botón «Expediente completo» y descarga |

## 2. Menú de Axia RH

| Antes | Ahora |
| --- | --- |
| PTU | **PTU**, con el registro y la validación del pago como última fase (tablero, zona para soltar CFDI, observadas, ex trabajadores, PTU no cobrada) |
| Permisos y Licencias · Vacaciones y Aguinaldo | **Vacaciones y permisos** (una pantalla, un calendario) y **Aguinaldo** (pantalla propia) |
| Pagos de PTU y Aguinaldo | **Se elimina.** Sus pantallas se reparten en PTU y Aguinaldo; la evidencia del finiquito se sigue capturando en el cierre de la baja |

Las demás tarjetas no cambian. Que «Firmas electrónicas» pase al panel general lo decide Axia Plataforma (encargo del 03/12/2026).

**Zona para soltar archivos.** Igual que la carga masiva de colaboradores: arrastrar varios archivos o un ZIP, resultado del cotejo en una tabla y botón para confirmar.

| Pantalla | Qué se suelta | Qué hace el sistema |
| --- | --- | --- |
| PTU | XML de CFDI de PTU | Cotejo del módulo 6 (4.3): RFC del emisor, CURP del receptor, clave 003, importe y UUID; estado «Pagada» |
| Aguinaldo | XML de CFDI de aguinaldo | Igual, con clave 002 |
| Cierre de la baja | XML del finiquito (uno o varios) | Cotejo por totales contra `TOTAL_NETO` (módulo 6, 4.3) |
| Vacaciones y permisos | XML de CFDI con vacaciones y prima vacacional; evidencia de eventos (certificados de incapacidad, actas, constancias, oficios) | Prima vacacional cotejada con `VAC_PRIMA_MONTO` y UUID guardado en el bloque; la evidencia se asigna al evento pendiente de la persona y cierra su plazo |

En todas: un XML de otro concepto no se rechaza, se ofrece asignarlo donde corresponde; resultados separados en asignados, sin persona, de otro concepto, duplicados y con diferencia.

## 3. Expediente completo de la persona (registro 4.15)

1. **Botón.** En la ficha del colaborador, junto a «Documentos de contratación», un botón «Expediente completo».
2. **Contenido.** Todos los documentos de la persona generados en Axia RH: contratación (contrato, anexos y kit), FR-1, modificaciones (MOD-1 a MOD-5, ACT-1), vacaciones y permisos (SP-1, LIC, INC, SUS, VAC-1 a VAC-3 y sus evidencias), PTU (D-14 y aviso D-11), aguinaldo y pagos (CFDI cargados), expedientes disciplinarios (FD-1 a FD-5), Fonacot (FON-1) y baja (convenio, recibo, constancias, acta de devolución). No incluye borradores.
3. **Orden.** Por año calendario de la fecha del documento, del más reciente al más antiguo; dentro de cada año, por tipo. Cada documento muestra fecha, estado (pendiente de firma, firmado), folio y acceso a su hoja de evidencias de firma. Si un documento tiene varias versiones, se muestra la vigente y las anteriores quedan en «Versiones anteriores».
4. **Descarga.** «Descargar expediente» entrega un ZIP con una carpeta por año, un PDF por documento (nombrado con tipo, persona y fecha), las hojas de evidencias y un índice en PDF (documento, fecha, estado, folio y huella corta). También se puede descargar un solo año.
5. **Datos sensibles.** Quien no está en `DATOS_SENSIBLES_ACCESO` ve D1 y D5 como «Suspensión» con sus fechas, sin documento ni evidencia, y esos archivos no entran a su descarga. El expediente clínico no forma parte del expediente laboral (art. 61 del RIT).
6. **Personas con baja.** El expediente sigue disponible durante el plazo de conservación de cada documento.
7. **Bitácora.** Cada descarga queda registrada (usuario, fecha y hora, alcance).
8. Quién puede abrirlo y descargarlo lo definen los perfiles de Axia Plataforma; mientras tanto, RH y consultoría.

## 4. Correcciones de la primera corrida

| # | Pantalla | Qué se vio | Corrección |
| --- | --- | --- | --- |
| 1 | Vacaciones, calendario anual | «Ventana de preferencias del 17 dic 2025 al 31 dic 2025», publicada el 03/12/2026 | La ventana se calcula para el año que se programa: los `VAC_PREFERENCIAS_DIAS` días anteriores a la siguiente ocurrencia de `MES_CALENDARIO_VACACIONES` a partir de hoy (en el ejemplo, del 17 al 31 de diciembre de 2026, para el calendario de 2027) |
| 2 | Ficha del colaborador | «Faltan 5 datos para generar su contrato: Horario, Horas por semana…» | Horario y horas por semana no se piden a la persona: salen de la jornada del puesto (`JORNADA_ID`, catálogo de jornadas; `HORAS_SEMANA` es calculada). Si el puesto no tiene jornada asignada, el aviso dice «El puesto [nombre] no tiene jornada asignada» con enlace al puesto. Los datos propios de la persona (contacto de emergencia) sí se siguen pidiendo |
| 3 | Dispositivos del checador | Se pedía escribir el encabezado de cada columna; etiquetas con «(2.1)», «(CHECADOR_ID)», «(PN-18 y PN-16)» | Configuración con archivo de ejemplo (nota de Cerebro del módulo 9) y etiquetas en lenguaje común |
| 4 | Vacaciones, calendario | Cuadrícula por área | Calendario tipo Google Calendar (nota de Cerebro de vacaciones): mes, semana y agenda; barras de color por persona; días de descanso obligatorio con su nombre; clic en un día o en una barra |

## 5. Datos que cambian (diccionario único v1.6)

| Dato | Cambio |
| --- | --- |
| `PUESTO_BIPEDESTACION`, `PUESTO_ASIENTO_EN_PUESTO` (organigrama) | Nuevos (v1.5): No · Estática · Dinámica, y Sí/No |
| `CENTRO_DESCANSO_BIPEDESTACION`, `CENTRO_DESCANSO_UBICACION` (catálogo de centros) | Nuevos (v1.5): lugar de descanso para quienes trabajan de pie |
| `MINUTOS_DESCANSO_BIPEDESTACION`, `HORAS_ENTRE_DESCANSOS_BIPEDESTACION` (empresa) | Validación nueva: ≥ 10 minutos; horas > 0 y ≤ 2.5 |
| `RIT_MODELO_VERSION`, `RIT_BIPEDESTACION_DEPOSITADO` (calculadas, RIT) | Nuevas; las lee Axia NOMs con `HAY_BIPEDESTACION` |
| Calendario de días inhábiles (tabla global) | Guarda el nombre de cada día de descanso obligatorio, que muestran los calendarios |
| `PAGO_CLAVES_SAT` (tabla global) | Fila nueva «Prima vacacional», 021, verificada por el usuario con el catálogo del SAT el 04/12/2026 |
| `CHECADOR_MAPEO` (empresa) | Se arma con el archivo de ejemplo; el contenido guardado no cambia |

## 6. No son de esta corrida

- Proveedores de correo y SMS para la firma electrónica: los define Axia Plataforma. Mientras no estén configurados, el aviso de «Firmas electrónicas» solo debe verlo el administrador de AEXIS (encargo a la plataforma).
- La ficha de cumplimiento de trabajo de pie: es de Axia NOMs.
- Los encargos de Axia NOMs del 02/12/2026 (NOM-019): se atienden después de esta corrida.

## 7. Casos de prueba

| # | Caso | Resultado esperado |
| --- | --- | --- |
| 1 | Menú de Axia RH | Aparecen PTU, Vacaciones y permisos, y Aguinaldo; no aparece «Pagos de PTU y Aguinaldo» |
| 2 | Aguinaldo: soltar un ZIP con 3 XML de aguinaldo correctos (caso 1 de la especificación de los módulos 6 y 8) | 3 obligaciones en «Pagada» con su UUID |
| 3 | PTU: soltar un XML de aguinaldo | No se rechaza: aparece en «de otro concepto» con la opción de asignarlo al aguinaldo |
| 4 | Vacaciones y permisos: soltar el CFDI de una persona con prima vacacional igual a `VAC_PRIMA_MONTO` | El UUID queda en su bloque de vacaciones y cesa la alerta de CFDI faltante |
| 5 | Mismo caso con prima $50.00 menor; tolerancia $1.00 | Aparece en «con diferencia»; RH decide; no se guarda en silencio |
| 6 | Vacaciones y permisos: soltar el certificado de incapacidad de una persona con C1 pendiente de evidencia | El sistema propone ese evento; al confirmar, se cierra su plazo de evidencia |
| 7 | Calendario | Vista mensual con barras por persona; el 16 de noviembre de 2026 marcado «Día de la Revolución»; el 2 de noviembre sin marca de descanso; clic en un día muestra quién falta y el cupo |
| 8 | Calendario con D1 de una persona, usuario sin acceso a datos sensibles | La barra dice «Suspensión» |
| 9 | Calendario anual publicado el 03/12/2026 con mes enero y 15 días | Ventana de preferencias del 17 al 31 de diciembre de 2026 |
| 10 | Checador: subir un archivo de ejemplo con columnas «No.», «Fecha/Hora», «Estado» | El sistema propone número de la persona, fecha y hora, y tipo de marca; RH confirma; la siguiente carga del mismo dispositivo no pregunta nada |
| 11 | Checador: archivo de ejemplo sin columna de fecha y hora identificable | No se guarda; el dato obligatorio queda resaltado para elegirlo a mano |
| 12 | Ficha del colaborador cuyo puesto no tiene jornada | El aviso dice que el puesto no tiene jornada y lleva al puesto; no pide horario a la persona |
| 13 | Expediente completo de una persona con documentos de 2025 y 2026 | Dos años, del más reciente al más antiguo; «Descargar expediente» entrega un ZIP con dos carpetas y el índice |
| 14 | Expediente de una persona con D1, descargado por un usuario sin acceso a datos sensibles | El índice muestra «Suspensión» con fechas; el SUS-1 y la evidencia no están en el ZIP |
| 15 | RIT: empresa con un puesto «Estática» sin asiento en el puesto y su centro con lugar de descanso | Se imprimen el numeral 1 del art. 11, el art. 54 y el Anexo D con esa fila |
| 16 | RIT: `HORAS_ENTRE_DESCANSOS_BIPEDESTACION` = 3 | Bloqueo (máximo 2.5) |
| 17 | RIT depositado con el modelo 1.8 y un puesto de pie | Alerta «Disposiciones de bipedestación: modifique y deposite el RIT»; `RIT_BIPEDESTACION_DEPOSITADO` = No |
| 18 | RIT sin ningún puesto de pie | No se imprimen el art. 54, el numeral 1 del art. 11 ni el Anexo D; los artículos se renumeran |
