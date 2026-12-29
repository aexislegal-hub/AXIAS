# AXIA PLATAFORMA — Componentes de campo

Especificación para programación · versión 1.4 · 29/12/2026 · Cerebro de Axia Plataforma. Aprobaciones provisionales hasta la revisión final del usuario.

**Cambios de la v1.4 (29/12/2026, reporte de los paquetes 1 a 8):** redondeo del número de personas sorteadas (8 ter, 3).

**Cambios de la v1.3 (19/12/2026, encargos de Axia Compliance PL-8 y del 16/12/2026):** sorteo verificable (8 ter).

**Cambios de la v1.2 (09/12/2026, revisión de la corrida 4):** en la versión web, qué se hace cuando no se puede impedir una foto de la galería (2; N1.8 y P2).

**Cambios de la v1.1 (07/12/2026):**
- encargo de Axia NOMs (NOM-037): fotografías del lugar de teletrabajo (2.1) y comprobación a distancia por videollamada sin grabación (8 bis);
- encargos de Axia RH: aviso de privacidad en el formulario del QR y uso del identificador del dispositivo (3.2).

**Origen:** encargos de Axia NOMs ya aprobados por el usuario al encargarlos (criterio del 05/12/2026):
- comisión de seguridad e higiene, 02/12/2026: captura móvil sin conexión y reportes por QR;
- NOM-030, punto (7): captura sin conexión para la visita, con fotografías que no se guardan en la galería;
- NOM-017, 06/12/2026: silueta, modo kiosco con QR, carga asistida de fichas, traducción asistida con validación humana, plano del centro, QR del área (6.4), captura móvil sin conexión y EXP-017 como PDF único o ZIP.

**Fuentes de la línea:** NOM-019, 3.6, 3.11 y 3.13.1; NOM-030, 3.6 y 3.9; NOM-017, 3.4 a 3.13, y su anexo «Experiencia en la plataforma», 7, 9, 11, 12 y 14.

**Fuera de este documento:**
- La firma con trazo en tableta del NOM017-RE la diseña la conversación «Firma electrónica». Aquí solo se dice dónde aparece dentro del kiosco.
- Los contratistas y visitantes sin usuario ya están en usuarios v1.4, sección 11.
- Los expedientes para inspección en PDF único o ZIP van en las reglas generales v1.4, 1.12, porque son de todas las líneas.

---

## 0. Qué son

Piezas que se programan una vez y que cada línea usa en su trabajo de campo: recorrer el centro, entregar equipo, reportar desde el piso. Cada línea decide **qué** se captura y **qué efecto** tiene. La plataforma decide **cómo** funciona el componente: seguridad, datos personales, evidencia y uso en el teléfono.

| Componente | Sección | Lo usan hoy |
|---|---|---|
| Captura sin conexión | 1 | Recorrido guiado (NOM-019), visita de confirmación (NOM-030 y NOM-017), ronda semanal de supervisión (NOM-017) |
| Fotografía de evidencia | 2 | Hallazgos de recorrido y de visita, riesgo grave, reportes, «Mi equipo ya no protege» |
| Códigos QR | 3 | Reportes del área (NOM-019 y NOM-017), identificación de la persona en el kiosco (NOM-017) |
| Modo kiosco | 4 | Entrega de equipo en el almacén (NOM-017) |
| Silueta del cuerpo | 5 | Análisis, selección, «Mi equipo» y supervisión (NOM-017) |
| Plano del centro | 6 | Análisis y áreas de uso obligatorio (NOM-017); disponible para las demás NOMs |
| Carga asistida de documentos | 7 | Fichas del fabricante y certificados (NOM-017) |
| Traducción asistida | 8 | Procedimiento de uso del equipo en la lengua de la persona (NOM-017) |

---

## 1. Captura sin conexión

### 1.1 Diagnóstico jurídico (hallazgo)
Lo capturado sin conexión puede terminar en un acta firmada (CSH-5) o en un diagnóstico. Hay dos riesgos de prueba:
- **La hora del teléfono no es confiable:** la persona puede cambiarla.
- **Si se pierde el teléfono, se pierden datos del centro.**

El diseño separa la hora del dispositivo de la del servidor y cifra todo lo guardado en el teléfono.

