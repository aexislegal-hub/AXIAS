# AXIA PLATAFORMA — Calendario común

Especificación para programación · versión 1.2 · 21/12/2026 · Cerebro de Axia Plataforma. Aprobaciones provisionales hasta la revisión final del usuario.

**Cambios de la v1.2 (21/12/2026, encargo de Axia REPSE):** tipos de evento de la posición contratante (2).

**Cambios de la v1.1 (19/12/2026, encargos de Axia REPSE del 16 y 18/12/2026):** días inhábiles por autoridad (CAL_INHABILES_AUTORIDAD) y tipos de evento de Axia REPSE (2).

**Origen:** encargo de Axia NOMs del 02/12/2026 («Calendario como componente común de la familia»), que generaliza el calendario de la comisión de seguridad e higiene (NOM-019, 3.5, aprobado por el usuario el 02/12/2026); punto (4) del encargo de la NOM-030 (visita de confirmación ligable a un recorrido). **Reglas generales que aplican:** reglas de pantallas y documentos v1.3 (lenguaje 2; celular 2.8; semáforo 3; avisos dentro del turno 4.16); usuarios y perfiles v1.4 (matriz 5; baja y cambio de puesto 8; bitácora 19); diccionario, sección 5 (calendario de días inhábiles de la Empresa y de la autoridad del trabajo).

---

## 0. Qué es

Un solo componente que muestra y edita fechas de todas las líneas. **El calendario no es dueño de ningún evento:** cada evento pertenece al módulo que lo creó (un recorrido es de la NOM-019; una sesión de curso, de Axia CYA), y cualquier cambio hecho en el calendario lo valida ese módulo con sus propias reglas. El calendario no calcula plazos: los calcula cada módulo con su tabla de plazos.

La NOM-019 es la primera capa; las demás líneas se suman registrando sus tipos de evento (sección 2).

---

## 1. Diagnóstico jurídico (resumen)

| Tema | Hallazgo | Tipo |
|---|---|---|
| Prueba | Lo que acredita una obligación es el documento del módulo (programa CSH-4 firmado, acta de recorrido, lista de asistencia), no el evento del calendario. El calendario es herramienta de operación; su bitácora sirve para reconstruir quién cambió qué fecha | Hallazgo |
| Datos personales | Los eventos con convocados tratan datos de identificación y de jornada. Hacia calendarios externos (sección 7) solo salen datos mínimos, nunca datos sensibles ni nombres de otras personas | Obligación legal (minimización y finalidad) |
| Calendarios externos | La conexión es voluntaria y de la persona; la plataforma no lee el contenido de su calendario personal. En la fase 3, la consulta de disponibilidad («libre u ocupado») no trae títulos ni detalles | Obligación legal y decisión del usuario |
| Días inhábiles | Los plazos ante la autoridad usan los días inhábiles de la autoridad del trabajo, que pueden ser distintos de los de la Empresa (encargo de Axia CYA del 07/12/2026) | Obligación legal |

El aviso de privacidad (Axia RH) ya tiene anotada la mención de la conexión con calendarios externos para cuando se active (encargo de Axia NOMs a Axia RH del 02/12/2026, atendido el 05/12/2026). Las fases 1 y 2 solo envían al correo o al calendario de la propia persona los datos mínimos de 7.2.

---

## 2. Tipos de evento

### 2.1 Catálogo (CAL_EVENTO_TIPO)

Cada línea registra sus tipos en el catálogo de la plataforma. Por cada tipo:

| Dato | Para qué |
|---|---|
| Línea y módulo dueño | Permisos, validación y botón «Abrir» |
| Nombre visible e ícono | Lectura rápida |
| Color de tipo (paleta de tipos, 2.3) | Distinguir tipos |
| ¿Se crea desde el calendario? ¿Se mueve arrastrando? | Qué se puede hacer en el calendario |
| Validaciones del módulo al crear o mover (por ejemplo, periodicidad) | Respuesta: aceptar, advertir y pedir confirmación, o bloquear con el motivo y el paso que lo resuelve |
| ¿Lleva convocados? ¿Pide respuesta de asistencia? | Invitaciones y CAL_RESPUESTA |
| Recordatorios por omisión (CAL_RECORDATORIO_DIAS) | Avisos previos |
| Título para calendarios externos (texto fijo, sin datos personales) | Sección 7 |

### 2.2 Tipos iniciales

