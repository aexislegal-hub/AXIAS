# NOM-017 — Modelos de hoja de riesgos del puesto (NOM017-CR) y registro de equipo de protección personal (NOM017-RE)

Conversación NOM-017 · 06/12/2026; actualizado el 18/12/2026 con la especificación v1.2 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: **aprobado por el usuario el 06/12/2026 (provisional)**; la autorización de descuento es decisión del usuario del 07/12/2026 y el valor de reposición solo en equipo reutilizable, respuesta A3.3 de la corrida 4 (09/12/2026).

Base: NOM-017-STPS-2024, 5.3 c) y e), 5.7, 5.12 y 6.1 a 6.4 (cotejados literalmente el 04/12/2026); RFSST, art. 51, fr. IV, IX y XI; LFT, art. 132, fr. III; RIT de Axia RH, arts. 44 a 46. Decisiones aplicadas:
- P7 y C-017-2: registro único que hace de resguardo, sin cambiar el RIT.
- P10: prueba previa a la disciplina.
- P12: paquete de nuevo ingreso.
- Tallas: se capturan en la entrega.
- Entrega y acuse dentro del alta (04/12/2026).
- DOC_MEMBRETE = Empresa (05/12/2026).
- Autorización de descuento con firma propia en el RE (07/12/2026, encargo de Axia RH).
- Valor de reposición solo en equipo reutilizable (09/12/2026).

---

## 1. Reglas comunes

1. **Para quién.** Solo para personas trabajadoras de puestos o áreas con equipo determinado en el análisis firmado (AR_REQUIERE = Sí).
2. **Cuándo se generan.** Los dos documentos nacen juntos en el paquete de P12:
   - **alta, reingreso o cambio** de puesto, área o lugar de prestación: dentro del flujo del alta o del cambio en Axia RH;
   - **nueva versión del análisis o del procedimiento** que cambia el equipo de la persona: solo una CR nueva, en NOM017_DIAS_COMUNICACION.
   - El RE se genera, además, en cada evento del equipo (reposición, revisión, limpieza, mantenimiento, resguardo, devolución o disposición final).
3. **Firma de la Persona Trabajadora.** Sigue su FIRMA_MODALIDAD (Axia RH):
   - **Electrónica:** FES con código de un solo uso al correo o al celular, en su teléfono o tecleado en el kiosco.
   - **Autógrafa:** en papel, con carga del documento firmado.
   - **Hoja de riesgos (CR):** se firma con código de un solo uso (FES), con e.firma o en papel impreso, según la FIRMA_MODALIDAD y el TIPO_FIRMA de la persona (decisión del usuario, 06/12/2026). No admite trazo.
   - **Firma con trazo en tableta** (decisión del usuario, 06/12/2026): se permite **solo en el RE**, con estos candados de atribución:
     - identificación previa de la persona (QR del gafete o número de empleado);
     - presencia y firma, en el mismo acto, de quien entrega (RH o responsable de entrega);
     - fecha y hora del servidor, hash del documento y bitácora;
     - puesta a disposición en el portal con confirmación.

     No se captura la presión ni la velocidad del trazo, para no tratar datos biométricos. Hoy no existe en la especificación de firma electrónica: se pide como encargo. Mientras no exista, se usa FES o papel.
4. **Negativa a firmar.**
   - **CR:** se pone a disposición en el portal de la persona y al correo solo va un aviso (regla de Axia Plataforma del 05/12/2026).
   - **RE:** el equipo **se entrega de todos modos**, porque nadie trabaja expuesto sin él, y se registra la negativa.
   - **Testigos:** en los dos casos, la negativa se documenta con dos testigos, como en las demás constancias de la familia.
5. **Lectura asistida.** Si la persona lo pide, o no sabe leer, o no habla español y aún no hay versión validada en su lengua, quien entrega lee y explica la hoja. Se anota quién lo hizo y en qué lengua (CR_LECTURA_ASISTIDA). Es buena práctica y fortalece el acuse.
6. **Sin datos de salud.** El ajuste del equipo por características físicas o discapacidad (5.3 e) se describe como ajuste del equipo, nunca como condición, y solo lo ven RH y el responsable de entrega.
7. **Membrete.** DOC_MEMBRETE = Empresa en los dos.

