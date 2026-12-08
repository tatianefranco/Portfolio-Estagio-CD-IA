# Etapa 3 – Estágio Supervisionado III (7º período, 2025/1)

## Objetivo

Acompanhar a **qualidade dos dados** de uma plataforma corporativa, por meio de um **Motor de Qualidade de Dados** que mede automaticamente cinco dimensões: temporalidade, consistência, completude, unicidade e acurácia.

## Papel

Atuei como **Governante de Dados**: entendi as regras de negócio, fiz a homologação funcional das entregas, interpretei os resultados gerados pelos engenheiros de dados e construí os dashboards no Power BI.

## Dimensões de qualidade

| Dimensão | O que mede | Situação no relatório |
|---|---|---|
| Temporalidade | Se as cargas chegaram no prazo e representam o tempo correto | Entregue na Fase 1 |
| Consistência | Coerência entre valores relacionados em tabelas diferentes | Entregue na Fase 1 |
| Completude | Se os campos obrigatórios estão preenchidos | Em desenvolvimento |
| Unicidade | Se há registros duplicados nas chaves naturais ou compostas | Em desenvolvimento |
| Acurácia | Se os valores seguem regras de negócio e padrões (como CPF e CNPJ) | Em desenvolvimento |

## O que foi feito

1. **Fase 1 (dados e regras):** a equipe técnica desenvolveu, com o apoio do meu levantamento funcional, as dimensões de temporalidade e consistência. A temporalidade usa datas de carga e ingestão. A consistência compara chaves de referência, calcula o percentual de conformidade e classifica os resultados em níveis (Alto, Médio e Baixo).
2. **Fase 2 (Power BI conectado ao Databricks):** conectei o Power BI Desktop ao SQL Warehouse do Databricks, com autenticação por token, para consumir as tabelas de qualidade publicadas no Unity Catalog. Assim, o acesso ficou governado e centralizado.
3. **Fase 3 (dashboards e faixas de qualidade):** criei medidas em DAX, como total de registros analisados, registros conformes por dimensão e percentual de conformidade, com filtros por catálogo, schema e tabela. A visualização por faixas de qualidade estava em desenvolvimento no período do relatório.

## Principais resultados

- Painel de acompanhamento das dimensões de temporalidade e consistência, com visões por catálogo, camada, schema e tabela.
- Identificação de pontos críticos para priorizar ações corretivas.
- Base para a evolução do motor com as dimensões restantes até o fim do ano.

## Ferramentas

Databricks (SQL Warehouse e Unity Catalog), Azure Data Factory, Power BI Desktop, DAX, Python e SQL.

## Imagens

Os dashboards deste período não foram publicados aqui, porque mostram dados e identificadores internos da plataforma. Esta pasta reúne apenas o resumo da etapa.

## Próximo passo

A etapa seguinte tratou da cultura e da comunicação sobre governança de dados, veja a [Etapa 4](../4-Estagio-IV-8o-periodo-2025-2/).
