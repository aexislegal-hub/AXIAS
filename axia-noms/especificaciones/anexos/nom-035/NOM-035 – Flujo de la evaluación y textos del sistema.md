# NOM-035 – Flujo de la evaluación y textos del sistema

Nov 30, 2026 · @Aexis

## Notas de diseño

Este documento fija cómo corre una evaluación de la NOM-035 en el sistema: desde que se da de alta hasta el cierre. Incluye los textos que envía el sistema. Es un borrador provisional; las decisiones nuevas van marcadas con su naturaleza (NOM, LFT, LFPDPPP, buena práctica o estratégica) y las que faltan están en el apartado 11.

- **Ya decidido y solo se remite:** aviso de privacidad y pantalla «Antes de comenzar» (documento del aviso), carga de plantilla, constancia y universo (documento de carga), ficha de la Guía V y calificación (documento de calificación).
- **Fuera de este documento:** ficha individual, reporte del centro, versión para las personas trabajadoras, informe 7.7, programa 8.4, matriz de permisos y alerta de nueva evaluación (7.9). Van en las piezas siguientes.
- **Base normativa del flujo:** NOM-035, numerales 5.2, 5.3, 5.5, 6.3 y 6.5; Guía I, regla GR.I; Guías II y III, condiciones de aplicación II.1, II.2, III.1 y III.2. Las Guías I, II y III dicen de sí mismas que «no es de cumplimiento obligatorio»; el sistema las usa como método y el informe lo declara.
- **Tono de los textos a la Persona Trabajadora:** «usted», igual que la pantalla «Antes de comenzar». Ningún texto lleva la marca AEXIS ni Axia.

&#91;embedded content: recorrido de una evaluación · 8 pasos y la rama de canalización\]

Las cajas punteadas son pasos que solo ocurren en algunos eventos. La rama de la derecha corre en paralelo: no espera el cierre.

## 1. Alta del evento de evaluación

Un evento es un centro de trabajo con una fecha de corte, porque la NOM fija las obligaciones por centro (num. 5.2, 5.3 y 5.5). Si una empresa tiene varios centros, se da de alta un evento por centro; pueden compartir la ventana. El evento lo da de alta y lo abre solo AEXIS; la Empresa lo consulta (aprobado 30/11).

| Dato del evento | Variable | Regla |
| --- | --- | --- |
| Centro de trabajo | CENTRO\_NOMBRE | Uno por evento |
| Fecha de corte | NOM035\_FECHA\_CORTE | Fija el universo y el tramo (regla del universo, documento de carga) |
| Tramo | NOM035\_TRAMO | Automático con CENTRO\_PLANTILLA\_NUM a la fecha de corte; no editable |
| Guías | NOM035\_GUIAS (nueva) | Automático: ≤15, Guía I; 16-50, Guías I, II y V; >50, Guías I, III y V |
| Modalidad | NOM035\_MODALIDAD | Censo por omisión; Muestra solo si el tramo es >50 |
| Origen de datos | NOM035\_ORIGEN\_DATOS | Axia RH o carga del cliente |
| Ventana | NOM035\_VENTANA\_INICIO, NOM035\_VENTANA\_FIN | La NOM no fija duración; la decide AEXIS en cada evento (aprobado 30/11) |
| Actualización previa | NOM035\_ACTUALIZACION\_ACTIVA | Sí / No (apartado 2) |
| Canales de invitación | NOM035\_CANALES (nueva) | Correo, mensaje al celular, hoja impresa; uno o varios |
| Indicaciones de aplicación | NOM035\_INDICACIONES\_APLICACION (nueva) | Texto libre opcional: horario, lugar o equipo que la Empresa pone a disposición |
| Recordatorios | NOM035\_RECORDATORIOS (nueva) | Calendario que fija AEXIS (apartado 5) |
| Responsable y contacto de dudas | NOM035\_RESPONSABLE, NOM035\_CONTACTO\_DUDAS | De la configuración NOMs; el contacto de dudas cubre el apoyo durante la aplicación (II.2 b 3 y III.2 b 3) |

**Requisitos para abrir** (el sistema no abre la ventana sin ellos):

1. Plantilla del centro cargada y constancia de plantilla firmada (NOM035\_PLANTILLA\_CONFIRMADA = Sí). Decisión del 27/11.
2. Aviso de privacidad de la evaluación con sus datos completos (PATRON\_RAZON\_SOCIAL, PATRON\_DOMICILIO, AVISO\_CORREO\_DATOS) y su versión vigente (NOM035\_AVISO\_VERSION).
3. NOM035\_RESPONSABLE y NOM035\_CONTACTO\_DUDAS designados.
4. NOM035\_CANALIZACION\_DESTINO y NOM035\_CONTACTO\_CANALIZACION configurados, porque la Guía I va en todos los eventos (num. 5.5).
5. Cada persona del universo con al menos un canal: TRAB\_EMAIL, TRAB\_TELEFONO u hoja impresa.
6. Si la modalidad es Muestra, sorteo realizado (apartado 3).

