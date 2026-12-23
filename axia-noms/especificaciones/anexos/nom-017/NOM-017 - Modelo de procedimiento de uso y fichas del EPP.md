# NOM-017 — Modelo de procedimiento de uso, revisión, reposición, limpieza, limitaciones, mantenimiento, resguardo y disposición final del EPP (NOM017-PU) y fichas por modelo

Conversación NOM-017 · 05/12/2026 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: **aprobado por el usuario el 06/12/2026 (provisional)**.

Base: NOM-017-STPS-2024, 5.6, 6.1 a 6.4 y capítulo 7 (cotejados literalmente el 04/12/2026); RFSST, art. 51, fr. VI; LFT, art. 132, fr. III. Decisiones aplicadas: P6 (procedimiento general y fichas por modelo, en el idioma de la persona), P7 (registro único que hace de resguardo), P9 (reporte con respuesta en NOM017_DIAS_REPORTE) y la decisión del 04/12/2026 de plazos cortos.

---

## 1. Reglas del modelo

1. **Dos piezas.**
   - **Procedimiento general (parte A).** Texto fijo con lo que vale para todo el equipo del centro.
   - **Ficha por modelo (parte B).** Se genera del catálogo (EPP_CATALOGO) con lo propio de cada equipo.

   Juntas cubren los incisos a) a p) del 7.1. Cada inciso que no aplica a un modelo se omite de su ficha; la regla «según aplique» es del propio 7.1.
2. **Se basa en el fabricante (7.1 a).** Cada ficha se arma con la información del fabricante cargada en el catálogo, que una persona confirmó. La Empresa puede agregar indicaciones propias en un campo aparte; se imprimen como «Indicación de la Empresa».
3. **Una versión por centro**, ligada a la selección firmada. Se genera de nuevo cuando la selección agrega o cambia un modelo, o cuando cambia un campo del catálogo que alimenta una ficha.
4. **Idioma (7.1 y 7.2).** Español siempre.
   - Otra lengua cuando alguna persona trabajadora del centro la habla y no habla español (dato del alta, encargo a Axia RH).
   - La traducción la proporciona la Empresa. La plataforma puede proponer una traducción asistida, pero solo se publica después de que una persona que domina la lengua la valida (nombre y fecha).
   - Mientras falte la versión validada, la fila N017-11 queda en «Pendiente».
5. **Disponible para consulta (7.2).**
   - En «Mi equipo» de la Persona Trabajadora, con el visor sin descarga del portal.
   - En la entrega en modo kiosco.
   - Impreso en las áreas de uso obligatorio, si la Empresa lo decide (casilla NOM017_PU_IMPRESO_AREAS; BP).
6. **Acuse.** El procedimiento no lleva una hoja de firmas colectiva. Cada persona acusa el procedimiento y las fichas de su equipo en su hoja de riesgos (NOM017-CR), que remite a ellos. Ese acuse es parte de la prueba que exige la disciplina (P10).
7. **Bloques condicionales.** Descontaminación, uso exclusivo ante agentes infecciosos y ropa contaminada solo se imprimen si el análisis tiene riesgos químicos o biológicos.
8. **Firma.** La firma el representante de la Empresa, porque la obligación es de la Empresa (5.6). La NOM no exige que lo firme quien lo elaboró.
9. **Membrete.** DOC_MEMBRETE = Empresa: lleva el membrete de la Empresa si lo cargó y nunca la marca AEXIS ni Axia (C15).

---

## 2. Modelo NOM017-PU — Parte A: procedimiento general

**PROCEDIMIENTO PARA EL USO, REVISIÓN, REPOSICIÓN, LIMPIEZA, LIMITACIONES, MANTENIMIENTO, RESGUARDO Y DISPOSICIÓN FINAL DEL EQUIPO DE PROTECCIÓN PERSONAL**

Empresa: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}
Versión: {{NOM017_PU_VERSION}} · Fecha: {{NOM017_PU_FECHA}} · Idioma: {{NOM017_PU_IDIOMA}}

**1. Objeto y alcance.** Este procedimiento establece cómo se usa, revisa, repone, limpia, mantiene, resguarda y desecha el equipo de protección personal que la Empresa proporciona a las personas trabajadoras del centro de trabajo, conforme a la Norma Oficial Mexicana NOM-017-STPS-2024. Se complementa con la ficha de cada modelo de equipo, que forma parte de él. Se basa en la información de los fabricantes y en las indicaciones que la Empresa agrega.

