# Corrida 4 de Axia RH: qué cargar

Preparado por Cerebro el 07/12/2026. Reúne lo que cambió en Axia RH después de la corrida 3 (`corrida-3-ajustes-plataforma-y-noms.md`):

- encargos de Axia CYA del 02, 06 y 07/12/2026 (capacitación inicial, comisión mixta, interfaces y expediente para inspección);
- encargos de Axia NOMs del 06/12/2026 (NOM-017 y accidentes para la detección de necesidades de capacitación);
- decisiones del usuario del 06 y 07/12/2026 (duración ampliada del periodo, aviso de privacidad, descuento por equipo de protección);
- salario mínimo 2027.

**Se corre junto con la corrida 4 de la plataforma** (`axia-plataforma/especificaciones/corrida-4-funciones-de-plataforma.md`), o después de ella, porque usa su diccionario v1.17. **No cambia ningún cálculo de nómina, finiquito, vacaciones, aguinaldo ni PTU.** Cambian textos del contrato, reglas del alta, del módulo 4 y del RIT, y se agregan eventos y consultas para Axia CYA y Axia NOMs.

**Si Axia CYA o Axia NOMs todavía no están programadas:** se programan los datos y las reglas de Axia RH; los eventos y las consultas para esas líneas quedan listos y se activan cuando la línea esté activa para la empresa. Todo lo que depende de ellas tiene su variante «sin Axia CYA» o «sin NOM-017».

**Si algo de este archivo choca con una especificación de otra línea,** no se elige: se reporta a AEXIS.

---

## 1. Qué cargar por módulo

| Módulo | Archivo | Qué aplicar |
| --- | --- | --- |
| Diccionario único | `base-comun/diccionario-variables.md` v1.17 | Lo carga la corrida 4 de la plataforma. Trae todas las variables nuevas de esta corrida (sección 4) |
| 1. Paquete de contratación | `paquete-de-contratacion-version-final.txt` | Tabla «Cambios posteriores», cambios **14 a 19** |
| 1. Paquete de contratación (variables) | `paquete-de-contratacion-variables.md` | Fila de `PUESTO_DIRECCION_TECNICO` con cuatro valores |
| 2. RIT | `rit.md` | Tabla «Cambios respecto de la versión 1.8», cambios **10 y 11**, y la sección 9.1 nueva |
| 4. Terminación | `modulo-4-terminacion.md` | Nota de Cerebro del 06/12/2026, puntos **1 a 8**; Anexo A.1, salarios mínimos 2027 |
| 5. Modificación de condiciones | `modulo-5-modificaciones.md` | Notas de Cerebro del 06/12 y del 07/12/2026; validación del ascenso con `PUESTO_DIRECCION_TECNICO` distinto de No |
| 10. Permisos y licencias | `permisos-y-licencias.md` | Notas de Cerebro del 06/12 y del 07/12/2026 |
| 6 y 8. Pagos y Fonacot | `modulos-6-y-8-pagos-fonacot.md` | Nota de Cerebro del 07/12/2026 (conservación); leen la tabla de salarios mínimos 2027 |
| 9. Jornada y prenómina | `modulo-9-jornada-prenomina.md` | Nota de Cerebro del 07/12/2026 (conservación); lee la tabla de salarios mínimos 2027 |
| 11 y PTU | Sin cambios de especificación | Solo leen la tabla de salarios mínimos 2027 (sección 2) |
| Conservación | `parametros/conservacion-axia-rh.md` | Filas de Axia RH para `TABLA_CONSERVACION`; las carga la corrida 4 de la plataforma (3.7) |

---

## 2. Salario mínimo 2027

| Zona | 2026 | 2027 | Vigencia |
| --- | --- | --- | --- |
| General | $315.04 | **$348.12** | 01/01/2027 |
| Zona Libre de la Frontera Norte | $440.87 | **$462.91** | 01/01/2027 |

