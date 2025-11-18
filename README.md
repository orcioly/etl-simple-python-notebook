# 📊 Projeto ETL Simples: Processamento de Vendas com Pandas

Este é um projeto simples e didático de **ETL (Extract, Transform, Load - Extrair, Transformar, Carregar)** implementado em Python utilizando a biblioteca `pandas`.

O objetivo é simular o processamento de dados brutos de vendas, limpá-los, enriquecê-los com informações de comissão e carregar o resultado em um relatório final.

## 🚀 Como Executar o Projeto

O código foi projetado para ser executado integralmente no **Google Colab**, no arquivo **`ETL_Simple.ipynb`**.

1.  **Abra o Google Colab:** Crie um novo notebook ou renomeie o seu atual para **`ETL_Simple.ipynb`**.
2.  **Copie o Código:** Cole todo o código Python fornecido em uma célula do notebook.
3.  **Execute:** Clique no botão 'Executar célula' (o ícone de play) para rodar o processo.
4.  **Verifique os Resultados:** O arquivo de saída **`relatorio_vendas_processado.csv`** será gerado no ambiente de arquivos do Colab, contendo os dados transformados.

## ⚙️ Estrutura do Projeto

O projeto segue as três fases clássicas de ETL:

### 1. **E**xtract (Extração)

Esta fase simula a leitura de dois arquivos CSV de origem:

- `vendas_brutas.csv`: Contém o registro de todas as transações, incluindo informações como `Preco_Unitario`, `Quantidade` e `Status_Pagamento`.
- `comissoes.csv`: Contém o `Percentual_Comissao` associado a cada `Produto`.

**Ferramenta:** `pandas.read_csv()`

### 2. **T**ransform (Transformação)

Esta é a fase central, onde a lógica de negócio é aplicada aos dados:

| Etapa da Transformação | Descrição                                                                                                                      |
| :--------------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| **Limpeza (Filtro)**   | Filtra e remove registros onde o `Status_Pagamento` é **PENDENTE**, garantindo que apenas vendas concluídas sejam processadas. |
| **Enriquecimento**     | Calcula a coluna `Valor_Total` (`Preco_Unitario` \* `Quantidade`).                                                             |
| **Junção (Merge)**     | Une o `df_vendas` com o `df_comissoes` usando a coluna `Produto` como chave.                                                   |
| **Cálculo de KPI**     | Calcula a coluna `Valor_Comissao` (`Valor_Total` \* `Percentual_Comissao`).                                                    |
| **Reestruturação**     | Seleciona e reordena as colunas de interesse para o relatório final.                                                           |

**Ferramenta:** `pandas` (filtragem, merge, operações aritméticas).

### 3. **L**oad (Carregamento)

A fase final salva o DataFrame transformado em um novo arquivo, pronto para ser consumido por relatórios ou outras aplicações.

- **Arquivo de Destino:** `relatorio_vendas_processado.csv`

**Ferramenta:** `pandas.to_csv()`

## 🧱 Tecnologias Utilizadas

- **Python:** Linguagem principal.
- **Pandas:** Biblioteca essencial para manipulação e análise de dados (DataFrames).
- **CSV:** Formato de arquivo simples utilizado como fonte de dados de entrada e saída.

## 📈 Exemplo de Saída (Output)

O arquivo `relatorio_vendas_processado.csv` conterá apenas transações pagas e incluirá as métricas calculadas:

| ID_Transacao | Data_Venda |  Produto   | Quantidade | Valor_Total | Percentual_Comissao | Valor_Comissao |
| :----------: | :--------: | :--------: | :--------: | :---------: | :-----------------: | :------------: |
|     101      | 2023-10-01 | Notebook A |     1      |   2500.00   |        0.05         |     125.00     |
|     102      | 2023-10-01 |  Mouse B   |     5      |   250.00    |        0.10         |     25.00      |
|     ...      |    ...     |    ...     |    ...     |     ...     |         ...         |      ...       |