**Advertencias que no impiden abrir:** no hay política de prevención registrada (num. 5.1); existe una evaluación del mismo centro dentro de NOM035\_PERIODO\_MESES (se permite; queda como evaluación anticipada).

Al abrir se congelan el tramo, la fecha de corte, las guías y la modalidad. Para cambiarlos se cancela el evento con motivo y se crea otro. La fecha de cierre sí puede prorrogarse (apartado 5).

## 2. Actualización previa de datos

Es una etapa opcional que corre antes de la ventana, para que la ficha de la Guía V llegue precargada. Se activa con NOM035\_ACTUALIZACION\_ACTIVA = Sí; el formulario y su aviso breve ya están en el documento de carga (apartados 5 y 7).

1. Al activarla, el sistema envía a cada persona del universo el texto T12 con su enlace de actualización (NOM035\_ENLACE\_ACTUALIZACION) por los canales del evento.
2. La etapa cierra al iniciar la ventana (NOM035\_VENTANA\_INICIO). Quien no la llenó completa los datos faltantes al final de la evaluación, en la ficha de la Guía V.
3. Lo capturado se guarda en la capa de datos de Axia RH: en la modalidad 1, en el expediente; en la modalidad 2, en las mismas tablas, sin habilitar funciones de Axia RH (C8).
4. Si una persona cambia su correo o celular, la invitación se envía al dato nuevo y queda registro del cambio.
5. Si una persona informa algo que cambiaría el universo (ya no trabaja ahí, está en otro centro), el sistema no la saca sola: avisa a la Empresa para que lo confirme. La constancia de plantilla fija el universo y solo la Empresa la corrige.

**Aviso de privacidad:** en la modalidad 1 la cubre el aviso de personas trabajadoras de Axia RH; en la modalidad 2, el aviso propio del cliente o el aviso breve del módulo (CLIENTE\_AVISO\_PROPIO), con registro de ACTUALIZACION\_AVISO\_FECHA\_HORA. Decisión del 27/11.

## 3. Muestra

La muestra solo existe en centros de más de 50 personas y solo si AEXIS la elige; por omisión se aplica a todo el personal (decisión del usuario). Sus reglas salen de la Guía III, numerales III.1 y III.2 a) 1).

**Tamaño.** N es el número de personas del universo a la fecha de corte, ya con la constancia firmada. El tamaño mínimo n sale de la Ecuación 1 y se redondea hacia arriba (con N = 100, n = 80):

```latex
n = \frac{0.9604\,N}{0.0025\,(N-1) + 0.9604}
```

**Reparto por sexo.** La muestra se distribuye «entre hombres y mujeres conforme al porcentaje de cada género en el centro de trabajo» (III.1). Cada valor de TRAB\_SEXO es un estrato. La cuota de cada estrato es n × (personas del estrato ÷ N), redondeada hacia arriba. La suma puede pasar de n por una o dos personas; es correcto, porque III.2 a) 1) fija n como mínimo.

**Sorteo.** Lo ejecuta AEXIS en el sistema. La NOM pide que «todos los trabajadores puedan ser considerados», sin importar turno, puesto o área, así que el sorteo es aleatorio simple dentro de cada estrato y no usa otro dato. El sistema guarda la fecha y hora, la semilla, la lista del universo y la de seleccionados. Con eso se puede repetir el sorteo y demostrar en una inspección que fue aleatorio.

**Quién recibe qué.** Las personas seleccionadas contestan las Guías I, III y V. Las no seleccionadas contestan solo la Guía I, porque la identificación de acontecimientos traumáticos severos (num. 5.5) es de cada persona trabajadora, no de una muestra. Aprobado 30/11.

**Sustituciones** (buena práctica; la NOM no las regula):

- Baja o persona justificada durante toda la ventana: el sistema sortea una sustituta del mismo estrato, con registro.
- Negativa, no contestó o incompleta: no se sustituye en automático. Al cierre se aplica el apartado 6.
- Toda sustitución queda en NOM035\_SUSTITUCIONES: persona sustituida, motivo, sustituta, fecha y quién la ordenó.

## 4. Accesos temporales y recorrido

Cada persona recibe un acceso personal que vale de la apertura al cierre de la ventana. Para entrar confirma su identidad con un segundo dato. Ese segundo paso tiene dos razones: impide que alguien conteste por otra persona y sirve como el «mecanismo de autenticación» con el que el art. 8 de la LFPDPPP permite dar el consentimiento expreso para datos sensibles. Aprobado 30/11.

