# Roteiro de Gravação de Vídeo — Apresentação Oral do Projeto Final
**Disciplina:** CDD109 – Redes Neurais Artificiais e Deep Learning (UFOP / ICEA)  
**Professora:** Profa. Dra. Sarah Negreiros de Carvalho Leite  
**Grupo 5:** Leonardo Isaac Silva Flores, Eduardo Alexandre Sobreira e Guilherme Passos Weidig  
**Duração Alvo:** **12 minutos** *(dentro da janela obrigatória de 10 a 15 minutos)*  
**Material de Apoio:** `Grupo5 - Apresentacao Projeto Final - CDD109.pptx` (13 slides)

---

## Divisão de Falas e Cronograma (3 Integrantes)

| Bloco | Slides | Apresentador | Tempo Estimado | Conteúdo Principal |
| :--- | :---: | :--- | :---: | :--- |
| **Bloco 1** | Slides 1 a 4 | **Leonardo Flores** | **00:00 – 04:00 (4 min)** | Abertura, problema em Ouro Preto, base real IBGE 2022 + PlanificaSUS e limpeza dos dados |
| **Bloco 2** | Slides 5 a 8 | **Eduardo Sobreira** | **04:00 – 08:00 (4 min)** | EDA (outliers, correlações, desbalanceamento), arquitetura MLP em Keras e experimentos |
| **Bloco 3** | Slides 9 a 13 | **Guilherme Weidig** | **08:00 – 12:00 (4 min)** | Resultados no teste e em Ouro Preto, dimensionamento de PSFs, dificuldades, limitações e encerramento |

---

## Orientações Rápidas Antes de Gravar
- **Ritmo:** Fale de forma natural, como em uma apresentação em sala (cerca de 130 palavras por minuto); não leia correndo.
- **Tela:** Compartilhe os slides em tela cheia (`F5` no PowerPoint) e use o ponteiro do mouse para destacar números e gráficos indicados em *[Ação visual]*.
- **Transição:** Ao encerrar seu bloco, passe a palavra pelo nome ao colega seguinte para manter fluidez no vídeo.

---

## BLOCO 1 — LEONARDO ISAAC SILVA FLORES (00:00 – 04:00)

### Slide 1 — Capa e Apresentação do Grupo *(00:00 – 00:35 | 35s)*
*[Ação visual: Slide 1 em tela cheia.]*  
> "Olá, professora Sarah, olá a todos. Nós somos o Grupo 5 da disciplina de Redes Neurais Artificiais e Deep Learning, composto por mim, Leonardo Flores, pelo Eduardo Sobreira e pelo Guilherme Weidig. Hoje vamos apresentar nosso projeto final, que aplica uma rede neural MLP para classificar a vulnerabilidade social de setores censitários com base na Escala de Coelho-Savassi do PlanificaSUS, visando apoiar o dimensionamento das equipes de Saúde da Família em Ouro Preto."

### Slide 2 — Problema, Motivação e Objetivos *(00:35 – 01:40 | 1min05s)*
*[Ação visual: Apontar os três cartões coloridos de capacidade 4.000 / 3.200 / 2.400.]*  
> "A motivação do trabalho vem diretamente da Política Nacional de Atenção Básica do SUS e dá continuidade à minha monografia sobre alocação de equipes de PSF em Ouro Preto. Pela PNAB, uma equipe não deve atender o mesmo número de pessoas em toda a cidade: áreas de baixo risco, classificadas como R1, comportam até 4.000 habitantes por equipe; áreas de médio risco, R2, até 3.200; e áreas de alto risco, R3, devem ser limitadas a no máximo 2.400 habitantes, pois exigem visitas e cuidados muito mais intensivos.  
> Na prática, porém, as fichas domiciliares dos Agentes Comunitários frequentemente ficam defasadas, o que obriga muitos estudos a usar dados simulados. Nosso objetivo aqui foi treinar uma rede MLP capaz de estimar esse estrato de vulnerabilidade — R1, R2 ou R3 — usando exclusivamente indicadores públicos do Censo 2022 do IBGE, e aplicar o modelo às cegas para dimensionar a demanda real de PSFs em Ouro Preto."

