# Corte — Código de vestimenta

Hilo 9 de Axia Compliance (punto 6 del mapa, «Políticas organizacionales», orden D5) · Corte 1 · 22/12/2026 · Estado: **propuesta; pendiente de la decisión O1 (orden de las cinco políticas), de las decisiones W1 a W6 sobre el código de vestimenta y de la revisión final del usuario**.

**Encargo:** continuar con el punto 6 del orden de trabajo (mapa, sección 8): «Políticas organizacionales: vestimenta, vehículos, fatiga, ergonomía, viáticos». El mapa prevé cinco políticas; la regla es un documento por hilo (D5), así que este corte (a) ordena las cinco y propone cuál va primero (sección 0, decisión O1) y (b) arranca la primera recomendada, el **código de vestimenta**, con su alcance, sus documentos y las decisiones que necesito del usuario.

**Por qué este corte no trae todavía la redacción completa.** El orden es una decisión del usuario (O1). Si elige empezar por otra política, el análisis de vestimenta queda guardado para su turno y no se pierde trabajo de redacción. Con O1 y W1 a W6 resueltas, el corte 2 trae el texto completo de COMP-VS y de COMP-VA. La sección VII ya da la estructura apartado por apartado, para que las decisiones se tomen sabiendo dónde caen.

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

### 0.3 Orden recomendado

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

2. **No hay ley que regule la vestimenta; el riesgo jurídico está en la discriminación.** La Empresa puede fijar reglas de presentación por razones de seguridad, higiene, imagen frente a terceros y funciones del puesto. Lo que no puede es distinguir sin justificación por sexo, género, religión, origen étnico, discapacidad, embarazo o apariencia física (LFT, arts. 3o. y 133, fr. I [S]; LFPED, art. 1, fr. III, que incluye la apariencia física entre los motivos [S, texto vigente DOF 08/12/2023, lista de motivos sin cotejo literal: PV]). Una regla de vestimenta diferenciada por sexo, una prohibición genérica de tatuajes o la negativa a un símbolo religioso sin razón objetiva son el tipo de regla que hoy se pierde ante una queja.

3. **El criterio de la Suprema Corte sobre tatuajes ayuda a la Empresa, pero solo en un sentido.** En el ADR 4865/2018 (Primera Sala, 30/10/2019) la Corte reconoció que portar un tatuaje está protegido por el libre desarrollo de la personalidad y la libertad de expresión, y validó el despido de un trabajador que se negó a cubrir un tatuaje de contenido de odio, porque la empresa actuó de forma gradual (primero pidió cubrirlo) y la medida protegía la dignidad de sus compañeros [V: resumen oficial de la SCJN]. La lección operativa es doble: (a) la Empresa sí puede exigir cubrir contenido ofensivo o discriminatorio; (b) la Corte no validó prohibiciones generales por imagen, y la sentencia dice expresamente que no prejuzga otros contextos. El código debe reflejar las dos cosas (VS-6, W3).

4. **El uniforme que exige la Empresa lo paga la Empresa.** La obligación de proporcionar los instrumentos de trabajo (LFT, art. 132, fr. III) se ha entendido aplicable al uniforme que la Empresa exige [S: doctrina laboral; no identifiqué hoy un criterio judicial vigente que lo diga literalmente: PV]. Cobrarlo, descontarlo o condicionar el finiquito a su devolución choca con la prohibición general de descuentos (LFT, art. 110 [S]) y con los arts. 27, 44 a 46 del RIT. El código debe dejar el costo a cargo de la Empresa y limitar cualquier cobro a piezas extra pedidas voluntariamente (W4).

5. **El problema práctico no es redactar la regla: es aplicarla el día que alguien llega mal vestido.** La reacción habitual (mandarlo a su casa y descontarle el día) es una suspensión sin procedimiento y un descuento no permitido. El código debe dar a la jefatura una ruta de corrección inmediata sin efectos disciplinarios, separar los casos de seguridad (donde sí se impide la tarea, pero no se descuenta el salario) y llevar la reincidencia a la conducta 13 por el procedimiento del Reglamento (W5).

6. **El límite con el equipo de protección personal debe quedar claro.** La ropa de trabajo que es equipo de protección (ropa ignífuga, alta visibilidad, calzado de seguridad) la rigen la NOM-017-STPS-2024 y el análisis de riesgos de Axia NOMs, y su incumplimiento son las conductas 29 y 30, no la 13. El código no repite esas reglas: remite a ellas y solo regula la vestimenta que no protege de un riesgo (VS-7).

