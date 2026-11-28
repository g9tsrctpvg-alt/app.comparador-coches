# Roadmap y deuda

> Este documento es la **fuente de verdad del estado del proyecto**: fases,
> tareas, deudas abiertas y propuestas de evolución. La sección *Seguimiento*
> las indexa todas en una sola tabla. `CLAUDE.md` resume y no duplica: al
> cerrar una fase se actualiza este documento, no el índice.

**Última actualización:** 2026-09-07

## Fases

| Fase | Objetivo | Estado |
| --- | --- | --- |
| 0 — Base documental | Contrato instanciado, estructura de docs y specs, ADRs semilla, CI de gates documentales | Cerrada |
| 1 — Decisión de stack | Lenguaje, framework, gestor de dependencias, despliegue; gates de código en CI | Cerrada |
| 2 — Andamiaje y dominio | Proyecto construible y explicabilidad de la puntuación | Cerrada |
| 3 — Puntuación en escala absoluta | Que la nota diga si un coche es bueno, no en qué puesto va de once | Cerrada |
| 4 — Migración del artefacto | Traer el comparador React existente y su diseño responsive | Pendiente |
| 5 — Rediseño y ficha única | Que la aplicación se lea como un producto y no como el artefacto, y que las dos fichas sean una | Pendiente |

Ninguna fase se da por cerrada mientras tenga tareas abiertas en la tabla de
abajo. Las tres primeras ya no tienen ninguna; la deuda que dejaron vive en
*Deudas abiertas*, que no pertenece a ninguna fase.

**La fase 5 es alcance nuevo, no trabajo pendiente de la 4.** El objetivo de
la fase 4 es *traer* el artefacto, y eso incluye traer sus carencias: el
artefacto no tiene un solo `:hover`, ni jerarquía entre marca y vista, ni una
fuente elegida. Mejorarlo por encima de lo que era no cabe en «migración», y
meterlo ahí dejaría la fase 4 sin criterio para cerrarse nunca. La fase 5 sí
toca una entrega de la 4 —`product/0013`, que `product/0018` sustituye—, y esa
dependencia queda anotada en la tabla de la fase 4.

**La fase 3 era «Migración del artefacto» hasta el 2026-08-06.** Se renumeró
a 4 al abrirse el rediseño de la puntuación, que va delante por dos motivos:
está aprobado y listo para implementar mientras la migración no ha empezado,
y una de las tareas de la migración —la página que explica los cálculos— no
se puede escribir hasta que los ejes sean los definitivos. Son trabajos
independientes; el orden es de conveniencia, no de dependencia técnica salvo
en ese punto. Se deja escrito porque un número de fase que cambia de
significado sin aviso es una trampa para quien lea esto después.

Trabajo conocido que **no pertenece a ninguna fase** —alcance nuevo, no tareas
pendientes de una fase abierta— vive en *Más adelante*. La sección
*Seguimiento*, justo debajo, indexa todo lo abierto en una sola tabla.

## Seguimiento

Índice único de **todo lo que queda abierto**, con una línea por asunto y un
puntero a la sección de este documento donde está su detalle. No duplica ese
detalle: si una fila y su sección se contradicen, manda la sección.

Existe porque el trabajo pendiente estaba repartido en cuatro sitios —fases,
*Más adelante*, *Deudas abiertas* y *Aplazamientos con disparador*— y no había
ningún punto desde el que verlo entero. **Nada pendiente vive fuera de este
documento:** una idea que se descarta también se anota, con su motivo, para
que no vuelva sin argumento nuevo.

### Abierto hoy

| Asunto | Detalle en |
| --- | --- |
| `product/0014` se queda en `implemented`: su criterio de dos columnas a 320px no se puede cumplir con los anchos vigentes | *Deudas abiertas* |
| `technical/0006` se queda en `implemented`: dos criterios incumplidos (`overflow-x`, composición de la pastilla activa) y el despliegue por verificar | *Deudas abiertas* |
| `product/0015` — falta ejecutar de verdad `unpublish-model` o `republish-model` sobre un coche real | *Más adelante* |
| `product/0016` — `implemented`, sin consolidar | *Más adelante* |
| Datos del catálogo: fotos que faltan y acabados que no coinciden, magnitudes estimadas sin fuente firme, hombros mínimos mezclados con máximos, cuatro híbridos sin batería, cuatro modelos sin diámetro de giro entre bordillos, diecinueve registros sin carga máxima en techo, un registro sin anclajes ISOFIX (`toyota-rav4-hev`), la versión del EV3, tres `faceliftYear` sin confirmar, la fiabilidad de Jeep asignada y no medida (ya corroborada), precios de julio de 2026, dos fotos en CDN de concesionario, el techo de la escala de espacio de piernas leído con el criterio anterior a `product/0040` | *Deudas abiertas* |
| Código: cotas de los campos numéricos en `CarSchema`, andamiaje repetido de los ocho ejes y `normalizeAll` sin uso, `ui/` fuera del suelo de cobertura, `pensandoVender`/`residualPct5y` desconectados, dos escalones tipográficos sin consumidor, `.duelChipActive` sin tratamiento visual, `index.html` sin icono, la foto del cara a cara de la calibración sin degradación ni alternativa, el desglose de eje sin la marca de banqueta deslizante | *Deudas abiertas* |
| Infraestructura y proceso: acciones de GitHub sin fijar a SHA, *smoke test* post-despliegue con el disparador ya cumplido, `docs/estado/observabilidad.md` sin declarar | *Deudas abiertas* |
| Documentación: el recuento exacto de marcas del índice OCU, a la espera de que alguien recupere el ranking completo | *Deudas abiertas* |
| Los pesos por defecto sin volver a derivar tras `product/0041`, que cambia lo que mide `fiabilidad` | *Deudas abiertas* |
| Dos fotos del `honda-zr-v` (frontal y lateral) responden 404 desde el CDN del configurador de Honda | *Deudas abiertas* |
| Ocho aplazamientos conscientes, cada uno con su disparador | *Aplazamientos con disparador* |

### Propuestas de evolución

Ideas nacidas de una revisión del producto el 2026-08-29, no de una spec:
**qué le falta a la aplicación para ayudar a decidir**, y no solo para
puntuar. Ninguna es todavía trabajo comprometido —una propuesta `aceptada`
entra en la cola, pero sigue necesitando su spec y su gate humano—.

De P17 en adelante son de una segunda revisión, el 2026-09-06, con la
pregunta puesta en el catálogo: **qué magnitud de valor no está usando el
modelo**, dado el perfil declarado —viajes largos, sin carga en casa—. Sus
mediciones están hechas con el propio `scoreCatalog` y los pesos por defecto,
y se citan dentro de cada fila.

Estados: `aceptada` (en cola) · `en spec` (ya redactada, con su propio
identificador) · `consolidada` (implementada, verificada y consolidada) ·
`en espera` (falta un dato antes de decidir) · `descartada` (con motivo; no
vuelve sin argumento nuevo).

