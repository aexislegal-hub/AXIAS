# Corte - Entrevista inicial

Conversación «Entrevista inicial» · 06/12/2026 · Aprobaciones provisionales hasta la revisión final.

Base revisada: `axia-plataforma/especificaciones/entrevista-inicial.md` v1.0 (05/12/2026), sección 18 de `especificaciones/usuarios-y-perfiles.md` (v1.2), decisión 45 del corte de «Usuarios y perfiles» y diccionario único v1.10. Las 172 variables que usa la especificación v1.0 existen en el diccionario; las claves CSF, CURP_PF, PODER, EFIRMA_REP, IMSS, REPSE, CLIENTE_SE, SINDICATO, RIT_ANT, FONACOT, MEMBRETE y PLANTILLA son claves internas de DOC_EMPRESA_TIPO, no variables.

Esta conversación no cambia los documentos fuente ni el candado por documento de la v1.0. Cambia lo que pasa alrededor de la validación de documentos y de la confirmación del cliente, convierte la sección de puestos en una configuración de puestos y quita o difiere preguntas que no hacen falta en la entrevista (E11 a E14).

---

## 1. DECISIONES (06/12/2026)

**E1. (Aprobada) Segregación: lo que captura Consultoría lo confirma el cliente.**
- Consultoría puede contestar secciones y subir documentos por el cliente (usuarios, 18.3), pero lo que captura queda «Por confirmar» hasta que el Administrador de la Empresa lo confirma en la pantalla «Revisa lo que capturó tu consultor».
- Mientras esté «Por confirmar», el dato no cuenta para el candado (usuarios, 18.7).
- Consultoría no valida un documento que ella misma subió: lo valida otro usuario de Consultoría o Administración AEXIS. Si la Empresa solo tiene un usuario de Consultoría asignado, lo valida Administración AEXIS.
- Fundamento: segregación de funciones (instrucciones del proyecto, sección 5: nadie autoriza lo que le concierne a sí mismo) y responsabilidad del cliente por los datos que confirma con su usuario (art. 90, fr. II, Código de Comercio, verificado en el corte de usuarios). Sin la confirmación del cliente, la responsabilidad por un dato mal capturado recae en AEXIS.

**E2. (Aprobada) Lista de revisión por tipo de documento.**
- Cada tipo de DOC_EMPRESA_TIPO trae su lista de revisión. Para pasar a «Validado», Consultoría marca cada punto; queda guardado qué marcó, quién y cuándo (DOC_EMPRESA_REVISION). Un punto no cumplido lleva a «Observado» con comentario.
- Listas iniciales (las mantiene Administración AEXIS, con versión):
  - **CSF:** QR verificado en el sitio del SAT (sat.gob.mx); RFC y razón social coinciden con lo confirmado; RFC igual al del alta del cliente (E7); antigüedad dentro del máximo (E10).
  - **ACTA:** razón social coincide con la CSF.
  - **PODER:** otorgado ante notario; facultades suficientes para actos de administración en materia laboral; el apoderado coincide con REP_NOMBRE; no hay constancia de revocación.
  - **IMSS:** registro patronal a nombre de la Empresa; domicilio y estado del centro coinciden con lo propuesto.
  - **REPSE:** folio vigente en el padrón público de la STPS; actividades coinciden con REPSE_ACTIVIDADES.
  - **CLIENTE_SE, SINDICATO, RIT_ANT, FONACOT, CURP_PF:** datos extraídos coinciden con el documento; documento completo y legible.
- Alcance: revisión documental, no garantía de veracidad (ya previsto para el contrato de servicios, corte de usuarios, sección 4, punto 12 (i)).

**E3. (Aprobada) Vencimiento y revocación de documentos validados.**
- DOC_EMPRESA_ESTADO agrega los estados «Vencido» y «Sustituido».
- Los tipos con vigencia guardan su fecha (DOC_EMPRESA_VIGENCIA): REPSE (vigencia de tres años desde la inscripción; la renovación se tramita en los tres meses anteriores a su fin, según los lineamientos de la STPS), certificado de la e.firma del representante y CSF (por antigüedad máxima, E10). Aviso previo al vencimiento en la bandeja del Administrador y de Consultoría.
- El Administrador puede marcar un poder como revocado; pasa a «Vencido» de inmediato.
- Al vencer, se vuelven a bloquear los documentos de las líneas que dependen de él, hasta que se valide el documento nuevo. El documento anterior queda como «Sustituido», con su historial.
- **Qué documentos de cada módulo bloquea cada vencimiento lo decide Axia RH** (encargo, sección 4).

