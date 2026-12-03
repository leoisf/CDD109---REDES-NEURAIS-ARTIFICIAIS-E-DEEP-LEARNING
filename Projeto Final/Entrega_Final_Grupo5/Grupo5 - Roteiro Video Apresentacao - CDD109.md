# Roteiro de Gravação de Vídeo — Apresentação Oral do Projeto Final
**Disciplina:** CDD109 – Redes Neurais Artificiais e Deep Learning (UFOP / ICEA)  
**Professora:** Profa. Dra. Sarah Negreiros de Carvalho Leite  
**Grupo 5:** Leonardo Isaac Silva Flores, Eduardo Alexandre Sobreira e Guilherme Passos Weidig  
**Duração Alvo:** **9min40s (limite rigoroso: máximo 10 minutos)**  
**Slides de Apoio:** `Grupo5 - Apresentacao Projeto Final - CDD109.pptx` (13 slides — fluxo ETL → EDA → Pré-processamento → MLP)

---

## 1. Cronograma e Divisão de Falas (Máximo 10 minutos)

| Bloco | Slides | Apresentador | Janela de Tempo | Duração | Foco Principal |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **Bloco 1** | Slides 1 a 5 | **Leonardo Flores** | **00:00 – 03:10** | **3min10s** | Abertura, motivação, extração Censo 2022 (ETL), proxy territorial e Análise Exploratória (EDA) |
| **Bloco 2** | Slides 6 a 8 | **Eduardo Sobreira** | **03:10 – 06:30** | **3min20s** | Transformação/pré-processamento, explicação detalhada da MLP-C e das 4 variações, validação e curvas |
| **Bloco 3** | Slides 9 a 13 | **Guilherme Weidig** | **06:30 – 09:40** | **3min10s** | Teste estratificado, validação espacial independente (Ouro Preto), equipes PSF, dificuldades e fechamento |

---

## 2. Glossário Rápido de Siglas (Inglês / Português) — Referência para a Fala

| Sigla | Significado em Inglês | Significado em Português |
| :--- | :--- | :--- |
| **IA / AI** | *Artificial Intelligence* | Inteligência Artificial |
| **ETL** | *Extract, Transform, Load* | Extração, Transformação e Carga de dados |
| **EDA** | *Exploratory Data Analysis* | Análise Exploratória de Dados |
| **MLP** | *Multi-Layer Perceptron* | Perceptron Multicamadas (rede neural densa) |
| **ReLU** | *Rectified Linear Unit* | Unidade Linear Retificada (função de ativação) |
| **BN** | *Batch Normalization* | Normalização em Lote (estabiliza o treino) |
| **CW** | *Class Weight* | Peso de Classe (penaliza mais erros em classes minoritárias) |
| **L2** | *L2 Regularization (Weight Decay)* | Regularização L2 (penalização quadrática dos pesos) |
| **SMOTE** | *Synthetic Minority Over-sampling Technique* | Sobreamostragem Sintética da Classe Minoritária |
| **Adam** | *Adaptive Moment Estimation* | Otimizador de Estimativa de Momento Adaptativo |
| **LR** | *Learning Rate* | Taxa de Aprendizado |
| **IQR** | *Interquartile Range* | Intervalo Interquartil (critério de detecção de outliers) |
| **Macro F1** | *Macro-averaged F1-Score* | Média Macro do F1-Score (peso igual para R1, R2 e R3) |
| **Recall** | *Recall / Sensitivity* | Revocação ou Sensibilidade (taxa de acerto nos casos críticos) |
| **SHAP** | *SHapley Additive exPlanations* | Explicações Aditivas de Shapley (interpretabilidade local) |
| **UFOP / ICEA** | — | Universidade Federal de Ouro Preto / Instituto de Ciências Exatas e Aplicadas |
| **IBGE / RGI / DPPO** | — | Instituto Brasileiro de Geografia e Estatística / Região Geográfica Imediata / Domicílio Particular Permanente Ocupado |
| **SUS / PSF / PNAB / ACS** | — | Sistema Único de Saúde / Programa Saúde da Família / Política Nacional de Atenção Básica / Agente Comunitário de Saúde |

---

## BLOCO 1 — LEONARDO ISAAC SILVA FLORES (00:00 – 03:10 | 3min10s)

