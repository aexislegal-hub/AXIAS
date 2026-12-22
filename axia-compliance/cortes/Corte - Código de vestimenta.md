# Corte — Código de vestimenta

Hilo 9 de Axia Compliance (punto 6 del mapa, «Políticas organizacionales», orden D5) · Corte 3, versión final · 22/12/2026 · Estado: **aprobado por el usuario en revisión final el 22/12/2026** («Están bien», sobre los Word de `/mnt/project-files/hilo-9/revision/`). Falta el cierre del Cerebro: COMP-VS y COMP-VA a `modelos/`, encargos de la sección IX, registro y mapa.

**Cambios del corte 3 (22/12/2026):** el usuario aprobó W1, W2, W5 y W6 con la recomendación («Si, aprobadas»). El texto no cambia; se quitan las marcas de provisional. El mismo día aprobó el texto de COMP-VS y COMP-VA en revisión final.

**Cambios del corte 2 (22/12/2026):**
- **W3 (usuario, 22/12/2026: «Sugiero que esto se pueda decidir por empresa»):** la regla de apariencia es configurable por empresa con COMPLIANCE_VS_APARIENCIA, con dos opciones (VS-6 y X.2). La opción que agrega restricciones lleva su riesgo explicado una vez.
- **W4 (usuario, 22/12/2026: «No mencionemos nada del costo»):** el texto no dice quién paga el uniforme ni prevé la venta de piezas extra. Salen COMPLIANCE_VS_VENTA_PIEZAS_EXTRA y COMPLIANCE_VS_UNIFORME_JUEGOS, y la mención «sin costo» de las tallas de maternidad.
- **Puestos con uniforme:** dejan de depender de un atributo nuevo del organigrama (PUESTO_UNIFORME). La Empresa los selecciona en la configuración de Axia Compliance (COMPLIANCE_VS_PUESTOS_UNIFORME). Así este código no espera a Axia RH. Lo mismo vale para los puestos de atención a terceros de W3.
- **O1:** se sigue el orden recomendado (vestimenta, fatiga, ergonomía, vehículos y viáticos) por indicación del coordinador del 22/12/2026, mientras el usuario no indique otro. No es una aprobación del usuario.
- **Sección VII:** texto completo de COMP-VS y COMP-VA. Secciones VIII a XI actualizadas.

**Encargo:** continuar con el punto 6 del orden de trabajo (mapa, sección 8): «Políticas organizacionales: vestimenta, vehículos, fatiga, ergonomía, viáticos». El mapa prevé cinco políticas; la regla es un documento por hilo (D5), así que este corte (a) ordena las cinco y propone cuál va primero (sección 0, decisión O1) y (b) arranca la primera recomendada, el **código de vestimenta**, con su alcance, sus documentos y las decisiones que necesito del usuario.


**Fuentes leídas:** `mapa.md` v1.22 (secciones 1, 2, 3, 5 y 8); `registro-de-decisiones.md` (secciones 1, 2 y 4); `README.md` de la línea; RIT de Axia RH (`axia-rh/especificaciones/rit.md` v2.1: arts. 4, 9, 11, 44 a 50, 54, 60, 73, transitorio quinto, catálogo de conductas 13, 20, 21, 29, 30, 35 y 36, tabla de omisiones, cambios 16 y 20 del registro de políticas, variables VEHICULOS_ASIGNADOS, HAY_BIPEDESTACION, PUESTOS_CRITICOS_SEGURIDAD y DIAS_EMISION_POLITICAS); registro de Axia RH (políticas internas que pasan a esta línea, 15/11/2026; art. 11, 25/10 y 05/12/2026); `base-comun/diccionario-variables.md` v1.28 (atributos PUESTO_*, REPSE_EMPRESA, VEHICULOS_ASIGNADOS; búsqueda de UNIFORME, VESTIM y _VS_: sin resultados); mapa y autodiagnóstico de Axia NOMs (NOM-036-1 en B3, NOM-017-STPS-2024 en B1, NOM-034 en B4); modelos de esta línea (COMP-HJ 3.3, COMP-RJ v1.1 y su nota J6, COMP-CE); memoria del proyecto (criterio de citas al RIT; J6).

**Nomenclatura de este corte:** O1 (orden) y W1 a W6 (código de vestimenta) son decisiones que pido al usuario; VS-1 a VS-14, propuestas; E1 a E14, escenarios; C14, observación que propongo al Cerebro. No se usa V (V18 ya existe en el canal).

**Documentos de este corte:** código COMP-VS («Código de vestimenta», nombre que usan los arts. 49 y 73 del RIT y la conducta 13); formato COMP-VA («Solicitud y respuesta de ajuste al código de vestimenta»). La entrega de uniformes **no** lleva formato propio: es el resguardo del art. 44 del RIT, de Axia RH.

**Marcas:** [OBL] requisito legal o condición para que el mecanismo valga; [REC] recomendación; [EST] decisión estratégica; [V] verificado hoy en fuente oficial; [S] fuente secundaria o cotejo hecho por otra línea; [PV] por verificar.

---

## 0. Las cinco políticas organizacionales y el orden que propongo (decisión O1)

### 0.1 Qué prevé el mapa y qué ancla tiene cada una en el RIT

| Política | Ancla en el RIT (v2.1) | ¿Se genera siempre? | Base legal propia | Depende de otra línea |
|---|---|---|---|---|
| **Código de vestimenta** | Art. 49 («se rige por el código de vestimenta»); art. 73 (obligatorio una vez comunicado con acuse, junto con el código de ética y la política anticorrupción); conducta 13 («no portar el uniforme o la vestimenta conforme al código») | **Sí**, para todo cliente | No hay ley de vestimenta; la rigen la no discriminación (LFT, arts. 3o., 56 y 133, fr. I; LFPED, art. 1, fr. III) y la gratuidad de los instrumentos de trabajo (LFT, art. 132, fr. III) | Axia RH (registro de políticas, atributo de puesto); Axia NOMs solo en el límite con el equipo de protección (NOM-017) |
| **Ergonomía y pausas activas** | Art. 11.2 (tareas repetitivas, manejo manual de cargas o posturas forzadas: «pausas activas conforme a la política de ergonomía y pausas activas») | **Sí** (el numeral 2 no está condicionado) | NOM-036-1-STPS-2018 (manejo manual de cargas) [S]; diagnóstico de la NOM-030 | **Axia NOMs:** la NOM-036-1 está en su prioridad B3 y aún sin módulo; el análisis de riesgos ergonómicos es suyo |
| **Prevención de la fatiga** | Art. 11.3 (conducción, maquinaria, puestos críticos para la seguridad, horas extra: límites de conducción continua, descanso entre jornadas, rotación) | **Sí** (el numeral 3 no está condicionado) | Sin NOM general de fatiga; reglas de jornada de la LFT; para autotransporte federal, NOM-087-SCT-2-2017 [PV] | Axia RH (módulo 9, horas extra); COMP-EM (puestos críticos); vehículos |
| **Vehículos** | Art. 50 (uso solo laboral, licencia, vialidad, «la política de vehículos»); conducta 35 | Solo con VEHICULOS_ASIGNADOS = Sí | Reglamentos de tránsito locales; responsabilidad civil y penal del propietario; descuentos por daños solo por el art. 110 LFT | COMP-EM (prueba diaria de alcohol al conductor); COMP-TI (localización GPS como dato personal); fatiga |
| **Viáticos y traslados** | Art. 9.5 (gastos de traslados ordenados «conforme a la política de viáticos y traslados») | Solo con REPSE_EMPRESA = Sí (el bloque del art. 9 está condicionado) | LISR (deducibilidad y exención de viáticos comprobados) [PV]; CFDI | COMP-AN (gastos con terceros y autoridades); Axia RH (nómina) |

