<div align="center">
  <a href="#english-version"><img src="https://flagcdn.com/16x12/us.png" alt="US"> English Version</a> | <a href="#versao-em-portugues"><img src="https://flagcdn.com/16x12/br.png" alt="BR"> Versão em Português</a>
</div>

<a name="english-version"></a>
# 🏭 Manufacturing Downtime & Operational Efficiency — Power BI

[![Live Dashboard](https://img.shields.io/badge/Power_BI-Live_Dashboard-2ea44f?style=for-the-badge&logo=powerbi)](https://app.powerbi.com/view?r=eyJrIjoiNDc3MmRmZTAtMTk1MS00Y2YwLWI5NWUtZTZhM2Q3NzU2MDA5IiwidCI6ImYyOWU0MDQ5LTM2YjctNDIxMC04NDhmLWE2YTYxMWI5M2FjZCJ9)

## 📋 Project Overview
This end-to-end Business Intelligence project monitors production line efficiency and analyzes downtime bottlenecks across a manufacturing bottling plant. The objective is to identify root causes of machine inactivity, measure line availability, and evaluate human vs. mechanical failure impacts to support continuous operational improvement.

### 📊 Dashboard Preview
![Manufacturing Downtime Dashboard](Images/dashboard_downtime.png)

> 🔗 **[Click here to explore the interactive live dashboard](https://app.powerbi.com/view?r=eyJrIjoiNDc3MmRmZTAtMTk1MS00Y2YwLWI5NWUtZTZhM2Q3NzU2MDA5IiwidCI6ImYyOWU0MDQ5LTM2YjctNDIxMC04NDhmLWE2YTYxMWI5M2FjZCJ9)**

---

## 💡 Key Operational Insights
* **Line Availability & Lost Time:** Out of **64.3 scheduled hours**, the production line experienced **23.1 hours of downtime**, resulting in an overall **Line Availability of 64%**.
* **Top 3 Bottlenecks (Pareto Focus):** **Machine adjustment** (5.5h), **Machine failure** (4.2h), and **Inventory shortage** (3.8h) represent the primary drivers of production loss, accounting for over 58% of total downtime.
* **Human Error Impact:** **56%** of all downtime hours (**12.9h**) were caused by **Operator Error**, highlighting a clear opportunity for targeted operator training and standardized setup procedures.
* **Weekly & Operator Patterns:** Downtime peaks at the start of the week (**Monday**, 7.8h) and gradually decreases toward Saturday, while operator performance remains relatively balanced across shifts (ranging from 4.6h to 6.8h).

---

## 🛠️ Tools & Techniques Applied
* **Power Query (ETL):** Header promotion, unpivoting cross-tabulated downtime factor matrices, custom M-code duration calculations handling overnight shifts, and localization of downtime descriptions.
* **Data Modeling & DAX:** Snowflake schema modeling with a custom DAX Calendar table (`dCalendario`), dynamic `RANKX` conditional formatting for Top 3 bottleneck highlighting, and KPI measures (Availability %, Scheduled/Downtime Hours, Operator Error %).
* **Data Storytelling & UI Design:** Custom industrial dark-mode layout designed in **PowerPoint** (1920x1080px) using a slate, industrial blue, and safety orange alert palette.

---

## 📂 Repository Structure
* `Data/`: Raw manufacturing productivity and downtime dataset.
* `Dashboard/`: Native Power BI file (`.pbix`).
* `Images/`: High-resolution dashboard screenshots.

---
---

<a name="versao-em-portugues"></a>
# 🏭 Eficiência Operacional & Análise de Paradas (Downtime) — Power BI

[![Dashboard Interativo](https://img.shields.io/badge/Power_BI-Live_Dashboard-2ea44f?style=for-the-badge&logo=powerbi)](https://app.powerbi.com/view?r=eyJrIjoiNDc3MmRmZTAtMTk1MS00Y2YwLWI5NWUtZTZhM2Q3NzU2MDA5IiwidCI6ImYyOWU0MDQ5LTM2YjctNDIxMC04NDhmLWE2YTYxMWI5M2FjZCJ9)


## 📋 Visão Geral do Projeto
Este projeto de Business Intelligence de ponta a ponta monitora a eficiência operacional e analisa os gargalos de parada (*downtime*) em uma linha de produção industrial de envase. O objetivo é identificar as causas raízes de inatividade das máquinas, mensurar a disponibilidade da linha e avaliar o impacto de falhas operacionais versus mecânicas para apoiar ações de melhoria contínua.

### 📊 Visualização do Dashboard
![Dashboard Eficiência Operacional](Images/dashboard_downtime.png)

> 🔗 **[Clique aqui para explorar o dashboard interativo ao vivo](https://app.powerbi.com/view?r=eyJrIjoiNDc3MmRmZTAtMTk1MS00Y2YwLWI5NWUtZTZhM2Q3NzU2MDA5IiwidCI6ImYyOWU0MDQ5LTM2YjctNDIxMC04NDhmLWE2YTYxMWI5M2FjZCJ9)**

---

## 💡 Principais Insights Operacionais
* **Disponibilidade e Tempo Perdido:** De um total de **64,3 horas programadas**, a linha registrou **23,1 horas paradas**, resultando em uma **Disponibilidade da Linha de 64%**.
* **Top 3 Gargalos (Foco de Pareto):** **Ajuste de máquina** (5,5h), **Falha de máquina** (4,2h) e **Falta de estoque** (3,8h) concentram a maior parte das perdas produtivas, somando mais de 58% de todo o tempo ocioso.
* **Impacto de Erro Operacional:** **56%** do tempo total de parada (**12,9h**) teve origem em **Erro de Operador**, evidenciando uma oportunidade clara de treinamento técnico e padronização de setup.
* **Comportamento Semanal e por Operador:** O volume de paradas atinge o pico no início da semana (**segunda-feira**, com 7,8h) e reduz gradualmente até sábado, enquanto a distribuição entre os operadores mantém equilíbrio entre 4,6h e 6,8h.

---

## 🛠️ Ferramentas e Técnicas Aplicadas
* **Power Query (ETL):** Promoção de cabeçalhos, despivoteamento (*Unpivot*) de matrizes de fatores de parada, cálculo de duração em código M tratando viradas de turno e padronização de descrições.
* **Modelagem de Dados e DAX:** Modelagem dimensional com tabela calendário personalizada (`dCalendario`), formatação condicional dinâmica via `RANKX` para destaque automático dos Top 3 gargalos e medidas de disponibilidade e impacto operacional.
* **Storytelling de Dados e Design UI:** Layout industrial em *dark mode* desenhado no **PowerPoint** (1920x1080px), utilizando contraste entre azul industrial e laranja segurança para leitura executiva imediata.

---

## 📂 Estrutura do Repositório
* `Data/`: Base de dados bruta de produtividade e paradas.
* `Dashboard/`: Arquivo original do Power BI (`.pbix`).
* `Images/`: Capturas de tela do painel em alta resolução.
