# Claude en Hidalgo & Asociados — referencia del equipo

**Verificado al 1 de enero de 2027.** Reemplaza al documento de investigación de abril de 2026
(`compass_artifact_wf-162df681...md`), que quedó completamente desactualizado: hablaba de Opus 4.6,
Sonnet 4.6 y "adaptive thinking", ninguno de los cuales es el estado actual.

Este archivo es la fuente de verdad para actualizar `casos_uso_modelos_comparativa.html`.
Si un dato de la guía HTML contradice a este archivo, gana este archivo.

---

## 1. Quién usa Claude en el equipo

Cinco usuarios en el plan de la empresa:

| Persona  | Rol                                    | Qué necesita casi siempre |
|----------|----------------------------------------|---------------------------|
| Willy    | Payroll, IT & Implementation Manager   | Fórmulas, automatizaciones, artifacts, interfaces. Es quien decide qué entra al portal. |
| Gabriela | Especialista de Implementación de Payroll | Cruces entre sistemas, entender fórmulas heredadas, documentar procesos de implementación. |
| Matías   | Gerente de Payroll                     | Reportes, comunicaciones a cliente, decisiones sobre proceso. |
| Lucas    | Programador                            | Claude Code sobre el repo, SQL, debugging real. Único perfil que necesita la pestaña técnica completa. |
| Manuel   | CEO                                    | Informes ejecutivos, decisiones, lectura rápida. Le sirve la conclusión, no la comparativa. |

**Sobre el perfil "Liquidador/a":** se mantiene en la guía como perfil de consulta, porque a
alguno del equipo le puede interesar a título personal o para explicarle el criterio a un cliente.
Pero nadie del equipo trabaja hoy como liquidador dentro del plan de la empresa, así que ese perfil
**tiene que aparecer con el aviso de datos bien visible**: si alguien lo usa desde una cuenta
personal —y sobre todo desde una cuenta gratuita— no puede pegar información de clientes.
El detalle está en `datos-y-planes-claude-hya.md`, que es el documento que hay que leer antes que este.

---

## 2. Modelos vigentes

Cuatro escalones. La regla de arranque no cambió: **empezá siempre por Sonnet 5.6.** Regla de bolsillo: Sonnet para escribir y armar, Opus para pensar y revisar.

**Haiku 5.5** — el más rápido, el que menos cupo consume. Es el primer Haiku con niveles de esfuerzo (por defecto, Medium). Sirve para preguntas puntuales,
resúmenes cortos, clasificar o extraer datos de una lista. Claude Code también lo usa por
detrás para tareas chicas en paralelo. No lo uses para nada que tenga cálculo encadenado.
Cómo pedirle (guía oficial de prompting de Haiku 5.5): Low es el nivel más rápido, para preguntas cortas y
pedidos simples en cantidad; pedirle que responda directo no evita que piense, lo que lo regula es el
esfuerzo; si tiene búsqueda web, darle la fecha de hoy hace que se apoye en resultados recientes (con
esfuerzo bajo o instrucciones largas a veces no busca); en tareas largas de agente con instrucciones largas
(por ejemplo, en Claude Code) y esfuerzo Low a veces se frena antes de terminar, y subir a Medium lo reduce
(a cambio de más consumo). En la guía HTML son los cuatro consejos de su tarjeta.

**Sonnet 5.6** — el default para todo el día a día: entender una fórmula, cruzar dos planillas,
redactar un mail, armar un reporte, corregir un bug puntual. Reemplazó a Sonnet 5.5 el 21 de diciembre de 2026.
En Claude Code se elige con `/model sonnet` (pide v2.1.354 o posterior).
Cómo pedirle (guía oficial de prompting de Sonnet 5.6): Medium es el default, Low gasta menos pero revisa menos su
trabajo, Max va al final; a veces pregunta de más; a veces hace cambios que nadie pidió; a veces omite detalles
importantes en el informe final. En la guía HTML son los cuatro consejos de su tarjeta.

