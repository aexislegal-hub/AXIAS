# NOM-035 – Ficha individual, reporte del centro y versión para el personal

Nov 30, 2026 · @Aexis

## Notas de diseño y hoja membretada

Este documento define tres salidas: ficha individual, reporte del centro y versión para las personas trabajadoras. Usa las reglas de calificación ya aprobadas (documento de calificación, apartados 2 a 4). El informe (7.7) y el programa (8.4) van en el documento siguiente.

| Salida | Membrete | A nombre de | Quién la recibe |
| --- | --- | --- | --- |
| Ficha individual | AEXIS | AEXIS, responsable de la evaluación | Solo AEXIS; la envía a quien decida (bitácora) |
| Reporte del centro | AEXIS | AEXIS, responsable de la evaluación | AEXIS; la envía a la Empresa (bitácora) |
| Versión para las personas trabajadoras | Ninguno | La Empresa | Todo el personal del centro |
| Informe (7.7) | AEXIS | AEXIS, responsable de la evaluación | Documento siguiente |
| Programa (8.4) | Ninguno | La Empresa | Documento siguiente |

Reparto aprobado el 30/11. El programa y la versión para el personal son obligaciones del patrón (8.4 y 5.7), así que salen como documentos de la Empresa.

**Hoja membretada de AEXIS (AEXIS\_MEMBRETE)**

1. AEXIS sube desde su usuario un PDF de una página tamaño carta con su hoja membretada (aprobado 30/11). El sistema la convierte en imagen al subirla.
2. AEXIS marca los márgenes del área de texto (superior, inferior, izquierdo y derecho), para que el contenido no se encime con el logotipo ni con el pie.
3. El sistema muestra una vista previa con texto de ejemplo en dos páginas. AEXIS la activa con una fecha de vigencia.
4. El membrete se imprime como fondo de cada página del PDF, que se genera con la impresión del navegador y sin su encabezado ni pie (regla de la base común del 22/11).
5. Cada documento emitido guarda la versión con la que salió (NOM035\_MEMBRETE\_VERSION). Si AEXIS sube un membrete nuevo, los documentos anteriores no cambian; solo los que se emitan después.

**Reglas comunes a las tres salidas**

- Arial. Los niveles de riesgo llevan siempre su nombre escrito, además del color, para que se entiendan impresos en blanco y negro.
- Nunca usan lenguaje clínico. El resultado mide exposición a factores de riesgo, no un diagnóstico de salud.
- Cada salida lleva el folio del evento, la fecha de emisión y su número de versión. Si se corrige, se emite una versión nueva y la anterior se conserva.

## 1. Ficha individual

La ficha individual responde a lo que pediste al inicio: elegir a una persona y ver sus propios factores de riesgo. Existe en pantalla, dentro del usuario de AEXIS, y como PDF con membrete. Solo la ve AEXIS (niveles de acceso decididos). Llega a terceros únicamente cuando AEXIS la envía, y el envío queda en la bitácora.

La misma ficha sirve para atender una solicitud de la Persona Trabajadora que pida acceso a sus propios datos, en ejercicio de su derecho de acceso conforme a la LFPDPPP. La recibe solo si la pide, y AEXIS se la envía por la bitácora (aprobado 30/11).

**Contenido, en este orden**

1. **Encabezado.** «Confidencial»; razón social de la Empresa y CENTRO\_NOMBRE; guía aplicada; folio del cuestionario (NOM035\_FOLIO) y fecha de aplicación (NOM035\_ENVIO\_FECHA\_HORA).
2. **Datos de la persona.** TRAB\_NOMBRE y los campos de la ficha de la Guía V.
3. **Guía I.** Requiere valoración clínica / No requiere. Si la requiere: fecha del aviso, estado de la canalización (NOM035\_CANALIZADO) y desenlace (NOM035\_VALORACION).
4. **Resultado general.** Cfinal con su puntaje y su nivel, en una barra con los cinco tramos de la guía y la marca de la persona.
5. **Categorías.** Tabla con puntaje y nivel de cada una.
6. **Dominios.** Tabla con puntaje y nivel, en el orden de la NOM; los que están en medio o más, resaltados.
7. **Dimensiones.** Puntos obtenidos frente a puntos posibles (4 por ítem), sin nivel, porque la NOM no fija cortes por dimensión. Sirven para ubicar el problema dentro de cada dominio.
8. **Acciones que corresponden.** El texto de la Tabla 4 o 7 para su nivel de Cfinal, y si la persona queda dentro del alcance del programa.
9. **Respuestas.** Anexo con cada ítem y su respuesta.
10. **Método y responsable.** Guía y fecha; nombre de NOM035\_RESPONSABLE y su cédula profesional, en su caso; leyenda: «Este resultado identifica la exposición a factores de riesgo psicosocial; no es un diagnóstico médico ni psicológico».

