# Corrida 4 — funciones de Axia Plataforma: qué cargar

Preparado por el Cerebro de Axia Plataforma el 07/12/2026. Reúne lo que cambió en la plataforma **después de la corrida 3** (05/12/2026, `axia-rh/especificaciones/corrida-3-ajustes-plataforma-y-noms.md`), que cargó el portal de la Persona Trabajadora y las reglas sobre lo propio.

Axia RH preparó su propia corrida 4 (`axia-rh/especificaciones/corrida-4-modulos-axia-rh.md`), que se corre junto con esta o después, porque usa su diccionario.

**Si algo ya está programado,** se verifica contra la especificación y se sigue. **Si una especificación de línea choca con una de la plataforma,** no se elige: se reporta a AEXIS.

---

## 1. Qué cargar, en este orden

| # | Archivo | Versión | Qué aplicar |
|---|---|---|---|
| 1 | `base-comun/diccionario-variables.md` | 1.17 | Cambios de la v1.9 a la v1.17 (al inicio del archivo): sección 11 (variables de la plataforma, incluidas CAL_, PAC_, CAMPO_, NOTIF_, BIT_ y CONS_), TABLA_CONSERVACION y SALARIO_MINIMO_PROFESIONAL (sección 5), PUESTO_OFICIO_CONASAMI (sección 3), sección 12 (Axia CYA) y equivalencias nuevas de la sección 7 |
| 2 | `axia-plataforma/especificaciones/usuarios-y-perfiles.md` | 1.5 | Cambios de la v1.3 a la v1.5: PUESTO_OFICIO_CONASAMI lo capturan Consultoría, Administración AEXIS, RH y el Administrador de la Empresa, nunca en el puesto que ocupa quien captura (5); Consultoría como «equipo de acompañamiento» (2.2); excepción del F-2 (3); funciones de la comisión mixta de capacitación, la comisión de seguridad e higiene, la NOM-030, la NOM-017 y la NOM-035 (4); derechos ARCO (7.1); instructores, tutores, contratistas y visitantes (11); «Mi capacitación» en el portal (12) |
| 3 | `axia-plataforma/especificaciones/reglas-de-pantallas-y-documentos.md` | 1.4 | Cambios de la v1.2 a la v1.4: folios DOC_FOLIO (1.11); expedientes para inspección (1.12); diseño de pantalla y configuración en preguntas (2.9 y 2.10); un paso por pantalla y jerarquía de botones (4.5); componentes 4.8 a 4.16 (aviso con registro de lectura, formularios, acuse físico, importación, catálogos de contenido, **aprobación interna sin firma**, motor de gráficas, asistente con lista cerrada, avisos dentro del turno) |
| 4 | `axia-plataforma/especificaciones/entrevista-inicial.md` | 1.1 | Completa, si no se cargó antes |
| 5 | `axia-plataforma/especificaciones/firma-electronica.md` | 1.5 con notas | Notas de Cerebro del 06/12 y del 07/12/2026: tipos de documento de Axia CYA y de Axia NOMs; documentos sin firma de la Empresa con aprobación interna (DNC-1, PPC-3, PPC-4 operativa, GC-5); el F-2 sin opinión de la Comisión lo firma cualquier usuario de RH que la Empresa elija (F2_FIRMANTE_RH) |
| 6 | `axia-plataforma/especificaciones/calendario-comun.md` | 1.0 | Completa, **sin la fase 3** de calendarios externos (Google y Microsoft 365) |
| 7 | `axia-plataforma/especificaciones/plan-anual-de-cumplimiento.md` | 1.1 | Completa, con el «Resumen para juntas» (4.5) |
| 8 | `axia-plataforma/especificaciones/componentes-de-campo.md` | 1.0 | Completa, **sin la firma con trazo en tableta** dentro del kiosco |
| 9 | `axia-plataforma/especificaciones/notificaciones.md` | 1.0 | Completa, **sin mensajería ni notificaciones de la aplicación** (fase 2). Las líneas migran sus avisos al catálogo NOTIF_TIPO conservando sus textos |
| 10 | `axia-plataforma/especificaciones/bitacora-y-conservacion.md` | 1.0 | Completa. La tabla de conservación se carga con las filas que ya existen; las de Axia RH y Axia CYA llegan por sus encargos. Nada se elimina sin aprobación |

---

## 2. Lo que no entra en esta corrida

| Pendiente | Mientras tanto |
|---|---|
| Firma con varios firmantes y bloque de acuses (PTU, CSH-4 a CSH-7, CSH-9, NOM030-DX y NOM030-PR) | Esos documentos se firman en papel y se cargan como acuse físico (reglas 4.10) |
| Firma con trazo en tableta del NOM017-RE | FES con código de un solo uso o papel |
| Mensajería instantánea y notificaciones de la aplicación (fase 2 de notificaciones) | Plataforma, correo y SMS |
| Fase 3 del calendario | Fases 1 y 2 |
| Tipos de evento y obligaciones regularizables de Axia RH, Axia CYA y Axia Compliance | Solo entran los de Axia NOMs; las demás líneas se suman cuando los declaren |