| Id | Propuesta | Estado | Motivo o condición |
| --- | --- | --- | --- |
| P1 | **El reparto de la diferencia**: descomponer la diferencia de nota entre dos coches en la aportación de cada eje, `Σ peso × (score(A) − score(B))`, ordenada por magnitud | `consolidada` | `product/0029`, consolidada el 2026-08-29: bloque «Detalle ejes» en la ficha, línea de resumen en cada fila desplegada del ranking. Se lleva dentro la mitad de P2 que sobrevive —los rangos de peso— y deja fuera el empate técnico |
| P2a | **Sensibilidad**: decir en qué rango de un peso el resultado de un par no cambia | `consolidada` | Dentro de `product/0029`, requisito 5, consolidada el 2026-08-29. El cruce es exacto —la diferencia es lineal en el peso desde que los seis ejes puntúan en absoluto— y no necesita ningún dato nuevo |
| P2b | **Empate técnico**: marcar cuándo una diferencia entre dos coches está por debajo de un umbral | `descartada` | Decisión del usuario (2026-08-29): no hace falta que la aplicación avise de que una diferencia es pequeña, eso se ve; lo que faltaba era el reparto, no el aviso. Queda medido, por si vuelve a plantearse: un solo clic en la estética mueve `2,31 pp`, más que trece de las catorce distancias entre puestos consecutivos |
| P3 | **Estado de decisión por coche** desde la interfaz: lista corta o descartado, con motivo y fecha | `consolidada` | `product/0030`, consolidada el 2026-08-30: marca en el ranking y en la cabecera de columna de la ficha, edición en línea y por diálogo, filtro de tres posiciones, «Borrar decisiones» separado de «Restablecer». Sin el cuarto estado de «candidato» que la propuesta original mencionaba |
| P4 | **Criterios eliminatorios** además del presupuesto: largo máximo, maletero mínimo, autonomía mínima, altura de acceso | `consolidada` | `product/0031`, consolidada el 2026-08-30: un umbral mínimo o máximo sobre cualquiera de las veinticinco magnitudes de la ficha, operador forzado por la polaridad declarada del campo, clasificación partida en tramo elegible/no elegible, marca en la cabecera de columna y en la vista de duelo. Sin el hint de a quién excluiría una regla nueva ni el mensaje que nombra la regla más restrictiva, sin marca a nivel de celda ni de fila de duelo, sin puente con `product/0030` y sin regla categórica por tecnología — quedan anotados como trabajo futuro, no comprometido |
| P5 | **Pesos por preferencia revelada**: derivar los siete pesos de una tanda de duelos «¿cuál prefieres?», dejando los deslizadores como ajuste fino | `consolidada` | `product/0035`, consolidada el 2026-09-01, con el **ADR 0011** detrás. Nadie sabe si su `habitabilidad` vale 4 o 5; siete deslizadores a ojo son un mal instrumento para lo que más manda en la nota. **Lo medido al redactarla**, sobre los dieciocho coches publicados: trece de ellos llegan a ser líderes con alguna de las 78.124 combinaciones enteras de pesos de la rejilla `{0, 2, 5, 8, 10}⁷`, y **ninguno** de los 153 enfrentamientos está decidido de antemano — la clasificación que se ve es una de muchas. Como el ADR 0004 hace la nota de un eje independiente de los pesos (comprobado: diferencia máxima exactamente 0), una respuesta «prefiero A» es exactamente una desigualdad lineal, y la tanda se resuelve por enumeración, sin optimizador ni dependencias nuevas. Preguntando siempre por el par que más divide al conjunto compatible, la tanda se cierra sola en 14-18 preguntas (mediana 17) y reproduce el 97,1 % de los enfrentamientos del perfil real frente al 81,2 % de los pesos por defecto; en orden aleatorio la mediana sube a 27. El hallazgo que da forma a la spec: las respuestas fijan **la clasificación**, no **los pesos** — de ahí que el avance se mida en «cuántos coches pueden todavía ser el primero» y que el resultado diga cuántas combinaciones siguen siendo compatibles. Ese hallazgo no se queda dentro de la spec: es el **ADR 0011**, redactado el 2026-09-01 por decisión del usuario, que registra por qué no hay pesos que recuperar —el conjunto compatible es un cono, no un punto: ninguna tanda, por larga que sea, los fija— y por qué se enumera una rejilla declarada en vez de ajustar un modelo continuo. Spec y ADR pasaron juntos el gate humano el 2026-09-01, en commit propio sin implementación, tras confirmación explícita del usuario. **Al usarla el usuario sobre el despliegue real apareció un defecto de diseño**, corregido por `product/0036` —fila propia abajo—: el requisito 5.1 elegía la combinación de **mayor margen mínimo**, que sobre un conjunto que es un cono es siempre una esquina — con tres respuestas dejaba 4,50 de los 7 ejes clavados en cero —, y su desempate por cercanía a los deslizadores no llegó a activarse ni una vez en cuarenta sesiones. Al implementar se enmendaron además tres requisitos de esta spec: el comité muestreado solo elige **qué se pregunta**, y las dos cifras de avance se calculan sobre el conjunto compatible entero — sobre la muestra exageraban y el avance llegaba a retroceder. La tanda real se cierra en 17 preguntas sobre los 15 coches que el presupuesto por defecto deja elegibles |
| P6 | **Registro de la prueba real**: anotar por coche y con fecha lo que solo se sabe sentado dentro —postura, ruido, visibilidad, plazas traseras, maletero— y que pese en la nota | `consolidada` | `product/0037`, consolidada el 2026-09-03 junto a P7: las dos son el mismo artefacto en dos momentos —la hoja de visita es el registro antes de rellenarlo—, así que una sola spec las cubre, con el precedente de `product/0029` sobre P1 y P2a. Octavo eje, `prueba`, con el **ADR 0012** detrás: un coche sin probar puntúa el neutro declarado (5,0), nunca una exclusión del total ni una estimación desde otros ejes, y el peso nace en 0 para que la clasificación de todo el catálogo quede bit a bit igual el día que el eje aterriza |
| P7 | **Checklist de visita al concesionario**, generada por coche desde su ficha, que vuelve como entrada de P6 | `consolidada` | Dentro de `product/0037`: ruta `#/visita`, con índice ordenado como la clasificación y hoja por coche de cinco bloques generados de datos declarados —los cinco juicios, lo que hay que preguntar (magnitudes estimadas y las dos opcionales que el coche no declara), los tres ejes en los que flojea, notas— y copia al portapapeles con el mismo texto que se ve en pantalla. Barata y encadenada con P6: sin qué mirar, la prueba se olvida a mitad |
| P8 | Dos perfiles de pesos, para comparar el ranking de dos personas | `descartada` | Demasiado complejo para lo que aporta (decisión del usuario, 2026-08-29) |
| P9 | **Coste en euros a cinco años** en vez de solo una nota de 0 a 10: seguro, impuesto de circulación, ayudas, financiación y depreciación | `en espera` | Antes de comprometer trabajo, hacer un estimado a mano con dos o tres candidatos y ver si la diferencia entre ellos es sustancial. Si lo es, spec propia; y entonces `pensandoVender`/`residualPct5y` dejan de estar desconectados. **El estimado ya está hecho** (2026-09-06), y con los datos que el catálogo ya declara, no con datos nuevos: sobre los trece coches publicados que declaran `residualPct5y`, la depreciación a cinco años —`precio × (1 − residual)`— va de 16.640 € (Kona HEV) a 31.843 € (EV5), **15.203 € de recorrido**, mientras que el coste de uso a cinco años —energía + mantenimiento con los supuestos por defecto— va de 4.289 € a 11.550 €, **7.261 €**: la magnitud que `coste` no lee separa más del doble que la que ocupa la mitad de su fórmula. Lo que queda, por tanto, no es medir sino **decidir el horizonte**: el 50/50 del eje es coherente bajo los doce años escritos detrás del peso —a doce años el precio es casi toda la depreciación—, así que la depreciación solo añade algo si el horizonte real no es ese, y esa es la pregunta que sigue sin respuesta. Advertencia sobre los datos antes de apoyarse en ellos: los dieciséis `residualPct5y` del catálogo son estimaciones —el del IONIQ 5, del mercado de EE. UU.— y cinco coches publicados no lo declaran |
| P10 | **Viaje real con paradas**: tiempo puerta a puerta en una ruta tipo, no solo autonomía | `en espera` | Sospecha razonada de que los candidatos apenas se diferencian en esto. Comprobarlo primero con los datos que ya hay antes de pedir curva de carga y capacidad de depósito |
| P11 | **Incertidumbre visible en la nota**: banda de nota según cuántas magnitudes son estimadas | `en espera` | Se estima que la diferencia sería mínima. Condición para retomarla: que se encuentre un caso real en que corregir un dato estimado cambie el líder |
| P12 | **Fiabilidad con una segunda fuente**, para no depender solo del índice OCU —que no cubre a todas las marcas— | `descartada` | Investigada el 2026-09-04 y descartada por decisión del usuario: **la fuente que P12 pedía no existe en condiciones utilizables**. El **TÜV Report 2026** (216 modelos, 9,5 M de inspecciones) publica su tabla completa solo de pago, y mide defectos por modelo **y edad** —de 2-3 años en adelante—, así que ni el EV3, ni el EV5, ni el ZR-V, ni el C5 Aircross ni el Compass actuales existen en él. La **ADAC Pannenstatistik 2026** exige ≥7.000 unidades matriculadas en Alemania y deja fuera a Kia, Honda, Citroën y Jeep, y tampoco abre la tabla. El **Driver Power 2026** de Auto Express sí cubre las 30 marcas —las nuestras incluidas— pero lo que publica entero y gratis es la nota **global de satisfacción**, que no es fiabilidad: contra el índice OCU da Spearman **0,14** sobre las once marcas comunes, con Alfa Romeo pasando de 10ª de 11 a 1ª. De su categoría de fiabilidad solo se publican el top-10 y el bottom-10. El **Honest John Satisfaction Index**, que sí era por marca y gratuito, se ha plegado en drive.co.uk y sus URLs redirigen a la portada: no es fuente citable. **Lo que la investigación sí resolvió** es el único agujero real, que era Jeep: medido sobre el catálogo real con pesos por defecto, el Compass va 18º y último con 44,03 %, y con 76 sería 15º, con 82 12º y con 87 9º — la convención decidía su puesto. Driver Power 2026 lo sitúa como la marca **menos fiable de 30** (81,68 %), por debajo de Land Rover (84,39 %), que es justamente la marca que ancla el suelo de la escala OCU con ese 64. La convención acierta: la nota no se mueve, y el dato deja de estar inventado |
| P13 | «Qué renuncias si eliges el líder»: la magnitud en la que el segundo ganaba | `descartada` | La ficha comparada ya lo da entre dos coches, que es donde importa (decisión del usuario, 2026-08-29) |
| P14 | Instantánea fechada de la decisión | `descartada` | Sin valor sustancial: la configuración ya viaja en la URL (decisión del usuario, 2026-08-29) |
| P15 | **Cuánto sitio necesita para dar la vuelta**: declarar el diámetro de giro entre bordillos de cada coche y mostrarlo en la ficha completa, con Δ y orden | `consolidada` | `product/0032`, consolidada el 2026-08-30: `turningCircleM` en `Car` y `Reference`, fila nueva en «Tamaño y espacio» detrás de «Batalla», `moreIsWorse`, un decimal, Δ y orden desde el primer día. Nace de una petición directa del usuario, no del repaso de producto del 2026-08-29. Quince candidatos y la referencia declaran el dato con fuente km77 «entre bordillos»; tres quedan sin él —deuda registrada— porque su fuente solo publica la medida «entre paredes», que la spec rechaza a propósito para no repetir el error de la anchura de hombros. Que el giro puntúe queda fuera y aplazado con disparador: que un candidato quede descartado de verdad por no maniobrar donde tiene que maniobrar |
| P16 | **El cofre de techo rompe el 0,5 del maletero en `viaje`**: el eje pesa el maletero el doble que la batalla y que la anchura de hombros porque es «la restricción que se incumple —el equipaje cabe o no cabe—», y con un cofre en la baca deja de incumplirse: la carga de viaje pasa a ser comprable, la habitabilidad de atrás no | `consolidada` | `product/0033`, consolidada el 2026-08-31: parte `viaje` en `carga` y `habitabilidad` —siete ejes, los seis anclajes intactos, pesos por defecto 5 y 5, la única pareja que deja la clasificación real bit a bit igual (demostrado en el requisito 4.2 y verificado contra el snapshot de `scoreCatalog`)—, con migración de `CONFIG_VERSION` 2 a 3 para no perder ninguna configuración guardada. `product/0034`, también consolidada el 2026-08-31: `maxRoofLoadKg` como magnitud opcional de ficha, `moreIsBetter`, usable ya como imprescindible de mínimo sin código nuevo; poblada con fuente real y verificada en tres candidatos (Honda CR-V e:HEV, Nissan Qashqai e-Power, Nissan X-Trail e-Power), el resto queda en deuda de catálogo. **Lo medido que sostuvo la decisión:** maletero y habitabilidad son casi independientes (r = 0,28), así que un solo peso gobernaba dos cosas que no iban juntas; sumar los litros del cofre al dato de maletero se descartó con medición (con +400 L la desviación de esa subnota cae de 1,26 a 0,22, el fallo del ADR 0010 al revés); y mover el reparto interno, aritméticamente equivalente a partir el eje, se descartó por producto y no por cálculo — la decisión se toma en la interfaz, no en un supuesto escondido en un panel |
| P17 | **El consumo del enchufable presupone que se carga en casa**: el eje `coste` lee el consumo WLTP ponderado de un `PHEV`, que sale de empezar cada trayecto con la batería llena, mientras el supuesto por defecto de la aplicación es `cargaEnCasa: false` y el perfil declarado son viajes largos | `consolidada` | Detectada el 2026-09-06 sobre el catálogo real: con el ponderado, el Tucson PHEV iba 2.º con 60,12 %, a 0,35 pp del líder, con `diario` restando −1,5 al eléctrico por no cargar en casa mientras el enchufable no pagaba nada por lo mismo. **`product/0038`, consolidada el 2026-09-06**: `Car` declara `sustainedConsumption?`, opcional y solo en un `PHEV` —`CarSchema` lo prohíbe en cualquier otra tecnología—, y `coste` lo usa en vez del ponderado si y solo si el coche es `PHEV`, `cargaEnCasa` está desactivado y la cifra existe; en cualquier otro caso, el ponderado de siempre. El desglose declara en `info` cuál de los tres casos ha aplicado. Dato dado de alta para los dos `PHEV` del catálogo —Tucson PHEV y el BMW X1 xDrive25e despublicado—, con fuente ADAC (adac.de), «Verbrauch kombiniert (WLTP) PHEV (Batterie leer)», 6,0 l/100 km los dos, verificada contra la misma autonomía eléctrica y batería que ya declaraba cada uno. Verificado a nivel de eje —`coste.test.ts` prueba que la cifra sostenida nunca se aplica a un no-`PHEV`— porque el *snapshot* de catálogo entero se movió a la vez por `product/0039`, consolidada el mismo día. Queda fuera y anotado como deuda: con `cargaEnCasa` activado, un enchufable sigue puntuando con el ponderado, sin factor de utilización que reparta kilómetros entre modo eléctrico y sostenido |
| P18 | **El espacio de atrás, medido en vez de inferido**: `habitabilidad` puntúa la batalla como proxy del sitio de quien va detrás, y el propio doc de estado reconoce que reparte entre habitáculo y vanos | `consolidada` | Detectada el 2026-09-06: la ficha de *mediciones propias* de km77 —la misma fuente que el catálogo ya usa para la anchura de hombros— publica «Distancia del respaldo al respaldo delantero» en la segunda fila, comprobado fila a fila sobre la ficha del Kia EV3. **`product/0039`, consolidada el 2026-09-06**: `Car` declara `rearLegroomMm` obligatorio, y `habitabilidad` pasa a puntuar `0,5×escala(rearLegroomMm) + 0,5×escala(anchura de hombros)`, con anclajes en 810 mm (BMW i7 xDrive60, el mismo modelo que ya ancla la batalla) y 590 mm (Toyota Aygo X Cross Play), medidos sobre once modelos ajenos al catálogo. `wheelbaseMm` deja de puntuar y queda informativa, mismo trato que `generation`. Dato dado de alta para los veintiún registros, con dos —BMW X1 xDrive25e y Nissan X-Trail e-Power— declarando el mínimo de un rango publicado por tener la segunda fila deslizante, anotado en `notes`. **Lo que la propuesta daba por hecho y resultó falso**: esa tabla no cierra la deuda de hombros mezclados, la actualiza — km77 publica «mínima» *o* «máxima» según el modelo, nunca las dos, así que la spec se limita a declarar en la etiqueta de cada fuente cuál de las dos hay detrás de cada valor, sin cambiar ningún valor. **Medido al consolidar**: la subnota de espacio de piernas correlaciona r ≈ 0,06 con el maletero sobre los dieciocho publicados —más independiente aún que el r = 0,28 de `product/0033`—, así que el eje no repite lo que ya mide `carga`. La clasificación publicada mueve doce de sus dieciocho puestos; el podio (Tucson HEV, Tucson PHEV) y el fondo (Corolla Cross, C5 Aircross, Compass) no cambian, el mayor salto es el Mazda CX-5 —6.º a 10.º— y el Kia EV5 en sentido contrario —10.º a 7.º—. **Corregida por `product/0040`, consolidada el 2026-09-07**: el criterio del **mínimo** para los dos coches con banqueta trasera deslizante estaba mal razonado —un coche con banco fijo publica un solo número, que ya es el mejor que va a dar, así que enfrentar su único caso al peor caso del que sí puede mover el banco castiga la capacidad—. Pasan a declarar el **máximo** del rango (X-Trail e-Power 560 → 770 mm, X1 xDrive25e 620 → 760 mm), con `adjustable: true` en la fuente y el rango entero citado en su etiqueta, y la ficha lo enseña con la marca `↔`. Medido: la subnota de espacio de piernas del X-Trail pasa de 0,00 —saturaba el suelo— a 9,13, la misma que el Tucson HEV, que es literalmente el mismo hueco; en el ranking publicado sube del 11.º puesto (53,25 %) al 6.º (58,96 %) y no se mueve ningún otro total. **Corregido de paso al consolidar**: la leyenda de la ficha nombraba diez de las trece magnitudes «más es mejor» —le faltaban espacio de piernas atrás, carga máxima en techo y autonomía eléctrica, las tres llegadas a `POLARITY` sin llegar a ese párrafo—, y la marca de estimado ya tenía leyenda en el pie de la aplicación mientras la nueva no, así que las dos van ahí ahora |
| P19 | **Seguridad**: hoy la estética pesa 6 y el resultado de choque no pesa nada — cero menciones de Euro NCAP, seguridad pasiva o Isofix en `docs/`, `specs/` y `src/`, comprobado el 2026-09-06 | `en espera` | Es la única magnitud de valor que no aparece en ninguna parte del proyecto, y los datos son públicos, gratuitos y por modelo. El obstáculo real, y por eso no es un añadido trivial: **los protocolos no son comparables entre años** —un 5 estrellas de 2017 no es el de 2024, y el protocolo volvió a cambiar en 2026—, que es exactamente la objeción del **ADR 0009** al calendario. Se resolvería como ya se resolvió `generation`: declarar el año de protocolo junto al dato y puntuar los **porcentajes por pilar** —adulto, infantil, usuario vulnerable, asistencias—, nunca las estrellas. Condición antes de comprometer trabajo, la misma que manda la casa: comprobar si separa a los dieciocho, porque puede repetirse lo del índice OCU, donde casi todos caen en el tercio alto y el eje deja de distinguir |
| P20 | **El consumo de los eléctricos en autopista**: el WLTP mixto con el que `coste` puntúa a los cinco eléctricos tampoco describe el uso declarado —viajes largos—, y en un eléctrico la distancia entre ciclo mixto y autopista es mucho mayor que en un térmico | `en espera` | Nace el 2026-09-06 como la otra cara de P17, y `product/0038` la deja fuera de alcance a propósito: no es la misma magnitud ni la misma fuente. Condición para decidir: encontrar una cifra de autopista publicada **con el mismo método** para los cinco eléctricos del catálogo —y para los térmicos, o el eje compararía cosas distintas—, y medir si mueve la clasificación. Si no existe con método común, se descarta con su motivo, como se descartó P12, y no se estima |
| P21 | **La garantía no mide fiabilidad, y pesa el 30 % del eje que la mide**: `fiabilidad` combina el índice OCU y los años de garantía al 0,7/0,3, un reparto que `product/0007` declaró heredado y dejó fuera de alcance sin defenderlo | `consolidada` | Nace el 2026-09-07 de una objeción del usuario: antes de los cinco años es raro que un coche normal tenga un fallo crítico, así que los años de garantía informan de la estrategia comercial de la marca más que de cuánto se avería el coche. **Medido sobre los dieciocho publicados** con `scoreCatalog` y los pesos por defecto: la garantía aporta entre 1,18 (los seis coches de 3 años) y 3,00 (los tres Kia, de 7), o sea **12,73 puntos de total y 3,18 pp** de la nota publicada; **comprime** el eje en vez de separarlo —el recorrido cae de 9,86 a 8,46 puntos—; su ancla en 0 años es un **suelo regalado**, porque ningún coche a la venta baja de los 3 del mínimo legal y el Compass no puede sacar menos de 1,18 en el eje de fiabilidad; y la curva en S tiene su **máxima pendiente en 3,5 años** (2,13 puntos/año entre 3 y 4 frente a 0,55 entre 6 y 7), es decir separa al máximo donde casi nada se rompe y se aplana justo en los años que la garantía sí paga. **El estimado en euros**, hecho como manda la casa (precedente P9) y sin datos nuevos, usando `coste` como tipo de cambio: los 12,73 puntos equivalen, en el punto de máxima pendiente de la escala de precio, a **7.471 €** —y a más en cualquier otro punto—, o a 50,9 €/mes de coste de uso, que a los doce años escritos detrás del 50/50 de `coste` son **7.335 €**; el Corolla Cross tendría que costar **9.439 € menos** para recuperar por precio lo que pierde por tener 3 años en vez de 7. **El argumento decisivo lo escribió la propia `product/0007`** al rechazar el índice de satisfacción de la OCU: no se mete una señal ajena «dentro del único eje cuyo trabajo es decir si el coche se avería» — y los años de garantía son una señal de política comercial. **`product/0041`, consolidada el 2026-09-07**: el eje pasa a ser la nota del índice OCU a secas, la garantía queda como información que no puntúa —el trato que ya recibía la extensión condicionada—, y el eje se llama «Fiabilidad». Mueve seis puestos de dieciocho sin tocar podio ni fondo; el mayor, X-Trail e-Power 6.º → 4.º. **Lo que se aprobó sabiéndolo**: el Compass pasa de 1,18 a 0,00, así que el 64 asignado a Jeep —convención, no medición— deja de estar amortiguado y decide solo su nota de fiabilidad. **Tres cosas que solo aparecieron al implementar**, ninguna prevista en la spec: (a) el par EV3-vs-Civic e:HEV, que el *snapshot* de `scoreGap` fija desde `product/0029`, baja de +1,6 a +0,6 pp — Kia y Honda comparten índice OCU (89), así que empatan de verdad en el eje y **todo** lo que los separaba en fiabilidad era la garantía; (b) los coches que pueden liderar con alguna combinación de pesos pasan de trece a **catorce**, y el decimocuarto es el Corolla Cross, que es exactamente el argumento de la spec — con la garantía dentro, la marca con mejor índice de averías del catálogo no podía liderar con ningunos pesos —, y de paso el primer cara a cara de la calibración pasa a ser Corolla Cross contra Compass; (c) el rótulo corto «Fiabilidad» es prefijo del bloque de ficha «Fiabilidad y respaldo» y de la fila «Fiabilidad OCU», así que la comprobación de que ninguna etiqueta de eje se filtra al cara a cara pasa a excluirlo con una expresión explícita, como ya hacía con «Estética» |
| P22 | **La garantía donde sí se puede medir: euros y batería.** Si la garantía sale de `fiabilidad` (P21), la pregunta que queda es si vale algo en `coste`, que es el único eje denominado en dinero; y, aparte, que dieciséis de los dieciocho publicados son electrificados y el fallo caro de un electrificado es la batería de tracción, con garantía propia que el catálogo no declara en ningún campo | `en espera` | Nace el 2026-09-07 como el fuera de alcance explícito de `product/0041`. Las dos mitades necesitan un dato que hoy no existe en el catálogo: un **coste esperado de reparación por año de vida** con fuente publicada, para que la garantía entre en `coste` como euros y no como nota; y los **años y kilómetros de garantía de batería** de cada electrificado, con fuente del fabricante. Condición antes de comprometer trabajo, la de siempre: comprobar que el dato existe con método común para todos los candidatos —o se descarta con su motivo, como P12, y no se estima— y que separa a los dieciocho. Ojo a lo que P21 ya midió: la garantía general puntuaba como si valiera más de 7.500 €, y el sentido de traerla a `coste` es justamente que compita por su tamaño real frente a los 7.261 € de recorrido del coste de uso y los 15.203 € de la depreciación (P9) |
| P23 | **La clasificación no compara**: el podio enseña posición, nombre, línea de apoyo, porcentaje y barra —todo propiedades de cada coche a solas—, y lo único que dice por qué uno va por delante de otro está detrás de un clic y compara contra el líder, no contra el vecino de puesto | `consolidada` | Nace el 2026-09-07 de una petición directa del usuario, no del repaso de producto. Es vecina de **P13**, descartada, y el argumento nuevo que la separa es doble: P13 miraba la **renuncia** del que gana y vivía en la ficha, previo clic; esta enseña la **fortaleza** relativa en la propia lista, sin abrir nada, y su rival no es el líder sino el clasificado inmediatamente posterior. **`product/0042`, consolidada el 2026-09-07**: `topAdvantageLine` elige la línea de mayor valor **estrictamente positivo** del reparto de `product/0029`, y cada tarjeta del podio enseña el icono de ese eje junto al nombre. No hacía falta ningún cálculo nuevo: la spec es una elección de qué línea se enseña y contra quién. **Lo que la medición dejó claro antes de implementar**: `topGapLines` no servía —la línea mayor en valor absoluto del par líder-2.º es `prestaciones` **en contra** del líder—, y medir la ventaja en `value` y no en Δnota es lo que impide que salga un eje de peso 0, hoy `prueba`. Sobre el catálogo publicado con pesos por defecto salen tres iconos distintos: `carga` (+1,5 pp), `estetica` (+4,5 pp) y `coste` (+2,1 pp). La estética del 2.º vale más que su distancia al 3.º (1,80 pp), que es por lo que la marca dice «donde más ventaja saca» y nunca «gana por esto». Quedan fuera y anotados: la marca en el resto de la lista, el segundo icono de debilidad, la cifra en pp junto al icono y el eje que decide el escalón (`crossingsInRange`) |