**E4. (Aprobada) Plazo de validación y escalamiento.**
- Consultoría tiene **3 días hábiles** para validar u observar cada documento (CONSULTORIA_VALIDACION_DIAS). Es un valor comercial, no legal.
- Si el plazo vence, el pendiente escala a Administración AEXIS y queda en la bitácora.
- Validación automática donde se pueda, sin pasar por Consultoría (sección 2).

**E5. (Aprobada) Preguntas ★: «No estoy seguro» y sugerencias sin preseleccionar.**
- Toda pregunta ★ tiene el botón «No estoy seguro»: crea un pendiente para Consultoría y el dato queda sin confirmar (cuenta como faltante para el candado).
- En los datos sin valor por omisión (por ejemplo, COMPETENCIA y CENTRO_ZONA_SM, decisión P3 del diccionario), la propuesta del sistema se muestra como sugerencia con su razón («Por tu actividad, te sugerimos…»), pero **sin preseleccionar**: el cliente elige.

**E6. (Aprobada) Confirmación por sección.**
- Cada sección se cierra con la leyenda «Confirmo que esta información y los documentos que subí son correctos, completos y vigentes» y el botón «Confirmar».
- Se guardan quién confirmó, fecha y hora, versión de la leyenda y el resumen de respuestas de la sección (ENTREVISTA_CONFIRMACION). Una sección no pasa a «Completa» sin esta confirmación.
- Si después se cambia un dato de la sección, el cambio se confirma con la misma leyenda.

**E7. (Aprobada) RFC de la CSF igual al del alta del cliente.**
- El RFC extraído de la CSF debe coincidir con el RFC con que Administración AEXIS dio de alta al cliente. Si no coincide, el sistema la rechaza al cargarla («Esta constancia es de otro RFC») y no llega a Consultoría.

**E8. (Aprobada; fundamento verificado el 06/12/2026) Motor de extracción de terceros.**
- Si la extracción de datos usa un servicio de terceros (OCR o IA), ese proveedor también trata datos por cuenta de la Empresa: es persona encargada (art. 2, fr. XII, LFPDPPP: «sola o conjuntamente con otras»). No es transferencia (art. 2, fr. XX) y no requiere consentimiento de las personas titulares ni mención en el aviso de privacidad.
- La LFPDPPP 2025 **no tiene un artículo que regule expresamente la subcontratación por la persona encargada**; el desarrollo queda para el reglamento, que no se ha verificado como publicado. Sí obliga al responsable a vigilar que respeten el aviso de privacidad los terceros con los que tiene relación jurídica (art. 13), a mantener medidas de seguridad (art. 18) y a que toda persona que intervenga en el tratamiento guarde confidencialidad, aun después de terminada la relación (art. 20). La persona encargada responde ante las personas titulares (art. 53).
- Por eso el punto (k) del contrato de servicios de AEXIS es **recomendable, no exigido expresamente por la ley**: autorización de la Empresa para que AEXIS use proveedores en el tratamiento, lista de proveedores y obligación de AEXIS de imponerles las mismas medidas de seguridad y confidencialidad. Cuando se publique el reglamento, revisar si fija requisitos adicionales.

**E9. (Aprobada) Cambio de un dato respaldado mientras el documento nuevo está en validación.**
- **Regla general:** se siguen generando documentos con el último dato validado hasta que se valide el nuevo. El dato nuevo entra al validarse; cada documento generado guarda la versión de la configuración con la que se generó.
- **Excepción:** si cambia el representante o se revoca el poder, se bloquea de inmediato lo que depende del representante (documentos que firma o en los que comparece por la Empresa) hasta que el nuevo poder esté validado. El documento nuevo entra con prioridad en la bandeja de Consultoría.