### 1.2 Cómo funciona
1. **Preparar el trabajo (con conexión).** Al abrir un recorrido, una visita o una ronda, el botón «Preparar para trabajar sin conexión» descarga solo lo necesario: lista de verificación, áreas, catálogos de fundamentos y medidas y, en la ronda, las personas del turno con su silueta esperada. Lo que se descarga sobre personas es lo mínimo: nombre, puesto y área. Nunca salario, expediente, datos de salud ni resultados de la NOM-035.
2. **Trabajar sin conexión.** Se capturan respuestas, hallazgos, fotografías y horas. Todo se guarda cifrado dentro de la aplicación, nunca en carpetas del teléfono.
3. **Sincronizar.** Al volver la conexión, la sincronización es automática y avisa «N registros enviados». Cada registro guarda dos horas:
   - la **del dispositivo** (CAMPO_HORA_DISPOSITIVO), cuando se capturó;
   - la **del servidor** (CAMPO_HORA_RECEPCION), cuando llegó.
4. **Después de sincronizar** se borra la copia del teléfono.

### 1.3 Reglas
- **Lo que no se hace sin conexión:** firmar, generar documentos, cerrar un acta, enviar avisos y consultar datos que no se prepararon. La firma necesita al servidor (códigos de un solo uso, sello, hora). El cierre con consenso del recorrido (NOM-019, 3.6, paso 6) se hace con conexión.
- **Las horas que se imprimen** (inicio y término del recorrido, fecha de la visita) salen de la hora del dispositivo. Si la diferencia con la recepción supera CAMPO_DESFASE_MINUTOS, el documento lleva la nota «Capturado sin conexión; recibido en el servidor el [fecha y hora]». Si no la supera, no lleva nota.
- **Vigencia de la copia local:** si no se sincroniza en CAMPO_OFFLINE_HORAS, la aplicación pide conectarse. Al doble de ese plazo, borra la copia y avisa a la persona y al responsable del módulo de que hubo captura perdida. Esa captura se repite, porque un dato que nadie puede verificar no se rescata.
- **Teléfono perdido o persona dada de baja:** el Administrador de la Empresa o Consultoría revoca la sesión del dispositivo desde usuarios. Al siguiente intento de conexión, la aplicación borra la copia sin enviarla. La baja revoca todas las sesiones (usuarios v1.4, 8).
- **Conflictos:** lo capturado en campo se agrega, no sobrescribe. Si mientras tanto alguien cerró o canceló el evento en la plataforma, los registros llegan como «Recibidos después del cierre» y el módulo decide si los incorpora (en el recorrido, solo con conexión y antes de generar el acta).
- **Indicador visible siempre:** «Sin conexión · N registros por enviar».

---

## 2. Fotografía de evidencia

- **Se toma dentro de la aplicación.** No se guarda en la galería del teléfono y no se pueden subir fotos de la galería. Así la foto se tomó en ese momento y no queda una copia fuera de la plataforma.
- **En la versión web (09/12/2026):** un navegador no siempre permite impedir que se elija una foto de la galería. Ahí el botón abre la cámara y, al recibir el archivo, el sistema compara la fecha de toma de la foto con la hora de la captura. Si no tiene fecha o es anterior en más de CAMPO_DESFASE_MINUTOS, la foto se acepta con la marca visible «Fotografía de archivo». La marca aparece en la pantalla, en el documento que la incluya y en la bitácora, y quien la subió debe explicar por qué. La aplicación móvil (fase 2) sí impide la galería.
- **Aviso fijo al abrir la cámara:** «No fotografíes rostros ni personas identificables; enfoca la condición».
- Se quitan los metadatos de ubicación del archivo. La ubicación no se guarda.
- Cada fotografía guarda su huella SHA-256 al recibirse en el servidor, la hora del dispositivo y la de recepción (1.2).
- **Reportes por QR sin cuenta** (3.2): la foto es opcional y sigue las mismas reglas desde el navegador del teléfono, con la cámara.
- Si una fotografía muestra a una persona identificable, el responsable del módulo puede marcarla «Difuminar». La plataforma guarda la original con acceso restringido al responsable y a AEXIS, y usa la difuminada en documentos y pantallas.

