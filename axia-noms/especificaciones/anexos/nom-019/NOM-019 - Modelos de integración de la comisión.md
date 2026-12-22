# NOM-019 — Modelos de integración de la comisión de seguridad e higiene

Conversación NOM-019 · 02/12/2026 · Ajustado el 18/12/2026 para la especificación v1.2 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: CSH-1 a CSH-3 aprobados por el usuario (02/12/2026, provisionales); los ajustes del 18/12/2026 aplican encargos del mapa; CSH-12 es nuevo y fue aprobado por el usuario el 18/12/2026 (provisional).

**Ajustes del 18/12/2026 (especificación v1.2):**
- CSH-1 B: fotografía de la colocación opcional (la frase de la constancia queda condicionada); envío de la convocatoria al personal que trabaja a distancia y su registro en la constancia (NOM-037, 5.14; fila N037-16); requisitos de la candidatura con el criterio de C27 y el de las instalaciones de clientes; participación por videollamada en la asamblea.
- CSH-2 A: asistencia por videollamada.
- CSH-3: el acuerdo PRIMERO ya no pide las funciones que motivan cada designación de la Empresa (corrida 2, sección 5); acuerdo SÉPTIMO con la facilidad del 5.14 de la NOM-037.
- CSH-12 nuevo: acta de hechos sobre la representación de las personas trabajadoras.

Cuatro modelos. Los tres primeros sustituyen la convocatoria, la constancia de publicación y el acta de integración del usuario (ver «NOM-019 - Depuración de los documentos del usuario»):

| Modelo | Documento | Fundamento | Evidencia que acredita |
|---|---|---|---|
| CSH-1 | Solicitud de designación: oficio al sindicato o convocatoria a las personas trabajadoras con su constancia de publicación | NOM-019, 5.3; RFSST 45, fr. III | 5.3 (el 12.3 pide evidencia documental de la solicitud) |
| CSH-2 | Acta de designación de la representación de las personas trabajadoras (por elección en asamblea o por firmas de conformidad) | 6.2 b), 7.2, 9.1; LFT 183, 509 | Validez de la representación obrera; mayoría del centro (P4) |
| CSH-3 | Acta de constitución, de actualización o de renovación de la comisión | 5.1, 5.2, 5.4, 5.7, 5.10, 7.1 a 7.4, 9.1, 9.2, 9.13; LFT 509, 510 | 5.1, 5.4 y 7 |
| CSH-12 | Acta de hechos sobre la representación de las personas trabajadoras | 5.1, 5.3, 7.2; LFT 183 | Documenta por qué no se pudo integrar la representación obrera; no acredita el 5.1 |

Reglas comunes:
- Un juego de documentos por comisión y por centro.
- CSH-1 es obligatorio antes de emitir CSH-3 cuando se integra o se sustituye a la representación obrera (P5).
- **CSH-2 solo existe sin sindicato.** Con sindicato, su lugar lo ocupa el oficio de designación del sindicato, que se adjunta a CSH-3.
- **La Empresa no interviene en la designación obrera** (decisión del usuario, 02/12/2026): convoca, da el lugar y entrega la relación de personas trabajadoras del centro. Las personas trabajadoras eligen su mesa, votan o firman, y levantan el acta.
- Sin cifras en los textos: el periodo de los nombramientos y los plazos viven en la tabla de plazos con vigencia, y el texto imprime fechas calculadas.
- Sin marca AEXIS ni Axia. Arial; PDF generado en el servidor. Firma electrónica simple (FES) o e.firma por el módulo de firma electrónica (FIR); papel como respaldo.

---

## CSH-1. Solicitud de designación de representantes

### Variante A — Con sindicato (SINDICATO = Sí)

**SOLICITUD DE DESIGNACIÓN DE REPRESENTANTES DE LAS PERSONAS TRABAJADORAS EN LA COMISIÓN DE SEGURIDAD E HIGIENE**

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

{{SINDICATO_NOMBRE}}
At'n: {{SINDICATO_REPRESENTANTE}}

{{PATRON_RAZON_SOCIAL}} (la Empresa), por conducto de {{REP_NOMBRE}}, con fundamento en el artículo 509 de la Ley Federal del Trabajo y en la Norma Oficial Mexicana NOM-019-STPS-2011, solicita a esa organización sindical que designe a los representantes de las personas trabajadoras en la comisión de seguridad e higiene del centro de trabajo {{CENTRO_NOMBRE}}, ubicado en {{CENTRO_DOMICILIO}}.

**1. Motivo.** [SI CSH_MOTIVO_SOLICITUD = Constitución]Constituir la comisión del centro.[FIN SI][SI CSH_MOTIVO_SOLICITUD = Renovación]Renovar los nombramientos de la comisión al concluir su periodo el {{CSH_PERIODO_FIN_ANTERIOR}}.[FIN SI][SI CSH_MOTIVO_SOLICITUD = Vacante]Cubrir la vacante de {{CSH_VACANTE_NOMBRE}} en la representación de las personas trabajadoras, por {{CSH_VACANTE_CAUSA}}.[FIN SI][SI CSH_MOTIVO_SOLICITUD = Cambio de tramo]Integrar la comisión con la estructura que corresponde al número actual de personas trabajadoras del centro.[FIN SI]

**2. Número de representantes.** Se solicita[SI CSH_MOTIVO_SOLICITUD = Vacante] la designación de una persona[FIN SI][SI NO CSH_MOTIVO_SOLICITUD = Vacante] la designación de {{CSH_REPRESENTANTES_POR_PARTE}} [SI CSH_REPRESENTANTES_POR_PARTE = 1]persona[FIN SI][SI CSH_REPRESENTANTES_POR_PARTE > 1]personas[FIN SI][FIN SI]. La Empresa designa igual número de representantes por su parte.

**3. Requisitos.** Las personas designadas deben:
a) Desempeñar sus labores directamente en el centro de trabajo.
b) No ocupar un puesto de confianza.
c) Preferentemente, tener conocimientos o experiencia en seguridad y salud en el trabajo.

[SI TRAMO019 = ≥15]
**4. Cargo.** Conforme a la norma, el cargo de [SI CSH_CARGO_OBRERO = Secretario]secretario[FIN SI][SI CSH_CARGO_OBRERO = Coordinador]coordinador[FIN SI] de la comisión corresponde en este periodo a la representación de las personas trabajadoras. Se solicita indicar qué persona lo ocupará; las demás serán vocales.
[FIN SI]