**Opus 5.6** — el escalón de arriba. Para cálculos riesgosos (SAC, retenciones, recálculos),
cambios que tocan varios archivos, o cualquier cosa que sale al cliente. Reemplazó a Opus 5.5 el 21 de diciembre de
2026. En Claude Code es el modelo por defecto del plan Team (pide v2.1.354 o posterior).
Cómo pedirle (guía oficial de prompting de Opus 5.6): Medium es el default y los niveles no equivalen a los de
Opus 5.5; si se le pide solo un número en Low o Medium, a veces saltea pasos y calcula mal; escribe más corto que
Opus 5.5 y a veces omite detalle; el trabajo visual sale simple si no se le pide más. En la guía HTML son los cuatro
consejos de su tarjeta.

**Fable 5.2** — último recurso (reemplazó a Fable 5.1 como vigente el 9 de noviembre de 2026; Fable 5.1 pasó a modelo anterior, todavía disponible). Tareas de máxima complejidad y largo aliento: migrar un sistema
completo, auditar todo el repositorio, trabajar en modo autónomo varios minutos. Consume mucho
cupo. **Solo se llega después de dos fallas de Opus 5.6 en Extra high**, y avisando antes. Para el equipo solo
está disponible con Créditos de Uso (hoy no habilitados). Según el artículo de soporte (§9), eso vale para los asientos
estándar de Team; en los premium viene incluido, hasta el 50 % del límite semanal. [FALTA: qué asientos tiene H&A].
La tabla oficial de modelos le da la misma velocidad que a Opus 5.6 (verificado el 1/1/2027).
Cómo pedirle (guía oficial de prompting de Fable 5.2): en tareas largas a veces corta antes de terminar,
sobre todo en Low o Medium; pedirle que responda directo no evita que piense en Medium o más, lo que lo
regula es el esfuerzo; las reglas de aprobación las aplica al pie de la letra, así que al darle el OK hay que
nombrar el paso (no un "dale"); y después de una tarea larga conviene pedirle un cierre que se entienda
solo. En la guía HTML son los cuatro consejos de su tarjeta.

**Oferta de lanzamiento de Fable 5.2:** el aviso se sacó de la guía el 20/11/2026 a pedido de Willy. Fable sigue disponible
solo con Créditos de Uso, que no están habilitados: hay que pedirle autorización a Willy.

**Comparativa oficial: de dónde sale cada número (regla de Willy del 11/11/2026).** Siempre el valor del anuncio
oficial MÁS NUEVO que publica ese modelo en ese benchmark; cuando sale un anuncio nuevo con un valor distinto, se
reemplaza. Al 22/12/2026 los dos gráficos salen del anuncio de Opus 5.6 y Sonnet 5.6 (21/12/2026), mejor puntaje de
cada modelo:

| Benchmark | Sonnet 5.5 | Opus 5.5 | Fable 5.2 | Sonnet 5.6 | Opus 5.6 |
|---|---|---|---|---|---|
| AA Intelligence Index v5.1 | 52 | 55 | 62 | 59 | 65 |
| AutomationBench 1.5 | 35,0 % | 27,0 % | 45,0 % | 50,0 % | 63,0 % |

Ese anuncio no incluye a Haiku 5.5. GDPval-AA v2.1 y AA-Briefcase v1.1 salieron de los gráficos en la v29 porque el
anuncio no los publica para los modelos 5.6; los valores de la generación 5.5 están en el historial (v28).

