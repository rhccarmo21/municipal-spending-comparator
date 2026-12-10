# Municipal Spending Comparator

## Project overview

Comparison of Brazilian municipal spending by functional area.

## Research or development question

How can comparable expenditure profiles support municipal benchmarking?

## Objectives and proposed methodology

Harmonize fiscal classifications and denominators; validate comparison outputs against source records.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# 🏛️ Comparador de Gastos Públicos Municipais
Ferramenta para comparar os investimentos públicos entre municípios brasileiros, por área funcional (educação, saúde, segurança etc.), promovendo transparência, accountability e benchmarking entre gestões públicas.

---

## 🎯 Objetivo
- Analisar e comparar os gastos públicos entre diferentes municípios;
- Facilitar o benchmarking entre áreas de gestão como saúde, educação e segurança;
- Apoiar o controle social e a formulação de políticas públicas baseadas em evidências.

---

## 🧰 Tecnologias e Ferramentas
- Python (Pandas, Matplotlib, Seaborn, Plotly)
- Jupyter Notebooks
- Git e GitHub
- Dados abertos do SIOPE, SIOPS, STN e Tesouro Nacional
- Visualizações interativas para comparações municipais

---

## 📁 Estrutura do Projeto municipal-spending-comparator/

├── data/ # Dados brutos e processados

├── notebooks/ # Notebooks de análise e visualização

├── src/ # Scripts auxiliares e funções

├── preprocessing/ # Limpeza e preparação dos dados

├── outputs/ # Gráficos comparativos e tabelas

├── analise/ # Relatórios e interpretações comparativas

├── docs/ # Documentação técnica e metodológica

├── tests/ # Testes dos scripts e funções

├── README.md # Este arquivo

├── requirements.txt # Dependências do projeto

├── .gitignore # Arquivos ignorados pelo Git

└── LICENSE # Licença do projeto



---

## 📊 Fontes de Dados
- STN – Secretaria do Tesouro Nacional
- SIOPE – Sistema de Informações sobre Orçamentos Públicos em Educação
- SIOPS – Sistema de Informações sobre Orçamentos Públicos em Saúde
- IBGE – Informações socioeconômicas complementares

---

## 🔍 Possíveis Perguntas de Pesquisa
- Quais municípios investem proporcionalmente mais em saúde, educação ou segurança?
- Existem padrões de gasto por região, porte populacional ou nível de renda?
- Como os gastos evoluíram nos últimos anos em diferentes áreas funcionais?
- Que municípios podem servir de referência (benchmark) em determinada área?

---

## 📌 Status do Projeto
🟢 Em desenvolvimento

---

## 📄 Licença
Este projeto está licenciado sob os termos da **MIT License**.