**E10. (Aprobada) Antigüedad máxima de la CSF: 3 meses.** Criterio comercial del usuario, no legal. Va en DOC_EMPRESA_TIPO (regla de vigencia del tipo CSF). Al cumplirse, la CSF pasa a «Vencido» con aviso previo.

**E11. (Aprobada) La entrevista no pregunta quiénes son sindicalizados.**
- Se elimina de la sección 3.6 la pregunta «¿Quiénes son sindicalizados?» (SINDICALIZADO, por persona). Criterio del usuario: no pedir información innecesaria. Sustituye la propuesta anterior de tratar el dato como sensible, que queda sin materia.
- Por qué sobra: el único uso del dato en la familia Axia es el kit de PTU (`axia-rh/especificaciones/kit-de-ptu.md`, paso 3), para calcular SALARIO_REFERENCIA, el tope del salario de las personas de confianza. El art. 127, fr. II, LFT solo necesita **un dato de la Empresa**: el salario del trabajador sindicalizado de más alto salario (o, a falta de este, el de planta), aumentado en 20 %. Para obtenerlo no hace falta saber, persona por persona, quién está afiliado.
- Además, la afiliación sindical es un dato cuyo mal uso puede dar lugar a discriminación (art. 2, fr. VI, LFPDPPP), y la Empresa no debe registrarlo si no lo necesita (principio de proporcionalidad, art. 12).
- Propuesta para Axia RH (requiere su visto bueno, porque el dato aplica una regla legal de un documento suyo): sustituir SINDICALIZADO por un dato de empresa, SALARIO_SINDICALIZADO_MAX («salario diario más alto entre el personal sindicalizado»), que se pide en la sección de PTU (E13), solo con SINDICATO = Sí. El kit puede proponerlo con el tabulador del contrato colectivo ya cargado. Sin sindicato, SALARIO_REFERENCIA sigue saliendo del personal de planta (clasificación Base), como hoy.
- Axia NOMs lee SINDICALIZADO de Axia RH para precargar el «tipo de personal» de la Guía V de la NOM-035. Sin el dato, la pregunta se queda en la propia guía, que la contesta la persona. Se avisa a Axia NOMs por medio del Cerebro.

**E12. (Aplicada) El checador se pregunta una sola vez.**
Revisión de todas las preguntas de la sección 3 contra los documentos de las líneas (tomando en cuenta los nombres equivalentes de la sección 7 del diccionario): todos los datos que pregunta la entrevista los usa algún documento o función. Lo único que se pedía dos veces es el sistema de asistencia:
- **CHECADOR_MAPEO** (3.7): se arma en el módulo 9, en «Dispositivos del checador», con un archivo de ejemplo (nota de Cerebro del 03/12/2026 en el módulo 9). Se quita de la entrevista.
- La entrevista preguntaba dos veces el nombre del sistema de asistencia (SISTEMA_REGISTRO_NOMBRE y la pregunta del checador): se pregunta una vez y el módulo 9 lo precarga como nombre del dispositivo.

**E13. (Aprobada) Preguntas de la PTU al momento de calcularla.**
- PTU_EXCLUIDO (por puesto), TRABAJO_HOGAR y, en la pantalla de valores sugeridos, PTU_ISR_METODO y PTU_AVISO_RECORDATORIO_DIAS solo los usa el kit de PTU, una vez al año. No se preguntan en la entrevista.
- La primera vez que el cliente calcula la PTU, el kit abre una sección corta de la entrevista: «Antes de calcular tu PTU…», con esos datos y, si Axia RH aprueba E11, SALARIO_SINDICALIZADO_MAX. La sección sigue las reglas de la entrevista (avance, confirmación de E6, candado).
- Se conservan el nombre, el nivel y la validación de cada variable; solo cambia el momento en que se piden.

