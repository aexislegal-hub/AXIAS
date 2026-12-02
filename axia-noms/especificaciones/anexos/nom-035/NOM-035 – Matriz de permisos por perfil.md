# NOM-035 – Matriz de permisos por perfil

Nov 30, 2026 · @Aexis

## Principios

Cada perfil ve solo lo que necesita para cumplir su parte de la NOM. La Empresa ve personas solo para impulsar la participación y para canalizar; los resultados de cada persona los ve únicamente AEXIS (decisión previa).

1. **Datos individuales, solo AEXIS.** Respuestas, fichas individuales y la versión del reporte con todos los grupos son de AEXIS. Salen a otra persona solo por la bitácora de envíos.
2. **La Empresa ve estados, nunca respuestas.** Sabe quién concluyó y quién no, para cumplir el 6.3 y probar que convocó, pero no qué contestó nadie.
3. **Grupos protegidos.** Todo resultado por grupo que ve la Empresa respeta NOM035\_GRUPO\_MIN y las reglas contra resta y cruce.
4. **Nadie presiona las respuestas.** Las jefaturas no ven quién de su equipo falta por contestar. La NOM pide evitar conducir, persuadir o dirigir respuestas (II.2 b 6 y III.2 b 6), y una lista de pendientes en manos del jefe directo empuja en esa dirección.
5. **Registro de accesos** (buena práctica; deber de seguridad de la LFPDPPP). Cada vez que alguien abre o descarga una ficha individual, el reporte completo o datos de canalización, el sistema guarda quién, qué y cuándo (NOM035\_BITACORA\_ACCESOS).

**Leyenda de la matriz:** **E** edita o ejecuta · **V** ve · **V¹** ve con protecciones (solo su área y solo grupos que cumplen el mínimo) · **A** aprueba o firma · **—** sin acceso.

## 1. Perfiles

| Perfil | Quién es | Quién lo asigna |
| --- | --- | --- |
| AEXIS administración | Usuario maestro de AEXIS: hoja membretada, catálogos, umbrales, asignación de consultores | AEXIS |
| AEXIS responsable | Consultor de AEXIS asignado a la Empresa; es NOM035\_RESPONSABLE | AEXIS administración |
| Recursos Humanos | Administrador del cliente; también contacto de consulta (7.8) | AEXIS, a propuesta de la Empresa |
| Dirección | Dirección general o representante de la Empresa | AEXIS, a propuesta de la Empresa |
| Jefatura | Responsable de un área del organigrama | Recursos Humanos |
| Contacto de canalización | NOM035\_CONTACTO\_CANALIZACION | Configuración NOMs |
| Responsable de acción | Quien ejecuta una acción del programa | La Empresa, al adoptar el programa |
| Validador de salud | Profesional de la salud de la Empresa que valida el programa, si no lo valida AEXIS | AEXIS |
| Persona Trabajadora | Cada persona del universo | Automático, con su acceso temporal |

Una persona puede tener varios perfiles; recibe la suma de sus permisos. Si quien es contacto de canalización es también jefe directo de alguien con Guía I positiva, el sistema avisa a AEXIS para que valore designar otro contacto en ese caso.

## 2. Matriz

En la matriz, «AEXIS» es el responsable asignado; AEXIS administración tiene, además, lo que se marca como suyo. Las columnas de la Empresa son RH (Recursos Humanos), Dirección, Jefatura y Canalización; «Persona» es la Persona Trabajadora.

**Configuración y evento**

| Función | AEXIS | RH | Dirección | Jefatura | Canalización | Persona |
| --- | --- | --- | --- | --- | --- | --- |
| Configuración NOMs de la NOM-035 | E | V | V | — | V | — |
| Carga de plantilla (modalidad 2) | E | E (entrega) | — | — | — | — |
| Constancia de plantilla | V | A | V | — | — | — |
| Alta, apertura, prórroga, cierre y reapertura del evento | E | V | V | — | — | — |
| Sorteo de la muestra | E | V | — | — | — | — |
| Hoja membretada, catálogo de acciones, umbrales, numerales | E (administración) | — | — | — | — | — |

**Aplicación**

| Función | AEXIS | RH | Dirección | Jefatura | Canalización | Persona |
| --- | --- | --- | --- | --- | --- | --- |
| Estado de cada persona (avance) | V | V | Conteos | — | — | Solo el suyo |
| Marcar justificadas | V | E | — | — | — | — |
| Recordatorios manuales | E | — | — | — | — | — |
| Contestar | — | — | — | — | — | E (el suyo) |
| Respuestas individuales | V | — | — | — | — | Hasta enviar |
| Constancias de aceptación y de negativa | V | V | — | — | — | V (la suya) |
| Aplicación asistida | E | — | — | — | — | — |

**Guía I y canalización**

| Función | AEXIS | RH | Dirección | Jefatura | Canalización | Persona |
| --- | --- | --- | --- | --- | --- | --- |
| Aviso «requiere valoración clínica» (sin respuestas) | V | — | — | — | V | — |
| Abrir Guía I individual fuera de la ventana | E | E | — | — | — | — |
| Registrar canalización y desenlace (NOM035\_VALORACION) | V | — | — | — | E | — |
| Registro del 5.8 c) | V | — | — | — | V | — |