| Canal | Cómo entra | Segundo dato |
| --- | --- | --- |
| Correo (TRAB\_EMAIL) | Enlace personal NOM035\_ENLACE | Código de un solo uso enviado al mismo correo |
| Mensaje al celular (TRAB\_TELEFONO) | Enlace personal NOM035\_ENLACE | Código de un solo uso enviado al mismo celular |
| Hoja impresa | Dirección general NOM035\_URL\_ACCESO + NOM035\_CODIGO\_ACCESO | Fecha de nacimiento, tomada de TRAB\_CURP; no se guarda aparte |

- **Vigencia.** En la evaluación, hasta las 23:59 del día NOM035\_VENTANA\_FIN, hora del centro. En la Guía I individual, NOM035\_ACCESO\_DIAS desde la invitación (apartado 7).
- **Equipo compartido** (buena práctica). La Empresa puede poner un equipo en el centro, sobre todo para quien no tiene correo ni celular. Cada persona entra con su código. La sesión se cierra al enviar o tras unos minutos sin actividad, y el equipo no conserva respuestas. Esto atiende la verificación de instalaciones y mobiliario (II.2 a 1 y III.2 a 2).
- **Horario** (buena práctica, LFT art. 58; aprobado 30/11). Las invitaciones piden contestar durante la jornada y pueden incluir NOM035\_INDICACIONES\_APLICACION. Participar es una obligación de la Persona Trabajadora (num. 6.3), así que el tiempo que dedica es tiempo a disposición de la Empresa. El sistema registra fecha y hora de cada envío; si muestra respuestas fuera de la jornada por indicación de la Empresa, ese registro puede sostener un reclamo de tiempo extraordinario. Por eso conviene que la Empresa fije un horario dentro de la jornada.

**Recorrido de pantallas**

1. Identificación con el segundo dato.
2. Aviso de privacidad de la evaluación con su casilla. Si la persona no acepta, se genera la constancia de negativa y termina el recorrido. Puede volver y aceptar mientras la ventana esté abierta.
3. Pantalla «Antes de comenzar» (documento del aviso).
4. Guía I: sección I; si alguna respuesta es «Sí», secciones II a IV (regla GR.I).
5. Guía II o III, con sus preguntas filtro, solo si la persona la tiene asignada.
6. Ficha de la Guía V precargada, al final (orden de II.2 a 6 y III.2 a 7).
7. Revisión y envío. El sistema no deja enviar con preguntas sin contestar; es el equivalente de verificar que el cuestionario se respondió completo (II.2 c 1 y III.2 c 1).
8. Pantalla final y acuse con folio (texto T6).

Cada respuesta se guarda al momento; la persona puede pausar y seguir mientras su acceso esté vigente. Al enviar, las respuestas se bloquean y la persona ya no las ve. Un cuestionario sin enviar nunca se califica.

**Aplicación asistida** (buena práctica, II.2 b 3). Para quien no puede leer la pantalla o necesita apoyo, el sistema permite que la asista el responsable de la evaluación, nunca un superior jerárquico de la persona. La aplicación queda marcada como asistida (NOM035\_ASISTIDA), con el nombre de quien asistió. La pantalla debe funcionar también con lectores de pantalla.

## 5. Seguimiento, recordatorios, prórroga y cierre

Cada persona tiene un estado (NOM035\_ESTADO). La Empresa ve el estado de cada persona para impulsar la participación, pero nunca sus respuestas ni sus resultados.

| Estado | Cuándo | Cuenta en el denominador |
| --- | --- | --- |
| Invitada | Se envió la invitación; no ha entrado | Sí |
| En proceso | Aceptó el aviso y no ha enviado | Sí |
| Concluida | Envió el cuestionario | Sí |
| Negativa | No aceptó el aviso (constancia y alerta, decisión previa) | Sí |
| No contestó | Al cierre nunca entró | Sí |
| Incompleta | Al cierre entró pero no envió | Sí |
| Justificada | Incapacidad, vacaciones o permiso durante toda la ventana; la marca la Empresa con motivo | No |
| Baja | Dejó de trabajar antes de contestar (regla del universo) | No |
| No seleccionada | Fuera de la muestra (solo contesta la Guía I) | No, para la Guía III |

**Recordatorios.** AEXIS fija la duración de la ventana y el calendario de recordatorios (NOM035\_RECORDATORIOS), que se hacen más frecuentes conforme se acerca el cierre. Por omisión: a la mitad de la ventana, tres días antes y la víspera. AEXIS también puede enviar un recordatorio manual en cualquier momento (aprobado 30/11). Solo se envían a personas Invitadas o En proceso, en horario hábil del centro. Cada envío se suma a NOM035\_INVITACION\_FECHAS, que es la evidencia de que la Empresa convocó a todas las personas.

**Avance para la Empresa.** El responsable de la Empresa recibe el aviso de apertura (T7) y puede consultar el avance cuando quiera: conteo por estado (NOM035\_RESUMEN\_AVANCE) y lista de personas pendientes.