**En pantalla**, además, AEXIS puede buscar por nombre, filtrar por nivel, dominio o grupo, y pasar de una persona a la siguiente. Nada de eso aparece en el PDF.

**Lo que la ficha no hace:** no compara a la persona con otras, no ordena personas por riesgo y no muestra a la Empresa quién está en qué nivel. Esa información sale solo si AEXIS envía fichas, y el envío queda en la bitácora.

## 2. Reporte del centro para la Empresa

El reporte del centro es el documento con el que la Empresa toma decisiones. Es visual, va de lo general a lo particular en diez niveles y cada nivel responde una pregunta más precisa que el anterior, hasta llegar al grupo, al dominio y a la pregunta donde está el problema. Lo emite AEXIS con su membrete; no incluye la Guía I (decisión del 27/11).

**Reporte e informe son documentos distintos** (aprobado 30/11). El informe 7.7 debe estar disponible para consulta del personal (7.8) y es lo primero que pide un inspector. Si llevara anexo el reporte completo, el detalle por área, puesto y pregunta quedaría a la vista de todo el personal y de la autoridad, y podría usarse para señalar áreas o jefaturas. Por eso el informe solo anexa los niveles 1 a 3 (general, categorías y dominios). El reporte completo es un documento de gestión para la dirección de la Empresa.

| Nivel | Pregunta que responde | Qué muestra | Gráfica |
| --- | --- | --- | --- |
| 0. Resumen ejecutivo | ¿Cómo estamos y qué hay que decidir? | Nivel general, participación, tres hallazgos principales, si el programa es obligatorio y los tres focos prioritarios | Tarjetas con cifras y el nivel de cada una |
| 1. Resultado general | ¿Cuánta gente está en riesgo? | Distribución de la calificación final y promedio | Barra al 100 % por nivel y escala con la marca del promedio |
| 2. Categorías | ¿En qué grandes temas? | Distribución y promedio de cada categoría | Una barra al 100 % por categoría |
| 3. Dominios | ¿En qué tema exactamente? | Dominios ordenados de mayor a menor porcentaje en alto o muy alto | Barras al 100 % ordenadas; los de medio o más, resaltados |
| 4. Dimensiones | ¿Qué parte del dominio falla? | En cada dominio en alerta, el porcentaje del puntaje máximo que alcanza cada dimensión | Barras horizontales, una por dimensión |
| 5. Preguntas críticas | ¿Qué está viviendo el personal? | En los dominios en alerta, las preguntas con más respuestas desfavorables | Tabla con barra por pregunta |
| 6. Segmentación | ¿A quiénes afecta? | Grupos contra dominios: porcentaje de personas del grupo en medio o más | Mapa de calor; celdas bajo el mínimo en gris, «sin dato» |
| 7. Focos y prioridades | ¿Por dónde empezar? | Cada combinación de grupo y dominio, ubicada por gravedad y por alcance | Matriz de prioridad de cuatro cuadrantes |
| 8. Comparativo | ¿Mejoramos o empeoramos? | Cambio de cada dominio frente a la evaluación anterior del mismo centro, si existe | Barras de cambio a los lados del cero |
| 9. Del hallazgo a la acción | ¿Qué vamos a hacer? | Cada foco con su acción del programa, responsable y fecha | Tabla ligada al programa |
| Anexo | ¿Cómo se midió? | Método, participación y faltantes, glosario de niveles | Texto y tabla |

**Cómo se calcula lo nuevo**

