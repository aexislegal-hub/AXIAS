# NOM-035 – Carga de plantilla, constancia y actualización de datos

Nov 27, 2026 · @Aexis

Cómo entra la plantilla del cliente que solo contrata la NOM-035 (modalidad 2), cómo la confirma y cómo se actualizan los datos del personal antes de la evaluación. La lectura de nómina y de la cédula del SUA es común a todas las NOMs de Axia NOMs.

## 1. Formato propio de carga

Es la tercera fuente, para el cliente que no quiere mandar nómina ni cédula. Un archivo de Excel con dos hojas. Los campos con \* son obligatorios.

**Hoja «Centros»**, una fila por centro de trabajo:

| Campo | Validación | Para qué sirve |
| --- | --- | --- |
| Nombre del centro\* | Texto, único en el archivo | Liga a las personas con su centro |
| Domicilio\* | Calle, número, colonia, código postal, municipio y entidad | Informe (7.7 a) |
| Actividad principal\* | Texto | Informe (7.7 a) |
| Razón social\* | Texto | Informe (7.7 a); una empresa puede tener varios centros |
| Registro patronal | 11 caracteres | Cruce con la cédula del SUA, si después se usa |

**Hoja «Personas»**, una fila por persona en la plantilla a la fecha de corte:

| Campo | Validación | Para qué sirve |
| --- | --- | --- |
| Centro de trabajo\* | Debe existir en la hoja «Centros» | Tramo, guía y total del centro |
| Nombre(s)\* | Texto | Identificación e invitación |
| Primer apellido\* | Texto | Identificación |
| Segundo apellido | Texto | Identificación |
| CURP | 18 caracteres con dígito verificador; no se repite | Sexo y edad sin preguntarlos; evita duplicados |
| Sexo | H / M; obligatorio solo sin CURP y con muestra | Muestra proporcional (III.1) |
| Correo personal | Formato de correo | Envío del acceso |
| Celular | 10 dígitos | Envío del acceso |
| NSS | 11 dígitos | Cruce con IMSS |
| Puesto | Texto | Guía V y cortes por puesto |
| Área | Texto | Guía V y cortes por área |
| Fecha de ingreso | Fecha | Guía V (antigüedad) |
| Tipo de contratación | Tiempo indeterminado / Obra determinada / Tiempo determinado / Temporada | Guía V |

- Sin correo ni celular, el sistema genera un código de acceso impreso para que RH lo entregue.
- Lo que no venga en el archivo lo llena la persona en la ficha, o antes, en el formulario de actualización.
- Errores de validación: la fila se marca y no se carga hasta corregirse. Un centro sin personas o una persona sin centro detienen la carga.
- No se piden salarios, cuentas ni datos de salud.

**Dónde se guarda cada dato.** La carga llena la capa de datos de Axia RH, con los nombres del diccionario único, sin habilitar funciones de Axia RH (decisión del 30/11/2026):

| Campo de la carga | Variable del diccionario |
| --- | --- |
| Nombre del centro, domicilio, registro patronal | CENTRO\_NOMBRE, CENTRO\_DOMICILIO, CENTRO\_REGISTRO\_PATRONAL |
| Razón social, actividad principal | PATRON\_RAZON\_SOCIAL, PATRON\_ACTIVIDAD |
| Centro de trabajo de la persona | PERSONA\_CENTRO\_HISTORIAL, lugar de prestación titular (diccionario v1.3); CT\_DOMICILIO es el centro de adscripción y no define el universo |
| Nombre y apellidos, CURP, NSS | TRAB\_NOMBRE, TRAB\_CURP, TRAB\_NSS |
| Sexo y edad | TRAB\_SEXO, TRAB\_EDAD (de la CURP; editables solo sin CURP) |
| Correo personal, celular | TRAB\_EMAIL, TRAB\_TELEFONO |
| Puesto, área | PUESTO, AREA |
| Fecha de ingreso | FECHA\_INICIO |
| Tipo de contratación | TIPO\_RELACION (Tiempo indeterminado, Obra determinada, Tiempo determinado, Temporada) |

La clave de ubicación de la cédula no se guarda por persona: solo sirve para asignar el centro, con la tabla CARGA\_CLAVE\_UBICACION de la configuración NOMs. El total por centro es CENTRO\_PLANTILLA\_NUM a la fecha de corte.