### 0.2 Criterio para ordenarlas

1. **Lo que todos los clientes necesitan para cumplir el transitorio quinto va primero.** Un cliente que deposita su RIT tiene DIAS_EMISION_POLITICAS días (60 por omisión) para emitir y comunicar las políticas a las que remite. Las tres remisiones que se generan siempre son vestimenta, ergonomía y fatiga. Vehículos y viáticos solo existen para una parte de los clientes.
2. **Lo que no depende de otra línea va antes que lo que sí depende.** La política de ergonomía necesita el análisis de riesgos ergonómicos de la NOM-036-1, que Axia NOMs todavía no tiene como módulo. Redactarla antes obliga a inventar frecuencias de pausa sin diagnóstico, que es justo lo que el art. 11 del RIT prohíbe («se fijan con base en el diagnóstico»).
3. **Lo que ya se sanciona va antes que lo facultativo.** La conducta 13 está en el catálogo, pero remite al código («conforme al código»). Mientras el código no exista con acuse, esa conducta está vacía: no hay estándar contra el cual comparar. Las pausas del art. 11, en cambio, son facultativas («la Empresa podrá establecer»), salvo bipedestación, que ya regula el art. 54.

### 0.3 Orden recomendado (el que se sigue)

*Corte 2: el coordinador indicó el 22/12/2026 seguir este orden mientras el usuario no indique otro. No es una aprobación del usuario.*

1. **Código de vestimenta** (este hilo). Lo necesitan todos los clientes, activa una conducta que hoy está vacía, no depende de otra línea y es el más corto de los cinco.
2. **Prevención de la fatiga.** Se genera siempre y se apoya en piezas que ya existen (COMP-EM para puestos críticos, módulo 9 para horas extra).
3. **Ergonomía y pausas activas.** Se genera siempre, pero conviene redactarla cuando Axia NOMs defina el módulo de la NOM-036-1, o pedirle desde ahora el contenido mínimo del análisis (encargo al abrir ese hilo).
4. **Vehículos.** Condicionada; reutiliza la fatiga (conducción continua) y COMP-EM (prueba diaria de alcohol).
5. **Viáticos y traslados.** Condicionada en el RIT a REPSE_EMPRESA; tiene el mayor componente fiscal y se coordina con COMP-AN.

**Alternativa que no recomiendo: fusionar ergonomía y fatiga en una sola «política de pausas».** Tiene lógica, porque el art. 11 del RIT las trata juntas, pero el RIT nombra dos políticas distintas y fusionarlas obliga a pedir a Axia RH que cambie el art. 11 (como pasó con regalos en C12). Además, la fatiga se liga con vehículos y puestos críticos, y la ergonomía con la NOM-036-1: mezclarlas hace un documento que dos líneas distintas tienen que mantener.

**Alternativa que tampoco recomiendo: empezar por vehículos o viáticos** por su peso económico (multas, accidentes, gastos sin comprobar). Es valor real, pero solo para una parte de los clientes, y no resuelve el plazo del transitorio quinto de ninguno.

---

## I. Diagnóstico ejecutivo (código de vestimenta)

1. **El RIT ya prometió el código y hoy la promesa está vacía.** Los arts. 49 y 73 remiten a él y la conducta 13 sanciona no portar la vestimenta «conforme al código». Sin código comunicado con acuse, la conducta 13 no tiene contenido y, durante el plazo del transitorio quinto, una sanción por vestimenta sería impugnable: el catálogo describe la conducta por remisión a un instrumento que no existe.

2. **No hay ley que regule la vestimenta; el riesgo jurídico está en la discriminación.** La Empresa puede fijar reglas de presentación por razones de seguridad, higiene, imagen frente a terceros y funciones del puesto. Lo que no puede es distinguir sin justificación por sexo, género, religión, origen étnico, discapacidad, embarazo o apariencia física (LFT, arts. 3o. y 133, fr. I [S]; LFPED, art. 1, fr. III, que define la discriminación como la distinción que «no sea objetiva, racional ni proporcional» e incluye «la apariencia física» entre los motivos [V: texto vigente, última reforma DOF 08/12/2023, compilación publicada por el IFT]). Una regla de vestimenta diferenciada por sexo, una prohibición genérica de tatuajes o la negativa a un símbolo religioso sin razón objetiva son el tipo de regla que hoy se pierde ante una queja.

3. **El criterio de la Suprema Corte sobre tatuajes ayuda a la Empresa, pero solo en un sentido.** En el ADR 4865/2018 (Primera Sala, 30/10/2019) la Corte reconoció que portar un tatuaje está protegido por el libre desarrollo de la personalidad y la libertad de expresión, y validó el despido de un trabajador que se negó a cubrir un tatuaje de contenido de odio, porque la empresa actuó de forma gradual (primero pidió cubrirlo) y la medida protegía la dignidad de sus compañeros [V: resumen oficial de la SCJN]. La lección operativa es doble: (a) la Empresa sí puede exigir cubrir contenido ofensivo o discriminatorio; (b) la Corte no validó prohibiciones generales por imagen, y la sentencia dice expresamente que no prejuzga otros contextos. El código debe reflejar las dos cosas (VS-6, W3).

4. **El costo del uniforme no se menciona (W4, decisión del usuario).** La obligación de proporcionar los instrumentos de trabajo (LFT, art. 132, fr. III) se ha entendido aplicable al uniforme que la Empresa exige [S: doctrina laboral; no identifiqué hoy un criterio judicial vigente que lo diga literalmente: PV], y la prohibición general de descuentos (LFT, art. 110 [S]) y los arts. 27 y 44 a 46 del RIT ya limitan cualquier cobro. Esas reglas aplican aunque el código calle, así que el silencio no le quita nada a la Empresa. **Lo que el silencio no cambia:** si en la práctica la Empresa cobra o descuenta el uniforme exigido, ese cobro sigue siendo impugnable. Por eso la Plataforma no genera cobros ni descuentos por uniforme desde este código; el daño o la pérdida por negligencia siguen la ruta del Reglamento.

5. **El problema práctico no es redactar la regla: es aplicarla el día que alguien llega mal vestido.** La reacción habitual (mandarlo a su casa y descontarle el día) es una suspensión sin procedimiento y un descuento no permitido. El código debe dar a la jefatura una ruta de corrección inmediata sin efectos disciplinarios, separar los casos de seguridad (donde sí se impide la tarea, pero no se descuenta el salario) y llevar la reincidencia a la conducta 13 por el procedimiento del Reglamento (W5).

6. **El límite con el equipo de protección personal debe quedar claro.** La ropa de trabajo que es equipo de protección (ropa ignífuga, alta visibilidad, calzado de seguridad) la rigen la NOM-017-STPS-2024 y el análisis de riesgos de Axia NOMs, y su incumplimiento son las conductas 29 y 30, no la 13. El código no repite esas reglas: remite a ellas y solo regula la vestimenta que no protege de un riesgo (VS-7).

