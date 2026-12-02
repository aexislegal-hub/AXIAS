> Copia del «Corte - Firma electrónica» del proyecto de Axia RH, trasladada por el Cerebro de Axia RH el 02/12/2026 al crear Axia Plataforma. Desde esa fecha, la conversación «Firma electrónica» de Axia Plataforma lo reemplaza con su propio corte. Novedades posteriores al corte: el usuario aprobó el sello visible (decisión 19) el 21/11/2026; notas de Cerebro en la especificación del 21/11 (P8) y del 30/11/2026 (NOM030-D1 a D3 y firmante externo); encargo de varios firmantes en `axia-rh/encargos-para-axia-plataforma.md`.

# Corte - Firma electrónica

Corte de estado del 21/11/2026 (17:55, hora de Cancún). Reemplaza al corte del 18/11/2026 (10:40). Aplica los encargos 6 y 7 de la sección «Firma electrónica» del mapa y armoniza la especificación con el registro del 21/11/2026. Especificación: v1.5.

Por autorización expresa del usuario (12/11/2026), esta conversación genera también las instrucciones para modificar la cláusula del contrato (apartado 9). La especificación funcional está en «AXIARH - Firma electrónica - Especificación para programación» (v1.5).

## 1. DOCUMENTO
Pendiente transversal de firma electrónica (resuelto; registro 4.11). Define las reglas de todos los documentos con FIRMA_MODALIDAD = Electrónica y la cláusula VIGÉSIMA SEGUNDA del contrato, «Formalización por medios electrónicos» (CL_FIRMA_ELECTRONICA). Rige a toda la familia Axia.

## 2. ESTADO
- Decisiones del usuario del 12, 13, 16, 17, 18 y 20/11/2026, integradas por Cerebro en el registro (4.11). Aprobaciones provisionales hasta la revisión final.
- Desfases señalados en el corte del 18/11 (registro 4.11 y 4.9, mapa del módulo 10): corregidos por Cerebro.
- Especificación funcional: v1.5 (21/11/2026).
- Cláusula 22 del contrato: aplicada por el paquete de contratación (encargo 7, contrato rev. 506, 20/11/2026).
- Encargos del mapa para esta conversación: 1 a 7 cumplidos.

