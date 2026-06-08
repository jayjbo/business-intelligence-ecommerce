# Análise de Desempenho Comercial e Faturamento: E-commerce Olist 🚀

Este projeto consiste em uma análise exploratória de dados (EDA) focada em inteligência de negócios (Business Intelligence), utilizando a base de dados pública de e-commerce da Olist (Brazilian E-Commerce Public Dataset). O objetivo principal foi analisar o desempenho comercial, faturamento, sazonalidade e comportamento geográfico dos consumidores de ponta a ponta.

O projeto foi totalmente desenvolvido utilizando o **Google Colab**, permitindo a reprodutibilidade do código diretamente na nuvem e a integração com o ecossistema de dados.

---

## 📌 Contexto e Problema de Negócio

No ambiente altamente competitivo do e-commerce, compreender de onde vem o faturamento, qual o perfil de gastos por região e como os eventos sazonais impactam as vendas é vital para o planejamento estratégico, marketing e logística de uma empresa.

Para responder a essas perguntas de negócio, este projeto unificou dados relacionais e analisou mais de 100 mil pedidos reais realizados no Brasil entre 2016 e 2018.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Linguagem:** Python 3
* **Manipulação e Tratamento de Dados:** Pandas, NumPy
* **Visualização de Dados:** Matplotlib, Seaborn
* **Ambiente de Desenvolvimento:** Google Colab
* **Gerenciamento de Arquivos:** Zipfile, OS (Automação da extração via código)

---

## 🧭 Estrutura do Projeto e Pipeline de Dados

O notebook está estruturado seguindo as melhores práticas de Ciência de Dados:

1. **Extração de Dados:** Automatizada diretamente no ecossistema do Google Colab usando a biblioteca `zipfile`, eliminando a necessidade de extração manual.
2. **Tratamento e Limpeza (Data Cleaning):** * Identificação e remoção de dados inconsistentes de meses incompletos (agosto e setembro de 2018) para evitar distorções visuais e análises enviesadas.
   * Conversão de tipos de dados (strings para objetos de data/tempo com `pd.to_datetime`).
3. **Modelagem de Dados (Joins):** Fusão de múltiplos DataFrames relacionais (`orders`, `order_items`, `customers`) utilizando chaves primárias e estrangeiras (`order_id`, `customer_id`) com a função `pd.merge()`.
4. **Análise Exploratória e Storytelling:** Geração de gráficos de linha e barras temporais e geográficos para extração de inteligência.

---

## 💡 Principais Insights de Negócio

### 1. O Paradoxo do Faturamento vs. Ticket Médio (Análise Geográfica)
* **Volume no Sudeste:** São Paulo (SP) domina de forma esmagadora o volume de pedidos e o faturamento bruto total, seguido por Rio de Janeiro (RJ) e Minas Gerais (MG).
* **O Peso do Frete no Norte/Nordeste:** Ao analisar o **Ticket Médio** (gasto médio por compra única), o cenário inverte-se drasticamente. Estados como Amapá (AP), Roraima (RR) e Acre (AC) lideram o ranking de maior valor gasto por pedido, enquanto SP cai para as posições inferiores.
* **Insight Estratégico:** Clientes de regiões distantes tendem a realizar compras agrupadas ou de maior valor agregado em uma única transação para compensar os custos e o tempo de frete. Em contrapartida, a facilidade logística do Sudeste permite compras menores e mais frequentes.

### 2. Sazonalidade Extrema (Efeito Black Friday)
* A análise da linha temporal de faturamento revelou um pico histórico massivo e isolado em **novembro de 2017**, consolidando a Black Friday como o principal motor de receita da plataforma.

---

## 💡 Recomendações Acionáveis para o Negócio

Com base nos dados coletados, sugerem-se as seguintes ações estratégicas:

1. **Estratégia de LTV (Lifetime Value) no Sudeste:** Como o ticket médio em SP é menor, a meta deve ser aumentar a recorrência de compra através de programas de fidelidade e assinaturas de frete grátis personalizado.
2. **Kits Inteligentes no Norte/Nordeste:** O sistema de recomendação do e-commerce deve ofertar pacotes de produtos complementares ("compre junto") para clientes dessas regiões, diluindo o impacto psicológico do valor do frete.
3. **Planejamento de Infraestrutura de TI e Logística:** O pico extremo na Black Friday exige que a equipe de engenharia de software dimensione a arquitetura de sistemas em nuvem para suportar a alta concorrência e evitar quedas, enquanto a logística deve posicionar estoques avançados nos estados de maior demanda prévia.

---

## 🚀 Como Executar o Projeto

1. Faça o download da base de dados no Kaggle: *Brazilian E-Commerce Public Dataset by Olist*.
2. Faça o upload do arquivo compactado `DatasetEcommerce.zip` para uma pasta de sua escolha no seu Google Drive.
3. Abra o arquivo `.ipynb` no Google Colab.
4. Execute as células sequencialmente. O próprio código cuidará da montagem do drive e da extração dos arquivos CSV automaticamente.

---

## ✒️ Autoria

Desenvolvido por **Jay** como parte do portfólio de Análise de Dados e Sistemas.
Aproveitando o foco e a dedicação contínua para transformar dados brutos em decisões inteligentes de negócios.

---
