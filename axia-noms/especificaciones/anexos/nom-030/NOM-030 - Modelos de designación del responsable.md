# NOM-030 — Modelos de designación del responsable de seguridad y salud en el trabajo

Conversación NOM-030 · 27/11/2026 · Estado: aprobado por el usuario el 02/12/2026; **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas).

Tres modelos, uno por modalidad (NOM030_MODALIDAD):

| Modelo | Modalidad | Fundamento | Evidencia que acredita |
|---|---|---|---|
| D-1 | Patrón | NOM-030, 4.1.1 (solo centros bajo el umbral, TRAMO030 = <100) | 4.1.1 (la NOM se conforma con entrevista; el documento es buena práctica) y 4.2 (decisión P2) |
| D-2 | Interno | 4.1, 4.2 y 3.15; RFSST 48, fr. IV | 4.1 (nombramiento) y 4.2 |
| D-3 | Externo y mixto | 4.1, 4.2 y 3.15; RFSST 48, fr. IV | 4.1 (contratación) y 4.2; en modalidad mixta, también el nombramiento del enlace interno |

Reglas comunes:
- Un documento por centro. El sistema solo ofrece el modelo que corresponde a NOM030_MODALIDAD y bloquea D-1 si TRAMO030 = ≥100.
- Todos incluyen accesos, información y medios (4.2), por la decisión P2.
- Sin cifras: el umbral de la NOM vive en la tabla con vigencia y el texto remite a «la norma aplicable».
- Los documentos no llevan marca. Los datos del responsable externo se imprimen como variables del catálogo RESPONSABLES_NOMS.
- Arial; PDF con la impresión del navegador (regla vigente de la base común). Firma electrónica de Axia Plataforma con los códigos NOM030-D1, NOM030-D2 y NOM030-D3 (ver «Impacto en el sistema»).

---

## D-1. Constancia de asunción de las funciones preventivas por la Empresa

**CONSTANCIA DE ASUNCIÓN DE LAS FUNCIONES DE SEGURIDAD Y SALUD EN EL TRABAJO**

Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}

{{PATRON_RAZON_SOCIAL}} (la Empresa), por conducto de {{REP_NOMBRE}}, hace constar lo siguiente:

**1. Asunción de funciones.** El centro de trabajo se encuentra en el supuesto que la Norma Oficial Mexicana NOM-030-STPS-2009 prevé para que el patrón asuma directamente las funciones y actividades preventivas de seguridad y salud en el trabajo. En consecuencia, la Empresa las asume a partir del {{NOM030_FECHA_INICIO}}, por conducto de {{REP_NOMBRE}}, quien las ejercerá personalmente.

**2. Funciones.** La Empresa:
a) Elaborará el diagnóstico de seguridad y salud en el trabajo del centro.
b) Elaborará el programa de seguridad y salud en el trabajo, con las acciones priorizadas según el riesgo.
c) Establecerá mecanismos de respuesta inmediata ante riesgos graves e inminentes.
d) Incorporará al programa las acciones de promoción de la salud, prevención integral de las adicciones y atención de emergencias y contingencias sanitarias que recomienden o dicten las autoridades competentes.
e) Establecerá los procedimientos, instructivos, guías y registros necesarios para cumplir el programa.
f) Dará seguimiento a los avances del programa, registrará sus resultados y elaborará, al menos una vez al año, el informe escrito de resultados.
g) Verificará que las acciones cumplan su objeto y ajustará el diagnóstico y el programa cuando se requiera.

**3. Acceso, información y medios.** Quien ejerce las funciones tiene acceso a todas las áreas del centro para identificar los peligros y la exposición de las personas trabajadoras; la información de seguridad y salud de los procesos, puestos de trabajo y actividades; y los medios y facilidades para establecer las medidas de prevención de accidentes y enfermedades de trabajo.

**4. Cambio de supuesto.** Si el centro deja de estar en el supuesto del punto 1, la Empresa designará a un responsable interno o externo y esta constancia dejará de surtir efectos a partir de esa designación.

