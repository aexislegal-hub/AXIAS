# AXIA PLATAFORMA — Mapa

Creado el 02/12/2026 por el Cerebro de Axia RH como arranque del proyecto. **Desde esta fecha lo escribe solo el Cerebro de Axia Plataforma.** En el conocimiento del proyecto se llama «AXIA PLATAFORMA - Mapa».

Prioridad: **A** = sin esto alguna línea no funciona o queda expuesta en una inspección o un juicio · **B** = necesario para el PMV · **C** = puede esperar.

---

## 1. Avance por función

| Función | Qué existe | Qué falta | Prioridad |
|---|---|---|---|
| Firma electrónica | Especificación v1.5 con notas de Cerebro; corrida en el software con los módulos de Axia RH | Varios firmantes por documento (Comisión de PTU); incorporar las notas de Cerebro; proveedor de verificación de identidad y de NOM-151; decisiones técnicas del programador | A |
| Usuarios, perfiles y permisos | Reglas sueltas en las especificaciones de las líneas (sección 2) | Catálogo de perfiles, matriz de permisos por pantalla y documento, alta y baja de usuarios, revocación automática, bitácora de accesos | A |
| Acceso por producto contratado | Regla decidida (registro, 5) | Cómo se activa y desactiva una línea por cliente; qué pasa con los datos al desactivar | B |
| Datos sensibles | `DATOS_SENSIBLES_ACCESO` como lista única (registro, 5) | Reglas comunes de consulta, exportación y bitácora para todas las líneas | A |
| Reglas de pantalla y documentos | Vigentes (registro, 4) | Reunirlas en una especificación de la plataforma para programación | B |
| Notificaciones | Cada línea describe sus avisos (correo personal, SMS, Plataforma, app en fase 2) | Canales, plantillas comunes, bitácora de envío como evidencia, reintentos | B |
| Bitácora general y conservación | Bitácora de firma definida; plazos por documento en la tabla de conservación de Axia RH (5.6) | Mecanismo común de bitácora (qué se registra de cada acción) y de conservación y borrado | B |

---

## 2. Perfiles que ya usan las especificaciones (punto de partida para «Usuarios y perfiles»)

Inventario tomado de las especificaciones de Axia RH al 02/12/2026; no es todavía un catálogo decidido.

| Perfil | Dónde aparece | Qué hace hoy |
|---|---|---|
| Administración AEXIS | Parámetros globales (módulo 4, 5.3) | Aprueba parámetros legales con vigencia (UMA, tarifas, salarios mínimos, PTU_COMPUTA) |
| Consultoría AEXIS | Módulos 4, 5, permisos, PTU | Recibe alertas críticas, da visto bueno (D4_VISTO_BUENO), decide rescisiones; ve datos sensibles solo si la Empresa la incluye en `DATOS_SENSIBLES_ACCESO` |
| Recursos Humanos del cliente | Todas las pantallas de eventos | Captura altas y eventos, registra, valida, resuelve solicitudes vencidas, reasigna autorizadores |
| Firmante de RH designado | Firma electrónica (5.6), `FIRMANTES_EMPRESA` | Firma por la Empresa los documentos posteriores de tipo «RH designado»; solo puestos de confianza; designación firmada por el representante |
| Representante legal | Firma electrónica | Firma con e.firma los documentos del alta y los de tipo «Representante»; firma las designaciones |
| Jefatura inmediata (`PERSONA_JEFATURA`) | Permisos, vacaciones, módulo 9, RIT | Primer paso de la cadena de autorización; confirma tiempo extra; ve solo datos no sensibles |
| Dirección del área (`DIRECTOR_AREA`) | Permisos, vacaciones | Último paso de la cadena, si existe |
| Contador | PTU, aguinaldo, módulo 4, módulo 6 | Valida cálculos (PTU_CALCULO_VALIDADO, AGUINALDO_VALIDADO); recibe alertas de IMSS y nómina |
| Persona Trabajadora | Portal: permisos, vacaciones, firma, ACT-1, «Mis registros» | Solicita, firma, confirma, consulta sus documentos y sus registros de jornada |
| Usuarios de datos sensibles (`DATOS_SENSIBLES_ACCESO`) | Permisos, firma, expediente clínico | Únicos que ven D1, D5, video de verificación y datos de salud |
| Integrantes de comisiones mixtas | PTU (FIRMA_COMISION), CMRIT | Firman actas; consultan el expediente de la comisión |
| Responsables de NOM (Axia NOMs) | Firma electrónica, sección 11 (NOM030-D1 a D3) | Designados por la Empresa; el externo firma con e.firma o autógrafa |

Reglas ya decididas que el catálogo debe respetar: nadie autoriza ni firma su propio permiso o documento; la baja o el cambio a un puesto que no sea de confianza revoca la designación de firmante; la jefatura y los reportes generales nunca ven datos sensibles; cada línea solo se muestra si el cliente la contrató.

---

## 3. Dependencias

