# Prompt maestro para el programador — toda la familia Axia

Preparado por el Cerebro de Axia Plataforma el 23/12/2026 y actualizado el 29/12/2026. Sustituye a los prompts de las corridas 4, 5 y 6 y hace las veces del de la corrida 7. Se pega tal cual, desde la línea siguiente, y el mismo texto sirve para empezar y para continuar.

---

Vas a poner el software de Axia al día con todo lo que está decidido en el repositorio AXIAS (`aexislegal-hub/AXIAS`, rama `main`). Es mucho para una sola sesión: está dividido en diez paquetes, del 0 al 9. Trabaja **un paquete a la vez**, en orden.

## Antes de empezar

1. Trae la última versión de `main` de AXIAS y lee `PROGRAMACION.md`. Ese repositorio es de **solo lectura** para ti: no hagas commits, ramas ni pull requests ahí.
2. Busca `AVANCE-AXIA.md` en la raíz del repositorio del **software**.
   - Si existe, léelo y continúa en el primer paquete sin cerrar.
   - Si no existe, créalo y empieza por el paquete 0.
3. Al cerrar cada bloque, actualiza `AVANCE-AXIA.md`: paquete, archivo, versión cargada, casos que pasaron, casos que no y lo que quedó pendiente.

## Reglas

- **Qué texto manda.** La especificación vigente en `main` manda sobre los archivos de corrida, los registros, los mapas y los cortes. Si un archivo cita una versión anterior a la que está en `main`, usa la de `main`.
- **Notas de Cerebro.** Donde una Nota de Cerebro y el texto de la especificación difieran, manda la nota; entre dos notas, la más reciente.
- **Textos que se imprimen.** En Axia CYA y Axia Compliance están en `modelos/`; en Axia NOMs, en `especificaciones/anexos/`; en Axia RH y Axia REPSE, en sus especificaciones. Se programan literalmente. No corrijas la redacción jurídica. Las marcas `{{…}}` y `[SI …]` nunca se imprimen.
- **Respuestas a tus reportes.** Donde una respuesta de AEXIS dice «se corrige» o «cambia», manda sobre el texto de la especificación y sobre este prompt.
- **Lo ya programado** se verifica contra la especificación y se ajusta; no se rehace. Si la especificación trae tabla de cambios y sabes qué versión está cargada, aplica las filas posteriores. Si no lo sabes, compara con el texto completo.
- **Contradicciones.** Si dos especificaciones chocan, no elijas: deja ese punto sin programar, repórtalo con las secciones exactas y sigue con lo demás.
- **Variables.** Usa los nombres de `base-comun/diccionario-variables.md` (v1.42 o posterior). Si una especificación usa una variable que no está en el diccionario, usa el nombre que le da esa especificación y anótala en tu reporte.
- **Pantallas.** Las reglas generales de la plataforma aplican aunque la especificación de la línea no las mencione.
- **PDF.** Se usa la impresión del navegador, salvo los informes de los autodiagnósticos, que se generan en el servidor (reglas generales, 1.1).
- **Cifras legales.** Viven en tablas con vigencia y aprobación humana, nunca en el código ni en los textos.
- **Dependencias entre paquetes.** Si algo lee un dato de un paquete posterior, deja la lectura preparada, muestra el estado «sin dato» y anótalo. Cuando cierres ese paquete, corre los casos que cruzan los dos.
- **Producción.** Trabaja en ramas y en un ambiente de prueba, con datos ficticios. No publiques, no apliques migraciones en producción, no borres datos y no envíes correos ni SMS reales sin autorización expresa de AEXIS. Toda migración que elimine o convierta un dato lleva respaldo y forma de revertirla.

## Paquete 0. Inventario

No programes funciones nuevas en este paquete.

1. **Qué hay cargado.** Haz una tabla con cada archivo de los paquetes 1 a 8: versión vigente en `main`, versión cargada en el software y diferencia (al día, atrasado, sin programar o no se sabe). No des por hecha ninguna corrida anterior, tampoco la 6: compruébalo en el código.
2. **Corridas anteriores.** Revisa qué quedó sin aplicar de:
   - las corridas 4, 5 y 6 de la plataforma: `axia-plataforma/especificaciones/corrida-4-funciones-de-plataforma.md`, `axia-plataforma/especificaciones/corrida-5-funciones-de-plataforma.md` y `axia-plataforma/especificaciones/corrida-6-funciones-de-plataforma.md`;
   - las corridas de las líneas: `axia-rh/especificaciones/corrida-2-modulos-1-a-5.md`, `axia-rh/especificaciones/corrida-2-modulos-6-a-11.md`, `axia-rh/especificaciones/corrida-3-ajustes-plataforma-y-noms.md`, `axia-rh/especificaciones/corrida-4-modulos-axia-rh.md` y `axia-noms/especificaciones/corrida-4-axia-noms.md`;
   - las respuestas a tus reportes: `revision-corrida-4.md` y `revision-corrida-5.md` de `axia-plataforma/`, `axia-noms/` y `axia-cya/`; en Axia RH, `axia-rh/revision-corrida-5.md` y `axia-rh/especificaciones/corrida-5-modulos-axia-rh.md`, sección 1.

   Lo que falte y siga vigente entra en el paquete que le toque.
