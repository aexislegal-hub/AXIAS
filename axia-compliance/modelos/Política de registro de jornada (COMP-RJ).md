# Política de registro de jornada (COMP-RJ)

Hilo 5 de Axia Compliance (registro de jornada), con autorización del Cerebro de Axia Compliance · 18/12/2026 · Versión 1.2 (23/12/2026) · Estado: **aprobado por el usuario en revisión final el 18/12/2026**; el cambio de la v1.1 lo ordenó el usuario el 21/12/2026; v1.2, aceptada por el usuario el 23/12/2026 (revisión cruzada).

**Origen:** corte 4, versión final, del hilo 5, sección VII.1 (`axia-compliance/cortes/Corte - Política de registro de jornada.md`, PR 21). El análisis, las disposiciones de la STPS (DOF 16/12/2026), los escenarios, el impacto en el sistema y las decisiones J1 a J5 siguen en el corte.

**Cambio de la v1.2 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario el mismo día («Aplicar las 25»)):** 8, la ubicación se menciona solo si la Empresa la captura (REGISTRO_GEOLOC, de Axia RH) y se aclara que no se captura en los días en casa (RIT, art. 22.2; módulo 9). Hallazgo 5.

**Cambio de la v1.1 (21/12/2026, Nota de Cerebro; decisión del usuario, J6):** se quitó el 2.3 (uniforme y equipo de protección personal) y 2.4 y 2.5 pasaron a ser 2.3 y 2.4. Ningún otro apartado los citaba. La política ya no menciona ese tiempo; rige el RIT, art. 9, que no cambia y lo cuenta como jornada.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas están pedidos a Axia Plataforma (PL-11) y a Axia RH (RH-13) y pueden cambiar al registrarse.

**Acuse:** firma, versión por versión (J4). Es obligatoria desde el acuse (RIT, art. 4). **Folio:** sin folio; se controla por versión y acuse. **Formatos:** ninguno; la confirmación del apartado 5 es una pregunta de la Plataforma. **Capacitación:** al ingreso y con cada cambio del sistema (Disposición Décima Primera, fr. III; CYA-4).

**Condición del Reglamento (Nota de Cerebro, 21/12/2026):** Axia RH ya atendió RH-13. `RIT_VENTANA_REGISTRO` pasa a Sí cuando el cliente deposita el RIT con la ventana; antes, se imprime el texto sin ventana. `REGISTRO_JORNADA_EXENTO` ya existe en el alta (No por omisión).

**Nota de Cerebro (22/12/2026, carátula aprobada por el usuario):** el título y la línea de versión y vigencia pasan a la carátula común (`Carátula de las políticas.md`). El texto no cambia y conserva su versión.

---