- **Fuente:** tabla oficial de la CONASAMI «Salarios mínimos vigentes a partir del 1º de enero de 2027», que entregó el usuario el 07/12/2026; el detalle completo, con los 61 salarios mínimos profesionales, está en `parametros/salarios-minimos-2027.md`. El usuario aprobó cargarlos. Se cargan en la tabla global `SALARIO_MINIMO` con vigencia desde el 01/01/2027 y aprobación «Usuario, 07/12/2026». La versión de 2026 queda como la anterior.
- **Cotejo:** al publicarse la resolución en el DOF, el administrador de AEXIS coteja las cifras. Si difieren, se corrige la versión antes del 01/01/2027 (alerta 5.3 del módulo 4).
- **Lo que dispara la tabla, sin programar nada nuevo:**
  - **Módulo 5:** al aprobarse la versión, RH y nómina reciben la alerta «Nuevo salario mínimo aprobado». El lote de MOD-2 «Salario mínimo» con efectos al 01/01/2027 incluye solo a quienes quedarían por debajo del mínimo de la zona de su lugar de trabajo.
  - **Alta y módulo 5:** desde el 01/01/2027, se bloquea un salario menor que el mínimo de la zona.
  - **Módulo 4:** desde el 01/01/2027, salario topado de la prima de antigüedad y regla del ISR para quien gana el salario mínimo.
  - **PTU:** advertencia del salario devengado.
- **Sin cifras en los textos:** ningún documento imprime estos montos.
- **Salarios mínimos profesionales (paquete, cambio 18; decisión del usuario del 07/12/2026).** `PUESTO_OFICIO_CONASAMI` (organigrama; lo capturan y confirman Consultoría, Administración AEXIS, RH y el Administrador de la Empresa, decisión del usuario del 07/12/2026, corregida el mismo día para incluir a RH; nadie lo edita en el puesto que ocupa): número del oficio del catálogo de salarios mínimos profesionales de la CONASAMI que corresponde al puesto, «Ninguno» o «Sin revisar» (valor inicial). El sistema sugiere hasta tres oficios por el nombre y las actividades del puesto y quien lo captura confirma, también en lote. Con un oficio, el salario no puede ser menor que el mínimo profesional de ese oficio en la zona del lugar de trabajo (`CENTRO_ZONA_SM` o `CLIENTE_INSTALACION_ZONA_SM`), con las mismas reglas que el mínimo general: bloqueo en el alta, en `PUESTO_SALARIO_BASE` y en el módulo 5, y lote de MOD-2 «Salario mínimo» al aprobarse una tabla nueva. Con «Sin revisar», solo se valida el mínimo general y RH y Consultoría reciben la alerta «Puesto sin revisar contra los salarios mínimos profesionales».

---

## 3. Qué cambia, por tema

### 3.1 Capacitación inicial y comisión mixta (Axia CYA)
- **Programa de capacitación inicial.** Vive en Axia CYA, uno por puesto.
  - La cláusula 3.2 del contrato dice «conforme al programa de capacitación inicial del puesto».
  - El Anexo 3 agrega la fila «Programa de capacitación inicial del puesto».
  - Con Axia CYA, el alta lee el programa vigente del puesto (PPC-3), lo entrega con acuse y devuelve la fecha de recepción.
  - Sin Axia CYA, el alta pide cargar el programa (`CAPINICIAL_PROGRAMA_ARCHIVO`).
  - En los dos casos, si falta, hay aviso sin bloqueo (paquete, cambio 14).
