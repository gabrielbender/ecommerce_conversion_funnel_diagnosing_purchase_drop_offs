# Dicionário de métricas — Funil de conversão de e-commerce

## 1. Objetivo

Este documento define as métricas utilizadas no projeto **Diagnóstico do funil de conversão de um e-commerce**. O objetivo é garantir que consultas SQL, dashboard e case de portfólio usem as mesmas regras de cálculo.

O funil responde à pergunta:

> Em qual etapa da jornada de compra ocorre a maior perda de sessões e quais segmentos concentram esse abandono?

## 2. Escopo da análise

| Item | Definição |
|---|---|
| Fonte | Dataset público do GA4 no BigQuery |
| Tabela | `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*` |
| Período | 1º de novembro de 2020 a 31 de janeiro de 2021 |
| Unidade de análise | Sessão |
| Identificador da sessão | Concatenação de `user_pseudo_id` e `ga_session_id` |
| Tipo de funil | Fechado e sequencial |
| Segmentos principais | Data, dispositivo, país, origem e mídia |
| Receita | `ecommerce.purchase_revenue` |

## 3. Regras do funil

As etapas são avaliadas dentro da mesma sessão e nesta ordem:

1. `session_start`
2. `view_item`
3. `add_to_cart`
4. `begin_checkout`
5. `purchase`

Uma sessão só alcança determinada etapa quando:

- contém o evento correspondente;
- contém todas as etapas anteriores;
- os eventos ocorreram na ordem definida;
- possui `user_pseudo_id` e `ga_session_id` válidos.

Exemplo: uma sessão com `view_item` e `purchase`, mas sem `add_to_cart` e `begin_checkout`, não é contada como compra no funil fechado. O evento pode ser registrado nas verificações de qualidade, mas não entra na métrica **Sessões com compra**.

## 4. Métricas de volume

| Métrica | Nome técnico | Definição | Fórmula conceitual |
|---|---|---|---|
| Sessões | `sessions` | Sessões válidas que possuem `session_start`. | Contagem distinta de `session_id` |
| Sessões com visualização de produto | `view_item_sessions` | Sessões que alcançaram `view_item` após `session_start`. | Contagem de sessões com `reached_view_item = TRUE` |
| Sessões com adição ao carrinho | `add_to_cart_sessions` | Sessões que alcançaram `add_to_cart` após visualização de produto. | Contagem de sessões com `reached_add_to_cart = TRUE` |
| Sessões com início de checkout | `begin_checkout_sessions` | Sessões que alcançaram `begin_checkout` após adição ao carrinho. | Contagem de sessões com `reached_begin_checkout = TRUE` |
| Sessões com compra | `purchase_sessions` | Sessões que alcançaram `purchase` depois de todas as etapas anteriores. | Contagem de sessões com `reached_purchase = TRUE` |
| Eventos de compra | `purchase_events` | Quantidade de eventos `purchase` nas sessões que concluíram o funil. | Soma dos eventos `purchase` nas sessões convertidas |
| Transações distintas | `distinct_transactions` | Quantidade de IDs de transação únicos e não nulos nas sessões que concluíram o funil. | `COUNT(DISTINCT transaction_id)` |

## 5. Métricas de conversão

| Métrica | Definição | Fórmula |
|---|---|---|
| Conversão geral | Proporção de sessões iniciadas que concluíram todas as etapas do funil. | Sessões com compra ÷ Sessões |
| Sessão → Visualização | Proporção de sessões que chegaram a uma página de produto. | Sessões com visualização ÷ Sessões |
| Visualização → Carrinho | Proporção das sessões com visualização que adicionaram um produto ao carrinho. | Sessões com carrinho ÷ Sessões com visualização |
| Carrinho → Checkout | Proporção das sessões com carrinho que iniciaram o checkout. | Sessões com checkout ÷ Sessões com carrinho |
| Checkout → Compra | Proporção das sessões com checkout que concluíram a compra. | Sessões com compra ÷ Sessões com checkout |

As métricas devem ser apresentadas como percentual. Quando o denominador for zero, o resultado deve ser `NULL`/em branco, e não zero.

## 6. Métricas de abandono

| Métrica | Definição | Fórmula |
|---|---|---|
| Abandono após visualização | Sessões que visualizaram produto, mas não chegaram ao carrinho. | 1 − Visualização → Carrinho |
| Abandono após carrinho | Sessões que chegaram ao carrinho, mas não iniciaram checkout. | 1 − Carrinho → Checkout |
| Abandono após checkout | Sessões que iniciaram checkout, mas não concluíram compra. | 1 − Checkout → Compra |
| Perda absoluta da etapa | Número de sessões perdidas entre duas etapas consecutivas. | Sessões da etapa atual − Sessões da etapa seguinte |