### 2.1 Fotografías del lugar de teletrabajo (NOM-037; encargo de Axia NOMs del 07/12/2026)
- Las toma la Persona Trabajadora en su portal, con la cámara de la aplicación y con las mismas reglas de 2: no salen de la galería ni se suben de ella, no llevan metadatos de ubicación y guardan su huella.
- El aviso fijo al abrir la cámara cambia: «Fotografía solo tu lugar de trabajo. No incluyas personas, documentos ni objetos personales».
- **Acceso restringido:** solo RH y los integrantes de la comisión del centro de la persona (usuarios, 4), además de Consultoría y Administración AEXIS. Son imágenes del interior de un domicilio: no aparecen en tableros, en el muro ni en reportes con más personas.
- **Cada consulta de una de estas fotografías queda en la bitácora** (encargo de Axia NOMs del 08/12/2026): quién, cuándo y qué fotografía.
- La línea puede exigir un número mínimo de fotografías para enviar un formulario: la NOM-037 bloquea el envío de la lista de verificación sin fotografías.

---

## 3. Códigos QR

### 3.1 Qué contiene un QR
Solo un enlace con un identificador opaco (CAMPO_QR_TOKEN). Nunca nombres, números de empleado, CURP ni datos del centro en claro. Cada código se puede **regenerar**, lo que invalida el anterior (por ejemplo, si se fotografió y se difundió fuera del centro).

### 3.2 QR del área (reportes sin cuenta)
- Se imprime por área desde la configuración de la línea, en hoja carta. Lleva la leyenda de la acción («Reporta una condición insegura o un equipo que ya no protege») y el nombre del área, sin otros datos de la Empresa.
- Abre un formulario sin cuenta, con opción anónima. Los tipos y su destino los fija la línea: NOM-019, 3.11 y 3.13.1, y NOM-017, 6.4. Los reportes de violencia laboral o de acontecimiento traumático severo van directo a su destino, sin pasar por la comisión (NOM-019, 12).
- **Riesgo grave e inminente:** aviso inmediato, sin restricción de turno (reglas 4.16; NOM-030, 3.9).
- Un mismo QR puede servir a varias líneas en el área: el formulario muestra los tipos de las líneas activas del centro.
- **Aviso de privacidad** (encargo de Axia RH del 07/12/2026): el formulario muestra el aviso simplificado de `axia-rh/especificaciones/aviso-privacidad-reportes-qr.md` (sección 1) antes del botón «Enviar». Va siempre visible y sin casilla. El aviso integral (sección 2) se publica en una página sin cuenta por empresa, enlazada desde el simplificado. Usa PATRON_RAZON_SOCIAL, PATRON_DOMICILIO y AVISO_CORREO_DATOS. El formulario lo usan contratistas, proveedores y visitantes, a quienes no cubre el aviso de personas trabajadoras.
- **Identificador del dispositivo:** se calcula solo para el límite de envíos y se descarta al vencer la ventana de ese límite. No se liga al reporte, no identifica a quien reporta y no se usa para nada más, como promete el aviso.
- **Protección contra abuso:** límite de envíos por dispositivo y por hora (CAMPO_QR_LIMITE_HORA); los reportes que lo exceden quedan «En revisión» y no disparan avisos, salvo riesgo grave. Al enviar, la persona recibe un folio para dar seguimiento sin identificarse.

### 3.3 QR de la persona (gafete)
- Lo genera RH o el responsable de entrega para el gafete. Solo funciona dentro del modo kiosco con una sesión abierta (4); leído con otra aplicación, el enlace no muestra nada.
- Siempre hay alternativa: número de empleado (NUM_EMPLEADO) o búsqueda por nombre.

---

## 4. Modo kiosco

Tableta compartida en el almacén para entregar equipo (NOM-017, 3.9).

- **Lo abre** una persona con la función «Responsable de entrega de EPP» del centro (usuarios v1.4, 4), con su propia sesión. El kiosco queda fijo en esa pantalla: no navega a otros módulos ni muestra la bandeja.
- **Flujo** (lo fija la NOM-017):
  1. identificación de la persona (QR, número o nombre);
  2. su equipo, lo que tiene vigente y su última talla;
  3. motivo y cantidad;
  4. verificación de talla, compatibilidad y ajuste cuando corresponde;
  5. firma de la persona;
  6. firma del responsable;
  7. el NOM017-RE queda en «Mis entregas».
- **Firma de la persona:** con código de un solo uso en su teléfono o, cuando exista, con trazo en la tableta (conversación «Firma electrónica»). Mientras no exista, FES o papel (NOM-017, 9.3).
- **Al terminar cada entrega,** la pantalla vuelve sola al inicio y no queda a la vista nada de la persona anterior.
- **Inactividad:** a los CAMPO_KIOSCO_MINUTOS sin uso vuelve al inicio; a los diez minutos pide otra vez la contraseña del responsable. La sesión del kiosco cierra al terminar el turno del responsable (JORNADA_ID).
- **Lo que ve la persona** en la tableta: solo su equipo y sus tallas. Nunca su expediente ni datos de otras personas.
- **Sin conexión:** el kiosco no entrega sin conexión, porque el registro de entrega se firma. Si se cae la conexión, la entrega se hace en papel con el formato que imprima la línea y se carga después como acuse físico (reglas 4.10).