---

## 2. Hoja de riesgos (NOM017-CR): reglas

1. **Contenido** tomado del análisis firmado:
   - los riesgos del puesto (apartado 3 del AR);
   - los de las áreas de uso obligatorio donde trabaja la persona (apartado 4 del AR);
   - el equipo que le corresponde.

   No se escribe nada a mano.
2. **«Qué puede pasar si no se protege».** Es buena práctica (aprobada en la depuración del 04/12/2026) y sostiene la disciplina. Cada fila del análisis tiene un campo AR_CONSECUENCIA en lenguaje sencillo, sugerido por un catálogo según el tipo de riesgo y la región y editable. Es un **campo nuevo en NOM017_AR_FILA**: no se imprime en el análisis y no cambia su texto aprobado.
3. **Remite al procedimiento** y a las fichas de su equipo, y la firma abarca los tres (P10). No se repite el procedimiento.
4. **Capacitación pendiente.** Si la persona aún no tiene constancia, la hoja dice la fecha programada y que no realiza las tareas que requieren el equipo antes de recibirla (5.9 b). NOM017_APTA_EXPUESTA sigue en No hasta la constancia.
5. **Una hoja vigente por persona.** La versión nueva sustituye a la anterior, que se conserva. El pendiente de acuse se cierra con la firma de la versión vigente.

## 3. Modelo NOM017-CR

**HOJA DE RIESGOS Y EQUIPO DE PROTECCIÓN PERSONAL DEL PUESTO**

Empresa: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}}
Persona Trabajadora: {{TRAB_NOMBRE}}
Puesto: {{PUESTO}} · Área: {{AREA}}
Análisis de riesgos: versión {{NOM017_AR_VERSION}} del {{NOM017_AR_FECHA_EVALUACION}} · Hoja: versión {{NOM017_CR_VERSION}} del {{NOM017_CR_FECHA}}

**1. Objeto.** La Empresa informa a la Persona Trabajadora los riesgos a los que está expuesta en su puesto y en las áreas donde trabaja, y el equipo de protección personal que debe usar, con base en el análisis de riesgos del centro de trabajo.

**2. Riesgos de su puesto y equipo que debe usar.**

| Actividad | Riesgo | Parte del cuerpo expuesta | Qué puede pasar si no se protege | Equipo que debe usar |
|---|---|---|---|---|
| {{AR_ACTIVIDAD}} | {{AR_RIESGO}} | {{AR_REGION}} | {{AR_CONSECUENCIA}} | {{AR_EPP_TIPO}} |

[SI la persona trabaja en áreas de uso obligatorio]
**3. Áreas donde el equipo es obligatorio.** Para entrar a las áreas siguientes debe usar el equipo indicado, aunque su puesto no lo requiera en otras áreas:

| Área | Riesgo | Qué puede pasar si no se protege | Equipo obligatorio |
|---|---|---|---|
| {{AR_AREA}} | {{AR_RIESGO}} | {{AR_CONSECUENCIA}} | {{AR_EPP_TIPO}} |
[FIN SI]

**4. Cómo se usa y se cuida el equipo.** El uso, la revisión, la reposición, la limpieza, las limitaciones, el mantenimiento, el resguardo y la disposición final de su equipo están en el procedimiento del centro de trabajo, versión {{NOM017_PU_VERSION}}, y en las fichas {{CR_FICHAS}}. Puede consultarlos en todo momento en {{NOM017_PU_MEDIOS_CONSULTA}}.

**5. Lo que corresponde a la Persona Trabajadora.**
a) Participar en la capacitación sobre el equipo.
b) Usar y cuidar el equipo conforme al procedimiento, las fichas y la capacitación recibida.
c) Revisar el equipo antes de iniciar su turno y, cuando su ficha lo indique, durante la jornada y al terminarla.
d) Informar de inmediato, {{CR_MEDIOS_REPORTE}}, cuando el equipo ya no la proteja, y no realizar la tarea que lo requiere hasta que se le repare o reemplace.