**[SI TRAMO019 = ≥15]5[FIN SI][SI TRAMO019 = <15]4[FIN SI]. Plazo y forma.** Se solicita comunicar la designación por escrito, con el nombre de cada persona, a más tardar el {{CSH_FECHA_LIMITE_DESIGNACION}}. La sesión de constitución se celebrará en la fecha que se acuerde con las personas designadas, con la presencia de un representante sindical.

Atentamente,

______________________________
{{REP_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

**Acuse de recibo**

Recibí el original el ____ de ______________ de ______.

______________________________
Nombre, cargo y firma
Por {{SINDICATO_NOMBRE}}

---

### Variante B — Sin sindicato (SINDICATO = No)

**CONVOCATORIA PARA LA DESIGNACIÓN DE LOS REPRESENTANTES DE LAS PERSONAS TRABAJADORAS EN LA COMISIÓN DE SEGURIDAD E HIGIENE**

Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}

{{PATRON_RAZON_SOCIAL}} (la Empresa), por conducto de {{REP_NOMBRE}}, con fundamento en el artículo 509 de la Ley Federal del Trabajo y en la Norma Oficial Mexicana NOM-019-STPS-2011, **convoca a todas las personas trabajadoras de este centro de trabajo** a designar a sus representantes en la comisión de seguridad e higiene.

**1. Para qué sirve la comisión.** La comisión se integra por igual número de representantes de las personas trabajadoras y de la Empresa. Investiga las causas de los accidentes y enfermedades de trabajo, propone medidas para prevenirlos y vigila que se cumplan. Sus integrantes realizan recorridos periódicos por el centro y reciben capacitación. Sus funciones se desempeñan dentro de la jornada de trabajo y sin costo para quienes la integran.

**2. Motivo.** [SI CSH_MOTIVO_SOLICITUD = Constitución]Constituir la comisión del centro.[FIN SI][SI CSH_MOTIVO_SOLICITUD = Renovación]Renovar los nombramientos de la comisión al concluir su periodo el {{CSH_PERIODO_FIN_ANTERIOR}}.[FIN SI][SI CSH_MOTIVO_SOLICITUD = Vacante]Cubrir una vacante en la representación de las personas trabajadoras.[FIN SI][SI CSH_MOTIVO_SOLICITUD = Cambio de tramo]Integrar la comisión con la estructura que corresponde al número actual de personas trabajadoras del centro.[FIN SI]

**3. Cuántas personas se designan.** [SI CSH_MOTIVO_SOLICITUD = Vacante]Una persona.[FIN SI][SI NO CSH_MOTIVO_SOLICITUD = Vacante]{{CSH_REPRESENTANTES_POR_PARTE}} [SI CSH_REPRESENTANTES_POR_PARTE = 1]persona[FIN SI][SI CSH_REPRESENTANTES_POR_PARTE > 1]personas[FIN SI].[FIN SI][SI TRAMO019 = ≥15] Entre ellas, la propia representación elegirá a quien ocupe el cargo de [SI CSH_CARGO_OBRERO = Secretario]secretario[FIN SI][SI CSH_CARGO_OBRERO = Coordinador]coordinador[FIN SI] de la comisión; las demás serán vocales.[FIN SI]

**4. Quién puede ser representante.** Cualquier persona trabajadora que:
a) Desempeñe sus labores directamente en este centro de trabajo.[SI CSH_PERSONAL_TELETRABAJO = Sí] Puede serlo quien realiza parte de su tiempo de trabajo en teletrabajo, pero no quien lo realiza todo en teletrabajo.[FIN SI][SI CSH_PERSONAL_INSTALACION = Sí] No puede serlo quien presta sus servicios en instalaciones de clientes.[FIN SI]
b) No ocupe un puesto de confianza.

Se recomienda que tenga conocimientos o experiencia en seguridad y salud en el trabajo. Todas las personas trabajadoras del centro, incluido el personal de confianza, pueden participar en la designación.[SI CSH_PERSONAL_TELETRABAJO = Sí o CSH_PERSONAL_INSTALACION = Sí] Las personas trabajadoras de este centro que trabajan a distancia, en teletrabajo o en instalaciones de clientes, reciben esta convocatoria por medios electrónicos y pueden participar en la designación[SI DESIGNACION_OBRERA = Elección][SI CSH_ASAMBLEA_ENLACE] por videollamada, en {{CSH_ASAMBLEA_ENLACE}}[FIN SI][FIN SI][SI DESIGNACION_OBRERA = Designación][SI CSH_PLATAFORMA = Sí] con su firma en la plataforma[FIN SI][FIN SI].[FIN SI]

**5. Registro de candidaturas.** Quien desee ser representante puede registrarse hasta el {{CSH_FECHA_CIERRE_CANDIDATURAS}}[SI CSH_PLATAFORMA = Sí] en la plataforma o[FIN SI] ante {{CSH_RECEPTOR_CANDIDATURAS}}. Las candidaturas registradas se publican en los mismos lugares que esta convocatoria. La Empresa solo verifica los requisitos del punto 4.

[SI DESIGNACION_OBRERA = Elección]
**6. Asamblea.** La designación se hará por elección en asamblea de las personas trabajadoras:
- Fecha: {{CSH_ASAMBLEA_FECHA}}.
- Hora: {{CSH_ASAMBLEA_HORA}}.
- Lugar: {{CSH_ASAMBLEA_LUGAR}}.
[SI CSH_ASAMBLEA_POR_TURNO = Sí]
- La asamblea se celebrará en una sesión por turno, en el horario de cada uno: {{CSH_ASAMBLEA_SESIONES}}. Los votos de todas las sesiones se suman.
[FIN SI]

La asamblea se celebra dentro de la jornada de trabajo. Se instala con la asistencia de más de la mitad de las personas trabajadoras del centro.[SI CSH_ASAMBLEA_ENLACE] Quien asiste por videollamada cuenta como presente.[FIN SI] Las personas asistentes eligen a quienes dirigen la asamblea y cuentan los votos. La Empresa proporciona el lugar y la relación de las personas trabajadoras del centro para verificar la asistencia, y no participa en la votación.
[FIN SI]

[SI DESIGNACION_OBRERA = Designación]
**6. Designación por firmas.** Del {{CSH_FIRMAS_INICIO}} al {{CSH_FIRMAS_FIN}}, cada persona trabajadora puede firmar[SI CSH_PLATAFORMA = Sí], en la plataforma o en papel,[FIN SI] su conformidad con la designación de las personas registradas. Quedan designadas las personas que reúnan la firma de más de la mitad de las personas trabajadoras del centro. Las hojas de firmas las resguarda la propia representación y se adjuntan al acta de designación.
[FIN SI]