---

## 5. Silueta del cuerpo

- Figura humana neutra (sin rasgos de sexo, edad ni complexión), con las regiones del apéndice de la NOM-017: cabeza; ojos y cara; oídos; aparato respiratorio; extremidades superiores; tronco; extremidades inferiores; otra.
- **Modos:**
  - **Elegir:** se tocan regiones; las elegidas se marcan con contorno y texto.
  - **Mostrar:** cada región con su equipo y una marca del semáforo.
  - **Supervisar:** se marca la región que iba sin protección.
- **La región se marca sola** según el tipo de equipo (TIPOS_EPP.region) y solo se corrige si hace falta (NOM-017, 3.4).
- **Siempre hay una lista equivalente** (región, equipo, estado) para el celular pequeño y los lectores de pantalla. La silueta nunca es el único medio para capturar.
- En los documentos se imprime la lista, no la figura, salvo que la línea pida la figura.
- El componente es genérico: otra NOM puede usar las mismas regiones u otras que registre en su catálogo.

---

## 6. Plano del centro

- **Opcional** (NOM-017, «Más opciones»). Sin plano, todo funciona con la lista de áreas.
- **Carga:** imagen o PDF de una página, que suben el Administrador de la Empresa, Consultoría o el responsable de la línea en el centro. Cada carga crea una versión (CAMPO_PLANO).
- **Zonas:** sobre el plano se dibuja un rectángulo o un polígono por área, ligado a una de las áreas del centro que ya existen en la línea (hoy, las del diagnóstico de la NOM-030, NOM030_DIAG_AREAS). El plano no crea áreas.
- **Uso:** al pulsar un área se abre lo que la línea muestre de ella (por ejemplo, riesgos y equipo obligatorio). Las áreas se colorean con la capa que pida la línea, con el semáforo y con texto.
- **Acceso:** el plano revela la distribución del centro, así que solo lo ven los usuarios con acceso a ese centro. **Nunca** aparece en los formularios por QR ni en el portal de la Persona Trabajadora, salvo que la línea lo pida para señalización de uso obligatorio y sin otra información.
- Si un documento imprime el plano, usa la versión vigente a la fecha del documento.

---

## 7. Carga asistida de documentos

- Se sube el PDF del fabricante o el certificado. El sistema **propone** los campos (NOM-017, 3.5).
- Cada campo propuesto aparece como «Propuesto: confirma o corrige», con el fragmento del documento de donde salió. **Nada queda confirmado sin el clic de una persona.** Se registra quién confirmó y cuándo (CAMPO_EXTRACCION_CONFIRMADA).
- El archivo original se guarda como evidencia junto a la ficha.
- Si el sistema no encuentra un campo, lo deja vacío. Nunca lo rellena con un valor típico.
- Rige la regla de la plataforma sobre asistentes con IA: ningún resultado automático firma, valida ni cambia un estado por sí mismo (reglas 4.15; NOM-017, anexo de experiencia, 14).

---

## 8. Traducción asistida

- **Para qué:** entregar a la persona información de seguridad en su lengua cuando no habla español (TRAB_IDIOMA). Hoy, el procedimiento de uso del equipo (NOM017-PU, 3.7).
- **Flujo:**
  1. «Proponer traducción» genera un borrador en la lengua elegida;
  2. una persona con dominio de esa lengua revisa y corrige;
  3. la persona que valida declara en pantalla que conoce la lengua y valida con su nombre (CAMPO_TRADUCCION_VALIDADA: quien valida, fecha y versión del texto en español);
  4. solo entonces se publica.
- **Si cambia el texto en español,** la traducción pasa a «Por actualizar» y no se muestra como vigente hasta que se valide de nuevo.
- **Lenguas indígenas y otras sin traducción automática confiable:** no se ofrece borrador; se carga la traducción hecha por una persona y se valida igual. La lista de lenguas con borrador la mantiene Administración AEXIS (CAMPO_LENGUAS_ASISTIDAS).
- **El documento traducido lleva al pie:** «Traducción validada por [nombre] el [fecha]». El texto que la Empresa firma es el español. Qué texto prevalece si hay diferencia lo decide cada línea en su documento; la plataforma no agrega esa cláusula.
- Quién valida lo decide la línea. En la NOM-017 es RH, con la tarea «Validar la traducción del procedimiento».

