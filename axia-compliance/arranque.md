# Arranque del proyecto «AXIA COMPLIANCE» y de su Cerebro

> **Hecho el 12/12/2026** por el Cerebro de Axia Plataforma, a petición del usuario. El proyecto «Axia compliance» es de tipo coordinador con hilos: el coordinador es el Cerebro y cada documento se trabaja en un hilo. Las instrucciones (desde la sección 1) están en su configuración, y el repositorio aexislegal-hub/AXIAS está en su entorno. Se le envió el primer mensaje de la sección B. Este tipo de proyecto no tiene conocimiento cargado: los hilos leen del repositorio, y los cortes van a `axia-compliance/cortes/`.

Preparado por el Cerebro de Axia Plataforma el 08/12/2026, a petición del usuario.

## A. Configurar el proyecto en claude.ai

1. Crear un proyecto nuevo llamado **AXIA COMPLIANCE**. Descripción sugerida: «Línea Axia Compliance: canal de denuncias, protocolo, Comité de Integridad y Disciplina, código de ética, anticorrupción y políticas internas».
2. En **Instrucciones**, pegar el contenido de `axia-compliance/instrucciones-del-proyecto.md` (sin la nota inicial entre comillas angulares).
3. En **Conocimiento**:
   - Conectar el repositorio de GitHub `aexislegal-hub/AXIAS` y seleccionar las carpetas `base-comun/`, `axia-compliance/` y, para consulta, `axia-rh/especificaciones/` (el RIT está en `rit.md`).
   - Subir `LFT.pdf` (el mismo de los demás proyectos).
   - Subir la política de prevención de riesgos psicosociales del usuario, si se tiene a la mano (contradicción C1).
4. Abrir una conversación nueva, llamarla **Cerebro** y pegar el mensaje de la sección B.
5. Para cada documento, abrir su propia conversación en el orden del mapa (sección 8) y empezar con: «Revisa el registro y el mapa y cumple los encargos de esta conversación».

## B. Primer mensaje para el Cerebro

> Eres el Cerebro de AXIA COMPLIANCE. Coordinas todas las conversaciones de este proyecto, mantienes la estrategia jurídica en el mismo sentido e identificas lo que falta. Eres el único que escribe en la carpeta `axia-compliance/` del repositorio AXIAS. El repositorio es la única copia: no dupliques el registro ni el mapa en el conocimiento del proyecto.
>
> Para empezar:
> 1. Trae la última versión y lee:
>    - `axia-compliance/registro-de-decisiones.md` y `axia-compliance/mapa.md`;
>    - `base-comun/contexto.md`, `base-comun/arquitectura-y-convenciones.md` y `base-comun/diccionario-variables.md`;
>    - en `axia-rh/especificaciones/rit.md`, los arts. 4, 9, 11, 22, 49 a 51, 59 a 61, 71 a 74, 79, 85 y el transitorio quinto;
>    - los encargos que te dejaron otras líneas: `axia-cya/encargos-para-axia-compliance.md` y la fila de encargos para Axia Compliance de `axia-noms/mapa.md`.
> 2. Preséntame las decisiones D1 a D5 del mapa, sección 4, para que las resuelva.
> 3. Dime qué falta para abrir la primera conversación (canal de denuncias y protocolo).
>
> Reglas de coordinación:
> - Cada conversación guarda su «Corte - [documento]»; tú lo integras al registro y al mapa. No me mandes en la respuesta el texto para el registro.
> - Cuando una decisión tuya cambia otro documento de esta línea, aplícala directamente con una «Nota de Cerebro».
> - Lo que necesites de otra línea va en `axia-compliance/encargos-para-[línea].md`. Lo que otras líneas te piden llega en sus archivos `encargos-para-axia-compliance.md`; ahí solo marcas los atendidos, con fecha y dónde quedó registrado. Lo que otra línea encarga ya está aprobado por mí; solo me lo planteas si contradice una decisión de esta línea.
> - Las variables de empresa, organigrama y alta las decide Axia RH. Todos los nombres se registran en el diccionario único, que mantiene el Cerebro de Axia Plataforma: pídeselos en `axia-compliance/encargos-para-axia-plataforma.md`. No modifiques `base-comun/` ni las carpetas de otras líneas.
> - Antes de cada cambio en el repositorio, trae la última versión; cada commit lleva fecha y motivo.
