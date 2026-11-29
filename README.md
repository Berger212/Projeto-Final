# Projeto-Final

Análise exploratória e pré-processamento de dados de transações financeiras para detecção de fraudes.

O notebook utiliza o conjunto de dados [Financial Fraud Detection Dataset](https://www.kaggle.com/datasets/sriharshaeedala/financial-fraud-detection-dataset), obtido por meio da biblioteca `kagglehub`. Os dados contêm 6.362.620 registros e 11 atributos relacionados a transações, saldos e indicadores de fraude.

## Tecnologias

- Python 3
- Jupyter Notebook / Google Colab
- Pandas
- scikit-learn
- kagglehub

## Pré-requisitos

- Conta no Kaggle e autenticação configurada para uso do `kagglehub`
- Python 3
- Jupyter Notebook ou Google Colab
- Dependências: `pandas`, `scikit-learn` e `kagglehub`

## Instalação

Clone o repositório:

```bash
git clone https://github.com/Berger212/Projeto-Final.git
cd Projeto-Final
```

Instale as dependências em um ambiente Python:

```bash
pip install pandas scikit-learn kagglehub
```

## Execução

### Google Colab

1. Abra o arquivo `ProjetoFinal.ipynb` no Google Colab.
2. Execute as células em ordem.
3. Conclua a autenticação do Kaggle quando solicitada pelo `kagglehub`.

### Jupyter Notebook

```bash
jupyter notebook ProjetoFinal.ipynb
```

O notebook baixa automaticamente o conjunto de dados da seguinte fonte:

```text
sriharshaeedala/financial-fraud-detection-dataset
```

## O que o notebook realiza

- Importa o conjunto de dados diretamente do Kaggle.
- Localiza e carrega o arquivo `Synthetic_Financial_datasets_log.csv` com Pandas.
- Exibe a estrutura e as primeiras linhas dos dados.
- Verifica valores ausentes, linhas duplicadas e valores negativos em `amount`.
- Converte a coluna categórica `type` em categoria e aplica Label Encoding.
- Padroniza os atributos numéricos contínuos com `StandardScaler`:
  - `amount`
  - `oldbalanceOrg`
  - `newbalanceOrig`
  - `oldbalanceDest`
  - `newbalanceDest`

Os tipos de transação são codificados da seguinte forma:

| Tipo | Código |
|---|---:|
| CASH_IN | 0 |
| CASH_OUT | 1 |
| DEBIT | 2 |
| PAYMENT | 3 |
| TRANSFER | 4 |

## Estrutura do projeto

```text
Projeto-Final/
├── ProjetoFinal.ipynb
└── README.md
```
