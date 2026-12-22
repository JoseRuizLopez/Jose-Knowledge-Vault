links: [[103 - TFM]]

*source: [[Granovetter_AJS_1978.pdf]] (escaneo de JSTOR, sin capa de texto)*

# Granovetter (1978) — Threshold Models of Collective Behavior

## Resumen

Artículo de sociología de Mark Granovetter (SUNY Stony Brook) que introduce los **modelos de umbral** para explicar el comportamiento colectivo. Estudia situaciones de decisión binaria (unirse o no a un disturbio, adoptar o no una innovación) en las que el coste o el beneficio de cada opción depende de cuántos otros actores ya la han elegido. El concepto central es el **umbral** de cada individuo: la proporción (o número) de miembros del grupo que tienen que haber tomado la decisión antes de que él la tome. A partir de la distribución de umbrales del grupo, el modelo calcula el resultado de **equilibrio**, es decir, cuántos acaban tomando cada decisión.

La tesis del artículo es que el resultado colectivo no se puede deducir de las preferencias medias. Dos grupos con preferencias casi idénticas pueden llegar a resultados completamente distintos, porque lo que decide el resultado es el proceso de agregación, y este es muy sensible a la forma exacta de la distribución de umbrales.

Es el antecedente directo del [[Linear Threshold Model]] (LT) que Kempe, Kleinberg y Tardos (2003) formalizan sobre grafos.

**Referencia completa:**
Granovetter, M. (1978). *Threshold models of collective behavior*. American Journal of Sociology, 83(6), 1420–1443.

Clave BibTeX en la memoria: `granovetter1978threshold` (en [[bibliografia.bib]])

---

## Contribuciones principales

1. **Concepto de umbral** como medida conductual de cada individuo: el punto en el que el beneficio percibido de actuar supera el coste percibido. No depende de normas ni de etiquetas como "radical" o "conservador".
2. **Modelo dinámico de agregación**: la proporción de activos evoluciona según la ecuación en diferencias $r(t+1) = F[r(t)]$, donde $F$ es la función de distribución acumulada de los umbrales.
3. **Método gráfico de equilibrio**: el equilibrio $r_e$ es el primer punto en que $F$ corta la diagonal $F(x) = x$ desde arriba.
4. **Demostración de la fragilidad del equilibrio**: cambios mínimos en la distribución de umbrales producen saltos discontinuos en el resultado.
5. **Primera extensión a estructura social**: el peso de la influencia depende de la relación (amigos frente a desconocidos), mediante una sociomatriz y simulación por ordenador.

---

## El modelo

### Umbral

- El umbral de una persona para unirse a un disturbio es la **proporción del grupo** que tendría que ver unirse antes de hacerlo ella.
- Umbral 0 %: "instigadores", actúan aunque nadie más lo haga.
- Umbral 100 %: no actuarán nunca.
- Los actores se suponen **racionales**: cada uno actúa cuando, dada la situación, el beneficio neto pasa a ser positivo.
- El umbral es **específico de la situación**: no es un rasgo fijo de la persona, sino resultado de los costes y beneficios en ese contexto concreto.

### Dinámica y equilibrio

- $x$: umbral; $f(x)$: distribución de frecuencias; $F(x)$: función de distribución acumulada.
- $r(t)$: proporción de la población que ya ha actuado en el instante $t$ (tiempo discreto).
- En $t+1$ actúan exactamente quienes tienen umbral $\le r(t)$, de donde $r(t+1) = F[r(t)]$.
- El equilibrio se calcula por **recursión hacia delante** o resolviendo $F(r) = r$.
- En la versión básica nadie abandona una vez activado, así que no hay oscilaciones y siempre se llega a un equilibrio.

### Ejemplo de la distribución uniforme

- 100 personas con umbrales 0, 1, 2, …, 99: efecto dominó, el equilibrio es **100**.
- Se quita a la persona de umbral 1 y se pone otra con umbral 2: el equilibrio cae a **1** (solo el instigador).
- Las dos multitudes son casi idénticas, pero la prensa describiría la primera como "una multitud de radicales" y la segunda como "un perturbado rompió un escaparate ante ciudadanos respetables".

### Distribución normal (figura 2)

- 100 personas con umbrales normales de media 25. Se varía la desviación típica σ.
- Hasta un valor crítico $\sigma_c \approx 12{,}2$, el equilibrio sube despacio hasta unas 6 personas.
- Pasado $\sigma_c$, el equilibrio **salta a casi 100** y luego desciende hacia 50 a medida que σ crece.
- Explicación matemática: la acumulada normal corta la diagonal una, dos o tres veces; en $\sigma_c$ las dos primeras intersecciones se funden en un punto de tangencia.

