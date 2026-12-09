# AXIA PLATAFORMA — Registro de decisiones (funciones comunes de la familia Axia)

Creado el 02/12/2026 por el Cerebro de Axia RH como arranque del proyecto, con las decisiones que Axia Plataforma hereda del registro de Axia RH (secciones 2, 3, 4.9, 4.11 y 5.0). **Desde esta fecha lo escribe solo el Cerebro de Axia Plataforma.** En el conocimiento del proyecto se llama «AXIA PLATAFORMA - Registro de decisiones».

La arquitectura general (niveles de captura, atributos de puesto) y las convenciones de redacción **no se repiten aquí**: rigen `base-comun/arquitectura-y-convenciones.md` y el diccionario único `base-comun/diccionario-variables.md`, que mantiene el Cerebro de Axia RH. Las decisiones heredadas conservan su fecha y su redacción original; en el registro de Axia RH quedan como historial con una remisión a este registro.

Estados: **provisional** (decisión tomada en conversación, sujeta a revisión final), **aprobada** (el usuario la aprobó expresamente; sigue siendo revisable en la revisión final), **propuesta** (planteada por un Cerebro, sin decisión del usuario).

---

## 1. Catálogo

| Función o documento | Estado |
|---|---|
| Firma electrónica: especificación para programación v1.5 (`especificaciones/firma-electronica.md`, 21/11/2026), con notas de Cerebro del 21/11 (P8) y del 30/11/2026 (NOM030-D1 a D3, firmante externo); corte del 21/11/2026 (`cortes/corte-firma-electronica.md`) | Entregada y corrida en el software con los módulos de Axia RH; **no cerrada**. Pendientes en el mapa |
| Constancia de designación de firmante de la Empresa (texto en la especificación de firma, 5.8) | Redactada |
| Hoja de evidencias y paquete probatorio (especificación de firma, 6.2 y 8) | Definidos |
| Usuarios, perfiles, roles y permisos; acceso por producto contratado; acceso pericial | Decidida en conversación (documento del proyecto «Corte - Usuarios y perfiles», 04/12/2026; sección 7). **Especificación para programación v1.4** (`especificaciones/usuarios-y-perfiles.md`, 07/12/2026) |
| Muro de comunicación interna, bandeja de entrada y entrevista inicial del cliente | Decididas en la conversación «Usuarios y perfiles» (04/12/2026; sección 8). En la especificación de usuarios v1.0 (secciones 15, 17 y 18) |
| Entrevista inicial del cliente (preguntas, documentos fuente y candado) | **Especificación para programación v1.1** (`especificaciones/entrevista-inicial.md`, 06/12/2026), con la revisión de Axia RH |
| Folios de documentos (DOC_FOLIO) | Reglas generales v1.2, 1.11 (06/12/2026) |
| Derechos de acceso, rectificación, cancelación y oposición | Usuarios v1.3, 7.1 (06/12/2026) |
| Reglas de pantalla y de documentos de todo el sistema | Vigentes (sección 4). **Especificación para programación v1.3** (`especificaciones/reglas-de-pantallas-y-documentos.md`, 07/12/2026) |
| Calendario común | **Especificación para programación v1.0** (`especificaciones/calendario-comun.md`, 07/12/2026; sección 11) |
| Plan anual de cumplimiento | **Especificación para programación v1.1** (`especificaciones/plan-anual-de-cumplimiento.md`, 07/12/2026; sección 11), con resumen para juntas |
| Componentes de campo (sin conexión, fotografía, QR, kiosco, silueta, plano, carga y traducción asistidas) | **Especificación para programación v1.0** (`especificaciones/componentes-de-campo.md`, 07/12/2026; sección 11) |
| Corrida 4 de funciones de la plataforma | `especificaciones/corrida-4-funciones-de-plataforma.md` (07/12/2026): qué cargar desde la corrida 3, lo que no entra y pruebas |
| Notificaciones y tareas programadas | **Especificación para programación v1.0** (`especificaciones/notificaciones.md`, 07/12/2026; sección 11) |
| Bitácora general | **Especificación para programación v1.0** (`especificaciones/bitacora-y-conservacion.md`, 07/12/2026; sección 11) |
| Mecanismo de conservación de documentos | **Especificación para programación v1.0** (`especificaciones/bitacora-y-conservacion.md`, 07/12/2026); los plazos los fija cada línea en la tabla única (TABLA_CONSERVACION) |

---

## 2. Alcance y puntos de contacto