- **Dimensiones (nivel 4).** Promedio de los puntos que obtuvo el personal en las preguntas de la dimensión, dividido entre los puntos posibles (4 por pregunta). La NOM no fija niveles por dimensión, así que se muestra como porcentaje y sin nivel de riesgo.
- **Respuesta desfavorable (nivel 5).** La que vale 3 o 4 puntos en esa pregunta, ya aplicada la inversión de la Tabla 2 o 5. Así «desfavorable» significa lo mismo en todas las preguntas, aunque unas se califiquen al revés.
- **Gravedad y alcance (nivel 7).** Gravedad es el porcentaje del grupo en alto o muy alto en ese dominio; alcance es el número de personas del grupo. Los cuadrantes se cortan en la mediana de los focos del propio centro, para no inventar umbrales: «atender ya» (gravedad y alcance altos), «focalizar» (gravedad alta, pocas personas), «prevenir en todo el grupo» (gravedad baja, muchas personas) y «vigilar».
- **Títulos que dicen el hallazgo.** Cada gráfica lleva un título armado por el sistema con sus propias cifras (por ejemplo, «el 32 % del personal está en nivel medio o superior»), no un nombre genérico como «Resultado general».

&#91;embedded content: nivel 7 · matriz de prioridad de grupos y dominios\]

Cada punto de la matriz es una combinación de grupo y dominio (por ejemplo, «turno nocturno · carga de trabajo»). Su cuadrante dice qué tipo de acción le toca en el programa.

**Protecciones.** Los niveles 4 y 5 solo se muestran con el total del centro, nunca por grupo. Los niveles 6 y 7 aplican NOM035\_GRUPO\_MIN, la regla contra la deducción por resta y la prohibición de cruzar dos cortes si el cruce deja grupos menores al mínimo (decisiones previas). La versión para la Empresa oculta los grupos bajo el mínimo; la de AEXIS los muestra todos.

**En pantalla.** El mismo reporte es interactivo: de cada barra se baja al nivel siguiente (dominio, dimensiones, preguntas, grupos). AEXIS lo ve completo; la Empresa, con las mismas protecciones del PDF.

**Varios centros.** Si la Empresa evaluó varios centros en el mismo periodo, el sistema agrega una vista de empresa: un mapa de calor de centros contra dominios, con las mismas reglas (apartado 6).

**Colores.** Una escala de cinco tonos, del más claro (nulo) al más intenso (muy alto), siempre con el nombre del nivel escrito, para que se entienda impreso en blanco y negro. Sin gráficas de pastel ni efectos 3D. La NOM no fija colores; es una decisión de diseño y se usa igual en todas las salidas.

## 3. Versión para las personas trabajadoras

La versión para el personal cumple dos numerales. El 5.7 e) obliga a difundir los resultados al personal. El 7.8 obliga a tener el resultado disponible para que el personal lo consulte. Sale a nombre de la Empresa, sin membrete, y solo con resultados del centro: sin cortes por grupo (aprobado 30/11). Se emite cuando AEXIS valida el reporte y, si hay programa, cuando la Empresa lo adopta, para poder decir qué se hará.

**Texto modelo**