**"Cómo leer estos gráficos: qué modelo y cuánto esfuerzo" (pedidos de Willy del 11/11/2026).** Bloque al pie de la
Comparativa oficial: para qué se distingue cada modelo, tres reglas de esfuerzo y siete comparaciones. Desde la v29,
cinco comparaciones usan los puntajes y costos por tarea que el anuncio de Opus 5.6 y Sonnet 5.6 publica punto por
punto; la proporción de costo es cuenta propia. Las dos de Haiku 5.5 siguen contra Sonnet 5.5: el anuncio
de Sonnet 5.6 no lo compara con Haiku. No mezclar versiones de un mismo benchmark (FrontierCode 2.0 con v1.1, Terminal-Bench 4.0
con 4.1).

| Modelo y esfuerzo | AA Index v5.1 | Costo por tarea (USD, estimado) | FrontierCode 2.0 | Costo (USD) |
|---|---|---|---|---|
| Sonnet 5.6 Low / Medium / High / Extra high / Max | 46 / 49 / 54 / 57 / 59 | 0,63 / 0,85 / 1,61 / 3,11 / 8,16 | 42,1 / 46,6 / 49,5 / 52,1 / 52,0 | 0,48 / 0,59 / 0,96 / 1,61 / 3,79 |
| Opus 5.6 Low / Medium / High / Extra high / Max | 59 / 59 / 61 / 62 / 65 | 1,69 / 1,91 / 2,54 / 3,95 / 12,39 | 56,2 / 56,0 / 55,7 / 57,6 / 56,0 | 1,28 / 1,35 / 1,82 / 3,12 / 12,68 |
| Sonnet 5.5 Low / Medium / High / Extra high / Max | 23 / 28 / 38 / 46 / 52 | 0,63 / 0,94 / 1,98 / 4,96 / 12,25 | 9,7 / 15,0 / 22,9 / 36,5 / 42,2 | 0,28 / 0,37 / 0,78 / 2,31 / 14,51 |
| Opus 5.5 Low / Medium / High / Extra high / Max | 32 / 45 / 48 / 54 / 55 | 1,16 / 2,91 / 4,17 / 7,40 / 12,22 | 14,8 / 31,4 / 36,3 / 44,7 / 47,3 | 0,75 / 1,70 / 2,42 / 5,18 / 12,87 |
| Fable 5.2 Low / Medium / High / Extra high / Max | 51 / 54 / 58 / 59 / 62 | 3,74 / 4,61 / 11 / 18,26 / 32,63 | 35,3 / 38,8 / 46,2 / 50,2 / 48,2 | 2,10 / 2,48 / 6,72 / 14,19 / 44,70 |

### Cómo medir el costo: cupo, no dólares

El equipo entra por el plan de la empresa, no por API. Nadie paga por token, así que
**la unidad correcta es cuánto cupo consume una consulta, no cuántos dólares cuesta.**
Ninguna referencia a `$/MTok` ni a precios de API va en la guía.

Escala relativa de consumo de cupo, de menor a mayor: Haiku 5.5 → Sonnet 5.6 → Opus 5.6 → Fable 5.2. En la guía las barras van en escalones parejos
(25/50/75/100): son visuales, no una medición.
El salto grande de calidad está entre Haiku y Sonnet; de Sonnet para arriba pagás bastante
más cupo por unos pocos puntos de mejora.

Los precios de API y los estimados de tokens salieron de la guía: el equipo no usa API y las cifras
de tokens eran de la generación anterior.

---

## 3. La decisión que faltaba: Chat, Code o Design

No es "qué tan complejo es". Es **si alguien lo va a volver a abrir.**

**Chat** cuando lo usás hoy y lo cerrás hoy. Un simulador para verificar un caso, una tabla para
mirar un cruce, un mail, un mockup rápido para decidir. El dato lo tenés en la mano y lo pegás.

**Claude Code** cuando el resultado va a vivir en el repo, cuando otra persona lo va a abrir la
semana que viene, o cuando tocás algo que ya existe y tiene que seguir pareciéndose al resto de
las páginas. También cuando la información ya está en archivos del repo y no hace falta pegar nada.