## Fase 0 — Base documental

| Tarea | Estado |
| --- | --- |
| Instanciar el contrato como índice + satélites | Hecha |
| Docs de estado de arquitectura, dominio y despliegue | Hecha (como `Pendiente`) |
| Plantillas de spec y de ADR | Hecha |
| ADR 0001 (formato de logs) y ADR 0002 (modelo de trabajo) | Hecha |
| CI de gates documentales | Hecha — verde en `push` a `main` y en `pull_request` |
| Fijar `main` como rama por defecto del repositorio | Hecha |
| Habilitar GitHub Pages con origen GitHub Actions | Hecha |
| Configurar branch protection en el repositorio | Hecha |

`Hecha (como Pendiente)` significa que el artefacto existe y declara su hueco;
no que el área esté documentada.

## Fase 1 — Decisión de stack

| Tarea | Estado |
| --- | --- |
| ADR 0003: Vite · React · TypeScript · npm · GitHub Pages | Hecha |
| Acotar el ADR 0001: alcance de los logs sin servidor | Hecha |
| Fijar `service.name` (`comparador-coches-web`) | Hecha |
| Aplicación única, no monorepo | Hecha |
| Instalar los gates de código en CI | Hecha — `technical/0001` |
| Ampliar Dependabot al ecosistema `npm` | Hecha — `technical/0001` |
| Decidir si `validate_docs.py` se porta a TypeScript | Hecha — se porta ahora que `technical/0001` está `consolidated` |

## Fase 2 — Andamiaje y dominio

| Tarea | Estado |
| --- | --- |
| `technical/0001` — andamiaje del proyecto y gates de código | `consolidated` |
| `product/0001` — explicabilidad de la puntuación y fuentes | `consolidated` |
| Resolver las decisiones abiertas de `product/0001` | Hecha |
| Gate humano: aprobar ambas specs | Hecha |
| Implementar, verificar y consolidar `technical/0001` | Hecha |
| Sitio desplegado y verificado en GitHub Pages | Hecha — `https://g9tsrctpvg-alt.github.io/app.comparador-coches/` |
| Definir la forma de `cars.json` antes de escribirlo | Hecha — `product/0001` |
| Implementar, verificar y consolidar `product/0001` | Hecha |
| `technical/0002` — robustez del núcleo y desacoplo de la interfaz | `consolidated` |
| `technical/0003` — validador de documentación en TypeScript | `consolidated` |

`technical/0001` recorrió el ciclo completo: `approved → implemented →
verified → consolidated`, con los dos últimos criterios de aceptación
—sitio accesible en su URL de Pages, recursos resolviendo sin 404 bajo el
subpath— confirmados contra el despliegue real, no una simulación local.
Su efecto ya se lee en `docs/estado/arquitectura.md` y
`docs/estado/despliegue.md`; la propia spec queda como registro histórico.

`product/0001` recorrió el mismo ciclo completo. Su efecto ya se lee en
`docs/estado/dominio.md` y `docs/estado/interfaz.md` (nuevo); la propia spec
queda como registro histórico.

Una revisión de código posterior a la consolidación encontró cinco defectos
reales en el código que `product/0001` introdujo —el más grave, un catálogo
vacío que hace caer la aplicación entera en vez de mostrar su mensaje de
error—. No son un cambio de comportamiento de la spec consolidada, así que no
se edita: se corrigen por `technical/0002`, ya `consolidated`.

`technical/0003` cerró lo último que le quedaba a la fase: el validador de
documentación es TypeScript bajo Vitest y la CI corre sobre un único
*runtime*. **Fase 2 cerrada.**

## Fase 3 — Puntuación en escala absoluta

| Tarea | Estado |
| --- | --- |
| ADR 0004 — puntuación en escala absoluta, no relativa al conjunto | `approved` |
| `product/0002` — el eje de uso diario, en escala absoluta | `consolidated` |
| `product/0003` — el eje de coste, en dos escalas absolutas | `consolidated` |
| `product/0004` — el eje de estética, sin normalización | `consolidated` |
| `product/0005` — el eje de viaje, objetivado en dos escalas absolutas | `consolidated` |
| `product/0006` — el eje de prestaciones, en dos escalas absolutas | `consolidated` |
| `product/0007` — el eje de fiabilidad, en dos escalas absolutas | `consolidated` — cierra los seis ejes |
| Gate humano: aprobar el ADR y las seis specs de eje | Hecha — 2026-08-05, en commit propio sin implementación |
| Actualizar el catálogo con lo que las specs exigen | Hecha — batalla, garantía, índice OCU y versión del CR-V |
| Implementar, verificar y consolidar los seis ejes | Hecha |
| Consolidar en `docs/estado/dominio.md` los doce anclajes **con su razonamiento** y la curva en S | Hecha |

Los siete artefactos pasaron el gate humano el 2026-08-05. Acto seguido se
actualizó el catálogo con lo que dos de ellos necesitaban para poder
implementarse con datos ciertos: la columna de batalla que `product/0005`
exige, las cinco filas de garantía equivocadas que `product/0007` habría
puntuado, la separación entre garantía incondicional y extensión condicionada,
el índice OCU con su fuente publicada, y la versión del CR-V, que sus 579 L de
maletero identifican como la HEV 4x4. Los seis ejes recorrieron el ciclo
completo —`implemented → verified → consolidated`— el 2026-08-06, cada uno
en su propia rama y PR, apiladas en orden porque comparten andamiaje
(`scoreOnAbsoluteScale`, el campo `scale` del desglose). **Fase 3 cerrada.**

**Los pesos no son tarea de nadie.** Son un control de la interfaz
—`WeightSliders`—: el usuario los mueve en vivo y ve el efecto. `DEFAULT_WEIGHTS`
es solo el punto de partida. Con escalas absolutas cada eje mueve lo que los
candidatos difieren en él, y eso es lo correcto: forzar influencia desde el
peso sería reintroducir a mano lo que el ADR 0004 quita.

## Fase 4 — Migración del artefacto

| Tarea | Estado |
| --- | --- |
| ADR 0006 — los estilos de la interfaz: CSS propio con tokens | `approved` |
| ADR 0007 — el reparto de áreas de estado de este proyecto | `approved` |
| `product/0008` — el tipo de motor, visible en la comparativa | `consolidated` |
| `technical/0004` — fundamento de estilos: tokens y primitivos | `consolidated` |
| `product/0009` — la comparativa se lee de un vistazo | `consolidated` |
| `product/0010` — diseño responsive real | `consolidated` |
| `product/0011` — la página que explica cómo se calcula todo | `consolidated` |
| `product/0012` — configuración persistente y compartible | `consolidated` |
| `product/0013` — la ficha técnica comparada | `superseded` por `product/0018` |
| `product/0014` — la ficha del modelo y sus fotos | `implemented` — un criterio de aceptación no se puede cumplir tal como está escrito (ver deudas abiertas); el resto, verificado |
| Cerrar las decisiones abiertas de las seis specs | Hecha — las cinco de producto por decisión propia, y las dos de doc de estado por el ADR 0007, que las contesta a la vez |
| Gate humano: aprobar los ADR 0006 y 0007 y las seis specs | Hecha — 2026-08-06, en commit propio sin implementación |
| Cerrar las cuatro decisiones abiertas de `product/0014` | Hecha — 2026-08-06, por decisión propia |
| Gate humano: aprobar `product/0014` | Hecha — 2026-08-06, en commit propio sin implementación |
| Implementar, verificar y consolidar `product/0008` | Hecha |
| Implementar, verificar y consolidar las siete specs nuevas | Cerrada — `technical/0004`, `product/0011`, `product/0013` (superseded) y las cinco anteriores, todas resueltas; `product/0014` es la única que se queda en `implemented`, por el motivo de arriba, no por falta de verificación |

`product/0008` vive aquí y no en la fase 3 porque es presentacional: su propia
spec declara que no depende del ADR 0004 ni de que ningún eje haya migrado, y
puede implementarse antes o después.

**Las cuatro tareas que la fase tenía sin spec ya la tienen.** «Terminar de
traer el artefacto» es `product/0009`, que lo plantea como lo que de verdad
falta —la jerarquía visual, no las fórmulas, que están en `src/domain/` desde
`product/0001`—; el responsive es `product/0010`; la página de explicación es
`product/0011`; la persistencia y el enlace compartible son `product/0012`.
`technical/0004` y el ADR 0006 son el andamiaje que las tres primeras
necesitan y que ninguna de ellas debía montar por su cuenta: hoy el proyecto
no tiene **ni una línea de CSS**, así que la primera hoja de estilos que se
escriba fija el modelo para todas las demás. Esa decisión se toma antes, en
un ADR, y no como residuo de la primera implementación que llegue.

**La fase tenía una quinta tarea que nadie había registrado.** El fuente del
artefacto, disponible desde el 2026-08-06, enseña que tiene **dos vistas**: la
clasificación —lo único migrado— y una **ficha técnica** comparada contra el
Alfa Romeo Giulietta, con columnas de diferencia y una métrica de litros de
maletero por metro cuadrado de huella. No estaba en este roadmap, ni en
`docs/estado/interfaz.md`, ni en ninguna spec. Es `product/0013`, y con ella
la fase deja de ser «traer el aspecto» para ser lo que siempre fue: traer
media aplicación.

**Orden de implementación dentro de la fase.** ADR 0006 → `technical/0004` →
`product/0009` → `product/0010`. `product/0013` va después de `product/0010`,
y comparte con `product/0011` el mecanismo de navegación por fragmento de URL,
así que la primera de las dos que se implemente lo monta y la otra lo
reutiliza. `product/0012` es ortogonal y cabe en cualquier hueco, y
`product/0008` no depende de ninguna.

**La fase 3 ya no bloquea a `product/0011`.** Se cerró el 2026-08-06, con los
doce anclajes y la curva en S consolidados en `docs/estado/dominio.md`. La
única dependencia dura que tenía la página de explicación está satisfecha, y
el orden de arriba pasa a ser de conveniencia —verse como el resto de la
aplicación— y no de bloqueo.

**El artefacto de referencia está transcrito, no enlazado.** El fuente vive
fuera del repositorio y no se puede consultar desde aquí, así que su sistema
de diseño —la paleta de siete papeles, las cifras en monoespaciada, los
primitivos y la composición de la fila del ranking— está transcrito en la
sección *El artefacto de referencia* de `product/0009`. Una referencia que no
se puede abrir no es una referencia. Lo que el artefacto **no** aporta es
diseño responsive: no tiene una sola media query, y su columna de 560 px es el
punto de partida de `product/0010`, no su respuesta.

**Por qué la página que explica los cálculos importa más ahora.** El desglose
por eje responde «de dónde sale este número» coche a coche, pero no hay ningún
sitio que explique el modelo entero de una vez: qué mide cada eje, de dónde
sale cada anclaje, qué significan los pesos y qué supuestos entran en el
coste. Es contenido distinto del desglose, no un resumen de él. Con las
escalas absolutas ya en producción, una nota pretende significar algo por sí
misma —«este coche es bueno en esto»—, y eso solo es interpretable si la
escala se puede consultar. La escala es justo lo que hace la nota legible, y
hoy no está en ninguna parte de la aplicación.

**Una séptima tarea se sumó el 2026-08-06, ya con la fase en marcha.**
`product/0013` había dejado dicho que «la ficha» no estaba declarada en
ningún sitio: la tabla comparada enseña cinco de las dieciocho magnitudes del
catálogo, y la aplicación no tenía ni una imagen. `product/0014` responde a
eso: declara la ficha completa por bloques y añade una tercera vista —una
columna por modelo, fila por característica, con la columna de nombres y la
del modelo elegido como comparación fijas a la izquierda, y la foto de cada
modelo como cabecera de su columna—. Las fotos se enlazan por URL absoluta,
sin copiarlas al repositorio. Recorrió las cuatro fases de gate y
`draft → approved → implemented` en la misma sesión de trabajo, con la CI
entera verde en local y cobertura al 100 %.

## Fase 5 — Rediseño y ficha única

| Tarea | Estado |
| --- | --- |
| ADR 0008 — una tipografía propia, servida desde el repositorio | `approved` |
| `technical/0005` — refuerzo del sistema visual: jerarquía, estados y shell | `consolidated` |
| `product/0018` — una sola ficha, con diferencias contra el modelo elegido | `consolidated` |
| Gate humano: aprobar el ADR 0008 y las dos specs, y marcar `product/0013` como `superseded` | Hecha — 2026-08-08, en commit propio sin implementación |
| Implementar y verificar las dos specs | Hecha — CI entera en verde en local, cobertura 100 % en `domain/`+`data/`+`logging/`, verificación manual en navegador a 320/592/960/1440px, despliegue real confirmado tras el merge de PR #57 |
| Consolidar `docs/estado/interfaz.md` y `dominio.md`, y las specs (`technical/0005`, `product/0018`, `technical/0004`, `product/0011`) | Hecha — 2026-08-12. `product/0014` se queda fuera: sigue `implemented`, no `verified` (ver deudas abiertas), pero su comportamiento vigente —fotos, columna fijada, diálogo— ya se lee en `docs/estado/interfaz.md` y `dominio.md`, escrito como parte de esta misma consolidación porque `product/0018` la enmienda sin sustituirla |
| `product/0019` — la portada enseña el coche | **Descartada** el 2026-09-04, por decisión del usuario, antes del gate. El fichero de spec se borra y el número queda quemado: no se reutiliza |
| `product/0020` — los campos esenciales destacan precio y potencia | `consolidated` |
| `technical/0006` — menú de navegación: pastillas y selector en móvil | `implemented` — dos criterios de aceptación no se cumplen tal como están escritos, uno no es comprobable sin desplegar (ver deudas abiertas); el resto, verificado |
| Gate humano: aprobar `product/0020` y `technical/0006` | Hecha — 2026-08-12, en commit propio sin implementación, tras confirmación explícita del usuario en modo plan |
| Implementar y verificar las dos specs | Hecha — CI entera en verde en local, verificación manual en navegador (pastillas y `<select>` a 320/592/960/1440px, navegación real del `<select>`, foco visible en los dos) |
| Consolidar `product/0020` en `docs/estado/interfaz.md` | Hecha — 2026-08-12. `technical/0006` se queda fuera: sus criterios pendientes bloquean `verified` (ver deudas abiertas) |
| `technical/0007` — anclaje de eje en el desplazamiento táctil de la ficha | `consolidated` |
| Gate humano: aprobar `technical/0007` | Hecha — 2026-08-12, en commit propio sin implementación |
| Implementar y verificar la spec | Hecha — CI entera en verde en local, verificación manual con Playwright simulando la secuencia de eventos táctiles (`touchstart`/`touchmove`/`touchend`/`touchcancel`), con el límite honesto de que este entorno no tiene una pantalla táctil real |
| Consolidar `technical/0007` en `docs/estado/interfaz.md` | Hecha — 2026-08-12 |
| `technical/0008` — el anclaje de eje no desactiva el scroll del eje bloqueado | `consolidated` |
| Gate humano: aprobar `technical/0008` | Hecha — 2026-08-12, en commit propio sin implementación, tras confirmación explícita del usuario en el chat |
| Implementar y verificar la spec | Hecha — CI entera en verde en local, verificación manual con Playwright: control frente al propio scroll-snap del navegador (un `scrollLeft += 500` sin gesto activo se reencaja solo a `529`; con el eje anclado, el mismo `+= 500` vuelve exacto a `1`, no al punto de anclaje más cercano), más los casos de `technical/0007` repetidos sobre el nuevo mecanismo |
| Consolidar `technical/0008` en `docs/estado/interfaz.md` | Hecha — 2026-08-12 |
| `technical/0009` — afinado visual de superficies y controles | `consolidated` |
| Gate humano: aprobar `technical/0009` | Hecha — 2026-08-14, en commit propio sin implementación, tras confirmación explícita del usuario en modo plan |
| Implementar y verificar la spec | Hecha — CI entera en verde en local (369 tests, cobertura 100 %), y los once criterios cerrados contra una medición: los catorce pares de contraste par a par, la caja del pulgar medida sobre el elemento renderizado, `accentColor` leído del estilo calculado y el diálogo de la foto ejercitado de punta a punta con las imágenes externas sustituidas en la capa de red, que es lo único que este entorno no alcanza |
| Consolidar `technical/0009` en `docs/estado/interfaz.md` | Hecha — 2026-08-14 |
| `technical/0010` — la barra de la ficha: cuatro controles con la misma forma | `consolidated` |
| Gate humano: aprobar `technical/0010` | Hecha — 2026-08-14, en commit propio sin implementación, tras confirmación explícita del usuario en modo plan, con la duplicación del control de comparación puesta sobre la mesa antes de elegir |
| Implementar y verificar la spec | Hecha — CI entera en verde en local (376 tests, cobertura 100 %), y los trece criterios cerrados contra una medición sobre el build: la barra pasa de 3 filas y 221px a 2 filas y 120px a 390px, y de 1 fila y 69px a 1 fila y 54px en escritorio, con las cuatro pastillas del mismo ancho y la misma altura a los siete anchos probados; sincronía comprobada en las dos direcciones entre el `<select>` y los radios de cabecera |
| Consolidar `technical/0010` en `docs/estado/interfaz.md` | Hecha — 2026-08-14 |
| `technical/0011` — color e icono por eje | `consolidated` |
| Gate humano: aprobar `technical/0011` | Hecha — 2026-08-15, en commit propio sin implementación, tras aprobación explícita del usuario en modo plan de un plan que llevaba dentro la paleta ya medida y la enmienda a `product/0009` |
| Implementar y verificar la spec | Hecha — CI entera en verde en local (387 tests, cobertura 100 %), y los nueve criterios cerrados contra una medición sobre el build: los seis filetes y los seis iconos salen con seis colores distintos y coincidentes entre sí a 320/390/768/1440px, las seis barras del desglose también, el desbordamiento horizontal del documento es 0px en las cuatro anchuras y el objetivo táctil de los deslizadores se queda en 44px |
| Consolidar `technical/0011` en `docs/estado/interfaz.md` | Hecha — 2026-08-15 |
| `technical/0012` — atmósfera de las superficies | `consolidated` |
| Gate humano: aprobar `technical/0012` | Hecha — 2026-08-15, en commit propio sin implementación, dentro del mismo plan aprobado que `technical/0011` |
| Implementar y verificar la spec | Hecha — CI entera en verde en local (387 tests, cobertura 100 %), y los siete criterios cerrados contra una medición sobre el build: la cabecera pasa de blanco puro a `#e8f0ef` conservando sus 57px, el arranque del degradado sube el contraste del texto apagado de 4,81 a 4,93:1, los tres estados del conmutador se distinguen entre sí y del fondo con el `:hover` simulado, y los seis colores de eje de `technical/0011` no se mueven |
| Consolidar `technical/0012` en `docs/estado/interfaz.md` | Hecha — 2026-08-15 |

