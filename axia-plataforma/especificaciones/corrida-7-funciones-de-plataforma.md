# Corrida 7 — funciones de Axia Plataforma: qué cargar

Preparado por el Cerebro de Axia Plataforma el 19/12/2026. Reúne los encargos que las líneas dejaron a la plataforma del 15 al 19/12/2026 (42 por la mañana y 4 por la tarde).

**Todavía no se corre.** Falta el reporte de la corrida 6. Cuando llegue, sus respuestas se agregan en la sección 0 y se prepara el prompt.

---

## 0. Respuestas al reporte de la corrida 6

Pendiente.

---

## 1. Qué cargar

| # | Archivo | Versión | Qué aplicar |
|---|---|---|---|
| 1 | `base-comun/diccionario-variables.md` | 1.27 | Cambios de la v1.25 a la v1.27; en la v1.27, REP_CORREO, las variables del RIT y del módulo 9, la regla de PLANTILLA_CENTRO_ADSCRIPCION y los eventos de Compliance hacia CYA. Desde la v1.25: Axia REPSE (14), Axia Compliance (13.1 a 13.8), Axia NOMs (15), POLCAP_ de Axia CYA (12.1), contador por correo y piezas de la plataforma (11), TELETRABAJO_EMPRESA y PLANTILLA_CENTRO_ADSCRIPCION (6) |
| 2 | `axia-plataforma/especificaciones/usuarios-y-perfiles.md` | 1.13 | Aviso al representante legal con REP_CORREO y REP_CELULAR (8.7); Línea Axia REPSE (5 y 13); permiso «Integridad» (2.4); funciones del Comité y de TI (4); subcomité: instalación en 2 días hábiles, padrón insuficiente y cliente sin RIT (7.2, 12 y 14); aclaraciones del Comité (7.2, 16); marca de conflicto con la jefatura (7.2, 17); contador (10); externos (11) |
| 3 | `axia-plataforma/especificaciones/notificaciones.md` | 1.4 | Días inhábiles por autoridad y recorrido (7.2); correos a personas sin usuario (8.5); integración (10) |
| 4 | `axia-plataforma/especificaciones/calendario-comun.md` | 1.1 | Capas de días inhábiles por autoridad; tipos de evento de Axia REPSE (2) |
| 5 | `axia-plataforma/especificaciones/plan-anual-de-cumplimiento.md` | 1.6 | Filas de Axia RH, Axia Compliance y Axia REPSE (2.2) |
| 6 | `axia-plataforma/especificaciones/reglas-de-pantallas-y-documentos.md` | 1.6 | Alertas de una línea en el panel general (4.3 bis); fecha de generación no editable y tipos de folio de Compliance (1.11) |
| 7 | `axia-plataforma/especificaciones/bitacora-y-conservacion.md` | 1.5 | Filas de Compliance, Axia REPSE y autodiagnósticos (4.3) |
| 8 | `axia-plataforma/especificaciones/componentes-de-campo.md` | 1.3 | Sorteo verificable (8 ter) |
| 9 | `axia-plataforma/especificaciones/firma-electronica.md` | 1.5 con notas | Nota de Cerebro del 19/12/2026: tipos de NOM-019, Compliance y Axia REPSE |

---

## 2. Funciones nuevas de la plataforma, en orden

1. **Días inhábiles por autoridad** (CAL_INHABILES_AUTORIDAD) en el editor de tablas globales, y recorrido al siguiente día hábil por renglón de la tabla de plazos. Vuelve a correr los casos de plazos de todas las líneas.
2. **Correos a personas sin usuario** (notificaciones 8.5): enlace, página de respuesta, NOTIF_ENVIO_EXTERNO, rebote y envío en lote con confirmación. Primeros usos:
   - el contador, con el nuevo correo sin cifras;
   - el órgano de administración de Compliance;
   - los paquetes y las confirmaciones de Axia REPSE.
3. **Alertas en el panel general** (reglas 4.3 bis).
4. **Funciones calculadas y permiso «Integridad»** (usuarios 2.4 y 4).
5. **Sorteo verificable** (componentes 8 ter).
6. **PLANTILLA_CENTRO_ADSCRIPCION y TELETRABAJO_EMPRESA** (diccionario, 6). La NOM-035, la NOM-019 y la NOM-030 dejan de calcular su conteo por su cuenta y leen el común.
7. **Ajustes al canal de denuncias** (usuarios 7.2, 12, 14, 16 y 17).
8. **Eventos de Axia Compliance hacia Axia CYA** (diccionario 13.9) y validación V18 del canal, que lee POLCAP_VIGENCIA_ESTADO.
9. **REP_CORREO:** confirmación por enlace y avisos de usuarios 8.7.

---

## 3. Consultas de factibilidad

Contéstalas en tu reporte. No programes nada de esta sección todavía.