**E14. (Aprobada; propuesta del usuario) «Configura tus puestos»: el puesto lleva todas sus condiciones y la contratación solo lo asigna.**
- La sección 3.3 deja de ser un cuestionario por puesto. La entrevista pregunta «¿Quieres configurar tus puestos?» y lleva a la **pantalla de configuración de puestos** (la misma del organigrama que se usa después; regla 1.8 de la v1.0), con los puestos que propuso la plantilla.
- Cada puesto se registra con todas sus condiciones: área y jefatura, clasificación (y funciones de confianza), dirección o técnico, trabajo material, periodicidad, salario base, estructura del salario, prestaciones superiores, nivel de acceso a la información, horario, trabajo de pie y asiento, riesgos del puesto, tipo de puesto para la NOM-035 y **actividades principales** (ACTIVIDADES_PRINCIPALES, lista del puesto, de 5 a 10; opcional en el puesto). Lo que es igual en varios puestos se captura una vez para todos los seleccionados (v1.0).
- **En la contratación** basta asignar el puesto: el alta se precarga con todas sus condiciones. Lo que el alta permite ajustar por persona (por ejemplo, el salario, que nunca puede ser menor al mínimo) sigue las validaciones de Axia RH. Si el puesto no tiene actividades, el alta las pide.
- **Si el cliente elige «Después»**, la sección queda «Por contestar»; al intentar generar un contrato, el candado lo lleva a configurar el puesto que falta (usuarios, 18.7). La configuración de puestos también se puede abrir en cualquier momento desde el organigrama.
- **Cambios posteriores a un puesto**: aplican a las contrataciones nuevas. Las condiciones de quien ya ocupa el puesto no cambian solas: el alta guarda la versión del puesto con la que se contrató, y un cambio para el personal vigente se hace con el módulo 5 (modificaciones). Un cambio en un atributo legal del puesto ya alerta a Consultoría (usuarios, organigrama). Fundamento: las condiciones pactadas con cada persona no se modifican unilateralmente por cambiar el catálogo de puestos.
- Con esto se deja sin efecto la parte de E12 que quitaba ACTIVIDADES_PRINCIPALES de la entrevista.

---

## 2. DEPURACIÓN (aprobada con E4 y E11 a E14)

- **PLANTILLA** no la valida Consultoría: se sustituye por validaciones automáticas (formato de CURP, RFC y NSS; duplicados; personas sin centro o sin puesto) y la confirmación del cliente (E6).
- **EFIRMA_REP** (.cer) se valida automáticamente: el sistema lee el RFC, la vigencia y el emisor (SAT). Al vencer el certificado, pasa a «Vencido» (E3).
- **MEMBRETE** queda fuera del candado y de la validación de Consultoría; solo se revisa el formato de la imagen.
- **SINDICALIZADO** sale de la entrevista (E11).
- **CHECADOR_MAPEO** sale de la entrevista; el nombre del sistema de asistencia se pregunta una vez (E12).
- **PTU_EXCLUIDO, TRABAJO_HOGAR, PTU_ISR_METODO y PTU_AVISO_RECORDATORIO_DIAS** pasan a la sección de PTU, que se abre al calcularla por primera vez (E13).
- **Sección 3.3** pasa de cuestionario a pantalla de configuración de puestos (E14).

---

## 3. ESCENARIOS

| Qué pasa | Qué hace el sistema |
|---|---|
| El Administrador deja la entrevista a medias y sale de la Empresa | El avance se conserva; el nuevo Administrador la retoma. Las confirmaciones del anterior siguen valiendo, con su nombre en la bitácora |
| El REPSE o el certificado de la e.firma se acerca a su vencimiento | Aviso previo; al vencer, «Vencido» y bloqueo según lo que decida Axia RH (E3) |
| Se revoca el poder | El Administrador lo marca; bloqueo inmediato de lo que depende del representante (E3, E9) |
| Un documento queda «Observado» y el cliente no lo corrige | Pendiente en la bandeja del Administrador; el candado sigue |
| Consultoría no valida en 3 días hábiles | Escala a Administración AEXIS (E4) |
| El cliente sube la CSF de otra empresa | Rechazo al cargarla (E7) |
| Consultoría captura una sección | Queda «Por confirmar» hasta que confirme el Administrador (E1) |
| El cliente contrata otra línea | Se abren solo sus secciones nuevas (v1.0, regla 1.2) |
| El cliente deja los puestos «para después» y quiere contratar | El candado lo lleva a configurar el puesto de esa contratación (E14) |
| El cliente sube el salario base de un puesto | Aplica a contrataciones nuevas; al personal vigente, solo con el módulo 5 (E14) |
| Llega mayo y el cliente calcula su primera PTU | Se abre «Antes de calcular tu PTU…» (E13) |

