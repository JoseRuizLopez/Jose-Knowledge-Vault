links: [[103 - TFM]]


# Leskovec et al. (2007) — Cost-effective Outbreak Detection in Networks (CELF)

## Resumen

Paper publicado en KDD 2007 que introduce **[[CELF]] (*Cost-Effective Lazy Forward selection*)**, la optimización "perezosa" del [[Greedy Hill-Climbing]] que se convirtió en la referencia estándar para acelerar el voraz de [[Influence Maximization]]. Aunque el problema que motiva el paper es la **detección de brotes en redes** (dónde colocar sensores en una red de agua, qué blogs leer para no perderse noticias), los autores demuestran que la maximización de influencia de Kempe et al. es un **caso particular** de su formulación. Explotando la [[Submodular Function|submodularidad]] consiguen soluciones casi óptimas hasta **700 veces más rápido** que el voraz simple.

**Referencia completa:**
Leskovec, J., Krause, A., Guestrin, C., Faloutsos, C., VanBriesen, J., & Glance, N. (2007). *Cost-effective outbreak detection in networks*. KDD '07, pp. 420–429. https://doi.org/10.1145/1281192.1281239

📄 PDF en el vault: [[leskovec2007cost.pdf]]

Clave BibTeX en la memoria: `leskovec2007cost` (en [[bibliografia.bib]])

---

## Contribuciones principales

1. **Submodularidad de los objetivos de detección**: demuestra que criterios realistas (probabilidad de detección, tiempo de detección, población afectada) son funciones submodulares y no decrecientes.
2. **Algoritmo CELF**: evaluación perezosa (*lazy evaluation*) del voraz que da exactamente la misma solución con muchas menos evaluaciones de la función objetivo.
3. **Costes no uniformes**: garantía de aproximación de **½(1 − 1/e) ≈ 31,6%** cuando cada nodo tiene un coste distinto (restricción de presupuesto tipo mochila).
4. **Cotas *online***: forma de calcular, para *cualquier* solución, a qué distancia está como máximo del óptimo. Es mucho más ajustada que la cota teórica *offline*.
5. **Validación a gran escala** en dos dominios reales: la blogosfera (45.000 blogs, 10,5 M de posts) y redes de distribución de agua (hasta 21.000 nodos y 3,6 M de escenarios de contaminación).

---

## Metodología

### El problema

Dado un grafo G = (V, E) y un conjunto de escenarios I (cascadas de información, contaminaciones), cada uno con probabilidad P(i), seleccionar un conjunto A ⊆ V de nodos (sensores o blogs) que resuelva:

$$\max_{A \subseteq V} R(A) \quad \text{sujeto a} \quad c(A) = \sum_{s \in A} c(s) \leq B$$

donde R(A) es la **reducción esperada de penalización**:

$$R(A) = \sum_i P(i) \left[ \pi_i(\infty) - \pi_i(T(i, A)) \right]$$

y T(i, A) es el instante en que algún nodo de A detecta el escenario i.

### Funciones objetivo estudiadas

- **DL (*Detection Likelihood*)**: fracción de cascadas detectadas.
- **DT (*Detection Time*)**: tiempo desde el inicio del brote hasta su detección.
- **PA (*Population Affected*)**: número de nodos (blogs o personas) afectados antes de la detección.

Las tres cumplen R(∅) = 0, son no decrecientes y son **submodulares** (Teorema 1):

$$R(A \cup \{s\}) - R(A) \geq R(B \cup \{s\}) - R(B) \quad \forall A \subseteq B \subseteq V$$

Como la submodularidad se conserva en combinaciones lineales no negativas, también se pueden optimizar varios objetivos a la vez (escalarización → soluciones Pareto-óptimas).

### Garantías del voraz

- **Coste unitario**: por Nemhauser et al. (1978), el voraz obtiene al menos **(1 − 1/e) ≈ 63%** del óptimo.
- **Costes no uniformes**: el voraz que maximiza la razón beneficio/coste puede ser arbitrariamente malo. **CEF** (*Cost-Effective Forward selection*) ejecuta dos voraces, uno con la regla de coste unitario y otro con la de beneficio/coste, y se queda con el mejor. Así garantiza **½(1 − 1/e)** con O(B|V|) evaluaciones, frente a las Θ(B|V|⁴) del algoritmo de Sviridenko, que alcanza (1 − 1/e).

### La clave: evaluación perezosa (*lazy forward*)

El voraz simple necesita unas k·|V| evaluaciones de R. La idea de CELF es que, por la submodularidad, **la ganancia marginal δₛ de un nodo solo puede disminuir** a medida que crece A. Por tanto, una ganancia calculada en una iteración anterior es una **cota superior** de la actual.

Procedimiento:
1. Mantener los nodos en una **cola de prioridad** ordenada por su última ganancia marginal conocida.
2. En cada iteración, marcar todas las ganancias como "no actualizadas".
3. Sacar el primer nodo: si su ganancia ya está actualizada en esta iteración, añadirlo a A; si no, recalcularla y reinsertarlo.
4. Como la ganancia recalculada no suele bajar mucho, el primer nodo suele seguir en cabeza → se añade **sin reevaluar el resto de nodos**.

CELF = LazyForward con regla de coste unitario + LazyForward con regla de beneficio/coste, devolviendo la mejor de las dos soluciones.

