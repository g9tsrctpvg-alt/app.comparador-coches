# Estado: dominio

> Este documento es la **autoridad sobre qué modela el negocio hoy**:
> conceptos, invariantes, reglas y vocabulario. Si hay duda sobre cómo se
> llama algo o qué reglas cumple, gana lo que diga este documento, no el
> nombre que aparezca en el código.

**Estado:** Activo.

## Coche y dato con fuente

Un `Car` (`src/domain/car.ts`) tiene identidad (`id`, `name`, `brand`,
`technology`) y dieciocho magnitudes, cada una en uno de dos formatos:

- **`SourcedValue<T>`** — `{ value, unit?, sources }`. Es el formato de todo
  dato que viene de fuera: dimensiones, potencia, consumo, precio,
  fiabilidad OCU, garantía, valor residual, mantenimiento, aceleración. Cada
  fuente (`SourceEntry`) lleva `label`, `value`, `estimated`, `current` y,
  opcionalmente, `adjustable` (product/0040: el valor es el máximo de un
  rango que la fuente publica porque una pieza del coche se mueve —hoy, una
  banqueta trasera deslizante—, y no es una reserva sobre el dato como
  `estimated`, sino una capacidad del coche; ausente y `false` significan lo
  mismo);
  **exactamente una** fuente por dato está marcada `current`, y su valor es
  el que entra en el cálculo — lo impone Zod (`superRefine` en
  `sourcedValueSchema`), no una convención. Una fuente descartada conserva
  su valor y exige `discardedReason` en cuanto hay más de una fuente: el
  caso que motivó la regla es el maletero, con cifra de catálogo medida
  hasta el techo frente a medición VDA independiente.
- **`UserRating`** — `{ value, unit? }`, sin `sources`. Es el formato de un
  juicio propio del usuario, no un dato con procedencia externa:
  `aestheticsExterior` y `aestheticsInterior`, los dos únicos. Se edita
  desde el propio ranking y no lleva ni estimación ni fuente que declarar.
  Solo la estética se juzga así, porque el gusto no tiene referente externo
  contra el que anclar; todo lo demás que el modelo puntúa es una
  afirmación sobre el mundo y se mide.

Un dato sin exactamente una fuente vigente no es un dato con la fuente
vacía: es un error de carga del catálogo, y `loadCatalog` lo rechaza
nombrando el campo y el registro.

## Generación: en qué punto tecnológico está el coche

Un `Car` declara además `generation` (product/0021), obligatoria y aparte de
las dieciocho magnitudes que puntúan: `launchYear` (`SourcedNumber`,
obligatorio) es el año en que el fabricante presentó la generación —manda la
presentación, no la comercialización en España si son distintas—;
`faceliftYear` (`SourcedNumber`, opcional) es el año del retoque de mitad de
ciclo, solo si la versión que el catálogo compara es la posterior a él;
`code` (texto, opcional) es el código de generación del fabricante
(`NX4`, `U11`, `AZ20`…). Zod rechaza un `faceliftYear` anterior a
`launchYear`, nombrando el campo.

**Ningún eje la usa.** El ADR 0009 decide que el calendario no entra en la
puntuación: una escala anclada en un año movería la nota de un coche sin que
cambiara ningún dato suyo, sin más que pasar el tiempo. `generation` se
declara y se muestra —en la ficha, con Δ— pero no produce ninguna nota,
mismo trato que ya recibe `warrantyExtension`: informativa por diseño, no un
descuido de puntuación.

`Reference` declara `generation` también, con las mismas reglas —única
excepción a su regla de «solo magnitudes dimensionales»: la referencia
existe para dar contexto, y de cuándo es el coche contra el que se compara
todo es precisamente eso.

## Electrificación: cuánto anda con la batería y cuánta lleva

Un `Car` declara además dos magnitudes de electrificación (product/0028),
aparte de las dieciocho que puntúan y, como `generation`, **sin entrar en
ninguna nota**:

- **`electricRangeKm`** (`SourcedNumber`, km) — la autonomía eléctrica
  homologada **WLTP en ciclo mixto**: la combinada en un `EV`, la
  equivalente (EAER) en un `PHEV`. Nunca la de ciclo urbano, que es mayor y
  no se compara con la mixta de un eléctrico.
- **`batteryKwh`** (`SourcedNumber`, kWh) — la capacidad de la **batería de
  tracción**, tal y como la publica la fuente. No la de servicio de 12 V:
  esa la llevan todos y no distingue a ninguno.

**Quién declara qué lo impone el esquema**, no una convención. Son
invariantes cruzadas —dependen de `technology` y del campo a la vez—, así
que viven en un `superRefine` del registro completo y no en el esquema del
campo: un `SourcedNumber` no puede saber qué tecnología lo rodea.

| Tecnología | `electricRangeKm` | `batteryKwh` |
| --- | --- | --- |
| `EV`, `PHEV` | Obligatoria | Obligatoria |
| `HEV`, `MHEV` | Opcional | Opcional |
| `ICE` | Prohibida | Prohibida |

Las dos infracciones fallan nombrando el campo y la tecnología: un
enchufable sin autonomía es un registro incompleto, y un térmico puro con
autonomía eléctrica es una magnitud inventada.

**Por qué las dos y no solo la autonomía.** La autonomía eléctrica **no
existe homologada fuera de los enchufables**: el WLTP no publica ninguna
para un híbrido no enchufable, y las cifras que circulan no comparten
método. Eso deja a trece de los veinte candidatos —nueve `HEV` y cuatro
`MHEV`— sin nada que comparar por ahí, y rellenar su columna exigiría
inventar una magnitud. La capacidad de la batería sí se publica con el mismo
significado para todos, así que es **la magnitud que compara un híbrido con
otro**: 0,77 kWh el Tonale, 0,85 el Corolla Cross, 1,49 el Tucson HEV. Por
eso `HEV` y `MHEV` la declaran cuando la fuente la publica —hoy nueve de los
trece— y la omiten cuando no, que es ausencia de fuente y se registra como
deuda, no un hueco que rellenar a ojo.

El día que aparezca una autonomía de híbrido convencional que no venga de la
homologación, entra con `estimated: true` y la ficha la marca con su tilde
(`product/0009`): así se ve de un vistazo que esa celda no es lo mismo que
la de la fila de al lado.

**Ningún eje las lee.** El eje de autonomía y repostaje sigue siendo trabajo
futuro con spec propia —registrado en `docs/roadmap.md`—, porque lo que
molesta de un eléctrico en viaje no es solo el alcance sino el tiempo de
repostaje, y el catálogo no declara ni potencia de carga ni curva. Estas dos
magnitudes se declaran, se muestran y se comparan; no producen nota.

## Anclajes ISOFIX: cuántos y en qué asientos

Un `Car` declara además, opcionalmente, `isofix` (product/0043): qué plazas
llevan anclaje ISOFIX de dos puntos, de un conjunto cerrado de cuatro —
`rearLeft`, `rearCenter`, `rearRight`, `frontPassenger`—. Como `generation` y
la electrificación, **no entra en ninguna nota**: se declara y se muestra,
ningún eje lo lee.

`isofix` no es un `SourcedValue` con un array por valor, aunque conceptualmente
lo sea: `SourceEntry.value` (`src/domain/car.ts`) solo admite número o texto,
así que un array de plazas no tiene dónde encajar sin ensanchar ese tipo para
todo el proyecto. En su lugar, `isofix` lleva dos campos hermanos:

- **`count`** — un `SourcedNumber` normal, con la misma estructura de fuentes
  que el resto de magnitudes: exactamente una fuente vigente, y una
  descartada exige motivo.
- **`seats`** — la lista de plazas concretas, sin fuente propia: sale de la
  misma cita que `count`, el mismo trato que ya recibe `generation.code`
  junto a `generation.launchYear`. Sin duplicados y con al menos una.

Una invariante cruzada de `IsofixSchema` exige `seats.length === count.value`
y que `seats` no repita ninguna plaza; romperla falla al cargar el catálogo
nombrando el campo y el registro. `Reference` declara el mismo campo, por el
mismo motivo que ya justifica `turningCircleM` y `maxRoofLoadKg` ahí: sin él,
la Δ de esta magnitud saldría `'unavailable'` para los candidatos siempre que
se comparen contra la referencia.