**6. Lo que corresponde a la Empresa.** Entregarle el equipo sin costo, en su talla y medidas, antes de iniciar las actividades que lo requieren; reponerlo cuando deje de proteger; capacitarla en su uso, y supervisar que se use.
[SI NOM017_APTA_EXPUESTA = No por capacitación]Su capacitación en el uso del equipo está programada para el {{CR_CAPACITACION_FECHA}}. Antes de recibirla no debe realizar las actividades que requieren este equipo.[FIN SI]

**7. Importancia.** No usar el equipo, o usarlo incompleto, la expone a los daños que se describen en esta hoja y es un incumplimiento de las medidas de seguridad de la Empresa[SI NOM017_PU_REMITE_RIT], que el reglamento interior de trabajo sanciona[FIN SI].

**Acuse.** Recibí esta hoja y tengo a mi disposición el procedimiento y las fichas de mi equipo.
[SI CR_LECTURA_ASISTIDA]Esta hoja se leyó y se explicó a la Persona Trabajadora en {{CR_LECTURA_LENGUA}} por {{CR_LECTURA_NOMBRE}}.[FIN SI]

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________
{{TRAB_NOMBRE}}
Persona Trabajadora

Entregó por la Empresa: {{CR_ENTREGO_NOMBRE}}

[SI CR_NEGATIVA]
**Constancia de negativa.** El {{CR_NEGATIVA_FECHA}}, la Persona Trabajadora recibió esta hoja y se negó a firmar el acuse. La hoja quedó a su disposición en su portal electrónico. Lo hacen constar:

______________________________          ______________________________
{{CR_TESTIGO_1}}                                 {{CR_TESTIGO_2}}
Testigo                                          Testigo
[FIN SI]

---

## 4. Registro de equipo (NOM017-RE): reglas

1. **Un formato para todos los tipos del 5.12:** entrega, reposición, revisión, limpieza, mantenimiento, resguardo y disposición final. Se agrega **devolución**, que en el documento se imprime como «Resguardo: devolución a la Empresa» para no salirse de la lista del 5.12 d).
2. **Desechables (5.12, segundo supuesto):** solo entrega y reposición. Pueden registrarse como **dotación periódica** (una firma por dotación, por turno o por semana, con lo entregado en ella).
3. **Resguardo del RIT 44 sin cambiar el RIT.** En entrega y reposición, el registro describe cada bien, su estado y su valor de reposición, que es lo que el art. 44 pide al resguardo.
   - El valor se precarga del catálogo (EPP_VALOR_REPOSICION) y es editable.
   - Es obligatorio en equipo reutilizable cuando la Empresa tiene RIT de Axia RH (NOM017_PU_REMITE_RIT = Sí).
   - En equipo desechable no se pide ni se imprime: no hay descuento posible por él. EPP_VALOR_REPOSICION puede seguir en el catálogo para inventario.
   - En el formato de daño o pérdida del RIT, los datos del bien se toman de este registro (sección 8).
