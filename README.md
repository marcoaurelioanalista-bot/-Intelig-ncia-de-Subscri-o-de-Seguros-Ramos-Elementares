# Inteligência de Assinatura de Seguros Ramos Elementares


**Business Intelligence aplicado à Subscrição de Seguros**

## Sobre
Case de portfólio com dados 100% sintéticos para demonstrar como análise de riscos, subscrição, eficiência operacional e experiência do corretor podem ser acompanhadas por indicadores e dashboards.

Ramos contemplados: Residencial, Empresarial e Garantia Locatícia.

## Problema de negócio
Operações de seguros precisam equilibrar qualidade técnica do risco, velocidade de análise, redução de pendências, sustentabilidade da carteira e conversão comercial.

## Objetivos
- Monitorar taxa de aceitação e conversão.
- Avaliar prêmio proposto e emitido.
- Explorar frequência/valor de sinistros.
- Identificar gargalos de análise e pendências.
- Comparar resultados por ramo, região, canal e classe de risco.

## Tecnologias
SQL Server | Python | pandas | Power BI | Excel | Git/GitHub

## Estrutura
```text
InsuranceUnderwritingIntelligence/
├── data/                 # CSVs sintéticos
├── sql/                  # DDL, carga, KPIs e views
├── python/               # análise exploratória e notebook
├── powerbi/              # medidas DAX e guia de dashboard
├── docs/                 # regras de negócio e metodologia
├── images/               # capturas do dashboard (adicionar após montar)
└── README.md
```

## Como executar
### 1. Python
```bash
pip install -r requirements.txt
python python/analysis.py
```
Para explorar o notebook:
```bash
jupyter notebook python/exploratory_analysis.ipynb
```

### 2. SQL Server
1. Abra `sql/01_create_database_and_tables.sql` no SSMS e execute.
2. Execute `sql/00_create_staging_tables.sql` para criar as tabelas de importação.
3. Importe os CSVs para as tabelas staging `stg_propostas`, `stg_apolices`, `stg_sinistros` e `stg_movimentacoes`.
3. Execute `sql/02_load_from_staging.sql`.
4. Execute `sql/03_kpi_queries.sql` e `sql/04_views.sql`.

**Atenção:** crie as tabelas staging com os nomes e colunas idênticos aos cabeçalhos dos CSVs antes de executar a carga.

### 3. Power BI
Siga `powerbi/GUIA_POWER_BI.md` e utilize as medidas em `powerbi/medidas_dax.dax`. O arquivo `.pbix` deve ser salvo pelo Power BI Desktop após importar e modelar os dados.

## Indicadores principais
- Taxa de aceitação = propostas aceitas / propostas decididas.
- Conversão = apólices emitidas / propostas aceitas.
- Tempo médio de análise = média das horas de análise.
- Pendências médias = média de pendências por proposta.
- Índice exploratório de sinistros/prêmio = valor de sinistros / prêmio emitido.

## Metodologia e limitações
Todos os registros são artificiais. O índice de sinistros sobre prêmio emitido é exploratório e **não equivale à sinistralidade técnica**. Para cálculo técnico, seriam necessários prêmio ganho, período de competência, reservas, IBNR e critérios contábeis/atuariais consistentes. Não use este dataset para decisões reais.

## Como apresentar em entrevista
"Desenvolvi um case de Insurance Analytics com dados sintéticos, conectando subscrição, backoffice e sinistros. Modelei os dados, criei consultas SQL e medidas de negócio, explorei os indicadores com Python e desenhei um dashboard para apoiar a análise de aceitação, conversão e eficiência operacional. O diferencial foi aplicar minha experiência no mercado segurador à construção de uma solução analítica."

## Autor
Profissional com experiência em análise de riscos, operações e atendimento no mercado segurador, em desenvolvimento de competências em Business Intelligence e Análise de Dados.

**Temas:** Insurance Analytics · Underwriting · Risk Management · Business Intelligence · SQL Server · Python · Power BI