7. **Decisión del usuario que este código respeta (J6, 21/12/2026).** El usuario pidió no decir al personal que el tiempo para ponerse el uniforme o el equipo de protección es tiempo de jornada. El código no toca ese tema. El RIT, art. 9, no cambia.

8. **Lo que sale para otras líneas** (sección IX): alta de COMP-VS en el registro de políticas con acuse con firma (Axia RH); variables y formulario de ajuste (Axia Plataforma); confirmación del límite con la NOM-017 (Axia NOMs); una guía breve para jefaturas en el catálogo de capacitaciones (Axia CYA).

---

## II. Análisis jurídico (Etapa 1)

### II.1 Fuentes y lo que exigen

| Fuente | Qué dice (en lo que importa aquí) | Consecuencia para el código | Marca |
|---|---|---|---|
| RIT, arts. 49 y 73; conducta 13 | El uniforme y la vestimenta se rigen por el código; es obligatorio una vez comunicado con acuse; no portarlos conforme al código es falta leve | El código es la condición para aplicar la conducta 13. El texto impreso no cita los artículos del RIT (criterio de citas) | [V] RIT v2.1 |
| RIT, transitorio quinto | Las políticas se emiten y comunican dentro de DIAS_EMISION_POLITICAS días; mientras tanto, solo es sancionable lo descrito expresamente en el catálogo | La conducta 13 depende del código: antes del acuse, solo procede una orientación sin efectos (E12) | [V] |
| RIT, arts. 44 a 46 y 27 | Entrega de uniformes con resguardo firmado; uso solo para el trabajo; reposición por desgaste entregando el bien usado; descuento por daño solo con reconocimiento o investigación y conforme al art. 27 | El código no crea otro procedimiento: usa el resguardo de Axia RH y remite al Reglamento para daño o pérdida | [V] |
| RIT, conductas 29 y 30 | No usar el equipo de protección (grave); cabello suelto, joyas o ropa suelta cerca de maquinaria (grave) | El código no duplica estas conductas; las menciona sin número como reglas de seguridad que prevalecen | [V] |
| LFT, art. 132, fr. III | Proporcionar útiles, instrumentos y materiales necesarios para el trabajo | Uniforme exigido, gratuito | [S] |
| LFT, art. 110 | Prohíbe descuentos salvo los casos que enumera (fr. I: deudas con el patrón por anticipos, pagos en exceso, errores, pérdidas, averías o adquisición de artículos producidos por la empresa, con tope de un mes de salario y 30 % del excedente del mínimo) | Piezas extra: pago directo o descuento solo con autorización escrita y dentro de esos límites; si la compra de una pieza extra encuadra en la fr. I es discutible [PV] | [S] |
| LFT, arts. 3o., 56 y 133, fr. I; reforma de igualdad sustantiva (DOF 15/01/2026) | Igualdad de trato; prohibición de distinguir por los motivos que enumera | Reglas iguales para todas las personas; variantes de uniforme a elección (W2) | [S] |
| LFPED, art. 1, fr. I y III | Ajustes razonables (definidos para personas con discapacidad); discriminación: distinción que no sea objetiva, racional ni proporcional, por motivos que incluyen el sexo, el género, la religión y la apariencia física | Ruta de ajustes (VS-9, COMP-VA) y límites a la regla de apariencia (VS-6) | [V] texto vigente, DOF 08/12/2023 (compilación del IFT) |
| SCJN, Primera Sala, ADR 4865/2018 (30/10/2019) | Tatuaje protegido por el libre desarrollo de la personalidad; restricción válida de contenido de odio con actuación gradual | Cubrir contenido ofensivo sí; prohibición genérica no; gradualidad documentada (W3 y W5) | [V] resumen oficial |
| NOM-017-STPS-2024 | Equipo de protección personal según el análisis de riesgos | Límite del código (VS-7) | [S] Axia NOMs |
| NOM-034-STPS-2016 | Condiciones de seguridad para personas con discapacidad | Calzado o prendas adaptadas por ajuste (E14) | [S] Axia NOMs, B4 |
| LFPDPPP (2025) | La imagen de una persona es dato personal | Prohibido fotografiar a la persona para documentar un incumplimiento (VS-10) | [S] hilo 3 |
| LFT, art. 517, fr. I | Un mes para disciplinar desde que se conoce la falta | La orientación se registra el mismo día para que RH decida en plazo (VS-11) | [S] hilo 1 |
| Manual de vestimentas incluyentes (COPRED, Ciudad de México) | Recomendaciones de códigos neutros en género, con ajustes por religión y cultura | Buena práctica, no obligación | [S] |

### II.2 Lo que debe poder probarse

1. **Que el código se comunicó:** acuse con firma por persona y versión (registro de políticas de Axia RH). Sin él, la conducta 13 no procede.
2. **Que la regla tiene una razón:** cada restricción de apariencia lleva su motivo en el texto (seguridad, higiene, contenido ofensivo, imagen ante terceros en el estándar elegido por la Empresa).
3. **Que se aplicó igual:** las orientaciones y las medidas quedan registradas con el apartado aplicado, para que RH pueda ver si una jefatura aplica la regla solo a algunas personas.
4. **Que la Empresa entregó el uniforme sin costo:** resguardo firmado (RIT, art. 44).
5. **Que la Empresa atendió los ajustes:** COMP-VA con respuesta motivada en plazo.
6. **Que se actuó de forma gradual:** orientación previa registrada antes de una medida, salvo contenido de odio o seguridad.

### II.3 Diferencias entre lo que declaran los instrumentos y lo que debe ejecutarse

- El art. 49 del RIT dice que el uniforme o equipo necesario por seguridad es obligatorio «durante toda la jornada». En la práctica, el equipo de protección se exige en el área o la tarea de riesgo, no en el comedor. El código puede precisarlo sin contradecir el RIT, porque la precisión es más favorable a la persona (RIT, art. 4), pero conviene que Axia RH lo ajuste en su próxima versión (C14, sección VI.2).
- El catálogo de conductas no tiene una conducta específica para usar el uniforme fuera del trabajo con daño a la imagen de la Empresa. Se cubre con la conducta 21 (incumplir una política con acuse), sin pedir una conducta nueva.

---

## III. Depuración (Etapa 2)

Lo que **no** debe llevar el código, aunque suele aparecer en los formatos habituales:

| Contenido habitual | Por qué sale | Dónde queda |
|---|---|---|
| Listas largas de prendas prohibidas por sexo («las damas no podrán…», «los caballeros deberán…») | Diferenciación por sexo sin justificación; envejece mal y es la regla que se pierde en una queja | W2: reglas iguales y variantes a elección |
| «Queda prohibido el uso de tatuajes y perforaciones visibles» | Contra el criterio del ADR 4865/2018 si no hay razón objetiva | W3 |
| «La Empresa podrá enviar a casa a quien no cumpla, sin goce de sueldo» | Suspensión sin procedimiento y descuento no permitido | W5 |
| Repetir el uso del equipo de protección y las reglas cerca de maquinaria | Ya están en el RIT (conductas 29 y 30) y en la NOM-017 | Remisión (VS-7) |
| «El costo del uniforme se descontará…» | Art. 110 LFT | W4 |
| Declaraciones de imagen corporativa sin regla («proyectar profesionalismo en todo momento») | No se puede verificar ni sancionar | Se sustituye por el estándar elegido (W1) |
| Sanciones propias del código | Las sanciones solo salen del catálogo del Reglamento | VS-11 remite |
| Tiempo de cambio de uniforme como jornada | Decisión del usuario J6 | No se menciona |