## 3. DECISIONES VIGENTES
1. (12/11) Dos tipos de firma electrónica para la Persona Trabajadora, a elección por persona: firma electrónica simple (FES), por omisión, y e.firma del SAT, como opción reforzada.
2. (12/11) Ninguno de los dos requiere contratar a un PSC. La FES es válida sin PSC; el PSC solo aporta la prueba certificada de integridad y fecha.
3. (12/11) FES: código de un solo uso al correo personal de la carátula y, según la empresa, al celular; bitácora y hoja de evidencias al final del PDF; hash SHA-256 del PDF final; envío inmediato al correo personal del PDF firmado con su hash en el texto del correo.
4. (12/11; ampliada el 16/11) Primera firma con verificación de identidad: presencial por RH; con INE y video de aceptación (decisión 15); o con e.firma. Si no, firma autógrafa. La FES remota sin verificación se permite con alerta.
5. (12/11) e.firma: la plataforma valida el certificado con el SAT. La firma se genera en el dispositivo de quien firma; la plataforma nunca recibe ni guarda el archivo .key ni la contraseña.
6. (12/11) El representante legal firma siempre con e.firma los documentos que le corresponden.
7. (12/11) Alerta 30 días antes del vencimiento del certificado del representante. Con el certificado vencido o revocado no se envían a firma electrónica los documentos que firma el representante.
8. (12/11) Constancia de conservación NOM-151: servicio aparte y opcional por empresa (NOM151_SERVICIO).
9. (12, 13 y 17/11) Firma autógrafa obligatoria, sea cual sea FIRMA_MODALIDAD: convenio de terminación y finiquito, recibo de finiquito, acuerdo de descuento, el RIT y el acta de la CMRIT (depósito), FD-1 a FD-5, FR-2 y FON-1 (recibido). La FR-1 sigue FIRMA_MODALIDAD en sus tres momentos.
10. (12/11; ajustada el 16/11) Sin biometría por omisión. La biometría solo se usa en la verificación con INE y video (decisión 15), con consentimiento expreso de la persona.
11. (12/11) El sistema exporta un paquete probatorio por documento, para el desahogo del art. 836-D LFT.
12. (12/11) Firmante designado de RH: además del representante, firma por la Empresa la persona de RH designada en FIRMANTES_EMPRESA, solo en puestos de confianza con funciones de dirección o administración, con usuario y código a su correo institucional (y celular según FES_CANAL_OTP) o con su e.firma. La designación la firma el representante con e.firma (constancia con folio); se revoca por el representante o en automático por baja, cambio a un puesto que no sea de confianza o fecha de fin.
13. (12/11) Todos los documentos de contratación del alta los firma el representante legal, sin importar su tipo.
14. (12, 17, 18 y 20/11) Documentos posteriores al alta: representante para adenda de confidencialidad, MOD-1, designación de firmante e INC-1; RH designado para LIC-1, LIC-3, INC-2, SUS-1, SUS-2, MOD-2, MOD-4, MOD-5, FR-1 por emisión o modificación, carta responsiva y asignación de correo posteriores, nuevas versiones del perfil y comunicados; acta de devolución según DEV_FIRMA_FORMA (electrónica: RH designado y, sin él, el representante; autógrafa: quien recibe, DEV_RECIBE); D-14 solo lo firma la Persona Trabajadora (FIRMA_D14); ACT-1 sin firma. Se puede subir de RH a Representante, nunca al revés; sin firmante de RH vigente, firma el representante; RH no firma por la Empresa sus propios documentos.
15. (16/11; acotada el 18/11) Verificación con INE y video de aceptación, solo en la contratación. Opción de MEDIO_IDENTIFICACION, disponible solo si la empresa contrata el servicio (IDV_SERVICIO). Flujo: consentimiento expreso confirmado con código, validación de la credencial para votar con el INE por un proveedor con convenio, prueba de vida, cotejo facial y video de aceptación con guion y código aleatorio.
16. (16/11) Condición legal de la verificación con INE y video (riesgo explicado una vez): siempre opcional para la persona; quien no consienta, lo revoque o no tenga credencial para votar se verifica de forma presencial, con e.firma o en papel, sin consecuencia laboral. Una verificación fallida (dos intentos) no impide la contratación. La plantilla biométrica se borra tras el cotejo y el proveedor no conserva imágenes ni video; la Empresa conserva el video y los resultados como evidencia de la firma.
17. (18/11) El cambio de correo o teléfono se verifica siempre de forma presencial, sin biometría.
18. **(21/11, armonización con el registro 4.9) El video y los resultados de la verificación con INE solo los ven los usuarios de DATOS_SENSIBLES_ACCESO** (lista única de datos sensibles de la plataforma); consultoría, solo si la Empresa la incluye. La jefatura y los reportes generales solo ven el medio de identificación y la fecha; el paquete probatorio con video solo lo descargan esos usuarios. Sustituye «RH y consultoría» de la v1.4.
19. **(21/11, propuesta de esta conversación; aprobada por el usuario el 21/11/2026, según el registro) Sello visible de firma** (encargo 6; especificación 6.1): antes de firmar, «Pendiente de firma electrónica»; después, nombre del firmante, fecha y hora del centro de trabajo, tipo de firma (FES con código, o e.firma con RFC y número de certificado), carácter de representación de la Empresa (con folio de designación si es RH), folio de firma, folio del documento, huella corta del documento sin firmas (16 caracteres del SHA-256) y «Ver hoja de evidencias». No imprime correo, teléfono, IP ni medio de identificación. No agrega datos a la bitácora.

