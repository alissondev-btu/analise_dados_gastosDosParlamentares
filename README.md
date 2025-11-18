# 📊 Análise de Gastos Parlamentares --- Python & Pandas

Este projeto realiza uma **análise exploratória dos gastos
parlamentares** a partir de um arquivo CSV oficial, utilizando a
biblioteca **Pandas**.\
O notebook `main.ipynb` contém todo o fluxo de limpeza, organização e
análise dos dados.

## 📁 Estrutura do Projeto

    ├── main.ipynb        # Notebook com todas as análises
    ├── Ano-2025.csv      # Base de dados utilizada (não incluída aqui)
    └── README.md         # Documentação do projeto

## 🧰 Tecnologias utilizadas

-   Python 3.x
-   Pandas
-   Jupyter Notebook

## 📥 Entrada dos dados

O projeto utiliza um arquivo CSV no formato:

-   Codificação: latin1
-   Separador: ;
-   Contém informações como:
    -   Nome do parlamentar
    -   Descrição da cota
    -   Fornecedor
    -   Valores de nota fiscal
    -   Valores líquidos
    -   Mês/Ano da despesa

## 🧹 Tratamento e Limpeza dos Dados

O notebook realiza:

-   Importação da base de dados\
-   Ajuste e limpeza de nomes de colunas\
-   Remoção de colunas desnecessárias\
-   Correção de tipos numéricos\
-   Exibição de amostras dos dados tratados

## 📈 Análises Realizadas

### 1. Soma total de gastos

Conversão da coluna `vlrLiquido` e soma total dos valores.

### 2. Ranking dos parlamentares que mais gastaram

Agrupamento por parlamentar e soma dos gastos.

### 3. Exibição das 100 primeiras linhas tratadas

Inspeção da qualidade dos dados após limpeza.

## ▶️ Como Executar o Projeto

1.  Instale o Python 3\
2.  Instale as dependências:

```{=html}
<!-- -->
```
    pip install pandas jupyter

3.  Abra o notebook:

```{=html}
<!-- -->
```
    jupyter notebook main.ipynb

4.  Execute as células na ordem indicada.

## 📌 Observações

-   O arquivo CSV deve estar no mesmo diretório do notebook.
-   Caso use outro nome de arquivo, altere no código.

## 📜 Licença

Este projeto pode ser usado livremente para estudos e análises públicas.