---

## 8 bis. Comprobación a distancia por videollamada (NOM-037; encargo de Axia NOMs del 07/12/2026)

- **Para qué:** comprobar a distancia el lugar de teletrabajo cuando la línea lo prevé, en lugar de una visita.
- **Cómo:** se programa como evento del calendario común (tipo «Comprobación a distancia», de Axia NOMs). En la primera versión, la llamada se hace con la herramienta de videollamada que use la Empresa: el enlace se captura en el evento. Una videollamada propia de la plataforma queda para una fase posterior.
- **Sin grabación:** la plataforma no graba ni toma capturas. El registro (CAMPO_COMPROBACION_REMOTA) guarda fecha y hora, participantes, medio usado, resultado que capture quien comprueba y la declaración «No se grabó la videollamada», confirmada por quien comprueba. Si la persona en teletrabajo acepta, puede enviar fotografías por su portal (2.1) como evidencia en lugar de imágenes de la llamada.
- **Aviso previo:** la persona recibe con anticipación la invitación con fecha, hora y qué se va a revisar. No se hace sin aviso.
- **Acceso:** el mismo que las fotografías del lugar (2.1).

---

## 8 ter. Sorteo verificable (19/12/2026; encargos de Axia Compliance PL-8 y del 16/12/2026)

Para elegir al azar a quién se aplica algo (primer caso: pruebas aleatorias de alcohol y drogas, COMPLIANCE_AD_SORTEO) de modo que nadie elija y que después se pueda comprobar.

1. **Universo:** lo define la línea. En el primer caso, las personas con relación vigente y PUESTO_CRITICO_SEGURIDAD = Sí a la fecha del sorteo. Se congela al sortear y se guarda su huella.
2. **Semilla:** la genera el sistema con un generador criptográfico en el momento del sorteo; nadie la captura ni la elige. Se guarda con la fecha y la hora, y la huella del registro entra en la huella diaria de la bitácora.
3. **Método fijo y publicado:** cada persona recibe un valor calculado con la semilla y su identificador; se ordenan y se toman las primeras N. N lo da la regla de la línea (COMPLIANCE_AD_ALEATORIAS_PORCENTAJE y su periodicidad). (29/12/2026) Si N sale de un porcentaje, se redondea al entero siguiente, con un mínimo de uno: 10 % de 41 personas son 5.
4. **Nadie elige:** no se puede agregar, quitar ni sustituir a mano. El sorteo de un periodo se hace una sola vez; si falla por una causa técnica, se repite y quedan los dos intentos en el registro.
5. **Selección oculta:** RH autorizado recibe COMPLIANCE_AD_DIAS_AVISO_SORTEO días antes el aviso del día, sin nombres. La selección se revela ese día y a cada persona se le notifica el mismo día.
6. **Persona no disponible** ese día (vacaciones, incapacidad): lo resuelve la regla de la línea; la plataforma registra el motivo y nunca la sustituye a mano.
7. **Registro inmutable** (SORTEO_REGISTRO): universo con su huella, semilla, método, fecha y hora, seleccionadas y fecha de revelación. «Verificar sorteo» exporta lo necesario para recalcular el resultado fuera de la plataforma.

## 9. Escenarios

| Escenario | Qué pasa |
|---|---|
| La comisión recorre un sótano sin señal | Trabaja sin conexión; al salir, sincroniza; el cierre con consenso y la firma se hacen con conexión |
| El teléfono de un integrante se pierde con un recorrido sin enviar | Consultoría revoca la sesión; la copia se borra al primer intento de conexión; se repite la captura de lo perdido |
| Alguien cambia la hora del teléfono | El acta imprime la hora del dispositivo y la nota con la hora de recepción si el desfase supera el límite |
| Una persona fotografía a un compañero en un hallazgo | Aviso previo; el responsable marca «Difuminar» y en el acta va la versión difuminada |
| Se difunde en redes sociales una foto del QR del área | Se regenera el QR; el anterior deja de funcionar; los reportes masivos quedan «En revisión» |
| Se cae la conexión en el almacén | La entrega se hace en papel y se carga como acuse físico |
| Un trabajador habla tseltal y no hay traducción automática | Se carga la traducción de una persona y se valida |
| Cambia el procedimiento en español | Las traducciones pasan a «Por actualizar» |