---

## IV. Matriz de propuestas (Etapa 3)

### VS-1. Objeto y a quién aplica [OBL]
- **Cambio:** el código desarrolla el Reglamento en vestimenta, uniforme y presentación personal; aplica a todas las personas trabajadoras en el centro de trabajo, en comisiones, en instalaciones de clientes y en videollamadas con terceros.
- **Por qué:** sin ámbito claro, una persona en una instalación de cliente o en teletrabajo alega que el código no le aplica.

### VS-2. Principios operativos [OBL para sostener la igualdad]
- **Cambio:** cuatro reglas, no declaraciones: (1) las mismas reglas para todas las personas; (2) toda restricción tiene una razón escrita; (3) la seguridad prevalece; (4) la corrección se hace en privado y sin exponer a la persona.

### VS-3. Estándar general elegido por la Empresa (W1) [EST]
- **Cambio:** la Empresa elige un estándar de un catálogo cerrado (COMPLIANCE_VS_ESTANDAR): formal, casual de negocios, casual, o libre con mínimos. Cada uno tiene una descripción corta y verificable. Con días de vestimenta casual opcionales (COMPLIANCE_VS_DIA_LIBRE).
- **Por qué:** el modelo es genérico (convención del proyecto: sin giros). Un texto único no sirve igual a un despacho y a una planta; un texto libre del cliente pierde el control de calidad.

### VS-4. Reglas comunes a todos los estándares [REC]
- **Cambio:** ropa limpia y en buen estado; sin mensajes o imágenes ofensivos, discriminatorios, violentos u obscenos, ni que promuevan el consumo de alcohol o drogas; calzado adecuado a la tarea y al área; identificación visible donde la Empresa la entregue.
- **Por qué:** son las reglas que se pueden verificar a simple vista y justificar sin discusión.

### VS-5. Reglas iguales y variantes de uniforme a elección (W2) [OBL de fondo; EST en la forma]
- **Cambio:** ninguna regla distingue por sexo. El uniforme tiene variantes (por ejemplo, pantalón o falda, corte recto o entallado) que la persona elige. Nunca se exige maquillaje, tacón, falda ni un largo de cabello por sexo.

### VS-6. Apariencia personal: tatuajes, perforaciones, cabello y vello facial (W3, decidida por el usuario: configurable por empresa) [EST]
- **Base común, para todas las empresas:** (a) el contenido visible ofensivo, discriminatorio, violento u obsceno se cubre siempre; (b) por razón objetiva de seguridad o higiene (maquinaria, manejo de alimentos o medicamentos, ajuste del equipo de protección) se cubre, se recoge o se retira durante la tarea, conforme a las instrucciones del área.
- **Lo que elige cada Empresa (COMPLIANCE_VS_APARIENCIA):**
  - **«Libre con límites»** (por omisión, recomendada): solo la base común.
  - **«Cubrir en atención a terceros»:** además de la base común, en los puestos que la Empresa señale (COMPLIANCE_VS_PUESTOS_ATENCION), mientras se atiende en persona o por video a clientes, proveedores o público, los tatuajes visibles se cubren cuando la ropa del estándar o el uniforme lo permitan, y las perforaciones visibles distintas de aretes se retiran o se sustituyen por piezas discretas. No prohíbe tenerlos, no aplica fuera de la atención y se aplica igual a todas las personas del puesto. Las marcas de origen religioso, cultural o étnico se atienden por ajuste (apartado 8).
- **Riesgo de la segunda opción (se explica una vez).** La LFPED, art. 1, fr. III, considera discriminación la distinción por apariencia física que «no sea objetiva, racional ni proporcional» [V: texto vigente, DOF 08/12/2023]. La Suprema Corte reconoció que portar tatuajes está protegido y solo validó la restricción de contenido de odio, aplicada de forma gradual (ADR 4865/2018, Primera Sala, 30/10/2019) [V: resumen oficial]. No encontré un criterio que valide cubrir tatuajes por imagen comercial, así que «Cubrir en atención a terceros» depende de que la Empresa pueda justificarla ante una queja: por eso se limita a cubrir (no prohibir), a los puestos de atención y al momento de la atención. **Consecuencia concreta:** si la regla se aplica a puestos sin trato con terceros, o solo a algunas personas, una queja ante el CONAPRED o una demanda por discriminación tiene base. **Alternativa:** la primera opción, que no tiene ese riesgo.
- **Opción que no propongo:** prohibiciones generales de tatuajes visibles, perforaciones o colores de cabello para todo el personal. No guardan relación con las funciones del puesto y difícilmente pasan el examen de objetividad y proporcionalidad de la LFPED.
- **Vello facial y cabello:** sin reglas por sexo (W2). Solo por seguridad o higiene (base común, b) o dentro del estándar elegido («arreglado», que aplica igual a todas las personas).

### VS-7. Límite con el equipo de protección personal [OBL]
- **Cambio:** la ropa y el calzado que forman parte del equipo de protección se rigen por las instrucciones de seguridad de la Empresa y la norma aplicable; el código no los regula. Si una regla del código choca con una de seguridad, prevalece la de seguridad.

### VS-8. Uniforme (W4) [EST]
- **Cambio (con W4 del usuario: sin mención del costo):** solo se genera si la Empresa señaló puestos con uniforme (COMPLIANCE_VS_PUESTOS_UNIFORME ≠ vacío). La Empresa lo entrega con resguardo; la persona elige la variante (W2) y pide tallas de maternidad cuando las necesite; reposición por desgaste entregando la prenda usada; uso solo en el trabajo y en el trayecto; devolución al terminar la relación o al cambiar a un puesto sin uniforme. No se dice quién paga, no hay venta de piezas extra y no se fija el número de juegos.
- **Regla del sistema (no se imprime):** la devolución pendiente no bloquea el finiquito ni genera descuento; se registra como pendiente del resguardo de Axia RH.

### VS-9. Ajustes (formato COMP-VA) [OBL para discapacidad; REC para los demás motivos]
- **Cambio:** cualquier persona puede pedir un ajuste por religión, salud, embarazo o lactancia, discapacidad, identidad o expresión de género, u origen étnico o cultural. RH responde por escrito en COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE días hábiles (5 por omisión). Nunca se pide un diagnóstico: por salud basta una constancia de que la necesidad existe y cuánto dura. Si el ajuste choca con una regla de seguridad, RH busca una alternativa segura (por ejemplo, una prenda religiosa de material o ajuste compatible) antes de negarlo, y la negativa dice por qué.
- **Riesgo si no:** sin ruta escrita, cada caso se decide por la jefatura y la Empresa no puede probar que ofreció una alternativa.