3. **Factibilidad.** Contesta las preguntas F-1 a F-4, F-6 y F-7 de `axia-plataforma/especificaciones/corrida-7-funciones-de-plataforma.md`, sección 3. La F-7 (plantillas por numeral) es la más importante, porque detiene dos funciones.
4. **Lo que tiene fecha.** Confirma que el editor de tablas globales funciona y que los salarios mínimos 2027 (`axia-rh/especificaciones/parametros/salarios-minimos-2027.md`) están cargados, con vigencia desde el 01/01/2027. Si falta, hazlo antes que cualquier otra cosa; es la única excepción a no programar en este paquete. AEXIS coteja las cifras con el DOF.

Entrega el inventario a AEXIS y sigue con el paquete 1 sin esperar respuesta, salvo que hayas encontrado un problema de acceso, de datos cruzados entre empresas o de pérdida de datos.

## Paquete 1. Base común y Axia Plataforma

Guía: `axia-plataforma/especificaciones/corrida-7-funciones-de-plataforma.md`. Antes, cierra lo que el inventario mostró pendiente de las corridas 4 a 6.

| Archivo | Versión |
|---|---|
| `base-comun/arquitectura-y-convenciones.md` | vigente |
| `base-comun/diccionario-variables.md` | 1.42 |
| `axia-plataforma/especificaciones/usuarios-y-perfiles.md` | 1.25 |
| `axia-plataforma/especificaciones/reglas-de-pantallas-y-documentos.md` | 1.18 |
| `axia-plataforma/especificaciones/notificaciones.md` | 1.13 |
| `axia-plataforma/especificaciones/calendario-comun.md` | 1.2 |
| `axia-plataforma/especificaciones/plan-anual-de-cumplimiento.md` | 1.9 |
| `axia-plataforma/especificaciones/bitacora-y-conservacion.md` | 1.14 |
| `axia-plataforma/especificaciones/componentes-de-campo.md` | 1.4 |
| `axia-plataforma/especificaciones/entrevista-inicial.md` | 1.6 |
| `axia-plataforma/especificaciones/firma-electronica.md` | 1.5 con notas |

De la sección 2 de la corrida 7 van aquí los puntos 1 a 6, 9, 10, 11, 15, 20, 30, 33 y 39. Los demás van en el paquete de su línea. Al terminar los días hábiles (punto 1), vuelve a correr los casos de plazos de todas las líneas ya programadas.

## Paquete 2. Axia RH

Índice y tablas de cambios: `axia-rh/especificaciones/README.md`.

| Archivo | Versión |
|---|---|
| `axia-rh/especificaciones/paquete-de-contratacion-variables.md` y `axia-rh/especificaciones/paquete-de-contratacion-version-final.txt` | cambios 1 a 48 |
| `axia-rh/especificaciones/rit.md` | 3.3 |
| `axia-rh/especificaciones/kit-de-ptu.md` | 1.6 |
| `axia-rh/especificaciones/modulo-4-terminacion.md` | 1.8 |
| `axia-rh/especificaciones/modulo-5-modificaciones.md` | 1.9 |
| `axia-rh/especificaciones/modulos-6-y-8-pagos-fonacot.md` | 1.2 |
| `axia-rh/especificaciones/modulo-9-jornada-prenomina.md` | 1.10 |
| `axia-rh/especificaciones/permisos-y-licencias.md` | 2.4 |
| `axia-rh/especificaciones/vacaciones-y-aguinaldo.md` y `axia-rh/especificaciones/vacaciones-y-aguinaldo-textos.md` | 1.5 |
| `axia-rh/especificaciones/cuadro-general-de-antiguedades.md` | 1.2 |
| `axia-rh/especificaciones/aviso-privacidad-reportes-qr.md` | 1.1 |
| `axia-rh/especificaciones/parametros/conservacion-axia-rh.md` | 1.2 |
| `axia-rh/especificaciones/parametros/plan-anual-axia-rh.md` | 1.2 |

De la corrida 7 van aquí los puntos 12, 14, 16, 19, 24 y 32. La parte de Axia Compliance de los puntos 19 y 32 se cierra en el paquete 6.

## Paquete 3. Axia NOMs

Índice y anexos: `axia-noms/especificaciones/README.md`. La forma de las pantallas la dan `axia-noms/especificaciones/corrida-1-experiencia-de-axia-noms.md` y `axia-noms/especificaciones/corrida-2-experiencia-de-axia-noms.md`; el fondo, cada especificación.

