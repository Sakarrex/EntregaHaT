[[]]La **computación de alto rendimiento (HPC)** hoy está en una etapa de convergencia entre supercomputación tradicional, IA, nube y hardware heterogéneo. Los sistemas exaescala ya existen, pero el reto central ya no es solo alcanzar más FLOPS: es lograr aplicaciones reales que escalen de forma eficiente, sostenible, segura y reproducible.[[arxiv](https://arxiv.org/abs/2203.02544)][[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)][[top500](https://www.top500.org/lists/top500/2026/11/highs/)]

## Estado actual

El HPC se basa en miles o millones de núcleos, interconexiones de baja latencia, almacenamiento paralelo y software especializado para resolver problemas científicos e industriales a gran escala: simulación climática, dinámica molecular, biología computacional, física de materiales, ingeniería y, cada vez más, entrenamiento e inferencia de IA.[[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)][[arxiv](https://arxiv.org/html/2506.19019v1)]

La arquitectura dominante es **heterogénea**: CPUs de propósito general combinadas con GPUs y aceleradores. Esto aumenta el rendimiento, pero obliga a reescribir, adaptar y optimizar los códigos para explotar adecuadamente cada tipo de procesador.[[arxiv](https://arxiv.org/abs/2203.02544)][[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)]

En la lista TOP500 de noviembre de 2026, **El Capitan** ocupa el segundo lugar con 1,809 exaflops en HPL, **Frontier** el tercero con 1,353 exaflops y **Aurora** el cuarto con 1,012 exaflops; los tres son sistemas estadounidenses basados en aceleradores.[[top500](https://www.top500.org/lists/top500/list/2026/11/)][[top500](https://www.top500.org/news/top500-leadership-holds-steady-new-system-turnover-falls-historic-low/)]

|Sistema|Institución|Rendimiento HPL|Arquitectura destacada|
|---|---|---|---|
|El Capitan|Lawrence Livermore National Laboratory|1,809 exaflops|AMD EPYC + AMD Instinct MI300A [[top500](https://www.top500.org/lists/top500/list/2026/11/)]|
|Frontier|Oak Ridge National Laboratory|1,353 exaflops|CPU + GPU, arquitectura HPE Cray [[top500](https://www.top500.org/news/top500-leadership-holds-steady-new-system-turnover-falls-historic-low/)]|
|Aurora|Argonne National Laboratory|1,012 exaflops|Intel Xeon Max + Intel Data Center GPU Max [[top500](https://top500.org/lists/top500/2026/11/)]|

## Problemáticas actuales

- **Escalabilidad y paralelización:** escribir programas que aprovechen cientos de miles de procesadores sigue siendo difícil; la comunicación, sincronización y balanceo de carga pueden limitar el rendimiento.[[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)][[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]
- **Eficiencia energética:** el consumo eléctrico, el calor y el enfriamiento son restricciones críticas; por eso la eficiencia por watt —medida, por ejemplo, en Green500— es tan importante como el rendimiento bruto.[[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)][[arxiv](https://arxiv.org/html/2605.24569v1)][[hpcwire](https://www.hpcwire.com/off-the-wire/hpe-accounts-for-10-of-the-top-15-systems-on-the-november-top500/)]
- **Resiliencia:** a gran escala, fallos de hardware, errores de memoria y interrupciones son frecuentes; los sistemas necesitan checkpoints, recuperación de fallos y tolerancia a fallos sin degradar demasiado el desempeño.[[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]
- **Complejidad del software:** el ecosistema debe coordinar compiladores, librerías, ejecutores, MPI, almacenamiento paralelo, contenedores, planificadores y herramientas de monitoreo. La programación paralela eficiente sigue siendo una barrera para muchos investigadores.[[arxiv](https://arxiv.org/abs/2203.02544)][[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)]
- **Memoria y movimiento de datos:** en muchos códigos, mover datos entre memoria, CPU, GPU y red cuesta más tiempo y energía que realizar las operaciones mismas. Esto hace que los algoritmos conscientes de la localidad de datos sean esenciales.[[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)][[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]
- **HPC en la nube:** la nube ofrece elasticidad, pero la virtualización, la seguridad, el aislamiento, la gestión de recursos y la variabilidad de rendimiento siguen siendo limitaciones para cargas HPC exigentes.[[scielo](https://scielo.pt/pdf/rist/n49/1646-9895-rist-49-131.pdf)][[scielo](https://www.scielo.pt/scielo.php?script=sci_abstract&pid=S1646-98952023000100131&lng=es&nrm=.pf&tlng=es)]
- **Convergencia con IA:** las cargas de IA han cambiado el diseño de centros de datos hacia clústeres densos en GPUs; esto amplía la brecha entre la infraestructura orientada a IA y la HPC científica tradicional.[[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)][[arxiv](https://arxiv.org/html/2506.19019v1)]
- **Acceso y equidad:** los sistemas líderes son costosos y concentrados en grandes laboratorios nacionales; universidades y grupos pequeños requieren modelos federados, uso compartido de GPUs y financiamiento sostenible.[[arxiv](https://arxiv.org/html/2506.19019v1)]

## Papers y autores clave

### “Reinventing High Performance Computing: Challenges and Opportunities”

- **Autores:** Daniel A. Reed, Dennis Gannon y Jack Dongarra.
- **Publicación:** arXiv, 2022.[[arxiv](https://arxiv.org/abs/2203.02544)]
- **Aporte:** sostiene que el HPC debe rediseñarse mediante _co-design_ integral de hardware y software, empaquetado avanzado, prototipado a gran escala y colaboración con la industria de nube y semiconductores.[[arxiv](https://arxiv.org/abs/2203.02544)]
- **Relevancia:** es una referencia muy citada para entender por qué el futuro del HPC depende de aceleradores personalizados, IA y ecosistemas de nube, no solo de supercomputadoras convencionales.[[arxiv](https://arxiv.org/abs/2203.02544)]

### “High-performance computing at a crossroads”

- **Autores:** Ewa Deelman, Jack Dongarra, Bruce Hendrickson, Amanda Randles, Daniel Reed, Edward Seidel y Katherine Yelick.
- **Publicación:** _Science_, febrero de 2025.[[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)][[aiichironakano.github](https://aiichironakano.github.io/cs653/Deelman-HPCcrossroads-Science25.pdf)]
- **Aporte:** analiza la encrucijada del HPC frente a la IA, la ciencia intensiva en datos y los cambios en la infraestructura de cómputo.[[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)]
- **Relevancia:** reúne a varias de las voces más influyentes del área y plantea la necesidad de repensar la relación entre HPC, IA y ciencia.[[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)][[aiichironakano.github](https://aiichironakano.github.io/cs653/Deelman-HPCcrossroads-Science25.pdf)]

### “A survey of high-performance computing scaling challenges”

- **Autores:** Al Geist y Daniel A. Reed.
- **Publicación:** _International Journal of High Performance Computing Applications_, 2017.[[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]
- **Aporte:** revisa los problemas de escala hacia sistemas trans-petaescala: confiabilidad, resiliencia, energía, optimización y complejidad del software.[[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]
- **Relevancia:** aunque anterior a la era exaescala masiva, sigue siendo útil porque anticipa problemas que persisten en los sistemas actuales.[[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]

### “Challenges in High-Performance Computing”

- **Publicación:** _Journal of the Brazilian Computer Society_, 2023.[[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)]
- **Aporte:** identifica como principales demandantes de HPC a Big Data, IA, ciencia de datos, química, física y biología; examina arquitecturas heterogéneas, chips de IA, procesadores cuánticos, HPC en nube, paralelización, energía y resiliencia.[[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)]
- **Relevancia:** es una buena revisión moderna y accesible para estructurar una investigación sobre desafíos del HPC.[[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)]

### “Tendencias y Desafíos de la Computación de Alto Rendimiento en la Nube”

- **Autores:** Ezra F. Parra-González, Uziel Jaramillo-Ávila, Pablo Salazar-Linares y Carlos A. Lara-Álvarez.
- **Publicación:** _RISTI_, 2023.[[scielo](https://scielo.pt/pdf/rist/n49/1646-9895-rist-49-131.pdf)][[scielo](https://www.scielo.pt/scielo.php?script=sci_abstract&pid=S1646-98952023000100131&lng=es&nrm=.pf&tlng=es)]
- **Aporte:** clasifica tendencias de HPC en nube: virtualización, desempeño, gestión de recursos, dominio de aplicación e impactos económicos.[[scielo](https://scielo.pt/pdf/rist/n49/1646-9895-rist-49-131.pdf)][[scielo](https://www.scielo.pt/scielo.php?script=sci_abstract&pid=S1646-98952023000100131&lng=es&nrm=.pf&tlng=es)]
- **Relevancia:** útil si tu enfoque es HPC como servicio, cloud HPC o despliegue de simulaciones en infraestructura alquilada.[[scielo](https://scielo.pt/pdf/rist/n49/1646-9895-rist-49-131.pdf)]

## Autores destacados

- **Jack Dongarra:** figura central del HPC; contribuyó a LINPACK, BLAS, LAPACK, ScaLAPACK, MPI, PAPI, HPCG y TOP500. Su trabajo es fundamental para el álgebra lineal de alto rendimiento y la evaluación de supercomputadoras.[[en.wikipedia](https://en.wikipedia.org/wiki/Jack_Dongarra)][[netlib](https://netlib.org/utk/people/jack/papers.html)]
- **Daniel A. Reed:** investigador y líder en políticas y arquitectura de sistemas de cómputo; coautor de trabajos clave sobre los desafíos de escalabilidad y el rediseño del HPC.[[arxiv](https://arxiv.org/abs/2203.02544)][[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]
- **Ewa Deelman:** especialista en flujos de trabajo científicos, sistemas distribuidos y computación científica a gran escala; coautora del artículo de _Science_ sobre la encrucijada del HPC.[[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)][[aiichironakano.github](https://aiichironakano.github.io/cs653/Deelman-HPCcrossroads-Science25.pdf)]
- **Katherine Yelick:** reconocida por sus aportes en lenguajes paralelos, modelos de programación y sistemas de alto rendimiento; también coautora del artículo de _Science_.[[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)][[aiichironakano.github](https://aiichironakano.github.io/cs653/Deelman-HPCcrossroads-Science25.pdf)]
- **Amanda Randles:** trabaja en simulación computacional, biomecánica y HPC aplicado a problemas biomédicos; coautora del mismo artículo de referencia.[[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)][[aiichironakano.github](https://aiichironakano.github.io/cs653/Deelman-HPCcrossroads-Science25.pdf)]
- **Al Geist:** experto en sistemas distribuidos, tolerancia a fallos y escalabilidad; coautor de una de las revisiones clásicas sobre retos de escalado en HPC.[[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]

## Benchmarks y métricas

El indicador clásico es **HPL (LINPACK)**, que mide resolución densa de sistemas lineales y se usa para ordenar la TOP500. Sin embargo, **HPCG** mide un patrón más cercano a aplicaciones reales —gradiente conjugado con matrices dispersas— y suele reportar un desempeño mucho menor que HPL.[[top500](https://top500.org/lists/hpcg/list/2026/11/)][[science.osti](https://science.osti.gov/-/media/ascr/ascac/pdf/meetings/20140331/Dongarra.pdf)]

Por ejemplo, El Capitan alcanza 1,809 exaflops en HPL, pero 17,406 en la métrica HPCG correspondiente, lo que ilustra la diferencia entre rendimiento de laboratorio y rendimiento en aplicaciones científicas típicas.[[top500](https://www.top500.org/lists/top500/list/2026/11/)][[top500](https://top500.org/lists/hpcg/list/2026/11/)]

## Líneas de investigación recomendadas

Si estás preparando un estado del arte, estas son líneas especialmente actuales:

- **IA para HPC:** uso de aprendizaje automático para optimizar códigos, predecir fallos, ajustar recursos y mejorar la operación de supercomputadoras.[[arxiv](https://arxiv.org/html/2602.00014)][[arxiv](https://arxiv.org/html/2505.02738v1)]
- **HPC sostenible:** reducción energética mediante planificación de tareas, consolidación de cargas, escalado dinámico de voltaje, refrigeración eficiente y medición precisa.[[arxiv](https://arxiv.org/html/2605.24569v1)]
- **HPC en la nube y federación:** ejecución distribuida de simulaciones, uso compartido de GPUs y modelos de costo compartido.[[arxiv](https://arxiv.org/html/2506.19019v1)][[scielo](https://scielo.pt/pdf/rist/n49/1646-9895-rist-49-131.pdf)]
- **Co-diseño hardware-software:** desarrollo conjunto de algoritmos, lenguajes, librerías, redes y aceleradores para cargas científicas e de IA.[[arxiv](https://arxiv.org/abs/2203.02544)][[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)]
- **Resiliencia y confiabilidad:** tolerancia a fallos, checkpoints eficientes, corrección de errores y recuperación automática.[[dl.acm](https://dl.acm.org/doi/abs/10.1177/1094342015597083)]
- **Computación cuántica como complemento:** integración futura de procesadores cuánticos con HPC clásico para problemas específicos, no como reemplazo general del HPC.[[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)]

Para una tesis, revisión o proyecto, te convendría centrar el estado del arte en **tres ejes**: arquitecturas heterogéneas y exaescala; energía y resiliencia; y convergencia HPC-IA-nube. Esa estructura cubre tanto los avances técnicos como los problemas abiertos más relevantes.[[arxiv](https://arxiv.org/abs/2203.02544)][[pubmed.ncbi.nlm.nih](https://pubmed.ncbi.nlm.nih.gov/39977490/)][[journals-sol.sbc.org](https://journals-sol.sbc.org.br/index.php/jbcs/article/view/2219)]

---
Sí. Para focalizar una búsqueda bibliográfica te conviene usar **descriptores generales + descriptores de problema + descriptores tecnológicos**, combinándolos con operadores booleanos. La literatura reciente agrupa el HPC con computación en nube, IA, sostenibilidad, GPU, paralelización y flujos de trabajo científicos.[[mdpi](https://www.mdpi.com/journal/computers/special_issues/1wh28m977h)][[link.springer](https://link.springer.com/chapter/10.1007/978-3-031-97589-9_3)][[link.springer](https://link.springer.com/article/10.1007/s11227-025-07685-x)]

## Descriptores generales

Úsalos como términos base en inglés, porque recuperan más resultados en Scopus, Web of Science, IEEE Xplore y ACM Digital Library:

- `"high performance computing" OR HPC`
- `"supercomputing" OR "supercomputer"`
- `"parallel computing" OR "parallel programming"`
- `"distributed computing"`
- `"exascale computing" OR exascale`
- `"scientific computing"`
- `"cluster computing"`
- `"accelerated computing"`
- `"GPU computing" OR "graphics processing unit"`
- `"high performance data analytics"`

La combinación de _high-performance computing_, _cloud computing_, _scientific computing_ y _sparse matrix-vector multiplication_ aparece entre las palabras clave más frecuentes en estudios de mapeo científico del HPC.[[link.springer](https://link.springer.com/chapter/10.1007/978-3-031-97589-9_3)]

## Descriptores por eje temático

| Eje                         | Descriptores sugeridos                                                                                                                                                                                                                                                                                                 |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Arquitectura y hardware     | `GPU computing`, `heterogeneous computing`, `hardware acceleration`, `many-core architecture`, `multi-core computing`, `accelerator architecture`, `memory hierarchy`, `interconnect`, `InfiniBand`, `NVLink` [[mdpi](https://www.mdpi.com/journal/computers/special_issues/1wh28m977h)]                               |
| Software y programación     | `parallel programming`, `MPI`, `OpenMP`, `CUDA`, `SYCL`, `Kokkos`, `task-based programming`, `code optimization`, `performance portability`, `domain-specific language` [[mdpi](https://www.mdpi.com/journal/computers/special_issues/1wh28m977h)]                                                                     |
| Escalabilidad y rendimiento | `scalability`, `performance optimization`, `workload management`, `load balancing`, `parallel efficiency`, `strong scaling`, `weak scaling`, `performance modeling` [[mdpi](https://www.mdpi.com/journal/computers/special_issues/1wh28m977h)]                                                                         |
| Energía y sostenibilidad    | `energy efficiency`, `energy-aware computing`, `green computing`, `power capping`, `energy-aware scheduling`, `carbon footprint`, `sustainable computing`, `power management`, `data center energy consumption` [[arxiv](https://arxiv.org/html/2605.24569)][[dl.acm](https://dl.acm.org/doi/10.1145/3731599.3767560)] |
| Resiliencia y confiabilidad | `fault tolerance`, `resilience`, `checkpointing`, `failure prediction`, `error correction`, `reliability`, `availability`                                                                                                                                                                                              |
| Almacenamiento y datos      | `parallel file system`, `high-performance storage`, `I/O optimization`, `data-intensive computing`, `scientific workflow`, `data management`, `data movement` [[dl.acm](https://dl.acm.org/doi/10.1145/3718350.3718351)]                                                                                               |
| HPC en la nube              | `cloud-based HPC`, `HPC cloud`, `HPC as a service`, `containerization`, `Kubernetes`, `serverless HPC`, `virtualization`, `multi-cloud`, `edge computing` [[link.springer](https://link.springer.com/article/10.1007/s11227-025-07685-x)][[arxiv](https://arxiv.org/html/2601.09334v1)]                                |
| HPC e IA                    | `AI-HPC systems`, `AI for HPC`, `HPC for AI`, `machine learning for HPC`, `large language models`, `LLM for HPC`, `AI-assisted programming`, `parallel code generation`, `AI-driven workflow` [[ar5iv.labs.arxiv](https://ar5iv.labs.arxiv.org/html/2608.26110)][[arxiv](https://arxiv.org/html/2406.14315v2)]         |
| Aplicaciones científicas    | `computational fluid dynamics`, `molecular dynamics`, `climate modeling`, `weather forecasting`, `genomics`, `materials science`, `digital twin`, `scientific simulation`                                                                                                                                              |

## Consultas listas para usar

### Estado del arte general

```
("high performance computing" OR HPC)
AND ("state of the art" OR survey OR review)
AND ("challenges" OR "trends" OR "future directions")
```

### Exaescala y arquitecturas heterogéneas

```
(exascale OR "exascale computing")
AND ("heterogeneous computing" OR "GPU computing" OR "hardware acceleration")
AND ("scalability" OR "performance optimization")
```

### Eficiencia energética

```
("high performance computing" OR HPC)
AND ("energy efficiency" OR "energy-aware computing" OR "green computing")
AND ("power capping" OR "job scheduling" OR "carbon footprint")
```

Los términos más recurrentes en esta línea son _energy efficiency_, _energy consumption_, _sustainability_, _carbon footprint_, _cloud computing_, _green computing_, _energy-aware scheduling_, _data centers_ y _power management_.[[arxiv](https://arxiv.org/html/2605.24569)]

### HPC en la nube

```
("cloud-based HPC" OR "HPC cloud" OR "HPC as a service")
AND ("performance" OR "portability" OR "security" OR "scalability")
AND ("review" OR "systematic literature review")
```

Esta consulta está alineada con una revisión sistemática reciente que identifica como brechas la optimización autónoma del rendimiento, la privacidad y las arquitecturas HPC sostenibles.[[link.springer](https://link.springer.com/article/10.1007/s11227-025-07685-x)]

### IA aplicada al HPC

```
("AI for HPC" OR "AI-HPC" OR "machine learning for HPC")
AND ("performance optimization" OR "job scheduling" OR "fault prediction")
```

### IA para programación paralela

```
("large language models" OR LLM)
AND ("high performance computing" OR "parallel programming")
AND ("code generation" OR "AI-assisted programming")
```

En esta área, conviene buscar tanto las siglas como las formas completas —por ejemplo, `LLM` y `large language models`, `HPC` y `high performance computing`— porque las combinaciones con términos expandidos suelen recuperar más resultados.[[ar5iv.labs.arxiv](https://ar5iv.labs.arxiv.org/html/2608.26110)]

## Cómo acotar la búsqueda

1. **Elige un solo eje principal**: por ejemplo, “eficiencia energética en HPC” o “HPC en la nube”.
2. **Agrega un segundo eje limitante**: por ejemplo, “planificación de tareas”, “GPU”, “contenedores” o “aprendizaje automático”.
3. **Filtra por tipo de documento**: `review`, `survey`, `systematic literature review`, `conference paper` o `journal article`.
4. **Filtra por fecha**: usa 2020–2026 para tendencias actuales; conserva 2015–2026 si necesitas cubrir la transición hacia exaescala.
5. **Filtra por fuentes**: IEEE Xplore, ACM Digital Library, Springer, Elsevier, arXiv y actas de SC, ISC, Euro-Par, IPDPS, HPDC y PPoPP.

## Ejemplo de foco recomendable

Si quieres un tema concreto y con suficiente literatura, propondría:

```
"energy-aware scheduling" AND "high performance computing"
AND ("GPU" OR "heterogeneous computing") AND "artificial intelligence"
```

Este foco conecta tres problemáticas actuales: crecimiento de cargas de IA, dependencia de GPUs y necesidad de reducir consumo energético en centros de datos.[[dl.acm](https://dl.acm.org/doi/10.1145/3731599.3767560)][[arxiv](https://arxiv.org/html/2506.19019v1)]

Para una revisión más amplia, una buena ecuación inicial sería:

```
("high performance computing" OR HPC OR supercomputing)
AND ("energy efficiency" OR "cloud computing" OR "artificial intelligence")
AND ("challenges" OR "trends" OR "survey" OR "review")
AND (2020 OR 2021 OR 2022 OR 2023 OR 2024 OR 2025 OR 2026)
```

La combinación de HPC, nube, IA, sostenibilidad y eficiencia energética está bien respaldada por la literatura reciente y permite construir un estado del arte actualizado sin perder profundidad.[[mdpi](https://www.mdpi.com/journal/computers/special_issues/1wh28m977h)][[link.springer](https://link.springer.com/article/10.1007/s11227-025-07685-x)][[arxiv](https://arxiv.org/html/2605.24569)][[arxiv](https://arxiv.org/html/2406.14315v2)]