---

## 3. Pruebas mínimas

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Un usuario de RH que no es firmante designado abre el F-2 con F2_EMITIDA = No | Puede firmarlo junto con la coordinación; ningún otro documento le permite firmar por la Empresa |
| 2 | Quien elaboró la DNC-1 la aprueba | Aprobación interna registrada (quién, cuándo); el documento no muestra bloque de firma de la Empresa |
| 3 | Plan anual: a una fila «Vigente» se le elige un mes | Advertencia ámbar con el texto de la norma; se guarda; la fila sigue en rojo o ámbar |
| 4 | Plan anual: a un ajuste de tramo con plazo interno se le elige un mes posterior | Advertencia con el texto de plazo recomendado (no dice «que fija la norma») |
| 5 | Termina el mes sin regularizar una fila planeada | «Mes del plan vencido» y tarea en la bandeja para elegir otro mes |
| 6 | Generar el resumen para juntas | Cuatro páginas con gráficas y cifras; leyenda y marca de agua con nombre y fecha; queda en bitácora; sin nombres de Personas Trabajadoras |
| 7 | Calendario: arrastrar un recorrido a una fecha que rompe la periodicidad | La NOM-019 advierte; al confirmar, sube CSH_PROG_VERSION y se genera un CSH-4 nuevo para acuse |
| 8 | Calendario: invitación externa a un integrante | El evento externo no lleva la lista de los demás convocados ni datos personales; si la persona lo mueve en su calendario, la plataforma no cambia |
| 9 | Dar de baja a una persona con suscripción de calendario y una captura sin conexión pendiente | Se revoca el enlace, se cancelan sus eventos externos y la copia del teléfono se borra al primer intento de conexión, sin enviarse |
| 10 | Recorrido sin conexión con la hora del teléfono adelantada dos horas | El acta imprime la hora del dispositivo y la nota con la hora de recepción |
| 11 | Intentar subir una foto de la galería en un hallazgo | No se permite; solo cámara de la aplicación; la foto no aparece en la galería |
| 12 | Regenerar el QR de un área | El QR anterior deja de abrir el formulario |
| 13 | Kiosco: terminar una entrega | La pantalla vuelve sola al inicio, sin datos de la persona anterior |
| 14 | Cambiar el procedimiento NOM017-PU en español | Sus traducciones pasan a «Por actualizar» |
| 15 | Generar EXP-017 como PDF único y como ZIP | Índice con folio, fecha, estado de firma y huella SHA-256 de cada documento |
| 16 | Poner a disposición un documento de Axia RH | Aviso «Tienes un documento nuevo en tu portal» al correo, sin adjunto ni datos del documento más que su nombre; queda en NOTIF_ENVIO |
| 17 | Aviso de tarea generado a las 23:00 para una persona del turno matutino | Se encola y sale al inicio de su turno; un aviso de riesgo grave sale de inmediato |
| 18 | Correo que rebota | El contacto queda inválido y RH recibe «Corrige el correo de [nombre]» |
| 19 | Modo de prueba activo | Solo reciben los correos y teléfonos de la lista de prueba; la firma con clientes no se habilita |
| 20 | Una NOM con periodicidad de 12 meses anclada el 31/01 | Vence el 28 o 29/02 del año siguiente (último día del mes); el aviso «vence hoy contado por días» sale ese mismo día |
| 21 | Intentar editar o borrar un registro de la bitácora desde cualquier perfil, incluido Administración AEXIS | No es posible; la verificación semanal de la cadena pasa |
| 22 | Un documento cumple su plazo y nadie decide en 60 días | Pasa a «Bloqueado»; no se elimina; el pendiente sigue abierto |
| 23 | Retención por litigio sobre una persona con documentos de plazo cumplido | Nada de su alcance se bloquea ni se elimina mientras esté vigente |
| 24 | Aprobar la eliminación de un grupo de documentos | Acta ELI con folio, huellas y regla aplicada; los documentos dejan de existir |
| 25 | Subir una copia de un documento en «Verificar un documento» | Dice si coincide con un documento conservado, con su folio y fecha |

---

## 4. Texto para el programador

> Carga la corrida 4 de funciones de la plataforma siguiendo `axia-plataforma/especificaciones/corrida-4-funciones-de-plataforma.md` del repositorio AXIAS (trae la última versión). Aplica los archivos en el orden de la sección 1; lo que ya esté programado, verifícalo contra la especificación. No programes lo de la sección 2: usa lo que dice la columna «Mientras tanto». Si una especificación de línea choca con una de la plataforma, no elijas: repórtalo a AEXIS. Al terminar, corre las pruebas de la sección 3 y reporta a AEXIS cuáles pasaron, cuáles no y qué decisiones técnicas tomaste.