**Claude Design** cuando lo que necesitás es la parte visual antes que el código: un deck, un
one-pager, el mockup de un formato nuevo. Después se lo pasás a Code para el HTML final.

**El modo de falla real está en el medio:** alguien arma algo en Chat, el equipo lo empieza a usar,
y queda enterrado en una conversación que nadie encuentra. Al mes siguiente se rehace de cero.
De ahí la regla, que va en la primera pantalla de la guía:

> **Si le sirve a alguien más que a vos, o lo vas a necesitar de nuevo, va por Code —
> aunque sea más rápido hacerlo en Chat.**

---

## 4. Guía interactiva: "¿No sabés qué usar?"

Especificación del bloque opcional para el HTML. Tres preguntas, respuestas predeterminadas,
resultado determinístico. Arranca cerrado, con un botón que lo abre.

**Pregunta 1 — ¿Qué querés que quede cuando termines?**

| Respuesta | Resultado |
|---|---|
| Una respuesta, un texto, un mail | Chat |
| Un archivo o pantalla para usar una o dos veces | Chat, pidiendo un artifact |
| Una página del portal que el equipo va a abrir de nuevo | Claude Code |
| Algo visual para presentar: deck, one-pager, mockup | Claude Design |

**Pregunta 2 — ¿Dónde está la información con la que hay que trabajar?**

| Respuesta | Resultado |
|---|---|
| La tengo y la puedo pegar (Excel, export, texto) | No cambia el resultado de la P1 |
| Está en archivos del portal | Claude Code, incluso si la P1 dijo Chat |
| Está en un board de Monday | Chat con el conector de Monday activo |

**Pregunta 3 — ¿Qué pasa si sale mal?**

| Respuesta | Modelo y configuración |
|---|---|
| Me doy cuenta al instante y lo rehago | Sonnet 5.6, esfuerzo Medium |
| Hay números o pasos que dependen entre sí | Sonnet 5.6, esfuerzo Medium; si no cierra, High |
| Toca cálculo de sueldo, retenciones, o sale al cliente | Opus 5.6, High o Extra high |
| Es un cambio grande en muchos archivos, o una auditoría completa | Opus 5.6 en Extra high. Fable 5.2 solo tras dos fallas de Opus 5.6 en Extra high, avisando antes |

Cierre del flujo: una línea con el resultado combinado, más el recordatorio de datos si la
respuesta involucra pegar información ("¿estás en el plan de la empresa? ver manejo de datos").

---

## 5. Esfuerzo, en criterio

El esfuerzo regula cuánto trabajo hace Claude por pedido: cuántos archivos abre, cuánto verifica y
hasta dónde avanza antes de volver a preguntar. Ya no hay un interruptor de thinking aparte: la
perilla es el nivel de esfuerzo, y se elige al lado del selector de modelo (en Code, con `/effort`).
Claude Code guarda el nivel por modelo: el que se había dejado en Opus 5.5 o Sonnet 5.5 no pasa a los 5.6, que
arrancan en Medium. Si un trabajo necesita High, hay que volver a elegirlo (verificado el 1/1/2027).

**Escalera:** primero subir el esfuerzo, después cambiar de modelo. Fable 5.2 solo tras dos fallas
de Opus 5.6 en Extra high. Regla de bolsillo: Sonnet para escribir y armar, Opus para pensar y
revisar. El criterio para empezar es **Medium**; cada caso de "Por tarea" trae cuándo subirlo
(criterio del equipo, no medido).

| Nivel | Cuándo |
|---|---|
| Low | Consultas puntuales, alto volumen. Estira más el cupo. |
| **Medium** (default en las apps) | Tareas de rutina donde no hace falta el máximo detalle. |
| High | Razonamiento complejo, código, varios pasos. |
| Extra high (xhigh) | Tareas de código o agénticas largas. Último escalón antes de pensar en cambiar de modelo. |
| Max | Cuando querés la máxima profundidad sin importar tiempo ni cupo. Lo más lento y lo más caro en cupo. |

