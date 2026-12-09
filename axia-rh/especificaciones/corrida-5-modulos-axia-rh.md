# Corrida 5 de Axia RH: respuestas a la revisión de la corrida 4 y qué cargar

Preparado por Cerebro el 09/12/2026. Responde las claves de Axia RH del documento «Corrida 4: puntos por revisar» (09/12/2026) y reúne lo que cambió después de la corrida 4:
- las respuestas de esta revisión;
- los encargos de Axia NOMs del 07 y 08/12/2026 (NOM-037 y NOM-035).

Aprobaciones del usuario provisionales hasta su revisión final.

**Se corre con la corrida 5 de la plataforma**, porque usa sus variables nuevas (encargo del 09/12/2026 en `axia-rh/encargos-para-axia-plataforma.md`). **No cambia ningún cálculo** de nómina, finiquito, vacaciones, aguinaldo ni PTU.

**Si algo de este archivo choca con una especificación de otra línea,** no se elige: se reporta a AEXIS.

---

## 1. Respuestas por clave

| Clave | Respuesta | Dónde quedó |
|---|---|---|
| A2.1 | **Se confirma lo que hace hoy el sistema:** el alta y el reingreso se publican a Axia NOMs y a Axia CYA. Axia CYA los usa (por ejemplo, para el programa de capacitación inicial) o los ignora sin efecto. La 3.4 de la corrida 4 quedaba corta | Paquete, cambio 20 |
| A2.2 | **Se define la cancelación de la baja:** la hacen RH o Consultoría, con motivo, solo mientras ningún documento de la baja esté firmado y no haya pago del finiquito; después, la persona vuelve por reingreso. RH clasifica los días entre la baja y la cancelación. Se pregunta si la baja ya se presentó ante el IMSS. Los documentos sin firmar quedan anulados con su folio y los demás módulos regresan a su estado anterior | Módulo 4, Nota de Cerebro del 09/12/2026 |
| A2.3 | **FD-3 tiene texto para negligencia sin descuento.** `FD3_DESCUENTO_PROCEDE` decide la variante y `FD3_SIN_DESCUENTO_CAUSA` dice por qué no procede: sin valor de reposición, sin autorización firmada o equipo desechable. Con descuento, el texto nombra el documento de la autorización: la carta responsiva o el registro de entrega del equipo de protección. El aviso de 4.5 ya no es inexacto con equipo de protección | RIT, cambio 12 (a) y (b) |
| A2.4 | **Conductas 8, 9 y 38 en `ART_51`: confirmadas.** La conducta 51 (portar armas) no tiene un artículo que regule la regla: pasa a «Sin artículo» y Axia CYA no sugiere capacitación por ella | RIT, cambio 12 (c); tabla 9.1 |
| A2.5 | Resuelta por Axia Plataforma: editor de tablas globales antes del 01/01/2027 | Reglas generales de la plataforma, 4.17 |
| A2.6 | **Se confirma lo que hace hoy el sistema, como regla general:** la fecha de registro es el momento en que el evento entró al sistema, lo haya creado quien sea. En vacaciones y permisos, la solicitud de la persona. En incapacidades y demás eventos que captura RH, su captura | Esta corrida, sección 3 |
| N2.3 y P1 | **No detiene la publicación:** el perfil capturado a mano es válido. Va en la corrida 5, con Axia NOMs: `PERFIL_RIESGOS` se precarga del análisis vigente del puesto y, cuando el análisis cambia, se abre la alerta de revisión del perfil para RH (paquete, cambio 17 d). La decisión del paso 12 es de Tay; esta es la posición de Axia RH | Paquete, cambio 17 d) |
| N2.1, N2.2 y N2.4 | Resueltas en los paquetes 3 y 4 de la corrida 4. Sin acción | — |

---

## 2. Qué cargar por módulo

| Módulo | Archivo | Qué aplicar |
| --- | --- | --- |
| 1. Paquete de contratación | `paquete-de-contratacion-version-final.txt` | Tabla «Cambios posteriores», cambio **20**; PERFIL_RIESGOS pendiente del cambio 17 d) |
| 2. RIT | `rit.md` | Cambio **12** y tabla 9.1 |
| 4. Terminación | `modulo-4-terminacion.md` | Nota de Cerebro del 09/12/2026 (cancelación de la baja) |
| 5. Modificación de condiciones | `modulo-5-modificaciones.md` | Nota de Cerebro del 09/12/2026 (NOM-037) |
| 9. Jornada y prenómina | `modulo-9-jornada-prenomina.md` | Nota de Cerebro del 09/12/2026 (consulta de días en casa) |
| 10. Permisos y licencias | `permisos-y-licencias.md` | Nota de Cerebro del 09/12/2026 (INC-1) |