- (02/12/2026, decisión del usuario) **Proyecto propio para las funciones comunes de la página.** Entran: usuarios, perfiles, roles y permisos; acceso por producto contratado; lista única de datos sensibles; firma electrónica completa; reglas generales de pantallas y documentos; notificaciones; bitácora general y mecanismo de conservación. Cada línea conserva su materia, quién firma cada documento suyo y con qué forma, y los plazos de conservación de sus documentos.
- (02/12/2026, decisión del usuario) **La base común sigue en Axia RH.** El diccionario único, la arquitectura y las convenciones los mantiene el Cerebro de Axia RH; se revalúa cuando una segunda línea genere documentos. Las variables de configuración de la plataforma (usuarios, accesos, firma, notificaciones) las decide Axia Plataforma y Axia RH las registra en el diccionario sin cambiar su contenido, por encargo (`encargos-para-axia-rh.md`).
- (05/12/2026, decisión del usuario; encargo de Axia RH) **El diccionario único pasa a Axia Plataforma**, como Cerebro general. Sustituye la decisión anterior en lo relativo al diccionario. Este Cerebro es el único que escribe en `base-comun/diccionario-variables.md` (v1.9 la primera suya) y registra las variables de todas las líneas, que se las piden en `[su carpeta]/encargos-para-axia-plataforma.md`. Reglas: (1) antes de cambiar el nombre, el nivel, el tipo o la validación de una variable que usa un documento de Axia RH, avisar a Axia RH en `encargos-para-axia-rh.md`; (2) las validaciones que aplican una regla legal de un documento de Axia RH no cambian sin su visto bueno; (3) en documentos de Axia RH, DOC_MEMBRETE nunca es AEXIS y es Empresa solo con el nivel de servicio que incluye el logo del cliente. La arquitectura y convenciones y el contexto siguen con Axia RH. Por la misma decisión, la entrevista inicial la prepara Axia Plataforma también para Axia RH, que revisa las preguntas de los datos con efecto jurídico.
- **Variables de la plataforma ya registradas en el diccionario único** (secciones 1.3, 4.3 y 11): PLATAFORMA_FIRMA, PORTAL_DESCARGA, FES_CANAL_OTP, NOM151_SERVICIO, IDV_SERVICIO, FIRMA_ENLACE_DIAS, FIRMANTES_EMPRESA, FIRMA_EMPRESA_DOC, DATOS_SENSIBLES_ACCESO, REP_EFIRMA_RFC, REP_EFIRMA_VIGENCIA (empresa); FIRMA_MODALIDAD, TIPO_FIRMA, MEDIO_IDENTIFICACION, BIOMETRICO_FIRMA_CONSENT, TRAB_TELEFONO (alta); y las derivadas del sello y de la firma (sección 6 del diccionario).
- **Lo que las líneas leen de la plataforma:** sellos de firma (FIRMA_SELLO_TRAB, FIRMA_SELLO_EMPRESA), FIRMA_EMPRESA_NOMBRE y FIRMA_EMPRESA_CARGO, CLAUSULA_FIRMA_ELECTRONICA (texto común del paquete de contratación), estados de firma y hoja de evidencias.
- **Lo que la plataforma lee de las líneas:** la cláusula de formalización por medios electrónicos del contrato (Axia RH, cláusula VIGÉSIMA SEGUNDA) y el aviso de privacidad (Axia RH); la tabla de quién firma cada documento y la lista de firma autógrafa obligatoria; los datos de empresa, centros (CENTRO_ZONA_HORARIA para la hora del sello), puestos (clasificación de confianza para los firmantes de RH) y personas.
- **Coordinación:** las líneas escriben sus pedidos en `[su carpeta]/encargos-para-axia-plataforma.md`; el Cerebro de Axia Plataforma solo marca ahí los atendidos.
- (05/12/2026, decisión del usuario) **Los encargos de las líneas ya están aprobados.** Lo que una línea Axia pide a la plataforma en sus encargos lo aprobó el usuario para todo el sistema; la plataforma lo integra sin volver a preguntarlo. Solo se le plantea al usuario cuando contradice una decisión de la plataforma o es técnicamente imposible.
- (02/12/2026, decisión del usuario) **El repositorio es la única copia.** El conocimiento del proyecto de claude.ai lee el registro, el mapa, las especificaciones y los cortes del repositorio sincronizado (`base-comun/`, `axia-plataforma/` y `axia-rh/encargos-para-axia-plataforma.md`); no se guardan copias aparte como documentos del proyecto. «AXIA PLATAFORMA - Registro de decisiones» y «AXIA PLATAFORMA - Mapa» son `axia-plataforma/registro-de-decisiones.md` y `axia-plataforma/mapa.md`. Las decisiones de usuarios y perfiles y las de firma pendientes se toman en sus conversaciones (mapa, sección 4).

---

## 3. Decisiones heredadas — Firma electrónica (registro de Axia RH, 4.11)

Documento de referencia: `especificaciones/firma-electronica.md` (antes «AXIARH - Firma electrónica - Especificación para programación») (v1.5, 21/11/2026) y «Corte - Firma electrónica». Rige a toda la familia Axia.

- (12/11/2026, decisión del usuario) Dos tipos para la Persona Trabajadora: firma electrónica simple con código de un solo uso al correo personal y, según FES_CANAL_OTP, al celular (por omisión), o e.firma del SAT. Ninguno requiere PSC; la constancia NOM-151 es un servicio opcional por empresa (NOM151_SERVICIO).
- (12/11/2026) Bitácora, hoja de evidencias, hash SHA-256 y copia inmediata al correo personal; paquete probatorio exportable (art. 836-D LFT). La plataforma nunca recibe ni guarda la llave privada ni la contraseña de la e.firma.
- (12/11/2026) Primera firma con verificación presencial de identidad; a distancia, e.firma o autógrafa; la FES remota sin verificación se permite con alerta permanente.
- (12/11/2026) El representante firma siempre con e.firma; alerta 30 días antes del vencimiento del certificado y bloqueo de envíos con certificado vencido o revocado.
- (12/11/2026) **Quién firma por la Empresa:** todo lo que se firma en el alta, el representante; los documentos posteriores, según FIRMA_EMPRESA_DOC: representante (adenda de confidencialidad, convenios de modificación, constancia de designación, INC-1) o persona de RH designada en FIRMANTES_EMPRESA (solo puestos de confianza con funciones de dirección o administración; designación firmada por el representante con e.firma). Se puede subir un documento de RH a representante, nunca al revés. Sin firmante de RH vigente, firma el representante.
- (16/11/2026, decisión del usuario; especificación v1.3) **Verificación remota de identidad con INE y video de aceptación**, opcional para la persona y solo con IDV_SERVICIO = Sí (servicio que se cobra aparte): validación de la credencial con el INE, prueba de vida, cotejo facial y video de aceptación con guion y código aleatorio. Requiere consentimiento expreso (BIOMETRICO_FIRMA_CONSENT), con la alternativa sin biometría (presencial, e.firma o papel) y sin consecuencia laboral si se rechaza o falla. La plantilla biométrica se borra después del cotejo; se conservan el resultado, el video y la bitácora. Solo para quien tiene credencial para votar.
- (18/11/2026, decisión del usuario; corrige la v1.3; especificación v1.4) La verificación con INE y video **solo se usa en la contratación** (alta).
- (18/11/2026, decisión del usuario; decisión 17 del «Corte - Firma electrónica») **El cambio de correo o teléfono se verifica siempre de forma presencial, sin biometría.** Sustituye la parte de la decisión del 16/11/2026 que permitía usar INE y video en ese cambio.
- (12 y 13/11/2026) **Firma autógrafa obligatoria**, sea cual sea FIRMA_MODALIDAD: convenio de terminación, recibo de finiquito, acuerdo de descuento, el RIT y el acta de la CMRIT (depósito), FD-1 a FD-5, FR-2 y FON-1 (firma autógrafa de recibido). La FR-1 sigue FIRMA_MODALIDAD (4.4).
- (18/11/2026, decisión del usuario) **Acta de devolución y entrega de herramientas:** admite ambas formas, firma electrónica o autógrafa, según se haga la entrega. Es documento posterior al alta. Los testigos solo se usan si la persona se niega a firmar. (20/11/2026, aprobado por el usuario, módulo 4) Con firma electrónica, por la Empresa firma la persona de RH designada y, sin ella, el representante; con firma autógrafa, quien recibe (DEV_RECIBE). La forma se elige en la baja (DEV_FIRMA_FORMA).
- (21/11/2026, especificación v1.5; armonización con 4.7 y 4.9) D-14 lo firma solo la Persona Trabajadora (FIRMA_EMPRESA_DOC admite el valor «Sin firma de la Empresa»). **El video y los resultados de la verificación con INE solo los ven los usuarios de DATOS_SENSIBLES_ACCESO** (consultoría, solo si la Empresa la incluye); la jefatura y los reportes generales solo ven el medio de identificación y la fecha, y el paquete probatorio con video solo lo descargan esos usuarios.
- (21/11/2026, propuesta de la conversación de firma electrónica; **aprobada por el usuario el 21/11/2026**) Sello visible de firma (FIRMA_SELLO_TRAB y FIRMA_SELLO_EMPRESA, especificación 6.1): antes de firmar, «Pendiente de firma electrónica»; después, nombre, fecha y hora del centro de trabajo, tipo de firma (FES con código, o e.firma con RFC y número de certificado), carácter de representación (con folio de designación si es RH), folio de firma, folio del documento, huella corta del documento sin firmas y «Ver hoja de evidencias». No imprime correo, teléfono, IP ni medio de identificación, y no agrega datos a la bitácora (el inciso l) del aviso no cambia). Variables derivadas: FIRMA_FECHA, FIRMA_HORA, FIRMA_FOLIO, DOC_FOLIO, HASH_ORIGEN, HASH_ORIGEN_CORTO, FIRMANTE_SELLO_NOMBRE, FIRMANTE_SELLO_RFC y EFIRMA_SERIE.
- (30/11/2026, encargo de Axia NOMs) **Designaciones de la NOM-030 en la sección 11 de la especificación:** NOM030-D1, designación del responsable por la Empresa (firma el representante); NOM030-D2, responsable interno (firman el representante y la persona designada, con sus medios de firma de Persona Trabajadora); NOM030-D3, responsable externo o mixto (firman el representante y el representante del externo, que no es usuario verificado de la Plataforma, por lo que firma con e.firma o de forma autógrafa). Si el modelo de Axia NOMs pide otra combinación, esa línea lo indica. Los códigos llevan el prefijo NOM030 para no confundirlos con D-01 a D-14 del kit de PTU. Aplicado por Cerebro en la especificación de firma electrónica (GitHub).

