# Segunda corrida de los módulos 1 a 5 — qué cargar

Preparado por Cerebro el 01/12/2026. Los módulos 1 a 5 ya se corrieron una vez en el software (primera corrida). Este archivo reúne lo que cambió a partir de las observaciones de esa corrida y de las decisiones posteriores. **Solo hay que aplicar estos cambios**; lo demás de cada especificación ya está cargado.

## 1. Qué cargar por módulo

| Módulo | Archivo | Versión para esta corrida | Qué aplicar |
| --- | --- | --- | --- |
| 1. Paquete de contratación | `paquete-de-contratacion-version-final.txt` y `paquete-de-contratacion-variables.md` | Corte del 01/12/2026 | Tabla «Cambios para la segunda corrida» al inicio del texto completo (6 cambios) y nota de Cerebro del 01/12/2026 del archivo de variables |
| 2. RIT | `rit.md` | 1.8 | Tabla «Cambios respecto de la versión 1.7» (5 cambios) |
| 3. PTU | `kit-de-ptu.md` | 1.3 | Cambios 8 a 20 de la tabla «Cambios respecto de las versiones 1.0 a 1.2» (carga de la declaración, fechas automáticas, actas solo de la Comisión, forma de pago por omisión, `PORCENTAJE_PTU` precargado, 45 variables calculadas) y la nota de Cerebro del 01/12/2026 |
| 4. Terminación | `modulo-4-terminacion.md` | 1.5 (sin cambios de texto) | Reglas de pantalla de la sección 2 y, al registrar la baja, el último registro de `PERSONA_CENTRO_HISTORIAL` (sección 3) |
| 5. Modificación de condiciones | `modulo-5-modificaciones.md` | 1.3 | Tabla «Cambios respecto de la versión 1.1» (14 cambios: retroalimentación de la primera corrida y revisión del registro del 30/11). Si ya se tomó la v1.2 de GitHub de esta mañana, se sustituye por la 1.3 |

## 2. Reglas de pantalla de todo el sistema (nuevas)

1. **Vista previa.** Todo documento tiene vista previa en pantalla antes de generarse, con marca de agua «BORRADOR» mientras falten datos o validaciones. En la primera corrida faltaba en el acta de integración de la CMRIT.
2. **Descargar todos.** Toda pantalla que lista varios documentos (alta, baja, RIT, expedientes, eventos) tiene, además del botón por documento, un botón «Descargar todos» que entrega un ZIP con un PDF por documento, nombrado con el documento, la persona y la fecha.
3. **Formato de moneda.** Todo campo de dinero se captura y se muestra como $1,000.00 (negativos -$1,000.00, solo donde se admiten). Salió del corrido del kit de PTU y aplica a todo el sistema.
4. **Solo se pregunta lo que el sistema no sabe.** Ninguna pantalla pide un dato que el sistema ya tiene o puede calcular; lo muestra precargado y, si procede, editable.

## 3. Datos que cambian (diccionario único v1.4, `base-comun/diccionario-variables.md`)

| Dato | Cambio |
| --- | --- |
| `CT_DOMICILIO` (alta) | Centro de adscripción en la Empresa. Obligatorio siempre, también con `REPSE_LUGAR_TIPO` = Cliente |
| `CLIENTE_INSTALACION_CENTRO` (catálogo de clientes REPSE, por instalación) | Nuevo; sustituye a `CLIENTE_INSTALACION_REG_PATRONAL`. Centro de adscripción que el alta propone para quien trabaja en esa instalación; RH puede cambiarlo |
| `PATRON_REG_PATRONAL` | Siempre del centro de adscripción |
| `PERSONA_CENTRO_HISTORIAL` (calculada) | Nueva: una fila por alta, cambio de centro, reasignación REPSE, reasignación temporal y baja, con fecha de efectos, centro de adscripción y lugar de prestación de origen y de destino, tipo y documento de origen |
| `PLANTILLA_NUM` y `CENTRO_PLANTILLA_NUM` (calculadas) | Conteo a una fecha: relación vigente, incluidas las suspendidas. El RIT cuenta por centro de adscripción; Axia NOMs, por lugar de prestación |
| `MOD_ORIGEN`, `MOD_SOLICITUD_FECHA`, `MOD_MOTIVO` (módulo 5) | Eliminadas. Nuevas: `MOD_READAPTACION` (casilla) y `MOD_LOTE_CATALOGO` (calculada) |
| `SINDICATO_REPRESENTANTE` (empresa) | Nueva, solo con `SINDICATO` = Sí; junto con `SINDICATO_NOMBRE`, se captura una vez en la empresa (el evento de PTU ya no los pide) |
| `AUTORIDAD_INSPECCION` (empresa) | **Se elimina de la pantalla de la empresa** (decisión del usuario, 01/12/2026): el kit de PTU (D-03) dice «Inspector del Trabajo competente» y el aviso de accidente INC-1 (módulo de permisos) dice «la Inspección del Trabajo competente», con texto fijo |
| `PORCENTAJE_PTU` (parámetros) | Se carga aprobado en 10 % (kit de PTU, Anexo B) |