4. **Reposición por desgaste.** El RIT 45 pide entregar el bien desgastado. El registro marca si se recibió el equipo anterior y su destino; si no se recibió, se anota el motivo. **No se condiciona la reposición a la devolución**: el equipo nuevo se entrega igual.
5. **Verificación en la entrega (5.3 c y e):** talla y medidas; compatibilidad con anteojos, auxiliares auditivos, prótesis u otros aparatos; ajuste, si lo hay. Las tres casillas son obligatorias para firmar.
6. **Sin costo (LFT 132, fr. III).** El registro no admite cargo a la Persona Trabajadora. El descuento solo procede por el camino del RIT 46 (reconocimiento o investigación) y se tramita en Axia RH, nunca aquí.

   **Autorización de descuento.** La regla «sin costo» se completa con una autorización previa: en entrega y reposición de equipo **reutilizable** con RE_VALOR_REPOSICION, el registro ofrece un bloque con **firma propia** de la Persona Trabajadora, aparte de la firma de recibido (modelo, después del párrafo de recepción).
   - RE_AUTORIZA_DESCUENTO (Sí/No, **sin valor por omisión**) guarda si la firmó.
   - Si no la firma, el equipo se entrega igual, se registra No y no hay descuento posible por ese registro.
   - Con firma electrónica sigue FIRMA_MODALIDAD; en papel o con trazo en tableta, firma propia junto al bloque.
   - El descuento solo procede por pérdida o daño por dolo o negligencia, establecidos conforme al RIT, y lo tramita Axia RH: su FD-3 solo ofrece el bloque de descuento con RE_AUTORIZA_DESCUENTO = Sí.
   - Fundamento del bloque: el RIT de Axia RH, art. 27, pide autorización previa en el resguardo, y este registro es el resguardo del equipo de protección.
7. **Firmas (5.12 f y g):**
   - la Persona Trabajadora que recibe o, en devolución y disposición, la que entrega el equipo;
   - el responsable de entregar el equipo y llevar el registro;
   - en revisión, limpieza o mantenimiento sin persona usuaria presente (por ejemplo, equipo compartible o de visitantes), firma solo el responsable.

## 5. Modelo NOM017-RE

**REGISTRO DE EQUIPO DE PROTECCIÓN PERSONAL**

Razón social: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}} · Domicilio: {{CENTRO_DOMICILIO_COMPLETO}}
Folio: {{RE_FOLIO}} · Fecha: {{RE_FECHA}}
Tipo de registro: {{RE_TIPO_IMPRESO}}
[SI RE_DOTACION]Dotación del {{RE_PERIODO_INICIO}} al {{RE_PERIODO_FIN}}.[FIN SI]

[SI hay persona usuaria]Persona Trabajadora: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}[FIN SI]

| Equipo | Fabricante y modelo | Lote o serie | Talla | Cantidad | Estado | [SI hay equipo reutilizable con RE_VALOR_REPOSICION]Valor de reposición[FIN SI] |
|---|---|---|---|---|---|---|
| {{AR_EPP_TIPO}} | {{EPP_FABRICANTE}} {{EPP_MODELO}} | {{RE_IDENTIFICACION}} | {{RE_TALLA}} | {{RE_CANTIDAD}} | {{RE_ESTADO}} | [SI hay equipo reutilizable con RE_VALOR_REPOSICION]{{RE_VALOR_REPOSICION}}[FIN SI] |

[SI RE_TIPO = Reposición]
Motivo de la reposición: {{RE_MOTIVO}}. Equipo anterior: [SI RE_ANTERIOR_RECIBIDO = Sí]se recibió y se destinó a {{RE_ANTERIOR_DESTINO}}.[FIN SI][SI RE_ANTERIOR_RECIBIDO = No]no se recibió: {{RE_ANTERIOR_MOTIVO}}.[FIN SI]
[FIN SI]

[SI RE_TIPO = Entrega o Reposición]
Verificación al entregar: talla y medidas acordes a la Persona Trabajadora: {{RE_VERIF_TALLA}}; compatible con su trabajo y con los aparatos que usa: {{RE_VERIF_COMPATIBLE}}[SI EPP_AJUSTE]; ajuste: {{EPP_AJUSTE_DESCRIPCION}}[FIN SI].

La Persona Trabajadora recibe el equipo descrito, en buen estado y sin costo, y lo usará y cuidará conforme al procedimiento, las fichas y la capacitación recibida. Este registro es también el resguardo del equipo.
[FIN SI]