**Resultados**

| Función | AEXIS | RH | Dirección | Jefatura | Canalización | Persona |
| --- | --- | --- | --- | --- | --- | --- |
| Ficha individual | E | — | — | — | — | La suya, si la pide |
| Reporte, versión AEXIS (todos los grupos) | E | — | — | — | — | — |
| Reporte, versión Empresa | E | V | V | V¹ | — | — |
| Informe 7.7 | E y A (firma) | V | V | V | — | Consulta con RH (7.8) |
| Versión para el personal | E | V y difunde | V | V | V | V |
| Bitácora de envíos | E | — | — | — | — | — |
| Registro de accesos | V | — | — | — | — | — |

**Programa**

| Función | AEXIS | RH | Dirección | Jefatura | Canalización | Persona |
| --- | --- | --- | --- | --- | --- | --- |
| Borrador de la IA y validación | E y A | — | — | — | — | — |
| Cambios al programa antes de adoptarlo | E | E | E | — | — | — |
| Adopción y firma | V | V | A (firma) | — | — | — |
| Seguimiento de acciones | V | E (todas) | V | E (las suyas) | — | — |
| Registro de difusión | V | E | V | — | — | — |

El validador de salud, cuando no valida AEXIS, tiene «A» en la validación. El responsable de una acción tiene «E» solo en sus acciones, sea o no jefatura.

**Inspección**

| Función | AEXIS | RH | Dirección | Jefatura | Canalización | Persona |
| --- | --- | --- | --- | --- | --- | --- |
| Expediente de inspección (NOM035\_EXPEDIENTE\_INSPECCION) | E | E | V | — | — | — |

El expediente de inspección es un PDF que arma el sistema con lo que una inspección revisa: política (si está en Axia Compliance), constancia de plantilla, invitaciones y recordatorios, constancia de cierre, informe con su anexo, programa adoptado con su avance y evidencias, difusión y, para Guía I, solo el número de canalizaciones registradas. Nunca lleva respuestas, fichas ni el reporte completo.

## 3. Reglas especiales y escenarios

| Escenario | Qué pasa |
| --- | --- |
| Una jefatura pide la lista de quienes no han contestado en su área | No la tiene. Recursos Humanos impulsa la participación; la jefatura solo da tiempo dentro de la jornada |
| Recursos Humanos es también contacto de canalización | Recibe ambos permisos; el registro de accesos distingue con qué perfil abrió cada dato |
| La Dirección pide la ficha de una persona | Solo AEXIS puede enviársela, por la bitácora, con su criterio (decisión previa) |
| Una jefatura tiene un área por debajo del mínimo | No ve resultados de su área; ve los generales del centro |
| Una persona deja la Empresa | Pierde su acceso temporal; su resultado sigue en el evento y su derecho de acceso a sus datos se atiende por la bitácora |
| Cambia la persona de Recursos Humanos | AEXIS retira el perfil anterior y asigna el nuevo; el registro de accesos conserva lo hecho por el anterior |
| Termina la relación de AEXIS con la Empresa | El cliente conserva su respaldo (decisión previa); los perfiles de la Empresa siguen viendo lo suyo durante la conservación de cinco años, según el contrato |
| Inspección | Recursos Humanos o AEXIS generan el expediente de inspección; los datos individuales no salen del sistema |

**Permisos fijos.** Ningún perfil de la Empresa puede recibir, por configuración, acceso a respuestas, fichas, el reporte completo o la bitácora. Esos accesos no son ajustables: protegen la confidencialidad prometida en la aplicación (II.2 a 4 y III.2 a 5) y en el aviso de privacidad.

## 4. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
| --- | --- | --- | --- |
| NOM035\_PERFILES | Configuración NOMs (empresa) | Persona, perfil o perfiles, área (para jefaturas), vigencia; lo asigna AEXIS o, para jefaturas, Recursos Humanos | Toda la matriz |
| NOM035\_FIRMANTE\_PROGRAMA | Configuración NOMs (empresa) | Persona de la Dirección que adopta y firma el programa (aprobado 30/11); obligatorio antes de emitirlo | Adopción (8.4) |
| NOM035\_BITACORA\_ACCESOS | Sistema | Quién, con qué perfil, qué dato y cuándo; no editable | Seguridad y prueba de confidencialidad |
| NOM035\_EXPEDIENTE\_INSPECCION | Sistema, evento | PDF generado al pedirlo, sin datos individuales | Inspección |

Si los perfiles terminan siendo comunes a todas las NOMs, NOM035\_PERFILES pasa a la configuración NOMs común; se lo dejo anotado a Cerebro en el corte.

## 5. Preguntas para decidir

1. **Jefaturas sin lista de pendientes.** Aprobado 30/11: solo Recursos Humanos ve quién falta por contestar.
2. **Quién adopta el programa.** Aprobado 30/11: la Dirección (NOM035\_FIRMANTE\_PROGRAMA).
3. **Expediente de inspección.** Aprobado 30/11.
4. **Dos perfiles de AEXIS.** Aprobado 30/11: administración y responsable asignado. La configuración general de lo que ve cada perfil en toda la familia Axia se diseñará en otra conversación; esta matriz es la de la NOM-035 y se ajustará a ella.