**2. Quién hace qué.**
a) **La Empresa** proporciona el equipo sin costo para la Persona Trabajadora, lo repone cuando deja de proteger, capacita en su uso, supervisa que se use y conserva los registros.
b) **La persona responsable de la entrega** entrega y repone el equipo, verifica la talla y el estado del equipo al entregarlo, y lleva el registro de cada entrega, reposición, revisión, limpieza, mantenimiento, resguardo y disposición final.
c) **La persona supervisora** verifica durante la jornada que el equipo se use correctamente, tanto por el personal de la Empresa como por el de los contratistas, y registra lo que observa.
d) **La Persona Trabajadora** participa en la capacitación; usa y cuida el equipo conforme a este procedimiento y a su capacitación; lo revisa antes de iniciar su turno y, cuando su ficha lo indica, durante y al terminar la jornada; e informa de inmediato cuando el equipo ya no la protege.

**3. Entrega y reposición.**
a) El equipo se entrega antes de iniciar las actividades que lo requieren, en la talla y medidas de la Persona Trabajadora, y compatible con los anteojos, auxiliares auditivos, prótesis u otros aparatos que use.
b) Cada entrega y cada reposición se registra con el nombre y la firma de la Persona Trabajadora que recibe y de la persona responsable de la entrega. Ese registro es también el resguardo del equipo.
c) El equipo de uso personal no se presta ni se comparte. Nunca se comparten guantes, calzado, mascarillas, tapones auditivos, ropa de protección ni equipo con riesgo de contagio. El equipo que su ficha señala como compartible se usa solo si está limpio y funciona correctamente.
d) La reposición por desgaste normal, caducidad o fin de la vida útil no tiene costo para la Persona Trabajadora. [SI NOM017_PU_REMITE_RIT]El daño o la pérdida por causa imputable a la Persona Trabajadora se tratan conforme al reglamento interior de trabajo.[FIN SI]

**4. Revisión antes, durante y después del uso.**
a) Antes de iniciar el turno, la Persona Trabajadora revisa su equipo como indica su ficha y comprueba que funciona correctamente.
b) Si la ficha lo indica, lo revisa también durante la jornada y al terminarla.
c) Si la revisión muestra una falla, no usa el equipo en la tarea que lo requiere y lo informa de inmediato (apartado 6).

**5. Cuándo se desecha y se reemplaza.** El equipo se retira y se reemplaza cuando:
a) presenta una falla, defecto, daño, deterioro, desgaste, quemadura o mal funcionamiento que, según el fabricante, no se puede reparar;
b) se cumple su vida útil o su fecha de caducidad, según el fabricante, y
c) sus características de protección pudieron afectarse por un incidente, como un impacto, una descarga eléctrica o el contacto con material incandescente, aunque no se vea dañado.

**6. Reporte y reemplazo inmediato.**
a) La Persona Trabajadora informa que el equipo ya no la protege por la plataforma, con el código del área o con su jefatura inmediata.
b) La persona responsable de la entrega lo repara o lo reemplaza de inmediato. Mientras tanto, la Persona Trabajadora no realiza la tarea que requiere ese equipo.
c) Las reparaciones y el reemplazo de partes se hacen solo con las refacciones que indique el fabricante o el proveedor.
d) Cada reporte y su atención quedan registrados con fecha y hora.

**7. Limpieza.**
a) El equipo se limpia como indica su ficha.
b) Cuando se limpia en el centro de trabajo, por la Persona Trabajadora o por otra persona designada, se usan las sustancias, condiciones y aditamentos que evitan la exposición, el contacto o la contaminación con los materiales y agentes peligrosos que pudiera tener el equipo.

[SI NOM017_PU_QUIMICO_BIOLOGICO]
**8. Descontaminación y uso exclusivo.**
a) El equipo expuesto a sustancias químicas peligrosas o a materiales infectocontagiosos se descontamina o desinfecta después de cada jornada de uso, como indica su ficha y conforme a los procedimientos de seguridad del centro para esas sustancias y materiales.
[SI NOM017_PU_BIOLOGICO]b) El equipo que se usa en contacto con posibles agentes infecciosos es de uso exclusivo para esa actividad.[FIN SI]
[SI NOM017_PU_ROPA_PROTECCION]c) La ropa de protección contaminada con sustancias químicas peligrosas o agentes biológicos se descontamina y lava de forma segura {{NOM017_PU_LAVADO}}. **La Persona Trabajadora nunca la lava en su domicilio ni se la lleva a casa.**[FIN SI]
[FIN SI]