**Avance para AEXIS.** AEXIS ve en tiempo real, desde su usuario, el avance de cada evento abierto: conteo por estado, lista de pendientes y canalizaciones vencidas (aprobado 30/11; se integra al usuario maestro cuando se diseñe).

**Prórroga.** AEXIS puede mover NOM035\_VENTANA\_FIN antes de que venza, con motivo. También puede dar una prórroga individual, por ejemplo a quien regresa de una incapacidad. Cada prórroga queda en NOM035\_PRORROGAS (fecha anterior, fecha nueva, motivo, quién) y se avisa a las personas pendientes.

**Cierre.**

1. La ventana cierra sola en NOM035\_VENTANA\_FIN. AEXIS puede cerrarla antes si todas las personas que cuentan están Concluidas.
2. Al cerrar, En proceso pasa a Incompleta e Invitada a No contestó; los estados se congelan.
3. El sistema emite la constancia de cierre (NOM035\_RESUMEN\_CIERRE): universo, conteo por estado, cobertura y, si hay muestra, cuota y obtenidos por estrato. Es el equivalente de comprobar que los cuestionarios recibidos coinciden con los entregados (II.2 c 2 y III.2 c 2).
4. Corre la calificación y los resultados quedan disponibles solo para AEXIS (niveles de acceso decididos).
5. El responsable de la Empresa recibe el aviso de cierre (T8).

**Reapertura.** Solo AEXIS, con motivo, y solo mientras no se haya enviado ningún resultado (bitácora de envíos vacía). Aprobado 30/11. Después se resuelve con un evento nuevo.

## 6. Faltantes, negativas y tamaño mínimo

La NOM no fija un porcentaje mínimo de respuestas. Lo que la Empresa debe poder probar es que convocó a quien correspondía y que aplicó el método. Por eso el sistema califica con las personas Concluidas y el informe declara la cobertura y el motivo de cada faltante.

| Tramo y modalidad | Qué exige la NOM | Qué hace el sistema al cierre |
| --- | --- | --- |
| 16-50 | Aplicar a todas las personas (II.1) | Califica con las Concluidas. Si la cobertura queda bajo el umbral de alerta (NOM035\_UMBRAL\_COBERTURA, 80 %), avisa a AEXIS antes de calificar para que decida si prorroga |
| Más de 50, todo el personal | Aplicar a todas las personas o a la muestra (7.1 b) | Si las Concluidas son al menos el n de la Ecuación 1 para ese N, el resultado tiene, como mínimo, el respaldo de una muestra. Si son menos, avisa a AEXIS y el informe lo declara |
| Más de 50, muestra | Al menos n personas, repartidas por sexo (III.1 y III.2 a 1) | Si algún estrato no llegó a su cuota, no deja cerrar como «muestra completa». AEXIS elige: prórroga, sorteo complementario del mismo estrato o cierre como «muestra incompleta» con motivo |

**Evidencia para inspección.** Quedan la constancia de plantilla, NOM035\_INVITACION\_FECHAS por persona, las constancias de aceptación y de negativa y la constancia de cierre. Con eso se acredita que la falta de respuesta fue de la persona y no de la Empresa (num. 6.3).

**Negativa y sanciones** (riesgo legal; aprobado 30/11). Participar es obligación de la Persona Trabajadora (num. 6.3). Pero tratar sus datos sensibles exige su consentimiento expreso (LFPDPPP, art. 8), y un consentimiento obtenido bajo amenaza de sanción es impugnable. La consecuencia es que una sanción a quien rechazó el aviso puede invalidar el consentimiento de todos y exponer a la Empresa ante la autoridad de datos. La alternativa: no sancionar la negativa y limitarse a invitar y recordar a quien no contestó. Si la Empresa quiere una medida disciplinaria por no participar, se tramita por el RIT y nunca por la negativa al aviso.

**Grupos pequeños.** Los cortes por grupo aplican NOM035\_GRUPO\_MIN y las protecciones ya decididas (documento de calificación, apartado 4). La versión para las personas trabajadoras se trata en la pieza siguiente.

## 7. Guía I y canalización

La Guía I sirve para cumplir el numeral 5.5: identificar a quienes vivieron un acontecimiento traumático severo durante o con motivo del trabajo y canalizarlos. Esa obligación aplica en todos los tramos, así que el sistema la usa de dos formas.

**Dentro de la evaluación.** La contestan todas las personas del universo, incluidas las no seleccionadas en una muestra, como primer cuestionario del recorrido.

**Fuera de la ventana: aplicación individual.** AEXIS o el responsable de la Empresa la abre para una o varias personas cuando:

- la Empresa recibe el escrito del numeral 6.5, en el que la Persona Trabajadora informa haber presenciado o sufrido un acontecimiento traumático severo, o
- ocurre un hecho en el centro (accidente grave, asalto, acto violento con lesiones graves) y hay personas que lo sufrieron o presenciaron.