---

## 4. Decisiones heredadas — Reglas de pantalla y de documentos de todo el sistema (registro de Axia RH, 3 y 5.0)

- (22/11/2026, decisión del usuario; sustituye la del 13/11/2026) **El PDF se genera con la impresión del navegador**, en todos los módulos, como lo decidió, programó y probó el programador. Lo que digan las especificaciones sobre generar el PDF en el servidor (RIT 0 «Impresión», permisos 0, módulo 5, vacaciones y aguinaldo, kit de PTU) queda sustituido por esta regla; el resultado debe seguir saliendo sin encabezado ni pie del navegador (fecha, título, URL o número de página).
- (13/11/2026, decisión del usuario) **Arial en todos los documentos de todos los módulos** (12 puntos en el cuerpo; títulos en negrita del mismo tamaño o uno mayor; papel carta). Única excepción: el ajuste del recibo de finiquito para que quepa en una hoja.
- Al generar con datos obligatorios vacíos, la pantalla resalta cada campo faltante, lo lista arriba con enlace y lleva al primero.
- Tablas editables con botones visibles de guardar y quitar por renglón; aviso al salir con renglones sin guardar.
- La casilla «documento firmado» basta para avanzar; el archivo firmado es opcional y su falta solo genera alerta. (15/11/2026) Excepción: en el módulo 6 la casilla «pagado» no da por cumplido un pago (4.13).
- Un dato, una captura: lo capturado en un documento llena los demás.
- Sin candados por fecha: se puede capturar, guardar, generar, imprimir y marcar como firmado un documento con fecha futura; solo se validan los órdenes entre fechas. Guardar nunca se bloquea; las validaciones solo impiden la versión definitiva.
- Campos que dependen de una opción: la opción se pregunta primero, sin valor por omisión si la Ley no lo fija; sus campos solo aparecen cuando aplican.
- Concordancia de número: con valor 1, singular; nunca «(s)» ni «(a)».
- (01/12/2026, decisión del usuario) **Vista previa:** todo documento que genera el sistema tiene vista previa en pantalla antes de generarse (con marca de agua «BORRADOR» mientras falten datos o validaciones). En la prueba faltaba en el acta de integración de la CMRIT.
- (01/12/2026, criterio del usuario en el corrido del kit de PTU, extendido por Cerebro a todo el sistema) **Formato de moneda:** todo campo de dinero se captura y se muestra como $1,000.00 (máscara con signo, separador de miles y dos decimales; negativos -$1,000.00, solo donde se admiten).
- (01/12/2026, mismo origen) **Solo se pregunta lo que el sistema no sabe:** ninguna pantalla pide un dato que el sistema ya tiene (alta, organigrama, catálogos, otro módulo, un archivo cargado) o puede calcular; esos datos se muestran precargados y, si procede, editables.
- (01/12/2026, decisión del usuario) **Descargar todos:** toda pantalla que lista varios documentos (alta, baja, RIT, expedientes, eventos) tiene, además del botón por documento, un botón «Descargar todos» que entrega un ZIP con un PDF por documento, nombrado con el documento, la persona y la fecha.
- (01/12/2026, criterio del usuario en el corrido del kit de PTU, extendido por Cerebro a todo el sistema) Ya incluidas arriba: formato de moneda y «solo se pregunta lo que el sistema no sabe».
- (05/12/2026, decisión del usuario; encargo de Axia RH del 03/12/2026) **Pantallas sin nombres técnicos:** ninguna etiqueta, leyenda, mensaje ni aviso al usuario muestra nombres de variables (por ejemplo, «CHECADOR_ID»), números de sección de las especificaciones («(2.1)»), claves internas («PN-18», «D1») ni nombres de servicios técnicos; se usa lenguaje común. Las claves solo aparecen en reportes técnicos, en la bitácora y en las pantallas de Administración AEXIS.
- (05/12/2026, aplicación de la regla anterior por el Cerebro) Los avisos de configuración técnica (por ejemplo, «No hay proveedor de correo configurado») solo los ve Administración AEXIS; al cliente se le da un mensaje en lenguaje común y una alternativa (encargo de Axia RH del 03/12/2026).
- (05/12/2026, encargos de Axia NOMs y Axia RH, aprobados por el usuario) **Experiencia de uso de todo el sistema:** títulos con verbo y «¿Por qué?»; marca «Viene de…» en los datos de otra línea; ninguna pantalla solo de texto, siempre un siguiente paso y estados vacíos con acción; uso en el teléfono; semáforo único (verde solo para lo cumplido); panel general con «Firmas electrónicas»; tablero de cada línea con gráfica de cumplimiento común, bandeja, ruta de implementación, asistente paso a paso y «Primeros pasos». Detalle: especificación de reglas generales, secciones 2 a 4.
- (05/12/2026, encargo de Axia NOMs; variable registrada por Axia RH) **Hoja membretada de la Empresa** (EMPRESA_MEMBRETE), tercer valor de DOC_MEMBRETE; especificación de reglas generales, 1.9.
- (02/12/2026, decisión del usuario aprobada en Axia NOMs, C15; encargo de Axia NOMs) **Hoja membretada de AEXIS:** excepción a la regla de que los documentos que recibe el cliente no llevan la marca AEXIS ni Axia. Llevan membrete de AEXIS solo los documentos que AEXIS emite como trabajo profesional propio (fichas, reportes e informes de resultados de la NOM-035; informe anual de la NOM-030 cuando el responsable es AEXIS; informe del autodiagnóstico). Van sin marca los que la Empresa emite, adopta, firma o exhibe como propios. La marca Axia nunca aparece. Cada línea lo declara por documento (DOC_MEMBRETE); especificación de reglas generales, 1.9.
- (02 y 03/12/2026, decisión del usuario; corte de Usuarios y perfiles, decisión 30) **Visor sin descarga para el perfil Trabajador:** la Persona Trabajadora consulta sus documentos en su portal, sin botón de descarga ni de impresión, con marca de agua en pantalla (nombre de quien consulta, fecha, hora y «Confidencial»). La leyenda va como capa de la pantalla, no dentro del PDF firmado, para no alterar su hash. Los demás perfiles conservan la descarga, «Descargar todos» y la exportación del paquete probatorio.

