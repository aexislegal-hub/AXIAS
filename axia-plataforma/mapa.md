# AXIA PLATAFORMA — Mapa

Creado el 02/12/2026 por el Cerebro de Axia RH como arranque del proyecto. **Desde esta fecha lo escribe solo el Cerebro de Axia Plataforma.** Es el documento «AXIA PLATAFORMA - Mapa»; el proyecto lo lee del repositorio (sin copia aparte). Última actualización: 05/12/2026 (integración del corte de «Usuarios y perfiles» del 04/12/2026 y de los encargos recibidos de Axia NOMs y Axia RH).

Prioridad: **A** = sin esto alguna línea no funciona o queda expuesta en una inspección o un juicio · **B** = necesario para el PMV · **C** = puede esperar.

---

## 1. Avance por función

| Función | Qué existe | Qué falta | Prioridad |
|---|---|---|---|
| Firma electrónica | Especificación v1.5 con notas de Cerebro (21/11, 30/11 y 05/12/2026); corrida en el software con los módulos de Axia RH | Varios firmantes (Comisión de PTU y comisión de seguridad e higiene); prueba de integridad sin copia en poder de la Persona Trabajadora y puesta a disposición (nota del 05/12); firma de externos por enlace sin usuario; tipos de documento de la NOM-030 y la NOM-019; incorporar las notas; proveedores de correo, SMS, verificación de identidad y NOM-151; decisiones técnicas del programador | A |
| Usuarios, perfiles y permisos | **Decidida** (corte del 04/12/2026; registro, 7): niveles, perfiles, funciones calculadas, matriz por módulo, alta, cambio y baja, varias empresas, contador sin usuario | Especificación para programación (la redacta el Cerebro); armonizar la matriz de permisos de la NOM-035 (sección 7) | A |
| Acceso por producto contratado | **Decidida** (registro, 5 y 7.5): activación, suspensión y cancelación por línea con exportación de 15 días | Especificación para programación (con la de usuarios) | B |
| Datos sensibles | `DATOS_SENSIBLES_ACCESO` como lista única de usuarios de la Empresa; AEXIS accede por su perfil (registro, 5 y 7) | Reglas comunes de consulta, exportación y bitácora; resolver la contradicción de la NOM-035 (sección 7); agregar los datos que pide Axia NOMs (sección 6) | A |
| Acceso pericial | **Decidido** (registro, 7.6) | Especificación (con la de usuarios) | B |
| Muro de comunicación interna | **Decidido** (registro, 8) | Especificación; Axia RH verifica el aviso de privacidad (fotografías) | C |
| Bandeja de entrada y acciones rápidas | **Decidida** (registro, 8) | Especificación; cada línea define sus tipos de pendiente | B |
| Entrevista inicial del cliente | **Decidida** (registro, 8) | Especificación; preguntas y documentos de cada línea (encargo a Axia RH; Axia NOMs y Axia Compliance aportan las suyas) | B |
| Reglas de pantalla y documentos | Vigentes (registro, 4), con el visor sin descarga del perfil Trabajador | Reunirlas en una especificación; decidir las propuestas de las líneas (sección 6: pantallas sin nombres técnicos, hoja membretada) | B |
| Notificaciones | Cada línea describe sus avisos; insumos del corte de usuarios (registro, 7.9) | Canales, plantillas comunes, bitácora de envío, reintentos; propuestas de Axia NOMs (sección 6) | B |
| Bitácora general y conservación | Bitácora de firma definida; lista de eventos del corte de usuarios (registro, 7.9); plazos en la tabla de conservación de Axia RH (5.6) | Mecanismo común de bitácora y de conservación y borrado | B |
| Funciones comunes que proponen las líneas | Encargos de Axia NOMs (sección 6) | Decidir si son de la plataforma: calendario común, plan anual de cumplimiento, usuario maestro de AEXIS, motor de gráficas, motor de IA con lista cerrada, captura móvil sin conexión | B |

---

## 2. Catálogo de perfiles (decidido el 04/12/2026)

Sustituye al inventario del 02/12/2026. Detalle y matriz: corte de «Usuarios y perfiles» (secciones 3 y 3 bis) y registro, sección 7.

| Nivel | Perfil o figura | Cómo se obtiene |
|---|---|---|
| 0 | Administración AEXIS | La asigna AEXIS |
| 1 | Consultoría AEXIS (por cliente asignado) | La asigna Administración AEXIS |
| 2 | Administrador de la Empresa (uno) | Lo crea Administración AEXIS al contratar |
| 2 | Recursos Humanos (plantilla fija) | Lo crean el Administrador o Consultoría |
| 2 | Perfil configurable (por módulo, acción y centro) | Lo arman el Administrador o Consultoría |
| 2 | Trabajador (portal) | Se crea con el alta o la carga de plantilla |
| — | Funciones calculadas: jefatura, dirección, representante legal, firmante de RH, integrantes de comisiones, responsables de NOM | Salen del organigrama, de la designación o del acta; se suman a cualquier perfil y se quitan solas |
| — | Contador y externos con función | Sin usuario; actúan por correo o por enlace |
| — | Perito o actuario | Acceso pericial temporal de solo lectura |