**Es opcional de verdad.** Todo turismo homologado en la Unión Europea lleva
al menos dos anclajes, pero no toda fuente publica el desglose por plaza —
distinto de «tiene ISOFIX» como casilla genérica de equipamiento, que publica
casi cualquier ficha comercial sin decir cuántas plazas ni cuáles—. Un
registro sin el dato es un registro incompleto, no inválido; hoy solo
`toyota-rav4-hev` está en ese caso —su generación XA60, a la venta en España
desde enero de 2026, todavía no tiene informe Euro NCAP publicado—, deuda
registrada en `docs/roadmap.md`.

**El caso normal es dos plazas traseras exteriores**, pero no el único: el
BMW X1 xDrive25e y el Volkswagen ID.4 añaden de serie el anclaje del asiento
del copiloto, y el Volkswagen Touran es hoy el único candidato con anclaje en
las tres plazas de la segunda fila, central incluida.

## Puntuación explicable

El núcleo de puntuación (`src/domain/scoring/`) no expone una función que
devuelva solo un número. `scoreCatalog(cars, weights, assumptions,
budgetEur)` devuelve, por coche, un `CarScoreBreakdown`: sus siete
`AxisBreakdown` —uno por eje—, el `total`, que es la suma literal de sus
`contribution` (peso × puntuación 0-10 de cada eje), y `percentage`, que es
`total` expresado sobre el máximo posible con los pesos vigentes —`10 × Σ
pesos`—, en vez de una suma cuyo techo depende de qué pesos se hayan
elegido. `percentageOf` (`src/domain/scoring/score.ts`) es 0, no `NaN`,
cuando la suma de pesos es 0. Es el campo que la fila del ranking muestra en
vez del `total` (`docs/estado/interfaz.md`): la interfaz solo renderiza esta
estructura; no recalcula nada, y no puede: `ui-no-scoring-internals`
(`.dependency-cruiser.mjs`) impide que `src/ui/` importe las piezas internas
de fórmula (`domain/scoring/axes/`, `normalize.ts`, `mustGet.ts`,
`scale.ts`), y solo le deja `scoreCatalog` y los tipos.

Cada `AxisBreakdown` declara: los datos de entrada usados (con fuente y si
son estimación), los supuestos globales aplicados, la descripción de la
fórmula, el valor crudo, las penalizaciones condicionales como línea propia
(condición, si está activa, efecto en puntos) y el peso y la aportación del
eje. Cada sumando se puntúa contra el conjunto de candidatos o contra una
escala absoluta, nunca las dos cosas — ver la siguiente sección. Un campo
opcional más, `info`, muestra dato del propio coche que no entra en ninguna
nota. Lo usan `fiabilidad`, para la extensión de garantía condicionada;
`coste`, para declarar qué precio unitario de la energía se ha aplicado y
que es la tecnología del coche quien lo decide (product/0008), y qué cifra
de consumo ha aplicado y por qué —homologada o sostenida— en un enchufable
(product/0038); y `diario`, para declarar que la penalización por carga en
casa solo puede aplicar a un vehículo eléctrico, esté activa o no. Es
distinto de `assumptionsUsed`: no es un supuesto global, es información del
coche.

## La diferencia entre dos coches

`src/domain/scoring/scoreGap.ts` (product/0029) reparte la diferencia de
nota entre dos `CarScoreBreakdown` ya puntuados —`splitScoreGap(a, b)`— en
la aportación de cada uno de los ocho ejes. Existe porque `AxisBreakdown` ya
sabe explicar una nota, pero ninguna pieza del dominio sabía explicar una
diferencia: dos coches con la misma nota redondeada pueden ser, por dentro,
completamente opuestos.

Cada línea es `peso × (score_i(A) − score_i(B))`, que por construcción
coincide con `contribution_i(A) − contribution_i(B)`: la suma de las ocho
reproduce exactamente `total(A) − total(B)`. Las líneas salen ordenadas por
valor absoluto descendente, y un eje en el que los dos coches empatan es una
línea válida de valor 0 —dos coches empatando en un eje es información, no
ausencia de dato—. `topGapLines` selecciona las dos que más explican la
diferencia, una de cada signo cuando lo hay: el eje de mayor valor absoluto
por sí solo podría ser, dos veces, el mismo lado de la historia.

`topAdvantageLine` responde a otra pregunta —**dónde saca más ventaja** el
primero de los dos coches— y devuelve la línea de mayor valor
**estrictamente positivo**, o nada cuando no hay ninguna. No es
`topGapLines` restringida: la línea mayor en valor absoluto puede ser un eje
en el que ese coche **pierde** —le pasó al líder del catálogo publicado
frente al segundo (`prestaciones`, en contra) hasta que el Sportage HEV subió
al segundo puesto el 2026-11-28—. Que la
ventaja se mida en `value` —peso × Δnota— y no en Δnota a secas es lo que
impide que salga elegido un eje de peso 0, que no aporta nada al puesto. El
desempate es `AXIS_ORDER`, gratis: las líneas se construyen en ese orden y
la ordenación por valor absoluto es estable, así que dos ejecuciones con los
mismos datos eligen siempre el mismo eje.

**La sensibilidad se deriva de la misma propiedad que hace exacto el
reparto.** Desde que los ocho ejes puntúan contra escalas absolutas (ADR
0004), la nota de un eje no depende de los pesos ni del resto de
candidatos: el peso solo multiplica. Por eso la diferencia de nota entre dos
coches es una función **lineal** de cualquier peso —con los otros seis
fijos—, y el peso en el que esa diferencia cambia de signo (`crossingWeight`
de cada línea) es una división exacta, no una búsqueda. `crossingsInRange`
se queda con los ejes cuyo cruce cae dentro de `0-10` —el recorrido real del
deslizador de `WeightSliders`—: son los únicos pesos que, movidos solos,
pueden darle la vuelta al resultado. `stableAxes` es su complemento exacto.
Un eje con ventaja 0 nunca tiene cruce: ningún peso multiplicando a cero
cambia nada.

Ninguna de las cinco funciones normaliza, pondera ni decide un umbral de
«diferencia pequeña»: la aplicación no declara ningún empate técnico —se
consideró y se descartó (`docs/roadmap.md`, propuesta P2b)—, y quien mira la
comparativa juzga por sí mismo si una diferencia importa. `scoreGap.ts` es
lectura pura sobre lo que `scoreCatalog` ya calculó, con el mismo contrato
de `ui-no-scoring-internals` que el resto de `domain/scoring/`: la interfaz
importa estas cinco funciones y los tipos, nunca las fórmulas de un eje.

## Cómo se puntúa un sumando

El ADR 0004 fija el principio: una nota debe decir si un coche es bueno, no
en qué puesto va de once. **Los ocho ejes puntúan hoy contra escalas
absolutas** — cada magnitud se puntúa contra dos anclajes fijos, razonados
contra el mundo y no contra el catálogo: uno de saturación (nota 10, por
debajo o por encima ya no mejora) y uno de rechazo (nota 0). Ninguna nota
depende de qué otros coches haya en el catálogo: un coche solo en la lista
saca la misma nota que si hubiera once. El `SubcomponentBreakdown` de un
sumando lleva un `AbsoluteScale` —valor, los dos anclajes y la nota—; no
nombra ningún modelo del catálogo, porque la escala absoluta no tiene
extremos que nombrar.

Entre anclajes, la forma de la curva no es única. Seis ejes (`diario`,
`coste`, `carga`, `habitabilidad`, `prestaciones`, `fiabilidad`) siguen una
curva en S (*smoothstep*, `scoreOnAbsoluteScale` en `scale.ts`):

```text
t    = posición entre anclajes, 0 en el bueno y 1 en el malo
nota = 10 × (1 − t²(3 − 2t))
```

La pendiente es cero en los dos anclajes y máxima en el centro: afinar cerca
del extremo bueno no compra casi nada, y estar cerca del extremo malo es casi
tan malo como estarlo. `estetica` y `prueba` son las dos excepciones: su
escala es lineal, sin `scoreOnAbsoluteScale` de por medio — el 1-5 que da el
usuario ya es su juicio completo, y comprimir los extremos otra vez lo
deformaría dos veces. `AbsoluteScale` no distingue cuál de las dos curvas
produjo la nota; describe los anclajes y el resultado, no la fórmula entre
ambos.