---

## 5. Decisiones heredadas — Accesos y datos sensibles (registro de Axia RH, 2 y 4.9)

(30/11/2026, decisión del usuario; encargo de Axia NOMs, C8 de su mapa) **Empresas sin Axia RH y acceso por producto contratado.**
- Una empresa puede existir en la plataforma sin haber contratado Axia RH. Sus niveles de empresa, centros y personas pueden llenarse en parte con la carga de plantilla de Axia NOMs (nómina, cédula del SUA o formato propio), en las mismas tablas y con los nombres del diccionario único. Solo se llenan los campos que trae la carga o que exigen las NOMs contratadas; la obligatoriedad de los demás campos del diccionario aplica cuando se genera un documento de Axia RH.
- Cada pantalla, módulo y documento pertenece a una línea y solo se muestra si el cliente la contrató. Un cliente sin Axia RH no ve ni genera nada de Axia RH.
- Si después contrata Axia RH, sus datos se completan sin recaptura: el alta pide solo lo que falta.
- Variable nueva de empresa: CLIENTE_AVISO_PROPIO (Sí/No, sin valor por omisión): si el cliente tiene aviso de privacidad propio para personas trabajadoras. Por ahora la usa solo Axia NOMs; no cambia la generación del aviso de privacidad del paquete de contratación.
- (21/11/2026, encargo 8; decisión 32 del paquete, 4.3 bis) **D1 y D5, datos sensibles:** la evidencia, el SUS-1 de D1 y el tipo del evento solo los ve el personal de RH autorizado en DATOS_SENSIBLES_ACCESO (nueva, configuración de la empresa; consultoría solo si la Empresa la incluye); jefatura, dirección y reportes generales solo ven «Suspensión» y las fechas; en SUS-3, EVENTO_ORIGEN_NOMBRE dice «suspensión de la relación de trabajo»; cada consulta queda en la bitácora. (21/11/2026, propuesta de Cerebro aprobada por el usuario) DATOS_SENSIBLES_ACCESO es la lista única de usuarios autorizados para datos sensibles de toda la plataforma: la usan también el expediente clínico, la verificación con INE y video y cualquier otro dato sensible del aviso.
- (04/12/2026, decisiones del usuario; corte de Usuarios y perfiles, decisiones 2, 4 y 37) **Sustituye en parte lo anterior.** Se elimina «consultoría solo si la Empresa la incluye»: Administración AEXIS y Consultoría AEXIS ven los datos sensibles de sus clientes por su perfil. DATOS_SENSIBLES_ACCESO sigue siendo la lista única, pero solo de **usuarios de la Empresa** autorizados. (05/12/2026, decisión del usuario; contradicción C1 del mapa) Los resultados individuales de la NOM-035 **no** los ve el Administrador de la Empresa: rige el criterio de Axia NOMs (sección 7.7).

---

## 6. Pendientes

- [ ] Varios firmantes por documento para la Comisión de PTU (`axia-rh/encargos-para-axia-plataforma.md`).
- [ ] Incorporar en la siguiente versión de la especificación de firma las notas de Cerebro del 21/11, del 30/11 y del 05/12/2026.
- [ ] Firma electrónica: prueba de integridad sin copia en poder de la Persona Trabajadora y puesta a disposición con confirmación (sección 7, decisiones 30 y 31); firma de externos por enlace sin usuario (decisión 40).
- [ ] Elegir proveedor de verificación de identidad (INE y video) y, si se ofrece, prestador acreditado para la NOM-151; contrato de encargo con el proveedor.
- [ ] Decisiones técnicas del programador (especificación de firma, sección 10).
- [ ] Plazo de conservación de documentos firmados, evidencias, videos y designaciones (coordinar con la tabla de conservación de Axia RH, 5.6).
- [x] ~~Diseñar usuarios, perfiles, roles y permisos~~ (decidido el 04/12/2026; sección 7).
- [x] Especificación para programación de «Usuarios y perfiles» y de las tres funciones nuevas: v1.0 del 05/12/2026 (`especificaciones/usuarios-y-perfiles.md`). (05/12/2026, decisión del usuario) Aprobados los seis detalles que propuso el Cerebro (especificación, sección 22); v1.1.
- [ ] Contrato de servicios AEXIS–cliente (fuera del proyecto): cláusulas de la sección 7.8.
- [ ] Verificar si ya se publicó el reglamento de la LFPDPPP 2025.