Este bloque vive en la sección "Niveles de esfuerzo" de la guía.

---

## 6. Claude Design — corregido

La guía dice que "corre sobre Opus 4.7". Es falso y hay que sacarlo.
Verificado con captura del 27 de julio de 2026 (Beta y "sin atribución de modelo" se reafirmaron el 28/09):

- Está en **Beta**, no en research preview.
- Tiene **design systems propios ya cargados**, incluido el "H&A Design System", y desde la semana
  del 20 de julio también trae design systems incorporados de fábrica.
- **Exporta a** PDF (ahora con elección de tamaño de página), PowerPoint, HTML, Google Slides
  directo desde el menú de exportación, y permite **publicar un diseño como artifact público**
  accesible por link.
- Sigue siendo solo front-end: no arma base de datos ni lógica de servidor.

Recomendación de mantenimiento: no volver a escribir en la guía sobre qué modelo corre por debajo
de una herramienta. Es un dato que envejece solo y no cambia cómo se usa.

---

## 7. Ultracode

No es un modelo, es un modo de Claude Code que se activa sobre el modelo que esté en uso (no está disponible en
los modelos sin esfuerzo Extra high). Reparte una tarea
grande entre varios agentes en paralelo y después cruza los resultados. Hay que pedirlo
explícitamente. Sirve para auditar todo el repo, para un cambio que se repite en muchas páginas,
o para una revisión previa a publicar. No sirve para un fix puntual, y consume bastante más cupo
que un pedido normal.

---

## 8. Decisiones cerradas para la v4 del HTML

1. Bloque "¿Chat o Code?" arriba, con la regla del punto 3.
2. Guía interactiva opcional con las tres preguntas del punto 4.
3. Sección de manejo de datos, según `datos-y-planes-claude-hya.md`.
4. Sacar `$/MTok` como eje y pasar todo a consumo de cupo. El equipo no usa API.
5. Podar la pestaña Claude Code: CursorBench, Frontier-Bench, ARC-AGI 3 y OSWorld salen. Se
   reemplazan por las líneas de la novedad de Opus 5.5 (default de Team Standard, `/model sonnet`,
   `/effort`), sin cifras.
6. Sacar la atribución de modelo de Claude Design y actualizar el bloque con el punto 6.
7. Subir thinking y esfuerzo a "Por tarea", como criterio y no como escalera de niveles.
8. Definir si los códigos de concepto del ejemplo de fórmulas encadenadas quedan o se
   reemplazan por genéricos. **Pendiente de decisión.**

Los porcentajes de confianza de "Por tarea" siguen siendo estimaciones internas del equipo,
medidos sobre el escalón anterior, pendiente de re-medir. No inventar valores nuevos: o se revalidan con
casos propios, o se dejan con la nota de procedencia que ya tienen.

---

## 9. Fuentes