### VS-10. Cómo se observa un incumplimiento [OBL de dignidad y datos]
- **Cambio:** la jefatura lo señala en privado, explica qué apartado no se cumple y cómo corregirlo, y lo registra el mismo día en la Plataforma como **orientación**. Prohibido fotografiar o grabar a la persona para documentarlo y comentarlo frente a terceros.

### VS-11. Consecuencias (W5) [OBL: sanciones solo del catálogo]
- **Cambio (recomendado):** ver W5. La orientación no es una medida disciplinaria, no entra al expediente disciplinario y se conserva COMPLIANCE_VS_MESES_ORIENTACION meses (12 por omisión) solo para acreditar que la persona conocía la regla. La reincidencia o la negativa a corregir se reporta a RH, que decide si inicia el procedimiento del Reglamento por la conducta de no portar la vestimenta conforme al código, dentro del plazo legal.

### VS-12. Instalaciones de clientes, viajes y eventos [REC]
- **Cambio:** en instalaciones de un cliente se siguen además sus reglas de vestimenta y seguridad, si son más estrictas y la Empresa las comunicó; si son discriminatorias, la persona lo reporta y la Empresa lo trata con el cliente, sin exigir su cumplimiento. En eventos, la Empresa indica el estándar en la convocatoria.

### VS-13. Flexibilización temporal [REC]
- **Cambio:** la Empresa puede relajar el estándar por clima, contingencia o temporada mediante un aviso general con fecha de inicio y fin. No es una modificación del código ni requiere nuevo acuse.

### VS-14. Acuse, versión y dudas (W6) [OBL: RIT, art. 73]
- **Cambio:** acuse con firma, versión por versión (W6). Las dudas se resuelven con RH antes de aplicar una medida.

---

## V. Escenarios (Etapa 4)

| # | Escenario | Qué hace el código |
|---|---|---|
| E1 | Llega sin uniforme porque el suyo está sucio o dañado | Orientación; si hay repuesto, se le presta; si no, trabaja con su ropa ese día. Si el uniforme se dañó, reposición por el resguardo; si hay negligencia, el Reglamento |
| E2 | Se niega a cubrir un tatuaje con contenido de odio | Orientación por escrito con plazo para cubrirlo (gradualidad, ADR 4865/2018); si persiste, RH inicia el procedimiento por la conducta de vestimenta y, si el contenido agrede a compañeros, valora la conducta de violencia o discriminación del catálogo. Si hay queja de una persona agredida, va por el canal de denuncias |
| E3 | Persona que usa velo o turbante en un área con maquinaria | Ajuste COMP-VA: alternativa segura (prenda ajustada, material compatible, metida en el equipo); solo si no hay alternativa, reasignación de tarea sin pérdida de salario |
| E4 | Persona trans que usa la variante de uniforme acorde con su identidad | Permitido sin documento (W2); una objeción de compañeros o de la jefatura se atiende como posible discriminación |
| E5 | Embarazo: el uniforme ya no ajusta | Talla de maternidad o prenda alternativa; no es incumplimiento |
| E6 | Jefatura que solo observa a mujeres por el largo de la falda | La revisión agregada de orientaciones (II.2.3) lo muestra; la persona puede usar el canal de denuncias; la jefatura recibe la guía de aplicación |
| E7 | Cliente que exige a su personal un código más estricto | Se aplica si la Empresa lo comunicó y no es discriminatorio (VS-12) |
| E8 | Barba y respirador de ajuste facial | Regla de seguridad del equipo de protección (VS-7): se sigue la instrucción del área conforme al fabricante del equipo [PV caso por caso]; si no puede cumplirse por motivo religioso o de salud, ajuste COMP-VA con alternativa (otro tipo de respirador) |
| E9 | Renuncia sin devolver el uniforme | Se le pide devolverlo; la devolución pendiente no detiene el finiquito (regla del sistema); un descuento solo procede con su reconocimiento y dentro de la ley, por la ruta del Reglamento |
| E10 | Ola de calor | Aviso de flexibilización temporal (VS-13) |
| E11 | Videollamada con un cliente desde casa | Aplica el estándar general en lo visible; en videollamadas internas, solo las reglas comunes |
| E12 | Incumplimiento antes de que el código tenga acuse | Solo orientación; no procede medida (transitorio quinto) |
| E13 | La jefatura toma una foto de la persona y la comparte en un chat | Prohibido (VS-10); puede ser conducta de tomar o publicar imágenes sin autorización del catálogo |
| E14 | Persona con discapacidad que no puede usar el calzado indicado | Ajuste razonable obligatorio (LFPED, art. 1, fr. I); calzado adaptado a cargo de la Empresa |

---

## VI. Estrategia documental (Etapa 5)

### VI.1 Qué regula cada instrumento

| Instrumento | Regula | No regula |
|---|---|---|
| RIT (Axia RH) | Que existe el código, que es obligatorio con acuse, la conducta y la medida; entrega y resguardo; daño y descuento | El estándar ni los ajustes |
| COMP-VS | Estándar, reglas comunes, apariencia, uniforme, ajustes, aplicación sin efectos disciplinarios | Sanciones; equipo de protección |
| COMP-VA | Solicitud y respuesta de un ajuste | — |
| Resguardo (Axia RH) | Entrega de uniforme, piezas y valor | — |
| NOM-017 (Axia NOMs) | Equipo de protección | Vestimenta sin riesgo |
| COMP-PR (protocolo) | Quejas por discriminación al aplicar el código | — |
| COMP-TI | Imágenes de personas como datos | — |

### VI.2 Observación C14 (propuesta al Cerebro, no urgente)

El art. 49 del RIT dice que el uniforme o equipo necesario por seguridad es obligatorio «durante toda la jornada». Propuesta para la próxima versión del RIT: «durante toda la jornada en las áreas y tareas que lo requieren». El código ya lo aplica así. No es una contradicción que bloquee: la precisión es más favorable a la persona y el art. 4 la deja prevalecer.

---


## VII. Redacción propuesta (Etapa 6)

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. El texto no cita artículos ni el catálogo del Reglamento por número (criterio de citas); la correspondencia está en las notas de diseño. Los nombres de variables nuevas se pedirán a Axia Plataforma al cerrar el hilo y pueden cambiar al registrarse.

**Decisiones aplicadas:** W1 a W6, del usuario (22/12/2026). Las partes que dependen de cada una están marcadas en las notas de diseño.

### VII.1 Código de vestimenta (COMP-VS)

[Condición de generación, no se imprime: se genera para toda empresa con RIT. El apartado 7 solo con COMPLIANCE_VS_PUESTOS_UNIFORME ≠ vacío; el 5.3, solo con COMPLIANCE_VS_APARIENCIA = «Cubrir en atención a terceros».]

**CÓDIGO DE VESTIMENTA DE {{PATRON_RAZON_SOCIAL}}**

Versión {{COMPLIANCE_VS_VERSION}} · Vigente desde el {{COMPLIANCE_VS_FECHA}}

#### 1. Para qué sirve y a quién aplica

1.1. Este código establece cómo se visten y presentan las personas trabajadoras durante el trabajo[SI COMPLIANCE_VS_PUESTOS_UNIFORME ≠ vacío], cómo se usa y cuida el uniforme[FIN SI] y cómo se piden ajustes. Desarrolla el Reglamento Interior de Trabajo y no lo modifica.

