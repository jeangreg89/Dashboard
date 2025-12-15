  Xbox Game Pass Subscriptions Sales Dashboard

Este projeto apresenta um dashboard interativo para análise das vendas e assinaturas do Xbox Game Pass, utilizando dados simulados de assinantes, planos e valores de receita. O objetivo é fornecer uma visão clara dos principais indicadores de desempenho (KPIs), distribuição de planos e evolução temporal das assinaturas.



Dados Utilizados

O dataset contém informações detalhadas sobre cada assinante, incluindo:

- Subscriber ID → Identificador único do assinante  
- Name → Nome do assinante  
- Plan → Tipo de plano (Core, Standard, Ultimate)  
- Start Date → Data de início da assinatura  
- Auto Renewal → Status de renovação automática (Yes/No)  
- Subscription Price → Valor da assinatura principal  
- Subscription Type → Frequência (Mensal, Trimestral, Anual)  
- EA Play Season Pass → Inclusão do passe EA Play (Yes/No)  
- EA Play Season Pass Price → Valor do passe EA Play  
- Minecraft Season Pass → Inclusão do passe Minecraft (Yes/No)  
- Minecraft Season Pass Price → Valor do passe Minecraft  
- Coupon Value → Valor de desconto aplicado  
- Total Value → Receita líquida final por assinante  



 🎯 Principais KPIs

O dashboard calcula e exibe:

- Receita Total  
- Número de Assinantes Ativos  
- Taxa de Renovação Automática  
- Distribuição por Tipo de Plano (Mensal, Trimestral, Anual)  
- Top Assinantes por Valor Total



  Visualizações

O dashboard inclui:

- Cards de KPIs → Receita total,  taxa de renovação  
- Gráfico de Barras → Receita por tipo de plano  
- Tabela Dinâmica → Ranking dos top assinantes por valor total  
- Gráfico de Barras → Ranking dos top assinantes por valor total    




Instruções de Reprodução

 1. Usando Excel
1. Abra o arquivo `Dashboard Jean.xlsx`.  
2. Vá até a aba Bases para visualizar os dados brutos.  
3. Use Tabelas Dinâmicas para calcular KPIs e criar gráficos.  
4. Personalize com segmentadores (Subscription Type, Auto Renewal, Start Date).  

 2. Usando Excel
1. Importe o arquivo `Dashboard Jean.xlsx`.  
2. Crie medidas como:

   Receita Total = SUM([Total Value])
   Nº Assinantes = COUNTROWS('Assinantes')
   Taxa Renovação = DIVIDE(CALCULATE(COUNTROWS('Assinantes'), 'Assinantes'[Auto Renewal] = "Yes"), COUNTROWS('Assinantes'))