## 2. Nómina y cédula del SUA: asignación de columnas y de centros

Regla común a todas las NOMs: el sistema toma solo los campos del formato propio (apartado 1) y descarta lo demás sin guardarlo.

**Nómina (Excel).** Cada nómina trae columnas distintas, así que no hay formato fijo:

1. AEXIS sube el archivo y elige la hoja y la fila de encabezados.
2. El sistema propone, por el nombre del encabezado, a qué campo corresponde cada columna; AEXIS confirma o corrige.
3. Las columnas sin asignar no se guardan (salario, cuenta bancaria, retenciones, faltas, incapacidades).
4. El mapeo se guarda por cliente, para que la siguiente carga sea automática.
5. Si la nómina no trae centro de trabajo, se asigna como en la cédula (abajo).

**Cédula del SUA (PDF).** Lectura automática, con las reglas ya aprobadas: se toman los datos del encabezado y, por persona, NSS, nombre, CURP, clave de ubicación y movimientos; se excluyen las bajas del periodo; las personas leídas deben cuadrar con el «Total de Cotizantes» o la carga se detiene.

**Asignación de centros** (cédula, o nómina sin centro). La cédula viene por registro patronal, y un registro puede cubrir varios centros:

- Si el registro patronal tiene un solo centro, todas sus personas van a ese centro.
- Si tiene varios y el cliente usa la clave de ubicación, AEXIS asigna cada clave a un centro una sola vez y el sistema la recuerda.
- Si no, AEXIS asigna el centro persona por persona, con selección múltiple.
- Nadie queda sin centro: la carga no se cierra mientras haya personas sin asignar.

## 3. Universo de la evaluación

La plantilla confirmada a la fecha de corte es el universo: de ella salen el tramo de cada centro, la guía que aplica, la muestra y el control de faltantes. Reglas aprobadas el 27/11/2026:

| Situación durante la aplicación | Regla |
| --- | --- |
| Baja de una persona antes de contestar | Se marca «baja» y sale del denominador; queda en la bitácora |
| Baja después de contestar | Su cuestionario cuenta; su resultado individual se conserva |
| Alta posterior a la fecha de corte | No entra a esta evaluación; entra a la siguiente. Puede contestar la Guía I si AEXIS la habilita |
| Incapacidad, vacaciones o permiso | Sigue en el universo; su acceso queda abierto hasta el cierre de la ventana |
| Cambio de centro | Se evalúa en el centro de la fecha de corte |
| La plantilla cambia de tramo (p. ej., de 48 a 53) | Rige el tramo a la fecha de corte; el cambio se toma en la siguiente evaluación |

El informe declara la fecha de corte y estas reglas como parte del método (7.7 d). La Guía I no depende del ciclo de evaluación: un acontecimiento traumático severo puede ocurrir en cualquier momento (5.5), así que AEXIS puede aplicarla fuera de la ventana a una persona o un grupo.

## 4. Constancia de plantilla

Se genera por centro al cerrar la carga, en modalidad 2. Sin ella no se abren los accesos. En modalidad 1 no hace falta: la plantilla sale de Axia RH.

> **CONSTANCIA DE PLANTILLA PARA LA EVALUACIÓN DE FACTORES DE RIESGO PSICOSOCIAL**
>
> {{PLANTILLA\_CONFIRMA\_NOMBRE}}, en su carácter de {{PLANTILLA\_CONFIRMA\_CARGO}} de {{PATRON\_RAZON\_SOCIAL}} («la Empresa»), hace constar que:
>
> 1. La relación anexa es la plantilla completa de personas trabajadoras del centro de trabajo {{CENTRO\_NOMBRE}}, ubicado en {{CENTRO\_DOMICILIO}}, a la fecha de corte {{NOM035\_FECHA\_CORTE}}, y suma {{CENTRO\_PLANTILLA\_NUM}} personas.
> 2. La relación se integró con {{NOM035\_FUENTE\_CARGA}}\[SI NOM035\_FUENTE\_CARGA = «Cédula IMSS»\] del periodo {{NOM035\_CEDULA\_PERIODO}}, con los ajustes de altas y bajas posteriores que se indican en ella\[FIN SI\].
> 3. Con base en ese número se determinan las obligaciones del centro de trabajo y el cuestionario que se aplica conforme a la NOM-035-STPS-2018.
> 4. La Empresa informará las bajas que ocurran durante la aplicación, para descontarlas del total.
>
> Confirmado electrónicamente el {{PLANTILLA\_CONFIRMA\_FECHA\_HORA}}.
>
> **Anexo.** Relación de personas trabajadoras: nombre, puesto y área, si se cargaron.