7. **Decisión del usuario que este código respeta (J6, 21/12/2026).** El usuario pidió no decir al personal que el tiempo para ponerse el uniforme o el equipo de protección es tiempo de jornada. El código no toca ese tema. El RIT, art. 9, no cambia.

8. **Lo que sale para otras líneas** (sección IX): alta de COMP-VS en el registro de políticas con acuse con firma y un atributo de puesto «usa uniforme» (Axia RH); variables y formulario de ajuste (Axia Plataforma); confirmación del límite con la NOM-017 (Axia NOMs); una guía breve para jefaturas en el catálogo de capacitaciones (Axia CYA).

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
| LFPED, art. 1, fr. I y III | Ajustes razonables (definidos para personas con discapacidad); discriminación, con la apariencia física entre los motivos | Ruta de ajustes (VS-9, COMP-VA) y límites a la regla de apariencia (VS-6) | [S] texto vigente DOF 08/12/2023; [PV] cotejo literal de la lista de motivos |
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
- **Cambio:** la Empresa elige un estándar de un catálogo cerrado (COMPLIANCE_VS_ESTANDAR): formal, casual de negocios, casual, o libre con mínimos. Cada uno tiene una descripción corta y verificable. Con día de vestimenta libre opcional (COMPLIANCE_VS_DIA_LIBRE).
- **Por qué:** el modelo es genérico (convención del proyecto: sin giros). Un texto único no sirve igual a un despacho y a una planta; un texto libre del cliente pierde el control de calidad.

### VS-4. Reglas comunes a todos los estándares [REC]
- **Cambio:** ropa limpia y en buen estado; sin mensajes o imágenes ofensivos, discriminatorios, violentos u obscenos, ni que promuevan el consumo de alcohol o drogas; calzado adecuado a la tarea y al área; identificación visible donde la Empresa la entregue.
- **Por qué:** son las reglas que se pueden verificar a simple vista y justificar sin discusión.

### VS-5. Reglas iguales y variantes de uniforme a elección (W2) [OBL de fondo; EST en la forma]
- **Cambio:** ninguna regla distingue por sexo. El uniforme tiene variantes (por ejemplo, pantalón o falda, corte recto o entallado) que la persona elige. Nunca se exige maquillaje, tacón, falda ni un largo de cabello por sexo.

### VS-6. Apariencia personal: tatuajes, perforaciones, cabello y barba (W3) [EST]
- **Cambio (recomendado):** libres, con dos límites: (a) contenido visible ofensivo, discriminatorio, violento u obsceno se cubre siempre; (b) por razón objetiva de seguridad o higiene (maquinaria, manejo de alimentos o medicamentos, ajuste del equipo de protección) se cubre, se recoge o se retira durante la tarea, conforme a las instrucciones del área.

### VS-7. Límite con el equipo de protección personal [OBL]
- **Cambio:** la ropa y el calzado que forman parte del equipo de protección se rigen por las instrucciones de seguridad de la Empresa y la norma aplicable; el código no los regula. Si una regla del código choca con una de seguridad, prevalece la de seguridad.

### VS-8. Uniforme (W4) [OBL el costo; EST el resto]
- **Cambio:** solo se genera si algún puesto usa uniforme (COMPLIANCE_VS_HAY_UNIFORME). La Empresa lo entrega sin costo con resguardo; dotación inicial de COMPLIANCE_VS_UNIFORME_JUEGOS juegos (2 por omisión, para que siempre haya uno limpio) [REC]; reposición por desgaste entregando la pieza usada; tallas de maternidad sin costo; uso solo en el trabajo y en el trayecto, sin conductas que dañen la imagen de la Empresa mientras se porta; devolución al terminar la relación, sin condicionar el pago del finiquito. Piezas extra: según W4.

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
| E1 | Llega sin uniforme porque el suyo está sucio o dañado | Orientación; si hay repuesto, se le presta; si no, trabaja con su ropa ese día sin descuento. Si el uniforme se dañó, reposición por el resguardo; si hay negligencia, el Reglamento |
| E2 | Se niega a cubrir un tatuaje con contenido de odio | Orientación por escrito con plazo para cubrirlo (gradualidad, ADR 4865/2018); si persiste, RH inicia el procedimiento por la conducta de vestimenta y, si el contenido agrede a compañeros, valora la conducta de violencia o discriminación del catálogo. Si hay queja de una persona agredida, va por el canal de denuncias |
| E3 | Persona que usa velo o turbante en un área con maquinaria | Ajuste COMP-VA: alternativa segura (prenda ajustada, material compatible, metida en el equipo); solo si no hay alternativa, reasignación de tarea sin pérdida de salario |
| E4 | Persona trans que usa la variante de uniforme acorde con su identidad | Permitido sin documento (W2); una objeción de compañeros o de la jefatura se atiende como posible discriminación |
| E5 | Embarazo: el uniforme ya no ajusta | Talla de maternidad o prenda alternativa sin costo; no es incumplimiento |
| E6 | Jefatura que solo observa a mujeres por el largo de la falda | La revisión agregada de orientaciones (II.2.3) lo muestra; la persona puede usar el canal de denuncias; la jefatura recibe la guía de aplicación |
| E7 | Cliente que exige a su personal un código más estricto | Se aplica si la Empresa lo comunicó y no es discriminatorio (VS-12) |
| E8 | Barba y respirador de ajuste facial | Regla de seguridad del equipo de protección (VS-7): se sigue la instrucción del área conforme al fabricante del equipo [PV caso por caso]; si no puede cumplirse por motivo religioso o de salud, ajuste COMP-VA con alternativa (otro tipo de respirador) |
| E9 | Renuncia sin devolver el uniforme | Se le pide devolverlo; el finiquito se paga completo; un descuento solo procede con su reconocimiento y dentro de la ley, por la ruta del Reglamento |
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

