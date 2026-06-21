# EduMetrics - Observatorio Educacional

Dashboard interativo para analise de indicadores educacionais, investimentos publicos e infraestrutura escolar no Brasil.

## Visao geral

O **EduMetrics** cruza dados de educacao, investimento e infraestrutura para apoiar analises sobre desempenho escolar e gestao publica. O projeto transforma bases abertas em visualizacoes navegaveis, metricas comparativas e insights para tomada de decisao.

O painel foi construido com foco em clareza, comparacao entre municipios e exploracao de indicadores como IDEB, SAEB, matriculas, investimentos e estrutura das escolas.

## Destaques

- Dashboard com KPIs educacionais
- Mapas interativos de escolas
- Comparativo entre municipios
- Analise de infraestrutura escolar
- Series historicas de investimento
- Tabelas filtraveis e visualizacoes dinamicas

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Chart.js
- Leaflet
- Python
- Pandas

## Fontes de dados

- INEP
- FNDE/SIOPE
- IBGE

## Estrutura sugerida

```text
.
├── index.html
├── EduMetrics/
│   ├── data/
│   ├── assets/
│   └── fotos/
├── Tratamento_Dados/
│   ├── gerar_base_unificada.py
│   └── bases tratadas
└── README.md
```

## Como executar

```bash
git clone https://github.com/GFTECH05/edumetrics-observatorio-educacional.git
cd edumetrics-observatorio-educacional
python -m http.server 8080
```

Depois acesse:

```text
http://localhost:8080
```

## Aprendizados

- Integracao de bases publicas heterogeneas
- Tratamento e organizacao de dados educacionais
- Criacao de visualizacoes interativas
- Comunicacao de indicadores para publico tecnico e nao tecnico

## Autor

Gabriel Santos - [GFTECH05](https://github.com/GFTECH05)
