# Tear Mineiro Analytics — BI, SQL & Machine Learning

Camada analítica e de inteligência de negócio do ecossistema **Tear Mineiro** (integrada ao app de gestão [`tear-mineiro-app`](https://github.com/wbarroso85/tear-mineiro-app) e ao catálogo [`tear-mineiro-catalogo`](https://github.com/wbarroso85/tear-mineiro-catalogo)).

O objetivo deste projeto é transformar os dados operacionais de vendas, estoque, descontos e parcelamentos (armazenados no **Supabase / PostgreSQL**) em indicadores confiáveis de margem real, curva ABC e perfil de clientes.

---

## 📊 O que foi construído

* **Modelagem SQL (`sql/01_views_analytics.sql`):** Views analíticas no PostgreSQL para consolidação de faturamento bruto, lucro líquido, margem real (%), ticket médio e acompanhamento de parcelas (recebido vs. em aberto).
* **Dashboard Executivo (Looker Studio):** Painel focado em tomada de decisão — substituindo controles manuais em planilha por indicadores em tempo real.
  * 🔗 **Link do Dashboard:** *(colar link público do Looker Studio)*
  * ![Print do Dashboard](caminho-do-print-dashboard.png)
* **Análise Exploratória & Clusterização em Python (`notebooks/`):** Notebook em `pandas` e `scikit-learn` aplicando **K-Means** sobre dados anonimizados/simulados para segmentar perfis de compra (à vista, parcelado recorrente e compras com desconto).

---

## 🔒 Governança e LGPD

Nenhuma informação pessoal identificável (nome, telefone, endereço ou documento de clientes) é exposta neste repositório ou enviada para análises de Machine Learning. As views analíticas e os exemplos em Python utilizam exclusivamente **IDs anonimizados / dados simulados**.

---

## 🤖 Uso de IA no Desenvolvimento

Projeto construído em nível júnior com apoio de **IA generativa como copiloto** para estruturar queries SQL, organizar o notebook em Python e acelerar o layout do painel. A definição das regras de negócio (cálculo de margem real, descontos, brindes e fluxo de parcelas), a validação dos números e os cuidados com LGPD foram conduzidos diretamente por mim.

---

## 🛠️ Stack

* **Banco de Dados / SQL:** PostgreSQL (Supabase)
* **Visualização (BI):** Google Looker Studio
* **Ciência de Dados / ML:** Python (`pandas`, `scikit-learn`, `matplotlib`)