- Opus 5.6 y Sonnet 5.6 (anuncio oficial del 21 de diciembre de 2026): <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>
- Haiku 5.5: <https://www.anthropic.com/claude-haiku-5-5>
- Guía de prompting de Haiku 5.5 (español): <https://platform.claude.com/docs/es/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5>
- Guía de prompting de Sonnet 5.6 (español): <https://platform.claude.com/docs/es/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6>
- Guía de prompting de Opus 5.6 (español): <https://platform.claude.com/docs/es/build-with-claude/prompt-engineering/prompting-claude-opus-5-6>
- Guía de prompting de Fable 5.2 (español): <https://platform.claude.com/docs/es/build-with-claude/prompt-engineering/prompting-claude-fable-5-2>
- Fable 5.2 (anuncio oficial del 9 de noviembre de 2026, presentado junto con Mythos 5.2): <https://www.anthropic.com/claude-fable-and-mythos-5-2>
- Fable en los planes (soporte): <https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan>
- Esfuerzo en Claude Code (claude.dev): <https://claude.dev/blog/spending-your-effort/>
- Opus 5.5 en Claude y Claude Code (claude.dev): <https://claude.dev/blog/getting-the-most-out-of-opus-5-5/>
- Qué cuesta una tarea en Opus 5.5 (claude.dev): <https://claude.dev/blog/what-a-task-costs-on-opus-5-5/>
- Modelos y esfuerzo en Claude Code: <https://code.claude.com/docs/en/model-config> y novedades de la versión 2.1.354: <https://code.claude.com/docs/en/changelog>
- Manejo de datos en Claude Code: <https://docs.anthropic.com/en/docs/claude-code/data-usage>
- Centro de privacidad: <https://privacy.claude.com>
- Claude Duet, novedad del 10/12/2026: <https://claude.com/changelog/claude-duet-out-of-research-preview>
- Claude Duet, elegir modelo y esfuerzo (21/12/2026): <https://claude.com/changelog/choose-claude-duet-model-on-more-plans>
- Memoria de Claude y de Duet (soporte): <https://support.claude.com/en/articles/11817273>
- Claude Duet, página del producto: <https://claude.com/product/claude-duet>
- Claude Duet, artículo de ayuda: <https://support.claude.com/en/articles/17631495-get-started-with-claude-duet>
- Claude Duet, seguridad y privacidad: <https://claude.com/resources/articles/claude-duet-safety-privacy-and-security>
- Claude Duet para Mac (Compliance API y uso de la computadora): <https://support.claude.com/en/articles/18942477-install-and-use-claude-duet-for-mac>

