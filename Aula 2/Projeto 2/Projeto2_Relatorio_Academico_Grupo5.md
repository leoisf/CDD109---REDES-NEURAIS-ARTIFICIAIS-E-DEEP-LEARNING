# Universidade Federal de Ouro Preto
**Instituto de Ciências Exatas e Aplicadas – ICEA**  
**CDD109 – Redes Neurais Artificiais e Deep Learning**  
**Professora:** Profa. Dra. Sarah Negreiros de Carvalho Leite  
**Atividade:** Projeto 2 – Identificação de Cédulas Falsas  

**Grupo 5:** Eduardo Alexandre Sobreira e Leonardo Isaac Silva Flores.  

---

### 1. Base de dados Banknote Authentication
Carregamos a base de dados Banknote Authentication disponibilizada no repositório da UCI (ID 267) utilizando a biblioteca `ucimlrepo`. A base contém características numéricas extraídas de imagens de cédulas através da Transformada Wavelet para classificação binária entre cédulas autênticas e falsificadas.  

O conjunto possui 1.372 amostras e 4 variáveis preditoras contínuas, sem dados faltantes (NaN):
* **Matriz de atributos (X):** dimensão `(1372, 4)` – 1.372 cédulas e 4 medidas estatísticas por cédula.
* **Vetor de rótulos (Y):** dimensão `(1372,)` – classe 0 (cédula autêntica) e classe 1 (cédula falsa).
* **Características:** Variância (X1), Assimetria (X2), Curtose (X3) e Entropia (X4).

---

### 2. Análise exploratória dos dados

#### Contagem de amostras por classe:
* **Classe 0 (Autêntica):** 762 amostras (55,54%)
* **Classe 1 (Falsa):** 610 amostras (44,46%)
* **Total:** 1.372 amostras

As classes não são perfeitamente balanceadas: há uma leve maioria de cédulas autênticas (cerca de 55,5% contra 44,5%), com 152 amostras a mais na classe 0. Embora essa diferença seja moderada, ela pode influenciar o limiar de decisão do Perceptron em favor da classe majoritária.

#### Média e desvio padrão de cada variável por classe:

| Variável | Média (Classe 0) | Desvio (Classe 0) | Média (Classe 1) | Desvio (Classe 1) |
| :--- | :---: | :---: | :---: | :---: |
| **Variância (X1)** | +2,2711 | 2,0180 | -1,8684 | 1,8794 |
| **Assimetria (X2)** | +4,2577 | 5,1353 | -0,9936 | 5,4734 |
| **Curtose (X3)** | +0,7967 | 3,2085 | +2,2484 | 5,4290 |
| **Entropia (X4)** | -1,1477 | 2,1236 | -1,2466 | 2,0707 |

Podemos notar diferenças claras entre as classes: a Classe 0 tem média de Variância positiva (+2,27), enquanto a Classe 1 tem média negativa (-1,87). Na Assimetria ocorre algo parecido (+4,26 na classe 0 contra -0,99 na classe 1). Essas variáveis mostram boa capacidade para distinguir as cédulas.

#### Correlação de Pearson entre cada variável de X e o rótulo Y:

| Variável | Coeficiente $r$ | $p$-valor | Observação |
| :--- | :---: | :---: | :--- |
| **X1 (Variância)** | **-0,7248** | $5,7410 \times 10^{-224}$ | Forte correlação negativa com a classe |
| **X2 (Assimetria)** | **-0,4447** | $1,3721 \times 10^{-67}$ | Correlação moderada negativa |
| **X3 (Curtose)** | **+0,1559** | $6,4655 \times 10^{-9}$ | Correlação fraca positiva |
| **X4 (Entropia)** | **-0,0234** | $3,8597 \times 10^{-1}$ | Correlação praticamente nula ($p > 0,05$) |

A Variância (X1) é a variável com maior correlação linear com a classe ($r = -0,7248$), seguida pela Assimetria ($r = -0,4447$). A Entropia (X4) teve correlação muito baixa (-0,0234) com $p$-valor de 0,386, indicando pouca relação linear direta com o rótulo.

#### Gráfico de dispersão entre as duas variáveis mais relevantes:
Com base na correlação e nas médias, escolhemos a **Variância (X1)** e a **Assimetria (X2)** para o gráfico de dispersão:

No gráfico, vemos que apenas com essas duas variáveis as classes já ficam quase separadas: a Classe 0 (verde) concentra-se à direita e no topo, enquanto a Classe 1 (laranja) fica à esquerda. A pequena região de sobreposição no centro mostra que usar as 4 dimensões será importante para alcançar alta acurácia.

#### Ordem de grandeza das variáveis e normalização:
As quatro variáveis têm amplitudes diferentes: a Assimetria varia em torno de 26 unidades (-13,7 a +12,9), enquanto a Entropia varia em 11 (-8,5 a +2,4). No Perceptron, a regra de atualização dos pesos $\Delta w = \eta (y - \hat{y}) x$ multiplica diretamente o valor da entrada $x$. Se não normalizarmos, as variáveis de maior valor numérico vão dominar o ajuste dos pesos. Por isso, aplicamos a padronização com `StandardScaler` (média 0 e desvio 1) após separar os dados de treino e teste.

---

