# Dashboard de Salários na Área de Dados

Este projeto é um dashboard interativo desenvolvido em Python utilizando a biblioteca Streamlit. Ele permite a exploração e análise de dados salariais na área de dados, oferecendo visualizações e métricas importantes para entender o mercado.

## 📊 Funcionalidades

O dashboard oferece as seguintes funcionalidades:

-   **Filtros de Dados**: Barra lateral para filtrar os dados por:
    -   Ano
    -   Nível de Senioridade
    -   Tipo de Contrato
    -   Tamanho da Empresa
-   **Métricas Principais (KPIs)**: Visualização rápida de:
    -   Salário médio (anual em USD)
    -   Salário máximo (anual em USD)
    -   Total de registros filtrados
    -   Cargo mais frequente
-   **Visualizações Gráficas**:
    -   Top 10 cargos por média salarial (Gráfico de Barras).
    -   Distribuição de salários anuais (Histograma).
    -   Proporção dos tipos de trabalho (Remoto, Presencial, etc.) (Gráfico de Pizza).
    -   Mapa global de salários médios para Cientistas de Dados (Mapa Coroplético).
-   **Tabela de Dados**: Visualização detalhada dos dados filtrados.

## 🛠️ Tecnologias Utilizadas

-   [Python](https://www.python.org/)
-   [Streamlit](https://streamlit.io/)
-   [Pandas](https://pandas.pydata.org/)
-   [Plotly Express](https://plotly.com/python/plotly-express/)

## 🚀 Como Executar o Projeto

1.  **Clone o repositório** ou baixe os arquivos para sua máquina local.

2.  **Instale as dependências**:
    Certifique-se de ter o Python instalado. Recomenda-se o uso de um ambiente virtual. Instale as bibliotecas necessárias listadas no arquivo `requirements.txt`:

    ```bash
    pip install -r requirements.txt
    ```

3.  **Execute a aplicação**:
    Utilize o comando do Streamlit para iniciar o dashboard:

    ```bash
    streamlit run app.py
    ```

4.  **Acesse o Dashboard**:
    O Streamlit abrirá automaticamente o dashboard no seu navegador padrão (geralmente em `http://localhost:8501`).

## 📂 Estrutura do Projeto

-   `app.py`: Arquivo principal contendo o código da aplicação Streamlit.
-   `requirements.txt`: Lista de dependências do projeto.
-   `dados-imersao-final.csv`: Arquivo de dados local (a aplicação carrega dados de uma URL remota por padrão, mas este arquivo representa a estrutura esperada).

## 📄 Fonte de Dados

Os dados utilizados neste dashboard são carregados a partir de um repositório no GitHub:
`https://raw.githubusercontent.com/vqrca/dashboard_salarios_dados/refs/heads/main/dados-imersao-final.csv`