| Línea | Tipo | Se crea en el calendario | Se mueve | Nota |
|---|---|---|---|---|
| Axia NOMs (NOM-019) | Recorrido ordinario | Sí (asistente con áreas, hora CSH_REC_HORA_PROG, duración CSH_REC_DURACION_EST y convocados CSH_REC_CONVOCADOS) | Sí | Valida la periodicidad (NOM-019, 6.2); si el cambio la rompe o cancela un recorrido, sube CSH_PROG_VERSION y genera un CSH-4 nuevo para acuse de la Empresa (NOM-019, 3.5) |
| Axia NOMs (NOM-019) | Recorrido extraordinario | No: lo abre el disparador o el coordinador en su módulo | Sí, dentro de su plazo | Advierte si rebasa disparador + PLAZO_CSH_EXTRAORDINARIO |
| Axia NOMs (NOM-019) | Seguimiento de medidas; capacitación de la comisión | Según el módulo | Sí | — |
| Axia NOMs (NOM-019) | Visita de AEXIS | Solo Consultoría | Solo Consultoría | — |
| Axia NOMs (NOM-030) | Visita de confirmación | Sí | Sí | Se puede **ligar** a un recorrido (NOM030_VISITA_RECORRIDO); ver 4.4 |
| Axia CYA | Sesión de curso | En gestión de cursos (asistente del módulo) | Sí, con las reglas del módulo | Recordatorio GC_RECORDATORIO_SESION_DIAS; convocados = inscritos |
| Axia RH | Los que la línea registre (por ejemplo, la programación de vacaciones, MES_CALENDARIO_VACACIONES y VAC) | Según la línea | Según la línea | Sin registrar todavía; el módulo de vacaciones conserva su propia pantalla |
| Todas | **Fecha límite** | No: sale sola de cada pendiente de la bandeja con fecha límite | No | Se muestra con el color del semáforo del pendiente y su botón «Resolver» |
| Axia REPSE (19/12/2026; 21/12/2026) | Fecha límite de tipo «Informe cuatrimestral», «Aviso de actualización», «Paquete a cliente», «Carga mensual REPSE», «Documentación de proveedor» y «Complementaria del IVA», y ventana de renovación del registro (lista completa en `axia-repse/especificaciones/00-base-comun-axia-repse.md`, 10) | No: salen de los plazos de la línea (REPSE_TABLA_PLAZOS) | No | Muestran si el plazo es normativo o interno (corte F4, VI.7) |
| Plataforma | Días inhábiles | No: salen del calendario global, de los días que marque la Empresa y de CAL_INHABILES_AUTORIDAD | No | Fondo sombreado con el nombre del día (diccionario v1.6). Una capa por autoridad (STPS, IMSS, INFONAVIT, SAT; 19/12/2026), que AEXIS mantiene con vigencia en el editor de tablas globales (reglas, 4.17) |

### 2.3 Colores (decisión de este proyecto)

El semáforo de la familia reserva verde, azul, ámbar, rojo y gris para **estados** (reglas 3). Si los tipos de evento usaran esos colores, un recorrido «rojo» parecería un incumplimiento. Por eso:

- el **tipo** se distingue por ícono y por un color de una paleta de tipos que no usa los cinco colores del semáforo;
- el **estado** del evento (Programado, Realizado, Cancelado, Vencido) se muestra con una marca pequeña del semáforo, con ícono y texto;
- las **fechas límite** son la excepción: se pintan con el color del semáforo de su pendiente, porque lo que importan es su estado.

Esto ajusta, sin contradecirla, la frase «colores por tipo de evento» de la NOM-019 (3.5).

---

## 3. Vistas

- **Año, trimestre, mes y semana**, y **agenda** (lista por día). La agenda es la vista por omisión en el celular (reglas 2.8) y la que usan lectores de pantalla.
- **Calendarios:** de la empresa, de un centro, de una comisión y «Mi calendario» (lo que me toca: lo que creé, a lo que estoy convocado y las fechas límite de mis pendientes).
- **Filtros:** línea, centro, tipo y «Solo lo mío». En el tablero de cada línea, el calendario abre filtrado a esa línea y al centro elegido (reglas 4.2).
- **Días inhábiles:** sombreados con su nombre; la capa de la autoridad del trabajo se muestra al activarla y siempre en los módulos que cuentan plazos ante la autoridad.
- **Turnos:** en la vista de semana, al elegir convocados, se ven sus turnos (JORNADA_ID).
- Al pulsar un evento: tarjeta con tipo, estado, fecha, hora, lugar o áreas, convocados que el usuario puede ver, respuestas de asistencia y el botón «Abrir», que lleva al paso exacto del módulo.

---

## 4. Crear, mover y cancelar

### 4.1 Crear
Clic en un día: menú con los tipos que el usuario puede crear en ese contexto. Cada tipo abre el asistente de su módulo (reglas 4.5) con la fecha ya puesta. El calendario no tiene un formulario propio de evento.

### 4.2 Mover
Arrastrar y soltar, o cambiar la fecha en la tarjeta. Antes de guardar, el módulo dueño responde:
- **acepta**;
- **advierte y pide confirmación** (por ejemplo, la hora cae fuera del turno de un convocado, el día es inhábil de la Empresa, otra actividad de un convocado se empalma, o la persona aparece ocupada en su calendario externo en la fase 3);
- **bloquea** con el motivo y el paso que lo resuelve (por ejemplo, un evento ya realizado).

