# Corte - Comisión mixta de capacitación

> Copia del corte guardado en el conocimiento del proyecto Axia CYA por la conversación «Comisión mixta». Integrado al registro y al mapa por el Cerebro de Axia CYA el 06/12/2026.

Fecha: 06/12/2026. Sustituye el corte del 02/12/2026.

## 1. DOCUMENTO
Modelo maestro de la Comisión Mixta de Capacitación, Adiestramiento y Productividad: oficio al sindicato, acta de integración e instalación con Bases de Funcionamiento (Bases 1 a 20; la Base 3 con 13 funciones) y formatos F-1 a F-5. Axia CYA, módulo 1 (Comisión mixta).

## 2. ESTADO
Cerrado. Aprobado por el usuario el 06/12/2026 (revisión final). Versión vigente: documento del proyecto «Modelo - Comisión mixta de capacitación» (06/12/2026). Especificación para programación: «Especificación - Comisión mixta de capacitación» v1.0 (06/12/2026). El documento de trabajo del 24-26/10/2026 («Comisión Mixta de Capacitación, Adiestramiento y Productividad — Revisión y modelo maestro») queda como antecedente y conserva el diagnóstico (secciones I a IV).

## 3. DECISIONES NUEVAS
Aprobadas por el usuario (06/12/2026; definitivas con la aprobación final del modelo):
- Prefijo único CMPCA_ para todas las variables de configuración propia de la Comisión. Sustituye a CMCAP_ en todo el modelo, incluidos los cinco nombres aprobados por el Cerebro el 02/12/2026.
- Valores por omisión:
  - CMPCA_DURACION_CARGO_ANIOS: 2.
  - CMPCA_SESIONES_PERIODICIDAD: trimestral.
  - CMPCA_ANIOS_CONSERVACION: 5, sujeto a la tabla transversal de conservación.
  - CMPCA_DIAS_OBJECION: 10 días hábiles.
  - CMPCA_DIAS_RESOLUCION: 15 días hábiles.
- Variables adicionales de configuración propia:
  - CMPCA_PRORROGA_DIAS: 30.
  - CMPCA_MODALIDAD_SESIONES: Presencial.
  - CMPCA_FIRMA_DC3: Autógrafa.
  - CMPCA_MOD_PRODUCTIVIDAD: No.
  - CMPCA_PLAZO_DESIGNACION_DIAS: 10.
  - CMPCA_PLAZO_INTEGRACION_DIAS: 30.
  - CMPCA_SUBCOMISIONES / CMPCA_LISTA_SUBCOMISIONES: No.
- Regla de continuidad (Base 19): la Comisión no se disuelve al bajar de 50 personas; continúa hasta que termine el periodo del cargo y, al renovarse, la Empresa decide si la conserva.
- Alerta de integración: al pasar de 50 personas, o con MOD_PRUEBA = Sí sin Comisión, alerta a Recursos Humanos con plazo de CMPCA_PLAZO_INTEGRACION_DIAS (resuelve la contradicción 7 del mapa).
- F2_SENTIDO con tres valores: Favorable, Desfavorable y Sin acuerdo. Con «Sin acuerdo» se imprime la opinión de cada representación.
- F-2, apartado 4: la fórmula de la opinión depende de PRUEBA_OPCION. Periodo de prueba: «satisfacer los requisitos y conocimientos necesarios» (art. 39-A). Capacitación inicial: «acreditar competencia» para la actividad (art. 39-B). El apartado 5 agrega que la Empresa considera también la naturaleza de la categoría o puesto.
- Base 3: las funciones del art. 153-E fr. III a V (medidas de los comités de productividad, vigilancia de acuerdos de productividad y resolución de objeciones al reparto de beneficios) son siempre parte de la Base 3 (numerales 11 a 13). CMPCA_MOD_PRODUCTIVIDAD solo activa el procedimiento con plazos de la Base 17. El apartado 7 del F-5 deja de ser condicional.
- Dato para «Constancias y SIRCE» (contradicción 6): el art. 153-T atribuye la autentificación de constancias a la Comisión de la empresa sin umbral; el de 50 personas proviene del art. 24 del Acuerdo STPS. Apoya que, si la Comisión existe por MOD_PRUEBA, sea ella quien autentifique.
- Los integrantes de la Comisión llevan el sufijo _CMPCA, para distinguirlos de los de otras comisiones: INTEGRANTE_EMPRESA_CMPCA_n, INTEGRANTE_TRAB_CMPCA_n, SUPLENTE_EMPRESA_CMPCA_n, SUPLENTE_TRAB_CMPCA_n y sus variables de puesto (PUESTO_INTEGRANTE_EMPRESA_CMPCA_n, etc.). El prefijo CMPCA_ queda para la configuración propia y el sufijo _CMPCA para las personas integrantes.
- Disponibilidad (decisión comercial, 06/12/2026): la Comisión y sus documentos solo aparecen al cliente que contrata Axia CYA. Un cliente de Axia RH con MOD_PRUEBA = Sí sin Axia CYA no tendrá el F-2; la terminación al vencer el periodo procede con «Continuar sin requisitos». El usuario lo asume y lo usa como argumento de venta. Riesgo informado una vez: sin la opinión de la Comisión, la terminación del art. 39-A o 39-B queda más expuesta a impugnarse como despido.