**9. Reacciones adversas.** Si el equipo causa una molestia, irritación, alergia u otra reacción, la Persona Trabajadora lo informa de inmediato. La Empresa adopta las medidas que indica la ficha y, en su caso, proporciona un equipo alternativo que dé la misma protección.

**10. Almacenamiento y resguardo.** Al terminar su uso, el equipo se guarda en el lugar y en la forma que indica su ficha, en recipientes o contenedores especiales cuando el fabricante lo establece, para que no se dañe ni deje de funcionar.

**11. Disposición final.**
a) El equipo obsoleto, caducado, en mal estado, dañado o contaminado se entrega a la persona responsable de la entrega, que lo registra y lo destina a destrucción, manejo especial o, en su caso, confinamiento, para que no vuelva a usarse.
b) El equipo contaminado con sustancias químicas peligrosas o agentes infectocontagiosos que no se puede descontaminar, o que ya no protege, se maneja como residuo sólido o peligroso, según corresponda, con las medidas de seguridad de su ficha.

**12. Visitantes.** En las áreas donde el equipo es obligatorio, la Empresa proporciona a quienes las visitan el equipo indicado para esa área. Se entrega limpio y se recibe de vuelta para su limpieza o disposición, según su ficha.

**13. Consulta.** Este procedimiento y las fichas están disponibles para consulta de las personas trabajadoras en {{NOM017_PU_IDIOMAS}}, en {{NOM017_PU_MEDIOS_CONSULTA}}.

**14. Fichas de los equipos.** Forman parte de este procedimiento las fichas de los modelos siguientes:

