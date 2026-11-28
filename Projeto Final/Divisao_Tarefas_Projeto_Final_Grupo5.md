# DIVISÃO DE TAREFAS E CRONOGRAMA DE DESENVOLVIMENTO
**Disciplina:** CDD109 – Redes Neurais Artificiais e Deep Learning  
**Atividade:** Projeto Final – Classificação de Vulnerabilidade Social (PlanificaSUS / IBGE) para Dimensionamento de PSFs em Ouro Preto  
**Grupo 5:** Leonardo Isaac Silva Flores, Eduardo Alexandre Sobreira e Terceiro Integrante  

---

## 1. Visão Geral da Distribuição de Responsabilidades

O desenvolvimento foi estruturado em três módulos complementares, garantindo que o início do projeto — que concentra a maior carga de trabalho de coleta, mineração e análise estatística — fique sob responsabilidade do Leonardo, permitindo que a modelagem da rede neural e a validação/aplicação prática nos PSFs avancem sobre uma base sólida e higienizada.

```
┌────────────────────────────────────────────────────────────────────────┐
│ MÓDULO 1: ENGENHARIA DE DADOS & ANÁLISE EXPLORATÓRIA (Leonardo Flores) │
│ - Extração IBGE/SIDRA + Malhas + PlanificaSUS                          │
│ - Higienização, Missing Values, Outliers e EDA Estatística             │
│ - Rotulagem do Ground Truth e estruturação do Dataset tabular          │
└───────────────────────────────────┬────────────────────────────────────┘
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ MÓDULO 2: MODELAGEM DA REDE NEURAL & EXPERIMENTAÇÃO (Eduardo Sobreira) │
│ - Pipeline de Normalização (RobustScaler) e Split Estratificado        │
│ - Arquitetura Keras/TensorFlow (MLP densa, ReLU, Dropout, BatchNorm)   │
│ - Configuração do Treino, Class Weights e Curvas de Convergência       │
└───────────────────────────────────┬────────────────────────────────────┘
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ MÓDULO 3: VALIDAÇÃO, INFERÊNCIA NOS PSFS & ENTREGAS (3º Integrante)    │
│ - Otimização de Hiperparâmetros, Matriz de Confusão e Macro F1-Score   │
│ - Inferência prática nas 60 microáreas de Ouro Preto (Dimensionamento) │
│ - Redação do Relatório Final (máx. 5 págs.) e Slides da Apresentação   │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Detalhamento por Integrante

### 📌 Integrante 1: Leonardo Isaac Silva Flores
**Papel:** *Liderança de Engenharia de Dados e Análise Exploratória (Fase Inicial / Carga Pesada)*
* **Coleta e Integração de Dados:**
  * Download dos dados do Censo Demográfico do IBGE 2022 (tabelas de agregados por setores censitários via SIDRA).
  * Obtenção das malhas vetoriais de setores censitários e delimitação das microáreas de PSFs de Ouro Preto.
  * Estruturação da base com os ~1.800 setores censitários da Microrregião dos Inconfidentes e Central de MG.
* **Higienização e Pré-Processamento Inicial:**
  * Identificação e descarte de setores não residenciais ou de infraestrutura atípica (presídios, parques, áreas industriais).
  * Tratamento de valores faltantes (*missing values*) causados por sigilo estatístico do IBGE através de imputação guiada (mediana municipal).
  * Análise de assimetria e caudas longas em variáveis socioeconômicas (renda e saneamento), definindo a estratégia de *winsorização* (1% e 99%).
* **Análise Exploratória de Dados (EDA):**
  * Estatística descritiva completa (média, desvio padrão, mediana, assimetria e curtose) dos 8 atributos.
  * Análise de correlações lineares e não lineares (matriz de correlação de Pearson e Spearman).
  * Geração dos gráficos exploratórios essenciais: histogramas, distribuições de densidade (KDE), boxplots e gráficos de dispersão bivariados.
* **Rotulagem do Target (Ground Truth):**
  * Aplicação formal dos pesos e sentinelas da **Escala de Risco Familiar de Coelho-Savassi (PlanificaSUS)** sobre os indicadores do setor censitário.
  * Geração do atributo alvo com as classes ordinais `R1 – Baixo Risco`, `R2 – Médio Risco` e `R3 – Alto Risco`.
  * Entrega do arquivo de dados consolidado (`dataset_ouro_preto_censo_planificasus.csv`) pronto para treino.

---

### 📌 Integrante 2: Eduardo Alexandre Sobreira
**Papel:** *Modelagem de Redes Neurais e Treinamento*
* **Pipeline de Entrada para a Rede:**
  * Implementação da escala e normalização dos dados (`RobustScaler` / `StandardScaler`) ajustada estritamente sobre os dados de treino para evitar vazamento de dados (*data leakage*).
  * Particionamento estratificado do conjunto de dados em Treinamento, Validação e Teste (ex.: 70% treino, 15% validação e 15% teste).
  * Codificação das classes de saída (`One-Hot Encoding` / `to_categorical`).
* **Construção da Arquitetura MLP (Keras / TensorFlow):**
  * Implementação da rede Perceptron Multicamadas com camada de entrada para 8 neurônios.
  * Configuração de camadas densas ocultas com função de ativação **ReLU**.
  * Adição de camadas de **BatchNormalization** e **Dropout** (taxa de 0.2 a 0.3) para conferir estabilidade numérica e prevenir *overfitting*.
  * Camada de saída com 3 neurônios e ativação **Softmax**.
* **Treinamento e Curvas de Aprendizado:**
  * Definição da função de perda (`categorical_crossentropy`) e otimizador (`Adam`).
  * Cálculo e inclusão dos pesos de classe (`compute_class_weight`) para compensar o desbalanceamento empírico da base.
  * Treinamento com uso de *callbacks* (`EarlyStopping`, `ReduceLROnPlateau`).
  * Geração e análise dos gráficos de convergência por época (Loss de Treino vs. Validação e Acurácia de Treino vs. Validação).

---

### 📌 Integrante 3: Terceiro Integrante
**Papel:** *Otimização, Inferência Prática em Ouro Preto e Documentação*
* **Ajuste Fino de Hiperparâmetros:**
  * Teste sistemático de variações da arquitetura (comparação entre 1, 2 e 3 camadas ocultas; 32, 64 e 128 neurônios).
  * Avaliação do impacto da taxa de aprendizado (*learning rate*) e taxa de *dropout*.
* **Avaliação de Desempenho e Métricas Rigorosas:**
  * Avaliação cega da rede treinada sobre o conjunto de teste desacoplado.
  * Geração da Matriz de Confusão multiclasse e relatório de métricas por classe (Precision, Recall, F1-Score e Macro F1-Score).
  * Comparação crítica dos resultados com um classificador base (*baseline*) ou heurística ingênua.
* **Aplicação Prática e Dimensionamento dos PSFs de Ouro Preto:**
  * Execução da inferência da rede treinada sobre as **60 microáreas de Ouro Preto**.
  * Conversão da classe de risco predita (R1, R2, R3) na capacidade estipulada de atendimento por equipe de PSF (regra da PNAB: R1 $\le$ 4.000 pessoas, R2 $\le$ 3.200 pessoas, R3 $\le$ 2.400 pessoas).
  * Mapeamento/tabela resumo das equipes do município com seu respectivo perfil de vulnerabilidade.
* **Elaboração dos Entregáveis Finais:**
  * Redação do Relatório Acadêmico (máx. 5 páginas) seguindo a estrutura exigida na apostila: Introdução, Metodologia, Resultados e Conclusão.
  * Revisão da organização e comentários do código no Jupyter Notebook / Google Colab.
  * Elaboração dos slides e suporte ao roteiro da Apresentação Oral de 10 a 15 minutos.

---

## 3. Matriz de Entregas e Fases do Projeto

| Fase | Etapa | Responsável Principal | Entregável Concreto |
| :--- | :--- | :---: | :--- |
| **Fase 1** | Coleta, fusão de dados e rotulagem PlanificaSUS | **Leonardo Flores** | Script de extração e base tabular bruta consolidada |
| **Fase 1** | Limpeza de nulos, outliers e EDA completa | **Leonardo Flores** | Seção de EDA no notebook com gráficos e base final limpa |
| **Fase 2** | Particionamento estratificado e normalização | **Eduardo Sobreira** | Pipeline de pré-processamento reproduzível |
| **Fase 2** | Implementação e treino da MLP com Keras | **Eduardo Sobreira** | Modelo compilado, pesos de classe e gráficos de perda |
| **Fase 3** | Otimização de hiperparâmetros e matriz de confusão | **3º Integrante** | Tabela comparativa de modelos e métricas de teste |
| **Fase 3** | Inferência e dimensionamento dos 60 PSFs | **3º Integrante** | Tabela de capacidade e recomendação para Ouro Preto |
| **Fase 4** | Relatório técnico final (até 5 páginas) | **3º Integrante** *(revisão de todos)* | Documento `.docx` / `.pdf` completo |
| **Fase 4** | Apresentação oral (slides e ensaio de 10-15 min) | **Grupo (todos)** | Slides `.pptx` e apresentação na última aula |