Aplicadas el 02/12/2026 y sin cambio (ver corte anterior): eliminación de la convocatoria, la constancia y el acta de elección propias (criterio común del 02/11/2026); oficio solo para esta Comisión; expediente de la capacitación impartida en la Base 14 y el F-2; nota del F-2 ajustada a «Continuar sin requisitos»; nombres canónicos del diccionario único.

No quedan decisiones de esta conversación pendientes de aprobación. El modelo quedó aprobado en su revisión final el 06/12/2026.

## 4. DECISIONES QUE CAMBIAN EL REGISTRO
- Registro, decisión del 02/12/2026 sobre los nombres CMCAP_: el usuario decidió el prefijo CMPCA_ para todo el modelo. Deben renombrarse en el registro y en el diccionario: CMCAP_DURACION_CARGO_ANIOS, CMCAP_SESIONES_PERIODICIDAD, CMCAP_ANIOS_CONSERVACION, CMCAP_DIAS_OBJECION y CMCAP_DIAS_RESOLUCION pasan a CMPCA_. Si otra conversación de Axia CYA ya usa CMCAP_, debe actualizarse.
- Mapa, contradicción 7 (cruce del umbral de 50): resuelta con la Base 19 y la alerta de integración.
- Registro, sección 1, fila de la Comisión: estado «Cerrado; aprobado el 06/12/2026».

## 5. VARIABLES
- Renombradas (06/12/2026): todas las CMCAP_ pasan a CMPCA_, sin cambio de nivel, tipo ni texto que activan.
- Configuración propia de Axia CYA, aprobadas con su valor por omisión: CMPCA_DURACION_CARGO_ANIOS, CMPCA_SESIONES_PERIODICIDAD, CMPCA_ANIOS_CONSERVACION, CMPCA_DIAS_OBJECION, CMPCA_DIAS_RESOLUCION, CMPCA_PRORROGA_DIAS, CMPCA_MODALIDAD_SESIONES, CMPCA_FIRMA_DC3, CMPCA_MOD_PRODUCTIVIDAD, CMPCA_PLAZO_DESIGNACION_DIAS, CMPCA_PLAZO_INTEGRACION_DIAS, CMPCA_SUBCOMISIONES y CMPCA_LISTA_SUBCOMISIONES.
- Variables de Axia RH que se leen (sin encargo nuevo): PLANTILLA_NUM, MOD_PRUEBA, SINDICATO, SINDICATO_NOMBRE, DESIGNACION_OBRERA, NUM_REPRESENTANTES_POR_PARTE, REPRESENTANTES_SUPLENTES, CENTRO_NOMBRE, CENTRO_REGISTRO_PATRONAL, CENTRO_MUNICIPIO_ESTADO, PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_DOMICILIO, PATRON_ACTIVIDAD, REP_NOMBRE, REP_CARACTER, TRAB_NOMBRE, PUESTO, FECHA_INICIO, PRUEBA_OPCION y CLASIFICACION.
- Variables de evento: CONFORMIDAD_FIRMAS; INTEGRANTE_EMPRESA_CMPCA_n, INTEGRANTE_TRAB_CMPCA_n, SUPLENTE_EMPRESA_CMPCA_n, SUPLENTE_TRAB_CMPCA_n y sus variables PUESTO_ (acta; validación: los de la representación de las personas trabajadoras con CLASIFICACION ≠ Confianza y centro dentro del alcance); CCT_DATOS, CCT_REGULA_COMISION y CCT_CLAUSULA_COMISION (oficio); F2_EMITIDA, F2_FECHA, F2_SENTIDO, F2_SOLICITUD_FECHA y EXPEDIENTE_CAPACITACION (F-2).
- Renombradas (06/12/2026): INTEGRANTE_EMPRESA_n, INTEGRANTE_TRAB_n, SUPLENTE_EMPRESA_n y SUPLENTE_TRAB_n pasan a llevar el sufijo _CMPCA.
- Modificada (06/12/2026): CMPCA_MOD_PRODUCTIVIDAD ya no condiciona la Base 3 ni el apartado 7 del F-5; solo activa la Base 17. PRUEBA_OPCION (alta, Axia RH) activa también la fórmula de la opinión en el F-2. Nueva variable de evento: ACUERDOS_PRODUCTIVIDAD (F-5).
- Eliminadas: el prefijo CMCAP_; las variables de la convocatoria, la constancia y el acta de elección; CMRIT_EN_JORNADA; N_REP; los parámetros sin prefijo; TURNOS y FECHA_INICIO_OPERACIONES en la carátula.
- Detalle de nivel, tipo, validación y texto que activa: apartado «Impacto en el sistema» del modelo.