### Implementación eficiente

Los brotes son **dispersos**: cada uno solo lo detectan unos pocos nodos. Los autores representan R con un **índice invertido** (escenarios detectados por cada nodo), lo que reduce los datos de 3,5 GB a 50 MB en los blogs y de 152 GB a 16 GB en la red de agua, de modo que caben en memoria principal.

---

## Resultados experimentales

### Caso 1: blogosfera
45.000 blogs, 10,5 M de posts y 17.589 cascadas de al menos 10 nodos (datos de 2006).

| Resultado | Valor |
|---|---|
| Distancia al óptimo (cota *online*, 100 blogs, PA) | ≤ 13,8% |
| Distancia al óptimo (todas las funciones objetivo) | 5–15% |
| CELF vs. mejor heurística (coste unitario) | ~45% mejor |
| CELF vs. mejor heurística (coste = nº de posts) | ~41% mejor |
| Tiempo para elegir 100 blogs | voraz 4,5 h vs. **CELF 23 s (~700×)** |

- Con coste unitario, CELF elige blogs grandes y políticos (instapundit.com…). Con coste = nº de posts elige blogs **"resumidores"** pequeños, que logran el mismo PA leyendo 1.500 posts en lugar de 10.710.
- Las heurísticas (nº de posts, enlaces entrantes/salientes, aleatorio) funcionan mal. Las mejores son las basadas en enlaces entrantes y salientes.
- **Sobreajuste**: optimizando con el primer semestre y evaluando en el segundo, CELF elige blogs pequeños que generalizan mal. Restringirlo a blogs con al menos un post diario lo corrige.

### Caso 2: redes de distribución de agua
Desafío BWSN (*Battle of Water Sensor Networks*) con 129 y 12.527 nodos, más una red metropolitana real de 21.000 nodos. 3,6 M de escenarios de contaminación simulados con EPANET (un mes en un clúster de ~40 máquinas).

- CELF supera a la mejor heurística (población, caudal, diámetro, grado, aleatorio) en un **45%**.
- Optimizando PA, los sensores se concentran en zonas densamente pobladas. Optimizando DL, se reparten uniformemente.
- CELF es unas **10 veces más rápido** que el voraz con 10 sensores.

---

## Relación con Influence Maximization

El **Teorema 5** demuestra que el *Triggering Model* de [[kempe_kleinberg_tardos_2003|Kempe et al. (2003)]], que generaliza el [[Independent Cascade Model]] y el [[Linear Threshold Model]], es un **caso particular** del problema de detección de brotes. Si se invierten los arcos del grafo, el objetivo PA coincide con la función de influencia σ(·). Por eso CELF se aplica directamente al voraz de maximización de influencia, y así se ha usado en toda la literatura posterior.

---

## Relevancia para el TFM

- CELF es la **primera familia de mejoras del voraz** que se revisa en el capítulo de literatura de la memoria: conserva el esquema voraz y reduce el número de estimaciones de σ(S) sin perder la garantía (1 − 1/e).
- Sirve como **método de referencia** frente al que se comparan otros enfoques. Güney (2019), por ejemplo, compara sus soluciones exactas con las de CELF e IMM en subredes de arXiv.
- Es el antecedente directo de [[CELF++]] (Goyal et al., 2011) y de la evaluación con muestreo aleatorio de Mirzasoleiman et al. (2015).
- La idea de las **cotas *online*** sirve para evaluar la calidad de cualquier solución heurística cuando el óptimo no se puede calcular, como ocurre con las metaheurísticas o los métodos basados en comunidades.
- Muestra empíricamente lo mismo que Kempe et al.: las **heurísticas de centralidad fallan** porque los nodos cercanos o similares son redundantes entre sí. Esto conecta con la hipótesis del TFM sobre explotar la estructura de la red.

---

## Limitaciones del paper

- La aceleración de 700× es la del **mejor caso** (blogs, 100 nodos). En la red de agua es solo de unas 10×, y el voraz sigue necesitando muchas evaluaciones en la primera iteración (todas las de |V|).
- No modela la difusión: toma las cascadas **como entrada** (observadas o simuladas), así que en maximización de influencia cada evaluación de σ sigue exigiendo simulaciones [[Monte Carlo Simulation|Monte Carlo]] costosas.
- Con costes no uniformes, la garantía baja a ½(1 − 1/e), aunque las cotas *online* indican que en la práctica las soluciones están mucho más cerca del óptimo.
- Riesgo de **sobreajuste** a los escenarios históricos cuando se eligen nodos pequeños.

---

## Conceptos clave que aparecen

- [[Submodular Function]]
- [[Greedy Hill-Climbing]]
- [[CELF]]
- [[NP-Hard]]
- [[Monte Carlo Simulation]]
- [[Independent Cascade Model]]
- [[Linear Threshold Model]]
- [[Degree Centrality Heuristic]]

---

## Ver también

- [[kempe_kleinberg_tardos_2003]] — el voraz que CELF acelera
- [[goyal_2011_celf_plus]] — CELF++, mejora posterior
- [[CELF]] — nota conceptual del algoritmo
- [[banerjee_2020_survey_influence_maximization]] — sitúa CELF dentro de la taxonomía de algoritmos


---
tags:
	#TFM #InfluenceMaximization #Articulo #Submodularidad #Optimizacion