| # | Pregunta | De quién |
|---|---|---|
| F-1 | ¿Se puede consultar en línea el estatus de un CFDI ante el SAT, y con qué servicio? | Axia REPSE, D4 |
| F-2 | ¿Se puede consultar el padrón público del registro de la STPS y con qué frecuencia, sin violar sus condiciones de uso? | Axia REPSE, D4 |
| F-3 | ¿Se puede verificar una opinión de cumplimiento del SAT, el IMSS o el INFONAVIT a partir del PDF que carga la Empresa (código QR o folio)? | Axia REPSE, D4 |
| F-4 | ¿Se pueden leer los XML de los CFDI de nómina, ingreso y pago (UUID, fechas, montos, RFC, CURP y complemento de pago, incluidos el número de operación y la cuenta ordenante) sin consultar al SAT? | Axia REPSE, F4 y F5 |
| F-5 | ¿Se pueden generar los archivos de carga del SISUB en su formato oficial? | Axia REPSE, F4-6 |

Mientras no haya respuesta, toda validación es manual y la bitácora registra quién la hizo.

---

## 4. Lo que no entra

| Pendiente | Mientras tanto |
|---|---|
| Firma con varios firmantes | Papel y carga del escaneo para todo documento con dos o más firmantes (Nota de Cerebro de firma del 19/12/2026) |
| Especificaciones para programación de Axia REPSE | La línea todavía trabaja por cortes. Entran solo las piezas comunes de la sección 2 |
| Validación automática con fuentes externas | Manual, con bitácora (sección 3) |

---

## 5. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Informe cuatrimestral con vencimiento el día 17 que cae en domingo | Vence el lunes 18 si ese día no es inhábil del IMSS; si lo es, el siguiente día hábil |
| 2 | Plazo de 5 días hábiles ante la STPS que cruza un día inhábil de la STPS que no es de descanso obligatorio | Lo descuenta. El mismo plazo ante el SAT no lo descuenta si ese día no es inhábil del SAT |
| 3 | Se envía al contador una versión del cálculo y después cambia un monto | El correo no lleva cifras. Después del cambio, el enlace anterior ya no permite aprobar y sale un correo nuevo. La bitácora guarda las dos versiones |
| 4 | El contador no responde | Recordatorio a los CONTADOR_RECORDATORIO_DIAS días hábiles y aviso a RH |
| 5 | Envío en lote de 6 paquetes a clientes, con un correo que rebota | Nada sale sin la confirmación del responsable. Lo que rebota queda como pendiente y su enlace se anula. Las descargas quedan en NOTIF_ENVIO_EXTERNO |
| 6 | Contrato de servicios REPSE con «Sí, mismo servicio» | Alerta roja en el panel general y en el tablero de Axia REPSE; el contrato no se bloquea |
| 7 | Sorteo con 40 personas y 10 % | Elige 4. No se puede editar. «Verificar sorteo» reproduce el resultado fuera de la plataforma. Nadie ve los nombres antes del día de la prueba |
| 8 | Queja de violencia clasificada un viernes | El subcomité se instala a más tardar el martes siguiente (2 días hábiles), salvo días de descanso |
| 9 | Padrón insuficiente y la Unidad de Atención propone a dos personas del mismo sexo para el acta | Se rechaza |
| 10 | Folio con la marca de conflicto con la jefatura y una solicitud de trabajo híbrido de quien denunció | La solicitud va a RH con el motivo «Asignada a RH». La jefatura no ve nada distinto de otra reasignación |
| 11 | RH sin el permiso «Integridad» abre los registros de regalos | No los ve |
| 12 | Integrante del Comité intenta abrir el expediente de la denuncia de origen | No puede. Ve solo el expediente disciplinario asignado |
| 13 | Centro con 50 personas, 10 de ellas en la instalación de un cliente | PLANTILLA_CENTRO_ADSCRIPCION = 50; CENTRO_PLANTILLA_NUM del centro = 40 y el de la instalación = 10 |
| 14 | Orden de servicio generada el 19/12 con fecha del hecho 15/12 | Imprime las dos fechas. La de generación no se puede editar |
| 15 | Reemplazo del Administrador; el representante tiene usuario y REP_CORREO confirmado | El aviso llega a su usuario y a REP_CORREO; si tiene REP_CELULAR, también por SMS |
| 16 | Se designa a una persona investigadora en un folio | No sale ningún evento hacia Axia CYA. Si la persona no tiene vigente CP-3, se bloquea con Axia Compliance activa y solo avisa en la variante solo NOMs |
| 17 | Persona adscrita a un centro cuyo lugar de prestación titular es otro centro propio | Cuenta en PLANTILLA_CENTRO_ADSCRIPCION del centro donde presta servicios, no en el de adscripción |