**7. Resultado.** El resultado se hará constar en un acta firmada por quienes dirigieron la asamblea o reunieron las firmas, y por las personas designadas. Se publicará en los mismos lugares que esta convocatoria.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________
{{REP_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

---

**CONSTANCIA DE PUBLICACIÓN**

Hacemos constar que esta convocatoria se publicó el {{CSH_FECHA_PUBLICACION}} en {{LUGARES_PUBLICACION}}[SI CSH_PLATAFORMA = Sí] y en la plataforma, donde la pudieron consultar todas las personas trabajadoras del centro[FIN SI], y que permaneció publicada hasta el {{CSH_FECHA_RETIRO}}.[SI CSH_PUB_DISTANCIA_MEDIO] El {{CSH_PUB_DISTANCIA_FECHA}} se envió [SI CSH_PUB_DISTANCIA_MEDIO = Portal]al portal[FIN SI][SI CSH_PUB_DISTANCIA_MEDIO = Correo]por correo electrónico[FIN SI][SI CSH_PUB_DISTANCIA_MEDIO = Portal y correo]al portal y por correo electrónico[FIN SI] de las personas trabajadoras del centro que trabajan a distancia.[FIN SI][SI CSH_FOTO_PUBLICACION] Se adjunta fotografía de su colocación.[FIN SI]

______________________________          ______________________________          ______________________________
{{CSH_PUBLICA_NOMBRE}}                        {{CSH_TESTIGO1_NOMBRE}}                         {{CSH_TESTIGO2_NOMBRE}}
Publicó, por la Empresa                       Testigo                                         Testigo

---

## CSH-2. Acta de designación de la representación de las personas trabajadoras

Solo sin sindicato. Lo levantan y firman las personas trabajadoras; la plataforma lo arma con los datos que capturan y lo resguarda.

### Variante A — Elección en asamblea (DESIGNACION_OBRERA = Elección)

**ACTA DE ASAMBLEA DE LAS PERSONAS TRABAJADORAS PARA DESIGNAR A SUS REPRESENTANTES EN LA COMISIÓN DE SEGURIDAD E HIGIENE**

Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}
Empresa: {{PATRON_RAZON_SOCIAL}}

En {{CSH_ASAMBLEA_LUGAR}}, el {{CSH_ASAMBLEA_FECHA}}, a las {{CSH_ASAMBLEA_HORA}} horas, se reunieron las personas trabajadoras del centro de trabajo, en atención a la convocatoria publicada el {{CSH_FECHA_PUBLICACION}}, para designar a sus representantes en la comisión de seguridad e higiene.[SI CSH_ASAMBLEA_POR_TURNO = Sí] La asamblea se celebró en una sesión por turno, como se detalla en el Anexo 1.[FIN SI][SI CSH_ASAMBLEA_REMOTOS > 0] {{CSH_ASAMBLEA_REMOTOS}} personas asistieron por videollamada y firmaron la lista en la plataforma.[FIN SI]

**1. Mesa.** Las personas asistentes eligieron para dirigir la asamblea a {{CSH_MESA_PRESIDENCIA}}, como presidente, y a {{CSH_MESA_SECRETARIA}}, como secretario, y para contar los votos a {{CSH_MESA_ESCRUTADORES}}.

**2. Asistencia.** Según la relación de personas trabajadoras proporcionada por la Empresa, el centro tiene {{CSH_PLANTILLA_FECHA}} personas trabajadoras. Asistieron {{CSH_PRESENTES}}, cuyos nombres y firmas constan en la lista del Anexo 1. [SI CSH_MAYORIA = Sí]Al estar presente más de la mitad, la presidencia declaró instalada la asamblea.[FIN SI][SI CSH_MAYORIA = No]La asistencia no alcanzó más de la mitad de las personas trabajadoras del centro. Las personas presentes acordaron continuar con la asamblea.[FIN SI]

**3. Candidaturas.** Se registraron las siguientes candidaturas, que cumplen los requisitos de la convocatoria:

| Persona | Puesto | Área | Turno |
|---|---|---|---|
| {{CSH_CAND_NOMBRE}} | {{CSH_CAND_PUESTO}} | {{CSH_CAND_AREA}} | {{CSH_CAND_TURNO}} |

**4. Votación.** Cada persona asistente emitió su voto. El escrutinio dio el siguiente resultado:

| Persona | Votos |
|---|---|
| {{CSH_CAND_NOMBRE}} | {{CSH_CAND_VOTOS}} |

Votos nulos: {{CSH_VOTOS_NULOS}}. Total de votos: {{CSH_VOTOS_TOTAL}}.

**5. Designación.** Quedan designadas como representantes de las personas trabajadoras en la comisión de seguridad e higiene, por haber obtenido más votos, las personas siguientes:

| Persona | Puesto | Área | Turno |
|---|---|---|---|
| {{CSH_ELECTO_NOMBRE}} | {{CSH_ELECTO_PUESTO}} | {{CSH_ELECTO_AREA}} | {{CSH_ELECTO_TURNO}} |

[SI TRAMO019 = ≥15]
**6. Cargo.** Las personas designadas eligieron entre ellas a {{CSH_CARGO_OBRERO_NOMBRE}} para ocupar el cargo de [SI CSH_CARGO_OBRERO = Secretario]secretario[FIN SI][SI CSH_CARGO_OBRERO = Coordinador]coordinador[FIN SI] de la comisión. Las demás serán vocales.
[FIN SI]

**[SI TRAMO019 = ≥15]7[FIN SI][SI TRAMO019 = <15]6[FIN SI]. Aceptación.** Cada persona designada acepta el cargo y declara que desempeña sus labores directamente en este centro de trabajo y que no ocupa un puesto de confianza.

**[SI TRAMO019 = ≥15]8[FIN SI][SI TRAMO019 = <15]7[FIN SI]. Desarrollo.** La votación se desarrolló sin intervención de la Empresa, cuya participación se limitó a proporcionar el lugar y la relación de personas trabajadoras del centro.

Se cerró la asamblea a las {{CSH_ASAMBLEA_HORA_CIERRE}} horas del mismo día.

______________________________          ______________________________
{{CSH_MESA_PRESIDENCIA}}                       {{CSH_MESA_SECRETARIA}}
Presidente de la asamblea                      Secretario de la asamblea

______________________________
{{CSH_MESA_ESCRUTADORES}}
Escrutador

**Personas designadas**

______________________________
{{CSH_ELECTO_NOMBRE}}

Anexo 1. Lista de asistencia firmada[SI CSH_ASAMBLEA_POR_TURNO = Sí], por sesión[FIN SI].

---

### Variante B — Designación por firmas (DESIGNACION_OBRERA = Designación)

**ACTA DE DESIGNACIÓN DE LOS REPRESENTANTES DE LAS PERSONAS TRABAJADORAS EN LA COMISIÓN DE SEGURIDAD E HIGIENE**

Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}
Empresa: {{PATRON_RAZON_SOCIAL}}