---

## 4. LO QUE CAMBIA EN OTROS DOCUMENTOS (para el Cerebro)

1. **`especificaciones/entrevista-inicial.md` (v1.1):** incorporar E1 a E14 y la depuración (sección 2 de este corte). En particular: sección 1 (reglas: E1, E5, E6, E9; secciones diferidas que abre un módulo, E13), sección 2 (columnas nuevas de la tabla de documentos: forma de validación, lista de revisión, vigencia; PLANTILLA, EFIRMA_REP y MEMBRETE sin validación de Consultoría), sección 3.3 (pantalla «Configura tus puestos», E14; sin PTU_EXCLUIDO, E13), sección 3.5 (sin TRABAJO_HOGAR, E13), sección 3.6 (sin la pregunta de sindicalizados, E11), sección 3.7 (sin la pregunta del checador y su mapeo; el nombre del sistema se pregunta una vez, E12), sección 3.11 (sin los valores de PTU, E13), nueva sección «Antes de calcular tu PTU» (E13), sección 4 (el candado excluye datos «Por confirmar» y documentos «Vencidos»; en PTU, quitar «sindicalizados»), sección 5 (quitar «sindicalizados» de las preguntas ★), sección 6 (pantallas «Revisa lo que capturó tu consultor», lista de revisión de Consultoría, confirmación por sección, marcar poder como revocado, configuración de puestos) y sección 7 (impacto en el sistema).
2. **`especificaciones/usuarios-y-perfiles.md`, sección 18:** 18.3 (lo capturado por Consultoría lo confirma el Administrador, E1); 18.6 (lista de revisión, plazo de 3 días hábiles y escalamiento, nadie valida lo que subió, E1, E2, E4); 18.7 (candado con «Por confirmar» y «Vencido», E3, E9; el candado lleva a configurar el puesto, E14). Sección 19 (bitácora): agregar listas de revisión marcadas, escalamientos, vencimientos, revocaciones marcadas y confirmaciones por sección.
3. **`especificaciones/reglas-de-pantallas-y-documentos.md`, sección 3 (semáforo):** «Vencido» en rojo; «Sustituido» en gris; «Por confirmar» en ámbar.
4. **Encargos para Axia RH** (`axia-plataforma/encargos-para-axia-rh.md`):
   - para cada módulo, qué documentos se bloquean cuando vence o se revoca cada documento fuente (REPSE, PODER, EFIRMA_REP, CSF, IMSS, CLIENTE_SE, FONACOT). Se suma a la revisión pendiente de las preguntas ★ y del candado;
   - **SINDICALIZADO (E11):** aviso de cambio en una variable que usa el kit de PTU (columna «La usan»: PTU) y propuesta de sustituirla por SALARIO_SINDICALIZADO_MAX (dato de empresa, pedido en la sección de PTU, solo con SINDICATO = Sí) para SALARIO_REFERENCIA (art. 127, fr. II, LFT). Requiere el visto bueno de Axia RH porque aplica una regla legal de su documento. Mientras Axia RH no responda, la variable sigue en el diccionario, pero la entrevista no la pregunta;
   - **módulo 9 (E12):** el nombre del dispositivo en «Dispositivos del checador» se precarga con SISTEMA_REGISTRO_NOMBRE;
   - **kit de PTU (E13):** la sección «Antes de calcular tu PTU» se abre desde el kit la primera vez que se calcula; reúne PTU_EXCLUIDO, TRABAJO_HOGAR, PTU_ISR_METODO, PTU_AVISO_RECORDATORIO_DIAS y, si se aprueba, SALARIO_SINDICALIZADO_MAX;
   - **paquete de contratación (E14):** verificar que el alta precargue todas las condiciones del puesto (no solo PUESTO_SALARIO_BASE y ACTIVIDADES_PRINCIPALES), que guarde la versión del puesto con la que se contrató y qué datos se pueden ajustar por persona.