### Slide 1 — Capa *(00:00 – 00:20 | 20s)*
*[Ação visual: Slide 1 em tela cheia, destacando as logos da UFOP e do ICEA.]*  
*[Ponto-chave: Apresentar o grupo, a instituição e o objetivo central.]*  
> "Olá, professora Sarah. Somos o Grupo 5 de CDD109, na UFOP — Universidade Federal de Ouro Preto — campus ICEA — Instituto de Ciências Exatas e Aplicadas: Leonardo Flores, Eduardo Sobreira e Guilherme Weidig. Aplicamos redes MLP — Multi-Layer Perceptron, ou Perceptron Multicamadas — no Censo 2022 para classificar vulnerabilidade social e estimar equipes de saúde em Ouro Preto."

### Slide 2 — Problema, Motivação e Objetivos *(00:20 – 01:05 | 45s)*
*[Ação visual: Percorrer os 3 cartões no topo e apontar os blocos R1, R2 e R3.]*  
*[Ponto-chave: Origem na monografia, faixa oficial da Portaria 2.436/2017 e caráter exploratório.]*  
> "A motivação vem de uma monografia sobre alocação de equipes do PSF — Programa Saúde da Família — em Ouro Preto. No SUS — Sistema Único de Saúde — a Portaria 2.436/2017 da PNAB — Política Nacional de Atenção Básica — indica de 2.000 a 3.500 pessoas por equipe conforme a vulnerabilidade, sem tabela fixa por classe. Como as fichas clínicas de Coelho-Savassi dos ACS — Agentes Comunitários de Saúde — não são públicas, construímos um proxy territorial com dados abertos, comparamos quatro MLPs e estimamos dois cenários exploratórios: 4.000/3.200/2.400 (Cenário 1) e 3.500/2.750/2.000 (Cenário 2)."

### Slide 3 — Extração e Base de Dados Real *(01:05 – 02:00 | 55s)*
*[Ação visual: Destacar os 4 KPIs no topo, o mapa dos 27 municípios à esquerda e a régua de escore à direita.]*  
*[Ponto-chave: Etapa de Extração do ETL, 8 variáveis de entrada e regra fixa do alvo sem vazamento.]*  
> "No fluxo de ETL — Extract, Transform, Load, ou Extração, Transformação e Carga — extraímos sete blocos do Censo 2022 do IBGE — Instituto Brasileiro de Geografia e Estatística. Expandimos os cinco polos iniciais (817 setores) para os 27 municípios das duas RGIs — Regiões Geográficas Imediatas — de Santa Bárbara-Ouro Preto e Conselheiro Lafaiete: 1.427 setores brutos, 1.396 válidos e 196 em Ouro Preto.  
> Usamos oito entradas contínuas, com V0005 (moradores por domicílio) como proxy de adensamento, pois o Censo 2022 não divulga cômodos. O escore proxy usa constantes fixas a priori pela regra min(12; 3 + 0,9 vezes a soma ponderada), com cortes em 6,5 e 8,5 para R1, R2 e R3."

### Slide 4 — Análise Exploratória (EDA): Distribuições e Outliers *(02:00 – 02:35 | 35s)*
*[Ação visual: Apontar os boxplots de renda per capita e falta de coleta de lixo.]*  
*[Ponto-chave: Diagnóstico estatístico de outliers que justifica a transformação posterior.]*  
> "Antes da transformação, conduzimos a EDA — Exploratory Data Analysis, Análise Exploratória de Dados — nos 1.396 setores. Os boxplots revelam outliers fortes pelo IQR — Interquartile Range, Intervalo Interquartil: renda per capita com mediana de R$ 780,21, máximo de R$ 45.726,52 e assimetria de 30,03, além de 19,05% de outliers em coleta de lixo e 6,38% em analfabetismo."

### Slide 5 — Análise Exploratória (EDA): Correlações e Classes *(02:35 – 03:10 | 35s)*
*[Ação visual: Apontar a última coluna do heatmap e as barras de base global vs. Ouro Preto.]*  
*[Ponto-chave: Indicadores mais correlacionados ao proxy e desbalanceamento de classes.]*  
> "Na correlação de Pearson à esquerda, destacam-se falta de esgoto (r = 0,78), analfabetismo 15+ (0,72) e falta de água (0,72). À direita, vemos o desbalanceamento: R2 concentra 45,8% no geral e 60,2% em Ouro Preto, enquanto R3 soma 24,0% e 16,8%, respectivamente. Passo a palavra ao Eduardo."

