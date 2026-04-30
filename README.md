# 📊 E-commerce Sales Dashboard

Dashboard interativo de análise de vendas de e-commerce construído com **Python**, **Pandas** e **Dash/Plotly**.

---

## 🚀 Sobre o Projeto

Este projeto realiza a limpeza, transformação e visualização de dados de vendas de um e-commerce com 5.000 pedidos, cobrindo categorias de produtos, regiões, formas de pagamento, descontos e avaliações de clientes.

O objetivo é responder perguntas de negócio como:
- Qual categoria e região geram mais receita?
- O desconto está ajudando ou prejudicando a receita?
- Entregas mais rápidas geram melhores avaliações?

---

## 🗂️ Estrutura do Projeto

```
├── analise.ipynb               # Limpeza e transformação dos dados
├── dash.ipynb                  # Dashboard interativo
├── ecommerce_sales_5000.csv    # Dataset limpo
├── ecommerce_sales_analytics_5000.csv #Dataset original
```

---

## 📦 Tecnologias Utilizadas

- [Python 3.14](https://www.python.org/)
- [Pandas](https://pandas.pydata.org/) — limpeza e transformação de dados
- [Plotly Express](https://plotly.com/python/plotly-express/) — gráficos interativos
- [Dash](https://dash.plotly.com/) — dashboard web

---

## ⚙️ Tutorial de Execução do Projeto

**1. Clone o repositório**
```bash
git clone https://github.com/joaosilva74/ecommerce-sales-analytics.git
cd ecommerce-sales-analytics
```

**2. Instale as dependências**
```bash
pip install pandas plotly dash
```

**3. Execute a limpeza dos dados**

Abra e rode todas as células do `analise.ipynb` para gerar o `dados_limpos.csv`.

**4. Execute o dashboard**

Abra o `dash.ipynb` no VSCode e rode todas as células. O dashboard estará disponível em:

```
http://127.0.0.1:8050
```

---

## 📊 Funcionalidades do Dashboard

| Gráfico | Descrição |
|---|---|
| Receita por Categoria | Compara receita total entre Beauty, Clothing, Electronics e Home |
| Distribuição por Região | Pizza com a fatia de receita de cada região |
| Categoria × Região | Barras agrupadas cruzando categoria e região |
| Filtro de Região | Filtra todos os gráficos por região dinamicamente |

---

## 🧹 Tratamento de Dados

O pipeline de limpeza no `analise.ipynb` realiza:

- Renomeação das colunas para português
- Conversão da coluna `data_pedido` para `datetime`
- Criação de colunas derivadas: `mes`, `ano`, `valor_desconto`, `receita_liquida`
- Remoção de colunas irrelevantes para análise (`order_id`, `customer_id`)

---

## 📁 Dataset

O dataset contém **5.000 pedidos** com as seguintes colunas após tratamento:

| Coluna | Descrição |
|---|---|
| `data_pedido` | Data do pedido |
| `categoria` | Categoria do produto |
| `regiao` | Região da venda |
| `quantidade` | Quantidade de itens |
| `preco_unitario` | Preço unitário do produto |
| `desconto_pct` | Percentual de desconto aplicado |
| `forma_pagamento` | Método de pagamento (Card, Wallet, COD) |
| `prazo_entrega` | Dias para entrega |
| `avaliacao` | Avaliação do cliente (1 a 5) |
| `receita` | Receita bruta do pedido |
| `mes` | Mês extraído da data |
| `ano` | Ano extraído da data |
| `valor_desconto` | Valor absoluto do desconto |
| `receita_liquida` | Receita após desconto |

---

## 👤 Autor

Feito por **João** — [LinkedIn](https://linkedin.com/in/joaoferreira49) · [GitHub](https://github.com/joaosilva74)