## VII. Estructura propuesta de COMP-VS y COMP-VA (la redacción va en el corte 2)

### VII.1 COMP-VS, Código de vestimenta

1. Objeto y a quién aplica (VS-1).
2. Reglas para aplicar este código (VS-2).
3. Estándar de vestimenta de la Empresa: un bloque por valor de `{{COMPLIANCE_VS_ESTANDAR}}`, y `[SI COMPLIANCE_VS_DIA_LIBRE ≠ vacío]` el día de vestimenta libre `[FIN SI]` (VS-3).
4. Reglas comunes (VS-4).
5. Apariencia personal (VS-6, según W3).
6. Seguridad e higiene (VS-7).
7. `[SI COMPLIANCE_VS_HAY_UNIFORME = Sí]` Uniforme: puestos `{{COMPLIANCE_VS_PUESTOS_UNIFORME}}`, entrega, dotación, cuidado, reposición, maternidad, uso, piezas extra según W4, devolución `[FIN SI]` (VS-8).
8. Ajustes (VS-9).
9. Instalaciones de clientes, viajes, eventos y videollamadas (VS-12).
10. Cómo se observa y corrige un incumplimiento (VS-10 y VS-11, según W5).
11. Flexibilización temporal (VS-13).
12. Vigencia, versión, acuse y dudas (VS-14).

### VII.2 COMP-VA, Solicitud y respuesta de ajuste al código de vestimenta

Una página. Solicitud: nombre, puesto, motivo (lista cerrada, sin detalle sensible), ajuste pedido, duración (temporal con fecha o permanente), constancia de necesidad si es por salud (sin diagnóstico). Respuesta: autorizado, autorizado con alternativa o negado con el motivo y la regla de seguridad que lo impide; fecha; firma de RH y de la persona. Datos sensibles: acceso solo de RH y la persona; la jefatura recibe solo el ajuste que debe respetar, no el motivo.

---

## VIII. Impacto en el sistema

Ninguna de estas variables existe hoy en el diccionario (búsqueda de UNIFORME, VESTIM y _VS_ en la v1.28). Se piden por encargo a Axia Plataforma al cerrar el hilo; la de puesto la decide Axia RH.

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| COMPLIANCE_VS_ESTANDAR | Configuración propia de Axia Compliance | Lista | Formal / Casual de negocios / Casual / Libre con mínimos; por omisión, Casual de negocios | Bloque del apartado 3 |
| COMPLIANCE_VS_DIA_LIBRE | Configuración propia | Lista múltiple de días de la semana | Puede quedar vacía | Párrafo del día libre (apartado 3) |
| PUESTO_UNIFORME | Organigrama (decide Axia RH) | Sí/No | Obligatorio al crear o versionar un puesto; por omisión, No | Calcula las dos siguientes |
| COMPLIANCE_VS_HAY_UNIFORME | Calculada | Sí/No | Sí si algún puesto con personas activas tiene PUESTO_UNIFORME = Sí | Apartado 7 completo |
| COMPLIANCE_VS_PUESTOS_UNIFORME | Calculada | Texto (lista de puestos) | Puestos con PUESTO_UNIFORME = Sí | Apartado 7 |
| COMPLIANCE_VS_UNIFORME_JUEGOS | Configuración propia | Entero | De 1 a 5; por omisión, 2 | Apartado 7 |
| COMPLIANCE_VS_VENTA_PIEZAS_EXTRA | Configuración propia | Sí/No | Por omisión, No; solo visible si COMPLIANCE_VS_HAY_UNIFORME = Sí | Párrafo de piezas extra (W4) |
| COMPLIANCE_VS_DIAS_RESPUESTA_AJUSTE | Configuración propia | Entero, días hábiles | De 1 a 10; por omisión, 5 | Apartado 8 y COMP-VA |
| COMPLIANCE_VS_MESES_ORIENTACION | Configuración propia | Entero, meses | De 6 a 24; por omisión, 12 | Apartado 10; tabla de conservación |