| Ficha | Equipo | Fabricante y modelo |
|---|---|---|
| {{FICHA_ID}} | {{AR_EPP_TIPO}} | {{EPP_FABRICANTE}} {{EPP_MODELO}} |

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________
{{REP_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

#### Anexo 1. Diagrama del procedimiento

Resume este procedimiento. Los números entre paréntesis remiten a sus numerales. Si difiere del texto, rige el texto.

[Diagrama: `../diagramas/NOM017-PU.html`]

#### Anexo 2. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica este procedimiento.

| Documento | Para qué se usa y dónde |
|---|---|
| **Leyes y normas** | |
| NOM-017-STPS-2024, Equipo de protección personal-Selección, uso y manejo en los centros de trabajo (DOF 28/03/2025) | Todo el procedimiento |
| Reglamento Federal de Seguridad y Salud en el Trabajo (DOF 13/11/2014) | Entrega, supervisión, capacitación y registros del equipo (2, 3) |
| Ley Federal del Trabajo (DOF 01/04/1970) | Obligación de proporcionar los instrumentos y materiales de trabajo (2 a) |
| **Documentos de los fabricantes** | |
| Información del fabricante de cada equipo | Uso, revisión, vida útil, limpieza, almacenamiento y disposición final (1, 4 a 11 y fichas) |
| **Documentos de la Empresa** | |
| Fichas de los equipos | Indicaciones de cada modelo (14) |
| [SI NOM017_PU_REMITE_RIT]Reglamento Interior de Trabajo | Daño o pérdida por causa imputable a la Persona Trabajadora (3 d)[FIN SI] |
| [SI NOM017_PU_QUIMICO_BIOLOGICO]Procedimientos de seguridad del centro para sustancias químicas y materiales infectocontagiosos | Descontaminación (8 a)[FIN SI] |

> **Nota de Cerebro (23/12/2026, diagrama y documentos de referencia; decisión DR-1 del usuario).** Se agregan, después de la firma de la parte A, el Anexo 1 (diagrama) y el Anexo 2 (documentos de referencia). El recuadro de limpieza menciona la descontaminación solo con NOM017_PU_QUIMICO_BIOLOGICO, igual que el apartado 8. Los apartados 1 a 14 y las fichas no cambian; las fichas no llevan anexos. La traducción validada a otra lengua incluye los dos anexos. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4. Los anexos entran con la siguiente versión del documento; por sí solos no obligan a emitir de nuevo uno ya firmado.

---

## 3. Modelo NOM017-PU — Parte B: ficha por modelo

**FICHA DE USO DEL EQUIPO DE PROTECCIÓN PERSONAL · {{FICHA_ID}}**

Equipo: {{AR_EPP_TIPO}} · Fabricante y modelo: {{EPP_FABRICANTE}} {{EPP_MODELO}}
Se usa en: {{FICHA_PUESTOS_AREAS}}

| Concepto | Contenido | Inciso del 7.1 |
|---|---|---|
| Protege contra | {{EPP_PROTECCION}} | c) |
| Capacidad o grado de protección | {{EPP_GRADO}} | c) |
| Limitaciones | {{EPP_LIMITACIONES}} | c) |
| Cuándo no protege o dónde no se debe usar | {{EPP_NO_PROTEGE}} | d) |
| Cómo se coloca y se usa | {{EPP_USO}} | a) |
| Cómo se revisa antes de usarlo y cómo se comprueba que funciona | {{EPP_VERIFICACION}} | b), g) |
| Qué se revisa durante y después del uso | {{EPP_REVISION_DURANTE_DESPUES}} | g) |
| Vida útil o caducidad | {{EPP_VIDA_UTIL}} | e) 2 |
| Limpieza | {{EPP_LIMPIEZA}} | j) |
| [SI EPP_DESCONTAMINACION]Descontaminación o desinfección[FIN SI] | {{EPP_DESCONTAMINACION}} | i) |
| [SI EPP_MANTENIMIENTO = Sí]Mantenimiento y refacciones[FIN SI] | {{EPP_MANTENIMIENTO_TEXTO}} | l) |
| Almacenamiento | {{EPP_ALMACENAMIENTO}} | m) |
| Posibles reacciones y qué hacer | {{EPP_REACCIONES}} | f) |
| Disposición final | {{EPP_DISPOSICION}} | n), p) |
| Uso | [SI EPP_COMPARTIBLE = No]Personal: no se presta ni se comparte.[FIN SI][SI EPP_COMPARTIBLE = Sí]Compartible: se usa solo limpio y funcionando; se limpia después de cada uso.[FIN SI] | 5.3 d) |
| [SI EPP_INDICACION_EMPRESA]Indicación de la Empresa[FIN SI] | {{EPP_INDICACION_EMPRESA}} | a) |

Fuente: información del fabricante, confirmada el {{EPP_FICHA_CONFIRMADA_FECHA}}.

---

## 4. Notas de redacción

1. **Sin cifras.** Ni plazos de atención ni vida útil en el texto fijo. La vida útil está en la ficha, tal como la da el fabricante. El plazo interno de atención del reporte (NOM017_DIAS_REPORTE) no se imprime: el texto dice «de inmediato», que es lo que exige el 7.1 k).
2. **Lavado de la ropa contaminada (NOM017_PU_LAVADO):** «en el propio centro de trabajo, conforme al procedimiento establecido» o «mediante el servicio especializado contratado por la Empresa». Se elige en la configuración.
3. **Reglamento interior (NOM017_PU_REMITE_RIT).** Sí cuando la Empresa tiene RIT de Axia RH. El texto no cita artículos para no amarrarse a una numeración.
4. **Medios de consulta (NOM017_PU_MEDIOS_CONSULTA):** «la plataforma de la Empresa» y, si aplica, «las áreas donde el equipo es obligatorio».
5. **Lo que no está aquí.** La capacitación (5.9) tiene sus constancias en Axia CYA. La señalización (5.11), su evidencia propia. La supervisión (5.10), su bitácora. El procedimiento solo dice quién supervisa.

---

## 5. Escenarios