### Slide 3 — Base de Dados Real (IBGE 2022 + PlanificaSUS) *(01:40 – 02:50 | 1min10s)*
*[Ação visual: Destacar os 4 KPIs no topo e depois o quadro das 8 variáveis à esquerda.]*  
> "Para não trabalhar com dados fictícios, baixamos diretamente do FTP oficial do IBGE sete blocos dos Agregados por Setores Censitários do Censo 2022: Básico, Rendimento do Responsável, Domicílio partes 1 e 2, Alfabetização, Demografia e Parentesco. Os cinco municípios-polo da nossa proposta — Ouro Preto, Mariana, Itabirito, Congonhas e Conselheiro Lafaiete — somavam 817 setores. Para dar mais volume estatístico ao treinamento mantendo a coesão regional, incluímos integralmente as duas Regiões Geográficas Imediatas correspondentes, abrangendo 27 municípios e 1.427 setores brutos.  
> Como entrada da rede, construímos 8 variáveis contínuas: renda per capita estimada, percentuais sem água de rede, sem esgoto adequado e sem coleta de lixo, taxa de analfabetismo acima de 15 anos, razão de dependência demográfica, chefia feminina monomarental e média de moradores por domicílio. Já o rótulo alvo R1, R2 e R3 foi construído a partir dos pesos oficiais dos sentinelas da Escala de Coelho-Savassi sobre variáveis detalhadas do próprio Censo, como superlotação acima de seis moradores, falta de banheiro, rendimento mediano e idosos acima de 70 anos."

### Slide 4 — Limpeza, Pré-processamento e Adequações *(02:50 – 04:00 | 1min10s)*
*[Ação visual: Destacar o bloco de limpeza à esquerda e o pipeline sem data leakage à direita.]*  
> "Na limpeza da base, tivemos um achado importante no Censo 2022: o IBGE omite setores com menos de cinco domicílios permanentes — descartamos 31 setores não residenciais ou suprimidos, ficando com 1.396 setores válidos, sendo 196 em Ouro Preto. Além disso, células individuais marcadas com 'X' representam exatamente 1 ou 2 ocorrências, já que o zero aparece como zero e o menor número exibido é 3. Como esses 'X' se concentram em áreas rurais, imputá-los pela mediana municipal distorceria o perfil rural; por isso, substituímos essas células pelo ponto médio 1,5.  
> Por fim, dividimos a base de forma estratificada em 70% treino, 15% validação e 15% teste, ajustando a winsorização de 1% a 99% e o RobustScaler estritamente no treino para evitar qualquer vazamento de dados. Agora passo a palavra para o Eduardo apresentar a análise exploratória e a modelagem da rede neural."

---

## BLOCO 2 — EDUARDO ALEXANDRE SOBREIRA (04:00 – 08:00)

### Slide 5 — Análise Exploratória: Distribuições e Outliers *(04:00 – 04:50 | 50s)*
*[Ação visual: Apontar os boxplots de renda per capita e falta de coleta de lixo.]*  
> "Obrigado, Leonardo. Na análise exploratória dos 1.396 setores, os boxplots confirmaram exatamente a presença de assimetrias e outliers que esperávamos. O caso mais extremo é a renda per capita, que tem mediana de R$ 780,21, mas chega a mais de R$ 45 mil em condomínios de altíssimo padrão, gerando uma assimetria de 30,03. Também observamos cerca de 19% de outliers na falta de coleta de lixo e 6,4% no analfabetismo acima de 15 anos. Isso reforçou a necessidade de usar winsorização e o RobustScaler antes de alimentar a rede neural."