---

## 3. Qué cambia, por tema

### 3.1 Teletrabajo (NOM-037; solo con Axia NOMs y NOM-037 activas, salvo lo que se indica)
- **Inicio de la modalidad:** M-T.1 imprime `TELE_FECHA_INICIO`. La modalidad inicia en esa fecha si el lugar ya está validado y, si no, al día siguiente de su validación. Mientras tanto, la persona trabaja en el centro. Con NOM-037, `TELE_FECHA_INICIO` no puede ser anterior a la fecha en que `NOM037_PUEDE_INICIAR` = Sí. Nunca bloquea el alta ni la firma.
- **M-T.8:**
  - la lista de verificación del Anexo T2 la valida la comisión;
  - las adecuaciones son a cargo de la Empresa;
  - las fotografías son requisito de la autorización y de cada comprobación.
- **M-T.9:** regreso urgente, sin esperar `TELE_AVISO_DIAS`, por alteración de las condiciones del lugar o por violencia familiar. El plazo lo fija la política (Anexo T3); el contrato no lo cifra.
- **Anexo T2:** con Axia NOMs, NOM037-LV y NOM037-VL. Sin Axia NOMs, archivo `TELE_T2_ARCHIVO`.
- **Anexo T1:** silla o negativa firmada con motivos (`T1_SILLA_NEGATIVA`, `T1_SILLA_NEGATIVA_MOTIVOS`). Si falta, aviso a RH, sin bloqueo.
- **`EQUIPO_DESCRIPCION`:** columna de tipo de bien (TIC · Mobiliario · Otro). No se imprime.
- **Cambio definitivo del lugar:** MOD-1, apartado «Lugar de teletrabajo», desde el pendiente de Axia NOMs. Un cambio temporal no lleva MOD-1. El regreso llena `TELE_FECHA_REGRESO`.
- **INC-1:**
  - `RT_LUGAR_TIPO`. Con «Lugar de teletrabajo», precarga `TELE_DOMICILIO` y se avisa a la comisión por el evento a Axia NOMs.
  - `RT_AVISA`. Si avisa un familiar, RH captura el evento en nombre de la persona.
- **Módulo 9:** consulta por persona y mes de los días en casa pactados y de los días con registro remoto, para el teletrabajo de hecho.
- **Aviso de privacidad (siempre):**
  - dato: lugar de teletrabajo, lista y fotografías sin metadatos;
  - finalidad: validar el lugar;
  - revisión por la comisión, con registro de cada acceso.
- **Módulo H:** se cierran los dos pendientes de su registro: la NOM-037 no aplica al híbrido, y el 330-A mide el tiempo (el cálculo por días se conserva).
- **Capa C8 (clientes sin Axia RH):** las columnas del 5.1 de la NOM-037 en la plantilla de carga usan los nombres del diccionario (`TELETRABAJO_ACTIVO`, `PORC_TIEMPO_DOMICILIO`, `TELE_DOMICILIO`, `TELE_FECHA_INICIO`, `TELE_FECHA_REGRESO`). La plantilla es de Axia NOMs; Axia RH no tiene objeción.

### 3.2 NOM-035
- **Política de prevención de riesgos psicosociales (NOM035-PO):** con `NOM035_POLITICA_PUBLICADA` = Sí, el alta la pone en el portal de la persona con acuse de lectura (difusión del centro, medio «Portal con acuse») y el Anexo 3 lleva su fila.
- **`CENTRO_ACTIVIDAD`:** campo opcional del catálogo de centros. Lo registra Axia Plataforma; ningún documento de Axia RH lo imprime.

### 3.3 Fecha de registro de las ausencias para Axia CYA (A2.6)
La fecha y hora en que el evento entró al sistema: la solicitud de la persona, o la captura de RH cuando RH crea el evento.

---

## 4. Datos nuevos

