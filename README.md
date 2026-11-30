# Capacitação em Ciência de Dados - Semana 3
## Análise do Sistema de Compartilhamento de Bicicletas de Seul (*Seoul Bike Sharing Demand*)

Este repositório contém a resolução prática das atividades da Semana 3 da Capacitação em Ciência de Dados da Asimov Jr. O objetivo principal do projeto foi explorar, modelar e prever a demanda horária e diária por bicicletas em Seul, passando por todo o ciclo de análise de dados: limpeza, exploração, inferência estatística, modelos preditivos e séries temporais.

---

### Estrutura do Projeto

Os notebooks foram divididos etapa por etapa para facilitar a visualização e o raciocínio analítico:

| Arquivo | Descrição |
| :--- | :--- |
| [**ETAPA_1.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_1.ipynb) | Importação dos dados brutos, renomeação de colunas para português, conversão de tipos de dados, verificação de nulos e geração do arquivo limpo (`seoul_bike_tratado.csv`). |
| [**ETAPA_2.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_2.ipynb) | Análise Exploratória de Dados (EDA): identificação de picos de uso nos horários de entrada e saída do trabalho (8h e 18h), impacto das estações do ano e do clima. |
| [**ETAPA_3.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_3.ipynb) | Amostragem probabilística estratificada proporcional por estação do ano (20% da base, $n = 1.693$, com semente aleatória `random_state=42`). |
| [**ETAPA_4.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_4.ipynb) | Estatística Descritiva: cálculo de média, mediana, variância, desvio padrão, quartis e percentil 90 da amostra e comparação com a população. |
| [**ETAPA_5.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_5.ipynb) | Teoria de Probabilidades e Distribuições: análise da assimetria da demanda, teste Z vs. t de Student, distribuição Binomial de alta demanda e avaliação de superdispersão em relação a Poisson. |
| [**ETAPA_6.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_6.ipynb) | Inferência Estatística: intervalos de confiança de 95%, teste t de 1 amostra, teste Qui-Quadrado de aderência, teste t para dias úteis vs. fins de semana e ANOVA de uma via com post-hoc de Tukey entre as estações. |
| [**ETAPA_7.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_7.ipynb) | Modelagem Preditiva (Regressão Linear Múltipla): pipeline com `StandardScaler` e `OneHotEncoder`, divisão temporal treino/teste (80/20) e avaliação por MAE, RMSE e $R^2$. |
| [**ETAPA_8.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_8.ipynb) | Classificação Binária (Regressão Logística): previsão de horas de alta demanda (limiar no percentil 75 do treino), com matriz de confusão, acurácia de ~81%, curva ROC e AUC de 0,87. |
| [**ETAPA_9.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_9.ipynb) | Análise de Séries Temporais: agregação diária com `resample`, média móvel de 7 dias, teste ADF de estacionariedade, comparação entre ARIMA(1,1,1) e Holt-Winters, e projeção para os próximos 30 dias. |
| [**ETAPA_10.ipynb**](file:////wsl.localhost/Ubuntu-22.04/home/pedro/Capacitacao_Ciencia_de_Dados/Semana_3/ETAPA_10.ipynb) | Painel integrado de conclusões, resumo comparativo dos modelos e respostas detalhadas para as 8 perguntas norteadoras da apostila. |

---

### Principais Conclusões

1. **Rotina e Deslocamento Urbano:** O uso das bicicletas em dias de semana é fortemente impulsionado pelo deslocamento para o trabalho ou estudo, com picos marcados às **8h** e às **18h**. Em finais de semana e feriados, o padrão muda para um comportamento de lazer, com uso contínuo ao longo da tarde.
2. **Influência Climática:** A temperatura é a variável meteorológica que mais se correlaciona positivamente com a demanda ($r \approx +0,54$). Já a chuva e a neve derrubam drasticamente o uso do serviço.
3. **Sazonalidade Marcante:** O **Verão** concentra a maior demanda média horária (~1.034 bicicletas), enquanto o **Inverno** registra os números mais baixos (~225 bicicletas), diferença que foi comprovada estatisticamente pelos testes ANOVA e Tukey ($p < 0,001$).
4. **Desempenho dos Modelos:** 
   - A **Regressão Logística** obteve um excelente resultado na classificação de momentos críticos (acurácia de 80,86% e AUC de 0,8703).
   - O modelo **ARIMA(1,1,1)** superou o Holt-Winters na previsão diária (MAE de 6.126 contra 6.795 bicicletas/dia), mostrando-se uma boa alternativa para planejamento operacional.

---

### Tecnologias Utilizadas

- **Linguagem:** Python 3.10+
- **Manipulação e Análise de Dados:** `pandas`, `numpy`
- **Visualização Gráfica:** `matplotlib`, `seaborn`
- **Estatística e Testes de Hipóteses:** `scipy.stats`
- **Modelagem Preditiva:** `scikit-learn`
- **Séries Temporais:** `statsmodels`

---

### Como Reproduzir

1. Clone o repositório ou baixe os arquivos na pasta do projeto.
2. Certifique-se de ter os pacotes instalados:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels
   ```
3. Execute o notebook `ETAPA_1.ipynb` para gerar a base tratada `seoul_bike_tratado.csv`.
4. Os demais notebooks podem ser executados em sequência para visualizar as análises e modelos de cada etapa.