[SI RE_TIPO = Entrega o Reposición y el equipo es reutilizable y hay RE_VALOR_REPOSICION]
**Autorización de descuento.** Autorizo a la Empresa a descontar de mi salario el valor de reposición del equipo reutilizable descrito en este registro que pierda o dañe por mi dolo o negligencia, únicamente cuando mi responsabilidad haya quedado establecida conforme al procedimiento del Reglamento Interior de Trabajo, por mi reconocimiento escrito o por determinación del órgano que el Reglamento señala. El valor será el de reposición indicado en este registro, ajustado por su desgaste al momento de la pérdida o el daño. No procede descuento por el desgaste normal, por caso fortuito o fuerza mayor, por la mala calidad del equipo ni por equipo desechable. El descuento se hará dentro de los límites que fija la ley.

[SI RE_AUTORIZA_DESCUENTO = Sí]
______________________________
{{TRAB_NOMBRE}}
Firma de la autorización de descuento
[FIN SI]
[SI RE_AUTORIZA_DESCUENTO = No]
La Persona Trabajadora no firmó la autorización de descuento.
[FIN SI]
[FIN SI]

[SI RE_TIPO = Revisión, Limpieza o Mantenimiento]
Resultado: {{RE_RESULTADO}}. [SI RE_ACCION]Acción realizada: {{RE_ACCION}}.[FIN SI] Realizó: {{RE_REALIZO}}.
[FIN SI]

[SI RE_TIPO = Devolución]
La Persona Trabajadora devuelve a la Empresa el equipo descrito, en el estado indicado. [SI RE_DESTINO]Destino: {{RE_DESTINO}}.[FIN SI]
[FIN SI]

[SI RE_TIPO = Disposición final]
Destino: {{RE_DESTINO}}, para que el equipo no vuelva a usarse. [SI RE_DESTINO_EVIDENCIA]Evidencia: {{RE_DESTINO_EVIDENCIA}}.[FIN SI]
[FIN SI]

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

[SI hay persona usuaria]
______________________________          ______________________________
{{TRAB_NOMBRE}}                                  {{RE_RESPONSABLE_NOMBRE}}
Persona Trabajadora                              Responsable de entregar el equipo
                                                 y llevar el registro
[FIN SI]
[SI no hay persona usuaria]
______________________________
{{RE_RESPONSABLE_NOMBRE}}
Responsable de entregar el equipo y llevar el registro
[FIN SI]

[SI RE_NEGATIVA]
**Constancia de negativa.** El {{RE_NEGATIVA_FECHA}}, la Persona Trabajadora recibió el equipo descrito y se negó a firmar este registro. Lo hacen constar:

______________________________          ______________________________
{{RE_TESTIGO_1}}                                 {{RE_TESTIGO_2}}
Testigo                                          Testigo
[FIN SI]

---

## 6. Notas de redacción

1. **Tipo impreso (RE_TIPO_IMPRESO).** Entrega, Reposición, Revisión, Limpieza, Mantenimiento, Resguardo, Disposición final; la devolución se imprime «Resguardo: devolución a la Empresa».
2. **Domicilio completo (5.12 b).** Calle, número, colonia, código postal, municipio y entidad. Sale de CENTRO_DOMICILIO; si le falta un dato, el registro no se emite y se abre un pendiente para Axia RH.
3. **Estado (RE_ESTADO).** Catálogo: Nuevo · Usado en buen estado · Dañado · Caducado · Contaminado. En entrega y reposición solo Nuevo o Usado en buen estado (este último, solo para equipo compartible o de visitantes).
4. **Destino (RE_DESTINO, RE_ANTERIOR_DESTINO).** Catálogo: Reasignación (solo equipo compartible en buen estado) · Destrucción · Manejo especial · Residuo peligroso · Confinamiento (7.1 n y p).
5. **Medios de reporte (CR_MEDIOS_REPORTE).** «por la plataforma, con el código del área o con su jefatura inmediata», según lo que tenga el centro. Es coherente con el RIT 45 (reporte a la jefatura el mismo día).
6. **Sin cifras.** Ni plazos ni valores en el texto fijo: el valor de reposición es un dato por fila.
8. **Columna «Valor de reposición».** Se imprime solo si el registro tiene al menos un equipo reutilizable con valor; en las filas de equipo desechable de ese mismo registro la celda queda vacía. En una dotación de desechables la columna no aparece.
9. **Autorización de descuento.** Texto literal del encargo de Axia RH (decisión del usuario del 07/12/2026); no se corrige su redacción. Va después del párrafo de recepción y antes de lugar y fecha.
7. **Primera persona en el acuse.** El acuse de la CR y la autorización de descuento del RE van en primera persona porque los firma la Persona Trabajadora; el resto del documento va en tercera.

