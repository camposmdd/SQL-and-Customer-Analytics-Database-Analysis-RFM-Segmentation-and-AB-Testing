# 🧪 Projeto de Teste A/B — Loja Online Internacional  

Este projeto analisa dois **testes A/B** conduzidos por uma loja online internacional, com foco em entender o impacto de alterações no **funil de conversão de usuários**.  

Um dos testes (`recommender_system_test`) foi iniciado mas **abandonado pelo analista anterior**, enquanto outro (`interface_eu_test`) seguiu em andamento e foi analisado com mais profundidade.  

---

## 🧩 Testes Conduzidos  

### 1. `recommender_system_test` (teste abandonado)  
- **Objetivo:** avaliar o impacto da introdução de um **sistema de recomendação melhorado**.  
- **Grupos:**  
  - A (controle)  
  - B (grupo de teste)  
- **Período:**  
  - Início: 07-12-2020  
  - Captação de novos usuários até: 21-12-2020  
  - Encerramento: 01-01-2021  
- **Público:** 15% de novos usuários da região da UE  
- **Métrica de sucesso:**  
  - Aumento de pelo menos **+10% em cada etapa do funil**:  
    - Visualização de produto (`product_page`)  
    - Adição ao carrinho (`product_cart`)  
    - Compra (`purchase`)  
- **Tamanho esperado da amostra:** ~6.000 participantes  

### 2. `interface_eu_test` (teste vigente)  
- **Objetivo:** avaliar mudanças de **interface direcionadas a usuários da região da União Europeia (EU)**.  
- **Grupos:**  
  - A (controle)  
  - B (grupo de teste)  
- **Público:** exclusivamente usuários da **Europa (EU)**.  

---

## 📊 Descrição dos Dados  

Os dados utilizados neste projeto estão disponíveis no diretório `/datasets/`:  

1. **`ab_project_marketing_events_us.csv`** — calendário de eventos de marketing de 2020  
   - `name` — nome do evento  
   - `regions` — regiões da campanha  
   - `start_dt`, `finish_dt` — período do evento  

2. **`final_ab_new_users_upd_us.csv`** — novos usuários cadastrados (07–21 dez 2020)  
   - `user_id` — identificador único  
   - `first_date` — data de cadastro  
   - `region` — região do usuário  
   - `device` — dispositivo utilizado no cadastro  

3. **`final_ab_events_upd_us.csv`** — log de eventos dos usuários (07-12-2020 a 01-01-2021)  
   - `user_id` — identificador único  
   - `event_dt` — data e hora do evento  
   - `event_name` — tipo de evento (`product_page`, `product_cart`, `purchase`)  
   - `details` — informações adicionais (ex.: valor do pedido em USD)  

4. **`final_ab_participants_upd_us.csv`** — participantes dos experimentos  
   - `user_id` — identificador único  
   - `ab_test` — nome do teste (`recommender_system_test` ou `interface_eu_test`)  
   - `group` — grupo A ou B  

---

## 🚀 Etapas da Análise  

1. **Definição dos Objetivos**  
   - Identificar se mudanças no sistema de recomendação ou na interface impactam a conversão.  

2. **Pré-processamento dos Dados**  
   - Limpeza, junção e validação de consistência.  

3. **Análise Exploratória de Dados (EDA)**  
   - Distribuição de participantes por grupo e região.  
   - Distribuição de eventos por usuário e por data.  
   - Identificação de particularidades que possam afetar a validade dos testes.  

4. **Avaliação dos Resultados**  
   - Aplicação de **testes estatísticos (z-test)** para verificar diferenças significativas.  

5. **Conclusões e Recomendações de Negócio**  

---

## 📈 Resultados Esperados  

- Verificar se o **Grupo B supera o Grupo A** nas taxas de conversão.  
- Avaliar se a meta de **+10% em cada etapa do funil** foi alcançada no `recommender_system_test`.  
- Determinar a efetividade do `interface_eu_test` para usuários da União Europeia.  
- Fornecer **recomendações sobre a adoção ou não das mudanças propostas**.  

---