**`technical/0007` nace de otra revisión del despliegue** (2026-08-12): en
un gesto táctil diagonal —pensado como «hacia abajo», con un componente
horizontal mínimo—, el anclaje de scroll horizontal de la ficha
(`scroll-snap-align`) podía saltar de una columna de modelo a la siguiente
sin que quien mira la ficha lo pidiera. Amplía `technical/0005`, requisito
5, sin editarla —está `consolidated`—.

**`technical/0008` nace de un reporte del usuario sobre el propio
`technical/0007`, ya desplegado** (2026-08-12): el scroll horizontal de la
ficha se reseteaba al hacer scroll vertical, en un porcentaje alto de los
gestos aunque no siempre. Sospecha razonada: `attachScrollAxisLock`
desactivaba el eje bloqueado con `overflow: hidden`, y `scroll-snap-type: x
mandatory` (`technical/0005`) puede perder el punto de anclaje al
reactivarlo. La corrección deja de tocar `overflow` — corrige la posición
del eje bloqueado a mano, en cada evento `scroll`, en vez de desactivar el
eje—. Amplía `technical/0007` sin editarlo —está `consolidated`—.

**`product/0020` y `technical/0006` nacen de revisar el despliegue real**
(2026-08-12): con el rediseño ya visible en producción, el vistazo inicial
de la ficha resultó corto en precio y potencia, y el menú de navegación —el
elemento más plano de la cabecera— quedó pendiente de un tratamiento visual
a la altura del resto, además de arrastrar un `overflow-x: auto` que ningún
otro punto de la interfaz necesita en móvil. Ninguna de las dos toca
`product/0018` ni `technical/0005` directamente —están `consolidated`, y
`docs/proceso/consolidacion.md` prohíbe editarlas—: son specs nuevas que las
amplían, con el mismo precedente que `product/0016` sentó al ampliar
`product/0014` sin tocar su fichero.

**Qué motiva la fase.** Dos cosas independientes que se hacen juntas porque
tocan los mismos ficheros:

1. **La aplicación se ve como lo que es, una traducción literal del
   artefacto.** No hay ni un `:hover` ni un `:active` en los dieciséis
   ficheros CSS del repositorio; las cuatro páginas abren con el mismo `<h1>`
   a 30 px, de modo que el elemento más grande de cada pantalla nunca dice
   dónde estás; esa cabecera está copiada literalmente en tres componentes con
   sus clases duplicadas en tres módulos; el cuerpo de las dos tablas va a
   11 px; y la familia tipográfica la elige el sistema operativo de quien
   mira. El ADR 0006 ya señaló las tres carencias del artefacto —foco,
   `:hover` y media queries— y arregló dos.
2. **Hay dos vistas que son la misma vista.** Las seis magnitudes de
   `#/ficha-tecnica` son un subconjunto exacto de las veinte de
   `#/ficha-completa`, y sus dos módulos de dominio ya están acoplados. Lo
   único que la técnica tiene y la completa no es la Δ; lo único que la
   completa tiene y la técnica no es, entre otras cosas, el mecanismo que esa
   Δ necesitaría para dejar de estar clavada contra la Giulietta: la columna
   fijada ya es «el modelo contra el que comparo», pero luego no resta.

**Orden de implementación.** ADR 0008 → `technical/0005` → `product/0018`.
No es de conveniencia: la escala tipográfica depende de la altura de x de la
familia que la pinta, y la ficha unificada consume el shell, el primitivo de
tabla y los papeles de dirección que `technical/0005` declara. Al revés habría
que escribir dos veces la cabecera que aquélla elimina.

**`product/0019` se descartó el 2026-09-04, y la portada no enseña el coche.**
Estuvo sin redactar a propósito —enseñar la foto **cambia qué información
muestra la portada**, así que era producto y no cabía en `technical/0005`—, se
redactó ese día, cuando ya era la única entrega de la fase sin spec, y no llegó
al gate humano: **decisión del usuario, sobre la spec ya escrita.** Con ella
fuera, lo único que la fase 5 tiene abierto es la deuda de `technical/0006`.

El motivo manda sobre el argumento de «producto acabado» que la sostenía:
**esta aplicación se usa en el móvil, y ahí el recurso escaso es el alto de
pantalla, no el atractivo.** Una foto no se añade, desplaza: empuja hacia abajo
las cifras, la línea de apoyo y el desglose por los que se entra a la portada.
Cambiar información por imagen no compensa en la vista que de verdad se usa. Lo
que la spec proponía —foto y crédito en la tarjeta del líder y en la fila
desplegada, `coverPhoto` en el dominio y una sola implementación de la
degradación— queda registrado aquí y **el fichero de spec se borra**: un `draft`
que nadie va a aprobar es ruido para quien lea `specs/product/` después. El
número `0019` no se reutiliza (`docs/proceso/ciclo-de-spec.md` §1). Dos punteros
quedan colgando a propósito y se resuelven leyendo esto: la fila de arriba en
esta misma tabla y la mención de `technical/0005`, que está `consolidated` y no
se edita.

**La redacción sí dejó un defecto encontrado**, independiente de la portada y
por tanto no descartado con ella: el cara a cara de la calibración
(`product/0035`) lee `photos.front` directo, sin `onError` y sin alternativa
cuando el coche no declara frontal, así que el C5 Aircross se enseña como «Sin
foto» teniendo dos. Queda anotado en *Deudas abiertas*, no como trabajo
comprometido.

**Lo que esta fase no toca:** la paleta —los siete papeles de `product/0009`
conservan su valor—, el esquema oscuro —sigue aplazado por el ADR 0006 con su
disparador—, la puntuación, y los datos del catálogo.

## Más adelante

No pertenece a ninguna fase: es alcance nuevo, no trabajo pendiente de una
fase abierta. Se lista para no perderlo, no para bloquear nada.

- **Despublicar y republicar un modelo — `product/0015`, `implemented`.**
  Hasta ahora la única forma de sacar un coche de la comparativa era borrar
  su entrada del catálogo, perdiendo las fuentes y las fotos que costó
  reunir. La spec añade un campo `published` a `Car` (por defecto `true`,
  así que ningún coche del catálogo actual cambió de estado al añadirlo),
  un punto único en el dominio —`publishedCars()` en `src/domain/car.ts`—
  que separa «todos los coches del fichero» de «los candidatos activos
  hoy» y que `src/ui/App.tsx` aplica antes de repartir el catálogo a
  cualquier vista, y dos skills de Claude Code —`unpublish-model` y
  `republish-model`— que activan o desactivan el campo dejando una nota
  fechada del motivo. No borra nada nunca, y no toca cómo se puntúa un
  coche publicado (el ADR 0004 ya hace que la nota de uno no dependa de qué
  otros estén hoy en la lista). Recorrió `draft → approved → implemented`
  en la misma sesión de trabajo, con la CI entera verde en local y
  cobertura al 100 %. Queda pendiente ejecutar de verdad una de las dos
  skills sobre un coche real del catálogo, como primera verificación fuera
  de los tests.
- **De dónde pueden salir las fotos — `product/0016`, `implemented`.** Tras dos
  tandas de búsqueda faltan trece de las sesenta vistas, y **diez son de
  maletero**: Wikimedia Commons es fotografía de aficionado en salones, donde
  nadie abre el portón, y el hueco no se cierra insistiendo en esa fuente. La
  spec declara qué orígenes son aceptables —sala de prensa del fabricante
  primero, Commons después, configurador oficial como último recurso—, qué se
  escribe en `credit` cuando la fuente no publica licencia con nombre, y qué
  hacer con lo que se rompe al salir de Commons (bloqueo por `Referer`,
  enlaces que caducan). **No reabre** la decisión de enlazar en vez de copiar:
  la refuerza, porque es lo que sostiene el resto. Sus dos decisiones abiertas
  se cerraron el 2026-08-07: **sí entran** importadores y concesionarios
  oficiales —los últimos, y con el crédito nombrando a cuál—, y **sí vale**
  una unidad de otro acabado o motorización **solo en maletero e interior**,
  declarándolo en `shows`. Recorrió `draft → approved → implemented` el
  2026-08-07: enmendó `product/0014` y reescribió la guía de fotos de la skill
  `add-model`. **Queda usarla**: los diez maleteros que faltan siguen ahí, y
  cerrarlos es ya trabajo de datos, no de proceso.
- **La ficha recuerda cómo la dejaste — `product/0024`, `consolidated`.**
  `product/0012` persiste la configuración —pesos, supuestos, presupuesto,
  filtro y valoraciones— pero dejó fuera, a propósito, todo el estado de
  interfaz (su requisito 13). El precio se pagaba entero en la ficha: sus
  cinco elecciones —contra qué modelo se compara, Esenciales o Completa, el
  orden, la vista de foto y el candidato enfocado en móvil— vivían en el
  `useState` de `FichaPage` y se perdían al volver. La spec añade un
  segundo objeto persistido, `ViewState` (`src/domain/viewState.ts`), con
  clave y versión propias, que **no viaja en el enlace compartible** —el
  enlace sigue reproduciendo solo `AppConfig`— y que se valida contra el
  catálogo vigente, porque dos de sus campos son ids de coche o referencia.
  Enmienda el requisito 13 de `product/0012` **solo** para esos cinco
  campos, con el precedente de `product/0016` sobre `product/0014`: la fila
  desplegada del ranking, los paneles plegables, la posición de scroll y el
  diálogo de la foto siguen sin persistirse, por decisión y no por
  descuido, verificado en vivo con Playwright. El scroll queda aplazado con
  disparador: que alguien reporte haber perdido el sitio en la tabla al
  volver. Recorrió `draft → approved → implemented → verified →
  consolidated` en la misma sesión de trabajo, con la CI entera verde en
  local (432 tests, cobertura 100 % en `domain/`+`data/`+`logging/`) y los
  veintiún criterios de aceptación cerrados contra tests unitarios y
  Playwright sobre `npm run preview`. Consolidada en
  `docs/estado/interfaz.md`.
- **La foto ampliada se recorre sin cerrar el diálogo — `product/0025`,
  `consolidated`.** Las catorce entidades de la ficha declaran 61 fotos y la
  aplicación las servía de una en una: el diálogo de `product/0014` enseñaba
  la vista pulsada y nada más, así que ver los otros ángulos del mismo coche
  obligaba a cerrar, mover el selector «Foto» de la barra —que cambia la
  vista de las catorce columnas a la vez y **persiste** esa elección
  (`product/0024`)— y volver a pulsar. La spec convierte el diálogo en un
  carrusel de las vistas que ese modelo declara, en el orden canónico de
  `PHOTO_VIEWS` y no en el del fichero de datos (`photoSequence`, en el
  dominio), con anterior/siguiente, un rótulo de texto por vista, `←`/`→`,
  la posición escrita y el mismo degradado a hueco rotulado si una `src`
  falla. No toca el selector de la barra, no persiste nada y no encadena
  modelos. Amplía `product/0014` sin editarla, con el precedente de
  `product/0016`. Recorrió `draft → approved → implemented → verified →
  consolidated` en la misma sesión de trabajo, con el gate humano en commit
  propio sin implementación, la CI entera verde en local (443 tests,
  cobertura 100 % en `domain/`+`data/`+`logging/`) y los diecisiete
  criterios cerrados contra tests unitarios y Playwright sobre
  `npm run preview`. Consolidada en `docs/estado/interfaz.md`.
- **Los anclajes de escala los fija el mercado — `product/0026`,
  `consolidated`; ADR 0010, `approved`.** Los seis ejes puntúan contra
  escalas absolutas desde la fase 3, pero los números de esos anclajes se
  habían elegido mirando dónde caían los candidatos —está escrito en
  `product/0002` y `product/0006`, que movieron un anclaje para no dejar a
  los once entre 9,1 y 9,9—. La escala había quedado centrada en la gama
  comparada: un 10 en maletero eran 620 L cuando se venden 910, y el IONIQ 5
  ya saturaba el 10 de anchura de hombros. El ADR 0010 fija el criterio
  nuevo —los dos anclajes son los extremos del turismo generalista de venta
  al público, sin deportivos ni ultralujo— y la spec lo aplica a las siete
  magnitudes de `diario`, `viaje` y `prestaciones`, con los modelos que fijan
  cada extremo y su fuente. `coste` queda fuera —su 0 de precio es el
  presupuesto, no el mercado—, `fiabilidad` ya cumplía el criterio y
  `estetica` no tiene mercado contra el que anclarse. Recorrió
  `draft → approved → implemented → verified → consolidated` en la misma
  sesión de trabajo, con el gate humano en commit propio sin implementación,
  los trece criterios cerrados contra los tests de los tres ejes y una
  ejecución directa sobre el catálogo real, y la CI entera verde en local
  (444 tests, cobertura 100 % en `domain/`+`data/`+`logging/`). Consolidada
  en `docs/estado/dominio.md` y `docs/proceso/calibracion-de-escalas.md`.
- **La ficha se ordena por cualquiera de sus magnitudes — `product/0027`,
  `consolidated`.** El selector «Orden» de la ficha ofrecía cuatro criterios
  —catálogo, longitud, anchura y precio—, los que arrastraba de la extinta
  ficha técnica, mientras la vista compara veintidós magnitudes con fuente.
  Preguntas que la ficha ya tenía contestadas en sus celdas —cuál tiene más
  maletero, cuál se deprecia menos, cuál es el más potente— obligaban a
  recorrer catorce columnas a ojo. La spec deriva las opciones de orden de
  `FICHA_FIELDS` en vez de repetirlas (`FICHA_SORT_CRITERIA = ['catalog',
  ...FICHA_FIELDS]`), las rotula y agrupa en el `<select>` con los mismos
  `FieldDef` y bloques que rotulan las filas, y da dirección al orden
  leyendo la **tabla de polaridad** que ya usa el color de la Δ: mejor
  primero, así que las tres opciones que existían —las tres «más es peor»—
  no cambian de comportamiento. No toca el conjunto de campos, ni la Δ, ni
  la versión de `ViewState`. Recorrió `draft → approved → implemented →
  verified → consolidated` en la misma sesión de trabajo, con el gate humano
  en commit propio sin implementación, la CI entera verde en local (449
  tests, cobertura 100 % en `domain/`+`data/`+`logging/`) y los diez
  criterios cerrados contra tests unitarios, el catálogo real y Playwright
  sobre el build de producción. Consolidada en `docs/estado/interfaz.md` y
  `docs/estado/dominio.md`.