---

## 7. Usuarios, perfiles y accesos (corte de «Usuarios y perfiles» del 04/12/2026)

Fuente: documento del proyecto «Corte - Usuarios y perfiles» (04/12/2026, 21:35). Los números entre paréntesis son los de sus decisiones. Aprobaciones provisionales hasta la revisión final; «provisional» indica regla propuesta sin objeción del usuario.

**7.1 Niveles y perfiles**
- (1) Nivel 0, Administración AEXIS; nivel 1, Consultoría AEXIS; nivel 2, la Empresa (Administrador de la Empresa, Recursos Humanos, perfil configurable, funciones y Trabajador). El nivel indica quién administra a quién.
- (2) **Administración AEXIS:** parámetros globales, alta de clientes, activación de líneas, asignación de consultoría y recuperación del acceso del Administrador de la Empresa; ve los datos de los clientes, incluidos los sensibles, con los candados de consultoría. (3) Solo ella carga y edita plantillas, con versión, vigencia, motivo y revisión de origen; los documentos generados conservan su versión y los firmados no cambian.
- (4) **Consultoría AEXIS:** ve todo lo de sus clientes asignados, incluidos datos sensibles, con las facultades del Administrador de la Empresa. Candados: autorización en el contrato de servicios, siempre con su usuario y en bitácora, sin modo para entrar como otro usuario, no firma por la Empresa, pierde el acceso al terminar la asignación.
- (5) **Recuperación del acceso del Administrador de la Empresa:** AEXIS restablece el acceso, nunca la contraseña (enlace de un solo uso); si ya no está, el representante legal lo pide por escrito con e.firma.
- (12, 20) **Administrador de la Empresa:** uno solo, creado por AEXIS al contratar; tiene todo lo de RH más usuarios, perfiles configurables y la lista de datos sensibles (excepto expedientes de denuncia, decisión 37). Lo que le concierne a él lo resuelve Consultoría.
- (10, 13) **Recursos Humanos:** plantilla fija; no gestiona usuarios, no ve datos sensibles si no está en la lista, no tramita ni valida lo suyo ni lo que él capturó.
- (9, 14, 23) **Perfil configurable:** por módulo y acción (ver, capturar, autorizar o validar, descargar), solo de líneas contratadas, nunca con datos sensibles, nadie otorga más de lo que tiene; se puede limitar a centros de trabajo (centro de adscripción vigente; sin centros, ve todos).
- (6) **Funciones calculadas:** jefatura, dirección, representante legal, firmante de RH, integrantes de comisiones mixtas y responsables de NOM no se asignan a mano; salen del organigrama, de la designación o del acta, se suman a cualquier perfil y se quitan solas. (46) La jefatura ve de su equipo solo la solicitud, las fechas y el saldo de vacaciones.
- (7) **Trabajador:** portal para solicitar, firmar, confirmar y consultar lo suyo.
- (8, 19) **Contador:** contacto externo sin usuario. Aprueba u observa por botones en el correo, que lleva toda la información (riesgo de enviar salarios explicado; el usuario lo mantiene). La aprobación vale para una versión del cálculo; su correo se confirma antes del primer envío.
- (11) Solo firman por la Empresa el representante legal y los firmantes designados de RH.

**7.2 Reglas comunes**
- (15) Un usuario por persona, sin cuentas compartidas. (16, 24) El usuario que es trabajador se liga a su alta; nadie genera sus propios documentos de contratación ni modifica sus propias condiciones (control por USUARIO_CURP frente a TRAB_CURP). (17) Varios perfiles por persona, sin validar lo que uno mismo capturó. (38) Una persona en varias empresas: un usuario con selector de empresa y permisos por empresa.
- (21) Permisos por módulo y acción, heredados por pantalla; las excepciones las fija cada línea. (22) Configuración de la empresa: Administrador y Consultoría (RH la ve). Organigrama: Administrador, RH y Consultoría, con versión y bitácora; cambios en atributos legales del puesto alertan a Consultoría.
- Matriz de permisos por módulo: corte, sección 3 bis.

**7.3 Alta, cambio y baja de usuarios**
- (25) AEXIS crea solo al Administrador de la Empresa y a Consultoría; los demás los crean el Administrador o Consultoría. Contraseña propia por enlace de un solo uso. El portal del Trabajador se crea con su alta o con la carga de plantilla y la invitación sale cuando tiene algo que hacer. (26) Sin segundo factor (decisión del usuario).
- (27) Los cambios surten efecto de inmediato; si reducen permisos, se cierran las sesiones. El cambio de puesto recalcula las funciones y suspende el perfil hasta confirmarlo. (28, 29) La baja del módulo 4 desactiva al usuario y al portal en la fecha de efectos; sus pendientes pasan a RH. Ningún usuario se borra. Todo queda en bitácora con antes y después.

**7.4 Documentos de la Persona Trabajadora**
- (30) No se le envían por correo; los consulta en su portal sin descarga, con marca de agua (regla de pantalla, sección 4). Riesgo del art. 24 LFT explicado una vez; el usuario lo mantiene sin excepciones.
- (31) Acceso acreditado por la «puesta a disposición» al quedar firmado cada documento (fecha, hora, hash), confirmada por la persona con un clic, y por la bitácora de consultas. La cláusula VIGÉSIMA SEGUNDA del contrato se cambia para pactar esta forma de entrega (encargo a Axia RH).

**7.5 Líneas por cliente**
- (32) Administración AEXIS activa cada línea con fecha de inicio. (33) Suspensión: solo consulta, sin documentos nuevos ni envíos a firma; el portal sigue mostrando documentos; se avisa que las alertas están detenidas. (34) Cancelación: exportación completa durante 15 días (LINEA_EXPORTACION_DIAS) con hash y datos de localización (art. 836-C LFT), aviso al Administrador sobre el acceso de las personas y la conservación de los arts. 804 y 805 LFT; después, devolución o eliminación según el contrato de servicios. (35) Todo en bitácora.

