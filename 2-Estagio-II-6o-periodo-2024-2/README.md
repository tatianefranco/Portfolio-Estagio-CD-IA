# Etapa 2 – Estágio Supervisionado II (6º período, 2024/2)

## Objetivo

Automatizar a preparação dos dados da pesquisa de cultura de dados com **Python**, e integrar os resultados ao **Power BI**, substituindo o trabalho manual feito no Excel na etapa anterior.

## O que foi feito

1. **Ambiente de desenvolvimento:** criei um ambiente virtual (`projeto_estagio_virtual`) no VS Code, para isolar as dependências do projeto.
2. **Bibliotecas:** instalei pandas, numpy, openpyxl, matplotlib, jupyter e pymysql.
3. **ETL em Python:** o script lê as abas da planilha exportada do Microsoft Forms (indicadores e três dimensões) em DataFrames separados.
4. **Tabelas para o Power BI:** o script gera sete DataFrames:
   - total de respostas;
   - total de respostas por área;
   - totais por ferramenta;
   - tempo de empresa;
   - média das notas por pergunta;
   - média das notas por área;
   - média geral das notas.
5. **Prévia no VS Code:** antes de levar para o Power BI, gerei três gráficos com matplotlib (respostas por área, distribuição por tempo de empresa e média das notas por área), para conferir inconsistências.
6. **Integração com o Power BI:** em *Obter dados → Script do Python*, colei o script no Power BI, que executa o código e importa os DataFrames.
7. **Dashboards:** montei duas páginas com radar, barras, pizza e indicadores de nota geral e respondentes.

## Principais resultados

- **Nota geral: 3,97** e **45 respondentes**.
- Oportunidades por seção: *quem são os líderes* (4,2), *o que valorizamos* (4,1), *quem somos* (4,1), *conscientes no uso de dados* (3,9) e *como nos comportamos* (3,7).
- O Power BI passou a atualizar os indicadores a partir do script, sem recriar tabelas manualmente.

## Imagens

| Visão | Arquivo |
|---|---|
| Dashboard, página 1 (radar e nota geral) | [01-dashboard-cultura-dados-pagina1.png](./imagens/01-dashboard-cultura-dados-pagina1.png) |
| Dashboard, página 2 (oportunidades e distribuições) | [02-dashboard-cultura-dados-pagina2.png](./imagens/02-dashboard-cultura-dados-pagina2.png) |
| Gráficos gerados no Python | [03-graficos-matplotlib-resultados.png](./imagens/03-graficos-matplotlib-resultados.png) |
| Script integrado ao Power BI | [04-power-bi-script-python.png](./imagens/04-power-bi-script-python.png) |
| Saída do script no VS Code | [05-vscode-saida-dataframes.png](./imagens/05-vscode-saida-dataframes.png) |

## Ferramentas

Python, pandas, numpy, openpyxl, matplotlib, VS Code, Power BI Desktop, Git e GitHub Copilot (para estudo de código).

## Aprendizados

Python deixou o processo mais rápido e reproduzível do que o Excel, e facilitou a manutenção. Esta etapa também preparou o caminho para a integração com Big Data, abordada na [Etapa 3](../3-Estagio-III-7o-periodo-2025-1/).
