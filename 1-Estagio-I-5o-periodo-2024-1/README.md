# Etapa 1 – Estágio Supervisionado I (5º período, 2024/1)

## Objetivo

Mapear o nível de **cultura de dados** das áreas de negócio de uma seguradora, para entender se elas estão preparadas para a transição rumo a uma organização *Data Driven*.

## O que foi feito

1. **Formulário de pesquisa (Microsoft Forms):** criei uma avaliação com 45 perguntas, organizadas em 6 seções: identificação, quem somos, quem são os líderes, o que valorizamos, como nos comportamos e como estamos conscientes no uso de dados. As respostas usam uma escala de 1 a 5 (de "Não sei" a "Supera").
2. **Distribuição:** compartilhei o link com 16 áreas de negócio, em reuniões com os responsáveis, com prazo de 10 dias para resposta.
3. **Tratamento dos dados (Power Query):** exportei as respostas para Excel e, no Power Query, fiz a carga da fonte, ajuste de tipos, promoção de cabeçalhos e renomeação de colunas.
4. **Modelagem e medidas (DAX):** criei medidas como quantidade de respostas, total de respostas, quantidade de perguntas por seção e nota média por seção.
5. **Dashboards (Power BI):**
   - gráfico de radar com a nota média de cada seção;
   - gráfico de colunas 100% empilhadas, separando "fragilidades" (notas 1 a 3) de "oportunidades" (notas 4 e 5);
   - gráfico de pizza com a distribuição por tempo de empresa;
   - gráfico de barras com as ferramentas de análise de dados que as pessoas conhecem.

## Principais resultados

- **45 respostas** de colaboradores das áreas participantes.
- Nota média de **3,72** em comportamento com dados e **3,92** em conscientização sobre o uso de dados.
- A maioria dos respondentes trabalha na empresa entre 1 e 4 anos.
- As perguntas com notas entre 1 e 3 indicaram oportunidades de evolução, o que embasou planos de treinamento e conscientização.

## Ferramentas

Microsoft Forms, Excel, Power Query, Power BI Desktop, DAX.

## Próximo passo

A etapa seguinte automatizou esse tratamento com Python, veja a [Etapa 2](../2-Estagio-II-6o-periodo-2024-2/).