- **Evaluación final de registro único.** Se registra en Axia CYA (formato GC-5) o en el módulo 4, nunca en los dos. El requisito del comunicado de terminación es `EVAL_RESULTADO` = No acredita.
- **Comunicado de terminación (7.4).** Imprime `CAPACITACION_RESUMEN` en lugar del archivo. `F2_SENTIDO` tiene tres valores, con su texto cada uno. Con Favorable, aviso sin bloqueo antes de generar.
- **Orden del F-2 y la terminación.** Pueden tener la misma fecha. Si el F-2 es posterior o se carga después, hay aviso **sin bloqueo** y no se genera el comunicado de respaldo; la baja sigue.
- **Leyenda sin Axia CYA** (configuración, junto a `MOD_PRUEBA`, y motivo «Fin del periodo»): «Para terminar la relación al concluir el periodo de prueba o de capacitación inicial, la ley pide tomar en cuenta la opinión de la Comisión Mixta de Capacitación, Adiestramiento y Productividad; las empresas con más de 50 personas trabajadoras deben tenerla integrada. Se integra y opera con Axia CYA.»
- **Aviso de privacidad (cambio 15).** Agrega la detección de necesidades de capacitación como dato (apartado 2 c) y como finalidad (apartado 3 f). No menciona el SIRCE (decisión del usuario).

### 3.2 Duración ampliada del periodo (cambio 16)
- `PUESTO_DIRECCION_TECNICO` tiene cuatro valores: No · Dirección o administración · Técnico especializado · Profesional especializado.
- **Periodo de prueba:** 180 días con cualquier valor distinto de No; 30 días con No.
- **Capacitación inicial:** 6 meses solo con Dirección o administración o con Profesional especializado; 3 meses con No y con Técnico especializado. Con Técnico especializado y capacitación inicial, aviso: «La capacitación inicial de este puesto dura 3 meses: la ley solo la amplía a 6 para puestos de dirección o labores profesionales especializadas».
- **Migración.** El valor anterior Sí pasa a «Por reclasificar»: 180 días de prueba y 3 meses de capacitación inicial, con alerta a Consultoría. Si una persona tiene capacitación inicial de 6 meses en un puesto que se reclasifica como Técnico especializado, alerta crítica a Consultoría.
- **Módulo 5:** el ascenso con adaptación admite hasta 180 días si el puesto nuevo tiene un valor distinto de No.
- Los textos impresos no cambian.

### 3.3 Equipo de protección personal (Axia NOMs, NOM-017)
Solo con Axia NOMs y su módulo NOM-017 activos para la empresa.
- **Eventos a Axia NOMs.** Se publican el alta, el reingreso, el cambio de puesto, área o lugar de prestación y la baja (con su cancelación).
- **Bloque «Equipo de protección»** en el alta y en el cambio de puesto. La hoja de riesgos (NOM017-CR) y el registro de entrega (NOM017-RE) van en el mismo paquete de firma. Sin análisis de riesgos firmado, el bloque dice «Todavía no aplica», abre el pendiente en Axia NOMs y **no detiene** el alta ni el cambio.
- **Resguardo del equipo.** El equipo de protección no se captura en la carta responsiva (`EQUIPO_DESCRIPCION`); su resguardo es el NOM017-RE.
- **Perfil de puesto.** `PERFIL_RIESGOS` se precarga del análisis vigente del puesto. Si el análisis cambia, se abre la alerta de revisión del perfil.
- **Idioma.** `TRAB_IDIOMA` es opcional en el alta.
- **FD-5 del RIT** toma los datos del equipo del registro de entrega: `BIEN_DESCRIPCION`, `BIEN_IDENTIFICACION`, `RESGUARDO_FECHA`, `BIEN_ESTADO_ENTREGA` y `BIEN_VALOR_REPOSICION` (RIT, cambio 11).
- **Descuento por equipo de protección** (decisión del usuario). Solo procede si se cumplen todas estas condiciones:
  - pérdida o daño causados por dolo o negligencia;
  - equipo reutilizable con valor de reposición;
  - `RE_AUTORIZA_DESCUENTO` = Sí en el registro de entrega.

  Nunca procede por equipo desechable ni por desgaste normal. Sin esa autorización, FD-3 no ofrece el bloque de descuento.
- **Acta de devolución de la baja.** Precarga el equipo vigente con `EPP_REQUIERE_DEVOLUCION` = Sí, con su identificación y su valor de reposición. El equipo desechable no se lista.