5. **Diccionario único (sección 11):** registrar las variables de la sección 5 de este corte. SINDICALIZADO y SALARIO_SINDICALIZADO_MAX solo cambian con el visto bueno de Axia RH.
6. **Contrato de servicios de AEXIS con el cliente** (pendiente fuera del proyecto, corte de usuarios, sección 4, punto 12): agregar (k) autorización para usar proveedores en el tratamiento, lista de proveedores y obligación de imponerles las mismas medidas de seguridad y confidencialidad (E8; arts. 13, 18 y 20 LFPDPPP); en (i), el plazo de validación de 3 días hábiles (E4).
7. **Para Axia NOMs (vía Cerebro):** SINDICALIZADO deja de venir de la entrevista; el «tipo de personal» de la Guía V de la NOM-035 lo contesta la persona en la guía (E11). ACTIVIDADES_PRINCIPALES (que usa la NOM-017) y los demás atributos del puesto salen de la configuración de puestos (E14).
8. **Función «Notificaciones»:** avisos previos de vencimiento de documentos, aviso de documento vencido o revocado, aviso de escalamiento a Administración AEXIS, aviso al Administrador de secciones «Por confirmar».
9. **Función «Bandeja de entrada»:** tipos de pendiente nuevos: documento por validar (con plazo y escalamiento), «No estoy seguro» (para Consultoría), sección por confirmar (para el Administrador), documento por vencer o vencido.
10. **Mapa, sección 1 (Entrevista inicial del cliente):** decidida en conversación el 06/12/2026; falta la v1.1 de la especificación. **Mapa, sección 5:** el reglamento de la LFPDPPP 2025 sigue pendiente de verificar.

---

## 5. IMPACTO EN EL SISTEMA

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| DOC_EMPRESA_ESTADO (cambia) | Sistema, por documento | Cargado · Validado · Observado · **Vencido · Sustituido**, con comentario, quién y fecha | Vencido por fecha (DOC_EMPRESA_VIGENCIA) o por revocación marcada por el Administrador; Sustituido al validarse el documento nuevo | Candado; semáforo |
| DOC_EMPRESA_VIGENCIA (nueva) | Sistema, por documento | Fecha | Solo en tipos con regla de vigencia o antigüedad máxima | Avisos previos y paso a Vencido |
| DOC_EMPRESA_TIPO (cambia) | Catálogo de la plataforma | Agrega: forma de validación (Consultoría · Automática · Sin validación), lista de revisión, regla de vigencia o antigüedad máxima (CSF: 3 meses) | Lo mantiene Administración AEXIS, con versión | Pantalla de validación; vencimientos |
| DOC_EMPRESA_REVISION (nueva) | Sistema, por documento | Puntos de la lista marcados, versión de la lista, quién y fecha | Todos los puntos cumplidos para pasar a Validado; uno no cumplido lleva a Observado | Prueba de diligencia de la validación |
| CONSULTORIA_VALIDACION_DIAS (nueva) | Configuración de la plataforma | Entero, días hábiles; 3 (aprobado por el usuario el 06/12/2026); valor comercial | > 0 | Fecha límite del pendiente y escalamiento a Administración AEXIS |
| ENTREVISTA_CONFIRMACION (nueva) | Sistema, por empresa y sección | Quién confirmó, fecha y hora, versión de la leyenda, resumen de respuestas | Obligatoria para que la sección pase a Completa | ENTREVISTA_AVANCE; prueba de la confirmación del cliente |
| ENTREVISTA_AVANCE (cambia) | Sistema, por empresa y sección | Agrega secciones diferidas (PTU), que aparecen como «Todavía no aplica» (gris) hasta que el módulo las abre | — | Sección «Antes de calcular tu PTU» (E13) |
| DATO_ORIGEN (cambia) | Sistema, por variable | Agrega el estado «Por confirmar» cuando lo capturó Consultoría y quién lo capturó | Solo el Administrador de la Empresa pasa el dato a confirmado | Candado (E1) |
| SINDICALIZADO (se deja de preguntar; eliminación propuesta a Axia RH) | Alta, por persona | Sí/No | — | Hoy: SALARIO_REFERENCIA del kit de PTU. Se elimina solo con el visto bueno de Axia RH |
| SALARIO_SINDICALIZADO_MAX (nueva, propuesta a Axia RH) | Empresa (se pide en la sección de PTU) | Moneda, salario diario | Obligatoria con SINDICATO = Sí; > 0 | SALARIO_REFERENCIA (art. 127, fr. II, LFT) |
| ACTIVIDADES_PRINCIPALES (lista del puesto) (sin cambio de nombre, tipo ni validación) | Organigrama | Lista, 5 a 10 | Opcional en el puesto; si falta, la pide el alta | Precarga del alta (E14) |
| Versión del puesto en el alta (sistema; nombre lo fija Axia RH al verificar, sección 4, punto 4) | Alta, por persona | Versión del organigrama con la que se contrató | — | Cambios al puesto solo para contrataciones nuevas (E14) |
| CHECADOR_MAPEO, PTU_EXCLUIDO, TRABAJO_HOGAR, PTU_ISR_METODO, PTU_AVISO_RECORDATORIO_DIAS (sin cambio) | Sin cambio | Sin cambio | Sin cambio | Solo cambia dónde y cuándo se piden (E12, E13) |

