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
| Usuarios, perfiles, roles y permisos por pantalla | **Por diseñar** (inventario de perfiles en uso en el mapa) |
| Reglas de pantalla y de documentos de todo el sistema | Vigentes (sección 4) |
| Notificaciones (correo, SMS, app) y bitácora general | Por diseñar; hoy cada especificación de línea describe sus avisos |
| Mecanismo de conservación de documentos | Por diseñar; los plazos los fija cada línea en su tabla de conservación (registro de Axia RH, 5.6) |

---

## 2. Alcance y puntos de contacto

- (02/12/2026, decisión del usuario) **Proyecto propio para las funciones comunes de la página.** Entran: usuarios, perfiles, roles y permisos; acceso por producto contratado; lista única de datos sensibles; firma electrónica completa; reglas generales de pantallas y documentos; notificaciones; bitácora general y mecanismo de conservación. Cada línea conserva su materia, quién firma cada documento suyo y con qué forma, y los plazos de conservación de sus documentos.
- (02/12/2026, decisión del usuario) **La base común sigue en Axia RH.** El diccionario único, la arquitectura y las convenciones los mantiene el Cerebro de Axia RH; se revalúa cuando una segunda línea genere documentos. Las variables de configuración de la plataforma (usuarios, accesos, firma, notificaciones) las decide Axia Plataforma y Axia RH las registra en el diccionario sin cambiar su contenido, por encargo (`encargos-para-axia-rh.md`).
- **Variables de la plataforma ya registradas en el diccionario único** (sección 1.3 y 4.3): PLATAFORMA_FIRMA, PORTAL_DESCARGA, FES_CANAL_OTP, NOM151_SERVICIO, IDV_SERVICIO, FIRMA_ENLACE_DIAS, FIRMANTES_EMPRESA, FIRMA_EMPRESA_DOC, DATOS_SENSIBLES_ACCESO, REP_EFIRMA_RFC, REP_EFIRMA_VIGENCIA (empresa); FIRMA_MODALIDAD, TIPO_FIRMA, MEDIO_IDENTIFICACION, BIOMETRICO_FIRMA_CONSENT, TRAB_TELEFONO (alta); y las derivadas del sello y de la firma (sección 6 del diccionario).
- **Lo que las líneas leen de la plataforma:** sellos de firma (FIRMA_SELLO_TRAB, FIRMA_SELLO_EMPRESA), FIRMA_EMPRESA_NOMBRE y FIRMA_EMPRESA_CARGO, CLAUSULA_FIRMA_ELECTRONICA (texto común del paquete de contratación), estados de firma y hoja de evidencias.
- **Lo que la plataforma lee de las líneas:** la cláusula de formalización por medios electrónicos del contrato (Axia RH, cláusula VIGÉSIMA SEGUNDA) y el aviso de privacidad (Axia RH); la tabla de quién firma cada documento y la lista de firma autógrafa obligatoria; los datos de empresa, centros (CENTRO_ZONA_HORARIA para la hora del sello), puestos (clasificación de confianza para los firmantes de RH) y personas.
- **Coordinación:** las líneas escriben sus pedidos en `[su carpeta]/encargos-para-axia-plataforma.md`; el Cerebro de Axia Plataforma solo marca ahí los atendidos.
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

---

## 5. Decisiones heredadas — Accesos y datos sensibles (registro de Axia RH, 2 y 4.9)

(30/11/2026, decisión del usuario; encargo de Axia NOMs, C8 de su mapa) **Empresas sin Axia RH y acceso por producto contratado.**
- Una empresa puede existir en la plataforma sin haber contratado Axia RH. Sus niveles de empresa, centros y personas pueden llenarse en parte con la carga de plantilla de Axia NOMs (nómina, cédula del SUA o formato propio), en las mismas tablas y con los nombres del diccionario único. Solo se llenan los campos que trae la carga o que exigen las NOMs contratadas; la obligatoriedad de los demás campos del diccionario aplica cuando se genera un documento de Axia RH.
- Cada pantalla, módulo y documento pertenece a una línea y solo se muestra si el cliente la contrató. Un cliente sin Axia RH no ve ni genera nada de Axia RH.
- Si después contrata Axia RH, sus datos se completan sin recaptura: el alta pide solo lo que falta.
- Variable nueva de empresa: CLIENTE_AVISO_PROPIO (Sí/No, sin valor por omisión): si el cliente tiene aviso de privacidad propio para personas trabajadoras. Por ahora la usa solo Axia NOMs; no cambia la generación del aviso de privacidad del paquete de contratación.
- (21/11/2026, encargo 8; decisión 32 del paquete, 4.3 bis) **D1 y D5, datos sensibles:** la evidencia, el SUS-1 de D1 y el tipo del evento solo los ve el personal de RH autorizado en DATOS_SENSIBLES_ACCESO (nueva, configuración de la empresa; consultoría solo si la Empresa la incluye); jefatura, dirección y reportes generales solo ven «Suspensión» y las fechas; en SUS-3, EVENTO_ORIGEN_NOMBRE dice «suspensión de la relación de trabajo»; cada consulta queda en la bitácora. (21/11/2026, propuesta de Cerebro aprobada por el usuario) DATOS_SENSIBLES_ACCESO es la lista única de usuarios autorizados para datos sensibles de toda la plataforma: la usan también el expediente clínico, la verificación con INE y video y cualquier otro dato sensible del aviso.

---

## 6. Pendientes heredados

- [ ] Varios firmantes por documento para la Comisión de PTU (`axia-rh/encargos-para-axia-plataforma.md`).
- [ ] Incorporar en la siguiente versión de la especificación de firma las notas de Cerebro del 21/11 y del 30/11/2026.
- [ ] Elegir proveedor de verificación de identidad (INE y video) y, si se ofrece, prestador acreditado para la NOM-151; contrato de encargo con el proveedor.
- [ ] Decisiones técnicas del programador (especificación de firma, sección 10).
- [ ] Plazo de conservación de documentos firmados, evidencias, videos y designaciones (coordinar con la tabla de conservación de Axia RH, 5.6).
- [ ] Diseñar usuarios, perfiles, roles y permisos (mapa, sección 2).