Si el evento salió de un documento firmado (CSH-4), el módulo decide si el cambio genera nueva versión del documento.

### 4.3 Cancelar
Solo desde la tarjeta, con motivo. Se avisa a los convocados y se cancela en sus calendarios externos.

### 4.4 Eventos ligados
Un evento puede ligarse a otro (CAL_EVENTO_LIGADO), como la visita de confirmación de la NOM-030 con un recorrido de la comisión. Al mover uno, el calendario pregunta si mover también el otro; cada cambio lo valida su propio módulo.

### 4.5 Bitácora
Cada creación, cambio de fecha u hora, cambio de convocados y cancelación queda en CAL_BITACORA: quién, cuándo, valor anterior, valor nuevo, motivo (obligatorio si el módulo lo pide) y la respuesta del módulo (aceptó, advirtió y se confirmó). La NOM-019 alimenta su CSH_PROG_BITACORA desde aquí, para no capturar dos veces.

---

## 5. Convocados, invitaciones y recordatorios

- Los convocados reciben la invitación dentro de la plataforma (notificación y, si el tipo lo pide, tarea en su bandeja) y, si conectaron un calendario externo, en él (sección 7).
- **Respuesta de asistencia** (CAL_RESPUESTA): Asistiré · No asistiré · Sin respuesta. Se responde en la plataforma o desde el calendario externo; es lo único que se lee de fuera.
- Los recordatorios salen CAL_RECORDATORIO_DIAS antes (por tipo, con el valor del módulo si lo tiene, como GC_RECORDATORIO_SESION_DIAS) y siguen la regla de avisos dentro del turno (reglas 4.16).
- Canales y horarios: función «Notificaciones» (pendiente de especificar).

---

## 6. Permisos

| Acción | Quién |
|---|---|
| Ver un evento | Quien puede ver el módulo dueño (matriz 5) y, además, cada convocado ve su propio evento aunque no tenga acceso al módulo (por ejemplo, un integrante de la comisión o una Persona Trabajadora inscrita a un curso) |
| Ver los convocados | Quien puede ver el módulo dueño. El convocado sin acceso al módulo ve solo su propia convocatoria |
| Crear, mover o cancelar | Lo que permita el módulo dueño a cada perfil o función (por ejemplo, en la NOM-019, el coordinador) |
| Persona Trabajadora | «Mi calendario» en su portal: solo sus eventos, sin descarga |
| Bitácora del calendario | Quien ve la bitácora general (matriz 5) |

Ningún evento muestra datos sensibles. Los eventos de investigaciones, canalizaciones o valoraciones, si un módulo los registrara, usan un título genérico también dentro de la plataforma para quien no tenga acceso a su contenido.

---

## 7. Calendarios externos (por persona)

### 7.1 Fases (CAL_EXTERNO_MODO)

| Fase | Cómo funciona | Cuándo |
|---|---|---|
| Ninguno | Solo en la plataforma | Por omisión |
| 1. Invitación por correo | Se envía un archivo de calendario (formato estándar .ics) por cada evento al correo registrado de la persona, desde el dominio neutro de la plataforma | Desde el lanzamiento |
| 2. Suscripción | Enlace personal revocable (CAL_SUSCRIPCION_ENLACE) que el calendario de la persona consulta y actualiza solo | Desde el lanzamiento |
| 3. Cuenta de Google o Microsoft 365 | La persona autoriza a la plataforma solo a crear y actualizar eventos en un calendario propio de la plataforma y a consultar si está libre u ocupada | Después (pendiente que no bloquea, NOM-019, 18.2) |

### 7.2 Reglas
1. **Voluntaria.** La conecta cada persona desde su perfil; nadie la puede conectar por otro.
2. **La plataforma manda.** Si alguien mueve o borra el evento en su calendario externo, el evento de la plataforma no cambia. Solo se lee la respuesta de asistencia.
3. **Datos mínimos.** El evento externo lleva el título del tipo (texto fijo del catálogo, sin nombres de personas ni datos sensibles), fecha, hora, centro o áreas y un enlace que pide iniciar sesión. **No** lleva la lista de los demás convocados: cada invitación es individual.
4. **Credenciales.** El enlace de suscripción y la autorización de la fase 3 no se muestran a nadie, se guardan cifrados y la persona los puede revocar en cualquier momento; al revocar, el enlace deja de funcionar y se borran de su calendario los eventos de la plataforma (fase 3).
5. **Retiro automático.** Al dar de baja a la persona, al dejar la comisión o la función que la convocaba (usuarios v1.4, 8), o al quitarle la convocatoria: se cancelan sus eventos futuros en el calendario externo; en la fase 2 el enlace deja de mostrar esos eventos y, con la baja, se revoca; en la fase 3 se revoca la autorización.
6. La consulta de disponibilidad de la fase 3 solo trae «libre u ocupado» por horario; no guarda nada más.

