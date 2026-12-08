# Índice técnico de implementação e evidências

**Integração de dados do SIH/SUS e do CNES no Distrito Federal — TCC de Sistemas de Informação (UDF)**

[Repositório do projeto](https://github.com/maumas201/tcc-bi-hospitais-df-final) · [Revisão avaliada](https://github.com/maumas201/tcc-bi-hospitais-df-final/tree/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b) · [Índice original de evidências](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/indice_evidencias.md) · [Matriz de testes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/matriz_testes.csv)

Índice de navegação complementar para os códigos, dados agregados e registros de avaliação publicados no repositório original. Os links de implementação apontam para a revisão avaliada e os intervalos de linhas relevantes; a documentação complementar aponta para os arquivos publicados em `main`. Não representa uma nova execução ou alteração do protótipo.

## Resultados centrais

| Medida | Resultado |
|---|---:|
| Arquivos DBC / competências | 39 / 13 |
| Registros de AIH conservados | 265.907 |
| Valor aprovado conservado | R$ 469.282.753,25 |
| Pares estabelecimento–competência conferidos | 427 |
| Pares com divergência interna | 0 |
| Testes de regressão aprovados | 7 |
| Comparações de indicadores sem divergência | 6.832 |
| Tabelas reconstruídas | 5 de 5 |
| Diferença líquida painel − TABNET | 20 registros / R$ 45.805,79 |

[Núcleo e integração](#1-fontes-preparação-e-integração) · [Conservação e regressão](#2-conservação-e-testes) · [Reprodutibilidade](#3-rastreabilidade-e-reprodutibilidade) · [Indicadores e TABNET](#4-indicadores-e-conciliação-externa) · [Aplicação](#5-aplicação-e-interface) · [Avaliação complementar](#6-avaliação-complementar)

## 1. Fontes, preparação e integração

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Aquisição — RD, ST e LT | [serie.py · aquisição](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/serie.py#L28-L75) | [Manifesto de 39 DBC](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv) | 13 competências (06/2025–06/2026); coleta registrada em 23/11/2026. |
| Conversão DBC → DBF | [analisar.py · leitura](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L24-L42) | [Reconstrução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md) | Conversão, conferência de cabeçalho e leitura de registros. |
| Chave composta e campos | [core.py · KEY / REQUIRED](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L5-L11) | [Tabela integrada](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | CNES + competência; 9 campos RD, 3 ST, 7 LT. |
| Padronização e validação | [core.py · prepare()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L58-L104) | [Auditoria RD](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_elegibilidade_rd.csv) · [Auditoria LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_leitos.csv) | Zeros à esquerda, competência, território, domínios e granularidade. |
| ST — unicidade cadastral | [core.py · validação ST](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L94-L103) · [Junção ST](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L143-L146) | [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | CNES/competência únicos no ST; correspondência cadastral da produção via juncao_st. Não fornece os nomes exibidos. |
| Agregação RD | [summary()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L105-L126) · [production()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L128-L133) | [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | Contagem e medidas de produção por CNES e competência. |
| Agregação LT | [beds()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L134-L142) | [Auditoria LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_leitos.csv) · [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | Soma independente de leitos existentes e SUS; ausência não é zero. |
| Cardinalidade e LEFT JOIN | [integrate()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L143-L155) | [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) | validate='one_to_one' exige chaves únicas em ambos os lados; LEFT preserva a produção. |
| Estudo-piloto — junção direta | [pilot()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L156-L178) | [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv) | Jun/2025: 21.120 registros → 307.232 linhas (14,547×); valor indevido R$ 546.774.647,83. Integração correta: 32 chaves e R$ 33.972.979,19. |


## 2. Conservação e testes

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Conversão monetária | [cents() / strict_sum()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L36-L57) | [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) | Valores em centavos inteiros; ausência não se transforma em zero. |
| Conservação global | [integrate() · verificações](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L148-L155) | [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv) | 265.907 registros e R$ 469.282.753,25 preservados. |
| Conservação por chave | [auditoria.py · conferir_chaves()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/auditoria.py#L6-L31) · [Chamada da auditoria](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L59-L77) | [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) | 427 chaves; zero diferenças. Recálculo independente das funções de agregação. |
| Regressão — suíte completa | [test_conservacao_serie.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L10-L57) | [Log detalhado — 7 testes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) · [Log Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/verificacao_windows.txt) | 7 casos aprovados; código de saída 0 no registro. |
| Erros compensados no total | [test_erros_compensados_no_total](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L11-L18) | [Log de regressão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) | R$ 10 + R$ 20 vs R$ 11 + R$ 19; total igual, auditoria detecta erro por unidade. |
| Perda e duplicação de chave | [test_unidade_perdida / test_chave_repetida](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L19-L22) | [Log de regressão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) | Exceções esperadas nos cenários sintéticos. |
| Cobertura, falha e retomada | [test_cobertura_prevista / test_falha_retomada_e_integridade](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L27-L42) | [Log de regressão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) | 39 combinações esperadas; falha e reuso simulados; alteração rejeitada. |
| Denominador zero e ausente | [test_ausente_e_zero](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tests/test_conservacao_serie.py#L44-L57) · [Cálculo da razão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L143-L147) | [Resultado P2](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/resultado_p2.txt) · [Log de regressão](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/04_regressao_detalhada.txt) | Razão indisponível nos dois casos; estoque zero distinto de ausente. |
| Execução automatizada integrada | [verificar.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/verificar.py#L11-L28) | [Execução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/verificacao_windows.txt) · [Aplicação e TABNET](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/05_aplicacao_e_tabnet.txt) | Executa os testes da aplicação, P2, especialidades, regressão e comparação mensal. |


## 3. Rastreabilidade e reprodutibilidade

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| SHA-256 | [hash_arquivo()](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/serie.py#L19-L21) · [Registro na coleta](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/serie.py#L54-L56) | [Manifesto](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/manifesto_publico.csv) | Impressão digital do conteúdo; não comprova validade científica nem horário por si só. |
| Integridade antes/depois | [Conferência inicial](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L44-L58) · [Conferência final](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L78-L85) | [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv) | 39 arquivos conferidos com os hashes esperados. |
| Reconstrução integral | [analisar.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/analisar.py#L44-L85) · [especialidades.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/especialidades.py#L29-L59) · [conferir_reconstrucao.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/conferir_reconstrucao.py#L6-L25) | [Windows — cinco tabelas](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md) · [Linux — cinco tabelas](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/03_comparacao.txt) | 39 DBC históricos; cabeçalhos, ordem e valores de cinco CSV coincidem. Não é reprodução externa independente. |
| Ambiente e revisão | [Procedimento de reprodução](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/docs/reproducao.md) | [Registro Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/registro_execucao.md) · [Ambiente Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/ambiente.json) | Windows 11, Python 3.12.10, PowerShell 5.1; revisão avaliada identificada. |
| Comparação entre ambientes | [Auditoria complementar](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L76-L146) | [Comparação SHA-256 dos relatórios](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/comparacao_ambientes_verificada.csv) | Quatro relatórios de auditoria coincidem byte a byte em Windows e Linux. |


## 4. Indicadores e conciliação externa

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Recálculo independente — indicadores | [auditar.py · comparação](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L76-L83) · [Regras e cálculos](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L101-L146) | [6.832 comparações](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/validacao_indicadores.csv) · [Log Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria-20261126-151130.log) | 427 pares × 16 campos, zero divergências; tolerância absoluta 1e-8. |
| Repetições de N_AIH | [Validação RD](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L58-L79) · [Auditoria RD](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/auditar.py#L101-L117) | [Análise de repetições](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/analise_repeticoes_aih.csv) | 143 ocorrências excedentes por identificador dentro das competências; não excluir automaticamente. |
| Leitos cadastrados | [Validação LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L81-L96) · [Somas LT](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/tccbi/core.py#L134-L142) | [auditoria_leitos.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/auditoria_leitos.csv) | 7.305 linhas LT; unicidade do grão examinado, não de camas físicas. |
| Especialidades | [especialidades.py · contagem e conferência](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/processamento/especialidades.py#L45-L59) | [especialidades.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/especialidades.csv) · [Reconstrução Windows](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/windows/reconstrucao_integral.md) | 1.222 grupos; 265.907 registros distribuídos, conferidos por chave. |
| Conciliação TABNET | [importar_tabnet.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conciliacao/importar_tabnet.py#L1-L41) · [comparar_tabnet.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conciliacao/comparar_tabnet.py#L13-L32) | [comparacao_tabnet.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/comparacao_tabnet.csv) · [Exportações preservadas](https://github.com/maumas201/tcc-bi-hospitais-df-final/tree/main/versao_avaliada/conciliacao/) | Diferença líquida de 20 registros e R$ 45.805,79. Causa indeterminada; conservação interna não implica equivalência externa. |
| Regras e conceitos | [Fichas técnicas](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/indicadores/README.md) | [Fundamentação e requisitos](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/metodologia/README.md) | Registros de AIH não equivalem a pacientes únicos; razão AIH/leitos SUS não equivale a ocupação. |


## 5. Aplicação e interface

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Leitura e filtros | [app.py · cache, leitura e filtros](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L13-L47) | [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) · [nomes_consultados.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/nomes_consultados.csv) | CSV agregados lidos localmente; CNES e competência tratados como texto. |
| Visão geral | [app.py · métricas e gráficos](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L48-L67) | [conferir_app.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conferir_app.py#L7-L28) · [Galeria](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/galeria.md) | Contagem e valor aprovado, série mensal conforme filtros. |
| Estabelecimentos e exportação | [app.py · unidade e download](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L68-L109) | [Exportação Região Leste](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/interface/estabelecimentos.csv) · [Resultado P2](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/resultado_p2.txt) | Ranking, leitos, razão, permanência, especialidades e CSV filtrado. |
| Cenário P2 — razão AIH/leito SUS | [testar_p2.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/testar_p2.py#L11-L48) | [resultado_p2.txt](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/resultado_p2.txt) | Região Leste out–dez/2025: 4,63; 4,45; 5,54. |
| Distribuição por especialidade | [conferir_visual.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/conferir_visual.py#L1-L19) · [app.py](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L104-L109) | [Log da aplicação](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/evidencias/evidencias_reexecucao/05_aplicacao_e_tabnet.txt) | Cinco categorias e 1.138 registros no caso Região Leste out/2025. |
| Qualidade e rastreabilidade | [app.py · conservação](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L110-L122) · [TABNET e hashes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/09f2817ca8a9d60fe1cfa21656f9b7f8a931a76b/versao_avaliada/app.py#L123-L158) | [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) · [comparacao_tabnet.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/comparacao_tabnet.csv) · [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv) | Conservação no recorte; comparação TABNET distrital; exibição dos hashes registrados (não nova leitura dos DBC). |


## 6. Avaliação complementar

| Etapa / verificação | Implementação | Evidência / saída | Resultado e alcance |
|---|---|---|---|
| Desempenho | [medir_desempenho_tcc.py · cronômetro](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/medir_desempenho_tcc.py#L20-L44) | [9 medições](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/desempenho/desempenho.csv) · [Método](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/desempenho/metodo.json) | Medianas AppTest: 1,239 s inicial; 0,044 s filtro mensal; 0,045 s unidade. Sem teste de carga, rede ou navegador. |
| Acessibilidade | [Protocolo e inspeção manual](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/interface/avaliacao_acessibilidade.md) | [Captura de contraste](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/interface/inspecao_contraste.png) | Seis tarefas de teclado concluídas após reteste; contraste amostral 3,69:1 inferior a 4,5:1. Avaliação não exaustiva. |
| Rastreabilidade metodológica | [Metodologia e requisitos](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/metodologia/README.md) | [Matriz de testes](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/validacao/matriz_testes.csv) | Personas documentais hipotéticas; sem validação com usuários externos. |
| Demonstração | [Guia da aplicação](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/README.md) | [Galeria](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/galeria.md) · [Vídeo MP4](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/docs/video/demonstracao.mp4) | Protótipo local e evidências visuais. |


## Arquivos de saída e auxiliares

| Arquivo | Granularidade / finalidade |
|---|---|
| [painel.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/painel.csv) | CNES × competência; tabela analítica principal. |
| [conservacao.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/conservacao.csv) | CNES × competência; contagens e centavos antes/depois. |
| [especialidades.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/especialidades.csv) | CNES × competência × ESPEC; distribuição de registros. |
| [mensal.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/conciliacao/dados/mensal.csv) | Competência; resultados da integração e da junção direta experimental. |
| [hashes.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/hashes.csv) | Arquivo de origem; SHA-256 esperado, antes e depois. |
| [comparacao_tabnet.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/comparacao_tabnet.csv) | Competência × medida; referência externa e diferenças. |
| [nomes_consultados.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/nomes_consultados.csv) | Identificação de exibição dos estabelecimentos. |
| [dominio_espec.csv](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/dados/dominio_espec.csv) | Códigos e descrições de especialidade. |
| [requirements.txt](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/requirements.txt) | Dependências da aplicação. |
| [requirements.txt — processamento](https://github.com/maumas201/tcc-bi-hospitais-df-final/blob/main/versao_avaliada/processamento/requirements.txt) | Dependências da preparação dos dados. |

## Execução local

A partir de `versao_avaliada`, com o ambiente Python já preparado:

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

```powershell
.\.venv\Scripts\python.exe verificar.py
```

O painel utiliza os CSV agregados publicados, sem depender de nova aquisição de DBC. A reconstrução integral exige a coleta histórica preservada e os requisitos do processamento. Os registros e as saídas aqui referenciados são os existentes no projeto original.