Si el usuario elige la opción B de W3, se agrega COMPLIANCE_VS_CUBRIR_TATUAJES_PUBLICO (configuración propia, Sí/No, por omisión No), que activa un párrafo del apartado 5.

---

## IX. Lo que pido al Cerebro (encargos y registro, al cerrar el hilo)

- **Axia RH:** (a) alta de COMP-VS en el registro de políticas con acuse con firma, versión por versión, para la alerta del transitorio quinto y la conducta 21; (b) atributo PUESTO_UNIFORME en el organigrama; (c) la tabla 9.1 liga la conducta 13 a COMP-VS; (d) C14 en la próxima versión del RIT; (e) confirmar que el resguardo del art. 44 puede listar piezas de uniforme con talla y fecha de reposición.
- **Axia Plataforma:** registro de las variables de VIII; formulario COMP-VA con acceso restringido al motivo; registro de orientaciones con su plazo de conservación; fila en la tabla de conservación.
- **Axia NOMs:** confirmar que la ropa que es equipo de protección queda en la NOM-017 y avisar si su análisis de riesgos fija reglas de cabello, barba o joyería que el código deba remitir.
- **Axia CYA:** fila de COMP-VS en el catálogo de capacitaciones: sin curso para todo el personal (basta la comunicación con acuse); guía breve para jefaturas sobre cómo observar sin discriminar y cómo registrar la orientación.
- **Registro:** fila de políticas organizacionales con el orden O1; decisiones W1 a W6.

---

## X. Decisiones que pido al usuario

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| **O1** | Orden de las cinco políticas organizacionales | A: vestimenta, fatiga, ergonomía, vehículos, viáticos · B: vehículos y viáticos primero · C: fusionar ergonomía y fatiga | **A** (sección 0) |
| **W1** | Cómo se fija el estándar de vestimenta | A: la Empresa elige uno de cuatro estándares cerrados, con uniforme por puesto · B: un texto único para todos los clientes · C: texto libre que redacta cada cliente | **A**: sirve a cualquier giro sin perder control de calidad |
| **W2** | Reglas iguales para todas las personas, sin distinción por sexo, con variantes de uniforme a elección | A: sí · B: reglas por sexo | **A**. La B es la regla que más se pierde en una queja por discriminación (LFT, arts. 3o. y 133, fr. I) |
| **W3** | Tatuajes, perforaciones, cabello y barba | A: libres, salvo contenido ofensivo (siempre se cubre) o razón de seguridad o higiene · B: además, la Empresa puede exigir cubrir tatuajes visibles en puestos de atención al público | **A**. La B es defendible si solo pide cubrir y no prohíbe, pero el ADR 4865/2018 no la respalda y abre la discusión de apariencia física |
| **W4** | Piezas extra de uniforme | A: se pueden comprar solo a petición escrita y voluntaria, con pago directo o descuento autorizado dentro del art. 110 · B: no se venden; la Empresa repone por desgaste | **A**, desactivada por omisión (COMPLIANCE_VS_VENTA_PIEZAS_EXTRA = No) |
| **W5** | Qué pasa el día del incumplimiento | A: orientación registrada sin efectos; en seguridad, no se inicia la tarea y se reasigna o se da el equipo, sin descuento; reincidencia o negativa, procedimiento del Reglamento · B: además, enviar a casa a cambiarse y descontar el tiempo | **A**. La B es una suspensión sin procedimiento y un descuento que el art. 110 no permite |
| **W6** | Tipo de acuse | A: firma, versión por versión · B: lectura | **A**: el RIT lo agrupa con el código de ética y la política anticorrupción, que van con firma, y la conducta 13 necesita prueba sólida |

---

## XI. Pendientes de validación

- Cotejo literal de la lista de motivos de la LFPED, art. 1, fr. III (texto vigente DOF 08/12/2023).
- Criterio judicial vigente sobre la gratuidad del uniforme exigido (hoy, solo doctrina).
- Si la compra voluntaria de una pieza extra encuadra en el art. 110, fr. I, LFT.
- NOM-087-SCT-2-2017 (para el hilo de fatiga, no para este).
- Instrucciones de ajuste de respiradores (E8): dependen del equipo y del análisis de riesgos de Axia NOMs.