Las personas trabajadoras del centro de trabajo, en atención a la convocatoria publicada el {{CSH_FECHA_PUBLICACION}}, hacen constar lo siguiente:

**1. Firmas reunidas.** Del {{CSH_FIRMAS_INICIO}} al {{CSH_FIRMAS_FIN}} se reunieron las firmas de conformidad que constan en el Anexo 1. Según la relación de personas trabajadoras proporcionada por la Empresa, el centro tiene {{CSH_PLANTILLA_FECHA}} personas trabajadoras.

**2. Designación.** Quedan designadas como representantes de las personas trabajadoras en la comisión de seguridad e higiene las personas siguientes, con el número de firmas de conformidad que se indica:

| Persona | Puesto | Área | Turno | Firmas |
|---|---|---|---|---|
| {{CSH_ELECTO_NOMBRE}} | {{CSH_ELECTO_PUESTO}} | {{CSH_ELECTO_AREA}} | {{CSH_ELECTO_TURNO}} | {{CSH_ELECTO_FIRMAS}} |

[SI TRAMO019 = ≥15]
**3. Cargo.** Las personas designadas eligieron entre ellas a {{CSH_CARGO_OBRERO_NOMBRE}} para ocupar el cargo de [SI CSH_CARGO_OBRERO = Secretario]secretario[FIN SI][SI CSH_CARGO_OBRERO = Coordinador]coordinador[FIN SI] de la comisión. Las demás serán vocales.
[FIN SI]

**[SI TRAMO019 = ≥15]4[FIN SI][SI TRAMO019 = <15]3[FIN SI]. Aceptación.** Cada persona designada acepta el cargo y declara que desempeña sus labores directamente en este centro de trabajo y que no ocupa un puesto de confianza.

**[SI TRAMO019 = ≥15]5[FIN SI][SI TRAMO019 = <15]4[FIN SI]. Desarrollo.** Las firmas se reunieron sin intervención de la Empresa, cuya participación se limitó a proporcionar la relación de personas trabajadoras del centro.

{{CSH_ACTA_LUGAR}}, a {{CSH_ACTA_FECHA}}.

**Personas designadas**

______________________________
{{CSH_ELECTO_NOMBRE}}

**Quienes reunieron las firmas**

______________________________
{{CSH_RECABA_NOMBRE}}

Anexo 1. Hojas de firmas de conformidad.

---

## CSH-3. Acta de constitución, actualización o renovación de la comisión

**ACTA DE [SI CSH_TIPO_ACTA = Constitución]CONSTITUCIÓN[FIN SI][SI CSH_TIPO_ACTA = Actualización]ACTUALIZACIÓN DE LA INTEGRACIÓN[FIN SI][SI CSH_TIPO_ACTA = Renovación]RENOVACIÓN[FIN SI] DE LA COMISIÓN DE SEGURIDAD E HIGIENE**

**Datos del centro de trabajo**

| Dato | |
|---|---|
| Nombre, denominación o razón social | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Domicilio | {{CENTRO_DOMICILIO}}, {{CENTRO_MUNICIPIO_ESTADO}} |
| Registro Federal de Contribuyentes | {{PATRON_RFC}} |
| Registro patronal (IMSS) | {{CENTRO_REGISTRO_PATRONAL}} |
| Rama industrial o actividad económica | {{PATRON_ACTIVIDAD}} |
| Fecha de inicio de actividades | {{CENTRO_FECHA_INICIO_OPERACIONES}} |
| Número de personas trabajadoras | {{CSH_PLANTILLA_FECHA}} |
| Número de turnos | {{CENTRO_NUM_TURNOS}} |

**Datos de la comisión**

| Dato | |
|---|---|
| Fecha de integración | {{CSH_ACTA_FECHA}} |
| Periodo de los nombramientos | Del {{CSH_PERIODO_INICIO}} al {{CSH_PERIODO_FIN}} |
[SI CSH_TIPO_ACTA = Actualización]| Acta que se actualiza | {{CSH_ACTA_ANTERIOR_FECHA}} |[FIN SI]

En {{CSH_ACTA_LUGAR}}, el {{CSH_ACTA_FECHA}}, se reunieron en sesión las personas designadas por la Empresa y por las personas trabajadoras[SI SINDICATO = Sí], con la presencia de {{SINDICATO_REPRESENTANTE}}, en representación de {{SINDICATO_NOMBRE}}[FIN SI], para [SI CSH_TIPO_ACTA = Constitución]constituir[FIN SI][SI CSH_TIPO_ACTA = Actualización]actualizar la integración de[FIN SI][SI CSH_TIPO_ACTA = Renovación]renovar[FIN SI] la comisión de seguridad e higiene del centro de trabajo, conforme al artículo 509 de la Ley Federal del Trabajo y a la Norma Oficial Mexicana NOM-019-STPS-2011.

**Antecedentes**

1. El {{CSH_SOLICITUD_FECHA}}, la Empresa solicitó [SI SINDICATO = Sí]al sindicato[FIN SI][SI SINDICATO = No]a las personas trabajadoras, mediante convocatoria,[FIN SI] la designación de sus representantes.
2. [SI SINDICATO = Sí]Por oficio del {{CSH_DESIGNACION_FECHA}}, que se adjunta, el sindicato designó a sus representantes.[FIN SI][SI SINDICATO = No]Según el acta del {{CSH_DESIGNACION_FECHA}}, que se adjunta, las personas trabajadoras designaron a sus representantes[SI DESIGNACION_OBRERA = Elección] por elección en asamblea[FIN SI][SI DESIGNACION_OBRERA = Designación] por firmas de conformidad[FIN SI].[FIN SI]
[SI CSH_TIPO_ACTA = Actualización]
3. La integración se actualiza por: {{CSH_MOTIVO_ACTUALIZACION}}.
[FIN SI]

**Acuerdos**

**PRIMERO. Representación de la Empresa.** La Empresa, por conducto de {{REP_NOMBRE}}, designa como sus representantes, con base en las funciones por desempeñar en la comisión que se describen en el acuerdo TERCERO, a las personas siguientes:

