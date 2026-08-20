# 📊 Monitor de Preços de E-commerce (Python + Web Scraping)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AqueleG/monitor-precos-python/blob/main/Monitor_Precos_Ecommerce.ipynb)

Automatação em Python desenvolvida para realizar o scraping de produtos em e-commerce, higienizar dados de preços utilizando Expressões Regulares (Regex) e exportar relatórios organizados em formato Excel para análise comercial.

---

## 🛠️ Tecnologias Utilizadas

- **Requests**: Requisição HTTP para recolha do código HTML da página.
- **BeautifulSoup4**: Parseamento e localização dos elementos de títulos e preços.
- **Re (Regex)**: Limpeza e padronização de strings de valores numéricos.
- **Pandas**: Estruturação dos dados e exportação para `.xlsx`.

---

## 🚀 Funcionalidades

- Acesso automático a páginas de produtos.
- Extração de título e preço em tempo real.
- Tratamento de caracteres especiais e conversão de moeda.
- Geração de planilha Excel prontas para uso por equipas de vendas/compras.

---

## 👨‍💻 Como Executar

1. Clica no botão **Open in Colab** no topo deste documento para rodar o código diretamente no navegador.
2. Executa as células sequencialmente no Google Colab.
3. O ficheiro de saída `monitor_precos.xlsx` será gerado na pasta de arquivos da sessão.