- **Axia RH:** cláusula VIGÉSIMA SEGUNDA del contrato y aviso de privacidad (cualquier cambio de firma o de datos que afecte su texto se pide por encargo); diccionario único (registro de variables por encargo); tabla de conservación (5.6).
- **Axia NOMs:** designaciones NOM030-D1 a D3 y firmante externo; plantilla cargada para empresas sin Axia RH.
- **Axia CYA:** autentificación de constancias DC-3 (firma de cada representación de la comisión; firma digitalizada solo por acuerdo unánime).
- **Proveedores:** verificación de identidad con INE y video; prestador acreditado para la NOM-151; SMS y correo.

---

## 4. Encargos por conversación

**Firma electrónica** (empezar con la especificación v1.5 y el corte del 21/11/2026 de `cortes/`)
1. Encargos de `axia-rh/encargos-para-axia-plataforma.md`: varios firmantes por documento para la Comisión de PTU; incorporar las notas de Cerebro del 21 y 30/11/2026; anotar la aprobación del sello visible (21/11/2026).
2. Proponer cómo se registra en la especificación una fila nueva de `FIRMA_EMPRESA_DOC` cuando la pide una línea (formato del encargo y validaciones).
3. (02/12/2026, Cerebro) Decisiones que el usuario tomará en esta conversación, con propuesta de Cerebro: (a) orden de firma de la Comisión: integrantes en simultáneo y, si el texto incluye al representante legal, este al final; (b) regla general de la plataforma: un documento no mezcla firma electrónica y autógrafa (ya la siguen el kit de PTU, 8.1.5, y NOM030-D3); (c) sello del integrante de comisión («Integrante de la Comisión, representación de la Empresa / de las personas trabajadoras»), distinto del de `FIRMA_EMPRESA_DOC`; (d) si se pide a Axia RH evaluar que el representante sindical firme con e.firma como firmante externo (hoy el kit de PTU, 8.1.2, solo ofrece autógrafa a quien no tiene usuario).
4. (02/12/2026, Cerebro) Criterio de cierre propuesto: la especificación se cierra con la v1.6 aprobada, los encargos de Axia RH atendidos y la sección 10 contestada por el programador (qué ya decidió al correr la firma con los módulos de Axia RH). El proveedor de verificación con INE y el PSC de la NOM-151 no la detienen: `IDV_SERVICIO` y `NOM151_SERVICIO` no pueden pasar a Sí mientras no haya proveedor contratado. Los plazos de conservación pasan a «Bitácora y conservación».
5. (02/12/2026, Cerebro) Compatibilidad con Axia CYA: su F-3 autentifica la DC-3 con «firma digitalizada» (imagen de la firma), que no es ninguno de los tipos de esta especificación. Su mapa lo marca «Verificar compatibilidad»; Axia CYA aún no tiene `encargos-para-axia-plataforma.md`.

**Usuarios y perfiles** (nueva)
1. Proponer el catálogo de perfiles a partir del inventario de la sección 2, la matriz de permisos por pantalla y documento, y el flujo de alta, cambio y baja de usuarios con bitácora.
2. Definir cómo se activa una línea por cliente (acceso por producto contratado) y qué ve consultoría.
3. (02/12/2026, Cerebro) Propuesta de estructura: separar (i) perfiles de acceso que se asignan (Administración AEXIS, Consultoría AEXIS, Recursos Humanos, Contador, Representante legal, Persona Trabajadora); (ii) atribuciones que se derivan de los datos y se revocan solas al cambiar el dato (jefatura y dirección del organigrama, firmante de RH designado, integrantes de comisiones, responsables de NOM); y (iii) la lista `DATOS_SENSIBLES_ACCESO`, que se suma a cualquier perfil.
4. (02/12/2026, Cerebro) Faltan en el inventario: un administrador de usuarios del cliente (la especificación de firma ya avisa al «contacto de la empresa», que no es un perfil definido) y el «usuario maestro de AEXIS» que pidió Axia NOMs el 01/12/2026 (`axia-noms/encargos-para-axia-rh.md`, con propuesta de perfiles base). Ese encargo se dirigió a Axia RH antes de crear la plataforma; corresponde trasladarlo a un `axia-noms/encargos-para-axia-plataforma.md`.
5. (02/12/2026, Cerebro) Decisiones que el usuario tomará en esta conversación: quién da de alta y baja a los usuarios del cliente (consultoría AEXIS, un administrador del cliente o ambos); si el contador puede ser externo (despacho con varias empresas); si un usuario puede operar varias razones sociales (consultor o grupo empresarial).

---

## 5. Vigilancia normativa

Ver la sección 13 de las instrucciones del proyecto. Pendientes de verificar heredados: acreditación del prestador para la NOM-151 en el padrón de la Secretaría de Economía; convenio del proveedor de verificación con el INE; reglamento de la LFPDPPP 2025.

---

## 6. Orden de trabajo sugerido (02/12/2026)

1. Firma electrónica: encargos de Axia RH (varios firmantes) y versión 1.6 de la especificación.
2. Usuarios y perfiles: catálogo y matriz de permisos.
3. Especificación de reglas generales de pantallas y documentos para programación.
4. Notificaciones, bitácora general y conservación.
