# Projeto de Ensemble Learning - AdaBoost para Classificação e Regressão

Este projeto demonstra a aplicação do algoritmo **AdaBoost (Adaptive Boosting)** em dois contextos diferentes: classificação e regressão. O AdaBoost é um método de ensemble que combina múltiplos classificadores/regressores fracos para criar um modelo forte e robusto.

## 📋 Descrição do Projeto

O projeto contém duas implementações principais:

1. **Classificação com AdaBoost**: Previsão de conversão de leads de marketing
2. **Regressão com AdaBoost**: Previsão de custos médicos com base em características pessoais

## 🎯 Objetivos

- Demonstrar a aplicação prática do algoritmo AdaBoost
- Comparar performance entre modelos base e ensemble
- Realizar análise exploratória de dados (EDA)
- Avaliar modelos usando métricas apropriadas
- Visualizar resultados e importância das features

## 📊 Datasets

### 1. Leads Dataset (`leads_cleaned.csv`)

Dataset de marketing contendo informações sobre leads e suas conversões:

- **Variáveis**: Origin, Source, Email preferences, Atividades, etc.
- **Target**: Converted (0/1 - se o lead foi convertido ou não)
- **Tamanho**: ~9.000 registros
- **Tipo**: Problema de classificação binária

### 2. Health Costs Dataset (`healthcosts_cleaned.csv`)

Dataset de seguros de saúde com custos médicos:

- **Variáveis**: age, sex, bmi, children, smoker, region
- **Target**: medical charges (custos médicos em valor contínuo)
- **Tamanho**: ~1.300 registros
- **Tipo**: Problema de regressão

## 🚀 Estrutura do Projeto

```
├── adaboost_classification.ipynb    # Notebook de classificação
├── adaboost_regression.ipynb        # Notebook de regressão
├── leads_cleaned.csv                # Dataset de leads
├── healthcosts_cleaned.csv          # Dataset de custos médicos
├── preprocessor_dataset_leads.pkl   # Preprocessador salvo (leads)
├── preprocessor_dataset_healthcosts.pkl # Preprocessador salvo (custos)
├── requirements.txt                 # Dependências do projeto
└── README.md                       # Este arquivo
```

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas**: Manipulação e análise de dados
- **NumPy**: Operações numéricas
- **Scikit-learn**: Machine Learning e métricas
- **Matplotlib**: Visualizações estáticas
- **Seaborn**: Visualizações estatísticas
- **Plotly**: Visualizações interativas
- **Pickle**: Serialização de objetos

## 📈 Metodologia

### Classificação (AdaBoost Classifier)

1. **Pré-processamento**:

   - Limpeza e tratamento de dados
   - Encoding de variáveis categóricas
   - Normalização de features numéricas

2. **Modelo**:

   - Base estimator: Logistic Regression
   - N_estimators: 50
   - Learning rate: 1.0
   - Avaliação com train/test split

3. **Métricas de Avaliação**:
   - Accuracy (Acurácia)
   - Precision (Precisão)
   - Recall (Revocação)
   - F1-Score
   - Confusion Matrix

### Regressão (AdaBoost Regressor)

1. **Pré-processamento**:

   - Análise exploratória dos dados
   - Tratamento de outliers
   - Feature engineering

2. **Modelo**:

   - Base estimator: Linear Regression
   - Ensemble com múltiplos estimadores
   - Otimização de hiperparâmetros

3. **Métricas de Avaliação**:
   - RMSE (Root Mean Squared Error)
   - R² Score
   - Análise de resíduos

## 🔍 Principais Funcionalidades

### Análise Exploratória de Dados (EDA)

- Visualização de distribuições
- Análise de correlações
- Identificação de padrões nos dados
- Tratamento de valores ausentes

### Modelagem

- Implementação do AdaBoost
- Comparação com modelos base
- Ajuste de hiperparâmetros
- Validação cruzada

### Visualizações

- Gráficos de performance
- Matriz de confusão (classificação)
- Gráficos de resíduos (regressão)
- Importância das features
- Gráficos interativos com Plotly

## 📊 Resultados Esperados

### Classificação

- Melhoria na acurácia comparada ao modelo base
- Identificação de features mais importantes para conversão
- Análise detalhada de falsos positivos/negativos

### Regressão

- Redução do RMSE comparado ao modelo linear simples
- Melhor ajuste (R² score) aos dados
- Identificação de fatores que mais impactam os custos médicos

## 🚀 Como Executar

OBS: Caso queira optar por executar em ambientes como Google collab ou Anaconda jupyter, basta descomentar a primeira célula do arquivo ipynb e executar o arquivo caso esteja faltando alguma dependencia. É uma alternativa ao arquivo requirements.txt.

1. **Instalação das dependências**:

```bash
pip install -r requirements.txt
```

2. **Executar os notebooks**:

   - Abra `adaboost_classification.ipynb` para o problema de classificação
   - Abra `adaboost_regression.ipynb` para o problema de regressão

3. **Executar células sequencialmente** para reproduzir os resultados

## 📋 Pré-requisitos

- Python 3.12+
- Jupyter Notebook ou JupyterLab
- Bibliotecas listadas em `requirements.txt`

## 🎓 Conceitos de Machine Learning Demonstrados

- **Ensemble Methods**: Combinação de múltiplos modelos
- **Boosting**: Aprendizado sequencial com foco em erros
- **Feature Importance**: Análise da relevância das variáveis
- **Cross-validation**: Validação robusta de modelos
- **Hyperparameter Tuning**: Otimização de parâmetros
- **Model Evaluation**: Métricas apropriadas para cada tipo de problema

## 📄 Licença

Este projeto está sob licença MIT. Veja o arquivo LICENSE para mais detalhes.