**La normalización relativa (`normalizeAll`, `normalize.ts`) ya no la llama
ningún eje.** Fue el mecanismo de antes del ADR 0004 —
`norm(v) = 10×(v−min)/(max−min)` si mayor es mejor, invertido si menor es
mejor, `5` si todos empatan, siempre sobre el conjunto de candidatos
recibido— y los seis ejes lo usaron hasta migrar, entre `product/0002` y
`product/0007`. La función y el tipo `Normalization` siguen en el árbol,
sin más llamador que su propio test: retirarlos o dejarlos para un eje
futuro que vuelva a necesitar normalización relativa es una decisión
pendiente, registrada en `docs/roadmap.md`.

Un conjunto de candidatos **vacío** no tiene sentido que se puntúe: antes lo
impedía `normalizeAll` por su cuenta, dentro de cada eje; hoy que ningún eje
depende del conjunto para nada, la comprobación vive en la entrada única,
`scoreCatalog` (`score.ts`), con el mismo error con nombre propio —
`EmptyCandidateSetError`— en vez de un fallo genérico a mitad de cálculo.

Tres de los dieciocho campos los edita el usuario desde el ranking. El
subcomponente que los representa lleva la clave `editableRating`
(`breakdown.ts`), que nombra el campo de `Car` que cambia al moverlo: es el
contrato entre dominio e interfaz, y existe para que la interfaz no tenga que
reconocer un control por el texto de su etiqueta. `applyOverride`
(`overrides.ts`) aplica esas ediciones revalidando contra
`UserRatingSchema`: la cota 1-5 es del dominio, y una valoración fuera de
rango falla en vez de entrar al cálculo.

## Los ocho ejes

| Eje | Fórmula vigente | Cómo combina sus sumandos |
| --- | --- | --- |
| `diario` | `0,6×escala(anchura) + 0,4×escala(longitud)` (ponderación configurable), escala absoluta | Cada magnitud se puntúa contra su escala absoluta antes de combinarse |
| `coste` | `0,5×escala(precio) + 0,5×escala(uso mensual)`, escala absoluta | Cada magnitud se puntúa contra su escala absoluta antes de combinarse |
| `estetica` | `mix×nota_exterior + (1−mix)×nota_interior`, escala absoluta lineal | Cada valoración se traduce a nota antes de combinarse |
| `carga` | `escala(maletero)`, escala absoluta | Un solo sumando: no hay reparto que declarar |
| `habitabilidad` | `0,5×escala(espacio de piernas atrás) + 0,5×escala(anchura de hombros)`, escala absoluta | Cada magnitud se puntúa contra su escala absoluta antes de combinarse |
| `prestaciones` | `0,5×escala(CV/t) + 0,5×escala(aceleración invertida)`, escala absoluta | Cada magnitud se puntúa contra su escala absoluta antes de combinarse |
| `fiabilidad` | `escala(índice OCU)`, escala absoluta | Un solo sumando: no hay reparto que declarar |
| `prueba` | `0,2×Σ escala(juicioᵢ)` sobre los cinco juicios de la prueba real, escala absoluta lineal | Cada juicio se traduce a nota antes de combinarse; sin contestar, puntúa el neutro |

**Los siete primeros ejes están migrados a escala absoluta** — `product/0002`
a `product/0007`, entre el 2026-08-04 y el 2026-08-06 —. Ninguno normaliza ya
contra el conjunto de candidatos: un peso solo significa lo que dice si se
aplica sobre notas ya comparables, y eso rige en los ocho por igual —
`prueba` (`product/0037`) nació ya en escala absoluta, sin normalización que
migrar.

`prestaciones` y `fiabilidad` llegaban a este cambio ya sanos
estructuralmente —normalizaban cada sumando por separado desde
`product/0001`, con sus fórmulas ya escritas como `0,x×norm(...) +
0,y×norm(...)`—, así que migrarlos fue sustituir `normalizeAll` por
`scoreOnAbsoluteScale` en cada sumando sin tocar el reparto declarado, que
ya regía sobre notas comparables.

**El espacio de viaje ya no es una valoración subjetiva.** Antes de
`product/0005` era un 1-5 que el usuario daba sobre fotos de catálogo — el
único eje sin fórmula—, y resultó estar midiendo lo bonito que parecía el
interior (r = 0,77 con la estética) y no el espacio (r = 0,08 con el
maletero, la única medida de espacio del catálogo). Los tres coches con la
valoración subjetiva más alta eran los tres de marca premium juzgados en
fotos, y eran justo los tres con menos maletero de los once. Hoy mide
`trunkLiters`, `wheelbaseMm` y `rearShoulderWidthMm` — datos del catálogo
con su fuente — y la valoración subjetiva ha desaparecido por completo: no
se puntúa, no se edita desde el ranking y el campo `travelComfort` ya no
existe ni en `Car` ni en `cars.json`. El confort de viaje es un dato
calculado, no una nota que nadie dé.

**Esas tres magnitudes se reparten hoy en dos ejes, `carga` y
`habitabilidad`, no uno** (`product/0033`). Hasta el 2026-08-31 vivían
juntas en un único eje, `viaje`, con el maletero pesando el doble que la
batalla y que la anchura de hombros porque era «la restricción que se
incumple» —el equipaje cabe o no cabe, y si no cabe se deja en casa—,
mientras que el espacio de atrás es gradual. Un cofre de techo derriba ese
argumento sin tocar el espacio de quien va detrás: con baca, la carga deja
de ser una restricción que se incumple y pasa a ser comprable, así que
bajar su peso frente al de la habitabilidad dejó de ser expresable con un
solo deslizador. Medido sobre el catálogo real, el maletero y la
habitabilidad —batalla y anchura de hombros combinadas— son casi
independientes (r = 0,28): un peso único gobernaba dos cosas que no van
juntas. `carga` se queda con el maletero solo; `habitabilidad`, con
batalla y anchura de hombros al 50/50, la misma proporción relativa que ya
tenían dentro de `viaje` (0,25 y 0,25). Los pesos por defecto de los dos
ejes nuevos, 5 y 5, no son una preferencia: son la única pareja que deja la
nota total de todo el catálogo bit a bit igual a la que daba `viaje` con
peso 10, porque `viaje` ya pesaba el maletero al 0,5 y la habitabilidad al
0,5 en conjunto.

**`estetica` y `prueba` son los dos únicos sin curva en S.** Su escala
absoluta es lineal —`nota = (valoración − 1) × 2,5`—, no *smoothstep*: la
valoración 1-5 que da el usuario ya es su juicio completo (1 = «no hay nada
que salvar», 5 = «tan guapo como hace falta»), y comprimir los extremos con
la misma curva que traduce milímetros o euros deformaría ese juicio dos
veces. `AbsoluteScale` (`breakdown.ts`) no distingue qué forma de curva
produjo la nota — describe los dos anclajes y el resultado, no la fórmula
entre ambos — así que el mismo campo `scale` sirve para los ejes ya
migrados sin necesitar un tipo nuevo.

**`prueba` es el octavo eje** (`product/0037`): la media de cinco juicios de
1 a 5 que solo se pueden dar sentado dentro del coche —postura al volante,
ruido, visibilidad, plazas de atrás y maletero por dentro—, cada uno
puntuado con la misma recta que la estética. Ninguno de los cinco repite lo
que ya mide una magnitud del catálogo: `rearSeats` no juzga los milímetros
de batalla ni de anchura de hombros —eso ya lo puntúa `habitabilidad`—, sino
si esos milímetros están donde hacen falta; `boot` no juzga los litros de
`trunkLiters` —eso ya lo puntúa `carga`—, sino la forma en que están
repartidos.

**Un coche sin probar puntúa exactamente el neutro, 5,0** —el mismo valor
que darían los cinco juicios contestados a 3—, por el **ADR 0012**: la
ausencia de un juicio de primera mano se puntúa con un neutro declarado y
rotulado, nunca con una exclusión del total ni con una estimación a partir
de otros ejes. Esa última vía es justo el fallo que ya midió `product/0005`
al sacar el confort subjetivo de `viaje` — una valoración sin dato real
detrás acababa midiendo lo bonito que parecía el interior en las fotos, no
lo que decía medir —, y el ADR 0012 lo evita a propósito para `prueba`. Con
tres o cuatro coches probados de dieciocho publicados, que es lo normal,
el neutro rige la mayoría de la tabla; por eso el peso de `prueba` nace en
0 (`DEFAULT_WEIGHTS`) y subirlo es un acto explícito de quien decide, nunca
un efecto de haber guardado una prueba. El desglose del eje declara el
neutro en `info` cuando aplica, para que ningún 5,0 se lea como «del montón»
sin serlo.

