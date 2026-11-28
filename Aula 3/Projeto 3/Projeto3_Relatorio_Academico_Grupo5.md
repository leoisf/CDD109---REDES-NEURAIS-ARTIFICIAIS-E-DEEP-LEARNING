# Universidade Federal de Ouro Preto
## Instituto de Ciências Exatas e Aplicadas – ICEA
### CDD109 – Redes Neurais Artificiais e Deep Learning

**Professora:** Profa. Dra. Sarah Negreiros de Carvalho Leite  
**Atividade:** Projeto 3 – Detecção de Falhas em Placas de Aço  
**Grupo 5:** Eduardo Alexandre Sobreira e Leonardo Isaac Silva Flores  

---

## 1. Base de dados

Carregamos a base de dados `faults.csv` (Kaggle / Semeion). Ela possui 1.941 placas de aço analisadas e 34 colunas numéricas: as primeiras 27 colunas contêm medidas do defeito (tamanho, formato e luminosidade) e as 7 últimas indicam o tipo de falha em formato One-Hot. Não há valores em branco ou nulos na base.

---

## 2. Questão 1: Contagem das falhas e desbalanceamento

Contagem de amostras por tipo de falha:
- **Pastry:** 158 (8,1%)
- **Z_Scratch:** 190 (9,8%)
- **K_Scratch:** 391 (20,1%)
- **Stains:** 72 (3,7%)
- **Dirtiness:** 55 (2,8%)
- **Bumps:** 402 (20,7%)
- **Other_Faults:** 673 (34,7%)
- **Total:** 1.941 amostras

![Distribuição das Falhas](grafico_distribuicao_falhas.png)

### Nossa observação:
A base não é balanceada. A falha `Other_Faults` representa mais de um terço de todas as amostras (34,7%), enquanto `Dirtiness` (2,8%) e `Stains` (3,7%) aparecem muito pouco. Esse desbalanceamento faz com que a rede neural aprenda melhor a identificar as falhas frequentes e tenha mais dificuldade para reconhecer as falhas raras.

---

## 3. Divisão dos dados e normalização

Separamos 70% dos dados para treino (1.358 amostras) e 30% para teste (583 amostras). Normalizamos as 27 variáveis de entrada entre 0 e 1 com o `MinMaxScaler`. O ajuste da escala foi feito apenas no conjunto de treino para não misturar dados de teste no aprendizado.

---

## 4. Questão 2: Parâmetros que podem ser variados na rede

Para ajustar e testar a rede MLP, podemos alterar:
- Número de camadas ocultas (usar 1 ou 2 camadas);
- Quantidade de neurônios (ex.: 32 ou 64 neurônios);
- Função de ativação (ReLU ou Tanh);
- Otimizador (Adam ou SGD);
- Taxa de aprendizado (ex.: 0.001 ou 0.01).

---

## 5. Questão 3: Teste de 6 configurações da rede

Partindo de uma configuração base (1 camada, 32 neurônios, ReLU, Adam, taxa 0.001), alteramos um item por vez em 100 épocas:

- **C1 (Base: 1 camada, 32 neurônios, ReLU, Adam, taxa 0.001):** 74,61%
- **C2 (Duas camadas ocultas de 32 neurônios):** 74,61%
- **C3 (Mais neurônios: 64 na camada):** 74,96%
- **C4 (Ativação Tanh no lugar da ReLU):** 73,93%
- **C5 (Otimizador SGD no lugar do Adam):** 51,46%
- **C6 (Taxa de aprendizado maior: 0.01):** **75,99%**

### Nossa observação:
Comparando as opções, a configuração C6 (Adam com taxa 0.01) deu o melhor resultado (75,99%). Colocar duas camadas (C2) deu o mesmo resultado da base (74,61%), mostrando que uma camada já é suficiente. Já o SGD (C5) teve um resultado muito baixo (51,46%), porque demora bem mais para aprender do que o Adam em 100 épocas.

---

## 6. Questão 4: Teste da melhor configuração em 5 rodadas