[SI NOM030_APOYO_EXTERNO = Sí]
**5. Apoyo técnico.** La Empresa recibe apoyo técnico de {{NOM030_EXTERNO_RAZON_SOCIAL}} para estas funciones. El apoyo no sustituye la asunción de funciones que consta en el punto 1.
[FIN SI]

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________
{{REP_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

---

## D-2. Nombramiento de responsable interno de seguridad y salud en el trabajo

**NOMBRAMIENTO DE RESPONSABLE DE SEGURIDAD Y SALUD EN EL TRABAJO**

Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}

{{PATRON_RAZON_SOCIAL}} (la Empresa), por conducto de {{REP_NOMBRE}}, con fundamento en la Norma Oficial Mexicana NOM-030-STPS-2009 y en el Reglamento Federal de Seguridad y Salud en el Trabajo, designa a {{NOM030_TITULAR_NOMBRE}}, quien ocupa el puesto de {{NOM030_TITULAR_PUESTO}} (la Persona Trabajadora), como responsable de seguridad y salud en el trabajo del centro, a partir del {{NOM030_FECHA_INICIO}}.

[SI NOM030_SUPLENTE_NOMBRE]
En sus ausencias, las funciones las ejerce {{NOM030_SUPLENTE_NOMBRE}}, quien ocupa el puesto de {{NOM030_SUPLENTE_PUESTO}}, con las mismas facultades y obligaciones.
[FIN SI]

**1. Funciones.** La Persona Trabajadora:
a) Elabora el diagnóstico de seguridad y salud en el trabajo del centro.
b) Elabora el programa de seguridad y salud en el trabajo, con las acciones priorizadas según el riesgo.
c) Establece mecanismos de respuesta inmediata ante riesgos graves e inminentes.
d) Incorpora al programa las acciones de promoción de la salud, prevención integral de las adicciones y atención de emergencias y contingencias sanitarias que recomienden o dicten las autoridades competentes.
e) Establece los procedimientos, instructivos, guías y registros necesarios para cumplir el programa.
f) Da seguimiento a los avances del programa, registra sus resultados y entrega a la Empresa, al menos una vez al año, un informe escrito de resultados.
g) Verifica que las acciones cumplan su objeto y propone a la Empresa los ajustes al diagnóstico y al programa.
h) Promueve la observancia de las disposiciones de seguridad y salud en el trabajo en el centro.

**2. Acceso, información y medios.** La Empresa da a la Persona Trabajadora:
a) Acceso a todas las áreas del centro para identificar los peligros y la exposición de las personas trabajadoras.
b) La información de seguridad y salud de los procesos, puestos de trabajo y actividades que se desarrollan en el centro.
c) Los medios y facilidades para establecer las medidas de prevención de accidentes y enfermedades de trabajo, incluido el uso de la plataforma en la que se registran el diagnóstico, el programa y su seguimiento.

**3. Capacitación.** La Empresa capacita a la Persona Trabajadora en las funciones y actividades que establece la norma. La constancia de capacitación forma parte del expediente del centro.

**4. Tiempo y condiciones de trabajo.** Las funciones se desempeñan dentro de la jornada de trabajo. Este nombramiento no modifica el puesto, el salario ni las demás condiciones de trabajo de la Persona Trabajadora.

**5. Confidencialidad.** La Persona Trabajadora usa la información a la que accede solo para estas funciones y la trata con confidencialidad. Este nombramiento no le da acceso a expedientes clínicos ni a resultados individuales de evaluaciones de salud o de factores de riesgo psicosocial; recibe únicamente resultados agregados.

**6. Responsabilidad de la Empresa.** El nombramiento no traslada a la Persona Trabajadora las obligaciones que la ley y las normas imponen a la Empresa en materia de seguridad y salud en el trabajo.

**7. Duración.** El nombramiento dura mientras la Persona Trabajadora preste servicios en el centro, salvo que la Empresa lo revoque o que la Persona Trabajadora renuncie a él con aviso previo por escrito. En cualquiera de esos casos la Empresa designa de inmediato a quien la sustituya.

**8. Aceptación.** La Persona Trabajadora acepta el nombramiento y declara conocer las funciones descritas.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________          ______________________________
{{REP_NOMBRE}}                                   {{NOM030_TITULAR_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}                   La Persona Trabajadora

[SI NOM030_SUPLENTE_NOMBRE]
______________________________
{{NOM030_SUPLENTE_NOMBRE}}
Suplente
[FIN SI]

---

## D-3. Designación de responsable externo de seguridad y salud en el trabajo

**DESIGNACIÓN DE RESPONSABLE [SI NOM030_MODALIDAD = Externo]EXTERNO[FIN SI][SI NOM030_MODALIDAD = Mixto]EXTERNO Y DE ENLACE INTERNO[FIN SI] DE SEGURIDAD Y SALUD EN EL TRABAJO**

Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}

{{PATRON_RAZON_SOCIAL}} (la Empresa), por conducto de {{REP_NOMBRE}}, con fundamento en la Norma Oficial Mexicana NOM-030-STPS-2009 y en el Reglamento Federal de Seguridad y Salud en el Trabajo, y en ejecución del contrato de prestación de servicios de fecha {{NOM030_CONTRATO_FECHA}}, designa a {{NOM030_EXTERNO_RAZON_SOCIAL}}, RFC {{NOM030_EXTERNO_RFC}} (el Responsable Externo), como responsable de seguridad y salud en el trabajo del centro, a partir del {{NOM030_FECHA_INICIO}}.