- La relación anexa no lleva CURP, NSS ni datos de contacto: basta el nombre para acreditar el universo.
- Lo confirma la persona que el cliente designe; el sistema registra nombre, cargo, fecha y hora.
- Si el cliente corrige la plantilla después de confirmarla, se genera una constancia nueva que sustituye a la anterior; la anterior queda en el historial.

## 5. Formulario de actualización de datos

Paso previo y opcional, que el cliente activa antes de abrir la evaluación. Usa el mismo acceso individual. No pregunta nada de salud ni de la evaluación, y no es obligatorio para contestar los cuestionarios.

| Bloque | Campos | Origen de la precarga | Uso |
| --- | --- | --- | --- |
| Identificación | Nombre, CURP, NSS | Axia RH, carga del cliente | Se corrige si está mal; la CURP da sexo y edad |
| Contacto | Correo personal, celular | Axia RH, carga del cliente | Avisos y recordatorios |
| Domicilio | Calle, número, colonia, código postal, municipio, entidad | Axia RH | Expediente |
| Datos de la Guía V | Estado civil, escolaridad (nivel y si está terminada), experiencia laboral total | La persona | Se precargan en la ficha; en la evaluación solo se confirman |
| Datos laborales | Puesto, área, fecha de ingreso | Axia RH, carga del cliente | Solo lectura; la persona puede marcar «no es correcto» y explicar, y AEXIS lo revisa con el cliente |

- Los datos laborales los define la Empresa, no la persona: por eso no se editan en el formulario.
- Modalidad 1: lo que la persona corrige actualiza su expediente en Axia RH, con registro de fecha y de quién lo cambió.
- Modalidad 2: el cliente recibe un archivo con los datos actualizados, por la bitácora de envíos.
- **Aviso de privacidad.** En la modalidad 1 lo cubre el aviso de personas trabajadoras de Axia RH, porque son datos del expediente. En la modalidad 2 lo cubre el aviso del cliente para su personal. Si el cliente no tiene uno, se usa el aviso del apartado 7.
- Se descartó pedir aquí contactos de emergencia o beneficiarios: son datos de terceros y la designación de beneficiarios ya tiene su documento propio en Axia RH.

## 6. Impacto en el sistema y pendientes

| Variable | Nivel | Tipo y validación | Qué activa |
| --- | --- | --- | --- |
| NOM035\_FUENTE\_CARGA | Evento | Nómina / Cédula IMSS / Formato propio | Lectura o mapeo; texto del punto 2 de la constancia |
| CARGA\_MAPEO\_NOMINA (nueva; común a Axia NOMs) | Empresa | Columna del archivo → campo; se guarda por cliente | Cargas siguientes automáticas |
| CARGA\_CLAVE\_UBICACION (nueva; común) | Empresa | Clave de ubicación → centro de trabajo | Asignación automática de centros |
| NOM035\_CEDULA\_PERIODO (nueva) | Evento | Mes y año, leído de la cédula | Constancia, punto 2 |
| CENTRO\_PLANTILLA\_NUM (existente en Axia RH, diccionario v1.2) | Sistema, por centro | Entero, calculado de la relación | Constancia, tramo y control de faltantes |
| PLANTILLA\_CONFIRMA\_NOMBRE, \_CARGO, \_FECHA\_HORA (nuevas) | Evento, por centro | Texto, texto, fecha y hora | Constancia; habilita los accesos |
| NOM035\_PLANTILLA\_CONFIRMADA | Evento, por centro | Sí/No | Sin «Sí» no se abren los accesos |
| NOM035\_ACTUALIZACION\_ACTIVA (nueva) | Evento | Sí/No, No por omisión | Muestra el formulario antes de la evaluación |
| CENTRO\_DOMICILIO | Empresa (Axia RH o configuración mínima) | Nombre canónico del diccionario único | Constancia |

**Pendientes**