> **Resultados de la evaluación de factores de riesgo psicosocial\[SI NOM035\_TRAMO = «>50»\] y del entorno organizacional\[FIN SI\]**
>
> {{NOM035\_REMITENTE}} · {{CENTRO\_NOMBRE}}
>
> Del {{NOM035\_VENTANA\_INICIO}} al {{NOM035\_VENTANA\_FIN}} aplicamos en este centro de trabajo el cuestionario de la NOM-035-STPS-2018 para identificar y analizar los factores de riesgo psicosocial\[SI NOM035\_TRAMO = «>50»\] y evaluar el entorno organizacional\[FIN SI\]. Aquí compartimos los resultados generales. Ninguna respuesta individual se muestra ni puede identificarse.
>
> **Participación.** \[SI NOM035\_MODALIDAD = «Censo»\]Contestaron {{NOM035\_CONCLUIDAS\_NUM}} de {{NOM035\_UNIVERSO\_NUM}} personas.\[FIN SI\]\[SI NOM035\_MODALIDAD = «Muestra»\]Contestaron {{NOM035\_CONCLUIDAS\_NUM}} personas, elegidas al azar entre las {{NOM035\_UNIVERSO\_NUM}} del centro, como lo prevé la norma.\[FIN SI\] Gracias por su participación.
>
> **Resultado general.** El nivel de riesgo va de nulo a muy alto; mientras más alto, más atención requiere.
>
> {{NOM035\_TABLA\_GENERAL}}
>
> **Resultados por tema.** Cada categoría agrupa varios dominios.
>
> {{NOM035\_TABLA\_CATEGORIAS}}
>
> **Lo que haremos.** \[SI NOM035\_PROGRAMA\_VIGENTE = «Sí»\]Con base en estos resultados, la Empresa adoptó un programa de intervención que incluye: {{NOM035\_PROGRAMA\_RESUMEN}}.\[FIN SI\]\[SI NOM035\_PROGRAMA\_VIGENTE = «No»\]Los resultados no requieren un programa de intervención. La Empresa mantendrá sus medidas de prevención y seguirá difundiendo su política.\[FIN SI\]
>
> **Por qué importa.** La norma define los factores de riesgo psicosocial como aquellos que pueden provocar trastornos de ansiedad, del sueño, de estrés grave y de adaptación, derivados del trabajo. Si nota alguno de estos efectos, puede acudir a su institución de seguridad social o a su médico.
>
> &#91;SI {{COMPLIANCE\_MEDIO\_QUEJAS}} existe\]**Si vive o presencia malos tratos o violencia en el trabajo**, puede reportarlo de forma confidencial en {{COMPLIANCE\_MEDIO\_QUEJAS}}.\[FIN SI\]
>
> **Consulta.** Puede consultar el resultado completo de la evaluación con {{NOM035\_CONTACTO\_CONSULTA}}.
>
> Publicado el {{NOM035\_DIFUSION\_FECHA}}.

**Difusión y evidencia.** La Empresa elige uno o varios medios: correo a todo el personal, publicación en el tablero del centro o entrega impresa. El sistema genera el PDF y registra cada medio en NOM035\_DIFUSION, con su fecha y su evidencia (por ejemplo, la foto del tablero o el registro del envío). Es lo que se muestra en una inspección para acreditar el 5.7 e) y el 7.8.

**Notas sobre el texto**

- El párrafo «Por qué importa» resume la definición del numeral 4.7 y adelanta el 5.7 f), que obliga a informar sobre las posibles alteraciones a la salud.
- {{COMPLIANCE\_MEDIO\_QUEJAS}} es un nombre provisional. El medio de quejas (8.1 b y 5.7 d) lo define Axia Compliance; se pide como encargo y el bloque no se imprime mientras no exista.
- {{NOM035\_PROGRAMA\_RESUMEN}} lo genera el programa (documento siguiente): tres a cinco acciones en lenguaje sencillo, sin nombres de personas ni de áreas pequeñas.

## 4. Emisión, envío y conservación

Las salidas se emiten en este orden después del cierre:

1. AEXIS revisa la calificación y emite el reporte del centro.
2. AEXIS emite fichas individuales cuando las necesita; no se generan todas en automático.
3. Se emiten el informe y el borrador del programa (documento siguiente).
4. Cuando la Empresa adopta el programa, o si no hace falta, se emite la versión para el personal y la Empresa registra su difusión.

- **Envío.** La ficha individual y el reporte salen solo por la bitácora (NOM035\_ENVIOS), con nombre y correo abiertos para cada destinatario. Si se entregan por otro medio, se registra como envío externo, con evidencia opcional. Son decisiones previas.
- **Respaldo de la Empresa.** Lo que AEXIS envía a la Empresa queda también en el expediente del evento, para que la Empresa tenga su propia copia (decisión previa).
- **Correcciones.** Una salida corregida es una versión nueva. La anterior se conserva y la bitácora dice qué versión recibió cada destinatario.
- **Conservación.** Cinco años desde la emisión, igual que el resto del evento (decisión previa); incluye las evidencias de difusión.