`diario` lleva una penalización condicional: `−1,5` puntos si el coche es
eléctrico y el supuesto `cargaEnCasa` está desactivado. Se aplica después de
combinar las dos escalas, y el resultado se acota de nuevo a 0-10.

**Los anclajes de `diario`, `carga`, `habitabilidad` y `prestaciones` son
los extremos del mercado, no de la gama comparada** (ADR 0010,
`product/0026`). El ADR 0004 ya exigía que cada escala se ancle contra algo
externo al conjunto de candidatos, pero no fijaba con qué criterio se elige
el número: los siete anclajes de estos cuatro ejes se habían ido apretando
contra los candidatos que en cada momento se comparaban, hasta el punto de
que un 10 en maletero llegaba a significar 620 litros con 910 ya a la
venta. El criterio vigente es que el 10 es el mejor valor de esa magnitud
en un turismo generalista de venta al público —sin deportivos, versiones de
prestaciones, ultralujo, comerciales ni cuadriciclos— y el 0 el peor, cada
uno con su modelo y su fuente publicada. `coste` queda fuera a propósito
—su 0 de precio es el presupuesto declarado, no una cifra de mercado— y
`fiabilidad` ya cumplía el criterio sin cambiar nada, porque sus extremos
son los que la propia OCU publica.

### Los anclajes de `diario`

| Magnitud | Nota 10 hasta | Nota 0 desde |
| --- | --- | --- |
| Anchura | 1.600 mm | 2.000 mm |
| Longitud | 3.600 mm | 5.400 mm |