| Archivo | Versión |
|---|---|
| `axia-noms/especificaciones/NOM-030 - Especificación para programación.md` | 1.3 |
| `axia-noms/especificaciones/NOM-019 - Especificación para programación.md` | 1.2 |
| `axia-noms/especificaciones/NOM-017 - Especificación para programación.md` | 1.5 |
| `axia-noms/especificaciones/NOM-035 - Especificación para programación.md` | 1.5 |
| `axia-noms/especificaciones/NOM-037 - Especificación para programación.md` | 1.2 |
| `axia-noms/especificaciones/interfaz-con-axia-cya.md` | 1.4 |

## Paquete 4. Axia CYA

| Archivo | Versión |
|---|---|
| `axia-cya/especificaciones/Comisión mixta de capacitación - Especificación para programación.md` | 1.2 |
| `axia-cya/especificaciones/DNC - Especificación para programación.md` | 1.1 con notas |
| `axia-cya/especificaciones/Planes y programas - Especificación para programación.md` | 1.4 |
| `axia-cya/especificaciones/Gestión de cursos - Especificación para programación.md` | 1.1 |
| `axia-cya/especificaciones/Constancias y SIRCE - Especificación para programación.md` | 1.0 con notas |
| `axia-cya/especificaciones/Expediente único para inspección - Especificación para programación.md` | 1.0 con notas |
| `axia-cya/especificaciones/Capacitaciones que piden otras líneas - Axia CYA.md` | 1.7 |
| `axia-cya/especificaciones/Plan anual y conservación - Axia CYA.md` | 1.0 |

Las preguntas de los cursos PF-1, PF-2, VH-1, PA-1, TF-1, IN-1 e IN-2 están en `axia-compliance/cortes/Corte - Encargo de Axia CYA del 23-12-2026 (preguntas y eventos).md`; se cargan tal como están.

## Paquete 5. Axia Compliance: canal, Comité e investigación

El canal sigue el orden de la sección 2.1 de la corrida 6. Los textos ya están en `axia-compliance/modelos/`: genera los documentos con ellos.

| Orden | Archivo | Versión |
|---|---|---|
| 1 | `axia-compliance/especificaciones/Canal de denuncias y protocolo - Especificación para programación.md` | 1.12 |
| 2 | `axia-compliance/especificaciones/Comité de Integridad y Disciplina - Especificación para programación.md` | 1.4.1 |
| 3 | `axia-compliance/especificaciones/Procedimiento de investigación y resolución de faltas - Especificación para programación.md` | 1.5.2 |

De la corrida 7 van aquí los puntos 7, 8, 13, 28, 29 y 34, y del 26 la opción «La recibí de otra persona». **Empieza por el 34:** corrige que la persona señalada pueda ver la clave de una denuncia en su contra. Son los datos más delicados del sistema: ningún caso de acceso puede quedar sin pasar.

## Paquete 6. Axia Compliance: políticas

La carátula y los anexos comunes ya quedaron en el paquete 1. **Lee primero** `axia-compliance/especificaciones/Catálogo de políticas por cliente.md` (1.1): decide qué documentos se generan para cada empresa, y su pantalla del paquete se programa aquí.

| Orden | Archivo | Versión |
|---|---|---|
| 1 | `axia-compliance/especificaciones/Código de ética y política de integridad y anticorrupción - Especificación para programación.md` | 1.7 |
| 2 | `axia-compliance/especificaciones/Política de tecnologías de la información - Especificación para programación.md` | 1.6 |
| 3 | `axia-compliance/especificaciones/Política de registro de jornada - Especificación para programación.md` | 1.7 |
| 4 | `axia-compliance/especificaciones/Política de trabajo híbrido y jornada flexible - Especificación para programación.md` | 1.8 |
| 5 | `axia-compliance/especificaciones/Política de trabajo flexible - Especificación para programación.md` | 1.4 |
| 6 | `axia-compliance/especificaciones/Política de exámenes médicos y alcohol y drogas - Especificación para programación.md` | 1.5.1 |
| 7 | `axia-compliance/especificaciones/Código de vestimenta - Especificación para programación.md` | 1.3 |
| 8 | `axia-compliance/especificaciones/Política de prevención de la fatiga - Especificación para programación.md` | 1.3 |
| 9 | `axia-compliance/especificaciones/Política de vehículos - Especificación para programación.md` | 1.4.1 |
| 10 | `axia-compliance/especificaciones/Política de viáticos y traslados - Especificación para programación.md` | 1.3.1 |
| 11 | `axia-compliance/especificaciones/Política de puertas abiertas - Especificación para programación.md` | 1.1 |
| 12 | `axia-compliance/especificaciones/Política de prevención de riesgos psicosociales - Especificación para programación.md` | 1.0 |
| 13 | `axia-compliance/especificaciones/Cláusula de seguridad para contratistas - Especificación para programación.md` | 1.0.1 |