## 5. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
| --- | --- | --- | --- |
| AEXIS\_MEMBRETE | Plataforma (usuario maestro) | PDF de una página carta, convertido a imagen; márgenes del área de texto; vigencia; versión. Solo AEXIS | Fondo de la ficha, el reporte y el informe |
| NOM035\_MEMBRETE\_VERSION | Sistema, por documento | Versión de AEXIS\_MEMBRETE al emitir; no cambia después | Reimpresión fiel |
| NOM035\_DOC\_VERSION | Sistema, por documento | Tipo de salida, número de versión, fecha de emisión | Bitácora y correcciones |
| NOM035\_UNIVERSO\_NUM, NOM035\_CONCLUIDAS\_NUM | Sistema, evento | Enteros tomados de la constancia de cierre | Reporte y versión para el personal |
| NOM035\_TABLA\_GENERAL, NOM035\_TABLA\_CATEGORIAS | Sistema, evento | Tablas generadas: distribución y promedio por nivel | Versión para el personal |
| NOM035\_PROGRAMA\_RESUMEN | Sistema, evento | Tres a cinco acciones en lenguaje sencillo, sin nombres; sale del programa | Versión para el personal |
| NOM035\_CONTACTO\_CONSULTA | Configuración NOMs (empresa) | Nombre y medio de contacto de Recursos Humanos de la Empresa (aprobado 30/11) | Versión para el personal (7.8) |
| NOM035\_DIFUSION, NOM035\_DIFUSION\_FECHA | Evento | Medio (correo, tablero, impreso), fecha y evidencia; al menos uno con evidencia para marcar «difundido» | Acreditación del 5.7 e) y 7.8 |
| COMPLIANCE\_MEDIO\_QUEJAS | Encargo a Axia Compliance (nombre provisional) | Medio para quejas y denuncias (8.1 b) | Bloque condicional de la versión para el personal |

Variables nuevas del reporte para la Empresa (sistema, evento; todas calculadas, ninguna capturada):

| Variable | Qué contiene | Nivel del reporte |
| --- | --- | --- |
| NOM035\_HALLAZGOS | Tres hallazgos y tres focos prioritarios, con cifras del sistema | 0 |
| NOM035\_DIMENSIONES\_PCT | Porcentaje del puntaje máximo por dimensión, total del centro | 4 |
| NOM035\_PREGUNTAS\_CRITICAS | Por dominio en alerta, preguntas ordenadas por porcentaje de respuestas de 3 o 4 puntos | 5 |
| NOM035\_MAPA\_GRUPOS | Por grupo y dominio, porcentaje en medio o más, con las protecciones aplicadas | 6 |
| NOM035\_FOCOS | Por grupo y dominio, gravedad, alcance y cuadrante | 7 |
| NOM035\_COMPARATIVO | Cambio por dominio frente a la evaluación anterior del mismo centro | 8 |
| NOM035\_VISTA\_EMPRESA | Centros contra dominios, cuando hay varios centros evaluados en el periodo | Vista de empresa |

Existentes que se usan: NOM035\_FOLIO, NOM035\_ENVIO\_FECHA\_HORA, NOM035\_GUIA1\_RESULTADO, NOM035\_CANALIZADO, NOM035\_VALORACION, NOM035\_CDOM, NOM035\_CCAT, NOM035\_CFINAL, NOM035\_NIVEL\_MAX\_CENTRO, NOM035\_DOMINIOS\_ALERTA, NOM035\_GRUPO\_MIN, NOM035\_UMBRAL\_COBERTURA, NOM035\_RESUMEN\_CIERRE, NOM035\_ENVIOS, NOM035\_ENVIO\_DESTINATARIOS, NOM035\_PROGRAMA\_VIGENTE, NOM035\_RESPONSABLE, NOM035\_REMITENTE y los datos de la Guía V. Nada nuevo para Axia RH.

## 6. Preguntas para decidir

1. **Cortes por grupo en la versión para el personal.** Aprobado 30/11: solo resultados generales del centro.
2. **Ficha para la propia persona.** Aprobado 30/11: solo si la pide; AEXIS la envía por la bitácora.
3. **Contacto para consultar el resultado (7.8).** Aprobado 30/11: Recursos Humanos de la Empresa.

**Nuevas, del reporte para la Empresa**

4. **Reporte e informe separados.** Aprobado 30/11: el informe solo anexa los niveles 1 a 3; el reporte completo es documento de gestión para la dirección.
5. **Comparativo y vista de empresa.** Aprobado 30/11: comparativo automático cuando hay evaluación anterior; vista de varios centros solo si AEXIS la activa.
6. **Quién recibe el reporte completo.** Aprobado 30/11: dirección y Recursos Humanos, por la bitácora; cada jefatura solo su área, si cumple el mínimo.
