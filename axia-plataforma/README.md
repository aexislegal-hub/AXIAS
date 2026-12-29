# Axia Plataforma — Funciones comunes de la familia Axia

Proyecto de claude.ai «AXIA PLATAFORMA». Reúne lo que no es materia de una línea sino de la página: usuarios y perfiles, firma electrónica, reglas generales de pantallas y documentos, notificaciones, bitácora y conservación. Usa la arquitectura y las convenciones de `base-comun/`.

Creado el 02/12/2026 por el Cerebro de Axia RH, a petición del usuario.

## Archivos

| Archivo | Contenido | Quién escribe |
|---|---|---|
| `instrucciones-del-proyecto.md` | Instrucciones del proyecto de claude.ai | Solo el Cerebro de Axia Plataforma |
| `arranque.md` | Pasos para configurar el proyecto y primer mensaje para el Cerebro | Solo el Cerebro de Axia Plataforma |
| `registro-de-decisiones.md` | Catálogo, alcance, decisiones (incluidas las heredadas de Axia RH) y pendientes | Solo el Cerebro de Axia Plataforma |
| `mapa.md` | Avance, inventario de perfiles en uso, dependencias, encargos por conversación y orden de trabajo | Solo el Cerebro de Axia Plataforma |
| `especificaciones/` | Especificaciones para programación de las funciones comunes (firma electrónica v1.5 con notas de Cerebro; usuarios, perfiles y accesos v1.25; reglas generales de pantallas y documentos v1.18; entrevista inicial v1.6; calendario común v1.2; plan anual de cumplimiento v1.9; componentes de campo v1.4; notificaciones v1.13; bitácora y conservación v1.14; corridas 4 a 7 de la plataforma) | Solo el Cerebro de Axia Plataforma |
| `revision-corrida-4.md`, `revision-corrida-5.md` y `revision-paquetes-1-a-8.md` | Respuestas a los reportes del programador | Solo el Cerebro de Axia Plataforma |
| `cortes/` | Copias de los cortes de las conversaciones del proyecto | Solo el Cerebro de Axia Plataforma |
| `encargos-para-axia-rh.md` | Lo que esta plataforma pide a Axia RH (cambios en sus documentos, avisos de cambios en variables que usan) | Cerebro de Axia Plataforma; el Cerebro de Axia RH solo marca los atendidos |

Las líneas piden cosas a la plataforma en `[su carpeta]/encargos-para-axia-plataforma.md`. El Cerebro de Axia Plataforma solo marca ahí cada encargo como atendido.

## Alcance (decisión del usuario del 02/12/2026)

| Entra a Axia Plataforma | Se queda en cada línea |
|---|---|
| Usuarios, perfiles, roles y permisos por pantalla; acceso por producto contratado; consultoría frente a cliente | Quién autoriza o resuelve cada evento de su materia (por ejemplo, la cadena de autorización de permisos de Axia RH) |
| Lista única de datos sensibles (`DATOS_SENSIBLES_ACCESO`) y sus reglas de acceso y bitácora | Qué datos de sus documentos son sensibles |
| Firma electrónica completa: tipos, verificación de identidad, firmantes de la Empresa (`FIRMANTES_EMPRESA`), e.firma del representante, sellos, bitácora, hoja de evidencias, NOM-151, paquete probatorio | Quién firma cada documento suyo y con qué forma (las filas de la tabla `FIRMA_EMPRESA_DOC` y la lista de firma autógrafa obligatoria), que la plataforma registra en su especificación |
| Reglas de pantalla y de documentos de todo el sistema (vista previa, «Descargar todos», PDF con la impresión del navegador, formato de moneda, solo se pregunta lo que el sistema no sabe, campos faltantes, concordancia de número) | Textos de sus documentos y sus pantallas de eventos |
| Notificaciones (correo, SMS, app), bitácora general y mecanismo de conservación de documentos | Plazos de conservación de sus documentos (tabla de conservación) |

**Base común.** Desde el 05/12/2026 (decisión del usuario) el diccionario único (`base-comun/diccionario-variables.md`) lo mantiene el Cerebro de Axia Plataforma, como Cerebro general: registra las variables de todas las líneas, que se las piden en `[su carpeta]/encargos-para-axia-plataforma.md`, y avisa a Axia RH antes de cambiar una variable que usan sus documentos. La arquitectura y convenciones y el contexto siguen a cargo del Cerebro de Axia RH.

## Estado al 02/12/2026

- Proyecto preparado: instrucciones, arranque, registro y mapa iniciales, con las decisiones heredadas de Axia RH (registro de Axia RH, secciones 2, 3, 4.9, 4.11 y 5.0).
- Firma electrónica: especificación v1.5 trasladada desde `axia-rh/especificaciones/`, con notas de Cerebro del 21 y 30/11/2026; corte del 21/11/2026 en `cortes/`.
- Usuarios y perfiles: por diseñar; el mapa trae el inventario de perfiles que ya usan los módulos.

## Estado al 05/12/2026

- Usuarios y perfiles: decidido en conversación (corte del 04/12/2026), con acceso por producto, acceso pericial, muro, bandeja de entrada y entrevista inicial; integrado al registro (secciones 7 y 8) y al mapa. Especificación para programación v1.2 en `especificaciones/usuarios-y-perfiles.md`.
- Reglas generales de pantallas y documentos: especificación v1.1 en `especificaciones/reglas-de-pantallas-y-documentos.md`.
- Firma electrónica: nota de Cerebro del 05/12/2026 (datos sensibles, sin copia al correo de la Persona Trabajadora, externos por enlace).
- El proyecto de claude.ai lee el registro y el mapa del repositorio; no hay copias aparte.

## Estado al 07/12/2026

- Calendario común y plan anual de cumplimiento: especificaciones v1.0 en `especificaciones/` (encargos de Axia NOMs del 02/12/2026); registro, sección 11.
- Contradicción C5 resuelta por el usuario (F-2 de Axia CYA).
- Plan anual v1.1 con resumen para juntas (decisión del usuario); componentes de campo v1.0; expedientes para inspección (reglas v1.4, 1.12).
- Notificaciones v1.0 (encargos de Axia NOMs y Axia RH).
- Bitácora general y conservación v1.0; con ella quedan especificadas todas las funciones comunes. Queda cerrar la firma electrónica (v1.6).
- Corrida 4 de funciones de la plataforma lista para cargar: `especificaciones/corrida-4-funciones-de-plataforma.md` (incluye notificaciones).