---

## 7. Cómo se ven en la plataforma

**En el alta (Axia RH).**
- Después del contrato y antes del kit de cierre aparece el bloque «Equipo de protección».
- Muestra la hoja de riesgos (vista previa) y lo que se le entrega por puesto. El responsable de entrega o RH captura la talla y las tres verificaciones.
- La Persona Trabajadora firma la CR y el RE juntos, según su FIRMA_MODALIDAD.
- Si el puesto no tiene análisis firmado, el bloque dice «Todavía no aplica: falta el análisis de riesgos del centro» y abre el pendiente para el responsable de la NOM-017. **No detiene el alta.**

**En el almacén (modo kiosco).**
1. Identificación con QR, número de empleado o nombre.
2. Equipo que le toca, con su talla anterior.
3. Motivo y cantidad.
4. Verificación.
5. Firma de recibido: FES con código o, cuando exista, trazo en la tableta.
6. Autorización de descuento, solo con equipo reutilizable con valor: pantalla aparte, con «Firmar la autorización» y «No firmar», del mismo peso y sin opción marcada.
7. Registro generado.

En una reposición, la pantalla pregunta por el equipo anterior y su destino.

**En el portal de la Persona Trabajadora («Mi equipo»).**
- Pendiente «Firma tu hoja de riesgos» y pendiente «Firma la recepción de tu equipo» si no firmó en el kiosco.
- Ambos documentos en el visor sin descarga.

**En la ronda del supervisor.** Ante un uso incorrecto, el sistema consulta el último RE de entrega de ese equipo y la CR vigente de la persona (P10).

---

## 8. Escenarios

| Escenario | Resultado |
|---|---|
| Alta de una persona en un puesto con equipo | CR y RE dentro del alta; NOM017_APTA_EXPUESTA = No hasta la constancia de capacitación |
| Alta en un puesto sin análisis firmado | El alta sigue; bloque «Todavía no aplica»; pendiente para hacer el análisis |
| La persona no tiene celular en el almacén y su modalidad es electrónica | Se le envía el código al correo y lo teclea; si no puede, firma en papel y se carga. Encargo de firma con trazo en tableta |
| La persona se niega a firmar la recepción | Se entrega el equipo; constancia de negativa con dos testigos; aviso a RH |
| Reposición por desgaste sin devolver el anterior | Se entrega el nuevo; se anota el motivo de la no devolución; si hay indicios de negligencia, RH decide si abre la investigación del RIT 46 en Axia RH |
| Guantes desechables de uso diario | Dotación semanal con una firma por dotación; sin valor de reposición ni autorización de descuento |
| Entrega de un arnés; la persona firma la autorización | El RE lleva el bloque con su firma propia; RE_AUTORIZA_DESCUENTO = Sí |
| Entrega de un arnés; la persona no firma la autorización | Se entrega el equipo; el RE imprime que no la firmó; RE_AUTORIZA_DESCUENTO = No; no hay descuento posible por ese registro |
| Revisión mensual de arneses compartibles | RE de revisión por equipo, sin persona usuaria; firma el responsable |
| Daño o pérdida que RH investiga | El formato de daño o pérdida del RIT toma descripción, modelo y serie, fecha, estado y valor de este registro |
| Baja de la persona con equipo reutilizable en su poder | El acta de devolución de la baja (Axia RH) lista el equipo vigente marcado para devolución en el catálogo; se registra la devolución |
| Nueva versión del análisis que cambia el equipo del puesto | CR nueva a cada persona del puesto en NOM017_DIAS_COMUNICACION; entrega del equipo nuevo; refuerzo de capacitación |
| Persona que no habla español sin versión validada | Lectura asistida en su lengua, con nombre de quien la hizo |