De la corrida 7 van aquí los puntos 21, 22, 23, 26, 27, 35, 36, 37 y 38, y se cierran el 19 y el 32. Las tablas de marcas («Qué puede cambiar cada cliente») no se programan todavía; ver «Lo que no entra».

## Paquete 7. Axia REPSE

Orden de lectura y notas: `axia-repse/especificaciones/README.md`. La corrida 7, sección 4, decía que esta línea no tenía especificaciones; ya las tiene y entran aquí, en la posición de **prestadora**.

| Orden | Archivo | Versión |
|---|---|---|
| 1 | `axia-repse/especificaciones/00-base-comun-axia-repse.md` | 1.7 |
| 2 | `axia-repse/especificaciones/F1-registro.md` | 1.3 |
| 3 | `axia-repse/especificaciones/F2-contratos.md`, junto con el catálogo de proveedores de `axia-repse/especificaciones/F3-contratante.md`, sección 2 | 1.8 |
| 4 | `axia-repse/especificaciones/F4-obligaciones-periodicas.md` | 1.7 |
| 5 | `axia-repse/especificaciones/F5-materialidad.md` | 1.4 |
| 6 | `axia-repse/especificaciones/F6-inspecciones.md` | 1.4 |

De la corrida 7 va aquí el punto 18.

## Paquete 8. Autodiagnósticos públicos

Los tres usan el mismo motor. Programa primero el de Axia NOMs y reutilízalo.

| Orden | Archivo | Versión |
|---|---|---|
| 1 | `axia-noms/especificaciones/Autodiagnóstico NOMs - Especificación para programación.md` | 1.0 |
| 2 | `axia-rh/especificaciones/autodiagnostico-rh-y-cya.md` | 1.4 |
| 3 | `axia-repse/especificaciones/F7-autodiagnostico.md` | 1.3 |

De la corrida 7 va aquí el punto 17. Son páginas públicas que reciben datos de prospectos: déjalas en prueba hasta que AEXIS autorice publicarlas.

## Paquete 9. Respuestas al reporte de los paquetes 1 a 8

Guía: `axia-plataforma/revision-paquetes-1-a-8.md`. Trabaja en su orden: bloque A (correcciones antes de publicar), bloque B (conexiones entre paquetes), bloque C (lo que falta) y las respuestas a las lecturas. Entrega un reporte al cerrar cada bloque y contesta en el primero las preguntas F-1 a F-4, F-6 y F-7. Lo que diga «Espera a…» queda como indica «Mientras tanto»; antes de cerrar el paquete, trae `main` y revisa si la línea ya lo publicó.

## Lo que no entra

| Pendiente | Mientras tanto |
|---|---|
| Firma con varios firmantes, firma de externos por enlace y firma con trazo en tableta | Papel y carga del escaneo en todo documento con dos o más firmantes. No amplíes la firma electrónica más allá de la v1.5 y sus notas |
| Proveedores de correo, SMS, verificación de identidad y NOM-151 | Correo y SMS en modo de prueba. `IDV_SERVICIO` y `NOM151_SERVICIO` se quedan en No |
| Cambios del cliente a las políticas y ajustes de la Empresa (corrida 7, puntos 25 y 31; tablas de marcas) | Espera a que AEXIS revise tu respuesta a la F-7. Los textos se generan con su versión base |
| Axia REPSE, posición de contratante (F3 completa, CC-1 y CC-2) | Segunda etapa. Solo entra el catálogo de proveedores |
| Validación automática con fuentes externas (SAT, IMSS, INFONAVIT, STPS) | Manual, con bitácora de quién la hizo |

Respeta también lo que cada especificación marque como pendiente o `[DEPENDE …]`: se programa lo que indica para mientras tanto.

## Al cerrar cada paquete

1. Corre los casos de prueba de cada especificación del paquete y los de la corrida 7 (sección 5) que le correspondan.
2. Vuelve a correr los casos de acceso, firma y datos sensibles de los paquetes anteriores que hayas tocado.
3. Entrega a AEXIS un solo documento, con el formato de tus reportes anteriores:
   - qué se programó y con qué versión de cada archivo;
   - casos que pasaron y casos que no, con el resultado obtenido;
   - qué no se pudo programar como está escrito y por qué;
   - reglas ambiguas o contradictorias, con archivo y sección;
   - lo que falta para publicar.
4. No avances si hay un caso de acceso, firma o datos sensibles sin pasar. Lo demás no te detiene: anótalo y sigue.

Empieza ahora: lee `PROGRAMACION.md`, busca `AVANCE-AXIA.md` y di en qué paquete vas.