Reglas que el catálogo respeta: nadie resuelve, valida ni firma lo suyo; un usuario por persona; la baja o el cambio de puesto revocan permisos y funciones; la jefatura y los reportes generales nunca ven datos sensibles; cada línea solo se muestra si el cliente la contrató.

---

## 3. Dependencias

- **Axia RH:** cláusula VIGÉSIMA SEGUNDA y aviso de privacidad (encargos del 05/12/2026); diccionario único (registro de variables por encargo); tabla de conservación (5.6); preguntas de la entrevista inicial.
- **Axia NOMs:** designaciones NOM030 y firmante externo; plantilla cargada para empresas sin Axia RH; matriz de permisos de la NOM-035; encargos de la sección 6.
- **Axia CYA:** autentificación de constancias DC-3 (firma de cada representación; firma digitalizada solo por acuerdo unánime).
- **Axia Compliance:** procedimiento de denuncias y lo que AEXIS reporta a la Empresa (decisión 37); preguntas de la entrevista inicial.
- **Contrato de servicios AEXIS–cliente** (fuera del proyecto): registro, 7.8.
- **Proveedores:** correo y SMS (sin ellos no funciona la FES); verificación de identidad con INE y video; prestador acreditado para la NOM-151.

---

## 4. Encargos por conversación

**Firma electrónica** (empezar con la especificación v1.5, sus notas de Cerebro y el corte del 21/11/2026 de `cortes/`)
1. Encargos de `axia-rh/encargos-para-axia-plataforma.md`: varios firmantes para la Comisión de PTU; incorporar las notas de Cerebro.
2. Proponer cómo se registra una fila nueva de `FIRMA_EMPRESA_DOC` cuando la pide una línea (formato del encargo y validaciones).
3. (02/12/2026) Decisiones con propuesta de Cerebro: (a) orden de firma de la Comisión: integrantes en simultáneo y, si el texto incluye al representante legal, este al final; (b) regla general: un documento no mezcla firma electrónica y autógrafa (ya la siguen el kit de PTU, 8.1.5, y NOM030-D3); (c) sello del integrante de comisión, distinto del de `FIRMA_EMPRESA_DOC`; (d) si se pide a Axia RH evaluar que el representante sindical firme con e.firma como externo.
4. (02/12/2026) Criterio de cierre propuesto: v1.6 aprobada, encargos de Axia RH atendidos y sección 10 contestada por el programador. Los proveedores de INE y de NOM-151 no la detienen: `IDV_SERVICIO` y `NOM151_SERVICIO` no pasan a Sí sin proveedor contratado. Los plazos de conservación pasan a «Bitácora y conservación».
5. (02/12/2026) Axia CYA: su F-3 usa «firma digitalizada» (imagen de la firma), que no es ninguno de los tipos de la especificación. Axia CYA aún no tiene `encargos-para-axia-plataforma.md`.
6. **(05/12/2026) Nota de Cerebro del 05/12 (decisiones 30, 31 y 40 de «Usuarios y perfiles»):** rehacer la prueba de integridad sin copia en poder de la Persona Trabajadora (valorar sello de tiempo o NOM-151); puesta a disposición con confirmación; datos de localización del art. 836-C LFT en el paquete probatorio; forma de firma de los externos por enlace sin usuario.
7. **(05/12/2026) Encargos de Axia NOMs** (`axia-noms/encargos-para-axia-plataforma.md`): tipos CSH-1 a CSH-10 de la NOM-019 con varios firmantes y acuses; NOM-030: suplente en NOM030-D2, enlace interno en NOM030-D3, tipos NOM030-DX, PR, RI e IA, bloque de acuses de la comisión que no altere el contenido sellado, firma con FES del titular de AEXIS cuando AEXIS es el externo.
8. (05/12/2026) Encargo de Axia RH del 03/12: proveedores de correo y SMS en modo de prueba antes de habilitar la firma; el aviso «No hay proveedor de correo configurado» solo para Administración AEXIS; valorar llevar «Firmas electrónicas» al panel general.

**Usuarios y perfiles** — encargos 1 y 2 cumplidos (corte del 04/12/2026). La conversación no tiene encargos abiertos; si el usuario resuelve la contradicción de la sección 7, la aplica en su corte.

**Cerebro**
1. Especificación para programación de «Usuarios y perfiles» con acceso por producto, acceso pericial, muro, bandeja y entrevista inicial (`especificaciones/usuarios-y-perfiles.md`).

---

## 5. Vigilancia normativa

Ver la sección 13 de las instrucciones del proyecto. Verificado en el corte de «Usuarios y perfiles» (03 y 04/12/2026) con los textos que entregó el usuario: Código de Comercio (reforma DOF 14-11-2025), LFPDPPP 2025 (DOF 20-03-2025, reforma 14-11-2025) y LFT (reforma DOF 14-05-2026). Pendientes: acreditación del prestador para la NOM-151 en el padrón de la Secretaría de Economía; convenio del proveedor de verificación con el INE; reglamento de la LFPDPPP 2025.

---

## 6. Encargos recibidos de las líneas (pendientes al 05/12/2026)