### 3. Implementação do Perceptron e Experimentos
Separamos aleatoriamente 80% das amostras para treinamento (1.097 cédulas) e 20% para teste e validação (275 cédulas). Implementamos o Perceptron clássico com função de ativação degrau, bias e atualização de pesos a cada erro. Em seguida, realizamos os experimentos solicitados no roteiro.

#### 3.1 Impacto da inicialização dos pesos na acurácia:
Testamos o modelo variando a forma de inicializar o vetor de pesos $w$ e o bias $b$ (com taxa $\eta = 0,01$ e 100 épocas):

| Inicialização dos Pesos | Acurácia no Teste | Épocas | Erros no Treino |
| :--- | :---: | :---: | :---: |
| **Zeros ($w = 0, b = 0$)** | 98,55% | 100 | 18 |
| **Pequenos Aleatórios $[-0,01; +0,01]$** | 98,18% | 100 | 13 |
| **Grandes Aleatórios $[-10,0; +10,0]$** | 99,64% | 100 | 11 |
| **Pesos Desfavoráveis Extremos ($[+50, -50, +50, -50], b = -50$)** | 98,55% | 100 | 13 |

Como os dados estão normalizados e são quase linearmente separáveis, o Perceptron convergiu bem em todos os casos, ficando sempre entre 98,18% e 99,64% de acurácia. Mesmo quando inicializamos com pesos desfavoráveis extremos (+50 e -50), o modelo conseguiu corrigir a orientação do hiperplano e alcançar 98,55%.

#### 3.2 Impacto da taxa de aprendizado ($\eta$) na acurácia:
Testamos valores de taxa de aprendizado em casos extremos:

| Taxa de Aprendizado ($\eta$) | Acurácia no Teste | Épocas | Erros no Treino |
| :--- | :---: | :---: | :---: |
| **Taxa Excessivamente Baixa ($\eta = 0,00001$)** | 99,64% | 100 | 11 |
| **Taxa Pequena ($\eta = 0,001$)** | 98,18% | 100 | 15 |
| **Taxa Moderada Padrão ($\eta = 0,01$)** | 98,18% | 100 | 13 |
| **Taxa Alta ($\eta = 0,1$)** | 98,55% | 100 | 17 |
| **Taxa Excessivamente Alta ($\eta = 5,0$)** | 98,55% | 100 | 18 |

No Perceptron com função degrau, quando partimos de pesos zerados ou pequenos, a taxa $\eta$ atua como uma escala sobre o vetor de pesos. Em todos os valores testados (de 0,00001 a 5,0) a acurácia no teste se manteve acima de 98%. Uma taxa intermediária como $\eta = 0,01$ é a mais recomendada na prática para manter o ajuste suave e estável.

#### 3.3 Configuração de melhor desempenho e avaliação:
Adotamos como configuração base: **$\eta = 0,01$, 100 épocas e pesos pequenos aleatórios**. Essa configuração alcançou acurácia geral de **98,18%** no conjunto de teste (275 amostras).  
A matriz de confusão obtida foi:
* Cédulas autênticas corretas: 151 | Falsos positivos (autêntica classificada como falsa): 2
* Falsos negativos (falsa classificada como autêntica): 3 | Cédulas falsas corretas: 119

O modelo errou apenas 5 cédulas no teste: precisão de 98,35% e sensibilidade (recall) de 97,54% para a classe falsa.

---

### 4. Desafio: Balanceamento com SMOTE
Como a base original tem 762 cédulas autênticas e 610 falsificadas, aplicamos a técnica SMOTE (*Synthetic Minority Over-sampling Technique*) para gerar amostras sintéticas da classe minoritária. A base ficou com 762 amostras em cada classe (total de 1.524).  
Separamos novamente 80% para treino e 20% para teste e retreinamos o Perceptron:

| Métrica | Sem SMOTE (Original) | Com SMOTE (Balanceado) | Resultado Prático |
| :--- | :---: | :---: | :--- |
| **Total de Amostras** | 1.372 | 1.524 | Classes equalizadas em 762 cada |
| **Acurácia Geral** | 98,18% | **98,36%** | Leve melhora no acerto geral |
| **Falsos Negativos (Falsas que passaram)** | 3 cédulas | **0 cédulas** | **Zero cédulas falsas aceitas como autênticas!** |
| **Sensibilidade / Recall (Classe 1)** | 97,54% | **100,00%** | **Taxa máxima de 100% de detecção de falsificações** |
| **Precisão (Classe 1)** | 98,35% | 96,82% | Boa precisão mantida |

O grande ganho do SMOTE foi no recall da classe 1 (cédulas falsas), que subiu para exatamente **100%**. Sem o SMOTE, 3 cédulas falsas foram aceitas como autênticas; com o SMOTE, nenhuma cédula falsa passou pelo classificador no teste, o que é o objetivo mais importante em segurança bancária.

---

### 5. Conclusão
O projeto permitiu praticar o algoritmo Perceptron em um problema real de classificação. A base Banknote se mostrou bem estruturada, e apenas com as variáveis de Variância e Assimetria já foi possível obter boa separabilidade. A padronização dos dados com StandardScaler foi essencial para equilibrar a escala das variáveis, e o Perceptron alcançou mais de 98% de acurácia. O uso do SMOTE foi muito eficiente, pois eliminou completamente os falsos negativos no teste, garantindo 100% de acerto na identificação das cédulas falsificadas.
