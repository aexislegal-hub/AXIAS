# Revisión de la corrida 4 — respuestas de Axia Plataforma

Cerebro de Axia Plataforma · 09/12/2026. Responde al documento «Corrida 4: puntos por revisar» del programador (09/12/2026). Las claves son las suyas. Aquí se resuelve lo de la plataforma y las reglas comunes que tocan claves de las líneas. Lo demás lo resuelve cada línea, porque las especificaciones son suyas (sección 4).

---

## 1. Urgente, antes de cualquier otra cosa

1. **Configuración compartida entre empresas (NOM-030).** La configuración de la NOM-030 y el cuestionario del centro partían de un mismo valor en memoria, así que un centro sin datos podía tomar cambios de otro centro o de otra empresa. El software todavía no está en operación con clientes (aclaración del usuario del 09/12/2026), así que no hay datos reales afectados. La corrección es condición para publicar: se integra con el PR #58 y se prueba con dos empresas de prueba atendidas por el mismo proceso.
2. **Paso 3 de la sección 5 (enlace de activación en pantalla): no.** Si la cuenta maestra ve el enlace, puede crear la contraseña del Administrador del cliente. Eso rompe la regla de que nadie más la conoce (usuarios v1.7, 8.1). Primero los pasos 4 y 5 (correo con Resend, webhook de rebotes y dominio neutro) y después las altas.
3. **Restricción por centros (N1.3 y P3).** Hoy un perfil configurable «limitado» a un centro ve todos: es un acceso mayor al que se configuró. Antes de publicar, o se aplica el filtro en todas las consultas, o se oculta el campo de centros (usuarios v1.7, perfil configurable).

---

## 2. Respuestas de la plataforma

| Clave | Respuesta | Dónde quedó |
|---|---|---|
| A1.1 | El sistema está bien; el caso 20 estaba mal. Con ancla el 31/01 y N = 12 vence el 31/01 del año siguiente. Caso corregido: N = 1 con ancla el 31/01 (vence el 28/02) y N = 12 con ancla el 15/03 | Notificaciones v1.1, 7.2 (ejemplos); corrida 4, caso 20 |
| A1.2 | Sí: estado propio «Anonimizado» | Bitácora y conservación v1.2, 5.1 |
| A1.3 | Se confirma lo que hace hoy como respaldo. Cuando el rol tiene una persona designada con usuario (vínculo usuario–alta o usuario de externo), el aviso va a ese usuario | Plan anual v1.3, 5 |
| A1.4 | No se reconstruye. La fecha de corte se elige entre «Hoy» y «Cierre de [mes]». Las páginas 1 y 2 salen del corte; las 3 y 4 son siempre al día de hoy y lo dicen | Plan anual v1.3, 4.5 |
| A1.5 | Se confirma: manda el mes en que se vio en verde. La tarjeta muestra también la fecha de la evidencia | Plan anual v1.3, 4.2 |
| N1.1 | Se programa: migración que registra lo generado antes (huella, fila de conservación y evento «Registro retroactivo»), sin reimprimir folios | Bitácora y conservación v1.2, 3 |
| N1.2 y P4 | Se programa: todo envío pasa por el motor. Solo son inmediatos los códigos que la persona pide y el riesgo grave. «Documento por firmar», los recordatorios de firma y los cuestionarios de la NOM-035 van dentro del turno | Notificaciones v1.1, 3 |
| N1.3 y P3 | Sección 1, punto 3 | Usuarios v1.7 |
| N1.4 | Se confirma: «Autorizar» se valida donde el módulo tiene un paso de autorización | — |
| N1.5 | Lo hace solo Administración AEXIS (no Consultoría), con el escrito firmado con e.firma como adjunto obligatorio. Mientras no haya validación automática, quien ejecuta confirma que verificó la firma | Usuarios v1.7, 8.7 |
| N1.6 | Se confirma mientras no haya proveedor. Tay elige el proveedor del sello de tiempo con los demás del paso 5 | — |
| N1.7 | Se confirma: respuestas solo en la plataforma por ahora; fase 3 después | — |
| N1.8 y P2 | Faltan y van en la corrida 5, en este orden: (1) control de la foto en la versión web (marca «Fotografía de archivo», porque el navegador no impide la galería); (2) QR por área; (3) comprobación a distancia; (4) captura sin conexión; (5) carga asistida | Componentes de campo v1.2, 2 |
| P5 | Se vuelven a correr los nueve casos con su texto en la corrida 5. Los casos 10 y 11 esperan la captura sin conexión | — |
| A2.5 y N4.4 | Pantalla de Administración AEXIS para editar toda tabla global con vigencia (salarios mínimos, UMA, días inhábiles, plantilla del SIRCE, caracteres prohibidos, conservación), con versión, fuente, segunda aprobación y bitácora. Debe estar antes del 01/01/2027 | Reglas generales v1.5, 4.17 |
| A4.15 | El GC-7 que se genera con la baja es un **documento de la baja**: va al correo con el archivo, porque con la baja la persona pierde el portal (excepción de notificaciones, 6). Lo que hace hoy el sistema (dejarlo en el portal) no sirve | Notificaciones, 6 |
| A4.18 | Regla común: ningún documento, ni interno, lleva AXIA ni AEXIS. La leyenda del EXP-2 pasa a «Registrado fuera de la plataforma» | Reglas generales v1.5, 1.9 bis |
| A4.19 | Se confirma, con un límite: el perfil configurable con captura en Axia CYA hace lo de RH en ese módulo, pero no hereda nada de RH fuera de lo habilitado (por ejemplo, datos sensibles) | Usuarios, perfil configurable |
| A4.20 | El folio se asigna al generarse el documento, no al imprimirse; reimprimir conserva el folio | Reglas generales v1.5, 1.11 |
| N3.2 | Se programa como tipo de aviso de la NOM-017 en el catálogo de notificaciones, con destinatario externo (el correo del contratista); el texto lo da la NOM-017, 6.3 | Notificaciones, 2 y 3 |
| N3.4 y N3.7 / N4.2 | Siguen en la conversación «Firma electrónica» (varios firmantes y trazo). Mientras tanto, papel y acuse físico | — |
| N3.5 | El ZIP junta los PDF ya guardados, sin generarlos en el servidor, como «Descargar todos». No choca con PROGRAMACION.md | Reglas generales v1.5, 1.12 |
| N4.5 | La plataforma avisa al módulo dueño (CONS_ANONIMIZAR) para que quite los datos de persona de sus tablas y confirme | Bitácora y conservación v1.2, 5.5 |
| N4.8 | El corte guarda las cifras del plan de todas las líneas; el porcentaje solo de las que tienen gráfica de cumplimiento. Para Axia CYA, el resumen dice «Sin porcentaje» | Plan anual v1.3, 10 |