El Responsable Externo presta el servicio por conducto de {{NOM030_EXTERNO_TITULAR}}, como titular, y de {{NOM030_EXTERNO_SUPLENTE}}, como suplente.

**1. Funciones del Responsable Externo.**
a) Elaborar el diagnóstico de seguridad y salud en el trabajo del centro.
b) Elaborar el programa de seguridad y salud en el trabajo, con las acciones priorizadas según el riesgo.
c) Diseñar los mecanismos de respuesta inmediata ante riesgos graves e inminentes y verificar que funcionen.
d) Incorporar al programa las acciones de promoción de la salud, prevención integral de las adicciones y atención de emergencias y contingencias sanitarias que recomienden o dicten las autoridades competentes.
e) Elaborar los procedimientos, instructivos, guías y registros necesarios para cumplir el programa.
f) Dar seguimiento a los avances del programa, registrar sus resultados y entregar a la Empresa, al menos una vez al año, un informe escrito de resultados.
g) Verificar que las acciones cumplan su objeto y ajustar el diagnóstico y el programa cuando se requiera.

**2. Método de trabajo.** La Empresa proporciona en la plataforma la información, fotografías, documentos y estudios que se le soliciten. El Responsable Externo confirma esa información mediante una visita de confirmación al centro antes de firmar cada diagnóstico. Entre visitas, la Empresa informa los cambios en procesos, maquinaria, equipo, sustancias o personal y responde de la veracidad y suficiencia de lo que declara.

**3. Acceso, información y medios.** La Empresa da al Responsable Externo:
a) Acceso a todas las áreas del centro para identificar los peligros y la exposición de las personas trabajadoras, incluida la visita de confirmación.
b) La información de seguridad y salud de los procesos, puestos de trabajo y actividades que se desarrollan en el centro.
c) Los medios y facilidades para establecer las medidas de prevención de accidentes y enfermedades de trabajo.

[SI NOM030_MODALIDAD = Mixto]
**4. Enlace interno.** La Empresa designa a {{NOM030_ENLACE_NOMBRE}}, quien ocupa el puesto de {{NOM030_ENLACE_PUESTO}} (la Persona Trabajadora), como enlace interno de los servicios preventivos del centro. La Persona Trabajadora:
a) Coordina en el centro la ejecución de las acciones del programa con quienes sean responsables de cada una.
b) Activa los mecanismos de respuesta inmediata ante riesgos graves e inminentes.
c) Informa al Responsable Externo los cambios y los hechos relevantes del centro y lo acompaña en la visita de confirmación.

La Empresa capacita a la Persona Trabajadora en estas funciones. Las funciones se desempeñan dentro de la jornada de trabajo y no modifican su puesto, salario ni demás condiciones de trabajo. La Persona Trabajadora usa la información solo para estas funciones, con confidencialidad, y no accede a expedientes clínicos ni a resultados individuales de evaluaciones de salud o de factores de riesgo psicosocial. El nombramiento no le traslada las obligaciones de la Empresa y dura mientras preste servicios en el centro, salvo revocación o renuncia con aviso previo por escrito.
[FIN SI]

**[SI NOM030_MODALIDAD = Mixto]5[FIN SI][SI NOM030_MODALIDAD = Externo]4[FIN SI]. Lo que corresponde a la Empresa.** La Empresa conserva sus obligaciones en materia de seguridad y salud en el trabajo. Le corresponde en todo caso: ejecutar las acciones del programa por conducto de las personas o proveedores que designe; comunicar el diagnóstico y el programa a la comisión de seguridad e higiene y a las personas trabajadoras; capacitar a su personal; conservar la documentación, y exhibirla a la autoridad cuando lo solicite.

**[SI NOM030_MODALIDAD = Mixto]6[FIN SI][SI NOM030_MODALIDAD = Externo]5[FIN SI]. Exclusiones.** La designación no comprende los servicios preventivos de medicina del trabajo, los estudios, análisis o dictámenes que deban emitir laboratorios, unidades de verificación u otros terceros acreditados, ni la ejecución material de las acciones del programa.

**[SI NOM030_MODALIDAD = Mixto]7[FIN SI][SI NOM030_MODALIDAD = Externo]6[FIN SI]. Duración.** La designación dura mientras esté vigente el contrato de prestación de servicios. Al terminar, el Responsable Externo entrega a la Empresa el expediente del centro y la Empresa designa a quien lo sustituya.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________          ______________________________
{{REP_NOMBRE}}                                   {{NOM030_EXTERNO_TITULAR}}
Por {{PATRON_RAZON_SOCIAL}}                   Por {{NOM030_EXTERNO_RAZON_SOCIAL}}