1.2. Aplica a todas las personas trabajadoras durante la jornada: en el centro de trabajo, en comisiones, en las instalaciones de clientes y en las videollamadas con clientes, proveedores o público.

1.3. La ropa, el calzado y los accesorios que forman parte del equipo de protección personal se rigen por las instrucciones de seguridad de la Empresa y por la norma aplicable, no por este código. Si una regla de este código choca con una de seguridad, prevalece la de seguridad.

#### 2. Reglas para aplicar este código

2.1. Las reglas son las mismas para todas las personas. Ninguna regla distingue por sexo. Cada persona usa la vestimenta[SI COMPLIANCE_VS_PUESTOS_UNIFORME ≠ vacío] y la variante de uniforme[FIN SI] acordes con su identidad de género, sin necesidad de solicitud ni de documento.

2.2. Toda restricción de este código tiene una razón: seguridad, higiene, respeto a las demás personas o la presentación ante terceros que corresponde al estándar de la Empresa.

2.3. Nadie está obligado a usar maquillaje, tacón, falda, corbata ni un largo de cabello determinado.

2.4. Las observaciones sobre la vestimenta se hacen en privado y con respeto, conforme al apartado 10.

#### 3. Estándar de vestimenta de la Empresa

3.1. El estándar de vestimenta de la Empresa es **{{COMPLIANCE_VS_ESTANDAR}}**:

[SI COMPLIANCE_VS_ESTANDAR = Formal]Saco con pantalón, falda o vestido de vestir; camisa o blusa de vestir; calzado cerrado de vestir. No se usan mezclilla, tenis, playeras ni sandalias.[FIN SI]

[SI COMPLIANCE_VS_ESTANDAR = Casual de negocios]Pantalón de vestir o tipo chino, falda o vestido; camisa, blusa, polo o suéter; calzado cerrado o abierto de vestir. El saco es opcional. No se usan mezclilla, tenis deportivos, playeras con estampados, bermudas ni sandalias de playa.[FIN SI]

[SI COMPLIANCE_VS_ESTANDAR = Casual]Se permiten mezclilla en buen estado, playeras sin mensajes ni estampados llamativos y tenis limpios. No se usan bermudas ni shorts, ropa de playa o de gimnasio, ni sandalias de playa.[FIN SI]

[SI COMPLIANCE_VS_ESTANDAR = Libre con mínimos]Cada persona elige su vestimenta, con las reglas comunes del apartado 4.[FIN SI]

[SI COMPLIANCE_VS_DIA_LIBRE ≠ vacío]3.2. Los días {{COMPLIANCE_VS_DIA_LIBRE}} aplica la vestimenta casual del apartado anterior, salvo cuando la persona atienda en persona a clientes, proveedores o público, en cuyo caso aplica el estándar de la Empresa.[FIN SI]

[SI COMPLIANCE_VS_PUESTOS_UNIFORME ≠ vacío]3.3. En los puestos con uniforme, el uniforme sustituye al estándar durante la jornada (apartado 7).[FIN SI]

#### 4. Reglas comunes

4.1. La ropa y el calzado se llevan limpios, en buen estado y adecuados a la tarea y al área de trabajo.

4.2. No se usan prendas, accesorios ni objetos con mensajes o imágenes ofensivos, discriminatorios, violentos u obscenos, ni que promuevan el consumo de alcohol, tabaco o drogas.

4.3. Mientras se atiende a clientes, proveedores o público[SI COMPLIANCE_VS_PUESTOS_UNIFORME ≠ vacío], o se porta el uniforme[FIN SI], no se usan prendas ni accesorios con propaganda electoral o partidista.

4.4. La identificación que entregue la Empresa se porta visible donde la Empresa lo indique.

#### 5. Apariencia personal

5.1. Los tatuajes, las perforaciones, el peinado, el color del cabello y el vello facial son decisión de cada persona, con los límites de este apartado.

5.2. Siempre que se esté en el trabajo:

a) el tatuaje, la prenda o el accesorio visible con contenido ofensivo, discriminatorio, violento u obsceno se cubre o se retira;

b) cuando lo exijan la seguridad o la higiene de la tarea, como el trabajo cerca de maquinaria, el manejo de alimentos o medicamentos o el ajuste del equipo de protección, el cabello se recoge, y los accesorios, las perforaciones o el vello facial se cubren, se retiran o se ajustan durante la tarea, conforme a las instrucciones del área.

[SI COMPLIANCE_VS_APARIENCIA = Cubrir en atención a terceros]5.3. En los puestos de {{COMPLIANCE_VS_PUESTOS_ATENCION}}, mientras se atiende en persona o por video a clientes, proveedores o público, los tatuajes visibles se cubren cuando la ropa del estándar o el uniforme lo permitan, y las perforaciones visibles distintas de aretes se retiran o se sustituyen por piezas discretas. Esta regla no prohíbe tenerlos, no aplica fuera de la atención y no aplica a las marcas de origen religioso, cultural o étnico, que se atienden conforme al apartado 8.[FIN SI]

#### 6. Seguridad e higiene

6.1. En las áreas y tareas que exigen ropa, calzado o equipo de protección, se usan los que indiquen las instrucciones de seguridad durante toda la tarea, aunque el estándar de vestimenta diga otra cosa.

6.2. Quien no cuente con la prenda de seguridad que exige su tarea no la inicia y avisa a su jefatura, que le proporciona la prenda o le asigna otra tarea mientras tanto.

[SI COMPLIANCE_VS_PUESTOS_UNIFORME ≠ vacío]
#### 7. Uniforme

7.1. Usan uniforme durante la jornada las personas trabajadoras de los puestos de {{COMPLIANCE_VS_PUESTOS_UNIFORME}}.

7.2. La Empresa entrega el uniforme mediante resguardo firmado. Al recibirlo, la persona revisa la talla y el estado de cada prenda, y elige la variante que prefiera entre las disponibles. Durante el embarazo puede pedir tallas de maternidad.

7.3. El uniforme se lleva limpio, completo y sin alteraciones, como cortes, parches o leyendas. Cualquier daño o pérdida se reporta a la jefatura el mismo día.

7.4. La reposición por desgaste se pide entregando la prenda desgastada. El daño o la pérdida se atienden conforme al Reglamento Interior de Trabajo.

7.5. El uniforme se usa solo en el trabajo y en el trayecto entre el domicilio y el trabajo. No se porta en actividades ajenas al trabajo.

7.6. Al terminar la relación de trabajo, o al cambiar a un puesto sin uniforme, la persona devuelve el uniforme a Recursos Humanos.
[FIN SI]

#### 8. Ajustes

8.1. Cualquier persona puede pedir un ajuste a este código por motivos de religión, salud, embarazo o lactancia, discapacidad, identidad o expresión de género, u origen étnico o cultural. El ajuste puede ser temporal o permanente.

8.2. La solicitud se presenta a Recursos Humanos en la Plataforma o en el formato de solicitud de ajuste. Nunca se pide un diagnóstico. Si el motivo es de salud, basta una constancia médica que indique la necesidad y su duración.

8.3. Recursos Humanos responde por escrito dentro de los {{COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE}} días hábiles siguientes. Mientras responde, la persona puede usar el ajuste pedido, salvo que choque con una regla de seguridad.