Se registra el motivo (NOM035\_GUIA1\_MOTIVO), se envía el texto T11 y el acceso vale NOM035\_ACCESO\_DIAS. El aviso, la casilla y la pantalla «Antes de comenzar» son los mismos.

**Resultado positivo (GR.I b).** Si la persona responde «Sí» en alguna pregunta de la sección II, en tres o más de la III o en dos o más de la IV:

1. NOM035\_GUIA1\_RESULTADO = Requiere valoración clínica.
2. En ese momento, sin esperar el cierre, se envía el texto T9 a NOM035\_CONTACTO\_CANALIZACION, con copia a AEXIS\_CORREO\_ALERTAS. Lleva nombre, centro y la indicación; nunca las respuestas (decisión previa).
3. La Empresa registra la canalización (NOM035\_CANALIZADO): fecha, destino según NOM035\_CANALIZACION\_DESTINO (institución de seguridad social o privada, o médico del centro, num. 5.5) y evidencia opcional.
4. Mientras no la registre, recibe el texto T10 cada NOM035\_DIAS\_CANALIZACION días. AEXIS ve la lista de canalizaciones vencidas.
5. Después se registra el desenlace en NOM035\_VALORACION: pendiente, realizada con exposición comprobada, realizada sin exposición comprobada, no acudió o no autorizó (este último, desde el 27/12/2026, con constancia y sin motivo; especificación v1.5, 3.8 bis). Con esto el sistema arma el registro del numeral 5.8 c), que pide los nombres de las personas evaluadas en las que se comprobó la exposición. Es un dato sensible y solo lo ven AEXIS y el contacto de canalización.

**Lo que ve la persona.** Todas ven la misma pantalla final. Esa pantalla dice que, si sus respuestas indican que conviene una valoración, la persona designada la contactará de manera confidencial. Así nadie se entera del resultado por la pantalla, ni siquiera quien está junto a ella. Aprobado 30/11.

**Negativa.** Quien rechaza el aviso no contesta la Guía I. La alerta de negativa lo dice, para que la Empresa atienda el caso por otra vía si sabe de un acontecimiento.

## 8. Textos del sistema

Todos salen a nombre de la Empresa: el remitente visible es NOM035\_REMITENTE (el nombre comercial si existe; si no, la razón social). La dirección de envío y los enlaces usan un dominio neutro, sin la marca AEXIS ni Axia. Los textos a la Persona Trabajadora van de «usted».

**T1. Invitación por correo**

> Asunto: Evaluación del entorno de trabajo en {{CENTRO\_NOMBRE}}
>
> {{TRAB\_NOMBRE}}:
>
> {{NOM035\_REMITENTE}} realiza en {{CENTRO\_NOMBRE}} la evaluación que establece la NOM-035-STPS-2018\[SI NOM035\_TRAMO = «≤15»\] para identificar a quienes hayan vivido acontecimientos traumáticos severos con motivo del trabajo\[FIN SI\]\[SI NOM035\_TRAMO ≠ «≤15»\] sobre factores de riesgo psicosocial en el trabajo\[FIN SI\]. La norma prevé la participación de las personas trabajadoras y su opinión es importante.
>
> Sus respuestas son confidenciales y se usarán exclusivamente para mejorar el ambiente de trabajo.
>
> Para contestar, entre a {{NOM035\_ENLACE}}. Al entrar le enviaremos un código de verificación a este correo. Puede pausar y continuar donde se quedó.
>
> Tiene hasta el {{NOM035\_VENTANA\_FIN}}. Le pedimos contestar durante su jornada de trabajo\[SI NOM035\_INDICACIONES\_APLICACION\] ({{NOM035\_INDICACIONES\_APLICACION}})\[FIN SI\].
>
> Si tiene dudas, escriba a {{NOM035\_CONTACTO\_DUDAS}}.
>
> Este enlace es personal; no lo comparta.

**T2. Invitación por mensaje al celular**

> {{NOM035\_REMITENTE}}: le invitamos a contestar la evaluación NOM-035 de su centro de trabajo. Es confidencial. Entre a {{NOM035\_ENLACE}} antes del {{NOM035\_VENTANA\_FIN}}, durante su jornada. Enlace personal; no lo comparta.

**T3. Hoja de acceso impresa** (se entrega en sobre cerrado; la Empresa conserva solo el acuse)

