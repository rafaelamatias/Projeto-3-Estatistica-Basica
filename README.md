# 🧠 Projeto: Fundamentos da Descoberta de Dados  
**Curso:** Profissão Cientista de Dados  
**Módulo:** 13 — Fundamentos da Descoberta de Dados  
**Ferramentas utilizadas:** Python | Pandas | Matplotlib | Plotly | Google Colab  

---

## 🧾 Descrição do Projeto  
Este projeto tem como objetivo aplicar os principais conceitos de **estatística descritiva** e **visualização de dados** em um conjunto de dados reais, simulando uma análise exploratória de produtos de um supermercado no Chile.  

A base de dados contém informações sobre **preços normais, descontos e categorias de produtos**, permitindo identificar padrões de comportamento, discrepâncias e tendências entre diferentes tipos de mercadorias.

O projeto foi desenvolvido no **Google Colab** e finalizado para publicação no **GitHub**, consolidando os aprendizados do módulo sobre descoberta de dados.

---

## 📊 Etapas do Projeto

### 1️⃣ Leitura e inspeção dos dados  
- Importação do arquivo CSV com `pandas`.  
- Verificação das primeiras linhas e tipos de dados.  

### 2️⃣ Análise estatística  
- Cálculo da **média** e **mediana** dos preços (`Preco_Normal`) por categoria.  
- Identificação de categorias com médias acima ou abaixo da mediana.  
- Cálculo do **desvio padrão** por categoria para analisar a dispersão dos preços.  
- Interpretação do comportamento da média e mediana nas categorias com maior variação de preços.  

### 3️⃣ Visualizações gráficas  
- 📦 **Boxplot:** distribuição dos preços normais para a categoria com maior desvio padrão, destacando a presença de **outliers**.  
- 📉 **Gráfico de barras:** média de descontos por categoria, com `matplotlib`.  
- 🌎 **Treemap interativo:** visualização hierárquica com `plotly.express`, agrupando os dados por **categoria e marca**, mostrando a média de descontos.  