8.4. Si el ajuste choca con una regla de seguridad o higiene, Recursos Humanos busca primero una alternativa que sea segura, como otra prenda, otro material, otra forma de portarla u otra tarea. Solo puede negarlo si no hay alternativa, y la respuesta dice por qué.

8.5. El motivo del ajuste es confidencial. La jefatura solo conoce el ajuste que debe respetar.

#### 9. Instalaciones de clientes, viajes, eventos y videollamadas

9.1. En las instalaciones de un cliente se siguen además las reglas de vestimenta y seguridad del cliente que la Empresa haya comunicado, si son más estrictas que las de este código. Si una regla del cliente resulta discriminatoria, la persona lo informa a su jefatura o a Recursos Humanos, y la Empresa lo trata con el cliente.

9.2. En viajes de trabajo y eventos, la Empresa indica la vestimenta en la comisión o en la convocatoria. Si no la indica, aplica el estándar de la Empresa.

9.3. En las videollamadas con clientes, proveedores o público aplica el estándar de la Empresa en lo que sea visible. En las videollamadas internas aplican solo las reglas comunes del apartado 4.

#### 10. Cómo se observa y corrige un incumplimiento

10.1. La jefatura que advierta un incumplimiento lo comenta en privado con la persona, le explica qué regla no se cumple y cómo corregirlo.

10.2. Si se puede corregir en el momento, como cubrir, recoger o cambiar una prenda disponible, el asunto termina ahí.

10.3. Si no se puede corregir en el momento y no se trata de seguridad ni de higiene, la persona trabaja normalmente ese día y la jefatura registra en la Plataforma, el mismo día, una orientación. La orientación no es una medida disciplinaria, no forma parte del expediente disciplinario y se conserva {{COMPLIANCE_VS_MESES_ORIENTACION}} meses, solo para acreditar que la persona conocía la regla.

10.4. Si se trata de seguridad o higiene, se aplica el apartado 6.2.

10.5. Nadie es enviado a su casa por motivos de vestimenta.

10.6. Si la persona ya tiene una orientación vigente por la misma regla, o se niega a corregir, la jefatura lo informa a Recursos Humanos el mismo día, y Recursos Humanos decide si inicia el procedimiento disciplinario del Reglamento Interior de Trabajo. Si la negativa es a cubrir un contenido ofensivo o discriminatorio, Recursos Humanos puede iniciar el procedimiento sin esperar una segunda orientación.

10.7. Ninguna persona puede fotografiar ni grabar a otra para documentar un incumplimiento de este código, ni comentarlo frente a otras personas.

10.8. Quien considere que este código se le aplica de manera distinta que a las demás personas por su sexo, género, religión, origen, apariencia u otra condición puede presentar una queja[SI CANAL_DENUNCIAS ≠ vacío] por el canal de denuncias de la Empresa, {{CANAL_DENUNCIAS}}[FIN SI]. Presentarla nunca es motivo de represalia.

#### 11. Flexibilización temporal

11.1. Por clima, contingencia o temporada, la Empresa puede relajar el estándar de vestimenta mediante un aviso general que indique desde cuándo y hasta cuándo. El aviso no modifica este código.

#### 12. Difusión, firma y revisión

12.1. Este código se publica en la Plataforma y cada persona trabajadora lo firma. Es obligatorio desde su firma. Cada nueva versión se comunica y se firma de nuevo.

12.2. Las dudas sobre este código se consultan a Recursos Humanos.

12.3. La Empresa revisa este código cuando cambie el Reglamento Interior de Trabajo, cuando cambien las condiciones de seguridad de las áreas o cuando las orientaciones registradas muestren que una regla se aplica de forma desigual.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}
{{FIRMA_SELLO_EMPRESA}}

---

[Notas de diseño, no se imprimen:
- Correspondencia con el RIT: 1.1 y 12.1, arts. 4, 49 y 73; 1.3 y 6, art. 49 y conductas 29 y 30; 7.2 a 7.4, arts. 44 a 46 y 27; 10.6, conducta 13 y arts. 80 y 81; 7.5, conducta 21 (sin conducta propia); 10.7, conductas 36 y 39; 10.8, art. 74.
- W1: apartado 3 y COMPLIANCE_VS_ESTANDAR. W2: 2.1, 2.3, 7.2. W5: 6.2, 10.3, 10.5 y 10.6. W6: 12.1.
- W3 (usuario): 5.2 es la base común; 5.3 solo con «Cubrir en atención a terceros».
- W4 (usuario): ninguna mención del costo; sin venta de piezas extra; sin número de juegos.
- J6 (usuario): no se menciona si el tiempo de cambio de uniforme es jornada.
- 6.1 dice «durante toda la tarea» en lugar del «durante toda la jornada» del RIT (C14); es la lectura más favorable y la que se ejecuta.
- 10.3: la orientación no es una de las medidas del RIT; si se usara para agravar una medida, sería una medida fuera del catálogo. Solo acredita conocimiento.
- Antes de que la persona firme el código, la Plataforma solo permite registrar orientaciones; no ofrece iniciar el procedimiento por la conducta 13 (transitorio quinto).]

### VII.2 Solicitud y respuesta de ajuste al código de vestimenta (COMP-VA)

**SOLICITUD DE AJUSTE AL CÓDIGO DE VESTIMENTA**

{{PATRON_RAZON_SOCIAL}}

**Datos de la persona trabajadora**
Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}

**Solicitud**
Motivo (marque uno): ☐ Religión ☐ Salud ☐ Embarazo o lactancia ☐ Discapacidad ☐ Identidad o expresión de género ☐ Origen étnico o cultural
Ajuste que solicito: {{COMPLIANCE_VA_AJUSTE}}
Duración: ☐ Temporal, hasta el {{COMPLIANCE_VA_HASTA}} ☐ Permanente
[SI COMPLIANCE_VA_MOTIVO = Salud]Adjunto constancia médica que indica la necesidad y su duración, sin diagnóstico.[FIN SI]

Fecha de solicitud: {{COMPLIANCE_VA_FECHA_SOLICITUD}} · Firma: {{FIRMA_SELLO_TRAB}}

**Respuesta de Recursos Humanos**
☐ Autorizado como se solicitó
☐ Autorizado con esta alternativa: {{COMPLIANCE_VA_ALTERNATIVA}}
☐ No autorizado, porque choca con esta regla de seguridad o higiene y no existe una alternativa segura: {{COMPLIANCE_VA_MOTIVO_NEGATIVA}}

Fecha de respuesta: {{COMPLIANCE_VA_FECHA_RESPUESTA}} · Por Recursos Humanos: {{COMPLIANCE_VA_RESPONDE}} · {{FIRMA_SELLO_EMPRESA}}
Recibí la respuesta: {{FIRMA_SELLO_TRAB}}

El motivo de esta solicitud es confidencial. La jefatura solo conoce el ajuste autorizado.

[Notas de diseño, no se imprimen: la Plataforma valida la respuesta dentro de COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE días hábiles y avisa a RH un día antes del vencimiento; «No autorizado» exige el campo de motivo; el motivo y la constancia médica solo los ven RH y la persona; la jefatura ve el ajuste y su vigencia; el ajuste temporal vence solo y avisa a la persona 5 días antes. TRAB_NOMBRE, PUESTO, AREA, FIRMA_SELLO_TRAB y FIRMA_SELLO_EMPRESA son los que usa COMP-HS.]