### Slide 6 — Correlações e Desbalanceamento de Classes *(04:50 – 05:50 | 1min00s)*
*[Ação visual: Apontar a última coluna do heatmap à esquerda e o gráfico de barras à direita.]*  
> "No mapa de calor à esquerda, vemos que as variáveis com maior correlação positiva com o escore de vulnerabilidade são a falta de esgotamento adequado, com r igual a 0,73, o analfabetismo com 0,71, a falta de rede de água com 0,67 e a falta de coleta de lixo com 0,61.  
> Já no gráfico à direita, confirmamos o desbalanceamento natural da base: a classe intermediária R2 concentra 44,8% dos setores na base completa e 57,7% em Ouro Preto, enquanto a classe crítica R3 representa apenas 23,7% no geral e 15,8% em Ouro Preto. Ou seja, se treinássemos sem tratamento de desbalanceamento, a rede tenderia a ignorar justamente as áreas mais vulneráveis."

### Slide 7 — Arquitetura da Rede Neural MLP e Justificativa *(05:50 – 06:55 | 1min05s)*
*[Ação visual: Percorrer os quatro blocos azuis/vinho da arquitetura da esquerda para a direita.]*  
> "Como lidamos com dados tabulares contínuos com interações não lineares entre saneamento, renda e demografia, a arquitetura mais indicada da disciplina é a MLP — Perceptron Multicamadas — implementada em Keras e TensorFlow. Nossa estrutura base recebe os 8 indicadores normalizados, passa por duas camadas densas ocultas de 64 e 32 neurônios com ativação ReLU, cada uma acompanhada de BatchNormalization e Dropout de 0,20 para estabilizar o treino e evitar sobreajuste, e termina em uma camada Softmax de 3 neurônios para as classes R1, R2 e R3.  
> Compilamos com otimizador Adam, perda categorical cross-entropy e callbacks de EarlyStopping e ReduceLROnPlateau. Como critério principal de avaliação, priorizamos o Macro F1-Score e o Recall da classe crítica R3."

### Slide 8 — Experimentos Comparativos e Curvas de Treinamento *(06:55 – 08:00 | 1min05s)*
*[Ação visual: Destacar a linha azul da MLP-D na tabela e apontar a linha tracejada da época 16 nas curvas.]*  
> "Na etapa de ajuste de hiperparâmetros, comparamos quatro arquiteturas MLP contra dois baselines — um Dummy majoritário e uma Regressão Logística. Como mostra a tabela, a MLP simples de uma camada teve Recall em R3 de apenas 78%. Já a rede mais profunda, de três camadas e mais de 12 mil parâmetros, perdeu desempenho na validação por excesso de capacidade para o tamanho da base.  
> A configuração vencedora entre as redes neurais foi a MLP-D — nossa arquitetura proposta de 64 e 32 neurônios combinada com balanceamento SMOTE aplicado apenas no treino — alcançando 80,8% de Macro F1 e o maior Recall em R3 na validação, de 88%. Nas curvas de perda e acurácia abaixo, vemos que o EarlyStopping parou na época 16 no ponto de menor erro de validação, sem sinal de overfitting. Passo agora ao Guilherme para apresentar os resultados finais no teste e a aplicação prática em Ouro Preto."

---

## BLOCO 3 — GUILHERME PASSOS WEIDIG (08:00 – 12:00)