### 3.4 Eventos y consultas para Axia CYA
- **Eventos.** Cambio de puesto (módulo 5) y baja con su cancelación (módulo 4).
- **Incidencias de cursos.** Llegan al RIT como expediente sugerido, igual que las del módulo 9:
  - «Falta a curso de capacitación», con la conducta 15 precargada;
  - «Curso no concluido en el plazo», sin conducta precargada.
- **Lecturas del RIT.** Versión vigente, fecha de depósito, `TOLERANCIA_MIN`, `RETARDOS_FALTA_GRAVE`, `DIAS_ACLARACION_REGISTRO`, `DIAS_ACLARACION_NOMINA`, `CANAL_DENUNCIAS`, `ART_30` y la tabla interna 9.1 (conducta → artículo).
- **Ausencias** con fecha de registro y solo cuatro tipos genéricos: Incapacidad · Vacaciones · Permiso o licencia · Suspensión. No se entrega la familia ni el ramo.
- **Estadísticas sin nombres:**
  - medidas disciplinarias por área, puesto, conducta y nivel;
  - bajas por área, puesto y motivo;
  - accidentes de trabajo por centro, área, puesto, `ACCIDENTE_TIPO` y periodo.

  En las tres, las celdas con menos de 3 personas o casos se agrupan en «Otros».
- **Expediente para inspección**, por persona:
  - texto de `CL_CAPACITACION` y de `CL_PRUEBA_CAP` tal como se imprimió en su contrato, con la versión del modelo, y el texto vigente del modelo;
  - `CONTRATO_FIRMADO`, `DOC_FOLIO` y `CONTRATO_FECHA`;
  - el PDF firmado con su hoja de evidencias, en solo lectura y con registro en la bitácora.

### 3.5 Accidentes de trabajo
- INC-1 agrega `ACCIDENTE_TIPO`: En el trabajo · En trayecto. No tiene valor por omisión y lo captura RH.
- Los accidentes registrados antes de esta corrida se cuentan como «Sin dato».

---

### 3.6 Aviso de privacidad de personas trabajadoras (paquete, cambio 19)
- Cinco cambios de texto: datos 2 c), h) e i); finalidades 3 e) y 3 o), nueva. Sin variables nuevas de Axia RH: la mensajería usa `NOTIF_MENSAJERIA_ACTIVA` de la plataforma (fase 2).
- Las altas nuevas generan el aviso actualizado. A las personas ya contratadas se les publica en el portal como aviso con registro de lectura; no se firma de nuevo.

### 3.7 Conservación de documentos (`parametros/conservacion-axia-rh.md`)
- Las 23 filas de Axia RH las carga la corrida 4 de la plataforma en `TABLA_CONSERVACION`. «Cierre fiscal» = 30 de abril del año siguiente al ejercicio.
- `PAGO_CONSERVACION_ANIOS` cuenta desde el cierre fiscal del ejercicio del pago (módulos 6 y 8).
- Prenómina validada: 5 años desde el cierre fiscal del ejercicio del periodo; marcas: `REGISTRO_CONSERVACION_ANIOS` desde la baja (módulo 9).
- Las alertas de depuración propias del RIT, del módulo 9 y de los módulos 6 y 8 dejan de mostrarse cuando la plataforma tenga su ciclo de conservación; mientras no, siguen igual.

## 4. Datos nuevos o que cambian (todos en el diccionario v1.17)