Rodamos a melhor configuração (C6) 5 vezes seguidas, sorteando uma nova divisão de treino e teste a cada vez:
- **Rodada 1:** 76,16%
- **Rodada 2:** 73,93%
- **Rodada 3:** 74,10%
- **Rodada 4:** 75,30%
- **Rodada 5:** 73,76%

**Média:** **74,65%** | **Desvio Padrão:** **0,93%**

### Nossa observação:
O desvio padrão ficou abaixo de 1% (0,93%), o que mostra que a rede é estável. A acurácia fica sempre em torno de 74% a 76%, confirmando que o resultado é consistente e não dependeu de sorte na divisão dos dados.

---

## 7. Questão 5: Matriz de confusão e armadilha da acurácia

Matriz de confusão do melhor modelo no conjunto de teste:

![Matriz de Confusão do Melhor Modelo](grafico_matriz_confusao_melhor.png)

Resumo por falha no teste:
- **K_Scratch:** acerto de 92% (110 de 120 certas)
- **Z_Scratch:** acerto de 78% (49 de 63 certas)
- **Stains:** acerto de 81% (17 de 21 certas)
- **Bumps:** acerto de 66% (77 de 117 certas)
- **Pastry:** acerto de 43% (16 de 37 certas)
- **Dirtiness:** acerto de apenas 33% (6 de 18 certas)

### Nossa observação:
1. **Falhas mais fáceis:** `K_Scratch` (92%) e `Z_Scratch` (78%) foram muito bem reconhecidas, pois têm formatos de riscos bem definidos.
2. **Falhas mais confundidas:** `Bumps` e `Pastry` foram as que mais se misturaram com `Other_Faults`, porque "outras falhas" reúne tipos variados de defeitos.
3. **A armadilha da acurácia:** a acurácia geral parece boa (72,4%), mas para a falha `Dirtiness` a rede errou 2 de cada 3 placas (só acertou 33%). Isso prova que em bases desbalanceadas a acurácia geral engana, pois ela é puxada para cima pelas falhas que aparecem mais vezes.

---

## 8. Desafio 1: Lidando com o desbalanceamento (class_weight e SMOTE)

Testamos duas formas de ajudar a rede nas falhas raras:
- `class_weight`: dá mais peso para o erro das falhas pequenas durante o treino;
- `SMOTE`: cria exemplos extras das classes minoritárias apenas no conjunto de treino.

Resultados nas falhas raras:
- **Acerto em Dirtiness:** subiu de 33% (original) para **78%** (`class_weight`) e **72%** (`SMOTE`);
- **Acerto em Pastry:** subiu de 43% (original) para **84%** (`class_weight`) e **78%** (`SMOTE`);
- **Acurácia geral:** Original = 72,4% | `class_weight` = 68,9% | `SMOTE` = **72,6%**

### Nossa observação:
As duas técnicas cumpriram o objetivo de aumentar o acerto nas falhas raras. O `class_weight` derrubou um pouco a acurácia geral (para 68,9%), enquanto o SMOTE conseguiu melhorar as classes raras e manter a acurácia geral em 72,6%, sendo a opção mais equilibrada.

---

## 9. Desafio 2: Redução de variáveis com PCA

Usamos PCA para reduzir as 27 características originais, guardando 95% da informação. O método selecionou 10 componentes principais (menos da metade das colunas originais).

- **Acurácia com as 27 variáveis:** 72,38%
- **Acurácia com apenas 10 variáveis do PCA:** **74,96%**

### Nossa observação:
O modelo com 10 variáveis do PCA foi mais rápido e atingiu resultado um pouco melhor que com as 27. Isso ocorre porque várias medidas da chapa eram parecidas e repetidas; ao resumir em 10 componentes, a rede aprendeu com dados mais diretos.

---

## 10. Conclusão

Conseguimos treinar uma rede neural MLP para classificar os 7 tipos de defeito nas chapas de aço. O otimizador Adam com taxa 0.01 foi o mais eficiente. Vimos também que quando a base é desbalanceada, precisamos olhar o acerto de cada classe separadamente para não sermos enganados pela acurácia geral, e que o uso de SMOTE e PCA traz melhorias práticas importantes para o classificador.