[SI NOM030_MODALIDAD = Mixto]
______________________________
{{NOM030_ENLACE_NOMBRE}}
La Persona Trabajadora (enlace interno)
[FIN SI]

---

## Notas de redacción

1. **D-1 lo firma solo la Empresa.** Si la Empresa es persona física, firma ella misma y {{REP_NOMBRE}} se sustituye por su nombre (PATRON_TIPO_PERSONA = Física). Si la Empresa recibe apoyo externo pero conserva las funciones, se activa el punto 5. Así se distingue de la designación de un externo, que va en D-3.
2. **D-2 lleva la firma de la Persona Trabajadora**, porque añade funciones a su trabajo. El punto 4 deja claro que no cambian sus condiciones, así que no pasa por el módulo 5 de modificaciones. Si la Empresa quiere pagar una compensación por la designación, eso sí es una modificación y va por el módulo 5.
3. **D-3 es un documento único para las modalidades externa y mixta.** El enlace interno solo aparece en la mixta (decisión P7). La numeración de los puntos cambia con la modalidad. En la versión para programación, el motor de plantillas numera solo.
4. **Lo que no se imprime en D-3:** honorarios, límite de responsabilidad ni demás términos comerciales. Viven en el contrato AEXIS–cliente; la designación solo lo cita por su fecha.
5. **Los puntos de confidencialidad** de D-2 y del enlace en D-3 reflejan la decisión de separar el responsable de la NOM-030 del de la NOM-035: quien se designa aquí solo ve resultados agregados.

---

## Impacto en el sistema

Variables de plantilla. Todas salen de la configuración NOMs, nada se captura en Axia RH:

| Variable | Nivel | Tipo y validación | Origen | Usa |
|---|---|---|---|---|
| NOM030_FECHA_INICIO | Evento (NOM030_DESIGNACION) | Fecha; obligatoria | Captura al emitir | D-1, D-2, D-3 |
| NOM030_TITULAR_NOMBRE, NOM030_TITULAR_PUESTO | Derivadas | Texto | Del alta de la persona referida en NOM030_RESPONSABLE (TRAB_NOMBRE, PUESTO) | D-2 |
| NOM030_SUPLENTE_NOMBRE, NOM030_SUPLENTE_PUESTO | Derivadas | Texto; opcionales | Igual | D-2 |
| NOM030_EXTERNO_RAZON_SOCIAL, NOM030_EXTERNO_RFC | Derivadas | Texto | RESPONSABLES_NOMS (tipo AEXIS o Tercero externo) | D-1 (punto 5), D-3 |
| NOM030_EXTERNO_TITULAR, NOM030_EXTERNO_SUPLENTE | Derivadas | Texto; ambas obligatorias en D-3 | RESPONSABLES_NOMS (personas físicas del externo) | D-3 |
| NOM030_CONTRATO_FECHA | Configuración NOMs (centro) | Fecha; obligatoria con Externo o Mixto | Captura | D-3 |
| NOM030_ENLACE_NOMBRE, NOM030_ENLACE_PUESTO | Derivadas | Texto; obligatorias con Mixto | Del alta de la persona referida como interna en NOM030_RESPONSABLE | D-3 |
| NOM030_APOYO_EXTERNO | Configuración NOMs (centro) | Sí/No; solo con modalidad Patrón | Captura | D-1 |

Variables existentes que se usan sin cambios: CENTRO_NOMBRE, CENTRO_DOMICILIO, PATRON_RAZON_SOCIAL, REP_NOMBRE, PATRON_TIPO_PERSONA, LUGAR_FIRMA, FECHA_FIRMA.

Reglas:
- Al emitir la designación se crea NOM030_DESIGNACION y la fila N030-01 pasa a «Cumple» solo cuando el documento está firmado por todas las partes.
- La baja o el cambio de centro de la persona titular, suplente o enlace (encargo 2 a Axia RH) deja el centro «Sin responsable» y genera un nuevo documento.
- El fin del contrato con el externo (NOM030_CONTRATO_FECHA más su vigencia) genera la misma alerta.
- La renuncia o revocación del nombramiento (D-2, punto 7) se registra como evento y genera la alerta de sustitución.

Dependencia: el módulo de firma electrónica (FIR) debe admitir tres tipos de documento nuevos, con estas firmas: D-1, el representante; D-2, el representante y la Persona Trabajadora (y la suplente); D-3, el representante, el titular del externo y, en la modalidad mixta, la Persona Trabajadora. Como FIR es de Axia RH, se pide como encargo.
