# Dados públicos do Ceará

Processos, dados e indicadores para enxergar onde um serviço público não está chegando.

## Problema

Dado público desorganizado esconde quem ficou de fora. Na Prefeitura de Uruburetama, ao digitalizar o Cadastro Único de ~1.000 famílias em 38 bairros, o dado organizado revelou 207 pessoas com direito ao Bolsa Família sem receber e 86 pessoas com deficiência fora do BPC.

A pergunta deste projeto é simples: com base pública, onde estão as maiores lacunas de cobertura no Ceará — por município, bairro e perfil?

## Método

1. Coletar bases públicas e registrar fonte, data e dicionário de campos.
2. Limpar e padronizar com Python: duplicados, nulos, códigos de município e bairro.
3. Modelar tabelas de fato e dimensão (Star Schema) para consulta repetível.
4. Consultar com SQL e conferir cada número contra a base de origem.
5. Publicar indicadores com definição, período e limitação — sem número solto.

## SQL

Consultas analíticas de cobertura, por exemplo:

```sql
SELECT
  municipio,
  COUNT(*) AS familias_cadastradas,
  SUM(CASE WHEN recebe_beneficio THEN 1 ELSE 0 END) AS familias_atendidas,
  ROUND(100.0 * SUM(CASE WHEN recebe_beneficio THEN 1 ELSE 0 END) / COUNT(*), 1) AS cobertura_pct
FROM fato_cadastro
GROUP BY municipio
ORDER BY cobertura_pct ASC;
```

## Indicadores

- Cobertura: famílias atendidas / famílias cadastradas, por município e bairro.
- Lacuna: cadastrados com perfil elegível e sem benefício.
- Qualidade do dado: % de registros nulos, duplicados e sem código territorial.
- Tempo: dias entre cadastro, conferência e atendimento, quando a base permitir.

## Recomendação

Começar pelo município ou bairro com maior lacuna absoluta, não só percentual. Conferir a lista nominal na operação, corrigir o cadastro e medir de novo no ciclo seguinte. Indicador sem dono e sem data de revisão vira enfeite.

## Limitações

Este repositório usa apenas dados públicos ou sintéticos. Nenhum dado pessoal é publicado. Resultado de base pública indica onde olhar; a decisão final exige conferência na operação.

---
João Luis Feitosa Leite — Analista de Processos | Dados | Automação | IA Aplicada a Operações
