# Corrida 6 — funciones de Axia Plataforma: qué cargar

Preparado por el Cerebro de Axia Plataforma el 14/12/2026. Reúne:
- las respuestas al reporte «Corrida 5 de Axia: reporte para AEXIS» (11/12/2026, PR #59): `axia-plataforma/revision-corrida-5.md` y las respuestas de cada línea;
- el canal de denuncias completo, con el subcomité de atención y seguimiento (encargos de Axia Compliance del 13/12/2026, decisión del usuario del 14/12/2026 de incluirlo en esta corrida);
- la votación por comisión del kit de PTU (encargo de Axia RH del 13/12/2026).

La corrida 5 se cargó con el diccionario v1.21 y usuarios v1.7. Todo lo que cambió después y toca a la plataforma está aquí.

**Orden de la familia:**
1. esta corrida;
2. Axia RH;
3. Axia NOMs;
4. Axia CYA (prompt en `prompt-corridas-6.md`).

**Si algo ya está programado,** se verifica contra la especificación. **Si dos especificaciones chocan,** no se elige: se reporta a AEXIS.

---

## 0. Correcciones de la corrida 5 (van primero)

1. **Días hábiles** (notificaciones v1.2, 7.2). Todo cálculo descuenta siempre fines de semana y días de descanso obligatorio del calendario global. Además descuenta los días inhábiles de la autoridad en los plazos ante la autoridad, o los de la Empresa en los plazos internos. Hoy solo se descuentan los de la autoridad. Afecta a todas las líneas: al terminar, vuelve a correr los casos de plazos de las corridas 4 y 5.
2. **Aviso al representante legal en el reemplazo del Administrador** (usuarios v1.9, 8.7). Va al usuario del representante, si tiene. Si no, va a REP_CORREO; esa variable la pidió la plataforma a Axia RH y aún no existe. Mientras tanto, el formulario de reemplazo exige el correo del representante que consta en el escrito. Nunca va solo a un correo genérico ni al Administrador que se reemplaza. EMPRESA_EMAIL no existe: se retira.
3. **Perfil limitado por centros en módulos de toda la empresa** (usuarios v1.9, perfil configurable). No captura, no autoriza y no descarga. Ve lo que no tiene datos de personas; donde hay datos de personas, ve solo los de sus centros o no ve la pantalla.
4. **EXP-037 en ZIP** (reglas generales v1.5, 1.12): como el EXP-017, con los PDF ya guardados, en el orden del índice.

---

## 1. Respuestas a tus claves

| Línea | Dónde | Qué cambia |
|---|---|---|
| Plataforma | `axia-plataforma/revision-corrida-5.md`, sección 1 | Las cuatro correcciones de la sección 0 |
| Axia RH | `axia-rh/revision-corrida-5.md` | Orden de causas sin descuento del FD-3 (RIT, cambio 12 a); votación por comisión en D-01 y D-02 (kit de PTU, Nota de Cerebro del 13/12/2026) |
| Axia NOMs | `axia-noms/revision-corrida-5.md` | NOM-037: catálogos fijos y de sugerencias, ZIP del EXP-037, adopción de la lista en el acta de la NOM-019; NOM-035: texto del correo de NOM035_ENVIOS y N035-14 |
| Axia CYA | `axia-cya/revision-corrida-5.md` (aprobada por el usuario el 14/12/2026) y `axia-cya/revision-corrida-4.md` corregida en A4.5 | A4.4, A4.27, N4.3, N4.4, N4.6, DNC-1 III, A4.5 y 7.4, planes contra el caso 37, A4.22 |

**Ajuste de plataforma al correo de NOM035_ENVIOS** (notificaciones v1.3, 5.1):
- en lugar de {{AEXIS_CORREO_ALERTAS}}, que no existe y llevaría la marca AEXIS, usa {{NOTIF_CORREO_REPORTES}}, una dirección del dominio neutro;
- en lugar de {{PATRON_NOMBRE_COMERCIAL}}, que es opcional, usa {{NOTIF_REMITENTE_NOMBRE}}, que ya resuelve el nombre comercial o la razón social.

Axia NOMs actualizará su texto; lo programado sigue esta regla.

---

## 2. Qué cargar

| # | Archivo | Versión | Qué aplicar |
|---|---|---|---|
| 1 | `base-comun/diccionario-variables.md` | 1.24 | Cambios de la v1.22 a la v1.24: canal único y variables COMPLIANCE_ (13); variables del canal en el RIT (1 y 6); formulario de queja, persona consejera, carta compromiso, padrón, subcomité, partes del folio y acta de cierre (13); COMPLIANCE_DIAS_MARGEN_COMITE pasa a 10, de 8 a 14; votación por comisión (6); equivalencias (7); NOTIF_CORREO_REPORTES (11) |
| 2 | `axia-plataforma/especificaciones/usuarios-y-perfiles.md` | 1.10 | Cambios de la v1.8 a la v1.10: canal de denuncias completo (7.2, puntos 0 a 15); centros en módulos de toda la empresa; aviso al representante legal (8.7) |
| 3 | `axia-plataforma/especificaciones/notificaciones.md` | 1.3 | Días hábiles (7.2); alerta inmediata de riesgo del formulario de queja (3); NOTIF_CORREO_REPORTES (5.1) |
| 4 | `axia-plataforma/especificaciones/bitacora-y-conservacion.md` | 1.4 | Fila de Axia Compliance (4.3): expediente de denuncia, acta de cierre, entrega para la defensa y carta compromiso |
| 5 | `axia-plataforma/especificaciones/plan-anual-de-cumplimiento.md` | 1.4 | El paso a «No aplica» guarda su motivo en la bitácora, en todas las líneas (1, regla 4) |
| 6 | `axia-plataforma/especificaciones/firma-electronica.md` | 1.5 con notas | Nota de Cerebro del 14/12/2026: carta compromiso (COMP-CC) y acta de cierre (COMP-AC) |

### 2.1 Canal de denuncias: orden de programación

Es un bloque nuevo. Las denuncias llegan a AEXIS (Unidad de Atención) y la Empresa no ve los expedientes por su perfil (decisión 37). Las dos excepciones son la persona investigadora designada (7.2, 6) y el subcomité (7.2, 13). Prográmalo en este orden:

1. Activación por empresa y personas de enlace (7.2, 0 y 5).
2. Formulario de queja, con aviso de privacidad y alerta de riesgo (9); entradas por portal, enlace público y QR (2).
3. Folio y clave del seguimiento anónimo (4); fechas de recepción y límite de notificación (3).
4. Tablero de la persona de enlace: medidas de protección, informe, paquete de hechos y botón «Abrir expediente disciplinario» (5).
5. Persona investigadora designada (6) y variante para clientes que solo tienen Axia NOMs (15).
6. Persona consejera (10) y carta compromiso (11).
7. Padrón, partes del folio e instalación del subcomité (12); acceso del subcomité (13).
8. Acta de cierre (14).
9. Entrega de pruebas para la defensa (8) y conservación (7).

**Dos dependencias de otras líneas.** No detienen el bloque.
- **Textos de Axia Compliance** (COMP-CD, COMP-PR, carta compromiso, acta de cierre, aviso de privacidad del canal y su variante). Si `axia-compliance/modelos/` los trae cuando cargues, genera los documentos con ellos. Si no, programa la captura, los accesos y los flujos, y deja la generación del documento como pendiente en tu reporte. El aviso de privacidad del canal se muestra en cuanto exista.
- **Acta 6.11 de Axia RH** (personas consejeras y padrón del subcomité). Si la especificación del RIT ya la trae, las listas las escribe el acta al firmarse. Si no, Consultoría o el Administrador las capturan con el documento del acuerdo cargado (7.2, 10 y 12).

---

## 3. Lo que no entra

| Pendiente | Mientras tanto |
|---|---|
| Firma con varios firmantes, bloque de acuses y trazo en tableta | Papel y acuse físico. El acta de cierre se firma en papel y la Unidad de Atención carga el escaneo («Firmada (autógrafa)»). En el kiosco, código de un solo uso o papel |
| Validación automática de la e.firma de un escrito cargado | Quien ejecuta confirma «Verifiqué la firma del escrito» |
| Sello de tiempo de un tercero | Huella diaria guardada aparte, hasta contratar proveedor |
| Fase 3 del calendario, mensajería y videollamada propia | Fases 1 y 2; plataforma, correo y SMS; videollamada con la herramienta de la Empresa |
| Textos de Axia Compliance que no estén en main | Captura y flujos sin generación del documento (2.1) |
| Contrato de servicios AEXIS–cliente | Fuera del sistema |

---

## 4. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Plazo interno de 3 días hábiles que inicia el miércoles 23/12/2026 | Vence el martes 29/12/2026: no cuenta el 25/12 (descanso obligatorio) ni el fin de semana |
| 2 | Reemplazo del Administrador. El representante legal no tiene usuario y REP_CORREO no existe | El formulario exige el correo del escrito; el aviso llega ahí y no al Administrador que se reemplaza |
| 3 | Perfil limitado a un centro abre el RIT y la PTU | En el RIT ve el texto, pero no captura, no autoriza y no descarga. En la PTU solo ve personas de su centro |
| 4 | EXP-037 en ZIP | Contiene los PDF guardados, en el orden del índice. Si a un documento le falta el PDF, pide guardarlo antes |
| 5 | Queja anónima a las 03:00 con «¿Te sientes en riesgo ahora?» = Sí | El folio y la clave se muestran una sola vez. La alerta a la Unidad de Atención sale de inmediato y sin contenido. Nada queda en el historial del portal |
| 6 | Queja recibida el 31/01/2027 | La fecha límite de notificación es el 28/02/2027, que llega antes que la recepción + 30 días (02/03/2027) |
| 7 | Queja de violencia admitida en una empresa con PLANTILLA_NUM = 80 | Pide 3 integrantes. Excluye a las partes, a la persona consejera del caso, a la persona investigadora, a las personas de enlace, a COMITE_INTEGRANTES, a la jefatura directa de las partes y a quien no tenga carta vigente o capacitación. No instala sin una persona de cada origen |
| 8 | La misma queja en una empresa con 12 personas | No hay subcomité. El acta pide dos personas de la Unidad de Atención distintas de quien investigó, y su encabezado dice «Acta de cierre» |
| 9 | Integrante del subcomité entra a su folio y luego intenta abrir otro | Ve solo lo marcado «Visible para el subcomité», en pantalla, sin descarga y con marca de agua; el otro folio no se abre. Cada consulta queda en la bitácora. Con el acta firmada, pierde el acceso |
| 10 | Acta con fecha posterior a la fecha límite de notificación menos 3 días | Se bloquea, salvo confirmación de la Unidad de Atención con la causa en la bitácora |
| 11 | Se carga el acta firmada con resultado «Acreditado» | La persona de enlace recibe el contenido mínimo, sin el nombre de quien denunció. RH tiene el botón «Abrir expediente disciplinario». EXP_PROTOCOLO_ACTA_CIERRE_FECHA toma la fecha del acta |
| 12 | Se publica una versión nueva de la carta compromiso | Quien no la ha firmado deja de aparecer en el formulario y en el padrón filtrado, pero conserva su caso en curso |
| 13 | Persona consejera abre «Acompañamiento» antes y después de que la persona afectada la autorice, y después de la revocación | Antes no ve nada. Con la autorización ve folio, categoría y estado. Con la revocación, el folio desaparece. La bitácora registra todo |
| 14 | Cliente que solo tiene Axia NOMs con un folio admitido | Sin persona designada, el folio no avanza. Si se designa a una de las partes, se rechaza con el motivo «Tiene relación con el folio» |
| 15 | Se cierra un centro con obligaciones en el plan anual | Pasan a «No aplica». La bitácora guarda PAC_ID, el evento y el motivo |
| 16 | Envío de NOM035_ENVIOS a una empresa sin nombre comercial | El asunto lleva la razón social. La dirección para reportar un correo recibido por error es del dominio neutro. Ni el texto ni el remitente llevan marca AEXIS o Axia |