| Escenario | Resultado |
|---|---|
| Centro solo con equipo desechable (p. ej., guantes y tapones) | Fichas cortas: sin mantenimiento ni refacciones; registro solo de entrega y reposición (5.12) |
| Centro con riesgo biológico | Se imprime el apartado 8, con uso exclusivo (7.1 h) y descontaminación (i) |
| Ropa de protección contaminada y sin lavandería propia | Configuración «servicio especializado»; sin ese servicio contratado, alerta. El texto no se puede emitir con la opción vacía |
| Persona que solo habla una lengua indígena | Pendiente «Validar la traducción del procedimiento» en la bandeja de RH; N017-11 en «Pendiente» hasta tener la versión validada |
| Cambio de modelo de guantes | Nueva ficha; nueva versión del procedimiento; las personas del puesto reciben pendiente de acuse en su hoja de riesgos y de refuerzo de capacitación (5.9 c) |
| Persona con alergia a un material | Reporte por reacción adversa (apartado 9); equipo alternativo; el ajuste se registra sin datos de salud (EPP_AJUSTE_PERSONA) |
| Equipo que recibió un impacto pero se ve bien | Apartado 5 c): se reemplaza igual; la reposición se registra con motivo «Incidente» |

---

## 6. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM017_PU_VERSION, NOM017_PU_FECHA | Evento (NOM017_PU) | Consecutivo / fecha | Encabezado; N017-11 |
| NOM017_PU_IDIOMA, NOM017_PU_IDIOMAS | Evento / derivada | Español por omisión; las demás lenguas, con traducción validada (persona y fecha) | 7.1 y 7.2 |
| NOM017_PU_TRADUCCION | Evento (por lengua) | Archivo o texto, propuesta asistida (Sí/No), validó (nombre), fecha | Publicación de la versión en esa lengua |
| NOM017_PU_IMPRESO_AREAS | Configuración NOMs (centro) | Sí/No; No por omisión (BP) | Apartado 13; tarea de colocar copias |
| NOM017_PU_MEDIOS_CONSULTA | Derivada | Texto según NOM017_PU_IMPRESO_AREAS | Apartado 13 |
| NOM017_PU_QUIMICO_BIOLOGICO, NOM017_PU_BIOLOGICO | Derivadas del análisis firmado | Sí si hay filas con riesgo químico o biológico / biológico | Apartado 8 |
| NOM017_PU_ROPA_PROTECCION | Derivada de la selección | Sí si hay ropa de protección con riesgo químico o biológico | Apartado 8 c) |
| NOM017_PU_LAVADO | Configuración NOMs (centro) | En el centro / Servicio especializado; obligatoria con NOM017_PU_ROPA_PROTECCION = Sí | Apartado 8 c) |
| NOM017_PU_REMITE_RIT | Derivada | Sí si la Empresa tiene RIT vigente en Axia RH | Apartado 3 d) |
| FICHA_ID, FICHA_PUESTOS_AREAS | Derivadas | Clave por modelo; puestos y áreas de la selección | Parte B |
| Campos nuevos de EPP_CATALOGO | EPP_CATALOGO | EPP_GRADO, EPP_NO_PROTEGE, EPP_USO, EPP_VERIFICACION, EPP_REVISION_DURANTE_DESPUES, EPP_VIDA_UTIL, EPP_LIMPIEZA, EPP_DESCONTAMINACION, EPP_MANTENIMIENTO_TEXTO, EPP_ALMACENAMIENTO, EPP_REACCIONES, EPP_DISPOSICION, EPP_INDICACION_EMPRESA (opcional), EPP_FICHA_CONFIRMADA_FECHA. Texto; los del fabricante se proponen con la carga asistida y siempre los confirma una persona | Parte B |
| Reutilizadas | — | PATRON_RAZON_SOCIAL, CENTRO_NOMBRE, CENTRO_DOMICILIO, REP_NOMBRE, LUGAR_FIRMA, FECHA_FIRMA, AR_EPP_TIPO, EPP_FABRICANTE, EPP_MODELO, EPP_PROTECCION, EPP_LIMITACIONES, EPP_COMPARTIBLE, EPP_MANTENIMIENTO | — |

**Reglas:**
- No se emite si una ficha no tiene confirmados los campos obligatorios: protección, limitaciones, cuándo no protege, verificación, limpieza, almacenamiento y disposición.
- DOC_MEMBRETE = Empresa, para la parte A y las fichas.
- Firma electrónica: código NOM017-PU (representante), encargo a Axia Plataforma.
- Al emitir una versión nueva, las personas de los puestos afectados reciben el pendiente de acuse en su hoja de riesgos (NOM017-CR) dentro de NOM017_DIAS_COMUNICACION.