- [x] Resuelto 27/11/2026: reglas del universo de la evaluación aprobadas (apartado 3).
- [x] Resuelto 27/11/2026: aviso breve de actualización de datos redactado (apartado 7).
- [ ] Cerebro: la lectura de nómina y de la cédula del SUA, con el mapeo y la asignación de centros, es común a todas las NOMs.

## 7. Aviso de privacidad para la actualización de datos

Para clientes de la modalidad 2 que no tienen aviso de privacidad para su personal. Se muestra al abrir el formulario de actualización, antes del primer campo, con el botón «Continuar». No lleva casilla de consentimiento: no trata datos sensibles ni patrimoniales, y las finalidades son necesarias para la relación de trabajo (art. 9, fr. I y IV LFPDPPP).

> **AVISO DE PRIVACIDAD PARA LA ACTUALIZACIÓN DE DATOS DEL PERSONAL**
>
> **1. Responsable.** {{PATRON\_RAZON\_SOCIAL}} («la Empresa»), con domicilio en {{PATRON\_DOMICILIO}}, es responsable del tratamiento de los datos que se recaban en este formulario. Para cualquier asunto relacionado con sus datos personales, la Persona Trabajadora puede escribir a {{AVISO\_CORREO\_DATOS}}.
>
> **2. Datos que se tratan.** Nombre, CURP, número de seguridad social, correo personal, celular, domicilio, estado civil, escolaridad, experiencia laboral, puesto, área y fecha de ingreso. No se tratan datos personales sensibles ni datos patrimoniales o financieros.
>
> **3. Finalidades.** Los datos se tratan para: (a) mantener actualizado el expediente de la Persona Trabajadora; (b) contar con medios de contacto para comunicaciones relacionadas con el trabajo; y (c) preparar los datos generales que piden las evaluaciones de seguridad y salud en el trabajo que la Empresa debe aplicar. Todas son necesarias para la relación de trabajo y para cumplir obligaciones legales de la Empresa; no hay finalidades distintas.
>
> **4. Persona encargada.** El formulario lo opera un prestador de servicios que trata los datos por cuenta de la Empresa, solo para estas finalidades, con obligación de confidencialidad y conforme a sus instrucciones.
>
> **5. Comunicación de datos.** Los datos no se comunican a terceros sin el consentimiento de la Persona Trabajadora, salvo en los supuestos que prevé la ley.
>
> **6. Conservación.** Los datos se conservan mientras dure la relación de trabajo y, después, durante los plazos que fijan las leyes; luego se cancelan.
>
> **7. Opciones para limitar el uso y derechos ARCO.** La Persona Trabajadora puede corregir sus datos en el propio formulario. Para limitar su uso o divulgación, o para acceder a ellos, rectificarlos, cancelarlos u oponerse a su tratamiento, puede enviar una solicitud a {{AVISO\_CORREO\_DATOS}} con su nombre, el derecho que ejerce y lo que solicita, el medio para recibir la respuesta y un documento que acredite su identidad. La Empresa responderá en los plazos que establece la ley.
>
> **8. Cambios al aviso.** Los cambios se dan a conocer en este formulario y al correo personal de la Persona Trabajadora.

**Reglas del sistema**

- &#91;SI CLIENTE\_AVISO\_PROPIO = «No»\] se muestra este aviso. \[SI CLIENTE\_AVISO\_PROPIO = «Sí»\] se muestra el enlace al aviso del cliente ({{AVISO\_URL}}) y este aviso no se usa.
- En la modalidad 1 no se usa: lo cubre el aviso de personas trabajadoras de Axia RH.
- El sistema registra fecha y hora en que cada persona lo vio y continuó.
- Para la modalidad 2 hace falta capturar AVISO\_CORREO\_DATOS en la configuración mínima de empresa.

| Variable | Nivel | Tipo y validación | Qué activa |
| --- | --- | --- | --- |
| CLIENTE\_AVISO\_PROPIO (nueva) | Empresa (configuración mínima, modalidad 2) | Sí / No, obligatoria | Muestra este aviso o el del cliente |
| AVISO\_URL (existente en Axia RH) | Empresa | URL https; obligatoria con CLIENTE\_AVISO\_PROPIO = «Sí» | Enlace al aviso del cliente |
| ACTUALIZACION\_AVISO\_FECHA\_HORA (nueva) | Sistema, por persona | Fecha y hora | Constancia de puesta a disposición |