> **Evaluación del entorno de trabajo (NOM-035-STPS-2018)**
>
> Nombre: {{TRAB\_NOMBRE}} · Centro de trabajo: {{CENTRO\_NOMBRE}}
>
> Entre a {{NOM035\_URL\_ACCESO}} y escriba su código: {{NOM035\_CODIGO\_ACCESO}}. Para confirmar su identidad le pediremos su fecha de nacimiento.
>
> Tiene hasta el {{NOM035\_VENTANA\_FIN}}. Conteste durante su jornada\[SI NOM035\_INDICACIONES\_APLICACION\]: {{NOM035\_INDICACIONES\_APLICACION}}\[FIN SI\]. Sus respuestas son confidenciales y se usarán exclusivamente para mejorar el ambiente de trabajo. Dudas: {{NOM035\_CONTACTO\_DUDAS}}. No comparta su código.
>
> ✂ - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
>
> **Acuse de recibo.** Recibí en sobre cerrado mi acceso a la evaluación NOM-035 de {{CENTRO\_NOMBRE}}.
>
> Nombre: {{TRAB\_NOMBRE}} · Fecha: \_\_\_\_\_\_\_\_ · Firma: \_\_\_\_\_\_\_\_

**T4. Recordatorio** (correo; el mensaje al celular usa la primera y la última oración)

> Asunto: Recordatorio: evaluación del entorno de trabajo
>
> {{TRAB\_NOMBRE}}: aún no concluye la evaluación NOM-035 de {{CENTRO\_NOMBRE}}. Si ya empezó, sus respuestas están guardadas y puede seguir donde se quedó. Tiene hasta el {{NOM035\_VENTANA\_FIN}}: {{NOM035\_ENLACE}}.

**T5. Último recordatorio** (víspera del cierre)

> Asunto: Mañana cierra la evaluación del entorno de trabajo
>
> {{TRAB\_NOMBRE}}: la evaluación NOM-035 de {{CENTRO\_NOMBRE}} cierra el {{NOM035\_VENTANA\_FIN}} a las 23:59. Después ya no podrá contestar. {{NOM035\_ENLACE}}

**T6. Pantalla final y acuse por correo**

> Gracias. Su evaluación quedó registrada el {{NOM035\_ENVIO\_FECHA\_HORA}} con el folio {{NOM035\_FOLIO}}. Ya no es posible modificar sus respuestas.
>
> Sus respuestas son confidenciales y se usarán exclusivamente para mejorar el ambiente de trabajo. Si sus respuestas indican que conviene una valoración por un profesional de la salud, la persona designada por la Empresa le contactará de manera confidencial.
>
> Si tiene dudas, escriba a {{NOM035\_CONTACTO\_DUDAS}}.

**T7. Aviso de apertura al responsable de la Empresa**

> Asunto: Se abrió la evaluación NOM-035 de {{CENTRO\_NOMBRE}}
>
> La evaluación está abierta del {{NOM035\_VENTANA\_INICIO}} al {{NOM035\_VENTANA\_FIN}}. Se enviaron las invitaciones:
>
> {{NOM035\_RESUMEN\_AVANCE}}
>
> Puede consultar el avance en cualquier momento. Verá quién ha concluido, nunca sus respuestas. Para cumplir la norma conviene que todas las personas contesten durante su jornada; si usará un equipo compartido o un horario fijo, comuníquelo al responsable de la evaluación, {{NOM035\_RESPONSABLE}}. Le pedimos no condicionar ni presionar las respuestas.

**T8. Aviso de cierre al responsable de la Empresa**

> Asunto: Cerró la evaluación NOM-035 de {{CENTRO\_NOMBRE}}
>
> La evaluación cerró el {{NOM035\_CIERRE\_FECHA\_HORA}}. Resultado de la aplicación:
>
> {{NOM035\_RESUMEN\_CIERRE}}
>
> {{NOM035\_RESPONSABLE}} revisará la información y le hará llegar los resultados y el informe.

**T9. Aviso de valoración clínica al contacto de canalización** (copia a AEXIS\_CORREO\_ALERTAS)

> Asunto: Confidencial: canalización pendiente (NOM-035)
>
> {{NOM035\_CONTACTO\_CANALIZACION}}:
>
> Con base en el cuestionario para identificar acontecimientos traumáticos severos (NOM-035-STPS-2018, numeral 5.5), {{TRAB\_NOMBRE}}, de {{CENTRO\_NOMBRE}}, requiere valoración clínica. Este aviso no incluye sus respuestas, que son confidenciales.
>
> Le pedimos:
>
> 1. Contactar a la persona en privado y canalizarla a {{NOM035\_CANALIZACION\_DESTINO}}.
> 2. Registrar en el sistema la fecha, el destino y, si la tiene, la evidencia de la canalización.
> 3. Compartir esta información solo con quien deba intervenir en la atención.
>
> Si advierte un riesgo inmediato para su salud o su vida, procure que reciba atención de urgencia.

**T10. Recordatorio de canalización**

> Asunto: Confidencial: canalización sin registrar (NOM-035)
>
> {{NOM035\_CONTACTO\_CANALIZACION}}: sigue sin registrarse la canalización de {{TRAB\_NOMBRE}}, de {{CENTRO\_NOMBRE}}, avisada el {{NOM035\_GUIA1\_FECHA\_AVISO}}. Si ya se hizo, regístrela en el sistema; si no, le pedimos atenderla cuanto antes.

