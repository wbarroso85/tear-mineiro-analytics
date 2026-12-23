# Tear Mineiro Analytics — BI & SQL

Camada analítica do ecossistema **Tear Mineiro**, integrada ao app de gestão ([`tear-mineiro-app`](https://github.com/wbarroso85/tear-mineiro-app)) e ao catálogo público ([`tear-mineiro-catalogo`](https://github.com/wbarroso85/tear-mineiro-catalogo)).

O objetivo deste projeto é transformar os dados operacionais de vendas, estoque, descontos, brindes (CMV) e parcelamentos (armazenados no **Supabase / PostgreSQL**) em indicadores confiáveis para tomada de decisão.

---

## 📊 O que foi construído

* **Modelagem SQL (`sql/`):** Views analíticas no PostgreSQL (`vw_vendas_bi`, `vw_itens_bi` e `vw_recebiveis_bi`) para consolidação de faturamento final, lucro líquido, margem real (%), ticket médio, desempenho por produto e aging de recebíveis.
* **Dashboard Executivo (Looker Studio):** Painel focado em visão de negócio — substituindo controles manuais em planilha por indicadores claros:
  * **KPIs no topo:** Faturamento Final, Lucro Líquido, Margem Real (%), Ticket Médio e % de vendas quitadas.
  * **Análise temporal e de portfólio:** Evolução mensal (Faturamento vs. Lucro) e Top 10 produtos por lucro.
  * **Visão de crédito/recebíveis:** Distribuição de parcelas (A Vencer vs. Quitadas) e tabela de desempenho por produto com receita, CMV, lucro e margem.
  * 🔗 **Dashboard Interativo (Looker Studio):** [Acessar Painel Executivo Tear Mineiro](https://datastudio.google.com/s/g1ttbma-kPs)
  * ![Print do Dashboard](Captura%20de%20tela%202026-12-23%20152114.png)

---

## 🔒 Governança e LGPD

Nenhuma informação pessoal identificável (nome, telefone, endereço ou documento de clientes) é exposta neste repositório ou enviada para a camada analítica. As views SQL e o dashboard operam exclusivamente com **dados anonimizados**.

---

## 🤖 Uso de IA no Desenvolvimento

Projeto construído em nível júnior com apoio de **IA generativa como copiloto** para estruturar queries SQL, organizar o layout do painel e acelerar a documentação. A definição das regras de negócio (cálculo de margem real, descontos, brindes e fluxo de parcelas), a validação dos números e os cuidados com LGPD foram conduzidos diretamente por mim.

---

## 🛠️ Stack

* **Banco de Dados / SQL:** PostgreSQL (Supabase)
* **Visualização (BI):** Google Looker Studio
* **Versionamento:** Git & GitHub