---

## 9. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM017_CR_VERSION, NOM017_CR_FECHA | Evento (NOM017_CR, por persona) | Consecutivo por persona / fecha | N017-12; P10 |
| CR_AREAS | Derivada | Áreas de uso obligatorio donde trabaja la persona (por su puesto y área) | Apartado 3 de la CR |
| CR_FICHAS | Derivada | FICHA_ID de los modelos de su equipo | Apartado 4 |
| CR_MEDIOS_REPORTE | Derivada (centro) | Texto según los medios activos (plataforma, QR, jefatura) | Apartado 5 d) |
| CR_CAPACITACION_FECHA | Derivada de Axia CYA | Fecha programada del curso | Apartado 6 |
| CR_ENTREGO_NOMBRE | Evento | Persona que entregó (RH o responsable de entrega) | Pie de la CR |
| CR_LECTURA_ASISTIDA, CR_LECTURA_LENGUA, CR_LECTURA_NOMBRE | Evento | Sí/No; lengua; nombre | Acuse |
| CR_NEGATIVA, CR_NEGATIVA_FECHA, CR_TESTIGO_1, CR_TESTIGO_2 | Evento | Sí/No; fecha; dos testigos obligatorios con Sí | Constancia de negativa; aviso a RH |
| AR_CONSECUENCIA | Evento (fila de NOM017_AR_FILA) | Texto sencillo, sugerido por CONSECUENCIAS_RIESGO según el tipo de riesgo y la región y editable; obligatorio con AR_REQUIERE = Sí; no se imprime en el análisis | CR |
| CONSECUENCIAS_RIESGO | Plataforma | Catálogo con vigencia: tipo de riesgo, región, consecuencia sugerida | AR_CONSECUENCIA |
| RE_FOLIO, RE_FECHA | Evento (EPP_REGISTRO) | Consecutivo por centro / fecha | 5.12 e) |
| RE_TIPO, RE_TIPO_IMPRESO | Evento / derivada | Entrega · Reposición · Revisión · Limpieza · Mantenimiento · Resguardo · Devolución · Disposición final; los desechables solo admiten Entrega y Reposición | 5.12 d) |
| RE_DOTACION, RE_PERIODO_INICIO, RE_PERIODO_FIN | Evento | Sí/No; fechas; solo para desechables | Dotación periódica |
| RE_IDENTIFICACION | Evento | Lote o número de serie; opcional para desechables | RE; BIEN_IDENTIFICACION |
| RE_TALLA, RE_CANTIDAD | Evento | Talla del catálogo del modelo; entero > 0 | RE; EPP_TALLA_ULTIMA |
| RE_ESTADO | Evento | Catálogo de la nota 3 | RE; BIEN_ESTADO_ENTREGA |
| RE_AUTORIZA_DESCUENTO (07/12/2026) | Evento (registro) | Sí / No, sin valor por omisión; solo en Entrega o Reposición de equipo reutilizable con RE_VALOR_REPOSICION; firma propia, aparte de la de recibido | Axia RH: FD-3 ofrece el bloque de descuento solo con Sí |
| RE_VALOR_REPOSICION | Evento | Moneda; precarga de EPP_VALOR_REPOSICION; obligatorio en entrega y reposición de equipo reutilizable con NOM017_PU_REMITE_RIT = Sí; en desechables no se pide ni se imprime | Resguardo (RIT 44); BIEN_VALOR_REPOSICION |
| RE_MOTIVO | Evento | Desgaste normal · Daño · Caducidad o vida útil · Pérdida · Cambio de modelo · Incidente | Reposición; alerta a RH con Daño o Pérdida |
| RE_ANTERIOR_RECIBIDO, RE_ANTERIOR_DESTINO, RE_ANTERIOR_MOTIVO | Evento | Sí/No; destino del catálogo; texto obligatorio con No | Reposición (RIT 45) |
| RE_VERIF_TALLA, RE_VERIF_COMPATIBLE | Evento | Sí obligatorio para firmar | 5.3 c) |
| EPP_AJUSTE, EPP_AJUSTE_DESCRIPCION | Evento (EPP_AJUSTE_PERSONA); acceso restringido | Sí/No; descripción del ajuste del equipo, sin condición | 5.3 e) |
| RE_RESULTADO, RE_ACCION, RE_REALIZO | Evento | Texto; persona | Revisión, limpieza y mantenimiento |
| RE_DESTINO, RE_DESTINO_EVIDENCIA | Evento | Catálogo de la nota 4; archivo opcional | Devolución y disposición final |
| RE_RESPONSABLE_NOMBRE | Derivada | Persona con la figura «Responsable de entrega de EPP» que registra | 5.12 g) |
| RE_NEGATIVA, RE_NEGATIVA_FECHA, RE_TESTIGO_1, RE_TESTIGO_2 | Evento | Igual que en la CR | Constancia de negativa |
| CENTRO_DOMICILIO_COMPLETO | Derivada de CENTRO_DOMICILIO | Todos los componentes; si falta uno, no se emite | 5.12 b) |
| EPP_VALOR_REPOSICION, EPP_REQUIERE_DEVOLUCION | EPP_CATALOGO (campos nuevos) | Moneda; Sí/No (Sí para equipo reutilizable de uso personal, como arneses) | Precarga del valor; acta de devolución en la baja |
| Reutilizadas | — | PATRON_RAZON_SOCIAL, CENTRO_NOMBRE, CENTRO_DOMICILIO, TRAB_NOMBRE, PUESTO, AREA, FIRMA_MODALIDAD, LUGAR_FIRMA, FECHA_FIRMA, NOM017_AR_VERSION, NOM017_AR_FECHA_EVALUACION, NOM017_PU_VERSION, NOM017_PU_MEDIOS_CONSULTA, NOM017_PU_REMITE_RIT, AR_* | — |