Los cuatro anuncios oficiales y las cuatro guías de prompting de esta lista se volvieron a abrir el 30 de octubre de 2026;
la tabla de modelos vigentes (§2) se contrastó ese día con <https://platform.claude.com/docs/en/about-claude/models/overview>.
El 11 de noviembre de 2026 se volvió a contrastar esa tabla (Fable 5.2 vigente, Fable 5.1 en modelos anteriores) y se
abrieron el anuncio y la guía de prompting de Fable 5.2, que reemplazan a los de Fable 5.1.
Los links de claude.dev salieron de una búsqueda: el dominio está bloqueado en el entorno y no se abrieron.
Claude Design se verificó por captura de pantalla del producto, no por documentación publicada.
El 11 de diciembre de 2026 se volvió a contrastar la tabla de modelos vigentes (sin cambios), se reabrieron los
cuatro anuncios y las cuatro guías de prompting, y se abrieron las fuentes de Claude Duet de esta lista.
El 22 de diciembre de 2026 se volvió a contrastar la tabla de modelos vigentes (Sonnet 5.6 y Opus 5.6 reemplazan a los
5.5; Haiku 5.5 y Fable 5.2 siguen), se leyó completo el anuncio de Opus 5.6 y Sonnet 5.6, y se abrieron las cuatro
guías de prompting, la página de niveles de esfuerzo y la de modelos de Claude Code. También se reabrieron los anuncios de
Haiku 5.5 y Fable 5.2 y las fuentes de Claude Duet y de Proyectos.
El 25 de diciembre de 2026 se volvió a contrastar la tabla de modelos vigentes (sin cambios) y se abrió la página de
configuración de modelos de Claude Code (<https://code.claude.com/docs/en/model-config>) para el §7: no lista modelos
para Ultracode, solo dice que no está disponible en los que no tienen esfuerzo Extra high.
El 1 de enero de 2027 se volvió a contrastar la tabla de modelos vigentes (sin cambios), se reabrieron los tres anuncios
y las cuatro guías de prompting, la página de niveles de esfuerzo, la de modelos de Claude Code y las fuentes de Claude
Duet y de Proyectos, y se abrió la novedad de modelo y esfuerzo en Duet.

---

## 10. Claude Duet

Pestaña propia en Profundizar desde la v27 (pedido del 11/12/2026). Agente proactivo, app aparte de Claude, con la
misma memoria, skills y conectores de la cuenta. Salió de research preview el **10/12/2026**, sin lista de espera, en
Pro, Max, Ultra y Team, sin costo adicional; Enterprise solo por beta privada. iOS, Android, Mac (Apple silicon,
macOS 26.5+) y web (claude.ai/duet). No está en el Espacio Económico Europeo, Reino Unido ni Suiza; Argentina está
en la lista de 153 países (cuenta el país de facturación del plan).

- **Activación en Team:** se enciende solo el **17/12/2026** si ningún Owner elige nada (salvo organizaciones con
  network egress apagado o trusted devices encendido, que no se encienden solas). Organization settings >
  Products > Claude Duet: "Enable now" o "Keep disabled". En H&A ya está encendido (16/12/2026), así que la guía
  no muestra el aviso de activación desde la v28. El Owner también decide si Duet puede trabajar con los
  chats, proyectos, sesiones de Claude Code y tareas de Cowork de cada usuario. El uso de la computadora en la app
  de Mac está en beta, apagado por defecto, y lo habilita un Owner.
- **Qué hace:** resumen de la mañana, revisa las apps conectadas cada pocas horas (no en tiempo real), trabajos
  largos con la app cerrada (resultado en la pestaña Make), computadora y navegador propios en la nube (se puede
  tomar el control), canales por tema con memoria compartida, pestaña Tasks, recordatorios y rutinas, y coordina
  proyectos, Claude Code y Cowork. No puede mandarles mensajes a los proyectos clásicos.
- **Aprobaciones:** hace solo algunos cambios chicos (guardar un borrador, un evento sin invitados); lo demás
  depende de las reglas que se le dejen. Pide aprobación antes de mandar algo sensible, pagar o borrar, mostrando destino, contenido y
  destinatarios. Las tareas programadas no siempre preguntan; para pagar pregunta siempre. Lo de mayor riesgo lo
  pregunta aunque haya una regla.
- **Cupo:** comparte los límites del plan con Claude y Claude Code (5 horas y semanal). El trabajo de fondo descuenta
  del semanal, no del de 5 horas. Al llegar al límite, el resumen y las revisiones se pausan.
- **Modelo y esfuerzo:** desde el 21/12/2026 se eligen en Settings, en Team solo si la configuración de la organización
  lo permite. Vale para el chat y las tareas que arranca la persona; el resumen, las revisiones y las tareas
  programadas usan los valores de Duet. Más esfuerzo gasta el cupo más rápido (verificado el 1/1/2027).
- **Datos:** las apps conectadas en Claude pasan a Duet; lo leído puede quedar aunque se desconecte la app; se saca
  borrando los datos de Duet, que no borra la memoria de la cuenta de Claude (ahí se borra el tema a mano); algunos archivos pueden quedar. Riesgo de instrucciones engañosas en mails y páginas de terceros. Nunca comparte credenciales, números
  completos de tarjeta o cuenta bancaria ni números de documento. En Enterprise sus chats ya están en la
  Compliance API, en beta (verificado el 22/12/2026); el plan Team no la tiene.
  Las reglas de `datos-y-planes-claude-hya.md` valen igual.

Outlook y Teams: confirmado por uso en H&A el 16/12/2026 (la página del producto nombra a Microsoft / Office 365, verificado el 22/12/2026; entre sus
ejemplos están Gmail, Google Calendar, Google Drive, Slack, QuickBooks, HubSpot, Docusign y Calendly). La guía lo
dice así, atribuido a H&A.

Pendiente, sin fuente oficial abierta: una frase oficial de que los datos de Duet no se usan para entrenar en Team
(solo está la política general de productos comerciales), y si se puede activar por usuario o grupo.
No se escribe en la guía qué modelo corre por debajo de Duet (regla del §6).