**T11. Invitación individual a la Guía I**

> Asunto: Cuestionario breve de seguimiento (NOM-035)
>
> {{TRAB\_NOMBRE}}:
>
> {{NOM035\_REMITENTE}} le pide contestar un cuestionario breve, previsto en la NOM-035-STPS-2018, para saber si conviene ofrecerle atención por algún acontecimiento vivido durante o con motivo del trabajo. Sus respuestas son confidenciales.
>
> Entre a {{NOM035\_ENLACE}} antes del {{NOM035\_ACCESO\_VENCE}}, durante su jornada. Al entrar le enviaremos un código de verificación. Dudas: {{NOM035\_CONTACTO\_DUDAS}}.

**T12. Invitación a la actualización previa de datos**

> Asunto: Revise sus datos antes de la evaluación NOM-035
>
> {{TRAB\_NOMBRE}}: antes de la evaluación del entorno de trabajo, le pedimos revisar y completar sus datos en {{NOM035\_ENLACE\_ACTUALIZACION}} antes del {{NOM035\_VENTANA\_INICIO}}. Le tomará unos minutos. Si no lo hace, completará los datos faltantes al final de la evaluación.

## 9. Escenarios

| Escenario | Qué hace el sistema |
| --- | --- |
| Persona sin correo ni celular | Hoja impresa (T3) con acuse firmado; contesta en un equipo compartido o en el suyo |
| Persona que no puede leer la pantalla | Aplicación asistida por el responsable de la evaluación, marcada como asistida (apartado 4) |
| Incapacidad o vacaciones durante toda la ventana | La Empresa la marca Justificada con motivo; AEXIS puede darle una prórroga individual al regresar |
| Baja durante la ventana, sin haber contestado | Sale del denominador; si hay muestra, se sortea sustituta del mismo estrato |
| Baja después de concluir | Sus respuestas cuentan: era parte del universo a la fecha de corte |
| Cambio de centro durante la ventana | Sigue en el evento del centro de la fecha de corte (regla del universo) |
| Alta durante la ventana | Entra en la siguiente evaluación; si vive un acontecimiento traumático, Guía I individual |
| Negativa al aviso | Constancia y alerta; no contesta ninguna guía; puede aceptar después mientras la ventana siga abierta |
| Alguien contestó por otra persona | AEXIS anula ese envío con motivo y emite un acceso nuevo; queda registro |
| Un jefe pide ver las respuestas de su equipo | No tiene acceso; solo ve estados si su perfil lo permite (matriz de permisos) |
| Personas de un contratista en el centro (REPSE) | No entran al universo: su patrón es el contratista y a él le toca evaluarlas. Si el contratista también es cliente, tiene su propio evento |
| El centro pasa de 50 a 51 personas durante la ventana | Manda el tramo de la fecha de corte; el cambio se toma en la siguiente evaluación |
| Inspección con el evento en curso | Se muestran el alta, la constancia de plantilla, las invitaciones, los recordatorios y el avance; el resultado aún no existe |
| Inspección después del cierre | Lo anterior más la constancia de cierre, la calificación y, en su caso, el sorteo y las sustituciones |

## 10. Impacto en el sistema

Todas las variables nuevas son del módulo (evento, sistema o plataforma). No se pide nada nuevo a Axia RH: la fecha de nacimiento del segundo dato se toma de TRAB\_CURP al momento y no se guarda.