## 4. DECISIONES QUE CAMBIAN EL REGISTRO O EL MAPA
Integradas por el Cerebro de Axia RH antes del traslado (registro de Axia RH, 4.11; mapa; diccionario único). Se conservan como historial:
1. Registro 4.11, primer renglón: especificación **v1.5 (21/11/2026)**.
2. Registro 4.11: agregar las decisiones 18 y 19.
3. Mapa, encargos de «Firma electrónica»: 6 y 7 cumplidos en la v1.5. Del encargo 6: el sello no agrega datos a la bitácora, por lo que el inciso l) del aviso de privacidad no necesita ampliarse.
4. Diccionario único: variables derivadas nuevas del sello (FIRMA_FECHA, FIRMA_HORA, FIRMA_FOLIO, DOC_FOLIO, HASH_ORIGEN, HASH_ORIGEN_CORTO, FIRMANTE_SELLO_NOMBRE, FIRMANTE_SELLO_RFC, EFIRMA_SERIE). FIRMA_EMPRESA_DOC admite un tercer valor, «Sin firma de la Empresa» (D-14).
5. Observación para el kit de PTU: la especificación cubre documentos con un firmante por parte. El kit de PTU decidió el 21/11/2026 que los documentos de la Comisión admiten firma electrónica (FIRMA_COMISION); falta ampliar la especificación a varios firmantes (encargo pendiente en `axia-rh/encargos-para-axia-plataforma.md`).

## 5. VARIABLES Y REGLAS DEL SISTEMA

- FIRMA_MODALIDAD · alta · Autógrafa / Electrónica · sin cambio. Se ignora en los documentos de firma autógrafa obligatoria.
- TIPO_FIRMA · alta · FES (imprime «firma electrónica con código de verificación de un solo uso») / e.firma (imprime «firma electrónica avanzada expedida por el Servicio de Administración Tributaria»); por omisión FES · 22.1 y 22.2.
- MEDIO_IDENTIFICACION · alta · Presencial / INE y video de aceptación / e.firma / Remota sin verificación · 22.2.
- BIOMETRICO_FIRMA_CONSENT · alta, la otorga la persona en la Plataforma · Sí / No, con fecha y hora y versión del texto · solo en la contratación. Distinta de BIOMETRICO_JORNADA_CONSENT.
- IDV_SERVICIO · empresa · Sí / No; por omisión No; se cobra aparte.
- CODIGO_VIDEO, FECHA_VIDEO · sistema · guion del video de la contratación.
- PLATAFORMA_FIRMA · empresa · 22.1 y constancia de designación.
- PORTAL_DESCARGA · empresa desde el 21/11/2026 (decisión P8; antes alta) · 22.4.
- TRAB_TELEFONO · carátula · obligatorio con FES y FES_CANAL_OTP = Correo y SMS.
- FES_CANAL_OTP · empresa · Correo / Correo y SMS; por omisión Correo y SMS.
- NOM151_SERVICIO · empresa · Sí/No; por omisión No · 22.3.
- REP_EFIRMA_RFC y REP_EFIRMA_VIGENCIA · empresa · se leen del certificado del representante.
- FIRMA_ENLACE_DIAS · empresa · entero, por omisión 5.
- FIRMANTES_EMPRESA · empresa · tabla de firmantes designados de RH.
- FIRMA_EMPRESA_NOMBRE y FIRMA_EMPRESA_CARGO · sistema · del firmante de RH que firmó.
- FIRMA_EMPRESA_DOC · plataforma, por tipo de documento y momento · Representante / RH designado / Sin firma de la Empresa.
- DESIGNACION_FOLIO, DESIGNACION_INICIO, DESIGNACION_FIN, FIRMANTE_NOMBRE, FIRMANTE_PUESTO, FIRMANTE_CORREO, FIRMANTE_TELEFONO · sistema · constancia de designación.
- **FIRMA_SELLO_TRAB y FIRMA_SELLO_EMPRESA** · derivadas · sello visible de la especificación 6.1. Sus componentes, también derivados: FIRMA_FECHA y FIRMA_HORA (hora del centro, CENTRO_ZONA_HORARIA), FIRMA_FOLIO, DOC_FOLIO, HASH_ORIGEN y HASH_ORIGEN_CORTO, FIRMANTE_SELLO_NOMBRE, FIRMANTE_SELLO_RFC y EFIRMA_SERIE.
- Leídas de otros módulos: DEV_FIRMA_FORMA y DEV_RECIBE (módulo 4), FIRMA_D14 (kit de PTU), DATOS_SENSIBLES_ACCESO (configuración de la empresa), CENTRO_ZONA_HORARIA (catálogo de centros).
- FIRMA_EVIDENCIA · sistema, por documento · hoja de evidencias y paquete exportable.