- **Cuánto anda con la batería, y cuánta batería lleva — `product/0028`,
  `consolidated`.** La ficha comparaba veintidós magnitudes y ninguna decía
  hasta dónde llega un coche con la batería: lo único eléctrico del catálogo
  era `consumption`, en `kWh/100km` para los eléctricos y `l/100km` para los
  demás, así que su Δ quedaba `'unavailable'` por unidades y aun leyéndola no
  decía cuántos kilómetros había dentro. La spec declara **dos** magnitudes,
  no una, y el porqué es el hallazgo: el WLTP **no homologa autonomía
  eléctrica para un híbrido no enchufable**, así que ese dato deja fuera a
  once de los dieciocho candidatos y rellenar su columna exigiría inventar
  una magnitud; la capacidad de la batería sí se publica con el mismo
  significado para todos, y es la que compara un híbrido con otro.
  `electricRangeKm` es obligatoria en `EV` y `PHEV`, prohibida en `ICE` y
  admitida —hoy vacía— en `HEV` y `MHEV`; `batteryKwh` es obligatoria en los
  enchufables y opcional en los demás, declarada en siete de los once. Las
  dos invariantes son cruzadas con `technology` y viven en un `superRefine`
  del registro. La autonomía es `moreIsBetter`; la capacidad, `neutral`, por
  el mismo motivo que la batalla —más batería es también más peso, más precio
  y más tiempo de carga—, y se muestra con dos decimales para que 0,77 y 0,85
  kWh no se lean las dos como «0,8». Ningún eje las lee: el snapshot de
  `scoreCatalog` es idéntico. Recorrió `draft → approved → implemented →
  verified → consolidated` en la misma sesión de trabajo, con el gate humano
  en commit propio sin implementación, la CI entera verde en local (471
  tests, cobertura 100 % en `domain/`+`data/`+`logging/`) y los criterios
  cerrados contra tests unitarios, el catálogo real y Playwright sobre el
  build de producción. Consolidada en `docs/estado/dominio.md` y
  `docs/estado/interfaz.md`.
- **Por qué gana un coche a otro — `product/0029`, `consolidated`.** El
  ranking sabía explicar una nota pero no una diferencia: con dos decimales
  de menos, el Sportage HEV y el CX-5 se pintaban los dos como «56 %» en
  puestos distintos, y el EV3 y el Civic e:HEV —a 0,09 puntos porcentuales—
  resultaban ser coches opuestos por dentro sin que nada lo dijera.
  `splitScoreGap` reparte la diferencia de nota entre dos `CarScoreBreakdown`
  en la aportación de cada eje —exacto por construcción, no aproximado—, y
  `crossingsInRange`/`stableAxes` dicen qué peso, movido solo, puede darle la
  vuelta al resultado: una división exacta y no una búsqueda, porque desde
  el ADR 0004 la nota de un eje no depende de los pesos. Nace del repaso de
  producto del 2026-08-29 (propuestas P1 y P2a de la tabla de abajo), no de
  una carencia hallada al desplegar, y por eso es la primera spec de esta
  fase sin ninguna decisión abierta al redactarla: las cinco quedaron
  cerradas antes de la aprobación, con ejemplos y mockups. Declara a
  propósito que no hay empate técnico —P2b, descartada por decisión del
  usuario— y deja el bloque «Detalle ejes» en la ficha y una línea de
  resumen en cada fila desplegada del ranking, podio incluido. Recorrió
  `draft → approved → implemented → verified → consolidated` en la misma
  sesión, con el gate humano en dos commits propios sin implementación —uno
  para cerrar las decisiones, otro para aprobar—, la CI entera verde en
  local (498 tests, cobertura 100 % en `domain/`+`data/`+`logging/`) y los
  trece criterios cerrados contra tests unitarios —incluida la identidad de
  suma sobre **todos** los pares del catálogo publicado, no solo los dos
  medidos en la spec— y Playwright sobre el build de producción a
  320/390/768/1440px. Consolidada en `docs/estado/dominio.md` y
  `docs/estado/interfaz.md`.
- **El estado de decisión de cada coche — `product/0030`, `consolidated`.**
  La aplicación puntuaba y ordenaba, pero elegir es descartar y el descarte
  no se registraba en ninguna parte: lo único parecido, `published`
  (`product/0015`), es todo o nada, sin motivo ni fecha, y solo lo cambia un
  agente por *skill*. La spec da a cada coche uno de tres estados —
  `undecided` por defecto y sin guardar, `shortlist`, `discarded`—, con un
  motivo opcional y una fecha que solo se mueve cuando el estado cambia de
  verdad, en un tercer objeto persistido (`DecisionLog`) hermano de
  `AppConfig` y `ViewState`, que tampoco viaja en el enlace compartible. Un
  filtro de tres posiciones se aplica a la vez al ranking y a la ficha,
  siempre después de puntuar —un criterio de aceptación lo comprueba contra
  el catálogo real, descartando todos los coches publicados a la vez y
  verificando que la nota no se mueve—, y nunca esconde el modelo fijado
  como comparación ni a una referencia, que no tiene decisión propia. Se
  edita desde dos superficies sobre el mismo registro: en línea en la fila
  desplegada del ranking, y por un diálogo que abre la marca de la cabecera
  de columna de la ficha. Nace del repaso de producto del 2026-08-29
  (propuesta P3), con sus cuatro decisiones abiertas cerradas por el usuario
  las cuatro en contra de la recomendación del borrador: motivo opcional
  también al descartar, edición también desde la ficha, «Restablecer» que
  **no** toca las decisiones —enmienda deliberada a la promesa de «primera
  visita» de `product/0024`, con «Borrar decisiones» como acción propia y
  separada— y tres estados en vez de cuatro, sin «Candidato». Recorrió
  `draft → approved → implemented → verified → consolidated` en la misma
  sesión, con el gate humano en dos commits propios sin implementación, la
  CI entera verde en local (555 tests, cobertura 100 % en
  `domain/`+`data/`+`logging/`) y los dieciséis criterios cerrados contra
  tests unitarios y Playwright sobre el build de producción: fijar los tres
  estados desde las dos superficies, supervivencia a recargar, el mensaje de
  lista vacía por filtro, la forma del enlace compartible y las dos
  confirmaciones destructivas. Consolidada en `docs/estado/dominio.md` y
  `docs/estado/interfaz.md`.
- **Criterios eliminatorios — `product/0031`, `consolidated`.** El
  presupuesto era el único filtro duro: un coche podía ganar por puntos
  aunque incumpliera algo que quien compara considera innegociable —un
  maletero corto, un largo que no entra en el garaje—, sin que ningún
  mecanismo lo dijera. La spec da un umbral mínimo o máximo sobre
  cualquiera de las veinticinco magnitudes de la ficha
  (`EliminatoryRule`), con el operador forzado por la polaridad declarada
  del campo —solo los seis campos `neutral` ofrecen las dos opciones— y sin
  tocar `scoreCatalog`: un coche que incumple puntúa exactamente igual que
  si la regla no existiera (ADR 0004, con test contra el catálogo real). El
  presupuesto no se duplica como regla: se enseña como la primera fila,
  fija, del nuevo panel «Imprescindibles», sobre el mismo `budgetEur` que
  ya editaba «Supuestos». La clasificación se parte en un tramo elegible
  —mismo tratamiento de podio de siempre— y uno no elegible, plegado por
  defecto, que nombra la regla y el valor exactos de cada incumplimiento;
  `hideFailingRules` sustituye a `hideOverBudget` y oculta el tramo entero,
  cambio de forma incompatible que sube `CONFIG_VERSION` a `2`. Un coche sin
  la magnitud de una regla no cuenta como incumplimiento. Nace del repaso de
  producto del 2026-08-29 (propuesta P4), con el alcance recortado frente a
  la propuesta original de UX —el hint de a quién excluye una regla nueva,
  el mensaje que nombra la regla más restrictiva, las marcas a nivel de
  celda y de fila de duelo, el puente con `product/0030`, la regla
  categórica por tecnología— aprobado explícitamente por el propietario del
  proyecto en la misma conversación que la propuesta, sin decisiones
  abiertas al pasar a `approved`. Recorrió
  `draft → approved → implemented → verified → consolidated` en la misma
  sesión, con el gate humano en un commit propio sin implementación, la CI
  entera verde en local (601 tests, cobertura 100 % en
  `domain/`+`data/`+`logging/`) y los doce criterios cerrados contra tests
  unitarios y Playwright sobre el build de producción: crear una regla, ver
  el reparto en dos tramos, ocultar el tramo no elegible, copiar el enlace y
  reabrirlo con el mismo estado, ver la marca en la ficha y en la vista de
  duelo a 375px. Consolidada en `docs/estado/dominio.md` y
  `docs/estado/interfaz.md`.
- **Quien elige dice qué eje decidió — `product/0036`, `consolidated`.**
  Enmienda a `product/0035` (P5), nacida de usar la calibración por primera
  vez sobre el despliegue real: partiendo de unos deslizadores en
  `carga 5 · habitabilidad 9 · diario 8 · prestaciones 7 · fiabilidad 6 ·
  estética 6 · coste 6`, la tanda propuso `0 · 0 · 0 · 10 · 2 · 5 · 2`. No
  era ruido — era el criterio de la spec haciendo justo lo que se le había
  pedido: elegir, entre las combinaciones compatibles, la de **mayor margen
  mínimo**, que sobre un conjunto que es un cono (ADR 0011) siempre cae en
  una esquina, y con pocas respuestas deja varios ejes clavados en 0. El
  desempate por cercanía a los deslizadores que debía suavizarlo nunca llegó
  a activarse: el margen es continuo y casi nunca empata. Dos correcciones,
  medidas las dos sobre treinta perfiles sintéticos:
  1. **El representante pasa a ser la combinación más cercana al centro del
     conjunto compatible**, sin ese desempate muerto. A tres respuestas, de
     4,50 ejes en cero de media a 0,07, y de 71,5 % a 84,5 % de acuerdo con
     la clasificación real; a cinco respuestas, 88,3 %.
  2. **Quien elige puede marcar qué ejes decidieron su elección**, y eso
     añade una segunda desigualdad a la respuesta —sin esos ejes, la
     decisión no se sostiene— en vez de dejar que el algoritmo repartiera la
     explicación por su cuenta entre los siete pesos. Sube el acuerdo a
     cinco respuestas a 91,9 % y acorta la tanda de 16,8 a 13,2 preguntas de
     media. Preguntar por un eje suelto («¿cuál prefieres en capacidad de
     carga?») se consideró y se descartó: la nota de un eje ya sale de los
     datos, así que no informa de ningún peso.

  Deja sin tocar cómo se puntúa, la rejilla declarada de `product/0035` y el
  ADR 0004; corrige en su sitio la decisión 4 del ADR 0011, que nombraba el
  criterio antiguo. `CONFIG_VERSION` no sube: nada nuevo se persiste.
  Recorrió `draft → approved → implemented → verified → consolidated` el
  2026-09-02, con el gate humano en un commit propio sin implementación, la
  CI entera verde en local (680 tests, cobertura 100 % en
  `domain/`+`data/`+`logging/`, más `npm run test:recovery`) y los catorce
  criterios cerrados contra una reimplementación independiente del
  representante —incluida una demostración algebraica de por qué una
  atribución imposible no puede colar— y contra el navegador sobre el build
  de producción. Consolidada en `docs/estado/dominio.md` y
  `docs/estado/interfaz.md`.
- **Los defectos que la revisión encontró en la calibración —
  `technical/0013`, `consolidated`.** Una revisión de código posterior a
  consolidar `product/0036` —dos pasadas independientes, coincidentes en dos
  hallazgos— encontró **seis defectos reales**, verificados uno a uno contra
  el código antes de aceptarlos. Los dos con efecto visible hoy: el aviso de
  contradicción **mentía** —desde `product/0036` una respuesta aporta dos
  desigualdades si atribuye ejes, y `contradicted` las cuenta por separado, así
  que con **una sola** respuesta y una atribución imposible la pantalla decía
  «Una de tus respuestas no encaja **con las demás**», cuando no había
  ninguna otra, y además culpaba a la elección de coche en vez de a la
  atribución—; y `constraintsOf` decidía si la marca era un subconjunto propio
  por la **longitud** del array, no por los ejes distintos, así que siete
  entradas de un mismo eje se leían como «marcó los siete» y su segunda
  desigualdad se descartaba en silencio. Los otros cuatro: del paso de
  atribución **no se podía volver** —un clic equivocado en un coche obligaba a
  registrar una respuesta que ya se sabía mala y deshacerla después—, el foco
  volvía al principio del diálogo en **cada** cara a cara, `grid()` seguía
  construyendo y cacheando un `Uint8Array` de 78.124 posiciones que nadie leía
  desde que `product/0036` retiró el criterio de margen, y el `:hover` de las
  marcas de eje, con más especificidad que el `border-left` de la marca y que
  el `border-color` de la marca pulsada, se comía a la vez el color del eje y
  la señal de estar marcada. Ninguno es un cambio de comportamiento de una
  spec consolidada, así que ninguna se editó: se corrigieron aquí, con el
  precedente de `technical/0002` sobre `product/0001`. **Ninguna cifra medida
  cambia** —cuatro defectos son de interfaz, uno es código muerto y el de la
  guarda solo es alcanzable con una entrada que la interfaz no produce—, y
  `npm run test:recovery` se ejecutó para comprobarlo. Recorrió
  `draft → approved → implemented → verified → consolidated` el 2026-09-02,
  con el gate humano en un commit propio sin implementación, la CI entera
  verde en local (686 tests, cobertura 100 % en `domain/`+`data/`+`logging/`,
  más `npm run test:recovery`) y los nueve criterios cerrados contra tests
  unitarios y contra el navegador sobre el build de producción —el foco, la
  vuelta atrás y los dos colores del `:hover` se midieron ahí—. Consolidada
  en `docs/estado/dominio.md` y `docs/estado/interfaz.md`.
- **La prueba real y la hoja de visita — `product/0037`, `consolidated`,
  con el ADR 0012 detrás.** P6 y P7 juntas: la primera anotación del
  usuario que entra en la puntuación, no solo en lo que se ve. Octavo eje,
  `prueba` (0,2×Σ de cinco juicios de 1 a 5 —postura al volante, ruido,
  visibilidad, plazas de atrás, maletero por dentro—, escala lineal sin
  curva en S como la estética), y la hoja de visita en `#/visita`, que da
  y recoge esos juicios. **El ADR 0012 es la pieza de calado**: qué
  puntúa un eje cuya entrada no existe todavía para la mayoría de la
  tabla —tres o cuatro coches probados de dieciocho, lo normal—. Contestó
  con un neutro declarado y siempre rotulado (5,0, el mismo valor que
  darían los cinco juicios a 3), nunca con una exclusión del total —que
  rompería el reparto de la diferencia de `product/0029`— ni con una
  estimación desde otros ejes —el fallo exacto que ya midió `product/0005`
  al sacar el confort subjetivo de `viaje`, una valoración sin dato real
  detrás midiendo lo bonito de las fotos en vez de lo que decía medir—. El
  peso nace en 0 (`DEFAULT_WEIGHTS`) para que la clasificación del catálogo
  entero quede bit a bit igual el día que el eje aterriza, verificado
  contra `scoreCatalog.snapshot.test.ts` sin tocarlo; subirlo es «Que la
  prueba cuente», un acto explícito, nunca un efecto de guardar una prueba.
  `CONFIG_VERSION` sube a 4, con el salto `3 → 4` migrado y compuesto con el
  `2 → 3` que ya existía, así que ningún peso ni enlace ya compartido
  cambia de significado. **La calibración por preferencia revelada
  (`product/0035`) no paga por el eje nuevo**: `activeAxesOf` excluye de la
  rejilla cualquier eje constante en el conjunto que se compara —`prueba`
  mientras nadie se ha probado, el caso normal—, así que una tanda hace
  las mismas preguntas al mismo coste que antes de esta spec; en cuanto un
  coche está probado y otro no, el eje deja de ser constante y entra en la
  rejilla como los demás. La hoja de visita —índice ordenado como la
  clasificación, hoja por coche con los cinco juicios, lo que hay que
  preguntar (magnitudes con fuente estimada, más el diámetro de giro y la
  carga máxima en techo cuando faltan, las dos únicas opcionales que tiene
  sentido preguntar en cualquier concesionario), los tres ejes en los que
  peor queda el coche y una nota libre— es **determinista**: la misma
  función de datos pinta la pantalla y genera lo que copia el botón
  «Copiar», así que las dos nunca pueden desincronizarse. Recorrió
  `draft → approved → implemented → verified → consolidated` el
  2026-09-03, con el gate humano en un commit propio sin implementación, la
  CI entera verde en local (773 tests, cobertura 100 % en
  `domain/`+`data/`+`logging/`, más `npm run test:recovery`) y los
  veintitrés criterios cerrados contra tests unitarios y contra el
  navegador sobre el build de producción —la persistencia de un juicio y
  de una nota tras recargar, que «Restablecer» no las toca, que contestar
  un juicio no mueve ningún peso, y el recorrido completo a 320px, se
  midieron ahí—. Consolidada en `docs/estado/dominio.md` y
  `docs/estado/interfaz.md`.
- **Eje de autonomía y repostaje.** Es la mayor diferencia práctica entre los
  once candidatos en un viaje largo —los térmicos e híbridos hacen 640-950 km
  con un depósito, los eléctricos la mitad en autopista— y el modelo es hoy
  ciego a ella. Queda fuera de `product/0005` a propósito: meter eléctricos y
  térmicos en una misma escala de alcance mezcla cosas distintas, porque lo
  que molesta no es solo el alcance sino el tiempo de repostaje. Necesita
  spec propia. **Parte de los datos ya no faltan:** `product/0028` declara la
  autonomía eléctrica WLTP de los siete enchufables y la capacidad de batería
  de catorce registros, sin que ningún eje las lea. Lo que sigue sin estar en
  el catálogo es el otro lado de la pregunta —potencia y curva de carga,
  capacidad del depósito— y la decisión de fondo: cómo se puntúa en una misma
  escala algo que se recupera en cinco minutos y algo que tarda horas.