**Observação:** a maior perda absoluta e a maior taxa de abandono podem ocorrer em etapas diferentes. Ambas devem ser consideradas na priorização.

## 7. Métricas financeiras

| Métrica | Nome técnico | Definição | Fórmula |
|---|---|---|---|
| Receita | `purchase_revenue` | Soma da receita registrada nos eventos de compra pertencentes às sessões que concluíram o funil. | Soma de `ecommerce.purchase_revenue` |
| Ticket médio | `average_order_value` | Receita média por transação distinta. | Receita ÷ Transações distintas |
| Receita por sessão | `revenue_per_session` | Receita gerada, em média, por sessão iniciada. | Receita ÷ Sessões |

Valores nulos de receita são tratados como zero para agregação. O ticket médio só deve ser calculado quando houver pelo menos uma transação distinta.

## 8. Dimensões de segmentação

| Dimensão | Campo | Uso | Limitação |
|---|---|---|---|
| Data da sessão | `session_date` | Tendência diária ou agregação mensal. | Derivada da menor data registrada na sessão. |
| Categoria do dispositivo | `device.category` | Comparar desktop, mobile e tablet. | Não identifica modelo ou qualidade da conexão. |
| País | `geo.country` | Identificar diferenças geográficas. | Dados podem ser ofuscados ou ausentes. |
| Origem do primeiro usuário | `traffic_source.source` | Comparar a fonte que originalmente adquiriu o usuário. | Não representa necessariamente a origem da sessão atual. |
| Mídia do primeiro usuário | `traffic_source.medium` | Agrupar tipos de aquisição inicial. | Não representa necessariamente a mídia da sessão atual. |

Valores ausentes de origem e mídia são agrupados como `(direct/unknown)` e `(none/unknown)` para permanecerem visíveis na análise.

## 9. Critérios de inclusão e exclusão

### Incluídas

- Sessões entre `2020-11-01` e `2021-01-31`.
- Sessões com `session_start`.
- Sessões com identificador válido formado por `user_pseudo_id` e `ga_session_id`.
- Eventos das cinco etapas principais do funil.

### Excluídas do funil fechado

- Sessões sem `session_start`.
- Eventos sem `user_pseudo_id` ou `ga_session_id`.
- Etapas registradas fora da ordem esperada.
- Compras sem as etapas anteriores na mesma sessão.

Eventos excluídos do funil não devem ser apagados da investigação: eles precisam aparecer na análise de qualidade dos dados.

## 10. Verificações de qualidade

Antes de publicar os resultados, verificar:

- percentual de eventos sem `user_pseudo_id`;
- percentual de eventos sem `ga_session_id`;
- eventos `purchase` sem `transaction_id`;
- IDs de transação repetidos;
- valores nulos ou negativos de receita;
- sessões com compra sem checkout;
- sessões com etapas fora da ordem;
- diferença entre o funil aberto e o funil fechado;
- segmentos com volume insuficiente para comparação.

Para rankings de segmentos, aplicar um volume mínimo de **100 sessões**, salvo quando houver justificativa documentada para outro limite.

## 11. Limitações metodológicas

- O dataset é público, amostral e ofuscado; não representa integralmente a operação real da loja.
- O modelo usa a primeira ocorrência de cada etapa dentro da sessão. Caminhos com repetição ou retorno a etapas anteriores não são totalmente representados.
- `traffic_source.source` e `traffic_source.medium` descrevem a aquisição inicial do usuário, não necessariamente a campanha da sessão analisada.
- A ausência de uma etapa pode indicar abandono real ou falha de instrumentação.
- Diferenças entre segmentos indicam associação, não causalidade.
- Receita e transações são consideradas apenas para sessões que concluíram o funil fechado, portanto podem diferir do total bruto de eventos `purchase` do dataset.

## 12. Interpretação responsável

Os dados permitem identificar **onde** a perda está concentrada, mas não explicam sozinhos **por que** ela ocorre.

Uma conclusão adequada seria:

> Sessões mobile apresentam maior abandono entre checkout e compra. O resultado indica uma oportunidade de investigar o checkout mobile, mas não comprova que a interface causou a diferença.

O próximo passo recomendado é combinar a evidência quantitativa com análise de erros, pesquisa qualitativa ou teste de usabilidade e, depois, validar a solução por experimento controlado.

---

**Versão:** 1.0  
**Projeto:** E-commerce Conversion Funnel  
**Última atualização:** 11 de agosto de 2026