Reglas: especificación v1.5, secciones 4 a 9 y 11; sello visible en la 6.1.

## 6. DEPENDENCIAS
- Contrato de encargo con el proveedor de verificación de identidad: confidencialidad, supresión de imágenes, video y plantillas tras el resultado, prohibición de usos propios, ubicación de servidores, convenio vigente con el INE. El usuario está evaluando proveedores.
- Contrato de servicios AEXIS–cliente: IDV_SERVICIO y NOM151_SERVICIO como servicios aparte; exportación del paquete probatorio si el cliente deja la plataforma.
- Diccionario único de variables: FIRMANTES_EMPRESA, FIRMA_EMPRESA_NOMBRE y FIRMA_EMPRESA_CARGO son comunes a todos los módulos; variables del sello.
- Kit de PTU: varios firmantes por documento (FIRMA_COMISION).
- Tabla de conservación de documentos: plazo de resguardo de documentos firmados, evidencias, videos y designaciones.
- Resueltas: aviso de privacidad (encargos 2 y 6 del paquete, 17 y 20/11), cláusula 22 (encargo 7 del paquete, 20/11), FR-1 (registro de Axia RH, 4.4), firmante de RH del módulo de permisos (v1.1), acta de devolución (registro de Axia RH, 4.11).

## 7. PENDIENTES
- [x] (12/11) Representante con e.firma; regla de vencimiento; firmante designado de RH; tabla de quién firma por la Empresa.
- [x] (16/11) Verificación con INE y video: tipo de prueba (video).
- [x] (18/11) Encargos 2 a 5 del mapa. Especificación v1.4.
- [x] (21/11) Encargos 6 y 7 del mapa; armonización con DATOS_SENSIBLES_ACCESO y con FIRMA_D14. Especificación v1.5.
- [x] (21/11) Aprobación del usuario del sello visible (decisión 19).
- [ ] Varios firmantes por documento (Comisión de PTU).
- [ ] Elegir proveedor de verificación de identidad y, si se ofrece, PSC para la NOM-151 (confirmar su acreditación en el padrón de la Secretaría de Economía).
- [ ] Contrato de encargo con el proveedor de verificación.
- [ ] Decisiones técnicas del programador (especificación, sección 10).

## 8. CONTRADICCIONES
1. **D-14 (resuelta en la v1.5).** Rige el kit de PTU: solo firma la Persona Trabajadora (FIRMA_D14).
2. **Acceso al video (resuelta en la v1.5).** Rige DATOS_SENSIBLES_ACCESO.
3. **Párrafo de firma del final del contrato (resuelta).** Depende de FIRMA_MODALIDAD; lo aplicó el paquete de contratación.

## 9. INSTRUCCIONES DE MODIFICACIÓN DEL CONTRATO (historial)

Aplicadas por el paquete de contratación (contrato rev. 506, 20/11/2026). El texto vigente de la cláusula VIGÉSIMA SEGUNDA está en el paquete de contratación de Axia RH (`axia-rh/especificaciones/paquete-de-contratacion-version-final.txt`). Cualquier cambio a esa cláusula se pide a Axia RH por encargo.