| Dato | Dónde | Qué es |
| --- | --- | --- |
| `PUESTO_DIRECCION_TECNICO` | Organigrama (lo contesta el cliente y lo confirma Consultoría) | Cuatro valores (3.2); antes Sí/No |
| `CAPINICIAL_PROGRAMA_ARCHIVO` | Alta | Programa de capacitación inicial, solo sin Axia CYA |
| `EVAL_RESULTADO`, `EVAL_ORIGEN` | Módulo 4 o Axia CYA | Registro único de la evaluación |
| `CAPACITACION_RESUMEN` | Módulo 4 (precarga de Axia CYA) | Lo que imprime el comunicado 7.4 |
| `TERMINACION_FIRMA_FECHA` | Calculada, módulo 4 | Para la regla de orden con el F-2 |
| `F2_SENTIDO` | De Axia CYA | Favorable · Desfavorable · Sin acuerdo |
| `TRAB_IDIOMA` | Alta | Opcional |
| `ACCIDENTE_TIPO` | INC-1 | En el trabajo · En trayecto |
| `CONTRATO_FIRMADO` | Calculada, por persona | Para el expediente de Axia CYA |
| `CL_CAPACITACION` | Identificador de cláusula | Cláusula de capacitación, adiestramiento y productividad |
| `RE_AUTORIZA_DESCUENTO` | De Axia NOMs (registro de entrega) | Si no existe todavía, se toma como No |
| `PUESTO_OFICIO_CONASAMI` | Organigrama; Consultoría, Administración AEXIS, RH y el Administrador de la Empresa; nadie en el puesto que ocupa | Oficio del catálogo de salarios mínimos profesionales, «Ninguno» o «Sin revisar» |
| `SALARIO_MINIMO_PROFESIONAL` | Tabla global (AEXIS) | Año, número, oficio, ZLFN, ZSMG |

---

## 5. Qué no entra en esta corrida

| Pendiente | Mientras tanto |
| --- | --- |
| Autorización de descuento en el NOM017-RE (encargo a Axia NOMs del 07/12/2026) | `RE_AUTORIZA_DESCUENTO` se toma como No: no hay descuento por equipo de protección |
| Pendientes de Axia RH en el plan anual de cumplimiento (encargo de Axia Plataforma del 07/12/2026) | No entra nada de Axia RH al plan; los avisos de cada módulo siguen como están |
| Contador como contacto externo (armonización de los módulos 4, 6, PTU y aguinaldo) | Las validaciones del contador siguen como están programadas |
| UMA, tarifas del ISR y subsidio 2027 | Se cargan cuando se publiquen (alerta 5.3 del módulo 4) |
| Disposiciones de la STPS sobre el registro electrónico de jornada | Partes [DEPENDE STPS] del módulo 9 sin cambio |

---

## 6. Casos de prueba

