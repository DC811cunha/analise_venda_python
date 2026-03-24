# 📊 Análise de Vendas com Python

## 🎯 Objetivo
Este projeto simula um cenário real de negócio no qual um analista de dados realiza uma análise exploratória sobre uma base de vendas, com o objetivo de identificar padrões de faturamento, desempenho por categoria, desempenho por região e possíveis oportunidades de melhoria.

---

## 🛠️ Tecnologias utilizadas
- Python
- Pandas
- Matplotlib
- Seaborn
- VS Code

---

## 📁 Estrutura do projeto
```text
analise_venda_python/
├── data/
│   └── vendas.csv
├── imagens/
│   ├── desconto_vs_lucro.png
│   ├── evolucao_vendas_mensais.png
│   ├── faturamento_por_categoria.png
│   ├── faturamento_por_regiao.png
│   └── top_10_produtos.png
├── notebook/
│   └── analise.ipynb
└── README.md
```

## 📊 Análises realizadas
- Leitura e inspeção inicial da base de dados
- Verificação de tipos de dados e valores nulos
- Conversão de colunas de data
- Cálculo de faturamento total e lucro total
- Análise de faturamento por categoria
- Análise de faturamento por região
- Identificação dos 10 produtos mais vendidos
- Análise da evolução mensal de vendas
- Relação entre desconto e lucro

## 🔍 Principais insights encontrados
- O faturamento total da base é de **US$ 2,297,200.86**.
- O lucro total acumulado é de **US$ 286,397.02**.
- A categoria com maior faturamento é **Technology**, com **US$ 836,154.03**.
- A região com maior faturamento é **West**, com **US$ 725,457.82**.
- O produto líder em vendas é **Canon imageCLASS 2200 Advanced Copier**, com **US$ 61,599.82**.
- A análise visual sugere que descontos maiores nem sempre resultam em maior lucro, o que indica a necessidade de avaliar a política comercial.

## 🚀 Como executar
1. Clone ou baixe este repositório.
2. Instale as bibliotecas necessárias:
   ```bash
   pip install pandas matplotlib seaborn notebook
   ```
3. Abra o arquivo `notebook/analise_completa.ipynb` em Jupyter Notebook ou VS Code.
4. Execute as células em ordem.

## ✅ Conclusão
Este projeto demonstra uma análise exploratória de dados aplicada a um cenário de negócio, transformando dados brutos em insights relevantes para tomada de decisão.

O trabalho foi estruturado como peça de portfólio para posições iniciais em análise de dados.