| Persona | Puesto | Área | Turno | Cargo en la comisión |
|---|---|---|---|---|
| {{CSH_EMP_NOMBRE}} | {{CSH_EMP_PUESTO}} | {{CSH_EMP_AREA}} | {{CSH_EMP_TURNO}} | [SI TRAMO019 = ≥15]{{CSH_EMP_CARGO}}[FIN SI][SI TRAMO019 = <15]Integrante[FIN SI] |

**SEGUNDO. Representación de las personas trabajadoras.** Integran la representación de las personas trabajadoras las personas designadas conforme a los antecedentes:

| Persona | Puesto | Área | Turno |
|---|---|---|---|
| {{CSH_TRAB_NOMBRE}} | {{CSH_TRAB_PUESTO}} | {{CSH_TRAB_AREA}} | {{CSH_TRAB_TURNO}} |

[SI TRAMO019 = ≥15]
**TERCERO. Cargos.** La comisión queda integrada así:

| Cargo | Persona | Representación |
|---|---|---|
| Coordinador | {{CSH_COORDINADOR_NOMBRE}} | {{CSH_COORDINADOR_REPRESENTACION}} |
| Secretario | {{CSH_SECRETARIO_NOMBRE}} | {{CSH_SECRETARIO_REPRESENTACION}} |
| Vocal | {{CSH_VOCAL_NOMBRE}} | {{CSH_VOCAL_REPRESENTACION}} |

El coordinador preside la comisión, integra el programa anual de recorridos y el de capacitación, coordina las investigaciones y entrega las actas a la Empresa. El secretario convoca a las reuniones y recorridos, elabora las actas con el coordinador, recaba las firmas y custodia el expediente. Los vocales participan en los recorridos, las investigaciones y el seguimiento de las medidas. En la ausencia temporal del coordinador o del secretario, lo suple un vocal de su misma representación.
[FIN SI]
[SI TRAMO019 = <15]
**TERCERO. Funciones.** La comisión se integra por una persona de cada representación. La representación de la Empresa integra el programa anual de recorridos y el de capacitación y entrega las actas a la Empresa. La representación de las personas trabajadoras convoca a los recorridos, recaba las firmas y custodia el expediente. Ambas participan en los recorridos, las investigaciones y el seguimiento de las medidas.
[FIN SI]

**CUARTO. Objeto de la comisión.** La comisión investiga las causas de los accidentes y enfermedades de trabajo, propone medidas para prevenirlos y vigila que se cumplan. Para ello realiza los recorridos de verificación de su programa anual y los extraordinarios que procedan. Sus recomendaciones se acuerdan por consenso y se entregan a la Empresa, que las atiende y les da seguimiento. La comisión no sustituye a la Empresa en sus obligaciones de seguridad y salud en el trabajo.

**QUINTO. Periodo y renovación.** Los nombramientos concluyen el {{CSH_PERIODO_FIN}}. Al renovarse, los cargos de coordinador y secretario se alternan entre las dos representaciones. Quien se incorpore por sustitución concluye el periodo en curso.

**SEXTO. Sustitución.** Cualquier integrante puede ser sustituido a petición de quien lo designó, o cuando no cumpla las actividades de la comisión, falte sin justificación a más de dos verificaciones consecutivas programadas o deje de laborar en el centro. Un integrante de la representación de las personas trabajadoras también es sustituido si pasa a ocupar un puesto de confianza. La sustitución la solicita el coordinador, previo acuerdo de la comisión, o la parte que designó a la persona. La nueva designación se hace por el mismo procedimiento y consta en un acta de actualización.

**SÉPTIMO. Facilidades.** La Empresa da a las personas integrantes:
a) Tiempo para desempeñar sus funciones dentro de la jornada de trabajo, sin descuento de salario.
b) Acceso a las áreas del centro para los recorridos de verificación.
c) El diagnóstico de seguridad y salud en el trabajo del centro y la información que requieran para investigar los accidentes y enfermedades de trabajo.
d) Equipo y conexión para usar la plataforma en la que opera la comisión y las herramientas informáticas de la autoridad del trabajo.
[SI CSH_INT_TELETRABAJO = Sí]
e) A las personas integrantes que realizan parte de su tiempo de trabajo en teletrabajo, la posibilidad de participar por videollamada en las sesiones de la comisión. Los recorridos de verificación se realizan en el centro, dentro de su jornada.
[FIN SI]

**OCTAVO. Operación en la plataforma.** La comisión programa sus recorridos, levanta sus actas, realiza sus investigaciones y recibe su capacitación en la plataforma de la Empresa. Las personas integrantes firman los documentos de la comisión por medios electrónicos o, si así lo prefieren, en papel. El expediente de la comisión se conserva en la plataforma, con acceso del secretario[SI TRAMO019 = <15] o de la representación de las personas trabajadoras[FIN SI].

**NOVENO. Capacitación.** Cada persona integrante recibe un curso de inducción al incorporarse a la comisión y la capacitación anual que establezca el programa de capacitación de la comisión.

**DÉCIMO. Confidencialidad y reportes de otra naturaleza.** Las personas integrantes tratan con confidencialidad la información personal a la que accedan. Si una persona trabajadora les reporta actos de violencia laboral, prácticas contrarias a un entorno organizacional favorable o un acontecimiento traumático severo, lo canalizan sin demora al mecanismo que la Empresa tiene establecido para ese efecto, sin investigarlo ni conservar su contenido.

**DÉCIMO PRIMERO. Garantía.** La participación en la comisión, las opiniones expresadas y las propuestas formuladas en ella no serán motivo de represalia, sanción ni trato diferenciado.

[SI CSH_ASESOR_EXTERNO = Sí]
**DÉCIMO SEGUNDO. Asesoría.** {{CSH_ASESOR_RAZON_SOCIAL}} asesora a la comisión a solicitud de la Empresa. Puede asistir a las sesiones y recorridos, sin voto ni firma en los acuerdos de la comisión.
[FIN SI]

Se cierra la sesión el mismo día. Firman las personas integrantes de la comisión, quien designa por la Empresa[SI SINDICATO = Sí] y el representante del sindicato[FIN SI].

**Designa por la Empresa (acuerdos PRIMERO, SÉPTIMO y DÉCIMO PRIMERO)**