---

## BLOCO 2 — EDUARDO ALEXANDRE SOBREIRA (03:10 – 06:30 | 3min20s)

### Slide 6 — Limpeza, Pré-processamento e Transformação (ETL) *(03:10 – 03:55 | 45s)*
*[Ação visual: Percorrer o funil de 5 etapas e os dois cartões.]*  
*[Ponto-chave: Conectar o pré-processamento à EDA e reforçar zero vazamento de dados.]*  
> "Obrigado, Leonardo. Guiados pela EDA, estruturamos a transformação sem data leakage — vazamento de dados. Descartamos 31 setores com menos de cinco DPPO — Domicílios Particulares Permanentes Ocupados — restando 1.396 válidos. No sigilo 'X' do IBGE (1 ou 2 ocorrências, comum em áreas rurais), imputamos 1,5 em 5.777 células. Depois, dividimos estratificadamente em 70% treino (976), 15% validação (210) e 15% teste (210), ajustando winsorização (1%–99%) e RobustScaler apenas no treino."

### Slide 7 — Arquitetura MLP-C (128-64-32 + L2) e Variações Avaliadas *(03:55 – 05:25 | 1min30s)*
*[Ação visual: Percorrer o diagrama da rede (8 → 128 → 64 → 32 → 3) e os três cartões inferiores.]*  
*[Ponto-chave: BLOCO MAIS IMPORTANTE — explicar em detalhe a MLP-C (128-64-32 + L2) e cada variação (MLP-A, B, C e D).]*  
> "Para dados tabulares numéricos, comparamos quatro arquiteturas MLP em Keras e TensorFlow usando apenas técnicas vistas na disciplina:  
> A MLP-A (Simples 32) é a base enxuta: uma camada oculta de 32 neurônios (387 parâmetros), Dropout de 0,20 e sem pesos de classe.  
> A MLP-B (64-32 + CW) sobe para duas camadas ocultas de 64 e 32 neurônios (3.139 parâmetros), adicionando BN — Batch Normalization, Normalização em Lote — e CW — Class Weight, peso de classe balanceado — para reforçar o aprendizado em R3.  
> A MLP-C (128-64-32 + L2), no diagrama acima, aprofunda para três camadas densas (128, 64 e 32 neurônios; 12.483 parâmetros) com ativação ReLU — Rectified Linear Unit, Unidade Linear Retificada —, Batch Normalization, Dropout de 0,25, pesos de classe e regularização L2 de 1e-4 — penalização quadrática dos pesos contra overfitting, ou sobreajuste — terminando em 3 neurônios Softmax para R1, R2 e R3.  
> A MLP-D (64-32 + SMOTE) mantém a estrutura 64-32, trocando pesos de classe por SMOTE — Synthetic Minority Over-sampling Technique, Sobreamostragem Sintética de Minorias — só no treino. Todas usaram otimizador Adam — Adaptive Moment Estimation — com LR, Learning Rate ou taxa de aprendizado, de 8e-4 na MLP-C, entropia cruzada categórica e parada antecipada, EarlyStopping, com paciência 20."

### Slide 8 — Comparação das Arquiteturas MLP e Curvas de Treinamento *(05:25 – 06:30 | 1min05s)*
*[Ação visual: Destacar a linha rosé da MLP-C na tabela e a linha vertical da época 23 nos gráficos.]*  
*[Ponto-chave: Mostrar por que a MLP-C venceu (Macro F1 + maior Recall R3) e distinguir melhor época (23) de parada (43).]*  
> "Na tabela de validação (210 setores), priorizamos duas métricas: Macro F1-Score — média harmônica de precisão e revocação com peso igual entre R1, R2 e R3 — e Recall — revocação ou sensibilidade — na classe crítica R3.  
> MLP-A (84,95% F1), MLP-B (83,39%) e MLP-D com SMOTE (83,85%) empataram em 82,00% de Recall R3. Já a MLP-C alcançou 84,29% de acurácia, 84,56% de Macro F1 e o maior Recall em R3 (86,00%), sendo escolhida. Nas curvas abaixo, a melhor perda ocorreu na época 23 (pesos restaurados) e o EarlyStopping encerrou na época 43 após 20 épocas sem melhora. Passo ao Guilherme."