**7.6 Acceso pericial**
- (36) Paquete pericial de los documentos ofrecidos y, si el perito lo pide, usuario temporal de solo lectura limitado a esos documentos, con vencimiento y bitácora (art. 836-D LFT).

**7.7 Casos especiales**
- (37) Las denuncias van directo a AEXIS; ni el Administrador ni RH ven sus expedientes. (05/12/2026, decisión del usuario; resuelve la contradicción C1 y sustituye esa parte de la decisión 37) **Resultados individuales de la NOM-035:** rige el criterio de Axia NOMs. Las respuestas y fichas individuales solo las ve AEXIS; NOM035_VALORACION, AEXIS y el contacto de canalización; la Empresa (Administrador incluido) ve estados de participación y resultados por grupo, nunca respuestas. (39) Portal desde la carga de plantilla para clientes sin Axia RH. (40) Externos con función (responsable externo de NOM y similares) firman y consultan por enlace sin usuario; la forma de firma la decide «Firma electrónica». (41) Acceso del cliente beneficiario REPSE: se deja para el módulo REPSE. (42) Reingreso: el portal se reactiva solo con los documentos de la nueva relación.

**7.7 bis NOM-035 y accesos (corte del 05/12/2026, 11:55; encargos de Axia NOMs)**
- (2) Administración AEXIS es además el **usuario maestro**: seguimiento en tiempo real de todos los clientes y líneas, catálogos de plataforma con versión y vigencia, asignación de perfiles y consultores.
- (47) Las funciones de la NOM-035 (contacto de canalización, responsable de acción, validador de salud, firmante del programa) son funciones designadas que se suman al perfil y se revocan solas. (48) La jefatura ve resultados de su área solo con el mínimo de respuestas y no tiene lista de quién no ha contestado. (49) El expediente de inspección, la exportación y el paquete pericial de la NOM-035 van sin datos individuales, salvo que el juicio verse sobre ellos.
- (50; definitiva) Datos individuales de la NOM-035, fuera de DATOS_SENSIBLES_ACCESO. Precisión con la especificación de la NOM-035 v1.1, sección 11 (encargo de Axia NOMs del 05/12/2026): las respuestas y la ficha individual solo las ve AEXIS (Administración y Consultoría); el resultado de la Guía I y NOM035_VALORACION, AEXIS y el contacto de canalización.
- (51) La bitácora de accesos a todo dato sensible es inalterable, también para AEXIS.
- (52) Si el cliente solo tiene Axia NOMs, la Persona Trabajadora entra a su portal con código de un solo uso (PORTAL_ACCESO_MODO); con Axia RH, con contraseña.
- (53) El validador de salud o el contacto de canalización externos reciben un usuario temporal de solo lectura limitado a la NOM-035, con vencimiento y aceptación de confidencialidad (USUARIO_TEMPORAL_NOM035).
- Axia RH (corrida 3, 05/12/2026) fijó dos excepciones a «ningún documento al correo»: recibos de nómina y CFDI (cláusula 8.3) y documentos de la baja.

**7.8 Contrato de servicios AEXIS–cliente (fuera del proyecto)**
Debe regular: autorización de acceso de AEXIS a todos los datos; tratamiento por cuenta de la Empresa y medidas de seguridad; confidencialidad del personal de AEXIS; suspensión por falta de pago; exportación y devolución o eliminación al cancelar; responsabilidad frente a las personas titulares; requerimientos de autoridad dirigidos a AEXIS; canal de denuncias; responsabilidad del cliente por los datos que confirma en la entrevista inicial y alcance de la validación de Consultoría (corte, sección 4, punto 11).

**7.9 Insumos para otras funciones de la plataforma**
- Bitácora general y Notificaciones: listas del corte, sección 4, puntos 12 y 13.
- Variables nuevas de configuración de la plataforma (corte, sección 5), encargadas a Axia RH para el diccionario el 05/12/2026: CONTADOR_NOMBRE, CONTADOR_CORREO, CONTADOR_CORREO_CONFIRMADO, USUARIO_EMPRESAS, USUARIO_CENTROS, USUARIO_CURP, USUARIO_ESTADO, DOC_PUESTA_DISPOSICION, LINEA_ESTADO, LINEA_EXPORTACION_DIAS, ACCESO_PERICIAL, DOC_EMPRESA_ESTADO; cambio de descripción de DATOS_SENSIBLES_ACCESO.

---

## 8. Funciones nuevas de la plataforma (corte de «Usuarios y perfiles» del 04/12/2026)

- (43) **Muro de comunicación interna**, uno por empresa: RH publica comunicados, fotos y actividades; las personas trabajadoras comentan. Sin protocolo ni acuses; no sustituye notificaciones con efectos legales. Comentarios con nombre, que se ocultan pero no se borran. Botón para pedir el retiro de una foto propia. Según el usuario, el aviso de privacidad del primer ingreso ya contempla las fotografías; Axia RH lo verifica.
- (44) **Bandeja de entrada y acciones rápidas:** cada línea define sus tipos de pendiente y la plataforma los reúne por usuario, según perfil, funciones, centros y líneas activas; nunca un pendiente sobre sí mismo. Cada pendiente con estado, fecha límite, responsable y bitácora. Bandeja mínima para la Persona Trabajadora.
- (45) **Entrevista inicial del cliente** (primer acceso del Administrador de la Empresa): preguntas amigables, carga de plantilla y de documentos completos; datos extraídos precargados que el cliente confirma; Consultoría valida cada documento (Cargado · Validado · Observado). Una línea no genera documentos hasta tener confirmada y validada la información obligatoria. Cargar la plantilla no envía invitaciones. Las preguntas las aporta cada línea; los nombres de los datos, el diccionario único.

---

## 9. Encargos de Axia CYA (06/12/2026)