- **Eje subjetivo de conducción, tras probar los coches.** `product/0037`
  ya construyó la parte que dependía del proyecto —tener el sitio donde
  anotarlo—; lo que queda aquí es lo que no puede automatizarse: butacas,
  ruido, suspensión, lo que una ficha técnica no recoge, exigen conducir de
  verdad cada candidato. No depende del proyecto sino de hacerlo, y por eso
  sigue sin poder ser tarea de una fase.

## Proceso

El proceso —`docs/proceso/` y los ADR que lo gobiernan— no es entregable de
ninguna fase, pero sí es trabajo del proyecto y tiene estado. Vive aquí para
que no acabe archivado en la fase que resulte estar abierta.

| Tarea | Estado |
| --- | --- |
| ADR 0005 — los ADR son documentos de estado, no deltas | `approved` |
| ADR 0007 — el reparto de áreas de estado de este proyecto | `approved` |
| Apuntar `docs/proceso/consolidacion.md` §4 al ADR 0007 en vez de repetir la tabla | Hecha — y §4 pasa a mandar sobre *cuándo* se crea un doc, no sobre cuáles hay |
| Cambiar la regla de corrección en `docs/proceso/adrs.md` | Hecha |
| Añadir `Historial` a `docs/decisions/TEMPLATE.md` y exigirlo en el validador | Hecha — condición de error 16, ahora cinco secciones |
| Convertir los cuatro addenda vigentes al nuevo formato | Hecha — 0001, 0002, 0003 y 0004 |
| Escribir el método de calibración de escalas | Hecha — `docs/proceso/calibracion-de-escalas.md` |
| Registrar la invariante entre ejes en el ADR 0004 | Hecha |
| Registrar los dos tests que no se escriben, y cuatro anti-patrones nuevos | Hecha — `ci-y-guardarrailes.md` §8, anti-patrones 11-14 |
| Exigir que la consolidación se lleve el porqué, no solo el qué | Hecha — `consolidacion.md` §1 |

## Deudas abiertas

Toda deuda conocida se escribe. Una deuda no registrada no es una deuda: es
una sorpresa esperando fecha.