---

## BLOCO 3 — GUILHERME PASSOS WEIDIG (06:30 – 09:40 | 3min10s)

### Slide 9 — Resultados no Teste e Validação Espacial Independente *(06:30 – 07:35 | 1min05s)*
*[Ação visual: Apontar os 4 KPIs no topo e os zeros nos cantos das duas matrizes de confusão.]*  
*[Ponto-chave: Distinguir teste estratificado (MLP-C) da validação espacial independente em Ouro Preto (MLP-B) e frisar zero erros R1 ↔ R3.]*  
> "Obrigado, Eduardo. No teste estratificado (210 setores), via model.evaluate, a MLP-C obteve perda de 0,3327, acurácia de 86,19%, Macro F1 de 86,75% e Recall de 96,08% em R3 (49 de 51 setores críticos), com zero erros extremos entre R1 e R3.  
> Na validação espacial independente para Ouro Preto, dividimos os 1.200 setores dos outros 26 municípios em 1.020 de treino e 180 de validação e selecionamos novamente entre as quatro MLPs sem usar Ouro Preto. A vencedora externa foi a MLP-B (64-32 + CW), que nos 196 setores de Ouro Preto alcançou 79,08% de acurácia, 77,90% de Macro F1, 75,76% de Recall R3 e novamente zero trocas entre R1 e R3."

### Slide 10 — Estimativa Exploratória por Setores em Ouro Preto *(07:35 – 08:25 | 50s)*
*[Ação visual: Apontar Santa Rita de Ouro Preto no mapa e depois as quatro barras de equipes.]*  
*[Ponto-chave: Impacto nos dois cenários e identificação dos distritos rurais críticos.]*  
> "Sem a malha aberta das 60 microáreas e dos ACS, realizamos uma estimativa exploratória nos 196 setores válidos de Ouro Preto (74.671 habitantes). No Cenário 1 (4.000/3.200/2.400), a necessidade sobe de 19 para 23 equipes (+19,3%). No Cenário 2 — dentro da faixa de 2.000 a 3.500 da Portaria 2.436/2017 — sobe de 22 para 26 equipes (+21,2%). No mapa, Santa Rita de Ouro Preto (12/16 em R3) e Santo Antônio do Salto (3/4) são os distritos mais críticos."

### Slide 11 — Dificuldades Encontradas e Soluções *(08:25 – 08:55 | 30s)*
*[Ação visual: Percorrer rapidamente os 4 cartões.]*  
*[Ponto-chave: Resumir os 4 obstáculos reais do Censo 2022 e suas soluções.]*  
> "Contornamos quatro desafios práticos: imputação por 1,5 para o sigilo 'X'; ampliação para as duas RGIs e uso de V0005 como proxy; eliminação de vazamento com constantes fixas no alvo e seleção externa; e controle de outliers e desbalanceamento com winsorização, RobustScaler, pesos de classe e regularização."

### Slides 12 e 13 — Análise Crítica, Limitações, Trabalhos Futuros e Encerramento *(08:55 – 09:40 | 45s)*
*[Ação visual: Slide 12 nas limitações e roadmap; avançar ao Slide 13 nos últimos 10 segundos.]*  
*[Ponto-chave: Transparência metodológica e continuidade no TCC.]*  
> "Na análise crítica, destacamos que os resultados medem concordância com o proxy censitário — não validação clínica da Escala de Coelho-Savassi, pois o Censo não traz dados individuais como acamados, hipertensos ou diabéticos —, V0005 não mede moradores por cômodo e a estimativa em Ouro Preto é exploratória.  
> Como trabalhos futuros para o TCC — Trabalho de Conclusão de Curso — planejamos validar a rede com dados anonimizados do e-SUS APS — Atenção Primária à Saúde —, usar a malha real das microáreas, acoplar à otimização por p-medianas e aplicar SHAP — SHapley Additive exPlanations — para explicabilidade local.  
> *[Avançar para Slide 13]* Em nome do Grupo 5, obrigado!"
