# 📉 Análise Econômica: Salário Mínimo vs. Custo de Vida (2000-2025)

![Python](https://img.shields.io/badge/Python-3.12-blue) ![Pandas](https://img.shields.io/badge/Pandas-ETL-green) ![Status](https://img.shields.io/badge/Status-Finalizado-success)

## 🎯 Sobre o Projeto
Este projeto de Ciência de Dados investiga a evolução do **Poder de Compra Real** do trabalhador brasileiro ao longo de 25 anos. Cruzamos dados do Salário Mínimo Nominal com o custo histórico da Cesta Básica (DIEESE) em diferentes regiões do país.

O objetivo foi responder: **Como crises econômicas, políticas e logísticas impactaram a capacidade do brasileiro de se alimentar?**

---

## 📊 Principais Resultados e Visualizações

### 1. O "Abismo Salarial"
A primeira análise compara o Salário Mínimo Oficial (o que ganhamos) com o Salário Mínimo Necessário calculado pelo DIEESE (o que deveríamos ganhar).
> **Insight:** Observa-se um descolamento brutal a partir da pandemia (2020), onde a inflação dos alimentos cresceu em ritmo muito superior aos reajustes salariais.

![Abismo Salarial](imagens/abismo_salarial.png)

### 2. Da Fragilidade Logística ao Colapso Pandêmico
A análise temporal revela dois momentos distintos de crise:
1.  **O Alerta (2018):** A Greve dos Caminhoneiros funcionou como um "teste de estresse", gerando uma queda súbita no poder de compra e expondo a fragilidade logística do país.
2.  **O Colapso (2020-2022):** O que era instabilidade tornou-se crise estrutural com a COVID-19. Diferente da greve (que foi rápida), a pandemia gerou uma **depressão sustentada** na curva, onde o trabalhador perdeu poder de compra mês a mês por mais de dois anos, sem recuperação imediata.

![Crises e Poder de Compra](imagens/crises_poder_compra.png)

### 3. O Custo da Vida em Horas de Trabalho
Talvez a métrica mais alarmante: Quantas horas de uma jornada mensal (220h) são gastas apenas para comprar a Cesta Básica?
> **Insight:** Em 2022 (pico inflacionário pós-Covid), o trabalhador de São Paulo precisou trabalhar cerca de **140 horas** (quase 65% do mês) apenas para comer, retornando a patamares de dificuldade vistos no início dos anos 2000.

![Gráfico Horas de Trabalho](imagens/grafico_hora_trabalho.png)

---

## 📂 Estrutura do Repositório

```text
PROJETOS/
├── dados/
│   └── dados_dieese.xlsx       # Base de dados tratada (Fonte: DIEESE/IPEADATA)
├── imagens/
│   ├── abismo_salarial.png     # Gráfico comparativo Nominal vs Necessário
│   ├── crises_poder_compra.png # Linha do tempo com eventos marcantes
│   └── grafico_hora_trabalho.png # Análise de horas trabalhadas
├── analise_cesta.ipynb         # Notebook com todo o código (ETL e Visualização)
├── requirements.txt            # Lista de bibliotecas utilizadas
└── README.md                   # Documentação do projeto

### 🛠️ Tecnologias Utilizadas
Python 3.12

Pandas: Limpeza, tratamento de dados e Feature Engineering.

Matplotlib & Seaborn: Visualização de dados e Storytelling.

Excel: Fonte de dados bruta.
