# Power BI Dashboard — IBM Employee Attrition Analysis  

Este projeto foi desenvolvido com o objetivo de analisar, visualizar e apresentar de forma clara e interativa os principais indicadores relacionados à rotatividade de funcionários na IBM, permitindo identificar padrões e fatores que influenciam o desligamento de colaboradores.  

Utilizei o **Power BI** para transformar os dados brutos em um painel executivo moderno e funcional, possibilitando uma leitura rápida por parte de gestores de RH e equipes de People Analytics.  

**[Clique aqui para visualizar o Dashboard no Power BI](https://app.powerbi.com/view?r=eyJrIjoiMDY2YTNjNmItNDNjMC00YTMyLTgwMDMtYmY4ZDg4MWJlYTk2IiwidCI6Ijc5YzcwOGI2LWRkODMtNDgwYS04ZDNkLTI5YTYyZTg3N2IyMSJ9&pageName=aaa6ed3fb422a178533d)**  

---

## Objetivo  
Criar um dashboard interativo para monitorar o índice de turnover da empresa e apoiar a tomada de decisão em estratégias de retenção de talentos, com foco em:  

- Percentual de rotatividade total e por departamento  
- Perfil dos funcionários desligados (idade, nível de escolaridade, cargo, estado civil)  
- Impacto do trabalho em horas extras no desligamento  
- Distribuição geográfica e por área de atuação  
- Correlação entre satisfação no trabalho, equilíbrio vida-trabalho e desligamento  

---

## Ferramentas utilizadas  
- **Power BI Desktop**  
- Segmentações hierárquicas, drill-through e botões de navegação  
- Medidas DAX para cálculo de métricas personalizadas (% Turnover, % Overtime, Idade Média, etc.)  
- Gráficos de barras, linhas, donut, área, KPIs e tabelas dinâmicas  
- Parâmetros e botões para navegação entre páginas  

---

## Funcionalidades e Destaques  

### Página 1 – Visão Geral  
- KPIs com **Total de Funcionários**, **Total de Desligamentos**, **% Turnover**, **Idade Média** e **Anos Médios na Empresa**  
- Turnover por Departamento  
- Distribuição de Funcionários por Idade e Distância de Casa  
- Satisfação no Trabalho e Equilíbrio Vida-Trabalho  
- Distribuição por Gênero e Status de Horas Extras (Overtime)  
- Botão de navegação para detalhes  

### Página 2 – Detalhes  
- Distribuição por Frequência de Viagem a Trabalho, Escolaridade e Nível de Cargo  
- Comparativo Overtime (Sim/Não) para desligados  
- Distribuição por Estado Civil  
- Tabela detalhada com **Departamento**, **Funcionários Totais**, **Total de Desligamentos**, **% Turnover** e **Renda Mensal Total**  

---

## Organização do Modelo  
- **Tabela Fato:** `ibm_final` (dados dos funcionários e desligamentos)  
- **Medidas DAX** organizadas para métricas de turnover, overtime e indicadores demográficos  
- Segmentações visuais para filtros dinâmicos por cargo, departamento e atributos do colaborador  

---

## Insights Relevantes  
- O departamento de **Research & Development** concentra a maior parte dos desligamentos.  
- Funcionários que realizam **horas extras** têm maior percentual de saída em comparação aos que não fazem.  
- Colaboradores com menor tempo de empresa tendem a sair mais rapidamente.  
- Níveis de satisfação mais baixos se correlacionam com maior turnover.  