**Lectura desde el RIT (formato de daño o pérdida) cuando el bien es EPP:**

| Variable del RIT | Se toma de |
|---|---|
| BIEN_DESCRIPCION | AR_EPP_TIPO del registro |
| BIEN_IDENTIFICACION | EPP_FABRICANTE, EPP_MODELO y RE_IDENTIFICACION |
| RESGUARDO_FECHA | RE_FECHA de la última entrega o reposición de ese equipo |
| BIEN_ESTADO_ENTREGA | RE_ESTADO de esa entrega |
| BIEN_VALOR_REPOSICION | RE_VALOR_REPOSICION de esa entrega |

**Reglas:**
- Firma electrónica: códigos NOM017-CR (Persona Trabajadora) y NOM017-RE (Persona Trabajadora y responsable de entrega), según FIRMA_MODALIDAD. En el alta, dentro del mismo paquete de firma.
- Firmar el RE de entrega de todo el equipo del puesto, la CR vigente y tener la constancia de capacitación pone NOM017_APTA_EXPUESTA = Sí.
- Una reposición con motivo Daño o Pérdida avisa a RH. Abrir o no la investigación es decisión de RH en Axia RH; el sistema no la abre solo.
- Conservación: la de P11 (durante la relación y dos años después) para CR y RE.

**Encargos que salen de este documento:**
- **Axia RH (por conducto del Cerebro):**
  - formato de daño o pérdida del RIT: leer los BIEN_* de EPP_REGISTRO cuando el bien es EPP (ya pedido; aquí va la tabla de equivalencias);
  - acta de devolución de la baja (módulo 4): listar el equipo vigente con EPP_REQUIERE_DEVOLUCION = Sí;
  - bloque «Equipo de protección» en el flujo del alta y del cambio de puesto.
- **Firma electrónica (Axia Plataforma):** firma con trazo en tableta para las entregas en el almacén, como opción de FIRMA_MODALIDAD o como modalidad propia de NOM017-RE, con la evidencia que esa conversación defina.
