# Análise Cinematográfica

## O que é esse desafio:
Análise de dados cinematográficos para orientar a produção de filmes no estúdio PProductions. Este projeto inclui análise exploratória dos dados, identificação de fatores de sucesso e modelo preditivo para notas IMDB.

### Pré-requisitos
- Python 3.7 ou superior
- pip (gerenciador de pacotes Python)

### Instalação
1. Clone ou baixe este repositório
2. Instale as dependências:
```bash
pip install -r requirements.txt
```

### Execução
Execute o arquivo principal:
```bash
python analise_imdb.py
```

Ou abra o Jupyter Notebook:
```bash
jupyter notebook analise_imdb.ipynb
```

##  Análises realizadas

### 1. Análise Exploratória (EDA)
- Distribuição das notas IMDB
- Análise por gêneros cinematográficos
- Correlações entre variáveis
- Tendências temporais
- Relação entre duração e rating
- Faturamento vs popularidade

### 2. Perguntas respondidas
1. **Recomendação de filme**: Baseada em alta nota + popularidade
2. **Fatores de alto faturamento**: Análise dos top 10 + correlações
3. **Insights do Overview**: Processamento de texto para inferir gêneros
4. **Modelo preditivo**: Random Forest para prever notas IMDB

### 3. Modelo de Machine Learning
- **Tipo**: Regressão (Random Forest)
- **Objetivo**: Prever nota IMDB (1-10)
- **Features**: Meta_score, Runtime, No_of_Votes, Gênero, Certificação, Ano
- **Performance**: MAE, RMSE, R² calculados
- **Formato**: Salvo como modelo_imdb.pkl

## Autor 
Henrique - Desafio Cientista de Dados