---

## 10. Integración con las líneas

| Línea | Qué toma | Qué decide la línea |
|---|---|---|
| Axia NOMs, NOM-019 | Captura sin conexión, fotografía, QR del área | Lista del recorrido, tipos de reporte y destinos, consenso |
| Axia NOMs, NOM-030 | Captura sin conexión, fotografía, registro rápido de riesgo grave | Lista de la visita, efecto en el diagnóstico |
| Axia NOMs, NOM-017 | Todos los componentes | Flujo del kiosco, regiones del equipo, campos de las fichas, documentos que se traducen |
| Axia RH | QR de la persona para el gafete (si lo usa); TRAB_IDIOMA | Si el gafete lleva el QR |
| Axia CYA | Traducción asistida, si traduce materiales de cursos | Qué materiales traduce |
| Aviso de privacidad (Axia RH) | Fotografías de condiciones del centro como evidencia de seguridad; datos mínimos en el teléfono; reportes anónimos por QR | Verificar que el aviso de personas trabajadoras cubra la fotografía de evidencia y el reporte por QR. No se agrega encargo nuevo si ya lo cubre la finalidad de seguridad y salud |

---

## 11. Pendientes de validación

1. Firma con trazo en tableta dentro del kiosco: conversación «Firma electrónica».
2. Lista inicial de lenguas con borrador automático (CAMPO_LENGUAS_ASISTIDAS): la fija Administración AEXIS al contratar el servicio de traducción.
3. Lista única de áreas por centro: hoy las áreas viven en el diagnóstico de la NOM-030. Si otra línea necesita áreas propias, se decidirá entonces si se crea un catálogo común.

---

## 12. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| CAMPO_HORA_DISPOSITIVO | Sistema, por registro capturado | Fecha y hora | La del teléfono al capturar | Horas impresas |
| CAMPO_HORA_RECEPCION | Sistema, por registro capturado | Fecha y hora | La del servidor al recibir | Nota de desfase; bitácora |
| CAMPO_DESFASE_MINUTOS | Configuración de la plataforma (AEXIS) | Minutos | 5 a 1440; 30 por omisión | Nota «Capturado sin conexión» |
| CAMPO_OFFLINE_HORAS | Configuración de la plataforma (AEXIS) | Horas | 12 a 168; 72 por omisión | Aviso para sincronizar; borrado al doble |
| CAMPO_QR_TOKEN | Sistema, por QR de área o de persona | Identificador opaco | Único; regenerable; el anterior queda inválido | Formulario del área o identificación en el kiosco |
| CAMPO_QR_LIMITE_HORA | Configuración de la plataforma (AEXIS) | Número | 1 a 50; 10 por omisión | Reportes «En revisión» |
| CAMPO_KIOSCO_MINUTOS | Configuración de la empresa (por centro) | Minutos | 1 a 10; 2 por omisión | Regreso al inicio del kiosco |
| CAMPO_PLANO | Centro | Archivo con versión y fecha | Imagen o PDF de una página | Plano del centro |
| CAMPO_PLANO_ZONAS | Centro, por versión del plano | Lista: área de la línea y figura | Cada zona ligada a un área existente | Áreas que se pueden pulsar |
| CAMPO_FOTO_DIFUMINADA | Sistema, por fotografía | Sí / No, con la original restringida | La marca el responsable del módulo | Versión que va a documentos y pantallas |
| CAMPO_EXTRACCION_CONFIRMADA | Sistema, por campo extraído | Registro: quién y cuándo | Obligatorio para que el campo cuente | Ficha completa |
| CAMPO_TRADUCCION_VALIDADA | Documento traducido | Registro: quién valida, fecha, lengua y versión del texto en español | Obligatorio para publicar; se invalida si cambia el español | Publicación; pie del documento |
| CAMPO_COMPROBACION_REMOTA | Evento, por comprobación | Registro: fecha y hora, participantes, medio, resultado, declaración de que no se grabó y quién la confirmó | La declaración es obligatoria para cerrar | Evidencia de la comprobación a distancia (NOM-037) |
| CAMPO_LENGUAS_ASISTIDAS | Catálogo de la plataforma (AEXIS) | Lista de lenguas del catálogo de TRAB_IDIOMA | — | Botón «Proponer traducción» |

El prefijo CAMPO_ queda reservado para esta función.