| Variable nueva | Nivel | Tipo y validación | Qué activa |
| --- | --- | --- | --- |
| NOM035\_GUIAS | Sistema, evento | Lista derivada de NOM035\_TRAMO | Guías del recorrido |
| NOM035\_CANALES | Evento | Correo / Mensaje / Hoja impresa; al menos uno | Envíos T1, T2 y T3 |
| NOM035\_INDICACIONES\_APLICACION | Evento | Texto libre opcional, hasta 300 caracteres | Condicional de T1 y T3 |
| NOM035\_RECORDATORIOS | Evento | Calendario que fija AEXIS; por omisión: mitad, tres días antes y víspera; más envíos manuales | Envíos T4 y T5 |
| NOM035\_ENLACE | Sistema, persona | Enlace único, vence con la ventana o con NOM035\_ACCESO\_VENCE | Acceso |
| NOM035\_URL\_ACCESO | Plataforma | Dirección general, dominio neutro | Hoja impresa |
| NOM035\_REMITENTE | Sistema, derivada | PATRON\_NOMBRE\_COMERCIAL si existe; si no, PATRON\_RAZON\_SOCIAL | Remitente y textos |
| NOM035\_ESTADO | Sistema, persona | Estados del apartado 5 | Avance, recordatorios, cierre |
| NOM035\_JUSTIFICACION | Evento, persona | Motivo obligatorio; solo con estado Justificada | Denominador |
| NOM035\_ENVIO\_FECHA\_HORA, NOM035\_FOLIO | Sistema, persona | Automáticos al enviar | T6 y evidencia |
| NOM035\_ASISTIDA | Evento, persona | Sí / No + nombre de quien asistió | Marca en el registro |
| NOM035\_MUESTRA\_N, NOM035\_MUESTRA\_CUOTAS | Sistema, evento | Ecuación 1 y cuotas por estrato | Sorteo y cierre |
| NOM035\_SORTEO (fecha y hora, semilla, listas) | Sistema, evento | Solo con Muestra; no editable | Constancia del sorteo |
| NOM035\_SELECCIONADO | Sistema, persona | Sí / No | Guía III en el recorrido |
| NOM035\_SUSTITUCIONES | Evento | Sustituida, motivo, sustituta, fecha, quién | Constancia del sorteo |
| NOM035\_PRORROGAS | Evento | Fecha anterior y nueva, motivo, quién; general o individual | Aviso a pendientes |
| NOM035\_RESUMEN\_AVANCE, NOM035\_RESUMEN\_CIERRE, NOM035\_CIERRE\_FECHA\_HORA | Sistema, evento | Conteos por estado; cuotas si hay muestra | T7, T8 y constancia de cierre |
| NOM035\_APLICACION\_TIPO, NOM035\_GUIA1\_MOTIVO | Evento | Evaluación / Guía I individual; motivo obligatorio en la individual | Recorrido de solo Guía I |
| NOM035\_ACCESO\_VENCE | Sistema, persona | Invitación + NOM035\_ACCESO\_DIAS | T11 |
| NOM035\_GUIA1\_FECHA\_AVISO | Sistema, persona | Fecha del T9 | T10 y vencimientos |
| NOM035\_VALORACION | Evento, persona | Pendiente / con exposición comprobada / sin exposición comprobada / no acudió / no autorizó (con constancia NOM035-NA; 27/12/2026); dato sensible | Registro del 5.8 c) |
| NOM035\_ENLACE\_ACTUALIZACION | Sistema, persona | Enlace único, vence en NOM035\_VENTANA\_INICIO | T12 |

Además, en tabla del sistema con vigencia: **NOM035\_UMBRAL\_COBERTURA** · plataforma · porcentaje entre 1 y 100; valor vigente 80 % (aprobado 30/11) · activa la alerta a AEXIS antes de calificar en centros de 16 a 50 cuando las Concluidas quedan por debajo.

Variables existentes que este documento usa sin cambios: NOM035\_FECHA\_CORTE, NOM035\_TRAMO, NOM035\_MODALIDAD, NOM035\_ORIGEN\_DATOS, NOM035\_VENTANA\_INICIO, NOM035\_VENTANA\_FIN, NOM035\_ACTUALIZACION\_ACTIVA, NOM035\_PLANTILLA\_CONFIRMADA, NOM035\_CODIGO\_ACCESO, NOM035\_ACCESO\_DIAS, NOM035\_INVITACION\_FECHAS, NOM035\_AVISO\_VERSION, NOM035\_GUIA1\_RESULTADO, NOM035\_CANALIZADO, NOM035\_PERIODO\_MESES, NOM035\_GRUPO\_MIN y las de la configuración NOMs; de Axia RH, CENTRO\_NOMBRE, CENTRO\_PLANTILLA\_NUM, TRAB\_NOMBRE, TRAB\_EMAIL, TRAB\_TELEFONO, TRAB\_CURP, TRAB\_SEXO, PATRON\_RAZON\_SOCIAL y PATRON\_NOMBRE\_COMERCIAL.

## 11. Preguntas para decidir

1. **Quién abre el evento.** Aprobado 30/11: solo AEXIS.
2. **Guía I con muestra.** Aprobado 30/11: la contestan todas las personas.
3. **Pantalla final.** Aprobado 30/11: la misma para todas.
4. **Umbral de alerta de cobertura** en centros de 16 a 50. Es el porcentaje de respuestas por debajo del cual el sistema avisa a AEXIS antes de calificar, para que decida si prorroga. Ejemplo: con un umbral de 80 % y 20 personas, si al cierre contestaron menos de 16, llega la alerta. La NOM no fija ninguno. Aprobado 30/11: 80 %, en una tabla del sistema (NOM035\_UMBRAL\_COBERTURA).
5. **Reapertura.** Aprobado 30/11.
6. **Segundo dato de acceso.** Es cómo prueba la persona que es ella al entrar. Con correo o celular: abre su enlace y el sistema le manda un código de 6 dígitos a ese mismo correo o celular para que lo escriba. Con hoja impresa: escribe el código de la hoja y su fecha de nacimiento. Evita que otra persona conteste por ella y sirve como el «mecanismo de autenticación» con el que la LFPDPPP (art. 8) permite dar el consentimiento para datos sensibles. Aprobado 30/11.