______________________________
{{REP_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

**Representación de la Empresa**

______________________________
{{CSH_EMP_NOMBRE}}
[SI TRAMO019 = ≥15]{{CSH_EMP_CARGO}}[FIN SI]

**Representación de las personas trabajadoras**

______________________________
{{CSH_TRAB_NOMBRE}}
[SI TRAMO019 = ≥15]{{CSH_TRAB_CARGO}}[FIN SI]

[SI SINDICATO = Sí]
______________________________
{{SINDICATO_REPRESENTANTE}}
Por {{SINDICATO_NOMBRE}}
[FIN SI]

Anexos: [SI SINDICATO = Sí]oficio de designación del sindicato[FIN SI][SI SINDICATO = No]acta de designación de las personas trabajadoras[FIN SI].

---

## CSH-12. Acta de hechos sobre la representación de las personas trabajadoras

(Nuevo, 18/12/2026; aprobado por el usuario el mismo día, provisional.) Se emite solo en los casos de la especificación v1.2, 5.9, y el sistema solo ofrece el motivo que se cumple con los datos. No sustituye a la comisión ni acredita el 5.1.

**ACTA DE HECHOS SOBRE LA REPRESENTACIÓN DE LAS PERSONAS TRABAJADORAS EN LA COMISIÓN DE SEGURIDAD E HIGIENE**

| Dato | |
|---|---|
| Nombre, denominación o razón social | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo | {{CENTRO_NOMBRE}} |
| Domicilio | {{CENTRO_DOMICILIO}}, {{CENTRO_MUNICIPIO_ESTADO}} |
| Número de personas trabajadoras | {{CSH_PLANTILLA_FECHA}} |

En {{CSH_HECHOS_LUGAR}}, el {{CSH_HECHOS_FECHA}}, {{REP_NOMBRE}}, en representación de la Empresa, ante las personas que firman como testigos, hace constar los hechos siguientes:

**1. Hechos.**

[SI CSH_HECHOS_MOTIVO = Convocatoria sin resultado]
La Empresa convocó a las personas trabajadoras del centro de trabajo a designar a sus representantes en la comisión de seguridad e higiene, mediante convocatoria del {{CSH_SOLICITUD_FECHA}}, publicada del {{CSH_FECHA_PUBLICACION}} al {{CSH_FECHA_RETIRO}}, que se adjunta con su constancia de publicación. [SI CSH_HECHOS_CAUSA = Sin candidaturas]Al cierre de candidaturas, el {{CSH_FECHA_CIERRE_CANDIDATURAS}}, ninguna persona se registró como candidata.[FIN SI][SI CSH_HECHOS_CAUSA = Sin asistencia a la asamblea]El {{CSH_ASAMBLEA_FECHA}}, a la hora y en el lugar señalados en la convocatoria, no se presentó ninguna persona trabajadora a la asamblea.[FIN SI][SI CSH_HECHOS_CAUSA = Sin mayoría de firmas]Al terminar el periodo de firmas, el {{CSH_FIRMAS_FIN}}, ninguna de las personas registradas reunió la firma de más de la mitad de las personas trabajadoras del centro.[FIN SI]
[FIN SI]

[SI CSH_HECHOS_MOTIVO = Solo personal de confianza]
A esta fecha, todas las personas trabajadoras del centro de trabajo ocupan puestos de confianza, según la relación que se adjunta. Conforme al artículo 183 de la Ley Federal del Trabajo, no pueden ser representantes de las personas trabajadoras en la comisión.
[FIN SI]

[SI CSH_HECHOS_MOTIVO = Nadie trabaja en el centro]
A esta fecha, ninguna de las personas trabajadoras adscritas al centro de trabajo desempeña sus labores en sus instalaciones: [SI CSH_HECHOS_TELETRABAJO_NUM > 0]{{CSH_HECHOS_TELETRABAJO_NUM}} realizan todo su tiempo de trabajo en teletrabajo[FIN SI][SI CSH_HECHOS_TELETRABAJO_NUM > 0 y CSH_HECHOS_INSTALACION_NUM > 0] y [FIN SI][SI CSH_HECHOS_INSTALACION_NUM > 0]{{CSH_HECHOS_INSTALACION_NUM}} prestan sus servicios en instalaciones de clientes[FIN SI], según la relación que se adjunta. Conforme al numeral 7.2 de la Norma Oficial Mexicana NOM-019-STPS-2011, la representación de las personas trabajadoras se integra con personas que laboran en el centro de trabajo, por lo que no hay quien pueda integrarla.
[FIN SI]

**2. Efectos.** La Empresa deja constancia de estos hechos. Esta acta no sustituye la integración de la comisión de seguridad e higiene. La Empresa volverá a convocar a la designación [SI CSH_HECHOS_MOTIVO = Convocatoria sin resultado]mediante una nueva convocatoria[FIN SI][SI NO CSH_HECHOS_MOTIVO = Convocatoria sin resultado]en cuanto en el centro haya personas trabajadoras que puedan ser representantes[FIN SI].

{{CSH_HECHOS_LUGAR}}, a {{CSH_HECHOS_FECHA}}.

______________________________
{{REP_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

______________________________          ______________________________
{{CSH_HECHOS_TESTIGO1_NOMBRE}}                  {{CSH_HECHOS_TESTIGO2_NOMBRE}}
Testigo                                         Testigo

Anexos: [SI CSH_HECHOS_MOTIVO = Convocatoria sin resultado]convocatoria con su constancia de publicación[SI CSH_HECHOS_CAUSA = Sin mayoría de firmas] y acta de quienes reunieron las firmas[FIN SI][FIN SI][SI NO CSH_HECHOS_MOTIVO = Convocatoria sin resultado]relación de las personas trabajadoras del centro, con nombre, puesto y [SI CSH_HECHOS_MOTIVO = Solo personal de confianza]clasificación[FIN SI][SI CSH_HECHOS_MOTIVO = Nadie trabaja en el centro]lugar donde trabajan (teletrabajo o instalación de cliente, sin domicilios)[FIN SI][FIN SI].

---

## Notas de redacción

1. **La Empresa no firma CSH-2.** Es un acto de las personas trabajadoras, y que no lo firme la Empresa refuerza que no intervino (decisión del usuario, 02/12/2026). La plataforma lo arma y lo resguarda, pero lo firman la mesa, quienes reunieron las firmas y las personas designadas.
2. **«Sin mayoría acreditada» no se imprime** (P4). La variante A deja constancia objetiva de los números (plantilla y asistencia); la marca y la alerta viven en el sistema (CSH_MAYORIA = No). Con la variante B, el sistema solo permite registrar como designadas a las personas que superan la mitad de firmas. Si nadie la supera, no hay designación y se emite una nueva convocatoria.
3. **Personal de confianza.** Puede votar o firmar, pero no ser candidato (RIT, art. 41; LFT 183). La plataforma filtra las candidaturas con CLASIFICACION y el lugar de prestación.
4. **Representación patronal.** La designa la Empresa en el acuerdo PRIMERO (5.2; P5). Las «funciones por desempeñar» del 5.2 son las de la comisión, que describe el acuerdo TERCERO, así que la Empresa no escribe una justificación: elige a sus representantes y, con 15 o más personas, su cargo (corrida 2, sección 5; ajuste del 18/12/2026). No hay documento aparte ni votación.
5. **Cargo obrero alterno.** CSH_CARGO_OBRERO vale «Secretario» en el primer periodo y se alterna en cada renovación (9.1; P2). La plataforma lo calcula con CSH_PERIODO_NUM.
6. **Fechas en lugar de plazos.** El texto nunca dice «dos años», «30 días» ni «15 días»: imprime CSH_PERIODO_FIN, CSH_FECHA_LIMITE_DESIGNACION y las fechas de publicación, calculadas con la tabla de plazos y con CSH_DIAS_PUBLICACION_CONVOCATORIA.
7. **Fundamento.** Solo LFT 509 y NOM-019-STPS-2011. Se eliminaron la Constitución y el art. 343-D de los documentos anteriores (depuración, G1 y G2).
8. **El acuerdo DÉCIMO** cumple P10 sin nombrar la NOM-035 ni el mecanismo por su nombre comercial; el sistema dirige la canalización a COMPLIANCE_MEDIO_QUEJAS o al responsable de la NOM-035.
9. **Acta de actualización.** Usa el mismo modelo, con CSH_TIPO_ACTA = Actualización. Las tablas muestran la integración completa vigente, no solo a la persona que entra, para que cada acta sea autosuficiente ante la inspección (7.4).
10. **CENTRO_FECHA_INICIO_OPERACIONES y CENTRO_NUM_TURNOS** dependen de encargos a Axia RH. Mientras no existan, se capturan en la configuración NOMs del centro.
11. **Fotografía de la publicación (18/12/2026).** La NOM-019 no la exige: la publicación se acredita con la constancia firmada por quien publicó y dos testigos. La fotografía es recomendable porque refuerza la prueba; por eso la frase solo se imprime si se subió.
12. **Personal a distancia (18/12/2026).** El 5.14 de la NOM-037 pide facilitar que las personas en teletrabajo participen en las comisiones; el usuario decidió (C27) que pueden ser representantes si no trabajan todo su tiempo en teletrabajo, y que las facilidades son la videollamada y el tiempo dentro de la jornada. El personal que presta servicios en instalaciones de clientes pertenece a la comisión de su centro de adscripción (N3.1): participa en la designación, pero no puede ser representante porque no labora en el centro (7.2). El usuario aprobó esta última regla el 18/12/2026 (provisional).

---

## Impacto en el sistema

| Variable | Nivel | Tipo y validación | Usa |
|---|---|---|---|
| CSH_MOTIVO_SOLICITUD | Evento (CSH_SOLICITUD) | Constitución / Renovación / Vacante / Cambio de tramo | CSH-1 |
| CSH_VACANTE_NOMBRE, CSH_VACANTE_CAUSA | Evento (CSH_SOLICITUD) | Texto; obligatorias con Vacante | CSH-1 A |
| CSH_PERIODO_FIN_ANTERIOR | Derivada | Fecha del acta vigente | CSH-1 |
| CSH_FECHA_LIMITE_DESIGNACION | Evento (CSH_SOLICITUD) | Fecha; posterior a la emisión | CSH-1 A |
| CSH_CARGO_OBRERO | Sistema | Secretario / Coordinador, según CSH_PERIODO_NUM | CSH-1, CSH-2 |
| CSH_PERIODO_NUM, CSH_PERIODO_INICIO, CSH_PERIODO_FIN | Sistema (por comisión) | Entero y fechas; fin calculado con la tabla de plazos | CSH-3, alertas de P2 |
| CSH_PLATAFORMA | Configuración NOMs (centro) | Sí/No; Sí por omisión | CSH-1, CSH-3 |
| CSH_FECHA_CIERRE_CANDIDATURAS, CSH_RECEPTOR_CANDIDATURAS | Evento (CSH_SOLICITUD) | Fecha; texto (área o persona que recibe) | CSH-1 B |
| CSH_ASAMBLEA_FECHA, CSH_ASAMBLEA_HORA, CSH_ASAMBLEA_LUGAR, CSH_ASAMBLEA_HORA_CIERRE | Evento | Fecha, hora, texto; la fecha no puede ser anterior a CSH_FECHA_PUBLICACION más CSH_DIAS_PUBLICACION_CONVOCATORIA | CSH-1 B, CSH-2 A |
| CSH_ASAMBLEA_POR_TURNO, CSH_ASAMBLEA_SESIONES | Evento | Sí/No (solo con CENTRO_NUM_TURNOS > 1); tabla de sesiones | CSH-1 B, CSH-2 A |
| CSH_FIRMAS_INICIO, CSH_FIRMAS_FIN | Evento | Fechas | CSH-1 B, CSH-2 B |
| CSH_FECHA_PUBLICACION, CSH_FECHA_RETIRO, CSH_PUBLICA_NOMBRE, CSH_TESTIGO1_NOMBRE, CSH_TESTIGO2_NOMBRE | Evento | Fechas y texto; validaciones de fechas de la especificación v1.2, 5.1.7 | Constancia de publicación |
| CSH_FOTO_PUBLICACION (18/12/2026) | Evento | Archivo opcional; si falta, aviso en ámbar sin bloqueo | Constancia de publicación (frase condicionada) |
| CSH_PUB_DISTANCIA_MEDIO, CSH_PUB_DISTANCIA_FECHA (18/12/2026) | Evento | Portal / Correo / Portal y correo; fecha no posterior a CSH_FECHA_CIERRE_CANDIDATURAS. Obligatorias si CSH_PERSONAL_TELETRABAJO o CSH_PERSONAL_INSTALACION = Sí. Con «Portal», la fecha la pone el sistema | Constancia de publicación; fila N037-16 de la NOM-037 |
| CSH_PERSONAL_TELETRABAJO, CSH_PERSONAL_INSTALACION (18/12/2026) | Derivadas (centro) | Sí si alguna persona de CSH_PLANTILLA_CENTRO tiene TELETRABAJO_ACTIVO = Sí / trabaja en una instalación de cliente (LUGAR_TIPO) | CSH-1 B |
| CSH_ASAMBLEA_ENLACE (18/12/2026) | Evento | Texto o enlace; opcional | CSH-1 B |
| CSH_ASAMBLEA_REMOTOS (18/12/2026) | Evento | Entero; personas que asistieron por videollamada; se suman a CSH_PRESENTES | CSH-2 A |
| CSH_PLANTILLA_FECHA | Derivada | CSH_PLANTILLA_CENTRO (especificación v1.2, sección 1) a la fecha de la asamblea, del cierre de firmas o del acta | CSH-2, CSH-3, CSH-12 |
| CSH_MESA_PRESIDENCIA, CSH_MESA_SECRETARIA, CSH_MESA_ESCRUTADORES | Evento (CSH_DESIGNACION) | Texto; los captura la mesa | CSH-2 A |
| CSH_PRESENTES | Evento | Entero; igual al número de firmas del Anexo 1 | CSH-2 A |
| CSH_MAYORIA | Sistema | Sí si CSH_PRESENTES (A) o las firmas de cada persona designada (B) superan la mitad de CSH_PLANTILLA_FECHA | Marca y alerta de P4 (no se imprime en B) |
| CSH_CAND_* (NOMBRE, PUESTO, AREA, TURNO, VOTOS), CSH_VOTOS_NULOS, CSH_VOTOS_TOTAL | Evento (filas) | Candidaturas validadas: lugar de prestación titular en el centro, CLASIFICACION = Base y PORC_TIEMPO_DOMICILIO < 100 (especificación v1.2, 5.1.4) | CSH-2 A |
| CSH_ELECTO_* (NOMBRE, PUESTO, AREA, TURNO, FIRMAS), CSH_CARGO_OBRERO_NOMBRE | Evento (filas) | Número de personas designadas = CSH_REPRESENTANTES_POR_PARTE (o 1 con Vacante) | CSH-2; alimenta CSH_INTEGRANTES |
| CSH_RECABA_NOMBRE | Evento | Texto | CSH-2 B |
| CSH_TIPO_ACTA | Evento (CSH_ACTA) | Constitución / Actualización / Renovación | CSH-3 |
| CSH_ACTA_FECHA, CSH_ACTA_LUGAR, CSH_ACTA_ANTERIOR_FECHA, CSH_MOTIVO_ACTUALIZACION | Evento (CSH_ACTA) | Fecha y texto | CSH-2 B, CSH-3 |
| CSH_SOLICITUD_FECHA, CSH_DESIGNACION_FECHA | Derivadas | De CSH_SOLICITUD y CSH_DESIGNACION | CSH-3 |
| CSH_EMP_*, CSH_TRAB_* (NOMBRE, PUESTO, AREA, TURNO, CARGO) | Derivadas de CSH_INTEGRANTES | Del alta (TRAB_NOMBRE, PUESTO, AREA, JORNADA_ID). **CSH_EMP_FUNCIONES se elimina** (18/12/2026): no se captura ni se valida | CSH-3 |
| CSH_INT_TELETRABAJO (18/12/2026) | Derivada | Sí si alguna persona integrante tiene TELETRABAJO_ACTIVO = Sí | CSH-3 (acuerdo SÉPTIMO e) |
| CSH_COORDINADOR_*, CSH_SECRETARIO_*, CSH_VOCAL_* | Derivadas de CSH_INTEGRANTES | Paridad obligatoria; validación de cargos | CSH-3 |
| CSH_ASESOR_RAZON_SOCIAL | Derivada | De RESPONSABLES_NOMS vía CSH_ASESOR_EXTERNO | CSH-3 |
| CSH_HECHOS_MOTIVO (18/12/2026) | Evento (CSH_HECHOS) | Convocatoria sin resultado / Solo personal de confianza / Nadie trabaja en el centro; solo se ofrece el que se cumple con los datos | CSH-12; estado «Sin representación posible» |
| CSH_HECHOS_CAUSA (18/12/2026) | Evento | Sin candidaturas / Sin asistencia a la asamblea / Sin mayoría de firmas; obligatoria con «Convocatoria sin resultado» | CSH-12 |
| CSH_HECHOS_LUGAR, CSH_HECHOS_FECHA, CSH_HECHOS_TESTIGO1_NOMBRE, CSH_HECHOS_TESTIGO2_NOMBRE (18/12/2026) | Evento | Texto y fecha | CSH-12 |
| CSH_HECHOS_TELETRABAJO_NUM, CSH_HECHOS_INSTALACION_NUM (18/12/2026) | Derivadas | Personas de CSH_PLANTILLA_CENTRO con PORC_TIEMPO_DOMICILIO = 100 / en instalaciones de clientes, a la fecha del acta | CSH-12 |

Variables existentes que se usan sin cambios: TELETRABAJO_ACTIVO, PORC_TIEMPO_DOMICILIO, CT_DOMICILIO, LUGAR_TIPO (18/12/2026), PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_ACTIVIDAD, REP_NOMBRE, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_MUNICIPIO_ESTADO, CENTRO_REGISTRO_PATRONAL, LUGARES_PUBLICACION, SINDICATO, SINDICATO_NOMBRE, SINDICATO_REPRESENTANTE, DESIGNACION_OBRERA, TRAMO019, CSH_REPRESENTANTES_POR_PARTE, CSH_ASESOR_EXTERNO, LUGAR_FIRMA, FECHA_FIRMA. Por encargo a Axia RH: CENTRO_FECHA_INICIO_OPERACIONES y CENTRO_NUM_TURNOS.

Reglas:
- CSH-3 no se emite sin CSH_SOLICITUD con acuse o constancia de publicación (N019-04) ni sin CSH_DESIGNACION o el oficio sindical.
- N019-01 y N019-06 pasan a «Cumple» solo con CSH-3 firmada por todas las personas integrantes. CSH-12 no las cumple (18/12/2026).
- Al firmarse CSH-3 se activan: los usuarios INTEGRANTE_CSH, la tarea de inducción de cada persona nueva (N019-18), el aviso de difusión de la relación de integrantes (N019-16) y, en la constitución y la renovación, el plazo del programa de recorridos (N019-10).

Dependencia de firma electrónica (encargo, con el 8 pendiente de varios firmantes):
- CSH-1 A la firma el representante, y el acuse del sindicato es autógrafo o se sube escaneado.
- La constancia de publicación de CSH-1 B la firman quien publica y dos testigos.
- CSH-2 la firman la mesa y las personas designadas (variante A), o quienes reunieron las firmas y las personas designadas (variante B). En ambos casos las firmas son FES o autógrafas y la Empresa no firma.
- CSH-3 la firman el representante de la Empresa (e.firma o FES institucional), todas las personas integrantes y, con sindicato, su representante. Si el representante es además integrante, firma una sola vez en ambos bloques.
- CSH-12 (18/12/2026) la firman el representante de la Empresa y dos testigos.