---

## Estabilidad del equilibrio

### Estructura social (amistad e influencia)

- La influencia de una persona depende de la relación. Ejemplo: si un amigo cuenta el doble que un desconocido, alguien con umbral 50 % que ve 48 activos de 100 puede "percibir" un $63/120 = 0{,}525$ de activos y activarse si muchos de los activos son amigos suyos.
- Con la distribución de umbrales, una **sociomatriz** y un peso por relación, el equilibrio se calcula igualmente por recursión.
- El cálculo analítico no fue posible, así que se recurrió a **simulación por ordenador** generando sociomatrices aleatorias.
- Resultados: el equilibrio de 1 (uniforme perturbada) es bastante estable frente a la estructura social; el de 100 (uniforme exacta) es inestable frente a casi cualquier estructura, y el resultado más frecuente pasa a ser 1. La simetría de los lazos apenas influye.

### Efectos espaciales y temporales

- El modelo simple asume que cada individuo responde a **todo** el grupo (conectividad completa), lo que a menudo no es realista.
- Con multitudes de 100 personas extraídas al azar de una población uniforme, la probabilidad de que no haya instigador es $0{,}99^{100} \approx 0{,}37$, y la de que haya instigador pero nadie con umbral 1 es $\approx 0{,}14$: en más de la mitad de los casos el resultado es 0 o 1 activos.
- Consecuencia: ciudades con la misma distribución de umbrales pueden tener resultados muy distintos solo por variabilidad muestral.

---

## Consideraciones teóricas

- **Frente a la teoría de juegos**: el umbral sustituye la matriz de pagos n-dimensional por un vector de umbrales, uno por actor. Eso permite tratar actores heterogéneos y decisiones que dependen de las anteriores, pero no permite analizar la utilidad ni la optimalidad de Pareto del equilibrio.
- **Frente a las normas**: el umbral es puramente conductual y no dice qué considera correcto el actor. Se puede actuar contra las propias normas si el umbral se supera.
- **Falsación**: el modelo pierde interés cuando casi todos los umbrales están en 0 % o 100 %, es decir, cuando la conducta no depende de la de los demás. También se discuten errores de percepción y la "ignorancia pluralista".
- **Medición**: los umbrales pueden inferirse del orden temporal de adopción. Dozier (1977) lo aplicó a la adopción de planificación familiar en 23 aldeas coreanas; cuando la regresión explicaba más del 50 % de la varianza de los umbrales, las predicciones por recursión superaban claramente a los métodos clásicos.

---

## Relevancia para el TFM

- Es el **origen del modelo LT**. Kempe et al. (2003) lo trasladan a grafos: cada nodo tiene un umbral y se activa cuando la suma ponderada de sus vecinos activos lo supera.
- En el TFM se cita solo como antecedente del LT en la sección 2.1 del estado del arte (ver [[Esqueleto_Literatura]]). El TFM usa el [[Independent Cascade Model]], porque es el modelo de DCIIM y de los baselines.
- La sensibilidad del resultado a pequeños cambios en la distribución de umbrales anticipa por qué, con cualquier modelo de difusión, σ(S) no tiene forma cerrada y se estima por simulación.
- La extensión con sociomatriz (influencia distinta según el vínculo) es la idea que lleva del modelo de población homogénea al modelo sobre una red.

---

## Limitaciones del paper

- El modelo básico supone **conectividad completa**: todos observan a todos. La red social solo aparece como extensión, y con resultados parciales obtenidos por simulación.
- Las distribuciones de umbrales se eligen por motivos ilustrativos (uniforme, normal), sin base empírica.
- Supone curvas de beneficio neto que cortan el eje una sola vez. Si lo cortan más veces, el equilibrio no está garantizado.
- La validación empírica es escasa y se apoya en un único estudio (Dozier, 1977).

---

## Conceptos clave que aparecen

- [[Linear Threshold Model]]
- [[Independent Cascade Model]]
- [[Equilibrio]]
- [[Efecto Bandwagon]]
- [[Difusión de Innovaciones]]
- [[Monte Carlo Simulation]]

---

## Ver también

- [[kempe_kleinberg_tardos_2003|Kempe, Kleinberg & Tardos (2003)]] — formalización del LT sobre grafos
- [[banerjee_2020_survey_influence_maximization|Banerjee et al. (2020)]] — modelos de difusión en el survey
- [[Linear Threshold Model]] — definición detallada del modelo