| Deuda | Detectada | Condición de cierre |
| --- | --- | --- |
| Acciones de GitHub fijadas por etiqueta de major, no por digest; TruffleHog va en `@main` | 2026-08-01 | Fijar cada acción a un SHA y dejar que Dependabot las actualice |
| **Los pesos por defecto no se han vuelto a derivar tras `product/0041`.** Salieron de la tanda de `product/0035` con `fiabilidad` midiendo dos cosas —índice OCU y años de garantía—; desde el 2026-09-07 mide una sola. El peso se queda en 7 a propósito: bajarlo a ojo sería exactamente el número inventado que `product/0035` y el ADR 0011 existen para evitar, y la spec lo dejó fuera de alcance con ese motivo escrito. Efecto conocido y ya medido: los coches que pueden liderar con alguna combinación de pesos pasan de trece a catorce | 2026-09-07 | Volver a correr la tanda de calibración sobre el eje nuevo y ver si el 7 se sostiene; es trabajo de `product/0035`, no una corrección puntual |
| **El desglose de eje no lleva la marca de banqueta deslizante.** `product/0040` la puso en la ficha —celdas y leyenda— y en el pie de la aplicación, pero no en `AxisBreakdown`/`InputDatum`, lo que se despliega al abrir una fila del ranking: ahí el espacio de piernas del X-Trail e-Power y el del X1 xDrive25e se leen como cualquier otro dato fijo. Es **límite explícito de la spec, no olvido**: el usuario pidió verlo en la ficha, y extenderlo al desglose es simétrico pero no lo pidió nadie | 2026-09-07 | Que alguien quiera la marca también en el desglose: `product/0040` está `consolidated` y no se edita, así que va en una spec nueva —pequeña, porque el dato ya viaja en la fuente (`adjustable`) y el componente ya existe (`AdjustableMark`)— |
| **El techo de la escala de espacio de piernas sigue declarado con el criterio antiguo.** `product/0040` cambia el catálogo al **máximo** del rango cuando la banqueta es deslizante, pero el anclaje de `habitabilidad` —BMW i7 xDrive60, 810 mm— se fijó en `product/0039` tomando el **mínimo** de su propio rango, y esta spec no toca anclajes a propósito (ADR 0010). Así que hoy los valores del catálogo y el techo contra el que se puntúan se leen con dos criterios distintos, y la escala es **algo más generosa** de lo que sería con los dos alineados. No invalida ninguna nota —el orden entre candidatos no depende del techo—, pero es una asimetría real y no declarada hasta ahora | 2026-09-07 | Volver a leer la ficha de km77 del BMW i7 xDrive60, tomar el máximo de su rango y decidir en una spec si el techo sube; si sube, se remide el *snapshot* entero, porque cambia el denominador de todos |
| Un recuento obsoleto, de los dos que registró el repaso del 2026-09-06. **Cerrado el de `fiabilidad`**: `product/0041` reescribió esa sección de `docs/estado/dominio.md` y el «nueve de los once candidatos» desapareció sin inventar ninguna cuenta — la frase dice ahora «la mayoría», que es lo que se puede afirmar sin el ranking completo de las 39 marcas, que el catálogo sigue sin guardar. **Cerrado también el de `scoreGap.ts`** el 2026-09-07: `product/0042` es la spec que tocaba ese fichero, y el comentario dice ya «las ocho entradas de `AXIS_ORDER`». **Queda abierto** solo el recuento exacto de marcas del índice OCU | 2026-09-06 | El recuento exacto de marcas, si alguien recupera el ranking OCU completo |
| Las cifras narrativas de «Calibrar los pesos eligiendo coches» en `docs/estado/dominio.md` —97,1 % y 81,2 % de acuerdo, trece líderes posibles, 153 enfrentamientos, la propuesta `5,8,10,5,10,8,5`, los porcentajes a tres y cinco respuestas— se midieron una vez, al redactar `product/0035` y `product/0036`, contra el catálogo de entonces. `product/0038` y `product/0039` (2026-09-06) cambian `coste` y `habitabilidad`, así que esas cifras concretas ya no describen el sistema vigente; la única que se ha vuelto a medir es la que tiene test de regresión propio (`calibration.recovery.test.ts`), que sí se ha actualizado: la línea base de los pesos por defecto contra perfiles sintéticos sube de 81,2 % a 84,3 %. Ninguna spec en curso toca `calibration.ts` ni pide remedir el resto | 2026-09-06 | Rehacer la medición completa de esa sección —perfil real, líderes posibles, enfrentamientos, tanda completa— contra el catálogo vigente, en la próxima spec que toque `calibration.ts` o cuando alguien la necesite antes |
| **Reducida a una área:** queda `observabilidad` sin doc. El «modelo de datos» deja de estar pendiente — el ADR 0007 fija que en este proyecto lo cubre `docs/estado/dominio.md`, donde el catálogo ya está descrito, y que `docs/estado/datos.md` no se crea | 2026-08-01 | Que una spec declare `docs/estado/observabilidad.md` como *Doc de estado*; reparto vigente en el ADR 0007 |
| Precios del catálogo de julio de 2026. Vigentes hoy —quince días— y no bloquean nada; `product/0003` los puntúa contra una escala absoluta, así que envejecen peor que antes | 2026-08-02 | Reconfirmar precios contra fuente vigente cuando pasen meses, y actualizar `cars.json` |
| **Disparador cumplido:** los gates de CD (smoke tests, canary) se aplazaban hasta que existiera despliegue real; ya existe (GitHub Pages, verde desde `technical/0001`) | 2026-08-03 | Definir smoke test post-deploy en una spec técnica, o registrar por qué se sigue aplazando |
| `ui/` sigue fuera del suelo de cobertura del 100%. Desde `technical/0002` sí tiene tests, pero solo de los fallos que aquella spec corrigió, y sin interacción: `renderToStaticMarkup` no hace clic ni arrastra, así que lo interactivo se sigue comprobando a mano. **La fase 4 la ensancha:** el ADR 0006 mete CSS, que `renderToStaticMarkup` no calcula, así que contraste, foco y responsive se verifican a mano por diseño, no por dejadez | 2026-08-03 | Decidir si entra en el suelo de `vite.config.ts`, y si hacen falta jsdom o *testing library* para cubrir la interacción |
| Fila de referencia del Alfa Romeo Giulietta de la especificación original no está en `cars.json`: `product/0001` no la pedía y queda fuera a propósito, no por olvido. **Disparador cumplido:** `product/0013` la pide explícitamente, y sin ella su tabla de diferencias no tiene contra qué medir | 2026-08-03 | Que una spec futura la pida explícitamente como referencia, o se cierre esta fila descartándola. Cierra cuando `product/0013` esté consolidada |
| Los datos numéricos del catálogo no declaran cota: un precio o una dimensión negativos validan sin error, justo lo que el ADR 0003 citaba como motivo para elegir Zod. Fuera de alcance de `technical/0002` a propósito: son dieciocho campos con cotas distintas, no una regla global | 2026-08-03 | Decidir la cota de cada campo y declararla en `CarSchema`, con test por campo acotado |
| `product/0003` quitó `anios`, y con él la fórmula de valor residual —`precio × res^(años/5)`— que dependía de ese horizonte: `coste` ya no la calcula. No molesta porque «pienso venderlo» está desactivado por defecto y la reventa está fuera de alcance, pero `pensandoVender` y `residualPct5y` quedan declarados sin ningún eje que los use | 2026-08-04 | Que alguien quiera analizar la reventa: entonces, spec propia que decida con qué horizonte se calcula, y si `pensandoVender`/`residualPct5y` se retiran o se reconectan |
| `index.html` no declara icono, así que el navegador pide `/favicon.ico` en cada carga y se lleva un 404. Cosmético y preexistente desde `technical/0001` | 2026-08-03 | Añadir un icono, o declarar explícitamente que no se quiere |
| La aceleración 0-100 del Corolla Cross 140H sigue sin verificar: motor.es publica la del 200H (197 CV, 8,1 s), que las notas del catálogo descartan por maletero, pero no da prestaciones del 140H. El catálogo mantiene 11,1 s estimados, y con escala absoluta (`product/0006`) el error va directo a la nota | 2026-08-05 | Encontrar la cifra en fuente publicada, o declarar el dato como estimado en la interfaz |
| El andamiaje de los seis ejes está copiado casi literal (mapear candidatos, puntuar cada magnitud con `scoreOnAbsoluteScale`, acotar a 0-10, construir el `Map`): un cambio en la invariante común exige seis ediciones en paralelo sin que nada las obligue a coincidir. `normalizeAll` (`normalize.ts`) ya no lo llama ningún eje —los seis migraron a escala absoluta—, y sigue en el árbol sin más uso que su propio test | 2026-08-03 | Extraer el andamiaje común a un helper en `breakdown.ts`, o registrar por qué se prefiere la repetición. Decidir si `normalizeAll` se retira o se conserva para un eje futuro que vuelva a necesitar normalización relativa |
| `product/0014` tiene **49 de las 60 fotos posibles** (`check:photos` en verde). El **interior está completo** en los doce, y `toyota-corolla-cross`, `mazda-cx-5` y `hyundai-kona-electrico` tienen las cinco. Faltan **maletero** en nueve (`kia-ev3`, `hyundai-kona-hev`, `bmw-x1-xdrive25e`, `alfa-romeo-tonale`, `kia-sportage-hev`, `honda-civic-e-hev`, `lexus-nx-350h`, `honda-cr-v-e-hev`, referencia `alfa-romeo-giulietta`) y **lateral** en `honda-civic-e-hev` y `lexus-nx-350h`. La primera tanda bajo `product/0016` confirmó que las salas de prensa **sí publican maletero** —el Kona Eléctrico salió entero de Hyundai Newsroom—, pero el acceso desde este entorno es desigual: Hyundai sirve las URLs en el HTML; Kia y Honda montan la galería con JavaScript y el navegador sin salida externa no puede renderizarla; Stellantis responde 403; Lexus Europa no resuelve | 2026-08-06, revisada el 2026-08-07 | Cerrar las once que faltan. El cuello de botella ya no es la licencia sino el acceso: hace falta o bien un navegador con salida a internet, o bien ir por los importadores/concesionarios (origen 4), que sirven HTML estático |
| **Cerrada.** El despliegue real en GitHub Pages bloqueaba `verified` en `technical/0004`, `product/0011`, `technical/0005` y `product/0018` (`docs/proceso/ciclo-de-spec.md` §5: «no existe verificado con salvedades»). Confirmado tras el merge de PR #57 a `main`: la URL pública sirve los mismos hashes de asset que produce `npm run build`, todos en `200`. Las cuatro pasaron a `verified` y se consolidaron en la misma pasada | 2026-08-06, cerrada 2026-08-12 | Ninguna — cerrada |
| `product/0014` se queda en `implemented`, no `verified`: su criterio «a 320px se leen enteras dos columnas de modelo» **no se puede cumplir tal como está escrito** con los anchos vigentes —columna de modelo a `11rem` (176px) más la fijada, 352,75px, no caben en los 288px útiles que deja el relleno de página a 320px de viewport—, una cuenta que nadie había hecho con números reales mientras el criterio esperaba «revisión visual». No es una regresión de la fase 5: la corrección que sí trajo esa fase (`scroll-padding-left`, ver commit `c505880`) evita que la columna adyacente quede completamente tapada por la fijada, pero no la hace caber entera. El resto de sus criterios ya está verificado | 2026-08-12 | Decidir: angostar la columna de modelo por debajo de `11rem` a este ancho, o reducir el relleno de página en la ficha, o reescribir el criterio para que pida lo que sí se puede cumplir (columna adyacente parcialmente visible, nunca del todo tapada). Cualquiera de las tres, en una spec propia — no es una corrección de spec histórica |
| `technical/0006` se queda en `implemented`, no `verified`: dos criterios no se cumplen tal como están escritos —(a) `overflow-x: auto` no sale de `AppHeader.module.css:.inner`, sigue haciendo falta a 320px (marca + `<select>` suman 407px sobre 320px disponibles) y justo en el borde de 592px (le faltan 31px); (b) el grupo de pastillas no compone `.buttonGhost`/`.buttonSolid`: la pastilla activa necesita un fondo persistente que `.buttonGhost` fija a `transparent` en su propia regla, y la composición entre ficheros resuelve los conflictos a favor del primitivo (hallazgo de `technical/0005`), así que ese fondo perdería siempre—, más el despliegue real, en la misma situación que las specs anteriores de esta fase. El documento en sí no se desplaza en horizontal a ningún ancho —eso sí queda resuelto—, y el resto de sus criterios está verificado | 2026-08-12 | Decidir si acortar la marca o las etiquetas de destino para que quepan sin `overflow-x: auto` a 320px justifica el cambio, o si la regla se queda como aplazamiento consciente; verificar el despliegue real tras el próximo `push` a `main` |
| Alta de `volkswagen-id4`: falta la foto de **maletero** (`check:photos` en verde con 4 de las 5 vistas) — Wikimedia Commons no tiene una vista con el portón abierto para este modelo | 2026-08-08 | Encontrar la foto en un concesionario o importador oficial español (origen 4 de `photo-sourcing.md`) |
| Alta de `volkswagen-id4`: tres magnitudes estimadas sin fuente firme para el mercado español — **altura libre al suelo** (fuentes internacionales dispares, 116-210 mm), **mantenimiento anual** (proxy de la cuota del plan Volkswagen Long Drive, no un coste de revisión desglosado) y **valor residual a 5 años** (patrón general de depreciación de eléctricos, no una fuente específica del modelo) | 2026-08-08 | Encontrar una ficha oficial en español con altura libre al suelo; un coste de mantenimiento desglosado por revisión; una fuente de valor residual específica de España para el ID.4 |
| Alta de `kia-ev5`: falta la foto de **maletero** (`check:photos` en verde con 4 de las 5 vistas), porque Wikimedia Commons no tiene una vista con el portón abierto para este modelo; y las cuatro que sí hay son del acabado **GT-Line**, no del **Earth** que puntúa la ficha desde el 2026-09-13: el GT-Line calza llanta de 19" y el Earth de 18", y el paragolpes lleva detalles propios, que es justo lo que `product/0016` no deja mezclar en frontal, lateral y trasera. Buscadas sin éxito el 2026-09-13: Commons solo publica unidades GT-Line o encuadres de 3/4 que no valen como frontal ni trasera estricta, la galería comercial de Kia Europa está entera en GT-Line (`kia-EV5-GTL-…`), y el configurador de Kia España, que sí renderiza por acabado, no se deja abrir desde este entorno. Mismo caso ya registrado del `hyundai-ioniq-5` y del `hyundai-tucson-phev`. Las dos notas de estética están, por tanto, emitidas sobre el GT-Line | 2026-08-08, revisada el 2026-09-13 | Sustituir frontal, lateral y trasera por fotos del acabado Earth, y añadir la de maletero, buscando en un concesionario o importador oficial español (origen 4 de `photo-sourcing.md`); volver a pedir al usuario las dos notas de estética cuando las fotos sean del Earth |
| Alta de `kia-ev5`: **mantenimiento anual** (rango genérico de un eléctrico en España, no un coste de revisión desglosado del modelo) y **valor residual a 5 años** (comparación con otros eléctricos del catálogo, sin histórico real: el EV5 se lanzó en 2025) estimados sin fuente firme | 2026-08-08 | Encontrar un coste de mantenimiento desglosado por revisión; esperar a que el EV5 tenga histórico de mercado de segunda mano a 5 años |
| Alta de `hyundai-ioniq-5`: faltan las fotos de **lateral** y **maletero** (`check:photos` en verde con 3 de las 5 vistas), y las de **frontal**/**trasera** son del acabado Long Range Prestige (mercado coreano), no del Light que puntúa la ficha —mismo chasis NE1 y retoque 2024/2025, pero llantas y algún detalle de parachoques pueden no coincidir— | 2026-08-08 | Buscar lateral y maletero del Light en un concesionario o importador oficial español (origen 4 de `photo-sourcing.md`); sustituir frontal/trasera por el acabado Light si aparece |
| Alta de `hyundai-ioniq-5`: **mantenimiento anual** (rango genérico de un eléctrico en España, no desglosado por revisión) y **valor residual a 5 años** (dato de mercado de EEUU, iSeeCars, no de España) estimados sin fuente firme para el mercado español | 2026-08-08 | Encontrar un coste de mantenimiento desglosado por revisión; una fuente de valor residual española específica del modelo |
| Alta de `hyundai-tucson-hev`: faltan las fotos de **lateral** y **maletero** (`check:photos` en verde con 3 de las 5 vistas) — Wikimedia Commons no tiene un perfil cercano a 90º ni una vista con el portón abierto para este modelo; la frontal tiene además un ligero ángulo, no perfectamente recta | 2026-08-08 | Buscar en un concesionario o importador oficial español (origen 4 de `photo-sourcing.md`) |
| Alta de `hyundai-tucson-hev`: **mantenimiento anual** (media de revisiones oficiales M1/M2, no un coste anual desglosado del fabricante) y **valor residual a 5 años** (comparación con el Kia Sportage HEV del catálogo, no una fuente de reventa española del Tucson) estimados sin fuente firme | 2026-08-08 | Encontrar el coste de mantenimiento anual oficial del fabricante; una fuente de valor residual española específica del Tucson HEV |
| Alta de `hyundai-tucson-phev`: faltan las fotos de **lateral** y **maletero** (`check:photos` en verde con 3 de las 5 vistas), y las de **frontal**/**trasera** son del acabado N-Line (no del Klass que puntúa la ficha, aunque sí de la misma generación retocada 2024) — Wikimedia Commons no tiene un perfil cercano a 90º ni una vista con el portón abierto para este modelo | 2026-08-08 | Buscar en un concesionario o importador oficial español (origen 4 de `photo-sourcing.md`); sustituir frontal/trasera por el acabado Klass si aparece |
| Alta de `hyundai-tucson-phev`: **mantenimiento anual** (rango genérico de revisión de Hyundai, no desglosado) y **valor residual a 5 años** (comparación con el BMW X1 xDrive25e del catálogo, no una fuente de reventa española del Tucson PHEV) estimados sin fuente firme | 2026-08-08 | Encontrar el coste de mantenimiento anual oficial del fabricante; una fuente de valor residual española específica del Tucson PHEV |
| La escala tipográfica tiene dos escalones que no consume nadie: `--font-size-2xl` (28px) y `--font-size-lg` (18px). Los `<h2>` saltan de los 40px del título de vista a los 16px del cuerpo, así que un titular de sección no tiene tamaño propio y se distingue solo por el peso. `technical/0009` lo dejó **fuera de alcance a propósito** —afinó forma y controles, no jerarquía de texto—, y lo registra aquí en vez de resolverlo de paso | 2026-08-14 | Una spec propia que decida qué elementos ocupan los dos escalones vacíos, o que retire los tokens si se concluye que la jerarquía actual basta |
| Alta de `citroen-c5-aircross`: faltan las fotos de **frontal**, **trasera** y **maletero** (`check:photos` en verde con 2 de las 5 vistas), y la de **interior** es de la versión Plug-in Hybrid, no del You Hybrid 145 que puntúa la ficha —misma generación CR3 y mismo salpicadero, pero la tapicería del acabado puede no coincidir—. Se buscó en los cuatro orígenes de `photo-sourcing.md`: Commons solo tiene interiores de esta generación, `citroen.es` responde 403 desde este entorno y el configurador del concesionario publica frontal y trasera en 3/4, que no se admiten para esas vistas. **Revisado de nuevo el 2026-09-01:** km77.com redistribuye una nota de prensa oficial de Citroën con frontal y trasera rectos de estudio, pero llevan el distintivo «ë» junto a «C5» en el portón —es el ë-C5 Aircross eléctrico, no el You Hybrid 145 CV—, así que se descartaron; coches.net solo tiene un render genérico en 3/4 y fotos de anuncios de compraventa de particulares, ambos fuera de las reglas de fotos | 2026-08-24, revisada el 2026-09-01 | Encontrar frontal recto, trasera con portón cerrado y maletero abierto en un importador o concesionario oficial español (origen 4), o sustituir el interior por uno del acabado que puntúa |
| Alta de `citroen-c5-aircross`: **mantenimiento anual** estimado a partir del precio por revisión (250-350 €, anual o cada 15.000 km), no de un coste anual desglosado del fabricante | 2026-08-24 | Encontrar el coste de mantenimiento anual oficial de Citroën España para el C5 Aircross Hybrid 145 |
| Alta de `jeep-compass`: falta la foto de **maletero** (`check:photos` en verde con 4 de las 5 vistas), y la de **interior** sigue siendo del Compass eléctrico, no del e-Hybrid 145 que puntúa la ficha. **Frontal, lateral y trasera se encontraron el 2026-09-01** en una nota de prensa oficial de Jeep para el lanzamiento europeo del J4U (6 de mayo de 2025), redistribuida por km77.com: mismo coche verde en las tres vistas, con el distintivo «e» de e-Hybrid visible en la trasera (descarta que sea el eléctrico, de parrilla cerrada) y del mismo color que la unidad que km77 fotografió para sus propias mediciones de esta ficha — no se ha podido confirmar el acabado exacto (Altitude) con un rótulo visible en la carrocería. El maletero sigue sin aparecer: Commons solo tiene 3/4 de la generación J4U, `jeep.es` responde 403, el configurador oficial solo publica el eléctrico y la galería del concesionario Quadis es de la **generación anterior (MP)** pese a anunciar el modelo nuevo | 2026-08-24, revisada el 2026-09-01 | Encontrar el maletero abierto del e-Hybrid de la generación J4U en un importador o concesionario oficial español (origen 4); confirmar el acabado Altitude de las tres fotos nuevas si aparece un rótulo o fuente que lo distinga de Longitude/Summit |
| Alta de `jeep-compass`: **la fiabilidad OCU no es una medición, es una convención**. Jeep no figura entre las 39 marcas del índice OCU 2026, así que por decisión del usuario se le asigna 64 —el suelo de la escala, que es la nota real de Land Rover—, tratando la ausencia de medición como señal mala y no neutra. Va marcada como estimada y declarada en la fuente y en las notas del coche, pero pesa el 70 % de su eje de fiabilidad. **Corroborada el 2026-09-04** al investigar P12, sin cambiar el valor: el Driver Power 2026 de Auto Express sitúa a Jeep como la marca menos fiable de las 30 que mide (81,68 %), por debajo de Land Rover (84,39 %), que es la marca que ancla ese suelo de 64. Sigue siendo un valor asignado y no una medición, y por eso la deuda no se cierra; pero deja de ser una convención sin nada detrás, y la fuente del catálogo ya lo dice con su URL. El **mantenimiento anual** también es estimado, a partir del pack Mopar de 3 años (~700 €) | 2026-08-24, corroborada el 2026-09-04 | Que la OCU publique un índice que incluya a Jeep, o que una spec decida cómo se puntúa la fiabilidad de una marca sin medir; encontrar un coste de mantenimiento desglosado por revisión |
| Dos fotos del catálogo ya no viven en Wikimedia Commons sino en CDN de concesionario —`image-proxy.kws.kaavan.es` (perfil del C5 Aircross) y `cdn-datak.motork.net` (interior del Compass)—. `photo-sourcing.md` avisa de que esos enlaces caducan mucho antes que los de Commons, así que son las primeras sospechosas cuando `check:photos` se ponga rojo sin que nadie haya tocado el catálogo | 2026-08-24 | Sustituirlas por equivalentes en Commons o en sala de prensa si aparecen, o alojar las imágenes en el propio despliegue cambiando `photoSrc` |
| Alta del campo `generation` (`product/0021`) en dos candidatos sin `faceliftYear` pese a que su generación sí ha tenido retoque —eran tres; `kia-sportage-hev` salió de esta fila el 2026-11-28 al pasar la ficha al restyling europeo con fuente fechada de km77—: **`honda-civic-e-hev`** (undécima generación retocada desde mayo/junio de 2024) y **`mazda-cx-5`** (KF retocado desde septiembre de 2021). En los tres, la potencia y el precio del catálogo llevan la etiqueta genérica «Especificación del proyecto (julio 2026)», sin fecha ni versión verificable, así que no se ha podido confirmar si la ficha puntuada es la anterior o la posterior al retoque — declarar `faceliftYear` sin esa certeza habría sido inventar sobre qué versión exacta se compara | 2026-08-15 | Verificar contra una fuente fechada y con versión (km77, motor.es, ficha oficial) si el Civic e:HEV y el CX-5 del catálogo son la versión retocada; si lo son, añadir `generation.faceliftYear` con esa fuente |
| Actualización de `kia-sportage-hev` al restyling europeo (2026-11-28): frontal, lateral y trasera son los dibujos de cotas oficiales de kia.com del acabado **GT-Line**, con las cotas impresas encima, no fotos del **Tech** que puntúa la ficha. El GT-Line lleva su propio paragolpes y llanta de 19", y el Tech lleva llanta de 18". El usuario lo decidió así porque en Commons y en las salas de prensa accesibles solo hay vistas en 3/4 del restyling europeo: Kia Press Europa no sirve contenido desde este entorno, kiamedia.com responde 403 y prensa.kia.es no resuelve. Sigue sin foto de **maletero**. Las dos notas de estética (4 y 4) se emitieron sobre estas fotos. Tampoco hay ficha fechada del acabado **Black Edition**, que el usuario pidió en primer lugar: km77 no lo tarifica | 2026-11-28 | Sustituir frontal, lateral y trasera por fotos estrictas del Tech sin cotas, y añadir el maletero, buscando en un concesionario o importador oficial español (origen 4 de `photo-sourcing.md`); volver a pedir al usuario la nota exterior si cambian las fotos; valorar el paso al Black Edition cuando haya una ficha con sus cifras |
| El rótulo enfocado de la tira de candidatos en móvil (`.duelChipActive`, `product/0023`, requisito 3) **no tiene tratamiento visual**: compone `.unstyledButton`, y entre ficheros gana la regla del primitivo, así que su `background: none` y su `border: none` borran el borde de acento y el tinte que la clase declara. Medido en el navegador al implementar `product/0025` —fondo `rgba(0,0,0,0)` y borde `0px` en el chip activo—, no supuesto. El estado sigue siendo legible con lector de pantalla (`aria-current="true"` sí está), así que no es un fallo de accesibilidad total, pero **el candidato enfocado no se distingue a la vista**, que es justo lo que el requisito pedía. Mismo mecanismo que `technical/0006` ya encontró con `.buttonGhost` | 2026-08-20 | Que `.duelChip`/`.duelChipActive` declaren su propia caja en vez de componer `.unstyledButton`, como ya hacen `.dialogView`/`.dialogViewActive` desde `product/0025`. `product/0023` está `consolidated` y no se edita: va en una spec nueva |
| La anchura de hombros de la 2ª fila mezcla **mínimo y máximo**: km77 publica para unos modelos «anchura hombros mínima» y para otros «máxima», y hasta el 2026-09-06 `cars.json` guardaba la cifra que diera cada ficha sin distinguir cuál era. Con normalización relativa apenas importaba; con escala absoluta el valor va directo a la nota, y `product/0026` ancló esa magnitud entre un máximo (146 cm, Mercedes Clase E) y un mínimo (126 cm, Kia Picanto), así que el sesgo entra también en los anclajes. **Comprobado al redactar `product/0039`:** las fichas no publican las dos filas y luego eligen una, publican **una sola** —la del Picanto, solo la mínima; la de la Clase E, solo la máxima—, así que la condición de cierre original era irrealizable: no hay entre qué elegir. `product/0039` (consolidada el 2026-09-06) re-etiquetó los veintiún valores para que cada uno declare cuál de las dos filas hay detrás, sin cambiar ningún número | 2026-08-23 | Encontrar una fuente que publique la misma fila para todos los candidatos, o declarar la mezcla como límite asumido del eje en `docs/estado/dominio.md`. Mientras tanto, `product/0039` hace que cada valor diga en su etiqueta qué fila hay detrás |
| Alta de `product/0028`: **cuatro de los once híbridos y microhíbridos no declaran `batteryKwh`** —`honda-civic-e-hev`, `honda-cr-v-e-hev`, `lexus-nx-350h` y `mazda-cx-5`—, porque la ficha km77 de su versión responde «No disponible» en la sección «Batería». Es ausencia de fuente, no de dato: los cuatro llevan batería de tracción y su capacidad existe, solo que ni Honda ni Lexus ni Mazda la publican por versión en la fuente que este catálogo usa. Sus celdas quedan como raya, no como cero | 2026-08-26 | Encontrar la capacidad publicada por el fabricante o por otra fuente fechada y con versión, y declararla con esa fuente |
| Alta de `product/0028`: la versión del `kia-ev3` se ha resuelto por su **tara**. El registro declara 1.800 kg, que es exactamente la del EV3 Air Standard Range de km77, así que la autonomía (436 km) y la batería (58,3 kWh) se han tomado de esa ficha; pero su aceleración declarada (7,7 s) es la del Long Range —el Standard hace 7,5 s— y su precio (32.000 €) tampoco coincide con los 37.020 € de la ficha. Las tres cifras discordantes llevan la etiqueta genérica «Especificación del proyecto (julio 2026)», sin versión verificable | 2026-08-26 | Verificar contra una fuente fechada y con versión qué EV3 compara el catálogo, y realinear aceleración, precio y peso con esa ficha |
| Los seis colores de eje originales de `technical/0011` se distinguen entre sí a la vista, que es lo que aquella spec midió, pero **no como paleta categórica**: `carga` (#2a6f8f, `viaje` antes de `product/0033`) y `diario` (#14655c) quedan a ΔE 8,5 en visión normal —por debajo de 15, el suelo a partir del cual dos series se confunden— y `prestaciones` frente a `diario` caen a 4,4 con deuteranopía. Medido con un validador de paletas, no supuesto. `habitabilidad`, el séptimo color (`product/0033`), se buscó ya evitando este problema —su ΔE mínimo contra los otros seis es 21,7— y no lo agrava. Hoy no es un fallo: cada eje lleva siempre su nombre y su icono al lado, así que el color nunca es la única codificación. Pasaría a serlo en cuanto un gráfico ponga los siete juntos sin rótulo —justo lo que necesitaría el duelo de P1— | 2026-08-29 | Reescalonar los dos pares conflictivos manteniendo el contraste sobre `card`, o declarar que el color de eje nunca aparece sin rótulo ni icono |
| `product/0031` recortó cinco piezas de la propuesta original de UX de los imprescindibles, aprobadas explícitamente por el usuario como alcance reducido, no como olvido: el texto de ayuda «esta regla dejaría fuera al líder actual» sobre cada regla nueva; el mensaje de vacío que nombra «la regla más restrictiva» en vez de limitarse a ofrecer quitarlas todas; la marca de incumplimiento a nivel de celda de la tabla y de fila del duelo, hoy solo en cabecera de columna y tarjeta; el puente con `product/0030` («Descartar por este motivo», con el motivo ya escrito a partir de la regla incumplida); y una regla categórica sobre `technology` («solo EV/PHEV»), que hoy solo puede expresarse como umbral numérico | 2026-08-30 | Que alguien quiera cualquiera de las cinco: cada una es una spec nueva sobre `product/0031`, `consolidated` y sin editar |
| Alta de `product/0032`: **cuatro modelos no declaran `turningCircleM`** —`bmw-x1-xdrive25e`, `mazda-cx-5`, `volkswagen-id4` y `volkswagen-touran`—, porque km77 solo publica su diámetro de giro **entre paredes** para esa versión, y la spec exige explícitamente **entre bordillos** para no repetir el error de la anchura de hombros (mezclar dos medidas distintas bajo la misma columna). Es ausencia de fuente con la medida correcta, no de dato: los tres coches giran, solo que ninguna fuente consultada publica el número en la unidad que este catálogo compara. Sus celdas quedan como raya, no como cero | 2026-08-30 | Encontrar el diámetro entre bordillos en una ficha oficial del fabricante u otra fuente fechada y con versión, y declararlo con esa fuente |
| Alta de `nissan-qashqai-e-power`: falta la foto de **maletero** (`check:photos` en verde con 4 de las 5 vistas) y las de **frontal**, **lateral** y **trasera** son los renders oficiales del configurador de `nissan.es` en acabado **Tekna**, no en el N-Connecta que puntúa la ficha. Se recorrieron los cuatro orígenes: Commons sí tiene el e-POWER N-Connecta retocado (M 93, octubre de 2025), pero solo en 3/4 delantero y trasero, que `photo-sourcing.md` no admite para frontal; la sala de prensa de Nissan España publica un perfil estricto del e-POWER y ninguna vista recta; y la única imagen del maletero en `nissan.es` es la de un accesorio, con manos y una bandeja dentro | 2026-08-30 | Sustituir frontal, lateral y trasera por fotos del acabado N-Connecta si aparecen; encontrar el maletero abierto y vacío en un concesionario o importador oficial español (origen 4 de `photo-sourcing.md`) |
| Alta de `nissan-qashqai-e-power`: dos magnitudes estimadas — **altura libre al suelo** (180 mm de medidasdecoches.com, un agregador: ni el catálogo ni el manual de Nissan, ni km77 (ficha y mediciones propias), ni motor.es, ni coches.net, ni auto-data.net publican la cota del Qashqai) y **mantenimiento anual** (255 €/año derivados del contrato oficial de mantenimiento anual de 3 años de Nissan España, 765 €, no un coste por revisión desglosado). No declara **valor residual a 5 años** | 2026-08-30 | Encontrar la altura libre al suelo en una ficha oficial de Nissan o en una medición trazable; un coste de mantenimiento desglosado por revisión; una fuente de valor residual española específica del modelo |
| Alta de `nissan-x-trail-e-power`: falta la foto de **maletero** (`check:photos` en verde con 4 de las 5 vistas) y las de **frontal**, **lateral** y **trasera** son los renders oficiales del configurador de `nissan.es` en acabado **Tekna**, no en el N-Connecta que puntúa la ficha. Wikimedia Commons solo tiene unidades **anteriores al retoque de 2026**, que cambia justo la parrilla V-Motion y la firma luminosa trasera, así que no servían para esas vistas; el interior también es una foto oficial de acabado alto | 2026-08-30 | Sustituir las vistas exteriores y el interior por fotos del acabado N-Connecta si aparecen; encontrar el maletero abierto y vacío en un concesionario o importador oficial español (origen 4 de `photo-sourcing.md`) |
| Alta de `nissan-x-trail-e-power`: **mantenimiento anual** estimado (265 €/año derivados del contrato oficial de mantenimiento anual de 3 años de Nissan España, 795 €, no un coste por revisión desglosado); la **batería** (2,1 kWh) sale de motor.es porque km77 responde «No disponible», y la **anchura de hombros** es la máxima de km77 mientras la del Qashqai de esta misma alta es la mínima, así que las dos entran en la deuda de hombros mezclados que ya arrastra el catálogo. No declara **valor residual a 5 años** | 2026-08-30 | Encontrar un coste de mantenimiento desglosado por revisión; confirmar la capacidad de la batería en una ficha del fabricante; una fuente de valor residual española específica del modelo |
| Alta de `product/0034`: **diecinueve de los veintitrés registros no declaran `maxRoofLoadKg`** —los veintidós candidatos del catálogo salvo `honda-cr-v-e-hev` (75 kg), `nissan-qashqai-e-power` (75 kg), `nissan-x-trail-e-power` (100 kg) y `honda-zr-v` (60 kg, accesorios oficiales de Honda España), más la referencia (Alfa Romeo Giulietta)—. No es que falte el dato: es que la búsqueda solo encontró una fuente que cumpliera la definición estricta de la spec —carga **dinámica**, del propio fabricante, no la capacidad que anuncia una marca de barras de accesorio (Thule, OMAC, Menabo…) ni la carga **estática** con el coche parado— para esos cuatro. El resto de fabricantes no publica el dato en una página consultable, o solo publica cifras de accesorios de terceros que la spec rechaza a propósito | 2026-08-31 | Encontrar, para cada modelo que falte, la carga dinámica máxima sobre el techo en la documentación técnica o de accesorios del propio fabricante, y declararla con esa fuente |
| Alta de `honda-zr-v`: falta la foto de **maletero** (`check:photos` en verde con 4 de las 5 vistas) — ninguna fuente consultada publica el maletero abierto del acabado Advance. La **frontal** se encontró más tarde el mismo día en el configurador oficial de Honda España, la misma fuente que ya daba la de lateral, con el acabado Advance confirmado en el propio nombre de fichero (`27YM_ZRV_ADVANCE_EU_front...`). La de **interior** es de un ZR-V e:HEV expuesto en el Auto Zürich 2023, acabado sin confirmar como Advance —usada con conformidad expresa del usuario (2026-09-01) para la valoración de estética, pese a no cumplir el criterio habitual de verificación de acabado— | 2026-09-01 | Encontrar el maletero abierto del acabado Advance en la sala de prensa de Honda, el configurador oficial o un concesionario (orígenes 1, 3 y 4 de `photo-sourcing.md`); sustituir el interior por uno confirmado del Advance si aparece |
| El cara a cara de la tanda de calibración (`product/0035`) lee `entity.photos.front` directamente, sin `onError` y sin alternativa cuando el coche no declara frontal, mientras que la ficha (`PhotoBox`, `product/0014`) degrada al hueco rotulado en los dos casos. Efecto real en producción: el **C5 Aircross**, que es candidato elegible y no declara `front`, se enseña como «Sin foto» en la tanda teniendo `side` e `interior`; y una URL caída deja el icono de imagen rota. Detectado al redactar `product/0019`, y **no descartado con ella**: es un defecto de la calibración, no de la portada. La corrección que se había pensado —`coverPhoto` en el dominio y una sola implementación de la degradación— sigue siendo válida y no obliga a enseñar ninguna foto nueva | 2026-09-04 | Una spec propia que unifique cómo se pinta una foto, o la decisión explícita de que enseñar «Sin foto» de un coche que tiene fotos es aceptable en el cara a cara |
| Alta de `honda-zr-v`: **batería de tracción** no publicada por km77 («no especificada») y sin **valor residual a 5 años** — el modelo se vende en España desde 2023, sin histórico de reventa a ese plazo todavía | 2026-09-01 | Encontrar la capacidad de la batería en documentación técnica del fabricante; esperar a que el ZR-V tenga histórico de mercado de segunda mano a 5 años |
| Alta de `volkswagen-touran`: faltan las fotos de **frontal**, **trasera** y **maletero** (`check:photos` en verde con 2 de las 5 vistas). Se recorrieron los cuatro orígenes de `photo-sourcing.md`: el álbum oficial del Touran en la sala de prensa de Volkswagen publica doce imágenes accesibles sin JavaScript y **todas son tres cuartos salvo el lateral**, que sí es estricto a 90º y es el que usa la ficha, junto al interior; Wikimedia Commons (categoría «Volkswagen Touran II», la de la generación 5T) tiene 55 ficheros y ninguno es un frontal ni una trasera rectos —los sets sistemáticos alemanes «– f»/«– h» son tres cuartos—, y de maletero abierto no hay ninguno en ninguna fuente consultada | 2026-09-13 | Encontrar frontal recto, trasera con portón cerrado y maletero abierto en el configurador de `volkswagen.es` o en un concesionario oficial español (orígenes 3 y 4 de `photo-sourcing.md`), o en las 33 imágenes del álbum de prensa que solo se sirven con JavaScript |
| Alta de `volkswagen-touran`: no declara **diámetro de giro entre bordillos** (km77 y la ficha comercial solo publican 11,5 m *entre paredes*, que es otra medida), **carga máxima en techo** (solo se encontraron capacidades de barras de accesorio, dato del accesorio y no del coche), **valor residual a 5 años** (ninguna fuente específica del modelo en España) ni `generation.faceliftYear` —la 5T no tiene retoque de mitad de ciclo documentado: los cambios de 2019, 2020 y 2025 son de gama y equipamiento—. El **mantenimiento anual** (218 €) es estimado: media de una revisión completa (~325 €) y un cambio de aceite (~110 €) en años alternos según garajo.es, no una tarifa oficial de Volkswagen España. El **espacio de piernas** y la **anchura de hombros** salen de las mediciones propias de km77, tomadas sobre un Touran Sport 2.0 TDI 150 CV de 7 plazas: misma carrocería y generación, distinta motorización | 2026-09-13 | Encontrar el diámetro entre bordillos y la carga dinámica en techo en documentación técnica de Volkswagen; un coste de mantenimiento desglosado por revisión; una fuente de valor residual española del Touran |
| **Dos fotos del `honda-zr-v` responden 404**: frontal y lateral apuntaban al configurador oficial de `honda.es` (`content/dam/configuratorHub/zr-v-hybrid-suv-2026/...`) y ese CDN ya no sirve esas rutas. Detectado el 2026-09-13 al correr `check:photos` en el alta del Touran —91 de 93 en 2xx—, y es exactamente el riesgo que `photo-sourcing.md` avisa de los enlaces de configurador. No se ha tocado en esa alta porque es una corrección de datos de otro coche, no parte del alta | 2026-09-13 | Buscar de nuevo frontal y lateral del ZR-V Advance en la sala de prensa de Honda o en un concesionario oficial, y sustituir las dos URL; o dejar las vistas vacías si no aparecen |
| Alta de `toyota-rav4-hev`: las fotos de **frontal**, **lateral** y **trasera** son del acabado japonés CORE (Japan Mobility Show Kansai 2025), no del Advance español que puntúa la ficha —misma generación XA60 y motorización HEV, pero llantas y parrilla pueden no coincidir exactamente entre mercados—. Wikimedia Commons no tiene todavía ningún set del acabado europeo Advance para esta generación, a la venta en España desde enero de 2026 | 2026-09-14 | Sustituir frontal, lateral y trasera por fotos del acabado Advance español si aparecen en la sala de prensa de Toyota España, el configurador oficial o un concesionario (orígenes 1, 3 y 4 de `photo-sourcing.md`) |
| Alta de `toyota-rav4-hev`: **espacio de piernas** (960 mm) y **anchura de hombros** (1.433 mm) de la segunda fila no salen de las mediciones propias de km77 —que todavía no ha medido esta generación, a la venta en España desde enero de 2026— sino de la ficha de un concesionario de EE. UU. (Toyota of Glendale), con el protocolo SAE J1100 en vez del «respaldo a respaldo» que usa el resto del catálogo; decisión expresa del usuario tras confirmar que no había otra fuente disponible. No son directamente comparables con el resto de candidatos. Tampoco declara **carga máxima en techo** —ninguna fuente consultada la publica todavía para esta generación—, ni **valor residual a 5 años** —modelo recién lanzado, sin histórico de reventa—. El **mantenimiento anual** (221 €/año) es estimado: media de las cinco revisiones oficiales M1-M5 de un concesionario de Madrid (carwow.es), no una tarifa anual desglosada por Toyota | 2026-09-14 | Volver a comprobar cuando km77 publique sus mediciones propias de la generación XA60; encontrar la carga en techo en documentación técnica de Toyota; esperar a que el RAV4 2026 tenga histórico de mercado de segunda mano a 5 años; encontrar un coste de mantenimiento desglosado por revisión |
| Alta de `toyota-rav4-hev`: **diámetro de giro entre bordillos** (11,28 m) sale de la ficha de producto oficial de Toyota Canadá, no de km77 —que todavía no ha medido esta generación—, y es la cifra de las versiones **AWD** canadienses con llanta de 18" (misma medida de neumático que la Advance española, pero tracción distinta: la Advance es FWD); no se ha encontrado una ficha oficial FWD de referencia. Validado por el usuario el 2026-09-14 tras contrastar con kbb.com (36,9 ft = 11,25 m, misma fuente Toyota) y descartar los 11,4 m de encycarpedia.com, que en las búsquedas de contraste aparecían asociados al RAV4 Plug-in Hybrid 270 FWD Dynamic (mercado UK, PHEV), no al HEV | 2026-09-14 | Encontrar una ficha oficial FWD (mercado español o europeo) que confirme o corrija los 11,28 m tomados de la versión AWD canadiense |
| Alta de `product/0043`: **`toyota-rav4-hev` es el único registro del catálogo que no declara `isofix`** —los veintidós candidatos restantes y la referencia (Alfa Romeo Giulietta) sí, con fuente real citada: ficha de equipamiento de km77 para seis de ellos, informe de seguridad Euro NCAP («Child Occupant Protection») para catorce, y manual del propietario del fabricante para dos (Nissan Qashqai e-Power, Nissan X-Trail e-Power) y para la propia referencia. No es que falte el dato: es que la generación XA60 del RAV4, a la venta en España desde enero de 2026, todavía no tiene informe Euro NCAP publicado —Toyota anuncia el ensayo para más adelante en 2026—, y ninguna ficha técnica española u europea de esta generación desglosa el anclaje por plaza; la única mención encontrada («Preparación Isofix» en una ficha de coches.net) es genérica y corresponde además a la designación de la motorización HEV saliente, no a la XA60. El Volkswagen Touran es el único caso con anclaje en las **tres** plazas traseras, no solo las dos exteriores —dato inusual, verificado directamente contra la fuente citada— y el Hyundai Tucson PHEV reutiliza el ensayo Euro NCAP del Tucson HEV de la misma plataforma NX4, a falta de un ensayo específico del enchufable | 2026-09-15 | Declarar `isofix` del RAV4 XA60 en cuanto Euro NCAP publique su ensayo o Toyota España publique una ficha técnica con desglose por plaza |
| Alta de `renault-austral-hev`: las fotos de **frontal**, **lateral**, **trasera** e **interior** son del acabado **esprit Alpine** de la sala de prensa de Renault España (llantas negras de 20", techo negro, pespuntes azules), no del techno que puntúa la ficha —misma generación HHN renovada en 2025 y misma motorización E-Tech 200—; la de **maletero** es de una unidad de prensa de acabado no identificado. No se encontró en Wikimedia Commons ninguna vista recta del Austral renovado: todas las fotos de la carrocería 2025 son tres cuartos | 2026-09-27 | Sustituir frontal, lateral y trasera por fotos del acabado techno (configurador de `renault.es` o un concesionario oficial español) |
| Alta de `renault-austral-hev`: el **mantenimiento anual** (500 €/año) es estimado —media de los puntos medios de las cuatro primeras revisiones según carwow.es (junio de 2025), no una tarifa oficial de Renault España—; no declara **valor residual a 5 años** (ninguna fuente específica del modelo en España). El **PVP** (40.825 €) es el de tarifa de `renault.es` y no coincide con los 38.517 € de km77 (tarifa de marzo de 2026, «descuento oficial 0 €»), que se descartan por estar por debajo de la tarifa sin desglosar por qué. El **espacio de piernas** (75 cm) es la única cifra que publica km77 aunque la banqueta es deslizante, así que no lleva la marca de ajustable | 2026-09-27 | Un coste de mantenimiento desglosado por Renault España (p. ej. la cuota de My Service del Austral); una fuente española de valor residual; confirmar con km77 si su medición de 75 cm corresponde a la banqueta atrás |

## Aplazamientos con disparador

No son deuda: son decisiones conscientes de no hacer algo todavía. El registro
completo está en `docs/proceso/ci-y-guardarrailes.md`, §7, y en las
*Consecuencias* de cada ADR. Se listan aquí solo para no tener que buscarlos:

| Aplazado | Disparador |
| --- | --- |
| SDK completo de OpenTelemetry | Que exista un backend real al que exportar |
| Contract testing y *breaking changes* | Que exista un consumidor externo del contrato |
| Suite E2E | Que la cobertura unitaria deje de detectar las regresiones que importan |
| Cobertura por *diff* | Que el suelo global deje de ser suficiente |
| Hooks de pre-commit locales | Que el ciclo de espera de CI moleste de verdad |
| Persistencia en servidor | Que haga falta compartir estado entre dispositivos sin pasar por la URL |
| *Pre-rendering* y posicionamiento | Que el comparador deje de ser de uso personal |
| Cloudflare Pages en vez de GitHub Pages | Necesitar dominio propio, cabeceras a medida o redirecciones |

Un disparador que se cumple y no se atiende deja de ser aplazamiento y pasa a
la tabla de deudas.