| Caso | Datos | Resultado esperado |
| --- | --- | --- |
| 1. Salario mínimo general | Persona con `SALARIO_PERSONA` $320.00 en zona general; se aprueba la tabla 2027 | Alerta a RH y nómina; lote de MOD-2 «Salario mínimo» a $348.12 con efectos al 01/01/2027; quien gana $350.00 no entra al lote |
| 2. Salario mínimo frontera | Alta el 05/01/2027 en un centro de la Zona Libre con salario $450.00 | Bloqueo: menor que $462.91 |
| 3. Alta antes del cambio | Alta el 20/12/2026 en zona general con salario $320.00 | Permitida (rige $315.04 hasta el 31/12/2026) y entra al lote del caso 1 |
| 4. Capacitación inicial con Axia CYA | Puesto con PPC-3 vigente | El programa se entrega con el contrato; fila en el Anexo 3; la fecha de recepción vuelve a Axia CYA; la cláusula 3.2 no menciona el perfil |
| 5. Capacitación inicial sin Axia CYA | Sin archivo del programa | Aviso sin bloqueo; el contrato se genera |
| 6. Técnico especializado | Puesto Técnico especializado con capacitación inicial | `CAPINICIAL_MESES` = 3 y aviso; con periodo de prueba, `PRUEBA_DIAS` = 180 |
| 7. Profesional especializado | Capacitación inicial | `CAPINICIAL_MESES` = 6 |
| 8. Migración | Puesto con el valor anterior Sí | «Por reclasificar»: 180 días de prueba, 3 meses de capacitación inicial y alerta a Consultoría |
| 9. Comunicado con opinión favorable | `F2_SENTIDO` = Favorable; `EVAL_RESULTADO` = No acredita | Aviso sin bloqueo antes de generar; el comunicado dice que la comisión opinó que sí acreditó |
| 10. Sin acuerdo en la comisión | `F2_SENTIDO` = Sin acuerdo | Texto de sin acuerdo; «tomando en cuenta […] las opiniones expresadas en la Comisión» |
| 11. F-2 posterior | `F2_FECHA` un día después de `TERMINACION_FIRMA_FECHA` | Aviso sin bloqueo; no se genera el comunicado de respaldo; la baja sigue |
| 12. Evaluación en Axia CYA | Evaluación GC-5 registrada | El módulo 4 la muestra en solo lectura y no permite capturar otra |
| 13. Aviso de privacidad | Cualquier alta | Apartado 2 c) con los cuestionarios de detección de necesidades; apartado 3 f) empieza «Detectar necesidades de capacitación»; sin mención del SIRCE |
| 14. Alta con NOM-017 sin análisis | Puesto sin análisis firmado | Bloque «Todavía no aplica»; el alta se firma; pendiente abierto en Axia NOMs |
| 15. Alta con NOM-017 y análisis | Puesto con análisis firmado | CR y RE en el mismo paquete de firma; el equipo no aparece en la carta responsiva |
| 16. FD-5 de equipo de protección | Arnés perdido; RE con `RE_AUTORIZA_DESCUENTO` = Sí | FD-5 toma los datos del RE; FD-3 por negligencia ofrece el descuento con `RESGUARDO_FECHA` del RE |
| 17. Sin autorización | Mismo caso sin la autorización (o sin la variable aún) | FD-3 no ofrece el descuento; solo la medida disciplinaria |
| 18. Desechable | Guantes desechables dañados | No se ofrece descuento |
| 19. Baja con arnés | Persona con arnés y `EPP_REQUIERE_DEVOLUCION` = Sí | El acta de devolución lista el arnés con su valor de reposición; los desechables no se listan |
| 20. Accidente de trayecto | C2 con INC-1 y `ACCIDENTE_TIPO` = En trayecto | Se cuenta en la estadística como trayecto; los anteriores, «Sin dato» |
| 21. Estadística con pocos casos | Un área con 2 accidentes en el periodo | Aparecen en «Otros», no en el renglón del área |
| 22. Ausencias para Axia CYA | Persona con incapacidad por maternidad (C3) | Axia CYA ve «Incapacidad» con sus fechas, sin el tipo |
| 23. Falta a curso | Axia CYA reporta una falta a una sesión | Expediente sugerido con la conducta 15 precargada; RH decide |
| 24. Expediente para inspección | Persona con contrato firmado electrónicamente | Axia CYA ve el texto de las dos cláusulas tal como se imprimieron, `CONTRATO_FIRMADO` = Sí, folio y fecha, y el PDF en solo lectura; la consulta queda en la bitácora |
| 25. Mínimo profesional | Puesto con oficio 44 «Recamarero(a)» en zona general; alta en 2027 con salario $350.00 | Bloqueo: menor que $353.95 |
| 26. Puesto sin revisar | Puesto con `PUESTO_OFICIO_CONASAMI` = Sin revisar | Solo se valida el mínimo general; alerta a RH y a Consultoría; RH puede capturar el oficio, salvo el del puesto que ocupa |
| 27. Aviso actualizado | Persona contratada antes del cambio 19 del paquete | Ve el aviso nuevo en su portal y queda su lectura; no se le pide firma |
| 28. Comprobante de aguinaldo | Pago del 15/12/2027 | Vence el 30/04/2033 (cierre fiscal del 30/04/2028 más 5 años); nada se elimina solo |
| 29. Baja y jornada | Baja el 31/03/2028 | Marcas: vencen el 31/03/2029. Prenómina de marzo de 2028 y contrato: vencen el 30/04/2034 |