## 6. DEPENDENCIAS
- Registro y diccionario de Axia CYA: renombrar CMCAP_ a CMPCA_ (Cerebro).
- Axia RH, módulo 4: lee F2_EMITIDA, F2_FECHA, F2_SENTIDO y F2_SOLICITUD_FECHA; F2_SENTIDO tiene tres valores (avisar al Cerebro de Axia RH). Recibe el expediente de la capacitación impartida (CAPACITACION_EVIDENCIA).
- Axia RH, módulo 4 y configuración (P6): mostrar al cliente sin Axia CYA que usa MOD_PRUEBA = Sí la leyenda de que la Comisión es obligatoria y se integra con Axia CYA (argumento de venta). Encargo para axia-cya/encargos-para-axia-rh.md, a cargo del Cerebro.
- Axia RH, kit de PTU: D-01 y D-02 para la elección opcional, con boleta separada para esta Comisión.
- Conversación «Constancias y SIRCE»: autentificación de la DC-3 (Base 15, contradicción 6); diseño del expediente de la capacitación impartida; datos para los apartados 4 y 5 del F-5. Si usa variables de esta Comisión, debe tomar el prefijo CMPCA_ (por ejemplo, CMPCA_FIRMA_DC3).
- Módulos de DNC, plan y programas, y gestión de cursos: alimentan la Base 3 (numerales 1 a 3) y los apartados 3 y 4 del F-5.
- Tabla transversal de conservación de Axia RH: valor de CMPCA_ANIOS_CONSERVACION.

## 7. PENDIENTES
- Hecho (06/12/2026): revisión final del usuario; modelo aprobado.
- Hecho (06/12/2026): cotejo con el texto vigente de la LFT (Cámara de Diputados, última reforma DOF 14-05-2026) de los arts. 39-A a 39-E, 132 fr. XV y XXVIII, 153-A, 153-D, 153-E, 153-F, 153-F Bis, 153-H, 153-T, 153-U, 153-V y 183.
- Hecho (06/12/2026): «Acuerdo por el que se establecen acciones de simplificación para trámites que se realizan ante la Secretaría del Trabajo y Previsión Social» (DOF 04/04/2025). Para capacitación solo cambia el trámite STPS-04-002: la lista de constancias pasa a ser un aviso de cumplimiento por formulario en línea en el SIRCE y el formato DC-4 queda sin efectos. No modifica ni deroga artículos del Acuerdo de 14/06/2013; no toca DC-1, DC-2, DC-3, comisiones mixtas ni los plazos de 20 y 60 días hábiles. El modelo no requiere cambios.
- Descartado (06/12/2026): búsqueda de criterios judiciales sobre procedimientos internos autoimpuestos. El usuario confirmó que la Comisión se limita a sus funciones legales (Base 3) y que las atribuciones ajenas de los estatutos originales quedan fuera (Base 2), por lo que el criterio no requiere más sustento.
- Hecho (06/12/2026): especificación para programación v1.0 («Especificación - Comisión mixta de capacitación»). Sus reglas marcadas ⚑ (folios, repetición de alertas, CMPCA_CENTROS_ALCANCE, omisión de los apartados 3 y 4 del F-2 cuando no hubo opinión, accesos, imagen de firma, registro de objeciones, expediente para inspección) quedan por confirmar por el Cerebro o el programador. Las contradicciones 2 a 5 de la sección 8 se resuelven en otras conversaciones o en Axia RH.

## 8. CONTRADICCIONES
1. Prefijo: el registro aprobó CMCAP_ el 02/12/2026; el usuario decidió CMPCA_ el 06/12/2026. El modelo ya usa CMPCA_; el registro y el diccionario deben ajustarse.
2. Base 15 (autentificación por la Empresa con 50 personas o menos) frente a una Comisión integrada por MOD_PRUEBA: contradicción 6 del mapa, con nota de sistema en el modelo; se resuelve en «Constancias y SIRCE».
3. Apartados de la cláusula tercera del contrato: el registro dice 3.1 a 3.4; el corte del 26/10 decía 3.3 a 3.6. El modelo ya no cita apartados; conviene confirmar el dato con Axia RH.
4. F2_SENTIDO: el valor «Sin acuerdo», ya aprobado, no está definido en Axia RH; el comunicado de respaldo del módulo 4 debe preverlo.
5. CMPCA_ANIOS_CONSERVACION (5) puede no coincidir con la tabla transversal de conservación que prepara Axia RH.

## Integración del Cerebro (06/12/2026)
1. Registro ajustado a CMPCA_ y _CMPCA (sección 2). El diccionario nunca tuvo los nombres CMCAP_; el alta de las CMPCA_ se pidió a Axia Plataforma, que mantiene el diccionario desde el 05/12/2026.
2. Contradicción 6: sigue en «Constancias y SIRCE», con el dato del art. 153-T en el registro.
3. Contradicción 3: sin efecto, porque el modelo ya no cita apartados. El contrato de Axia RH (versión final) numera la cláusula tercera desde 3.1.
4. Contradicción 4: encargo a Axia RH del 06/12/2026.
5. Contradicción 5: pendiente en el registro (sección 5).

## Integración del Cerebro (25/12/2026)
Modelo y especificación v1.2: Apéndice 1 (diagrama) y Apéndice 2 (documentos de referencia) de las Bases, aprobados por el usuario el 25/12/2026 (registro, K23). El texto de las Bases no cambia.