---

## VIII. Impacto en el sistema

Ninguna de las variables nuevas existe en el diccionario (búsqueda de UNIFORME, VESTIM y _VS_ en la v1.28). Se pedirán a Axia Plataforma al cerrar el hilo.

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| COMPLIANCE_VS_ESTANDAR | Configuración propia de Axia Compliance | Lista | Formal / Casual de negocios / Casual / Libre con mínimos; por omisión, Casual de negocios; obligatoria para generar | Bloque del apartado 3.1 |
| COMPLIANCE_VS_DIA_LIBRE | Configuración propia | Lista múltiple de días de la semana | Puede quedar vacía | 3.2 |
| COMPLIANCE_VS_PUESTOS_UNIFORME | Configuración propia (selección de puestos del organigrama) | Lista de puestos | Puede quedar vacía; solo puestos vigentes | Apartado 7, 3.3 y las menciones condicionadas de 1.1, 2.1 y 4.3 |
| COMPLIANCE_VS_APARIENCIA | Configuración propia | Lista | Libre con límites / Cubrir en atención a terceros; por omisión, Libre con límites; al elegir la segunda, la Plataforma muestra el aviso de riesgo de VS-6 y exige COMPLIANCE_VS_PUESTOS_ATENCION | 5.3 |
| COMPLIANCE_VS_PUESTOS_ATENCION | Configuración propia (selección de puestos del organigrama) | Lista de puestos | Obligatoria si COMPLIANCE_VS_APARIENCIA = Cubrir en atención a terceros; si no, oculta | 5.3 |
| COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE | Configuración propia | Entero, días hábiles | De 1 a 10; por omisión, 5 | 8.3 y COMP-VA |
| COMPLIANCE_VS_MESES_ORIENTACION | Configuración propia | Entero, meses | De 6 a 24; por omisión, 12 | 10.3; tabla de conservación |
| COMPLIANCE_VS_VERSION, COMPLIANCE_VS_FECHA | Configuración propia (calculadas al publicar) | Texto y fecha | — | Encabezado |
| COMPLIANCE_VA_AJUSTE, COMPLIANCE_VA_HASTA, COMPLIANCE_VA_MOTIVO, COMPLIANCE_VA_ALTERNATIVA, COMPLIANCE_VA_MOTIVO_NEGATIVA, COMPLIANCE_VA_FECHA_SOLICITUD, COMPLIANCE_VA_FECHA_RESPUESTA, COMPLIANCE_VA_RESPONDE | Evento (solicitud de ajuste) | Texto, fecha y lista | Ver notas de COMP-VA | COMP-VA |

**Retiradas en el corte 2:** COMPLIANCE_VS_VENTA_PIEZAS_EXTRA y COMPLIANCE_VS_UNIFORME_JUEGOS (W4); COMPLIANCE_VS_HAY_UNIFORME (la condición se lee de COMPLIANCE_VS_PUESTOS_UNIFORME); PUESTO_UNIFORME (ya no se pide a Axia RH); COMPLIANCE_VS_CUBRIR_TATUAJES_PUBLICO (sustituida por COMPLIANCE_VS_APARIENCIA).

**Eventos y reglas:** registro de orientación (persona, regla del código, fecha, jefatura), con conservación de COMPLIANCE_VS_MESES_ORIENTACION meses y fuera del expediente disciplinario; aviso a RH cuando se registra una segunda orientación por la misma regla dentro de su vigencia; informe semestral a RH de orientaciones por regla, área y sexo, sin datos de cada persona; ningún cobro ni descuento por uniforme desde este código.

---

## IX. Lo que pido al Cerebro (encargos y registro, al cerrar el hilo)

- **Axia RH:** (a) alta de COMP-VS en el registro de políticas con acuse con firma, versión por versión, para la alerta del transitorio quinto y la conducta 21 (W6); (b) la tabla 9.1 liga la conducta 13 a COMP-VS; (c) C14 en la próxima versión del RIT; (d) que el resguardo del art. 44 pueda listar prendas de uniforme con talla y fecha de reposición, y que la devolución pendiente no bloquee el finiquito. Ya **no** se pide un atributo de puesto.
- **Axia Plataforma:** registro de las variables de VIII; formulario COMP-VA con acceso restringido al motivo; registro de orientaciones con su conservación; fila en la tabla de conservación; aviso de riesgo al elegir «Cubrir en atención a terceros».
- **Axia NOMs:** confirmar que la ropa que es equipo de protección queda en la NOM-017 y avisar si su análisis de riesgos fija reglas de cabello, vello facial o joyería que el código deba remitir.
- **Axia CYA:** fila de COMP-VS en el catálogo de capacitaciones: sin curso para todo el personal (basta la firma del código); guía breve para jefaturas sobre cómo observar sin discriminar y cómo registrar la orientación.
- **Registro:** orden de las políticas organizacionales (O1, por indicación del coordinador) y decisiones W1 a W6.

---

## X. Decisiones

### X.1 Estado

| # | Decisión | Estado |
|---|---|---|
| O1 | Orden de las cinco políticas | Se sigue el recomendado (vestimenta, fatiga, ergonomía, vehículos, viáticos) por indicación del coordinador del 22/12/2026; el usuario puede cambiarlo |
| W1 | Estándar elegido de cuatro opciones cerradas, con puestos con uniforme | **Aprobada por el usuario (22/12/2026)** con la recomendación |
| W2 | Reglas iguales sin distinción por sexo; variante de uniforme a elección | **Aprobada por el usuario (22/12/2026)** con la recomendación |
| W3 | Apariencia | **Decidida por el usuario (22/12/2026):** configurable por empresa (X.2) |
| W4 | Costo del uniforme | **Decidida por el usuario (22/12/2026):** no se menciona; sin venta de piezas extra |
| W5 | Qué pasa el día del incumplimiento | **Aprobada por el usuario (22/12/2026)** con la recomendación (orientación sin efectos; nadie es enviado a casa; reincidencia o negativa, procedimiento del Reglamento) |
| W6 | Acuse con firma | **Aprobada por el usuario (22/12/2026)** |

### X.2 Opciones de apariencia que puede elegir cada Empresa (W3)

| Opción | Qué agrega | Riesgo |
|---|---|---|
| Libre con límites (por omisión) | Solo la base común: cubrir contenido ofensivo; cubrir, recoger o retirar por seguridad o higiene | Bajo: es lo que validó la Suprema Corte |
| Cubrir en atención a terceros | En los puestos señalados y solo durante la atención, cubrir tatuajes visibles cuando la ropa lo permita y retirar o sustituir perforaciones distintas de aretes | Medio: no hay criterio que la respalde; se sostiene si se limita a cubrir, a esos puestos y a ese momento, y se aplica igual (VS-6) |

---

## XI. Pendientes de validación

- Criterio judicial vigente sobre la gratuidad del uniforme exigido (hoy, solo doctrina). Con W4 ya no afecta el texto.
- NOM-087-SCT-2-2017 (para el hilo de fatiga, no para este).
- Instrucciones de ajuste de respiradores (E8): dependen del equipo y del análisis de riesgos de Axia NOMs.