---

## 8. Escenarios

| Escenario | Qué pasa |
|---|---|
| Un convocado cambia de turno | Al mover o crear eventos se usan sus turnos nuevos; los eventos ya programados fuera de su nuevo turno aparecen con advertencia para el creador |
| El coordinador de la comisión se va | Sus eventos siguen; los permisos de crear y mover pasan a quien quede con la función (lo define el módulo); su calendario externo se desconecta |
| Se borra un día inhábil o se agrega uno nuevo de la Empresa | Los eventos de ese día muestran advertencia; los plazos los recalcula cada módulo |
| Una persona mueve el evento en Google | No cambia nada en la plataforma; en su siguiente sincronización vuelve a la fecha correcta |
| Se cae el servicio de correo o el de Google o Microsoft | La plataforma sigue siendo la fuente; las invitaciones se reintentan y el aviso técnico va solo a AEXIS (registro, sección 4) |
| La Empresa deja la plataforma | Se revocan todas las suscripciones y autorizaciones; los eventos futuros se cancelan en los calendarios externos |

---

## 9. Integración con las líneas

| Línea | Qué toma de esta función | Qué decide la línea | Pendiente |
|---|---|---|---|
| Axia NOMs | Calendario de la comisión (NOM-019, 3.5), visita de la NOM-030 ligada a un recorrido, fechas límite | Tipos, validaciones (periodicidad, versión de CSH-4), quién crea y mueve | CSH_CAL_MODO y CSH_CAL_RESPUESTA se resuelven a CAL_EXTERNO_MODO y CAL_RESPUESTA (equivalencias en el diccionario); sus especificaciones no se reescriben |
| Axia CYA | Sesiones de curso, recordatorios, convocados | Tipos y reglas de gestión de cursos | Registrar sus tipos cuando programe (no requiere encargo: ya tiene GC_RECORDATORIO_SESION_DIAS) |
| Axia RH | Días inhábiles; los tipos que quiera sumar | Si la programación de vacaciones se muestra en el calendario común | Ninguno obligatorio |
| Plan anual de cumplimiento | El mismo control de arrastrar y soltar | — | — |

---

## 10. Pendientes de validación

1. Fase 3 (Google y Microsoft 365): se programa después; antes de activarla se revisan los términos de cada proveedor y se activa la mención del aviso de privacidad.
2. Canales y horarios de invitaciones y recordatorios: función «Notificaciones».

---

## 11. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| CAL_EVENTO_TIPO | Catálogo de la plataforma (lo registra cada línea; lo administra AEXIS) | Catálogo: línea, módulo, nombre, ícono, color de tipo, se crea, se mueve, convocados, respuesta, recordatorio, título externo | Color fuera de los cinco del semáforo; título externo sin variables de persona | Menús de creación, colores, invitaciones |
| CAL_EVENTO | Evento (lo crea el módulo dueño) | Registro: tipo, módulo, identificador en el módulo, centro, inicio, fin, todo el día, lugar o áreas, convocados, estado (Programado · Realizado · Cancelado · Vencido) | Fin ≥ inicio; estado con color del semáforo | Vistas, avisos, calendarios externos |
| CAL_EVENTO_LIGADO | Evento | Referencia a otro CAL_EVENTO | Ambos del mismo centro | Pregunta al mover (4.4). NOM030_VISITA_RECORRIDO se guarda como esta liga |
| CAL_BITACORA | Evento, por cambio | Registro: quién, cuándo, antes, después, motivo, respuesta del módulo | Motivo obligatorio si el módulo lo pide | Reconstrucción de cambios; alimenta CSH_PROG_BITACORA |
| CAL_RESPUESTA | Evento, por convocado | Lista: Asistiré · No asistiré · Sin respuesta | — | Tarjeta del evento. Equivalencia: CSH_CAL_RESPUESTA → CAL_RESPUESTA |
| CAL_RECORDATORIO_DIAS | Catálogo, por tipo (el módulo puede fijar el suyo) | Lista de números de días | 0 a 60 | Recordatorios |
| CAL_EXTERNO_MODO | Persona (la elige ella) | Lista: Ninguno · Invitación por correo · Suscripción · Cuenta de Google · Cuenta de Microsoft 365 | Las dos últimas solo cuando se active la fase 3 | Sección 7. Equivalencia: CSH_CAL_MODO → CAL_EXTERNO_MODO |
| CAL_SUSCRIPCION_ENLACE | Sistema, por persona | Enlace con token | No visible; revocable; se revoca con la baja | Fase 2 |

El prefijo CAL_ queda reservado para esta función.