Ninguno de los nombres nuevos existe en el diccionario.

---

## 5 bis. VERIFICACIÓN NORMATIVA (06/12/2026)

Hecha con el texto de la LFPDPPP que entregó el usuario (nueva ley DOF 20-03-2025; última reforma DOF 14-11-2025).
- **Art. 2, fr. XII y XX:** persona encargada (sola o conjuntamente con otras) y transferencia (excluye a la encargada). Base de E8.
- **Arts. 13, 18, 20 y 53:** vigilancia del aviso por terceros con relación jurídica, medidas de seguridad, confidencialidad que subsiste y responsabilidad de la persona encargada. Base de E8. No hay artículo expreso sobre subcontratación por la persona encargada.
- **Art. 9, fr. IV:** sin consentimiento cuando los datos se requieren para ejercer derechos o cumplir obligaciones de una relación jurídica entre titular y responsable. Cubre la carga de la plantilla.
- **Art. 10, primer párrafo:** el responsable procura que los datos sean exactos, completos, correctos y actualizados. Apoya E2, E3 y E6.
- **Art. 2, fr. VI y art. 12:** lista enunciativa de datos sensibles, con el criterio del riesgo de discriminación, y tratamiento limitado a lo necesario. Apoyo de E11.
- **Art. 26, fr. II:** oposición a tratamientos automatizados sin intervención humana que evalúan aspectos personales. La extracción de datos de la entrevista no evalúa a nadie, siempre la confirma una persona (E6) y la valida Consultoría (E2); no entra en el supuesto.
- **Transitorio Décimo Segundo:** el Ejecutivo debía adecuar los reglamentos en 90 días naturales. Sigue pendiente verificar si se publicó el reglamento.

LFT, art. 127, fr. II (E11): el salario de las personas de confianza para la PTU tiene como tope el del trabajador sindicalizado de más alto salario o, a falta de este, el de planta, aumentado en 20 %. Texto consultado en fuentes secundarias; confirmar con el texto oficial vigente de la LFT que ya tiene el usuario (última reforma DOF 14-05-2026).

LFT, art. 25, fr. I: los datos de la Empresa persona física que pide la sección 3.1 (nacionalidad, edad, sexo, estado civil, CURP) se mantienen porque el escrito de condiciones de trabajo debe contenerlos también respecto del patrón. Confirmar con el texto oficial vigente.

---

## 6. PENDIENTES

1. Especificación v1.1 de la entrevista inicial y ajustes de la sección 18 de usuarios (Cerebro).
2. Axia RH: bloqueos por vencimiento o revocación por módulo; visto bueno sobre SINDICALIZADO y SALARIO_SINDICALIZADO_MAX (E11); sección de PTU (E13); precarga completa del puesto en el alta (E14); revisión de las preguntas ★ (encargo del 05/12/2026).
3. Cuando se publique el reglamento de la LFPDPPP 2025, revisar si fija requisitos para la subcontratación por la persona encargada (E8).
4. Preguntas de Axia CYA y Axia Compliance cuando especifiquen sus módulos (v1.0, pendiente).