### Slide 9 — Resultados Finais: Teste Cego e Validação Espacial *(08:00 – 09:10 | 1min10s)*
*[Ação visual: Apontar os 4 KPIs no topo e destacar os zeros nas diagonais opostas das duas matrizes de confusão.]*  
> "Obrigado, Eduardo. Avaliando a MLP vencedora no conjunto de teste cego de 210 setores via model.evaluate, alcançamos 83,81% de acurácia, 84,11% de Macro F1-Score e 88% de Recall na classe crítica R3 — identificando 44 dos 50 setores de alto risco. O ponto mais relevante está na matriz de confusão do centro: tivemos zero erros extremos entre R1 e R3. Todos os erros ficaram restritos a faixas vizinhas. Em contraste, a Regressão Logística chegou a cometer um erro grave no teste classificando um setor de alto risco R3 como baixo risco R1.  
> Além disso, fizemos um teste ainda mais rigoroso: treinamos a rede apenas nos outros 26 municípios e aplicamos às cegas nos 196 setores de Ouro Preto. Mesmo em um município inédito, a MLP manteve 84,18% de acurácia, 83,12% de Macro F1 e novamente zero erros extremos entre R1 e R3."

### Slide 10 — Aplicação Prática: Dimensionamento dos PSFs em Ouro Preto *(09:10 – 10:10 | 1min00s)*
*[Ação visual: Apontar Santa Rita de Ouro Preto e Santo Antônio do Salto à esquerda, e as barras 19 vs. 23 equipes à direita.]*  
> "Aplicando os limites da PNAB sobre as predições cegas da rede para os 74.671 habitantes válidos de Ouro Preto, vemos o impacto prático direto na gestão pública. Pelo cálculo populacional fixo de 4.000 pessoas por equipe, seriam necessárias 19 equipes. Quando ponderamos pela vulnerabilidade predita pela MLP, a demanda real sobe para 23 equipes — um acréscimo de quase 20%, ou quatro equipes adicionais.  
> No gráfico por distrito à esquerda, o resultado faz total sentido geográfico: enquanto a sede de Ouro Preto e Cachoeira do Campo concentram setores de baixo e médio risco, distritos rurais como Santa Rita de Ouro Preto — com 12 de 16 setores em R3 — e Santo Antônio do Salto concentram o risco máximo e precisam de prioridade assistencial."

### Slide 11 — Dificuldades Encontradas e Soluções *(10:10 – 10:55 | 45s)*
*[Ação visual: Percorrer rapidamente os 4 blocos do slide.]*  
> "Durante o projeto, enfrentamos quatro dificuldades principais: primeiro, o sigilo 'X' do IBGE em setores rurais, resolvido com imputação pelo ponto médio 1,5 após auditoria da regra oficial; segundo, a ausência da variável de cômodos no Universo 2022, contornada usando a variável oficial V0005 e expandindo para as duas RGIs; terceiro, outliers extremos de renda, tratados com winsorização e RobustScaler apenas no treino; e quarto, o desbalanceamento da classe R3, superado ao combinar a arquitetura compacta 64-32 com SMOTE no treino."

### Slide 12 e Slide 13 — Análise Crítica, Limitações, Trabalhos Futuros e Encerramento *(10:55 – 12:00 | 1min05s)*
*[Ação visual: Slide 12 durante a análise crítica; avançar para Slide 13 nos últimos 15 segundos.]*  
> "Fazendo uma análise crítica honesta, a solução resolve bem o problema de triagem territorial e mostra que, em bases tabulares de cerca de 1.400 amostras, redes mais enxutas generalizam melhor do que arquiteturas muito profundas. Entretanto, reconhecemos uma limitação importante: como usamos apenas dados censitários agregados, o modelo não enxerga sentinelas clínicos individuais da Ficha A, como pacientes acamados, hipertensos ou diabéticos, além de médias por setor poderem suavizar bolsões internos de pobreza.  
> Como trabalhos futuros, propomos integrar a rede aos microdados anonimizados do e-SUS municipal, conectar diretamente essas predições ao modelo de otimização p-medianas da monografia para definir os locais ótimos das sedes de PSF e aplicar explicabilidade com SHAP por distrito.  
> *[Avançar para Slide 13]* Com isso encerramos nossa apresentação. Em nome do Grupo 5 — Leonardo, Eduardo e eu, Guilherme — agradecemos muito pela atenção, professora!"