No son de esta corrida, pero ya están decididas (registro, sección 2): empresas que existen en la plataforma sin Axia RH, acceso por producto contratado y `CLIENTE_AVISO_PROPIO` (Axia NOMs). Las designaciones NOM030-D1 a D3 de la especificación de firma electrónica tampoco son de esta corrida.

## 4. Casos de prueba de la segunda corrida

| # | Caso | Resultado esperado |
| --- | --- | --- |
| 1 | Alta REPSE con `REPSE_LUGAR_TIPO` = Cliente; se elige la instalación | El sistema propone el centro de adscripción de la instalación; la carátula imprime «Centro de trabajo» (centro de la Empresa) y «Lugar de prestación del servicio» (instalación); el registro patronal es el del centro de adscripción; el salario mínimo se valida con la zona de la instalación |
| 2 | La misma persona en el RIT | Cuenta en su centro de adscripción para el anexo de centros, FR-1 y FR-2; la validación 2.5 no la bloquea; se genera su FR-1 |
| 3 | Alta REPSE con Cliente sin centro de adscripción | Bloqueo: dato obligatorio resaltado |
| 4 | Acta de integración de la CMRIT | Tiene vista previa con marca de agua «BORRADOR» mientras falten datos |
| 5 | Pantalla del alta con el paquete generado | «Descargar todos» entrega un ZIP con todos los PDF del paquete |
| 6 | MOD-1 por cambio de puesto, persona sin incapacidad parcial | No se pregunta el origen ni aparece la casilla de readaptación; el antecedente II dice «Las partes acordaron los cambios que este convenio formaliza» |
| 7 | MOD-1 para una persona con `INCAPACIDAD_PARCIAL` = Sí | Aparece la casilla de readaptación; marcada, el antecedente II imprime el texto de readaptación y se activa la situación protegida |
| 8 | MOD-1 de cambio de centro de una persona REPSE con Cliente | El convenio imprime el centro de adscripción y el lugar de prestación; al quedar Vigente se agrega la fila a `PERSONA_CENTRO_HISTORIAL` |
| 9 | Aviso de privacidad (apartado 7) y art. 61 del RIT | Ya no dicen «dos años»; remiten a la norma sanitaria y al dictamen de aptitud |
| 10 | Baja de una persona (módulo 4) | Se agrega la última fila de `PERSONA_CENTRO_HISTORIAL` con `BAJA_FECHA` |
| 11 | PTU: carga de la declaración con el PDF y el acuse de la Empresa | El sistema lee RFC, ejercicio, tipo, fecha, número de operación y renta gravable; RH confirma; los archivos quedan como Anexos 1 y 2 de D-05 (caso 21 del kit) |
| 12 | PTU: PDF de otra empresa | Bloqueo por RFC distinto; no se guarda (caso 22) |
| 13 | Renta gravable capturada como 1500000 | Se muestra $1,500,000.00; con -250000, -$250,000.00 y RESULTADO = A (caso 23); el mismo formato en cualquier campo de dinero del sistema |
| 14 | PTU: D-07 con un solo integrante de la Empresa marcado | No permite generar el acta por falta de quórum (caso 25) |
| 15 | PTU: activa y ex trabajadora en el reparto | Transferencia para la activa; cheque en el domicilio de su centro para la ex trabajadora (caso 26) |
| 16 | PTU: D-03 con desacuerdo en el art. 8 | Imprime «Inspector del Trabajo competente»; la pantalla no pide AUTORIDAD_INSPECCION |
| 17 | Módulo 5: casos 15, 16, 19 y 20 de su sección 15 | Historial de centros, salario mínimo de la zona de la instalación, paso de la Empresa a un cliente solo con MOD-4 y regreso con la variante de MOD-2 |