**Axia NOMs** (`axia-noms/encargos-para-axia-plataforma.md`, 02/12/2026), además de los de firma (sección 4):
- Hoja membretada de AEXIS como excepción a la convención de marca (aprobada por el usuario en Axia NOMs): regla de documentos con marca por tipo de documento, carga y versionado de AEXIS_MEMBRETE, membrete como fondo con el PDF por impresión del navegador; además, hoja membretada de la Empresa (EMPRESA_MEMBRETE).
- Usuario maestro de AEXIS: seguimiento en tiempo real de todos los clientes, ventanas y recordatorios por evento, catálogos de plataforma con versión y vigencia, asignación de perfiles y consultores. Parte ya cubierta por las decisiones 2 y 3 de «Usuarios y perfiles».
- Perfiles: insumo para el catálogo (cubierto en lo general por el corte del 04/12/2026; queda la contradicción de la sección 7 y las atribuciones propias de cada NOM, que entran como funciones calculadas o perfil configurable).
- Datos sensibles: respuestas y ficha individual de la NOM-035, Guía I, NOM035_VALORACION, opinión médica de la NOM-030; bitácora de accesos inalterable.
- Notificaciones y tareas programadas: periodicidades por mes calendario con aviso «vence hoy»; correo de dominio neutro, SMS o mensajería; códigos de un solo uso para personas trabajadoras; avisos a integrantes de comisión solo dentro de su turno (propuesta como regla general), salvo riesgo grave e inminente.
- Motor de gráficas que se impriman igual que en pantalla; motor de IA con lista cerrada de numerales, revisado por AEXIS.
- Calendario común de la familia (vistas, colores, arrastrar y soltar, conexión por fases con calendarios externos).
- Funciones de la comisión de seguridad e higiene: perfiles INTEGRANTE_CSH y ASESOR_CSH, bandeja con guía, captura móvil sin conexión, reportes por QR, asistente con IA opcional.
- Plan anual de cumplimiento común a todo el software.
- NOM-030: perfiles (responsable, suplente, enlace interno, responsable de ejecución, puestos de respuesta inmediata), visita en el calendario, membrete solo en NOM030-IA, plan anual y captura móvil sin conexión.

**Axia RH** (`axia-rh/encargos-para-axia-plataforma.md`, 03/12/2026), además de los de firma (sección 4):
- Regla general de pantallas sin nombres técnicos: ninguna etiqueta o mensaje muestra nombres de variables, números de sección, claves internas ni nombres de servicios técnicos; las claves solo en reportes técnicos y en la bitácora. Propuesta de Cerebro: adoptarla como regla de todo el sistema (decisión del usuario).

---

## 7. Contradicciones abiertas

| # | Contradicción | Propuesta | Estado |
|---|---|---|---|
| C1 | **Resultados individuales de la NOM-035.** «Usuarios y perfiles» (decisión 37, 04/12/2026) los deja ver a AEXIS y al Administrador de la Empresa. Axia NOMs (matriz de permisos de la NOM-035, principio 1, y registro del 30/11/2026) decidió antes que solo los ve AEXIS y que NOM035_VALORACION solo la ven AEXIS y el contacto de canalización; la Empresa ve estados, nunca respuestas | Mantener el criterio de Axia NOMs, que es el más protector y el que se apoya en la NOM-035: el Administrador de la Empresa ve estados y resultados por grupo, no fichas individuales; las ve solo si es el contacto de canalización y para canalizar. La decisión 37 se ajusta en ese punto | **Decisión del usuario** |
| C2 | **Perfiles de la matriz de la NOM-035 frente al catálogo de la plataforma.** La matriz de Axia NOMs trata a Recursos Humanos como «Administrador del cliente», asignado por AEXIS, y a la jefatura como perfil que asigna RH. En la plataforma son figuras distintas: Administrador de la Empresa y RH; y la jefatura es una función calculada del organigrama | Axia NOMs ajusta su matriz al catálogo de la plataforma al emitir su siguiente versión (sin cambiar lo que cada perfil ve dentro de la NOM-035). Cerebro lo comunica por el usuario | Propuesta |
| C3 | **Copia de los documentos en poder de la Persona Trabajadora.** La especificación de firma v1.5 entrega la copia por correo; las decisiones 30 y 31 la suprimen | Aplicada por nota de Cerebro del 05/12/2026; falta el rediseño de la prueba de integridad (sección 4, Firma, punto 6) | En curso |

---

## 8. Orden de trabajo sugerido (05/12/2026)

1. Decisión del usuario sobre C1 y sobre la regla de pantallas sin nombres técnicos.
2. Especificación para programación de «Usuarios y perfiles» (Cerebro).
3. Firma electrónica: v1.6 con las notas de Cerebro, varios firmantes (PTU y comisión de seguridad e higiene), prueba de integridad sin copia y tipos de la NOM-030 y la NOM-019.
4. Funciones comunes que proponen las líneas (calendario, plan anual, usuario maestro, membretes): decidir cuáles son de la plataforma.
5. Especificación de reglas generales de pantallas y documentos.
6. Notificaciones, bitácora general y conservación.