Ambas medidas son de carrocería, sin espejos. Los dos anclajes son los
extremos del turismo generalista de venta al público, no un umbral de
utilidad (ADR 0010): el 10 es el mejor valor a la venta, el 0 el peor.
**Anchura:** el Kia Picanto —1.595 mm— marca el suelo del mercado, nada más
estrecho se vende como turismo; 2.000 mm es el techo real —Range Rover
(2.003 mm) y BMW X7 (2.000 mm) lo rozan por los dos lados—. **Longitud:** el
mismo Picanto marca el suelo —3.605 mm, el turismo más corto a la venta—; el
techo lo pone el BMW i7 —5.391 mm—, el techo real del mercado y no el tamaño
de una plaza de aparcamiento. Fuente de ambos modelos:
[motor.es](https://www.motor.es/).

### Los anclajes de `coste`

| Magnitud | Nota 10 hasta | Nota 0 desde |
| --- | --- | --- |
| Precio de compra | 25.000 € | 47.000 € |
| Coste de uso mensual | 100 €/mes | 250 €/mes |

El coste de uso mensual sale de sumar la energía anual (consumo × km/año ×
precio del litro o del kWh, según tecnología) y el mantenimiento anual, y
dividir entre doce; no multiplica por ningún horizonte de tenencia porque ya
es una cifra mensual. El anclaje de rechazo del precio son los 47.000 € ya
declarados como presupuesto — un techo duro, no se compra por encima —, y
25.000 € es donde el precio deja de preocupar. **El peso 50/50 no es una
preferencia, es una equivalencia:** el recorrido de la escala de precio son
22.000 € (47.000 − 25.000); el de la escala de uso, 1.800 €/año
((250 − 100) €/mes × 12). 22.000 € ÷ 1.800 €/año ≈ 12,2 años: teniendo el
coche unos doce años, las dos escalas cubren la misma cantidad de dinero, y
con recorridos equivalentes 50/50 es la única combinación coherente. Ese
horizonte de doce años es el razonamiento detrás del peso, no un valor
editable — `anios` ha dejado de existir como supuesto global.

El valor residual y «pienso venderlo» (`residualPct5y`, `pensandoVender`)
siguen declarados en el dominio y en el panel de supuestos, pero `coste` ya
no los usa: su fórmula vigente no resta residual de ninguna de las dos
escalas. Quedan inertes a propósito — retirarlos del todo es decisión de una
spec futura que analice la reventa con un horizonte explícito, no de esta.

**Qué consumo entra en la energía anual, para un enchufable** (`coste`
computa `costeComponents`, product/0038): un `Car` puede declarar
`sustainedConsumption` —el consumo WLTP en modo sostenido, con la batería en
su estado mínimo de carga—, y solo un `PHEV` puede hacerlo; en cualquier
otra tecnología, `CarSchema` lo prohíbe. `coste` lo usa en vez del
`consumption` ponderado **si y solo si** se cumplen tres condiciones a la
vez: el coche es `PHEV`, el supuesto `cargaEnCasa` está desactivado y la
cifra sostenida está declarada. En cualquier otro caso —se carga en casa, o
la fuente no publica el modo sostenido— usa el ponderado, como todos los
demás. El motivo: el consumo ponderado de un enchufable presupone empezar
cada trayecto con la batería llena, y quien no puede cargar en casa no vive
en ese supuesto — es un híbrido que carga con la batería vacía. El desglose
declara en `info` cuál de las dos cifras ha aplicado y por qué, y el dato de
entrada que muestra bajo «Consumo» es siempre el que ha entrado en el
cálculo, nunca el ponderado por defecto si no es el que se ha usado. `diario`
no cambia: la penalización por no cargar en casa sigue sin aplicar a un
enchufable, porque mide la molestia de depender de un cargador ajeno, y
quien no enchufa un `PHEV` reposta gasolina como cualquiera — lo que cambia
por no cargar es lo que gasta, no si depende de un cargador.

### Los anclajes de `carga`

| Magnitud | Nota 10 desde | Nota 0 hasta |
| --- | --- | --- |
| Maletero | 910 L | 185 L |

El anclaje es el extremo del turismo generalista de venta al público (ADR
0010), no el mejor y el peor de la gama que se está comparando. El techo lo
pone el Škoda Kodiaq —910 L a cinco plazas—, el maletero generalista más
grande del mercado; el suelo lo pone el Fiat 500 Hybrid —185 L—. Fuente:
[motor.es](https://www.motor.es/).

### Los anclajes de `habitabilidad`

| Magnitud | Nota 10 desde | Nota 0 hasta |
| --- | --- | --- |
| Espacio de piernas atrás | 810 mm | 590 mm |
| Anchura de hombros (2ª fila) | 1.460 mm | 1.260 mm |

Los dos anclajes son los extremos del turismo generalista de venta al
público (ADR 0010), no el mejor y el peor de la gama que se está comparando.

**Espacio de piernas atrás** (`rearLegroomMm`, product/0039): sustituye a la
batalla desde el 2026-09-06 porque la batalla no mide el espacio de atrás,
lo insinúa —reparte entre habitáculo y vanos, y dos coches con la misma
batalla pueden dar sitio distinto a las piernas—. La magnitud es
«Distancia del respaldo al respaldo delantero» de las mediciones propias de
km77, la misma ficha que ya mide la anchura de hombros. El techo lo marca el
**BMW i7 xDrive60** —81 cm—, el mismo modelo que ya ancla la batalla, con el
Škoda Superb a un centímetro; el suelo lo marca el **Toyota Aygo X Cross
Play** —59 cm—, el más justo de once modelos ajenos al catálogo medidos al
fijar la escala. Cuando la fuente publica un rango porque la segunda fila es
deslizante —el BMW X1 xDrive25e (76-62 cm) y el Nissan X-Trail e-Power
(77-56 cm) del catálogo—, el catálogo declara el **máximo** del rango, con
`adjustable: true` en esa fuente y el rango entero citado en su etiqueta
(product/0040, desde el 2026-09-07). Hasta esa fecha declaraba el mínimo,
y era un error de comparación: un coche con banco fijo publica **un solo
número, que ya es el mejor que va a dar nunca**, así que enfrentar su único
caso al peor caso del que tiene banqueta deslizante castiga precisamente al
que puede dar más sitio. Medido: con el mínimo (56 cm) el X-Trail e-Power
sacaba 0,00 en ese sumando —saturaba el suelo de la escala—; con el máximo
(77 cm) saca 9,13, el mismo hueco que el Hyundai Tucson, que es literalmente
la misma medida. Poder mover el banco es una capacidad, y ahora cuenta como
tal. El anclaje del techo —el BMW i7, que también publica rango— **sigue
declarado con el criterio anterior**: es un anclaje de escala, no un valor
de catálogo, y `product/0040` no lo toca (queda anotado en
`docs/roadmap.md`).

**Anchura de hombros** (`rearShoulderWidthMm`): el Mercedes Clase E —146 cm,
mediciones propias de km77— marca el techo; el Kia Picanto —126 cm, km77—
marca el suelo. **Los dos anclajes no son la misma medida**: km77 publica
para el Picanto solo «Anchura hombros mínima» y para la Clase E solo
«Anchura hombros máxima» —nunca las dos filas para un mismo coche—, así que
el 10 de esta escala es un máximo y el 0 un mínimo. No es un descuido: es el
límite de la fuente, heredado a propósito en vez de disimulado, y el
catálogo declara en la etiqueta de cada coche cuál de las dos filas hay
detrás de su valor.

**Espacio de piernas y anchura de hombros pesan igual entre sí** —0,5 cada
una— **porque ninguna es mejor proxy que la otra** del espacio de quien va
detrás: una mide el sitio a lo largo y otra a lo ancho, y las dos se miden
dentro del coche. Es razón más fuerte que la de antes de `product/0039`,
cuando la batalla y la anchura de hombros pesaban igual «porque ninguna era
mejor proxy que la otra» siendo las dos medidas indirectas.

Con anclajes de mercado, ningún candidato del catálogo satura ya un extremo
salvo el Hyundai IONIQ 5 en anchura de hombros —mide exactamente 1.460 mm—.
Es un techo legítimo, no una escala mal puesta: el ADR 0010 no comprueba una
escala mirando si los candidatos se apiñan, porque esa comprobación es
precisamente el fallo que corrige — cuánto separa un eje lo deciden los
pesos, no el ancho del recorrido entre sus dos anclajes.

**La anchura de hombros se publica en centímetros enteros** (km77, ficha de
mediciones propias, fila «Anchura hombros mínima» o «Anchura hombros
máxima» de la segunda fila, según el modelo). Se guarda en milímetros por
coherencia con el resto de medidas, pero su resolución real es de 10 mm y no
debe leerse como precisión milimétrica. Que unos modelos declaren la mínima
y otros la máxima sigue siendo una deuda conocida, en `docs/roadmap.md`:
`product/0039` la hace visible en la etiqueta de cada fuente, no la cierra,
porque km77 no publica las dos filas para un mismo coche.

**`wheelbaseMm` sigue declarada y no puntúa ningún eje**, el mismo trato que
ya reciben `generation` o `warrantyExtension`: informativa por diseño, no un
descuido. Batalla y espacio de piernas no son la misma pregunta —la batalla
también describe cuánto coche hay fuera—, y por eso se muestra en la ficha
aunque ya no decida ninguna nota.

### Los anclajes de `prestaciones`

| Magnitud | Nota 10 desde | Nota 0 hasta |
| --- | --- | --- |
| CV por tonelada | 260 | 65 |
| Aceleración 0-100 | 4,4 s | 16,7 s |

Los dos anclajes son los extremos del turismo generalista de venta al
público (ADR 0010), no un supuesto ni el mejor y el peor de la gama que se
está comparando. **El universo excluye deportivos, superdeportivos y
versiones de prestaciones** —anclar la aceleración en un superdeportivo no
informa de nada sobre un SUV híbrido—, así que los dos extremos los ponen los
mismos dos coches: el suelo lo marca el Dacia Sandero SCe 65 —67 CV,
1.012 kg, 66,2 CV/t, 16,7 s, el coche más barato del mercado
([larevueautomobile](https://www.larevueautomobile.com/), fuente del
fabricante para la aceleración)—, y el techo lo marca el Tesla Model 3 Gran
Autonomía tracción integral —498 CV, 1.899 kg, 262,2 CV/t, 4,4 s
([km77](https://www.km77.com/))—, una berlina de venta normal y no una
versión de prestaciones. El peso no entra dos veces: ya paga en `diario` por
tamaño y en `coste` por consumo; aquí solo divide a los CV, que es justo lo
que el eje mide.

### Los anclajes de `fiabilidad`

| Magnitud | Nota 10 desde | Nota 0 hasta |
| --- | --- | --- |
| Índice de fiabilidad OCU | 93 | 64 |

**El índice OCU no necesita anclajes inventados: son los extremos que la
propia OCU publica** sobre 39 marcas — Lexus con 93, Land Rover con 64—, así
que la escala es el mercado tal como se publica y no hay que justificar
ningún recorte. Consecuencia asumida y no un fallo: la mayoría de los
candidatos del catálogo salen de marcas que caen en el tercio alto de esas
39, así que el eje apenas los separa — la escala relativa fabricaba un
ranking donde solo había un empate.

**Es el único sumando del eje: la garantía no puntúa (`product/0041`).** Los
años de garantía estuvieron dentro de la fórmula, al 0,3 contra el 0,7 del
índice, hasta el 2026-09-07. Salieron porque miden otra cosa: una garantía
larga dice que la marca ha elegido comprar confianza, no que el coche se
averíe menos —Kia da siete años y Toyota tres, y es Toyota quien tiene mejor
índice de averías de las dos—. Es el mismo argumento con el que
`product/0007` había dejado fuera el índice de satisfacción de la OCU, que
no se aplicó entonces a la garantía porque venía heredada. Con la garantía
dentro, el eje **comprimía** en vez de separar —el recorrido sobre los
dieciocho publicados era de 8,46 puntos, contra los 9,86 que da el índice
solo—, su ancla en 0 años regalaba un suelo de 1,18 a cualquier coche a la
venta, porque ninguno baja de los 3 años del mínimo legal, y su curva en S
tenía la máxima pendiente en 3,5 años: separaba más entre 3 y 4 años (2,13
puntos por año) que entre 6 y 7 (0,55), justo al revés de donde una garantía
paga algo.

**La garantía sigue viéndose, sin puntuar.** El desglose muestra en
`AxisBreakdown.info` los años incondicionales (`warrantyYears`) y, cuando
existe, la extensión sujeta a mantenimiento en red oficial
(`warrantyExtension`) con sus años, su límite de kilómetros si lo declara y
su condición. Las dos reciben el mismo trato porque miden lo mismo —qué debe
el fabricante—, que no es lo que mide este eje.

**El índice OCU es por marca, no por modelo — 39 marcas sobre 392 modelos
analizados — y ese es el límite real del eje.** Ninguna escala lo arregla:
mientras no exista un índice por modelo publicado, `fiabilidad` puntúa la
marca y lo presenta como fiabilidad del coche. El desglose lo declara en su
propia descripción de fórmula, no solo aquí. Desde que la garantía no
puntúa, ese límite ya no está amortiguado por nada: el 64 asignado a Jeep
—una convención, porque la OCU no publica la marca— decide solo la nota de
fiabilidad del Compass.

## Supuestos globales

`GlobalAssumptions` (`src/domain/scoring/assumptions.ts`): `kmPorAnio`,
`precioLitro`, `precioKwh`, `mezclaEstetica`, `ponderacionAnchoDiario`,
`pensandoVender`, `cargaEnCasa`. Se editan en un único sitio (el panel de
supuestos de la interfaz); todo eje que los usa muestra el valor aplicado y
remite a ese panel, sin ofrecer edición propia.

## Pesos

`AxisWeights` (`src/domain/scoring/weights.ts`), uno por eje, 0-10. Por
defecto: carga 5, habitabilidad 5, diario 7, fiabilidad 7, estética 6,
prueba 0, prestaciones 5, coste 5 — reflejan una prioridad personal, no una
fórmula del negocio. Los dos primeros son la excepción de siempre: no son
una preferencia, sino la partición exacta del peso 10 que llevaba `viaje`
antes de `product/0033` (ver «Los ocho ejes», arriba). `prueba` es la
excepción nueva (`product/0037`): nace en 0 porque el neutro del ADR 0012
no puede mover nada mientras el eje no pese, y subirlo es un acto explícito
—«Que la prueba cuente»—, nunca un efecto de haber guardado una prueba.

### Calibrar los pesos eligiendo coches

Los pesos se pueden **deducir de una tanda de elecciones cara a cara** en
vez de fijarlos a ojo (`src/domain/calibration.ts`). Se apoya en una
propiedad del ADR 0004: como la nota de un eje no depende de los pesos,
«prefiero este coche a ese» es exactamente una desigualdad lineal,
`Σ pesoᵢ × (notaᵢ(A) − notaᵢ(B)) > 0`. La tanda es, por tanto, un sistema de
desigualdades que se resuelve **por enumeración**, sin optimizador ni
dependencias.

**Un eje constante en el conjunto que se compara queda fuera de la rejilla**
(`activeAxesOf`, `product/0037`, requisito 7): si todos los coches de la
tanda sacan la misma nota en un eje, ese eje no puede decidir ningún duelo,
cualquiera que sea su peso —su término se cancela en la desigualdad de
arriba—, así que enumerar sus cinco niveles no cambiaría ningún resultado y
solo multiplicaría el coste. Es el caso normal de `prueba` mientras nadie ha
probado ningún coche de la tanda: todos sacan el neutro del ADR 0012, el eje
es constante, y la tanda ignora sus cinco niveles sin que nadie lo note. En
cuanto un coche está probado y otro no, `prueba` deja de ser constante y
entra en la rejilla como los demás. Los pesos de los ejes excluidos se
conservan tal cual: la tanda nunca los propone ni los toca.

- **La rejilla.** Cada peso activo toma valor en `{0, 2, 5, 8, 10}`: con los
  siete ejes objetivos —el caso normal, sin ninguna prueba real— son `5⁷`
  menos la combinación nula = **78.124** combinaciones, recorridas siempre en
  el mismo orden, sin muestreo ni semilla; con `prueba` activo también son
  `5⁸` menos la nula, 390.624. Todos sus valores son enteros de 0 a 10, así
  que cualquier resultado se puede poner en los deslizadores tal cual.
- **El conjunto compatible** son las combinaciones que contradicen el menor
  número posible de **desigualdades** —no de respuestas: una respuesta aporta
  una desigualdad, o dos si además atribuye ejes—. Con lo contestado coherente
  ese mínimo es 0; si se contradice consigo mismo es mayor, y el conjunto sigue
  sin estar vacío: una tanda nunca se rompe por una respuesta arrepentida.
- **Los pesos propuestos** son un representante declarado de ese conjunto:
  la combinación **más cercana al centro** del propio conjunto compatible —la
  media, eje a eje, de todas las combinaciones que siguen en pie—, y a
  igualdad de distancia, el primero del recorrido. No hay desempate por
  cercanía a los deslizadores (product/0036): el criterio original —mayor
  margen mínimo— maximizaba una cantidad sobre un conjunto que es un cono, y
  eso siempre cae en una esquina; con pocas respuestas dejaba varios ejes
  clavados en 0. Su desempate por cercanía a los deslizadores tampoco
  sobrevivió: nunca llegó a activarse, porque el margen es una cantidad
  continua que casi nunca empata.
- **Qué se pregunta.** El primer cara a cara es el par de perfiles más
  lejanos entre sí; cada uno siguiente, el par no visto que más divide al
  **comité** —el conjunto compatible, o un recorrido a paso fijo de él hasta
  1.500 elementos—. La tanda **termina sola** cuando ningún par sin ver
  divide al comité: no hay cuota fija de preguntas. Hay un tope duro de 25.
- **Un «me da igual»** marca el par como visto y no aporta desigualdad; no se
  modela como igualdad porque `Σ pesoᵢ × Δᵢ = 0` casi nunca tiene solución y
  convertiría una indiferencia sincera en una contradicción. No admite
  atribución: sin elección no hay nada que atribuir.
- **Qué ejes decidieron** (product/0036). Al preferir un coche se puede
  marcar, opcionalmente, qué ejes fueron determinantes: sin ellos, esa
  elección no se sostiene. Marcarlos añade una **segunda desigualdad** a la
  respuesta —`Σ pesoᵢ × Δᵢ ≤ 0` sobre los ejes que quedan fuera de la
  marca—, en vez de dejar que el algoritmo repartiera la explicación como
  quisiera entre todos los pesos activos a la vez. Marcar todos los ejes
  activos equivale a no marcar ninguno —«lo decidió todo junto» no es una
  atribución, y un eje excluido de la rejilla nunca se ofrece como
  decisivo—, y una
  atribución que resulte imposible para cualquier combinación de la rejilla
  se absorbe igual que cualquier otra contradicción: no rompe la tanda, solo
  cuenta como una desigualdad contradicha más. Como esa segunda desigualdad
  puede chocar con la primera de **su propia** respuesta, desde `product/0036`
  una respuesta suelta ya puede contradecirse sola. Lo que cuenta para decidir
  si la marca es un subconjunto propio son los ejes **distintos**: una lista
  con repeticiones describe el mismo subconjunto que la lista sin ellas.

**Lo que una tanda identifica es la clasificación, no los pesos** (ADR 0011).
El conjunto de explicaciones compatibles es un cono —si un vector explica las
respuestas, también lo explican todos sus múltiplos—, así que no existe tanda
que fije los siete números. Por eso el comité solo decide **qué se pregunta**,
y las dos cifras que la interfaz afirma —cuántos coches pueden todavía ser el
primero y cuántos enfrentamientos han quedado decididos— se calculan sobre el
conjunto compatible **entero**: sobre una muestra mentirían en la dirección
que más halaga, y el avance podría retroceder.

Medido sobre los dieciocho coches publicados: de partida, **trece** llegan a
ser líderes con alguna de las 78.124 combinaciones y **ninguno** de los 153
enfrentamientos está decidido de antemano. Una tanda completa se cierra en
**14 a 18 preguntas** y reproduce el **97,1 %** de los enfrentamientos del
perfil real, frente al **81,2 %** de los pesos por defecto; con el 10 % de las
respuestas invertidas, el **95,0 %**. Estas cifras no cambian con el
representante de `product/0036`: una tanda completa suele agotar el criterio
de parada —«ningún par sin ver divide al comité»— con muy pocas combinaciones
compatibles, y ahí el centro del conjunto y el antiguo margen máximo casi
siempre coinciden. Un perfil con los pesos por defecto exactos
(`5,5,7,5,7,6,5`) sigue recibiendo la propuesta `5,8,10,5,10,8,5` al terminar
la tanda entera, con el mismo líder y el 96,7 % de los enfrentamientos
iguales: los siete números rara vez coinciden con los del perfil, y eso es
justo lo que dice el ADR 0011 —una tanda identifica la clasificación, no los
pesos—.

**Donde sí cambia todo es a mitad de tanda**, que es el caso normal de quien
no llega al final: la interfaz deja terminar en cualquier momento. Medido
sobre treinta perfiles sintéticos, a **tres** respuestas el representante
anterior dejaba de media **4,50 de los 7 ejes clavados en 0** y acertaba el
**71,5 %** de los enfrentamientos; el de `product/0036` deja **0,07** ejes en
cero y acierta el **84,5 %**, y a cinco respuestas el **88,3 %**. Marcar
además qué ejes decidieron cada elección (el mismo `product/0036`) sube el
acierto a cinco respuestas al **91,9 %**, y acorta la tanda: de 16,8
preguntas de media a 13,2, porque cada atribución equivale a una respuesta
extra sin necesitar una pregunta más.

Calibrar **no cambia cómo se puntúa**: lee las notas de eje que `scoreCatalog`
ya produce y solo propone pesos. Nada se aplica sin confirmación, y una vez
aplicados son pesos como cualquier otro.

## El catálogo

`src/data/cars.json`: veintiún registros reales, dieciocho de ellos
publicados, cada campo con su estructura de fuentes.

Un catálogo **sin ningún coche** no es un catálogo válido: `loadCatalog` lo
rechaza igual que rechaza un registro mal formado, así que el fallo se
declara al cargar y no a mitad del primer ranking. `scoreCatalog` lleva
además su propia comprobación — con los ocho ejes en escala absoluta, nada
dentro de ellos falla por su cuenta si de todos modos se le pasara un
catálogo vacío.

Los valores numéricos **no declaran cota** todavía: un precio o una dimensión
negativos validan sin error. Está registrado como deuda en
`docs/roadmap.md`.

## El estado de decisión de cada coche

`src/domain/decisions.ts` (product/0030): cada coche tiene un estado de
decisión, de un conjunto cerrado de tres —`undecided`, `shortlist`,
`discarded`, rotulados «Sin decidir», «Lista corta» y «Descartado»— que no
son una escala: no hay orden entre ellos, no se promedian y no se suman.
`undecided` es el valor por defecto y **no se guarda**: un coche sin entrada
en `DecisionLog.entries` está sin decidir, así que un alta nueva en el
catálogo no obliga a migrar nada.

Una entrada registrada (`DecisionEntry`) lleva tres campos: el estado, un
motivo en texto libre —opcional en los tres, descarte incluido— y la fecha
en que se fijó *ese* estado. La fecha la aporta quien llama, no este módulo:
sigue el mismo criterio que `defaultViewState`, que recibe
`defaultComparisonId` desde fuera en vez de leer `references.json`. Se mueve
**solo cuando el estado cambia** —`setDecision` compara el estado nuevo
contra el guardado y conserva la fecha si coinciden—, así que corregir la
redacción de un motivo no toca cuándo se decidió. Volver un coche a
`undecided` borra su entrada entera, motivo y fecha incluidos.

**El estado de decisión no entra en ninguna fórmula de puntuación.** Es la
misma independencia que el ADR 0004 ya declara entre la nota de un coche y
qué otros coches haya en el catálogo, extendida aquí a qué se haya decidido
sobre ellos: `scoreCatalog` no recibe ningún `DecisionLog`, así que un coche
descartado se puntúa exactamente igual que antes de descartarlo. El filtro
de tres posiciones que se deriva de él (`passesDecisionFilter`) decide **qué
se ve**, siempre después de puntuar — nunca qué se calcula.

No hay un cuarto estado intermedio de «candidato»: distinguir «lo he mirado
y sigue en juego» de «no lo he mirado todavía» se dejó fuera a propósito
—es la propuesta P3 del roadmap, aceptada solo en parte—, porque añadía una
casilla que mantener a cambio de un matiz que quien decide ya lleva en la
cabeza.

## El registro de la prueba real

`src/domain/testDrives.ts` (product/0037, P6 y P7 del roadmap): a diferencia
del estado de decisión y de los imprescindibles, esta es la primera
anotación del usuario que **sí** entra en la puntuación — a través del eje
`prueba` de la sección anterior, no de una fórmula propia de este módulo.

Una `TestDriveEntry` registra, por coche, cinco juicios de 1 a 5
—`posture`, `noise`, `visibility`, `rearSeats`, `boot`—, una nota en texto
libre opcional y la fecha en que se anotó, editable a mano porque una
visita se apunta esa noche y no en el mostrador. Un coche sin entrada en
`TestDriveLog.entries` está **sin probar**, con el mismo criterio que
`undecided` en `decisions.ts`: no se guarda nada por lo que no se ha hecho.
Una entrada puede ser parcial —un solo juicio, o solo una nota—, y cada
juicio sin contestar puntúa el neutro del ADR 0012 (3, el punto medio de la
escala 1-5); `judgementValue` y `averageRating` son el único punto donde se
lee ese neutro, así que la hoja de visita y el eje `prueba` nunca pueden
mostrar números distintos para el mismo coche.

**La fecha no entra en ninguna fórmula** (ADR 0009): se muestra y se
edita, pero ninguna nota depende de ella. Se mueve solo cuando alguien la
cambia a mano —a diferencia de `DecisionEntry`, aquí no hay un «estado» cuyo
cambio dispare la fecha—, y se valida como un día real, no solo con la
forma `AAAA-MM-DD`: `2026-02-30` se rechaza aunque tenga el formato
correcto.

**Cuarto objeto persistido**, hermano de `AppConfig`, `ViewState` y
`DecisionLog`: clave propia (`comparador-coches:testdrives`), versión
propia (`TEST_DRIVE_LOG_VERSION`). La degradación por partes llega hasta el
juicio suelto: un número fuera de 1-5 descarta solo ese juicio, no la nota
ni los demás juicios de la misma prueba — el mismo criterio que
`restoreOverrides` aplica campo a campo, llevado un nivel más hondo porque
aquí sí hay texto escrito a mano que perder. Una fecha inválida o una
entrada que no es un objeto descartan la entrada entera, igual que
`decisions.ts`. Ningún texto de la nota entra nunca en un registro de
`logError`.

**No viaja en el enlace compartible**, por el mismo doble motivo que las
decisiones (`product/0030`): el enlace reproduce cómo se puntúa, no lo que
anotó quien comparte, y el texto libre no cabe en una URL sin volverla
ilegible. El peso del eje `prueba`, en cambio, sí viaja como cualquier otro
peso.

## Los imprescindibles

`src/domain/eliminatoryRules.ts` (product/0031): un umbral sobre una de las
veintinueve magnitudes de la ficha (`FICHA_FIELDS`), `{ field, operator,
value }`, con `operator` en `'min'` o `'max'`. `evaluateRules` los evalúa
contra los valores numéricos ya extraídos de un coche
(`numericFieldValues`/`numericValuesFromCells`, `src/domain/ficha.ts`) y
devuelve la lista de los que incumple, con el umbral pedido y el valor real
de cada uno — nunca solo un booleano, porque el tramo no elegible de la
clasificación (`docs/estado/interfaz.md`) necesita decir *cuánto* le falta o
le sobra, no solo que falla.

**El operador está forzado por la polaridad declarada del campo**
(`forcedRuleOperator`, `polarityOf`, ambos en `ficha.ts`): en un campo
`moreIsBetter` —maletero, potencia, autonomía eléctrica…— la única regla
posible es un mínimo; en uno `moreIsWorse` —precio, longitud, peso…—, un
máximo. Solo los seis campos `neutral` —generación, retoque, altura, altura
libre al suelo, batalla y batería— admiten los dos: no hay una dirección que
el dominio pueda afirmar sin inventar un juicio de color, así que aquí no lo
hace.

**Un coche que no declara la magnitud de una regla no cuenta como
incumplimiento** (`actual === undefined` en `evaluateRules`): ni la cumple
ni la incumple, con el mismo criterio que la Δ «no disponible» de la ficha
—sin dato, no hay nada que afirmar—.

**No entra en ninguna fórmula de puntuación**, la misma independencia que el
ADR 0004 ya declara para el estado de decisión: `scoreCatalog` no recibe
ninguna `EliminatoryRule`, así que un coche que incumple una se puntúa
exactamente igual que si la regla no existiera. Lo que se deriva de ellas
—qué tramo de la clasificación ocupa cada coche— decide **qué se ve**,
siempre después de puntuar.

**El presupuesto no es una `EliminatoryRule`.** Sigue siendo el mecanismo
que ya existía —`budgetEur` y `car.overBudget`, calculado en
`scoreCatalog`—; el panel que edita las reglas lo enseña como una fila más
sobre el mismo dato, pero no lo duplica como una regla de esta lista.

## Referencias

`src/data/references.json` (`Reference`, `src/domain/reference.ts`,
`loadReferences.ts`): coches que **no son candidatos** — no se puntúan, no
entran en el ranking—, sino puntos de comparación para la ficha
(`product/0013`, requisitos 3 y 4). Comparten con `Car` la forma de un dato
con fuente (`SourcedNumber`), pero no su lista de campos: una `Reference`
declara identidad, tecnología, fotos, generación (`product/0021` — la
referencia existe para dar contexto, y de cuándo es el coche contra el que
se compara todo es precisamente eso) y cinco magnitudes dimensionales
obligatorias —longitud, anchura, altura, altura libre al suelo y
maletero—, nada de lo que solo sirve para puntuar. Tres excepciones más,
todas opcionales por el mismo motivo: sin ellas, la Δ de esa magnitud
quedaría `'unavailable'` para todos los candidatos siempre que se comparen
contra esta referencia. El diámetro de giro (`turningCircleM`,
`product/0032`) fue la primera; la carga máxima sobre el techo
(`maxRoofLoadKg`, `product/0034`), la segunda; los anclajes ISOFIX (`isofix`,
`product/0043`), la tercera. Una lista separada, no un campo en `Car`, hace
que pasarle una `Reference` a `scoreCatalog` sea un error de tipos, no un
olvido posible en tiempo de ejecución.

`references.json` trae hoy al Alfa Romeo Giulietta de la especificación
original del proyecto —la fila que `product/0001` dejó fuera a propósito
por no ser un candidato—, con sus cinco magnitudes fuente por fuente y con
`isofix` declarado: dos plazas traseras exteriores, según su manual del
propietario.

## Ficha

`src/domain/ficha.ts` (product/0014, fundido con la antigua ficha técnica
por product/0018; product/0021 añade las dos de generación; product/0028
la autonomía eléctrica y la batería; product/0032 el diámetro de giro;
product/0034 la carga máxima sobre el techo; product/0038 el consumo en
modo sostenido; product/0039 el espacio de piernas atrás; product/0043 el
recuento de anclajes ISOFIX): compara candidatos y referencias entre sí,
magnitud por magnitud, sobre veintinueve campos de `Car`/`Reference` —
veintiocho propios más `litersPerSquareMeter`, derivada—. No calcula
puntuación: es lectura, no juicio agregado, así que vive fuera de
`scoring/`.

- **`litrosPorMetroCuadrado(trunkLiters, lengthMm, widthMm)`** — litros de
  maletero por metro cuadrado de huella en el suelo: cuánto espacio da un
  coche por el sitio que ocupa (`product/0013`, requisito 11).
- **`FICHA_FIELDS`/`FichaField`** — las veintinueve claves, en el orden en
  que se declaran; la interfaz decide etiqueta, unidad y agrupación por
  bloque a partir de ahí, no aquí. `isofixSeatCount` (product/0043) es una
  de ellas sin ser un campo propio de `Car`: lee `isofix.count` como
  cualquier otro `SourcedNumber` opcional de la ficha.
- **`buildFicha(cars, references)`** — un `FichaEntity` por candidato y por
  referencia, en el orden del catálogo, sin ordenar y sin Δ todavía: eso
  son pasos aparte, deliberadamente, porque el orden y el modelo de
  comparación los elige quien mira la ficha. Una celda es `'sourced'`
  (valor, unidad, estimado), `'rating'` (una nota de usuario, sobre 5) o
  `'missing'` —el campo no existe en esa entidad, no un cero—: una
  `Reference` declara siempre siete de las veintinueve —las cinco
  dimensionales, `litersPerSquareMeter` derivada y el año de lanzamiento de
  su generación, obligatorio—, así que comparar contra ella deja
  veintidós celdas `'missing'` por construcción, no por caso especial;
  cuatro más —el año de retoque, el diámetro de giro (product/0032), la
  carga máxima sobre el techo (product/0034) y el recuento de anclajes
  ISOFIX (product/0043)— dependen de si esa referencia concreta las
  declara. Entre las que faltan siempre están la autonomía eléctrica, la
  batería, el consumo en modo sostenido y el espacio de piernas atrás: la
  referencia es un térmico puro y no declara magnitudes que no sean
  dimensionales (ni, en el caso de ISOFIX, la única excepción declarada
  además de la generación).
  `FichaEntity.isofixSeats` expone las plazas concretas, sin ser una celda
  comparable propia —el mismo trato que `generationCode`—: texto de apoyo
  que la interfaz muestra junto al recuento.
- **La tabla de polaridad** (`POLARITY`, `Record<FichaField,
  DeltaPolarity>` — TypeScript exige las veintinueve claves en tiempo de
  compilación, así que ninguna puede quedar sin dirección declarada por
  descuido) fija si más es mejor, peor o si el dato no tiene una dirección
  declarada, con su razón junto a cada una:
  - **`moreIsWorse`** — `lengthMm`, `widthMm` (el problema que el proyecto
    resuelve es que los sustitutos son más grandes), `weightKg` (penaliza
    consumo, frenada y agilidad), `acceleration0to100` (son segundos: más
    es más lento), `consumption`, `sustainedConsumption` (product/0038: son
    litros a los 100 km, la misma dirección afirmable que el consumo
    homologado), `priceEur`, `maintenanceEurYear`, `turningCircleM`
    (product/0032: a igualdad de todo lo demás, nadie prefiere necesitar
    más sitio para dar la vuelta — a diferencia de la batalla, aquí sí hay
    una dirección afirmable sin matices).
  - **`moreIsBetter`** — `trunkLiters`, `litersPerSquareMeter` (mejor
    aprovechado el espacio), `rearLegroomMm` (product/0039: a igualdad de
    todo lo demás, nadie prefiere menos sitio para las piernas de atrás —a
    diferencia de la batalla, esto solo mide lo de dentro), `rearShoulderWidthMm`
    (la magnitud que `product/0017` añadió porque mide si caben tres
    personas atrás), `maxRoofLoadKg` (product/0034: la misma dirección
    afirmable sin matices que el diámetro de giro — nadie prefiere que el
    techo aguante menos), `isofixSeatCount` (product/0043: la misma
    dirección afirmable sin matices — nadie prefiere menos plazas con
    anclaje), `powerCv`, `residualPct5y` (lo que se recupera al
    vender), `reliabilityOcu`, `warrantyYears`, `warrantyExtensionYears`,
    `electricRangeKm` (kilómetros con la batería llena: aquí sí hay una
    dirección que el proyecto puede afirmar sin matices),
    `aestheticsExterior`, `aestheticsInterior` (notas de usuario sobre 5:
    más nota es mejor en las dos).
  - **`neutral`** — `heightMm`, `groundClearanceMm`, `wheelbaseMm` —más
    batalla da más espacio dentro y más coche fuera; el proyecto no ha
    declarado cuál de las dos cosas le importa más, y ante la duda no se
    inventa un juicio de color—; deja de puntuar ningún eje desde
    `product/0039`, con el mismo trato informativo que `generation` o
    `warrantyExtension`—; `batteryKwh` —más batería es más alcance, pero
    también más peso, más precio y más tiempo de carga: el mismo caso que
    la batalla, y por eso la misma respuesta—; `generationLaunchYear` y
    `generationFaceliftYear` —el ADR 0009 decide que el calendario no
    entra en la puntuación, y sin nota que juzgar no hay dirección que
    declarar: más nuevo no está dicho que sea mejor—.
- **`withComparison(entities, comparisonId)`** — recalcula la Δ de cada
  celda de cada entidad frente a la entidad `comparisonId`, en tres estados
  posibles, no dos: `null` —sin comparación activa, o esta es la propia
  celda de referencia— frente a `'unavailable'` —hay comparación, pero esta
  celda concreta no se puede comparar contra ella—. `comparisonId === null`
  —«Ninguno»— deja la Δ en `null` en todas las celdas: es la misma vía que
  comparar contra una entidad que no existe, sin rama aparte. La propia
  entidad de comparación tampoco lleva Δ contra sí misma —sería siempre
  cero y no dice nada—, así que también queda en `null`. `'unavailable'` es
  el estado distinto: una celda `'missing'` en la entidad de comparación
  (le falta el dato), o las dos celdas en unidades distintas —`consumption`
  mezcla `l/100km` de combustión con `kWh/100km` eléctrico, y restar esos
  números no diría nada—. La interfaz muestra los dos como la misma raya
  con texto accesible, nunca como un cero engañoso, pero el dominio los
  distingue: apagar la Δ a propósito no es lo mismo que no poder calcularla.
- **`sortFicha(entities, criterion)`** — ordena por `catalog` (el orden del
  propio catálogo) o por **cualquiera de las veintinueve magnitudes**:
  `FICHA_SORT_CRITERIA` se declara como `['catalog', ...FICHA_FIELDS]`, no
  como una lista aparte, así que una magnitud nueva en la ficha es ordenable
  el mismo día que existe. La **dirección la fija la tabla de polaridad**, no
  el criterio: `moreIsBetter` ordena descendente y `moreIsWorse` ascendente
  —las dos, mejor primero— y `neutral` ascendente, que es el orden natural de
  leer un número y no afirma ningún mérito. Ordenar y colorear la Δ leen la
  misma tabla porque son la misma afirmación aplicada a dos sitios: si una
  magnitud cambiara de polaridad, cambiarían las dos a la vez. Una entidad
  sin la magnitud por la que se ordena va al final **en las dos
  direcciones** —la ausencia de dato no es un valor extremo que deba
  encabezar un orden descendente—, y el orden relativo entre dos entidades
  que ambas carecen del dato no se declara.

## Qué queda fuera

Un eje de autonomía y repostaje queda fuera del dominio actual — es una
extensión futura, registrada en `docs/roadmap.md`, no una ausencia por
descuido. El eje de conducción subjetiva ya no está en esta lista: `prueba`
(`product/0037`) es la parte de esa idea que dependía del proyecto —tener el
sitio donde anotarlo—, y ya existe. Corregir o completar los valores del
catálogo tampoco es parte de este dominio: las specs de eje fijan cómo se
declara fuente y estimación y contra qué se puntúa, no qué valores son
correctos.