[Carátula, encabezado y pie: `Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de registro de jornada
- Clave: COMP-RJ
- Versión: {{COMPLIANCE_RJ_VERSION}} · Vigente desde: {{COMPLIANCE_RJ_FECHA}}
- Aplica a: Las personas trabajadoras que registran su jornada]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cuándo y cómo se registran la entrada, la salida y los demás eventos de la jornada, qué hacen las jefaturas para que el registro refleje el tiempo realmente trabajado y cómo se aclaran los registros que no coinciden con el horario. Desarrolla los artículos del Reglamento Interior de Trabajo sobre inicio y término de la jornada, registro, tolerancia y tiempo extraordinario, y no los contradice.

1.2. Aplica a todas las personas trabajadoras que registran su jornada, en los centros de trabajo, en los lugares donde realicen comisiones, en las instalaciones de clientes y en los días en casa.[SI alguna persona de la Empresa tiene REGISTRO_JORNADA_EXENTO = Sí] No están obligadas a registrar su jornada las personas de confianza o con puestos de dirección, gerencia, jefatura o supervisión a quienes la Empresa se lo comunique por escrito, salvo que decidan hacerlo. Respecto de ellas rigen los apartados 4 y 7.2.[FIN SI]

1.3. El registro de jornada es la prueba del tiempo trabajado, para la Empresa y para cada persona. Por eso debe reflejar exactamente cuándo se empieza y cuándo se termina de trabajar: ni tiempo trabajado sin registrar, ni tiempo registrado sin trabajar.

#### 2. Qué se registra

2.1. Cada persona registra personalmente su entrada y su salida en {{SISTEMA_REGISTRO_NOMBRE}}, conforme al Reglamento Interior de Trabajo.

[SI CHECADOR_REGISTRA_COMIDA = Sí]
2.2. También registra el inicio y el término de su tiempo de comida y de sus reposos, y la salida y el regreso cuando tenga autorización para ausentarse durante la jornada.
[FIN SI]
[SI CHECADOR_REGISTRA_COMIDA = No]
2.2. También registra la salida y el regreso cuando tenga autorización para ausentarse durante la jornada.
[FIN SI]

2.3. Quien inicie o termine su jornada fuera del centro de trabajo, en una comisión, en la instalación de un cliente o en su domicilio, la registra en el lugar y por el medio que corresponden a ese caso según el Reglamento Interior de Trabajo y su contrato.

2.4. Al ingresar y con cada cambio del sistema, la Empresa capacita a cada persona para registrar su entrada y su salida, reportar incidencias y consultar sus registros.

#### 3. Cuándo se registra

[SI RIT_VENTANA_REGISTRO = Sí]
3.1. La entrada se registra dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos anteriores a la hora de entrada del turno y, a más tardar, al terminar la tolerancia. La salida se registra al terminar la jornada y dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos posteriores a la hora de salida.

3.2. Conforme al Reglamento Interior de Trabajo, el tiempo entre un registro hecho dentro de esos minutos y la hora del turno no es tiempo de trabajo. Es tiempo libre: la persona puede esperar, tomar alimentos o conversar, pero no realiza labores ni preparativos de su puesto, y nadie puede pedírselo. Si la persona sí laboró ese tiempo, puede aclararlo y se le paga.
[FIN SI]
[SI RIT_VENTANA_REGISTRO = No]
3.1. La entrada se registra a partir de la hora de entrada del turno y, a más tardar, al terminar la tolerancia. La salida se registra al terminar la jornada, a la hora de salida del turno.

3.2. Conforme al Reglamento Interior de Trabajo, la jornada inicia con el registro de entrada y termina con el de salida. Por eso nadie registra antes ni después de esas horas, salvo que tenga una orden de tiempo extraordinario.
[FIN SI]

3.3. Quien llegue antes puede esperar en las áreas comunes sin realizar labores ni presentarse en su puesto. Esta política es la autorización de la Empresa para esa permanencia. Fuera de ese tiempo, la permanencia en las instalaciones sigue requiriendo autorización de la jefatura.

3.4. Cuando la operación requiera iniciar antes o terminar después, la jefatura emite la orden de tiempo extraordinario antes de que inicie ese tiempo, por la Plataforma o por escrito. Con esa orden, el registro se hace a la hora indicada en ella.

#### 4. Lo que nadie puede hacer

4.1. Trabajar antes de registrar la entrada o después de registrar la salida.

4.2. Pedir, sugerir o permitir que otra persona registre su salida y siga trabajando, o que trabaje antes de registrar su entrada.

4.3. Asignar tareas, reuniones o capacitaciones fuera del horario sin orden de tiempo extraordinario o sin el acuerdo y el pago que prevé el Reglamento Interior de Trabajo.

4.4. Registrar la asistencia de otra persona o alterar un registro, en los términos del Reglamento Interior de Trabajo.

4.5. Quien sea presionado para trabajar sin registrar puede denunciarlo por {{CANAL_DENUNCIAS}}. La Empresa prohíbe cualquier represalia. El tiempo que se haya trabajado se paga, aunque no se haya registrado, una vez aclarado.

#### 5. Registros fuera del horario

5.1. Cuando un registro de entrada sea anterior[SI RIT_VENTANA_REGISTRO = Sí] a los minutos del apartado 3.1[FIN SI][SI RIT_VENTANA_REGISTRO = No] a la hora de entrada[FIN SI], o uno de salida sea posterior[SI RIT_VENTANA_REGISTRO = Sí] a esos minutos[FIN SI][SI RIT_VENTANA_REGISTRO = No] a la hora de salida[FIN SI], sin orden de tiempo extraordinario, la Plataforma le preguntará a la persona si laboró ese tiempo.

5.2. La persona responde con la verdad dentro del plazo para aclarar registros que fija el Reglamento Interior de Trabajo, que nunca es menor de 15 días contados desde el registro.
- Si laboró, el tiempo se paga. La jefatura explica por qué se laboró sin orden y la falta de orden se atiende respecto de quien la omitió.
- Si no laboró, Recursos Humanos corrige el registro con su respuesta como soporte, sin borrar la marca original.
- Si no responde, el tiempo se trata como laborado mientras no exista otro soporte.

5.3. La respuesta no afecta el derecho de la persona a aclarar sus registros ni a reclamar el tiempo que haya laborado.

5.4. Un registro fuera del horario sin trabajo genera solo un recordatorio en la Plataforma. Cuando en un periodo de 30 días naturales una persona acumule {{COMPLIANCE_RJ_REGISTROS_EXPEDIENTE}} o más, el incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo.

#### 6. Olvidos y fallas

6.1. Quien olvide registrar un evento avisa a su jefatura el mismo día, por la Plataforma o por el medio que esta tenga. Recursos Humanos corrige el registro con el soporte que corresponda.

6.2. Si el sistema falla o no reconoce a la persona, se usa el medio alterno o el registro manual que prevé el Reglamento Interior de Trabajo.

6.3. Lo registrado por el medio alterno o en el registro manual se incorpora al sistema con la fecha y hora en que se hizo originalmente.

#### 7. Responsabilidades

7.1. **Personas trabajadoras:** registrar en los momentos de esta política, no laborar fuera del registro y responder con la verdad las confirmaciones.

7.2. **Jefaturas:** no asignar trabajo fuera del horario sin orden previa; verificar que nadie labore antes de registrar su entrada o después de registrar su salida; responder en la Plataforma las explicaciones del apartado 5.2.

7.3. **Recursos Humanos:** corregir registros solo con soporte; revisar cada periodo los registros fuera del horario por área y avisar a la dirección del área cuando se repitan en un mismo equipo.

#### 8. Datos personales

Los registros[SI REGISTRO_GEOLOC = Sí], la ubicación de cada registro, que no se captura en los días en casa,[FIN SI] y los datos biométricos se tratan conforme al aviso de privacidad para personas trabajadoras y a su contrato. Los registros solo los consultan la persona, su jefatura respecto de su equipo y Recursos Humanos, y se conservan durante los plazos que fija el Reglamento Interior de Trabajo.

#### 9. Revisión

La Empresa revisa esta política cuando cambien la Ley, las disposiciones de carácter general de la Secretaría del Trabajo y Previsión Social sobre el registro electrónico de la jornada laboral, el Reglamento Interior de Trabajo o el sistema de registro. Cada versión se comunica con acuse.

---

[Nota de diseño, no se imprime: el apartado 5.4 remite a la conducta 21 del catálogo del RIT sin nombrarla, como COMP-TI y COMP-EM.]