---

## 3. Decisión del usuario: N3.1, instalaciones de clientes REPSE (09/12/2026: opción a)

**Regla de plataforma.** Cada instalación de cliente donde la Empresa presta servicios especializados (catálogo CLIENTE_INSTALACION_* de Axia RH) cuenta como un **lugar de trabajo de tipo «Instalación de cliente»** (LUGAR_TIPO) en Axia NOMs y en todo lo que se organiza por centro:
- **Obligaciones.** Ahí aplican solo las obligaciones de la Empresa respecto de **su propio personal**. Las del cliente beneficiario sobre su centro son del cliente. Qué NOMs y filas de la matriz aplican en una instalación lo decide Axia NOMs (encargo del 09/12/2026).
- **Personas.** Cuentan por su lugar de prestación titular (PERSONA_CENTRO_HISTORIAL), con el mismo criterio que CENTRO_PLANTILLA_NUM. Su centro de adscripción (CT_DOMICILIO) no cambia: sigue dando el registro patronal.
- **Cuestionario de aplicabilidad.** Lo responde la Empresa (RH, el responsable de la NOM o Consultoría) con lo que hace su personal en esa instalación.
- **Restricción por centros.** Un perfil configurable puede limitarse también a instalaciones (USUARIO_CENTROS).
- **Variables.** No hace falta una variable nueva de empresa: el catálogo de instalaciones ya existe en Axia RH. LUGAR_TIPO es calculada.

## 4. Lo que resuelve cada línea

| Línea | Claves | Nota de la plataforma |
|---|---|---|
| Axia RH | A2.1 a A2.4, A2.6; N2.3 y P1 (con Axia NOMs) | A2.2: definir la cancelación de una baja (quién, hasta cuándo, qué pasa con finiquito, acta y recibos); usuarios 8.5 bis ya prevé que, al cancelarse, el expediente vuelve al acceso anterior. A2.5 ya está resuelta (editor de tablas) |
| Axia NOMs | A3.1 a A3.8; N3.1 (con la regla de la sección 3), N3.3, N3.6 (con Axia CYA), N3.8 | N3.2 y N3.5, resueltas arriba |
| Axia CYA | A4.1 a A4.14, A4.16, A4.17, A4.21 a A4.27; N4.1, N4.3, N4.6, N4.7 | A4.15, A4.18, A4.19 y A4.20 ya están resueltas por reglas comunes. N4.1 y N4.3: AEXIS debe mandar los textos «Modelo» y el modelo del archivo del SIRCE (pasos 6 y 9) |