| Dato | Nivel | Tipo | Qué es |
| --- | --- | --- | --- |
| `FD3_DESCUENTO_PROCEDE` | Calculada (FD-3) | Sí/No | Variante del bloque de daño |
| `FD3_SIN_DESCUENTO_CAUSA` | Calculada (FD-3) | Texto | Causa por la que no procede el descuento |
| `FD3_AUTORIZACION_DOC` | Calculada (FD-3) | Texto | «la carta responsiva» o «el registro de entrega del equipo de protección» |
| `BAJA_CANCELACION` | Evento (módulo 4) | Usuario, fecha y hora, motivo | Cancelación de una baja |
| `BAJA_IMSS_PRESENTADA` | Evento (módulo 4) | Sí/No, sin valor por omisión | Si la baja ya se presentó ante el IMSS |
| `BAJA_DIAS_CLASIFICACION` | Evento (módulo 4) | Tabla por día | Laborado · No laborado por la baja · Falta por confirmar |
| `TELE_FECHA_INICIO` / `TELE_FECHA_REGRESO` | Alta y evento (módulo 5) | Fecha | Inicio y regreso de la modalidad de teletrabajo |
| `TELE_DOMICILIO_NUEVO` | Evento (MOD-1) | Texto | Nuevo lugar de teletrabajo |
| `TELE_T2_ARCHIVO` | Alta | Archivo | Anexo T2 sin Axia NOMs |
| `T1_SILLA_NEGATIVA` / `T1_SILLA_NEGATIVA_MOTIVOS` | Alta | Sí/No / texto | Negativa a la silla de trabajo |
| Tipo de bien en `EQUIPO_DESCRIPCION` | Alta | TIC · Mobiliario · Otro | Para el mantenimiento de la NOM-037 |
| `RT_LUGAR_TIPO` / `RT_AVISA` | Evento (INC-1) | Lista / lista | Lugar del accidente y quién avisó |
| `NOM035_POLITICA_PUBLICADA` | Calculada | Sí/No | Fila del Anexo 3 y publicación en el portal |
| `CENTRO_ACTIVIDAD` | Catálogo de centros | Texto, opcional | Actividad propia del centro |

---

## 5. Casos de prueba

| Caso | Datos | Resultado esperado |
| --- | --- | --- |
| 1. Cancelar baja sin firmas | Baja registrada; convenio sin firmar; sin pago | RH cancela con motivo; documentos «Anulados» con folio; portal reactivado; el finiquito del módulo 6 se cancela; aviso a Consultoría |
| 2. Cancelar baja firmada | Convenio firmado | No aparece el botón; mensaje de reingreso o reinstalación |
| 3. Días entre baja y cancelación | Baja el lunes, cancelación el jueves, sin clasificar los días | No se confirma hasta clasificar martes y miércoles |
| 4. IMSS | `BAJA_IMSS_PRESENTADA` = Sí | Alerta crítica para presentar el reingreso |
| 5. FD-3 con desechable | Guantes desechables, negligencia acreditada | Imprime la negligencia y «No procede descuento por este bien, porque se trata de equipo desechable» |
| 6. FD-3 sin autorización | Arnés con `RE_AUTORIZA_DESCUENTO` = No | «…porque no existe autorización previa de descuento firmada» |
| 7. FD-3 con autorización | Arnés con autorización | Texto con descuento y «el registro de entrega del equipo de protección» |
| 8. Tabla 9.1 | Medida por la conducta 51 | Axia CYA recibe «Sin artículo» y no sugiere curso |
| 9. Inicio de teletrabajo | Alta con módulo T; lugar sin validar | Contrato firmado; `TELE_FECHA_INICIO` no puede ser anterior a la validación; la persona trabaja en el centro mientras tanto |
| 10. Silla | Módulo T sin silla en T1 ni negativa | Aviso a RH; el contrato se genera |
| 11. Accidente en casa | INC-1 con «Lugar de teletrabajo» | `RT_LUGAR` precargado con `TELE_DOMICILIO`; evento a Axia NOMs; el texto de INC-1 no cambia |
| 12. Política NOM-035 | Alta en un centro con NOM035-PO publicada | Fila en el Anexo 3 y política en el portal con acuse |
| 13. Alta hacia Axia CYA | Alta y reingreso | Eventos publicados a Axia NOMs y Axia CYA |

---

## 6. Qué no entra

| Pendiente | Mientras tanto |
| --- | --- |
| Pendientes de Axia RH en el plan anual de cumplimiento | Los lleva el usuario con Axia Plataforma |
| Contador como contacto externo | Las validaciones siguen como están |
| UMA, ISR y subsidio 2027; disposiciones de la STPS del registro electrónico | Se cargan al publicarse |
