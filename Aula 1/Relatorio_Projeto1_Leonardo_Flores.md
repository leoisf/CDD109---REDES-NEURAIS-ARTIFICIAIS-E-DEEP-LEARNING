# Universidade Federal de Ouro Preto
**Instituto de Ciências Exatas e Aplicadas – ICEA**  
**CDD109 – Redes Neurais Artificiais e Deep Learning**  
**Professora:** Profa. Dra. Sarah Negreiros de Carvalho Leite  
**Atividade:** Projeto 1 – Analisando Vinhos  
**Grupo 5:** Eduardo Alexandre Sobreira e Leonardo Isaac Silva Flores  

---

### 1. Base de dados Wine (Scikit-Learn)
Carregou-se a base de dados Wine por meio da função `datasets.load_wine()` da biblioteca Scikit-Learn. O conjunto reúne análises físico-químicas de vinhos produzidos na mesma região da Itália, provenientes de três cultivares distintos.  
A base de dados é completa e não apresenta valores ausentes (NaN). Trata-se de 13 características químicas contínuas mensuradas em laboratório (como teor alcoólico, flavonoides e prolina) destinadas à identificação de cada tipo de cultivo.

---

### 2. Dimensão da matriz de dados e do vetor de rótulos
A inspeção das estruturas de dados revelou as seguintes dimensões:
* **Matriz de atributos (X):** dimensão `(178, 13)`, representando 178 amostras e 13 variáveis físico-químicas por amostra.
* **Vetor de rótulos (Y):** dimensão `(178,)`, correspondente às classes de cultivares (0, 1 e 2).
* **Características químicas:** `alcohol`, `malic_acid`, `ash`, `alcalinity_of_ash`, `magnesium`, `total_phenols`, `flavanoids`, `nonflavanoid_phenols`, `proanthocyanins`, `color_intensity`, `hue`, `od280/od315_of_diluted_wines` e `proline`.

Cada linha da matriz X expressa o vetor de características de uma garrafa de vinho, enquanto o vetor Y identifica a qual cultivo pertence. Trata-se de um problema supervisionado de classificação multiclasse.

---

### 3. Contagem de amostras por classe
A contagem de instâncias para cada classe foi obtida via indexação lógica no NumPy (`sum(Y == classe)`):
* **Classe 0:** 59 amostras (33,15%)
* **Classe 1:** 71 amostras (39,89%)
* **Classe 2:** 48 amostras (26,97%)
* **Total:** 178 amostras

Observa-se que as três classes apresentam distribuição bem balanceada no conjunto, variando de 48 a 71 instâncias. Não há classe em situação de minoria extrema ou dominância excessiva, o que favorece o treinamento de modelos de classificação e confere à acurácia representatividade como métrica de validação.

---

### 4. Estatísticas separadas por classe de vinho
A matriz X foi particionada nos intervalos contíguos de cada cultivar (`x_vinho1 = X[0:59]`, `x_vinho2 = X[59:130]`, `x_vinho3 = X[130:178]`). Em seguida, foram calculados os valores de máximo, mínimo, média e desvio padrão para cada uma das 13 variáveis (`axis=0`). Destacam-se as seguintes médias representativas:
* **Teor Alcoólico:** Classe 0 = 13,74% | Classe 1 = 12,28% | Classe 2 = 13,15%
* **Flavanoids:** Classe 0 = 2,98 | Classe 1 = 2,08 | Classe 2 = 0,78
* **Intensidade de Cor:** Classe 0 = 5,53 | Classe 1 = 3,09 | Classe 2 = 7,40
* **Proline:** Classe 0 = 1115,71 mg/L | Classe 1 = 519,51 mg/L | Classe 2 = 629,90 mg/L

As médias evidenciam nítida diferenciação entre os cultivares: o vinho da Classe 0 apresenta teor alcoólico superior e concentração substancialmente maior de Proline (1115,71 contra 519,51 e 629,90). Já a Classe 2 possui a maior intensidade de cor (7,40) e o menor índice de flavonoides (0,78). Essas discrepâncias indicam que os atributos químicos possuem expressivo potencial de discriminação entre os grupos.

---

### 5. Gráfico de dispersão: Flavanoids vs. Proline
Gráfico de dispersão relacionando as variáveis Flavanoids (coluna 6, eixo horizontal) e Proline (coluna 12, eixo vertical) para cada classe (Verde = Classe 0, Vermelho = Classe 1, Azul = Classe 2):

A projeção no plano bidimensional já proporciona notável separação espacial entre os três cultivares:
* **Classe 0 (verde):** situa-se na porção superior do gráfico, caracterizada por elevados valores de Proline e Flavanoids;
* **Classe 1 (vermelho):** ocupa a região inferior direita, combinando baixa concentração de Proline com teores médios a altos de Flavanoids;
* **Classe 2 (azul):** concentra-se na região inferior esquerda, destacando-se pelos baixos níveis de Flavanoids e Proline moderada.

Constata-se reduzidíssima sobreposição entre as amostras, demonstrando que essas duas características sozinhas já resolvem grande parte da separabilidade entre as classes.

---

### 6. Médias das classes e Distâncias Euclidianas
Coordenadas dos centróides médios no espaço bidimensional (Flavanoids, Proline) para cada classe:
* **Centróide Classe 0:** [2,98; 1115,71]
* **Centróide Classe 1:** [2,08; 519,51]
* **Centróide Classe 2:** [0,78; 629,90]

Distâncias Euclidianas calculadas entre os pontos médios no espaço bidimensional:
* **Distância entre Classe 0 e Classe 1:** 596,21
* **Distância entre Classe 0 e Classe 2:** 485,82
* **Distância entre Classe 1 e Classe 2:** 110,40

A análise dos resultados evidencia dois fatores analíticos centrais:
1. *Proximidade relativa entre classes:* As classes 1 e 2 encontram-se substancialmente mais próximas entre si no plano euclidiano (distância de 110,40) em comparação ao afastamento de ambas em relação à classe 0 (485,82 e 596,21).
2. *Efeito da disparidade de escala:* Como a variável Proline varia na casa de centenas a milhares (500 a 1100 mg/L) e Flavanoids restringe-se a valores entre 0 e 3, a magnitude da Proline domina a quase totalidade do cálculo da distância euclidiana. Esse fenômeno demonstra de forma empírica a necessidade de normalização prévia dos dados (como `StandardScaler` ou `MinMaxScaler`) no pipeline de Redes Neurais, prevenindo que atributos com ordens de grandeza elevadas ofusquem variáveis igualmente informativas de menor amplitude.

---

### 7. Conclusão
A atividade prática proporcionou a consolidação de rotinas essenciais de computação científica em Python, incluindo fatiamento matricial com NumPy e visualização com Matplotlib. A base Wine mostrou-se consistente e com elevado grau de separabilidade. O experimento de distâncias euclidianas evidenciou o impacto decisivo da escala dos atributos sobre métricas geométricas, ratificando a relevância da padronização e normalização como etapas mandatórias no treinamento de redes neurais.
