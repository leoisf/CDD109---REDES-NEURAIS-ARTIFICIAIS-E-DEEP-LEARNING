# PROPOSTA DE PROJETO FINAL
**UNIVERSIDADE FEDERAL DE OURO PRETO – UFOP**  
**Instituto de Ciências Exatas e Aplicadas – ICEA | Departamento de Computação**  
**CDD109 – Redes Neurais Artificiais e Deep Learning**  
**Professora:** Profa. Dra. Sarah Negreiros de Carvalho Leite  
**Atividade:** Proposta de Projeto Final  

---

### 1. IDENTIFICAÇÃO DO GRUPO
* **1.1. Integrantes:** Eduardo Alexandre Sobreira, Leonardo Isaac Silva Flores e [Nome do Terceiro Integrante] (Grupo 5).
* **1.2. Título do Projeto:** Classificação de Vulnerabilidade Social por Setores Censitários via Escala de Coelho-Savassi (PlanificaSUS) para Dimensionamento da Capacidade de Equipes de Saúde da Família (PSF) em Ouro Preto.

---

### 2. BASE DE DADOS ESCOLHIDA
* **2.1. Fonte e Links para Download:**
  * **Censo Demográfico do IBGE 2022 (Agregados por Setores Censitários – SIDRA):**  
    [https://sidra.ibge.gov.br/pesquisa/censo-demografico/demografico-2022/universo-resultados-do-universo](https://sidra.ibge.gov.br/pesquisa/censo-demografico/demografico-2022/universo-resultados-do-universo)
  * **Malhas Territoriais dos Setores Censitários do IBGE:**  
    [https://www.ibge.gov.br/geociencias/organizacao-do-territorio/malhas-territoriais/26565-malhas-de-setores-censitarios-divisoes-intramunicipais.html](https://www.ibge.gov.br/geociencias/organizacao-do-territorio/malhas-territoriais/26565-malhas-de-setores-censitarios-divisoes-intramunicipais.html)
  * **Escala de Risco Familiar de Coelho-Savassi / Metodologia PlanificaSUS:**  
    [https://planificasus.com.br/arquivo-download.php?hash=cf99afd2183e8f87e335e30b376b4c1d2f41adde&t=1661864096&type=biblioteca](https://planificasus.com.br/arquivo-download.php?hash=cf99afd2183e8f87e335e30b376b4c1d2f41adde&t=1661864096&type=biblioteca)
  * **Delimitação Territorial dos PSFs de Ouro Preto:** Malha de microáreas da Secretaria Municipal de Saúde de Ouro Preto.
* **2.2. Número de Amostras:** Aproximadamente 1.800 setores censitários da Microrregião dos Inconfidentes e Central de Minas Gerais (Ouro Preto, Mariana, Itabirito, Congonhas e Conselheiro Lafaiete) para treinamento e validação com alto volume estatístico. A inferência e validação empírica final ocorrerão nas 60 microáreas adscritas às equipes de Saúde da Família de Ouro Preto.
* **2.3. Variáveis de Entrada:** Composta por 8 atributos contínuos alinhados aos sentinelas de risco do PlanificaSUS:
  1. *Renda domiciliar per capita média;*
  2. *Percentual de domicílios sem acesso à rede geral de água;*
  3. *Percentual de domicílios sem esgotamento sanitário adequado;*
  4. *Percentual de domicílios sem coleta regular de lixo;*
  5. *Taxa de analfabetismo (população de 15 anos ou mais);*
  6. *Razão de dependência demográfica (proporção de idosos e crianças em relação à população ativa);*
  7. *Percentual de chefia feminina monomarental com filhos dependentes;*
  8. *Densidade habitacional (média de moradores por cômodo).*
* **2.4. Variável de Saída (Target):** Grau de Vulnerabilidade Social categorizado em 3 níveis ordinais fundamentados na Escala de Coelho-Savassi (PlanificaSUS / PNAB):
  * **R1 – Baixo Risco (Escore 5 a 6):** Área estruturada; capacidade recomendada de até **4.000 pacientes por PSF** (até 750 por microárea/ACS);
  * **R2 – Médio Risco (Escore 7 a 8):** Vulnerabilidade moderada; capacidade recomendada de até **3.200 pacientes por PSF** (até 550 por microárea/ACS);
  * **R3 – Alto Risco (Escore ≥ 9):** Severa privação socioeconômica; capacidade restrita a até **2.400 pacientes por PSF** (até 400 por microárea/ACS).
* **2.5. Dados Faltantes (Missing Values):** **Sim.** Setores censitários sem ocupação residencial típica ou com supressão de atributos por sigilo estatístico do IBGE contêm campos nulos. *Tratamento:* Descarte prévio de setores estritamente não domiciliares e imputação pela mediana municipal nas variáveis quantitativas restantes.
* **2.6. Outliers:** **Sim.** Concentração de alta renda em bairros centrais/históricos e expressiva carência em setores periféricos/rurais geram assimetrias. *Tratamento:* Normalização com `RobustScaler` (ou `StandardScaler`) e winsorização de valores extremos (truncamento suave a 1% e 99%).
* **2.7. Natureza do Problema:** **Classificação Multiclasse Supervisionada** (categorização ordinal em faixas de risco familiar do PlanificaSUS).
* **2.8. Balanceamento da Base:** **Não.** A distribuição empírica concentra maior volume de setores em vulnerabilidade intermediária (R2), enquanto os extremos (R1 e R3) são classes minoritárias. *Tratamento:* Balanceamento por pesos de classe na função de perda (`class_weight`) e avaliação orientada por **Macro F1-Score** e Matriz de Confusão.

---

### 3. MODELO DE REDE NEURAL PRETENDIDO (MLP, CNN, RNN)
* **3.1. Arquitetura Escolhida:** Rede Neural Perceptron Multicamadas (**MLP – Multi-Layer Perceptron**) tabular implementada em **Keras / TensorFlow**.
* **3.2. Justificativa e Configuração da Rede:** Os indicadores censitários e os escores sentinelas do PlanificaSUS apresentam relações não lineares e correlações cruzadas de alta complexidade. A MLP atuará como aproximador universal dessa função de risco socioepidemiológico. Estrutura planejada:
  1. **Camada de Entrada:** 8 neurônios correspondentes aos atributos censitários normalizados;
  2. **Camadas Ocultas:** 2 camadas densas (`Dense`) com 32 a 64 neurônios e função de ativação **ReLU**;
  3. **Camadas de Regularização:** Camadas de **Dropout** (taxa entre 0.2 e 0.3) e **BatchNormalization** após cada camada densa para estabilização do treinamento e prevenção de sobreajuste (*overfitting*);
  4. **Camada de Saída:** 3 neurônios com função de ativação **Softmax**;
  5. **Compilação:** Otimizador **Adam** e função de perda `categorical_crossentropy`.