Fuente: `axia-cya/encargos-para-axia-plataforma.md` (diez encargos del 06/12/2026); aprobados por el usuario al encargarlos (sección 2).
- **Diccionario v1.11:** variables de Axia CYA con prefijos reservados (sección 12 del diccionario), tablas normativas de capacitación y catálogos del SIRCE (sección 5), variables que cruzan con Axia RH (sección 6) y equivalencias (sección 7). Por la misma versión se aplicó la posición de Axia RH: PATRON_TELEFONO, PATRON_CORREO, filosofía de la Empresa, PUESTO_OCUPACION_SIRCE, escolaridad con catálogos del SIRCE y PUESTO_DIRECCION_TECNICO con cuatro valores (decisión del usuario del 06/12/2026).
- **Folios:** DOC_FOLIO con tipo y subtipo, consecutivo por empresa, tipo, subtipo y año (reglas generales, 1.11).
- **Componentes comunes:** aviso con registro de lectura, formularios con guardado automático y respuesta asistida, acuse físico cargado, importación de archivos de terceros y catálogos de contenido (reglas generales, 4.8 a 4.12).
- **Usuarios:** F-2 solo para RH, coordinación y secretaría; DNC-1 y DNC-4 en solo lectura para los integrantes; plan vigente y «Mi capacitación» en el portal, con la única carga de archivos del portal; instructores y tutores; Consultoría como destinatario interno de las alertas a AEXIS (usuarios, 2.2, 4, 11 y 12).
- **Derechos ARCO:** el procedimiento vive en la plataforma (usuarios, 7.1).
- **Firma:** tipos de documento de Axia CYA y firma digitalizada del F-3 (Nota de Cerebro del 06/12/2026 en la especificación de firma).
- (06/12/2026, decisión del usuario; resuelve la contradicción C4) **DNC-1, PPC-3, PPC-4 operativa y GC-5 van sin firma de la Empresa**, con aprobación interna registrada que puede hacer cualquier usuario de RH, incluso quien elaboró el documento (reglas generales, 4.13). No cambia la regla de que solo el representante y los firmantes designados de RH firman por la Empresa.

---

## 10. Encargos atendidos el 07/12/2026

- **Axia NOMs:** diseño de pantalla, un paso por pantalla, jerarquía de botones y configuración en preguntas (reglas generales, 2.9, 2.10 y 4.5); motor de gráficas y asistente de redacción con lista cerrada como componentes de la plataforma (4.14 y 4.15); avisos a personas trabajadoras dentro de su turno, salvo riesgo grave e inminente (4.16); funciones de la NOM-019, la NOM-030 y la NOM-017 (usuarios, 4); contratistas y visitantes sin usuario (usuarios, 11); tipos de documento de la NOM-019, la NOM-030 y la NOM-017 (firma, Nota de Cerebro del 07/12/2026). Pendientes: varios firmantes, acuses y firma con trazo en tableta (conversación «Firma electrónica»); calendario común, plan anual y componentes de campo (especificaciones por hacer).
- **Axia CYA:** tipo EXP en DOC_FOLIO; días inhábiles de la autoridad del trabajo y plazo de observaciones; acceso temporal de la Comisión al expediente; variables del expediente, varios planes y gestión de cursos v1.1. EXP_FOLIO no se registra para Axia CYA porque ya es del RIT. (07/12/2026, decisión del usuario; resuelve C5) El F-2 sin opinión de la Comisión lo firma cualquier usuario de RH que la Empresa elija (F2_FIRMANTE_RH), aunque no sea firmante designado: única excepción a la regla de quién firma por la Empresa.
- **Axia RH:** TRAB_IDIOMA, ACCIDENTE_TIPO, CONTRATO_FIRMADO y CL_CAPACITACION en el diccionario v1.12.

---

## 11. Calendario común y plan anual de cumplimiento (07/12/2026)

Encargos de Axia NOMs del 02/12/2026 (aprobados por el usuario al encargarlos). Decisiones de este proyecto al especificarlos:

- **Calendario.** El calendario no es dueño de ningún evento: cada evento pertenece al módulo que lo crea, que valida todo cambio (aceptar, advertir y confirmar, o bloquear) y calcula sus plazos. Tipos de evento en un catálogo que registra cada línea (CAL_EVENTO_TIPO). Las fechas límite de la bandeja aparecen solas. Bitácora CAL_BITACORA, que alimenta la de la NOM-019.
- **Colores del calendario.** El tipo de evento se distingue con ícono y una paleta que no usa los cinco colores del semáforo; el estado del evento lleva la marca del semáforo. Excepción: las fechas límite usan el color de su pendiente.
- **Calendarios externos.** Las fases, la conexión voluntaria, la regla de que la plataforma manda y el retiro al dejar la función siguen la NOM-019. Se agregan: invitaciones individuales, sin la lista de los demás convocados; títulos fijos por tipo, sin nombres ni datos sensibles; enlaces y autorizaciones cifrados, revocables por la persona y revocados con la baja; la consulta de disponibilidad trae solo «libre u ocupado».
- **Plan anual.** Se pueden elegir meses desde el mes en curso hasta diciembre del año siguiente. Cada línea declara qué entra y su referencia (contrato, sección 2.3 de la especificación); de Axia RH y Axia CYA no entra nada hasta que lo definan (encargos del 07/12/2026). La advertencia salta si el mes elegido es posterior al mes de la referencia. Para plazos internos usa un texto que no atribuye el plazo a la norma. «Sugerir meses» propone y el cliente confirma. «Mes del plan vencido» es un atraso del plan, no un estado nuevo de la obligación. El plan no se descarga ni se imprime (pendiente de validación si el usuario quisiera un resumen interno).
- **Variables.** Prefijos reservados CAL_ y PAC_ (no PLAN_, que ya ocupa Axia CYA). Equivalencias: MATRIZ_MES_REGULARIZACION → PAC_MES; CSH_CAL_MODO → CAL_EXTERNO_MODO; CSH_CAL_RESPUESTA → CAL_RESPUESTA (diccionario v1.13).
- **(07/12/2026, usuario) Aprobadas** las tres decisiones de diseño anteriores: colores del calendario, texto de la advertencia por plazo interno y meses elegibles.
- **(07/12/2026, usuario) Resumen para juntas.** El plan anual tiene un resumen visual imprimible de uso interno (plan anual v1.1, 4.5): cumplimiento y su tendencia, avance del plan por mes, obligaciones de mayor exposición y decisiones que se piden, con cifras concretas. Hallazgo explicado una vez: un resumen impreso que sale de la junta puede probar que se conocía el incumplimiento (LFT 992, fr. I, carácter intencional); se mitiga con leyenda, marca de agua con nombre, bitácora y sin datos de personas.
- **Componentes de campo** (encargos de Axia NOMs). Decisiones de este proyecto: sin conexión solo se captura (no se firma, no se genera, no se cierra); cada registro guarda la hora del dispositivo y la del servidor, y el documento lleva nota si difieren más de lo permitido; copia local cifrada que se borra al sincronizar o al vencer, y que se revoca con la baja o el teléfono perdido; fotografías solo de la cámara de la aplicación, sin ubicación, con huella y con versión difuminada si muestran a una persona; QR con identificador opaco y regenerable; kiosco fijo, que vuelve al inicio tras cada entrega y no entrega sin conexión; silueta neutra con lista equivalente; plano opcional que no crea áreas y no sale en formularios públicos; carga asistida y traducción siempre confirmadas por una persona, sin borrador automático para lenguas sin traducción confiable.
- **Expedientes para inspección** (reglas generales v1.4, 1.12): PDF único con índice y marcadores, o ZIP; índice con folio, fecha, estado de firma y huella SHA-256 de cada documento.
- **Corrida 4** de funciones de la plataforma preparada (respuesta a la pregunta del usuario del 07/12/2026).
- **Notificaciones** (encargos de Axia NOMs y Axia RH; corte de usuarios, punto 14). Decisiones de este proyecto: un aviso de la plataforma no es una notificación con efectos legales; contenido mínimo, sin datos sensibles, montos ni documentos (excepciones: correo del contador, recibos y CFDI, documentos de la baja); sin píxeles de rastreo; remitente con el nombre de la Empresa desde un dominio neutro; urgencias inmediata, dentro del turno y resumen diario; la regla del turno se aplica a toda persona ligada a un alta, por la reforma de desconexión digital en trámite (vigilancia normativa); preferencias por persona, sin poder apagar los obligatorios; mensajería solo si la persona la activa (fase 2); regla de mes calendario común, anticipaciones por línea y escalamiento; bitácora de envío, reintentos con cambio de medio para códigos, contactos inválidos y modo de prueba que impide habilitar la firma con clientes.
- **Bitácora general y conservación.** Decisiones de este proyecto: una sola bitácora en modo solo agregar, con cadena de huellas, sello diario (NOM-151 si se contrata) y verificación semanal; las bitácoras particulares son vistas de ella; nunca contiene el dato sensible; el Administrador de la Empresa no ve los registros sobre datos que no puede ver. Tabla única de conservación que llenan las líneas, con la regla del plazo más largo; las evidencias se conservan lo mismo que el documento que prueban (resuelve el pendiente de la firma); nada se elimina automáticamente: al cumplirse el plazo decide el Administrador o Consultoría y, sin decisión en 60 días, el documento se bloquea; retención por litigio que suspende toda eliminación; acta de eliminación con folio ELI y huellas; verificación mensual de huellas y pantalla «Verificar un documento».
- **Encargo de Axia RH (07/12/2026, salarios mínimos profesionales):** PUESTO_OFICIO_CONASAMI y SALARIO_MINIMO_PROFESIONAL en el diccionario v1.17; excepción por campo en el organigrama: solo Consultoría y Administración AEXIS capturan el oficio (usuarios v1.5, 5).
- **(07/12/2026, usuario) Corrección:** PUESTO_OFICIO_CONASAMI también lo captura RH (y, por la decisión 20, el Administrador de la Empresa), además de Consultoría y Administración AEXIS; no un perfil configurable; nadie en el puesto que ocupa. Aplicado en el diccionario v1.17 y en usuarios v1.5; encargo a Axia RH para ajustar sus archivos.
- **(07/12/2026) Pantalla de usuarios** (vista por el usuario en lo programado). Las cuentas de AEXIS no tienen perfil de la Empresa ni aparecen en su lista; Consultoría se ve aparte, en solo lectura. El estado lo calcula el sistema. La lista no se edita en la fila: el alta va por asistente y el cambio por el detalle. La pregunta de persona trabajadora solo se contesta en el alta. Lo propio no se edita (usuarios v1.6, 16). Corrección incluida en la corrida 4.
- **Encargos del 07/12/2026 atendidos:**
  - Axia RH: filas de conservación (23), aviso de privacidad del QR, identificador del dispositivo y expediente restringido después de la baja;
  - Axia NOMs: NOM-037 (formularios en el portal, fotografías del domicilio con acceso restringido, videollamada sin grabación con la herramienta de la Empresa y la comisión de su centro) y segunda firma de la autorización de descuento del NOM017-RE;
  - Axia CYA: ocho obligaciones en el plan anual y 15 filas de conservación.

  Versiones: usuarios v1.6, componentes de campo v1.1, plan anual v1.2, bitácora y conservación v1.1, diccionario v1.18.
- **(08/12/2026, usuario) Arranque de Axia Compliance.** El Cerebro de Axia Plataforma preparó la carpeta `axia-compliance/` (instrucciones, arranque, registro, mapa y archivos de encargos), como excepción a la regla de no escribir en carpetas de líneas. Desde que exista el Cerebro de Axia Compliance, solo él escribe ahí. Para esta línea, lo que la plataforma ya decidió está en su registro, sección 2: denuncias solo para AEXIS, avisos sin contenido, bitácora sin el dato sensible y acuse con registro de lectura o firma.
- **(09/12/2026) Revisión de la corrida 4** (documento del programador «Corrida 4: puntos por revisar»). Respuestas de la plataforma en `axia-plataforma/revision-corrida-4.md`.
  - **Urgente:** publicar ya, por separado, la corrección de la configuración compartida entre empresas (NOM-030), y revisar si hubo datos cruzados.
  - **Antes de publicar:** no mostrar el enlace de activación en pantalla, y aplicar el filtro por centros u ocultar el campo.
  - **Versiones nuevas:** notificaciones v1.1, bitácora y conservación v1.2, plan anual v1.3, componentes de campo v1.2, usuarios v1.7, reglas generales v1.5 (editor de tablas globales, folio al generarse, ZIP con lo ya guardado, sin nombres de producto), diccionario v1.19.
  - **(09/12/2026, usuario) N3.1, opción (a):** las instalaciones de clientes REPSE son lugares de trabajo de tipo «Instalación de cliente» (LUGAR_TIPO). Ahí aplican solo las obligaciones de la Empresa sobre su propio personal, contado por su lugar de prestación. Encargo a Axia NOMs para definir qué filas aplican.
  - **(09/12/2026, usuario)** El software aún no opera con clientes: la configuración compartida de la NOM-030 no afectó datos reales y su corrección es condición para publicar.

