# Estado atual do projeto Cadência

Última atualização: 15 de setembro de 2026.

Este é o documento principal de continuidade. Ele registra o que está implementado, validado, publicado e pendente. Não incluir senhas, tokens, chaves de API ou conteúdo de arquivos `.env`.

## Resumo executivo

O MVP de ciclismo está em produção real e foi validado no navegador e em um celular. O fluxo de cadastro, confirmação de e-mail, perfil, geração e ativação de plano, execução, feedback, adaptação, histórico, evolução e logout está funcionando.

O motor atual é determinístico (`rules-v1`), baseado em regras explícitas e referências científicas. A camada opcional de IA explicativa foi preparada no backend, validada por uma rota remota protegida e preparada para uso local com Ollama. O padrão do código continua desligado; na produção, o Worker remoto está temporariamente selecionado como provedor para evitar consumo elevado da VPS.

### Estado canônico publicado — 15 de setembro de 2026

- O escopo do Cadência está encerrado em ciclismo. Corrida e musculação serão produtos separados e não são pendências deste repositório.
- A versão funcional publicada é `0.32.0`, incluindo questionário adaptativo, contexto seguro ampliado do perfil/ciclismo e indicadores observacionais de evolução.
- As migrações `000001` a `000030` estão aplicadas na produção. O backup preventivo deste deploy é `cadencia-20260915T113044Z.dump`.
- `/health`, `/ready`, frontend público, API pública e os quatro serviços da composição Docker foram validados após o deploy. A leitura autenticada de `GET /v1/plans/current` foi validada em deploys anteriores e ainda precisa de conferência manual nesta publicação.
- O MVP de ciclismo está implementado e validado. O que permanece é operação e evolução controlada: feedback real e resumo semanal, cópia externa de backups, hardening da VPS, correção gradual do lint e coleta longitudinal antes de dar autoridade adicional aos shadows.

### Configurações da conta — publicada na versão `0.31.0`

- A rota frontend `/configuracoes` foi implementada com acesso ao perfil, status do e-mail e encerramento definitivo da conta.
- O `DELETE /v1/auth/account` exige a senha atual e a confirmação `ENCERRAR CONTA`, remove o usuário em uma operação atômica e invalida o cookie da sessão.
- O teste transacional `database/tests/account_deletion.sql` confirmou a remoção em cascata de todos os dados pessoais existentes no schema. Não foi criada migração nova.
- A interface possui layout responsivo e acesso compacto no cabeçalho mobile. A validação manual de desktop/mobile e de encerramento com conta descartável foi concluída antes da publicação.

### Entrega publicada na versão `0.32.0` — questionário e contexto seguro

- O checkout adiciona o contrato `cycling-onboarding-v2`, consultável em `GET /v1/onboarding/questionnaire`; a tela usa seus gates condicionais para exibir segurança, potência e evento, sem criar modalidades fora do escopo de ciclismo.
- Perfil, segurança e contexto de ciclismo receberam campos opcionais validados; medidas corporais são somente contexto e não alteram automaticamente a prescrição. Rotina sedentária ou ocasional bloqueia qualidade, e objetivo secundário apenas desempata opções já elegíveis.
- A evolução passa a expor objetivos observados em 28 dias, carga sessão-RPE e velocidade média calculada quando há duração e distância reais. Não há porcentagem inventada, diagnóstico ou estimativa de desempenho.
- A migração aditiva `000030_profile_safety_context` foi aplicada na produção pelo perfil `maintenance` após backup verificável. `go test ./...`, `go vet ./...`, `npm run build`, a fixture SQL transacional, a conferência do schema, o teste autenticado do questionário e `scripts/test-local-visual.ps1` passaram no ambiente local. O smoke test visual cobriu `/perfil` em mobile/desktop, `/plano` em mobile com a auditoria expandida e `/evolucao` em mobile; as capturas foram inspecionadas. A conta temporária foi removida pela API, conferida no banco e os artefatos temporários foram limpos. O pacote foi publicado no commit `95f2c27`; a leitura autenticada de `/v1/plans/current` desta publicação ainda precisa de conferência manual.

### Deploy da versão `0.32.0` — 15 de setembro de 2026

- O checkout da VPS `/home/ubuntu/apps/cadencia` foi atualizado por fast-forward de `52fef2a` para `95f2c27`, sem alterações locais.
- O backup preventivo foi criado e verificado com `pg_restore --list`: `cadencia-20260915T113044Z.dump`.
- A migração `000030_profile_safety_context` foi aplicada pelo perfil Docker `maintenance`; `cadencia_schema_migrations` registra `000030` como a mais recente.
- As imagens `api` e `frontend` foram reconstruídas. API, frontend e Tunnel foram recriados; PostgreSQL permaneceu ativo e saudável.
- Os serviços ficaram saudáveis; a API interna respondeu `{"service":"cadencia-api","status":"ok"}` em `/health` e `{"status":"ready"}` em `/ready`.
- `https://cadencia.devsaulo.com.br` e `https://cadencia-api.devsaulo.com.br/health` retornaram HTTP 200. A versão pública `0.32.0` foi encontrada no HTML do frontend.
- A conferência autenticada de `GET /v1/plans/current` deve ser feita manualmente no navegador autenticado; o controlador de navegador não ficou disponível nesta execução.

### Correção operacional da produção — 14 de setembro de 2026

- A tela de novidades e os endpoints públicos permaneciam disponíveis, mas a conta autenticada recebia `500` em `GET /v1/plans/current`. API, frontend, PostgreSQL, Tunnel, `/health` e `/ready` continuavam saudáveis.
- A causa foi uma defasagem de schema introduzida no último deploy: o código consultava `feedback.satisfaction`, `feedback.terrain` e `feedback.external_conditions`, campos da migração `000023_feedback_context`, enquanto `cadencia_schema_migrations` estava somente até `000021`.
- Foi criado e validado o backup `/var/backups/cadencia/cadencia-20260914T112526Z.dump`. Em seguida, o perfil `maintenance` aplicou em ordem `000022_limitation_context` e `000023_feedback_context`.
- A correção foi confirmada pela presença das três colunas, pelo registro das duas migrações, pelos serviços saudáveis e pelo carregamento do plano na sessão autenticada do navegador. Não houve alteração de prescrição nem geração de plano novo.
- Regra operacional permanente: healthchecks não comprovam compatibilidade do schema. Antes de recriar a API, conferir `cadencia_schema_migrations`, aplicar todos os `.up.sql` pendentes em ordem, validar o registro aplicado e só então executar a checagem autenticada de `/v1/plans/current`.

### Décima sexta fatia de melhorias — distribuição observacional dos estímulos (local)

- Novos rascunhos passam a usar `training-history-v4` e `period-comparison-v2`. Os seis períodos semanais preservam contagem de sessões de qualidade, cobertura de carga, minutos realizados de qualidade, densidade e alta intensidade.
- O bloco `stimulus-distribution-v1` resume a distribuição em 7/14/28/42 dias e observa proximidade entre estímulos por pares em dias consecutivos, menor intervalo e sessão mais recente. O corte operacional é RPE-alvo `>= 6,0` para qualidade e `>= 7,0` para alta intensidade; não representa zona fisiológica.
- Sessões futuras e registros explicitamente inelegíveis pelo `data-integrity-v1` ficam fora. Datas são normalizadas para UTC porque o produto ainda não possui fuso individual. Lacunas de duração/RPE e de datas de qualidade ficam explícitas, sem reclassificar ou apagar atividades.
- `rules-v1` continua sendo a única fonte prescritiva. `mode: observation`, `progression_eligible`, `applied` e `used_for_prescription` não recebem autoridade por causa desta medição; não há mudança visual, release, migração, deploy ou infraestrutura.
- As alterações desta fatia ainda estão no checkout local e aguardam commit autorizado; a produção permanece em `0.20.0` sem essa medição.

Validação desta fatia: `go test -count=1 ./...`, `go vet ./...`, `npm run build`, lint direcionado de `frontend/lib/planning.ts`, validação de referências do OpenAPI, a fixture PostgreSQL somente leitura e `git diff --check` passaram. O lint geral ainda aponta débitos preexistentes em componentes/páginas não tocados nesta fatia. Não é necessário teste no navegador porque nenhum comportamento visível foi alterado.

### Décima sétima fatia de melhorias — gate observacional de distribuição dos estímulos (publicada sem mudança de versão)

- O `rules-v2` e o `rules-v2-adaptation-v1` agora consomem o bloco `stimulus-distribution-v1` em paralelo, sem substituir o `rules-v1`.
- A avaliação observa dois padrões operacionais: pelo menos duas sessões de qualidade nos últimos 7 dias e sessões de qualidade em dias consecutivos dentro dos 42 dias observados. Esses padrões geram `prefer_recovery` somente no shadow; não são diagnóstico nem limiar fisiológico universal.
- Se a cobertura de períodos, datas de qualidade ou consistência estiver incompleta, a progressão shadow fica `not_evaluated`/`defer_progression` e explicita as lacunas. Ausência de sessões de qualidade, com histórico íntegro, não é tratada como bloqueio.
- O `decision_audit` passa a registrar `stimulus_distribution` como dado observado e `stimulus_distribution_gate` como restrição quando o gate é acionado. `progression_eligible`, `applied` e `used_for_prescription` continuam falsos.
- A alteração é somente backend/contrato: não há migração, mudança visual ou nota de versão. O commit `d1cc7e4` foi implantado pelo proprietário; a produção continua na versão visível `0.20.0`.

Validação desta fatia: `go test -count=1 ./...`, `go vet ./...`, `npm run build`, lint direcionado de `frontend/lib/planning.ts` e `git diff --check` passaram. O lint geral mantém apenas pendências preexistentes fora dos arquivos tocados. Não é necessário teste no navegador porque nenhum comportamento visível foi alterado.

### Verificação pós-deploy da fatia shadow

- A tela autenticada `/plano` em produção carregou após o deploy, manteve `Regras V1` como motor visível e não apresentou regressão aparente no fluxo do plano.
- A tentativa de abrir diretamente a rota autenticada da API foi bloqueada pelo cliente do navegador; a tentativa equivalente no PowerShell local falhou na negociação TLS. Portanto, esta sessão confirma o carregamento da aplicação, mas não reivindica uma inspeção independente do JSON de `stimulus_distribution` em produção.
- A validação controlada local confirmou os campos `stimulus_distribution_gate`, `mode: shadow` e `used_for_prescription: false` pelos testes do motor. A inspeção independente do JSON em produção ainda depende de uma requisição da própria sessão autenticada; não é necessário gerar treino artificial nem modificar dados reais.

### Décima oitava fatia de melhorias — auditoria observacional da periodização (publicada sem mudança de versão)

- Cada rascunho passa a registrar `periodization-shadow-v1` no `prescription_snapshot`, resumindo as quatro semanas planejadas, as fases amplas, o volume, a qualidade, a recuperação, os treinos longos, o taper e o espaçamento entre estímulos exigentes.
- O auditor verifica a presença das quatro semanas, a ausência de qualidade na semana de recuperação, a redução do volume dessa semana, a quantidade de sessões de qualidade por semana e o espaçamento entre elas. Lacunas ficam em `missing_data` e incoerências em `data_issues`.
- O resultado é exclusivamente observacional: `mode: shadow`, `progression_eligible: false`, `applied: false` e `used_for_prescription: false`. O `rules-v1`, os treinos gerados, o calendário e o comportamento prescritivo permanecem inalterados.
- Foram adicionadas regressões para ciclo coerente, semanas ausentes, qualidade indevida na recuperação e presença do snapshot sem substituir o `rules-v1`. Não há migração, mudança visual ou atualização de `APP_VERSION`. O commit `b32a3c9` foi publicado após backup e validação operacional; a versão visível permanece `0.20.0`.

Validação desta fatia: `go test -count=1 ./...`, `go vet ./...`, `npm run build`, lint direcionado de `frontend/lib/planning.ts`, validação das referências do OpenAPI e `git diff --check` passaram. A aplicação pública e a API permaneceram saudáveis após o deploy. A inspeção independente do campo autenticado `periodization_shadow` ainda depende de uma requisição da própria sessão do navegador; isso não bloqueia a documentação nem transforma o shadow em prescrição.

### Décima nona fatia de melhorias — seleção observacional de estímulos (publicada sem mudança de versão)

- Cada novo rascunho passa a registrar `stimulus-selection-shadow-v1`, relacionando a necessidade inferida do contexto às famílias de estímulos selecionadas pelo `rules-v1`.
- A auditoria observa proteção/recuperação, aderência, especificidade de evento, progressão de qualidade, estímulos esperados e estímulos selecionados. Incoerências ficam em `data_issues` e não geram troca automática de sessão.
- O resultado permanece `mode: shadow`, com `progression_eligible: false`, `applied: false` e `used_for_prescription: false`. O `rules-v1` continua sendo a única fonte prescritiva.
- O contrato foi atualizado no OpenAPI e no tipo compartilhado do frontend. Não há migração, mudança visual, atualização de `APP_VERSION` ou nota de versão.

Validação local: `go test -count=1 ./...`, `go vet ./...`, `npm run build`, `git diff --check` e referências do OpenAPI passaram. O commit `c5d8822` foi publicado após backup e validação operacional; a versão visível permanece `0.20.0`.

### Vigésima fatia de melhorias — coerência integrada dos shadows (publicada; validada)

- O novo bloco `planning-coherence-shadow-v1` resume periodização, distribuição histórica e seleção de estímulos no mesmo resultado de geração de plano.
- A auditoria registra os estados dos três componentes, verificações de coerência, sinais de densidade e a semana de recuperação. Divergências produzem `observed_mismatch`/`review_coherence`; cobertura insuficiente produz `not_evaluated`/`defer_evaluation`.
- A integração preserva `progression_eligible: false`, `applied: false` e `used_for_prescription: false` em todos os componentes. O `rules-v1` permanece como única fonte prescritiva.
- O contrato foi atualizado no OpenAPI e no tipo compartilhado do frontend. Não há migração, mudança visual, atualização de `APP_VERSION`, release, deploy ou alteração de infraestrutura.

Validação local: `go test -count=1 ./...`, `go vet ./...`, `npm run build`, validação das referências do OpenAPI e `git diff --check` passaram. O commit `f0fec8b` foi publicado após backup preventivo; não houve migração nova, mudança visual ou atualização de versão. API, frontend, PostgreSQL e Tunnel ficaram saudáveis, `/ready` respondeu corretamente e os dois domínios públicos retornaram HTTP 200.

## Repositório e produção

- Repositório: <https://github.com/Saulorangel87/App-de-treino>
- Branch de produção: `master`.
- Frontend: <https://cadencia.devsaulo.com.br>
- API: <https://cadencia-api.devsaulo.com.br>
- VPS: Oracle Cloud, Ubuntu, acesso administrativo por SSH na porta 22.
- Código na VPS: `/home/ubuntu/apps/cadencia`.
- Linha funcional implantada: versão `0.32.0`, incluindo questionário adaptativo, contexto seguro ampliado e indicadores observacionais de evolução.
- O backup preventivo mais recente é `cadencia-20260915T113044Z.dump`. Após a aplicação da migração `000030`, `/health`, `/ready`, os quatro serviços e os dois domínios públicos retornaram estado saudável.
- A leitura autenticada de `GET /v1/plans/current` foi executada com sucesso em deploys anteriores; a conferência autenticada desta publicação permanece manual.
- O arquivo `melhorias.md` foi removido; `planejamento.md` é a única fonte de roadmap ativa.
- O Cloudflare Tunnel dedicado expõe somente frontend e API; o PostgreSQL não possui hostname, rota pública ou porta publicada.

## Estado do checkout local

- A produção está na versão `0.32.0`, com as migrações `000001` a `000030` aplicadas. O questionário adaptativo, o contexto seguro e os indicadores observacionais estão publicados; a conferência autenticada pós-deploy de `/v1/plans/current` permanece como validação manual operacional.
- A sequência recente inclui `49f1dbd` (catálogo de evidências), `4683999` (piloto de estrada), `5fbc668` (adaptação de recuperação), `c768ef7` (nota de atualização), `810183c` (comparação observacional por períodos), `64e554d` (avaliação shadow do `rules-v2`), `2359c3f` (matriz de validação ampliada), `de23add` (avaliação shadow pós-treino), `b6ea8bd` (observação transacional e inicialização local), `9034287` (matriz comparativa), `61d7939` (pin do digest do Tunnel), `1358ac1` (status da versão `0.12.0`), `53cbadc` (acesso ao perfil no mobile), `66f70ed` (decisão do taper pré-prova), `0eb34d6` (implementação local do taper), `01875c9` (piloto local de VO₂max de estrada), `1eab2c8` (piloto local de intervalos curtos), `3b3639a` (exclusão de modalidades fora do produto), `9aff39f` (sincronização documental), `6fdbe45` (estado do catálogo) e o deploy autorizado da versão `0.16.0`.
- As migrações `000015` e `000016`, o catálogo inicial, o protocolo `road_moderate_intervals` e o piloto `xco_aerobic_intervals` foram aplicados e publicados na produção após revisão, backup, validação e autorização explícita.
- Protocolos adicionais continuam exigindo revisão própria de elegibilidade, segurança, evidência e atualização das notas de versão do produto.

### Coerência da precedência dos gates no shadow — versão local (validado; sem publicação)

- A revisão confirmou que sinais protetivos têm precedência sobre conclusão parcial e que uma resposta fácil sem cobertura completa de tolerância permanece `not_evaluated`/`defer_progression`.
- O `decision_audit` agora registra `load_tolerance_gate` também quando a tolerância está incompleta e a candidata é adiada, não apenas quando existe um sinal protetivo. Isso torna explícita a diferença entre proteção observada e evidência ainda insuficiente.
- Foram adicionadas regressões para a precedência entre dor e conclusão parcial e para a preservação do gate de tolerância incompleto. `go test -count=1 ./...`, `go vet ./...` e `git diff --check` passaram.
- A alteração permanece observacional: `rules-v1` continua prescritivo, `progression_eligible`, `applied` e `used_for_prescription` continuam falsos. Não houve migração, mudança visual, atualização de `APP_VERSION`, deploy ou alteração de infraestrutura.

### Consistência transacional da auditoria shadow — versão local (validado; sem publicação)

- A finalização da transação agora reconstrói o `decision_audit` depois de anexar `planned_vs_actual` e depois de registrar uma eventual falha recuperável da consulta histórica.
- Lacunas da comparação planejado versus realizado passam a aparecer também na auditoria consolidada. Quando o histórico não pode ser consultado, `history_query_failed` não é apresentado como dado utilizado e o audit registra `history_query_gate`.
- Foram adicionados testes para a atualização da auditoria após anexar observações e para a não utilização de histórico quando a consulta falha. A suíte Go completa, `go vet`, as fixtures PostgreSQL somente leitura e `git diff --check` passaram.
- A alteração permanece observacional: não muda `rules-v1`, prescrição, interface, `APP_VERSION`, migrações, infraestrutura ou produção.

### Cobertura HTTP do shadow — versão local (validado; sem publicação)

- O endpoint autenticado `GET /v1/plans/current` foi coberto com um plano sintético e confirmou a serialização de `adaptation_shadow`, `planned_vs_actual` e `decision_audit` até o cliente.
- O teste também confirmou que `history_query_gate` e as lacunas observacionais permanecem visíveis e que `used_for_prescription` continua falso.
- Não foi necessário usar conta real, navegador, migração ou alteração de versão. A cobertura é de contrato HTTP e não transforma o shadow em motor prescritivo.

### Matriz final de não autoridade do shadow — versão local (validado; sem publicação)

- A matriz cobre feedback inválido, sinal protetivo, conclusão parcial, evidência incompleta, baixa aderência, histórico inconsistente, integridade da sessão atual e candidata com evidência completa.
- Em todos os cenários, `progression_eligible`, `applied` e `used_for_prescription` permanecem falsos, inclusive no `decision_audit`, e `prescription_isolation_gate` permanece avaliado.
- A suíte Go completa e `go vet` passaram. Esta etapa encerra a revisão técnica local do shadow; progressão em ciclo fechado continua condicionada a dados reais, calibração e nova revisão.

### Deploy da versão `0.20.0` — 13 de setembro de 2026

- O commit `84b653b` foi atualizado na VPS por fast-forward após confirmação do checkout remoto. O backup preventivo `cadencia-20260913T161932Z.dump` foi criado e verificado; as migrações `000020_completion_context` e `000021_post_workout_context` foram aplicadas em ordem.
- As imagens da API e do frontend foram reconstruídas e os dois serviços foram recriados. PostgreSQL e o Cloudflare Tunnel permaneceram ativos; nenhum serviço opcional foi iniciado.
- A API interna respondeu `{"service":"cadencia-api","status":"ok"}` em `/health` e `{"status":"ready"}` em `/ready`. `https://cadencia-api.devsaulo.com.br/health`, `/ready`, `https://cadencia.devsaulo.com.br/` e `/novidades` retornaram HTTP 200. O endpoint autenticado `/v1/plans/current` retornou HTTP 401 sem sessão, conforme esperado.
- O HTML público contém a versão `0.20.0`. A tela de novidades e o contexto de conclusão/feedback pós-treino passam a estar publicados; o `rules-v1` continua sendo o motor prescritivo e o shadow permanece sem autoridade sobre a prescrição.

### Correção de layout e novidades — versão local `0.20.0`

- A barra lateral passou a preservar o tamanho original dos menus e a usar rolagem própria somente quando a altura disponível não comporta todo o conteúdo. O bloco inferior não é comprimido e o rodapé fixo não cobre mais o acesso ao perfil.
- A versão principal do produto foi corrigida para `0.20.0`, mantendo a nota correspondente em `frontend/lib/release.ts`. A validação visual local confirmou o aviso `NOVIDADES · V0.20.0`, a mensagem `Plano explicável` no menu lateral e o rodapé com a versão atual.
- A validação do treino concluído confirmou `planned_vs_actual-v1` com 3 minutos realizados de 31 planejados, `data_issues: []`, `status: observed`, `progression_eligible: false` e `used_for_prescription: false`. O RPE realizado acima do alvo acionou somente a proteção observacional de esforço alto.
- `npm run build` e `git diff --check` passaram. A implementação foi registrada no commit `2828049`; produção permanece em `0.16.0`, sem deploy, migração ou alteração de infraestrutura.

### Filtro de integridade no histórico observado — versão local (validado; sem publicação)

- O `data-integrity-v1` já marcava sessões concluídas como elegíveis ou inelegíveis, mas as consultas de histórico ainda podiam contar uma sessão explicitamente inelegível em sinais agregados de carga, dor, fadiga e recência.
- `backend/internal/repository/planning.go` e `backend/internal/repository/evolution.go` agora filtram sessões com `workouts.explanation.data_integrity.eligible_for_history = false` no resumo observado usado na geração do plano, nas janelas de 7/28/42 dias, nos seis períodos semanais do shadow e nos agregados da tela de Evolução. A aderência planejada continua separada e o registro original não é apagado.
- Treinos legados sem o bloco de integridade permanecem legíveis para não quebrar históricos anteriores; apenas registros que carregam explicitamente `eligible_for_history: false` são excluídos dessas métricas observacionais.
- A fixture de `scripts/test-training-history-query.ps1` passou a incluir uma sessão inelegível e confirmou que ela não contamina minutos, carga session-RPE, dor ou fadiga nas janelas e períodos.
- `go test -count=1 ./...`, `go vet ./...`, `npm run build`, a consulta PostgreSQL somente leitura e `git diff --check` passaram. Não houve migração, mudança visual, atualização de `APP_VERSION`, deploy ou alteração de infraestrutura.

### Consistência temporal do resumo observado — versão local (validado; sem publicação)

- O resumo observado de 28 dias usado para montar o contexto de prontidão agora aceita somente sessões concluídas até `now()`. Isso alinha essa consulta às janelas cumulativas, aos períodos não sobrepostos e à qualidade temporal do histórico.
- Sessões futuras não entram em minutos, RPE médio, fadiga, dor ou cobertura de dados. Sessões explicitamente inelegíveis por `data-integrity-v1` continuam fora; a aderência planejada permanece separada.
- A regressão SQL sintética cobre sessão elegível, sessão inelegível, sessão futura, sessão fora da janela, sessão cancelada e conta sem registros. A validação passou em transação somente leitura; `go test -count=1 ./...`, `go vet ./...` e `git diff --check` também passaram.
- Esta é uma correção somente de backend e teste: não muda interface, `rules-v1`, migração, release, infraestrutura ou produção. O próximo passo é revisar os agregados observacionais restantes com a mesma referência temporal, sem transferir autoridade ao `rules-v2`.

### Consistência temporal da tela de Evolução — versão local (validado; sem publicação)

- Os agregados da Evolução agora descartam sessões concluídas ou canceladas no futuro do relógio do banco, preservando somente eventos já ocorridos.
- O resumo total, o agrupamento semanal, a lista de sessões recentes e os check-ins exibidos na Evolução usam a mesma barreira temporal. O filtro de integridade continua aplicado às sessões realizadas e a conta de outro atleta permanece isolada.
- `scripts/test-evolution-queries.ps1` executa as quatro consultas reais com CTEs sintéticas em transação somente leitura e confirmou a exclusão de sessões futuras, cancelamento futuro, check-in futuro e dados de outro atleta.
- Esta fatia é somente de backend e testes: não altera interface, `rules-v1`, migração, release, infraestrutura ou produção. O próximo passo é revisar os demais agregados observacionais e manter qualquer evolução prescritiva no shadow até haver evidência suficiente.

### Integração do gate de tolerância no shadow — versão local (validado; sem publicação)

- O `rules-v2-adaptation-v1` agora trata o resultado protetivo de `load-tolerance-v1` como gate efetivo da própria avaliação shadow. Um esforço acima do alvo no período mais recente não pode coexistir com uma candidata de progressão baseada apenas na sessão atual.
- O motivo `recent_above_target_rpe` passa a aparecer na decisão shadow e `load_tolerance_gate` fica listado entre as regras avaliadas. `rules-v1`, o trigger SQL e a prescrição ativa permanecem inalterados.
- A matriz comparativa recebeu o cenário de resposta fácil atual com esforço acima do alvo recente e confirmou `protective_signal`/`prefer_recovery`, mantendo `progression_eligible`, `applied` e `used_for_prescription` como `false`.
- Os testes direcionados de planejamento, repositório e HTTP, `go vet` e `git diff --check` passaram. Não houve mudança visual, migração, release, infraestrutura ou deploy; não é necessário teste no navegador nesta fatia.

### Coerência da conclusão parcial no shadow — versão local (validado; sem publicação)

- O `rules-v2-adaptation-v1` agora avalia explicitamente `completion_status` antes de considerar uma candidata de progressão. Após priorizar sinais protetivos reais, uma sessão `partial` fica como `not_evaluated`/`defer_progression` com o motivo `partial_completion`.
- A decisão não transforma falta de tempo, interrupção ou outra conclusão parcial em sinal fisiológico de recuperação; apenas impede que a sessão seja confundida com tolerância ao treino completo. O histórico e o `load-tolerance-v1` continuam exigindo feedback completo para evidência de carga tolerada.
- A auditoria passou a registrar `load_tolerance_gate` quando a tolerância observada está protetiva. A matriz automatizada cobre a conclusão parcial e a auditoria do gate; `go test -count=1 ./...`, `go vet` e `git diff --check` passaram.
- Esta é uma correção somente de shadow, testes e documentação: `rules-v1`, trigger, banco, interface, release, migrações, infraestrutura e produção permanecem inalterados.

### Fidelidade da proveniência na auditoria shadow — versão local (validado; sem publicação)

- `adaptation-audit-v1` agora consolida as lacunas dos blocos `post_workout_context`, `load_tolerance` e `planned_vs_actual` quando presentes, sem substituir os dados específicos de cada bloco.
- Os campos básicos entram em `data_used` somente quando o feedback e o RPE passaram pela validação mínima. Feedback inválido não aparece como se tivesse sustentado a avaliação; períodos históricos avaliados ficam identificados como `training_history_periods`.
- Foram adicionados testes para lacunas aninhadas, campos inválidos e registro do gate de tolerância. `go test -count=1 ./...`, `go vet` e `git diff --check` passaram.
- A alteração é somente observacional e documental: `rules-v1`, trigger, banco, interface, release, migrações, infraestrutura e produção permanecem inalterados.

### Coerência da evidência de recuperação por período — versão local (validado; sem publicação)

- A candidata de progressão do `rules-v2-adaptation-v1` agora só avança na avaliação quando `load-tolerance-v1` está em `observation_only`. Isso exige carga, feedback completo e um check-in de recuperação completo em cada um dos dois períodos não sobrepostos.
- Quando a recuperação existe apenas no período anterior, a lacuna do período recente é propagada e o resultado fica `not_evaluated`/`defer_progression`, sem tratar a ausência de registro como diagnóstico ou baixa tolerância.
- Foi adicionada regressão para impedir progressão com recuperação incompleta em um dos períodos. `go test -count=1 ./...`, `go vet` e `git diff --check` passaram.
- Esta alteração é somente de shadow e testes: `rules-v1`, trigger, banco, interface, release, migrações, infraestrutura e produção permanecem inalterados.

### Gate de aderência na progressão shadow — versão local (validado; sem publicação)

- A candidata de progressão agora consulta os dois períodos de evidência e bloqueia quando há sessão prevista perdida (`missed_sessions`) ou treino em andamento vencido (`overdue_in_progress_sessions`). O resultado fica `not_evaluated`/`defer_progression` com `low_adherence`.
- Cancelamentos explícitos continuam separados dos treinos perdidos e não são interpretados isoladamente como baixa aderência. A regra não cria reagendamento, compensação ou alteração no plano ativo.
- Foi adicionada regressão para uma sessão perdida no período recente. `go test -count=1 ./...`, `go vet` e `git diff --check` passaram.
- Esta alteração é somente de shadow e testes: `rules-v1`, trigger, banco, interface, release, migrações, infraestrutura e produção permanecem inalterados.

### Décima quarta fatia de melhorias — taper pré-prova orientado por evento (local)

- O plano local passa a registrar `prescription_snapshot.event_taper` com `taper-v1`. A redução só é prescritiva para evento futuro entre 7 e 21 dias, atleta avançado, avaliação submáxima apta, pelo menos 8 semanas e 3 pedais semanais, sem limitação, dor ou necessidade recente de recuperação.
- Sessões anteriores ao evento e dentro de 14 dias recebem redução de 50% na duração, com mínimo de 20 minutos; frequência, RPE-alvo, semana de recuperação e proteções do `rules-v1` são preservados. O dia do evento fica fora da redução.
- A migração `000017` registra três fontes do taper e foi aplicada somente no PostgreSQL de desenvolvimento existente. O trabalho está no commit local `0eb34d6`; a produção continua aplicada até `000016`, sem deploy, backup de produção, alteração de infraestrutura ou publicação da release `v0.13.0`.
- A versão local foi atualizada para `0.13.0` e a tela de novidades informa a mudança. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram. A validação positiva no navegador confirmou evento em `20/09/2026`, oito dias de distância, `status: eligible`, `applied: true`, `used_for_prescription: true`, multiplicador `0.5` e cinco sessões com `event_taper_applied`; os testes automatizados também confirmaram a não aplicação fora da janela e diante de dor/recuperação. O rascunho permaneceu sem aceite; produção continua sem a migração `000017` e sem publicação da versão `0.13.0`.

### Décima quinta fatia de melhorias — piloto de intervalos VO₂max de estrada (local)

- O catálogo local passa a reconhecer a preferência explícita `vo2max` e pode selecionar `road_vo2_intervals`, apresentado como **Intervalos VO₂max de estrada**.
- A escolha exige disciplina `road`, atleta avançado, objetivo `performance` ou `event`, avaliação submáxima apta, pelo menos oito semanas de treino recente, três pedais semanais, 60 minutos disponíveis, semana de construção e ausência de proteções. Perfis intermediários, outras modalidades, histórico insuficiente e preferência não informada permanecem fora do piloto.
- A sessão usa quatro blocos de 4 minutos em RPE 8 com quatro minutos leves, sem sprint máximo, cadência baixa obrigatória, meta fixa de potência ou frequência cardíaca tratada como equivalente a VO₂max. A dor, limitação, recuperação insuficiente e o taper continuam vencendo a seleção.
- A migração `000018_road_vo2_catalog_evidence` foi aplicada somente no PostgreSQL local e registra `road-vo2-intervention-2024` e `road-vo2-response-2024`. O `rules-v1` continua sendo o único motor prescritivo; produção permanece em `0.12.0`/`000016`, sem deploy ou mudança de infraestrutura.
- A versão local passou para `0.14.0` e a tela de novidades foi atualizada. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram. A validação ponta a ponta confirmou no navegador o salvamento da preferência `VO₂max`, a aceitação do contexto pela API local após reiniciar o binário atual e a geração de um plano com **Intervalos VO₂max de estrada**. Produção permanece em `0.12.0`/`000016`, sem deploy ou mudança de infraestrutura.

### Piloto local de catálogo — intervalos curtos autorregulados (validado localmente; fora da produção)

- A pesquisa de 12 de setembro de 2026 recomenda avaliar intervalos curtos autorregulados para estrada ou indoor, sem sprint máximo. O estudo de Hesketh et al. (2025) comparou `4–8 × 30 s` com 120 segundos de recuperação e `6–10 × 1 min` com 1 minuto de recuperação em adultos anteriormente inativos; ambos melhoraram o VO₂peak, mas essa população não representa automaticamente os atletas do Cadência.
- O estudo de Rønnestad et al. (2020) em ciclistas de elite informa que intervalos de 30 segundos podem produzir adaptações favoráveis, porém a amostra, o nível e o esforço repetido limitam a transferência. Uma meta-análise de 2025 reforça a heterogeneidade entre HIIT, SIT e repeated-sprint training.
- O protocolo local `short_self_regulated_intervals` foi implementado com a preferência explícita `short_intervals`, seis repetições de 1 minuto em RPE 7,5 e recuperação leve autorregulada. A migração `000019_short_intervals_evidence` registra as duas fontes do piloto e a versão local passou para `0.15.0`, com nota na tela de novidades. A suíte Go, o `go vet`, o build e a aplicação/verificação da migração local passaram. A validação manual confirmou no navegador o salvamento da preferência, a atualização do plano e a apresentação de **Intervalos curtos autorregulados**. Produção permanece em `0.12.0`/`000016`, sem deploy ou mudança de infraestrutura.

### Próxima pesquisa do catálogo — resistência específica na bicicleta (candidato bloqueado)

- O estudo randomizado de Barranco-Gil et al. (2025) avaliou 10 semanas de resistência fora e na bicicleta em 37 ciclistas bem treinados. O protocolo na bicicleta usou resistência muito alta, cadência muito baixa e carga calibrada por força dinâmica máxima; os grupos melhoraram força e potência, mas não VO₂max. [Fonte no PubMed](https://pubmed.ncbi.nlm.nih.gov/39231694/)
- A evidência sustenta investigar o estímulo, mas não permite uma conversão honesta para RPE nem uma liberação para perfis gerais: o Cadência não mede força dinâmica máxima nem calibra a carga estudada. O candidato exige medição, elegibilidade avançada e travas próprias antes de qualquer código prescritivo.
- Nenhuma preferência, protocolo, migração ou nota de versão foi criada nesta etapa. Gravel/XCM continuam contextos de endurance sem protocolo próprio; sprint/pista/BMX e downhill/enduro estão fora do produto.

### Decisão de escopo de modalidades — 12 de setembro de 2026

- Sprint/pista/BMX e downhill/enduro não fazem parte do Cadência. As opções foram removidas do perfil e a API passou a rejeitar novos valores `track_sprint` e `dh_enduro`.
- Registros legados dessas modalidades, se existirem, são tratados como disciplina não informada no carregamento do perfil e não liberam protocolos. Não houve migração ou alteração de produção.
- A versão local passou para `0.16.0` e a tela de novidades comunica a decisão. A produção permanece em `0.12.0`/`000016`.

## Arquitetura efetiva

### Primeira fatia de melhorias — prontidão observacional (local)

- Novos rascunhos registram `prescription_snapshot.readiness_assessment`, com versão `readiness-v1`, modo `observation`, horário UTC, estado, motivos, dados ausentes, cobertura e fatores ainda não avaliados.
- Classificação independente de experiência e avaliação submáxima: `insufficient_data`, `caution`, `recovery_needed` ou `stable`. `stable` significa apenas ausência de alertas nos agregados disponíveis, não aptidão atual ou liberação de carga.
- O repositório passou a contar campos válidos de sessões e fadiga dos check-ins. Médias que ignoram campos nulos não são tratadas como cobertura completa.
- `progression_eligible` permanece `false` nesta leitura. O campo não é uma nova trava do motor: os treinos e as proteções existentes continuam sendo prescritos pelo `rules-v1`, sem alteração de duração, RPE ou blocos nesta entrega.
- Baixa consistência e prontidão para progressão não são inferidas da quantidade de registros. Ainda faltam critérios validados de tolerância, destreinamento, tendência e progressão; a leitura de períodos agora existe apenas para comparação observacional.
- Planos antigos não são reclassificados; o snapshot só nasce ao gerar outro rascunho. Não há migração, nova infraestrutura nem mudança visual, portanto a nota do produto continua em `0.7.0`. A próxima mudança visível deverá atualizar `APP_VERSION` e `UPDATE_NOTES`.
- Validação: `go test -count=1 ./...` e `go vet ./...` passaram, incluindo cenários de dados ausentes/inconsistentes, dor, fadiga, independência de experiência, serialização do snapshot e regressão do plano. O YAML do OpenAPI foi carregado com sucesso e a referência de `ReadinessAssessment` foi conferida. A indisponibilidade temporária do Go não persistiu na execução final; sua instalação não foi alterada por esta tarefa.
- Após o proprietário ligar o Docker, `pwsh -NoProfile -File scripts/test-readiness-queries.ps1` passou nos quatro cenários: completo, campos incompletos/zero/nulos, ausência de histórico e somente check-ins. O script extrai as consultas reais do repositório e as executa no PostgreSQL com CTEs fictícias em transação somente leitura, verificando também exclusão de sessões canceladas, antigas e de outro atleta. Nenhum dado real foi lido ou alterado. A persistência ponta a ponta também foi confirmada: o mesmo plano, `assessed_at`, classificação, motivos, lacunas e treinos retornaram no `GET /v1/plans/current` após atualizar a tela sem gerar outro plano.
- Detalhes e limites em [`training-adaptation-rules.md`](training-adaptation-rules.md#leitura-observacional-de-prontidão-readiness-v1).

Arquivos desta fatia: `backend/internal/planning/readiness.go`, `backend/internal/planning/readiness_test.go`, `backend/internal/planning/service.go`, `backend/internal/repository/planning.go`, `scripts/test-readiness-queries.ps1`, `api/openapi.yaml`, `docs/README.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/training-adaptation-rules.md` e `planejamento.md`. `melhorias.md`, as migrações e os arquivos de infraestrutura não foram alterados.

### Segunda fatia de melhorias — histórico 7/28/42 e aderência (commit local)

- Novos rascunhos registram `prescription_snapshot.training_history`, versão `training-history-v1`, com janelas cumulativas de 7, 28 e 42 dias. `used_for_prescription` permanece `false`; `rules-v1` não foi alterado.
- Aderência observada separa sessões previstas já fechadas em concluídas, canceladas, pendentes vencidas e em andamento vencidas. Treino aberto na data atual não reduz antecipadamente a taxa. Rascunhos e planos cancelados ficam fora do denominador.
- Carga realizada usa sessões concluídas na janela móvel de `completed_at`. O cálculo `duração positiva × RPE real de 1 a 10` é salvo em unidades arbitrárias de session-RPE, junto da quantidade de sessões com e sem cobertura válida.
- Aderência e carga têm bases temporais diferentes e isso fica explícito no snapshot. Pedais fora do app não são conhecidos; portanto a taxa descreve somente o plano registrado e não representa toda a rotina do ciclista.
- Não foram criados limites de “boa” ou “má” aderência, inferência de destreinamento, ACWR, progressão ou regressão. As janelas são medições sobrepostas para futura comparação contextual, não autorização de carga.
- Sem migração, mudança visual ou infraestrutura. `APP_VERSION` e `UPDATE_NOTES` permanecem inalterados nesta fatia interna.
- Validação concluída: `go test -count=1 ./...`, `go vet ./...`, build do frontend e carregamento do OpenAPI passaram. Depois das últimas alterações defensivas, `internal/planning` e `internal/repository` passaram novamente. Uma repetição final de `internal/httpapi`, que não foi alterado nesta fatia, foi bloqueada pelo Controle de Aplicativos do Windows ao executar o binário temporário; o mesmo pacote havia passado na suíte completa anterior, sem falha de teste. `scripts/test-training-history-query.ps1` executou a consulta real com CTEs sintéticas em transação somente leitura e confirmou 7/28/42 dias, fechamento do dia atual, vencidos, cancelados, sessão futura, campos nulos e isolamento de outro atleta. O teste detectou e levou à correção da contagem de duração nula. Nenhum dado real foi lido ou alterado.
- Verificação manual concluída no `GET /v1/plans/current`: retornaram `training-history-v1`, as três janelas 7/28/42, `data_issues: []` e `used_for_prescription: false`. Na conta de teste, as cinco sessões realizadas tinham duração zero e nenhuma sessão planejada já fechada dentro das janelas; por isso a taxa veio `null`, a carga veio zero e as lacunas de histórico/cobertura foram registradas. Esse resultado é esperado e evita interpretar dados ausentes como carga real igual a zero.

Arquivos desta fatia: `backend/internal/planning/history.go`, `backend/internal/planning/history_test.go`, `backend/internal/planning/readiness.go`, `backend/internal/planning/readiness_test.go`, `backend/internal/planning/service.go`, `backend/internal/repository/planning.go`, `frontend/lib/planning.ts`, `api/openapi.yaml`, `scripts/test-training-history-query.ps1`, `README.md`, `docs/README.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/training-adaptation-rules.md` e `planejamento.md`. Não foram alterados `melhorias.md`, migrações, infraestrutura ou notas de versão.

### Terceira fatia de melhorias — qualidade temporal e sinais protetivos (commit local)

- Novos rascunhos usam `training-history-v2`. Planos já persistidos com `training-history-v1` continuam válidos e não são recalculados.
- `temporal_quality` registra a última sessão concluída, a última sessão com carga session-RPE válida, o último check-in e os dias desde cada registro. Sessões concluídas no futuro e check-ins com data futura são excluídos e sinalizados em `data_issues`.
- Cada janela passa a separar registros de feedback, feedbacks completos, dor, fadiga de 4 a 5 e RPE real pelo menos dois pontos acima do planejado. Também conta check-ins totais/completos, check-ins com ao menos um sinal protetivo e aqueles que já atendem à regra existente de necessidade de recuperação.
- Os limiares são somente os já usados pelo `rules-v1`; não foi criado um novo corte fisiológico. Dor continua contada mesmo se outro campo do feedback estiver ausente, e a falta parcial entra em `missing_data`.
- `not_evaluated` mantém explícitos tolerância à carga, destreinamento, mudança de condicionamento, atividades fora do Cadência, fuso do atleta e progressão. A ausência de atividade no app significa apenas lacuna de registros, não interrupção comprovada do treino.
- `used_for_prescription` continua `false`; o `rules-v1`, a prontidão, os treinos e as adaptações não foram alterados. Não há ACWR, mudança visual, migração ou infraestrutura; `APP_VERSION` e `UPDATE_NOTES` permanecem em `0.7.0`.
- Validação concluída: `go test -count=1 ./...`, `go vet ./...`, build do frontend, carregamento do OpenAPI e a consulta PostgreSQL com fixtures sintéticas em transação somente leitura passaram. A consulta cobre janelas, cobertura incompleta, sinais protetivos, registros futuros e isolamento de outro atleta. O lint geral mantém erros preexistentes em telas/componentes fora desta fatia; `frontend/lib/planning.ts` não acrescentou erro. Na conferência manual, um novo rascunho retornou `training-history-v2`, `data_issues: []` e `used_for_prescription: false`; os cinco feedbacks apareceram completos, o check-in entrou como sinal protetivo/necessidade de recuperação e a carga permaneceu indisponível porque as cinco sessões realizadas tinham duração zero.

Arquivos desta fatia: `backend/internal/planning/history.go`, `backend/internal/planning/history_test.go`, `backend/internal/repository/planning.go`, `frontend/lib/planning.ts`, `api/openapi.yaml`, `scripts/test-training-history-query.ps1`, `README.md`, `docs/README.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/training-adaptation-rules.md` e `planejamento.md`. Não foram alterados `melhorias.md`, migrações, infraestrutura ou notas de versão.

### Quarta fatia de melhorias — comparação entre períodos (commit local)

- Novos rascunhos passam a usar `training-history-v3`. Snapshots já persistidos em `training-history-v1` ou `training-history-v2` continuam legíveis e não são recalculados.
- `period_comparison` registra seis períodos semanais não sobrepostos: `last_7d`, `days_8_14`, `days_15_21`, `days_22_28`, `days_29_35` e `days_36_42`. Cada período mantém as mesmas medições brutas de aderência, sessões realizadas, carga session-RPE, feedback, sinais protetivos e check-ins, sem agregar semanas diferentes.
- Sessões realizadas e carga usam intervalos contínuos de `completed_at` baseados no relógio do PostgreSQL; aderência e recuperação usam blocos de datas baseados em `CURRENT_DATE`. Essa diferença temporal continua explícita e não é tratada como erro por si só.
- O contrato informa `period-comparison-v1`, `mode: observation`, lacunas, inconsistências e `used_for_prescription: false`. Não há cálculo de tendência, razão aguda:crônica, limiar de carga, progressão, regressão ou conclusão de destreinamento. `period_trend_for_prescription` permanece em `not_evaluated`.
- Nenhuma prescrição, adaptação, migração, infraestrutura ou tela foi alterada. Como não há mudança visível no produto, `APP_VERSION` e `UPDATE_NOTES` permanecem em `0.7.0`; a próxima funcionalidade visível deverá atualizar a tela de novidades.
- Validação concluída: `go test -count=1 ./internal/planning ./internal/repository ./internal/httpapi`, `go vet ./...`, build do frontend, validação estrutural do OpenAPI e `scripts/test-training-history-query.ps1` passaram. O script confirmou os seis períodos com fixtures sintéticas em transação somente leitura; nenhum dado real foi lido ou alterado.
- A conferência manual ponta a ponta foi concluída em um novo rascunho: o `GET /v1/plans/current` retornou a versão `training-history-v3`, os seis períodos e a preservação do modo observacional, sem alteração indevida dos treinos.

Arquivos desta fatia: `backend/internal/planning/history.go`, `backend/internal/planning/history_test.go`, `backend/internal/planning/service.go`, `backend/internal/repository/planning.go`, `frontend/lib/planning.ts`, `api/openapi.yaml`, `scripts/test-training-history-query.ps1`, `README.md`, `docs/README.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/training-adaptation-rules.md` e `planejamento.md`. Não foram alterados `melhorias.md`, migrações, infraestrutura ou notas de versão.

### Quinta fatia de melhorias — avaliação shadow do `rules-v2` (commit local; validação ampliada)

- Novos rascunhos registram `prescription_snapshot.rules_v2_shadow` com versão `rules-v2`, modo `shadow` e escopo `plan_generation_only`. O `engine_version` continua sendo `rules-v1`.
- A avaliação aplica somente gates determinísticos de integridade dos períodos, sinais protetivos e evidência mínima para progressão. Ela pode registrar `protective_signal`, `observation_only` ou `not_evaluated`, além de uma resposta candidata explicitamente não aplicada.
- A resposta protetiva considera limitações ativas, dor, fadiga elevada, necessidade de recuperação e sinais do período mais recente. Para chegar a `observation_only`, exige dois períodos recentes com sessões, carga session-RPE e feedback completos, além de check-in de recuperação completo nos últimos 14 dias. Isso é um critério de validação do shadow, não uma regra de prescrição.
- Dados insuficientes ou inconsistentes permanecem em `missing_data`/`data_issues`. A avaliação não conclui destreinamento, tolerância, mudança de condicionamento, progressão ou resposta fisiológica; `progression_eligible`, `applied` e `used_for_prescription` permanecem `false`.
- Nenhum treino, duração, RPE, protocolo, migração, infraestrutura ou tela foi alterado. Como não há mudança visual, `APP_VERSION` e `UPDATE_NOTES` continuam em `0.7.0`.
- Validação concluída com uma ressalva operacional: os testes específicos e a suíte Go passaram nos pacotes executados; a execução agregada foi bloqueada apenas pelo Controle de Aplicativos do Windows ao abrir o executável temporário de `internal/repository`, mas o mesmo pacote passou quando compilado e executado dentro do workspace. `go vet`, build do frontend, validação do OpenAPI e a consulta PostgreSQL sintética também passaram. A conferência manual via API confirmou `protective_signal`, `prefer_recovery`, `applied: false`, `used_for_prescription: false`, `progression_eligible: false`, `missing_data: []` e `data_issues: []`. A matriz controlada confirmou cenários de evidência completa, sinal protetivo, dados insuficientes, período inconsistente e invariância dos treinos do `rules-v1` com ou sem dados do shadow.

Arquivos desta fatia: `backend/internal/planning/rules_v2.go`, `backend/internal/planning/rules_v2_test.go`, `backend/internal/planning/service.go`, `frontend/lib/planning.ts`, `api/openapi.yaml`, `README.md`, `docs/README.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/training-adaptation-rules.md` e `planejamento.md`. Não foram alterados `melhorias.md`, migrações, infraestrutura ou notas de versão.

### Sexta fatia de melhorias — adaptação pós-treino em shadow (commit local; sem publicação)

- `backend/internal/planning/rules_v2_adaptation.go` cria `rules-v2-adaptation-v1`, uma avaliação determinística da resposta ao feedback pós-treino. Ela foi desenhada como observação paralela e não altera o trigger ativo do `rules-v1` nem os campos prescritivos.
- Dor, esforço muito alto, fadiga máxima ou sinal protetivo recente produzem a candidata `prefer_recovery`. Uma resposta dentro do esperado produz `maintain_observed`.
- Uma resposta claramente fácil sozinha produz `defer_progression`; somente dois períodos recentes íntegros, com carga session-RPE, feedback completo e recuperação registrada, permitem registrar a candidata `progress_duration_5pct`. Mesmo nesse caso, `progression_eligible`, `applied` e `used_for_prescription` permanecem `false`.
- Dados insuficientes ou inconsistentes ficam em `missing_data`/`data_issues`. Não são avaliados destreinamento, tolerância, mudança fisiológica, atividades fora do Cadência ou efeito da prescrição.
- Testes direcionados passaram nos cinco cenários da adaptação shadow e nos cenários anteriores do `rules-v2`; os testes e a documentação dessa fatia foram versionados no commit `de23add`. Não houve migração, mudança visual, infraestrutura, publicação nem alteração de `APP_VERSION`/`UPDATE_NOTES`.

Arquivos desta fatia: `backend/internal/planning/rules_v2_adaptation.go`, `backend/internal/planning/rules_v2_adaptation_test.go`, `README.md`, `docs/README.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/training-adaptation-rules.md` e `planejamento.md`. Não foram alteradas migrações, infraestrutura ou notas de versão.

### Sétima fatia de melhorias — observação transacional pós-treino (commit local; sem publicação)

- Ao concluir uma sessão, o repositório consulta os períodos históricos dentro da mesma transação que grava o feedback e chama o avaliador `rules-v2-adaptation-v1`. O resultado é armazenado apenas em `workouts.explanation.adaptation_shadow` no treino concluído, ficando disponível no `GET /v1/plans/current`.
- O `rules-v1` continua sendo a única fonte prescritiva: o trigger existente e seus campos de duração, RPE, estímulo e status não foram substituídos. O shadow permanece com `mode: shadow`, `progression_eligible: false`, `applied: false` e `used_for_prescription: false`.
- A consulta histórica fica protegida por um savepoint. Se ela falhar, o feedback principal pode continuar sendo salvo e o shadow registra `not_evaluated` com `history_query_failed`, sem transformar uma observação em bloqueio do fluxo.
- A tipagem do frontend e o contrato OpenAPI expõem a nova chave, mas não há mudança visual nem funcionalidade visível para o atleta; `APP_VERSION` e `UPDATE_NOTES` continuam em `0.7.0`.
- A inicialização local da API foi ajustada em `scripts/run-api.ps1`: em vez de executar o binário transitório do `go run`, o script compila em `backend/.gotmp`, pasta ignorada pelo Git. Isso contorna o bloqueio do Smart App Control do Windows sem desativar a proteção do sistema e não altera a produção.
- Validação automatizada: `go test -count=1 ./internal/planning ./internal/repository ./internal/httpapi`, `go vet ./internal/planning ./internal/repository ./internal/httpapi`, build do frontend e validação estrutural do OpenAPI passaram. A validação manual confirmou a chave no `GET /v1/plans/current`, com `status: protective_signal`, `candidate_response: prefer_recovery` e todas as barreiras de não aplicação em `false`.

Arquivos desta fatia: `backend/internal/planning/rules_v2_adaptation.go`, `backend/internal/repository/planning.go`, `backend/internal/repository/workout_sessions.go`, `frontend/lib/planning.ts`, `api/openapi.yaml`, `scripts/run-api.ps1`, `docs/README.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/training-adaptation-rules.md` e `planejamento.md`. Não foram alteradas migrações, infraestrutura ou notas de versão.

### Oitava fatia de melhorias — matriz controlada entre `rules-v1` e shadow (commit local; sem publicação)

- `backend/internal/planning/rules_v2_adaptation_comparison_test.go` compara cenários determinísticos de dor, esforço alto, resposta neutra, necessidade recente de recuperação, resposta fácil sem evidência, resposta fácil com evidência completa e histórico inconsistente.
- A matriz exige que a proteção do `rules-v1` e a candidata protetiva do shadow coincidam. Para progressão, exige que o shadow seja mais restritivo: sem evidência suficiente ou com inconsistência, a candidata fica adiada ou não avaliada; com evidência completa, continua somente como proposta.
- Cada caso confirma `progression_eligible: false`, `applied: false` e `used_for_prescription: false`. O teste é regressivo e não altera geração de plano, trigger SQL, banco ou interface.
- A validação automatizada passou em `go test -count=1 ./internal/planning ./internal/repository ./internal/httpapi` e `go vet ./internal/planning ./internal/repository ./internal/httpapi`. A matriz representa as regras atuais e permanece como regressão antes de qualquer integração prescritiva.

### Nona fatia de melhorias — integridade observacional dos dados (commit local; sem publicação)

- `backend/internal/planning/data_integrity.go` cria `data-integrity-v1` para classificar sessões concluídas como `valid`, `incomplete` ou `inconsistent`, separando ausência de dados de valores incompatíveis.
- O gate verifica duração positiva, RPE realizado, feedback, fadiga, faixas das métricas opcionais e combinações como duração zero com distância ou elevação registradas. O registro original não é rejeitado nem sobrescrito; a leitura é armazenada em `workouts.explanation.data_integrity` para auditoria.
- O shadow do pós-treino consulta esse resultado: uma sessão incompleta ou inconsistente não produz candidata de adaptação. O `rules-v1` e o trigger SQL continuam inalterados nesta fatia, portanto a observação ainda não é uma barreira prescritiva ativa.
- O contrato OpenAPI e a tipagem do frontend expõem a nova leitura. Os testes cobrem sessão coerente, duração zero, distância sem tempo, feedback ausente, métrica fora da faixa e RPE não finito. A validação manual no `GET /v1/plans/current` confirmou uma sessão curta como `incomplete` e uma sessão com duração positiva como `valid`, mantendo `used_for_prescription: false`.

Arquivos desta fatia: `backend/internal/planning/data_integrity.go`, `backend/internal/planning/data_integrity_test.go`, `backend/internal/planning/rules_v2_adaptation.go`, `backend/internal/planning/rules_v2_adaptation_test.go`, `backend/internal/repository/workout_sessions.go`, `frontend/lib/planning.ts`, `api/openapi.yaml`, `README.md`, `docs/README.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/training-adaptation-rules.md` e `planejamento.md`. Não foram alteradas migrações, infraestrutura ou notas de versão.

### Observação de tolerância à carga — versão local `load-tolerance-v1` (validada)

- A nova avaliação observa os dois períodos semanais mais recentes e exige, em cada um, sessões realizadas com carga session-RPE, feedback completo e ao menos um check-in de recuperação completo.
- Sinais de dor, fadiga alta, recuperação necessária ou esforço atual pelo menos dois pontos acima do alvo produzem resposta protetiva. Com evidência completa e sem esses sinais, o resultado é somente `observation_only`/`maintain_observed`.
- O resultado registra `evidence_periods`, regras, motivos, lacunas e inconsistências. Continua com `progression_eligible: false`, `applied: false` e `used_for_prescription: false`; não calcula ACWR, não infere tolerância fisiológica e não altera o `rules-v1`.
- A leitura foi anexada a `workouts.explanation.adaptation_shadow`, com tipos do frontend e contrato OpenAPI atualizados. Não houve migração, mudança visual, alteração de infraestrutura ou atualização de `APP_VERSION`/`UPDATE_NOTES`.
- Após reiniciar a API local, uma sessão concluída confirmou no `GET /v1/plans/current` a presença de `load_tolerance` com `version: "load-tolerance-v1"`, `progression_eligible: false` e `used_for_prescription: false`. O estado `not_evaluated` foi aceito como esperado para a cobertura histórica da conta de teste. A implementação foi registrada no commit `36cfabb` e ainda não foi publicada em produção.
- A suíte Go, `go vet`, build do frontend e `git diff --check` passaram. O lint geral continua bloqueado pelas pendências anteriores já registradas, sem erro apontado nos arquivos desta fatia.

Arquivos desta fatia: `backend/internal/planning/load_tolerance.go`, `backend/internal/planning/load_tolerance_test.go`, `backend/internal/planning/rules_v2_adaptation.go`, `frontend/lib/planning.ts`, `api/openapi.yaml`, `docs/training-adaptation-rules.md`, `docs/project-status.md`, `docs/architecture-decisions.md` e `planejamento.md`. Não foram alteradas migrações, infraestrutura ou notas de versão.

### Comparação planejado versus realizado — versão local `planned-vs-actual-v1` (validada)

- A conclusão de uma sessão passa a registrar no shadow a duração planejada e realizada, o RPE-alvo e realizado, suas diferenças e os campos de execução observados.
- Métricas opcionais presentes são identificadas em `observed_fields`; ausência de distância, elevação, potência, frequência cardíaca ou cadência média fica em `missing_data`. Sono, estresse, recuperação, extensão da conclusão e motivo de não conclusão permanecem em `not_evaluated` porque ainda não fazem parte deste fluxo.
- O estado `observed` descreve uma comparação mínima válida; `not_evaluated` fica reservado a dados essenciais ausentes ou inválidos. Em ambos os casos, `progression_eligible` e `used_for_prescription` permanecem `false`.
- A implementação não altera duração, RPE, estímulo ou status de sessões e não cria migração, mudança visual ou atualização de `APP_VERSION`/`UPDATE_NOTES`. A validação manual ponta a ponta confirmou no `GET /v1/plans/current` uma sessão com 3 minutos realizados de 35 planejados, `status: "observed"`, `duration_completion_percent: 8.57`, `progression_eligible: false` e `used_for_prescription: false`. As métricas opcionais ausentes e os campos ainda não coletados permaneceram explicitamente classificados.

Arquivos desta fatia: `backend/internal/planning/execution_comparison.go`, `backend/internal/planning/execution_comparison_test.go`, `backend/internal/planning/rules_v2_adaptation.go`, `backend/internal/repository/workout_sessions.go`, `frontend/lib/planning.ts`, `api/openapi.yaml`, `docs/training-adaptation-rules.md` e `docs/project-status.md`. Não houve deploy ou publicação.

### Registro de conclusão parcial — versão local `0.17.0` (validado localmente; fora da produção)

- O encerramento de uma sessão agora exige `completion_status`: `complete` para o treino inteiro ou `partial` para parte da sessão. Quando parcial, `partial_reason` é obrigatório e usa um conjunto controlado: falta de tempo, fadiga/recuperação, dor/desconforto, equipamento/clima/terreno ou outro motivo.
- O contexto aparece no formulário de conclusão e no resumo da sessão; também é exibido no histórico de `/atividades`. Conclusão parcial não é tratada como tolerância ao treino completo e não pode gerar progressão. Dor e fadiga alta continuam podendo acionar as proteções de segurança/recuperação existentes.
- `planned-vs-actual-v1` passa a registrar `completion_status` e `partial_reason` como observação, retirando extensão/motivo de conclusão de `not_evaluated`. A leitura continua com `progression_eligible: false` e `used_for_prescription: false`.
- A migração local `000020_completion_context` adiciona os campos com `complete` como padrão para registros antigos, valida a combinação status/motivo e atualiza o trigger sem alterar o comportamento protetivo do `rules-v1`. Ela foi aplicada no PostgreSQL local e o teste SQL transacional passou.
- A versão local passou para `0.17.0` e a tela de novidades informa a mudança. A validação manual confirmou uma sessão com `Fiz apenas parte` e `Fiquei sem tempo`, o retorno `Parcial · sem tempo` no histórico e a ausência de progressão automática. O contraste dos menus e do placeholder foi corrigido. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram. O lint geral mantém pendências preexistentes fora desta entrega. A implementação foi registrada em `58e3887`, com os ajustes visuais em `b5ef413` e `d7ce5bb`; a versão `0.17.0` e a migração `000020` permanecem fora da produção.

Arquivos desta fatia: `backend/internal/httpapi/workout_session_handlers.go`, `backend/internal/planning/adaptation.go`, `backend/internal/planning/data_integrity.go`, `backend/internal/planning/execution_comparison.go`, testes de `backend/internal/planning`, `backend/internal/repository/planning.go`, `backend/internal/repository/workout_sessions.go`, `database/migrations/000020_completion_context.*`, `database/tests/000020_completion_context.sql`, `frontend/components/workout-session-actions.tsx`, `frontend/app/atividades/page.tsx`, `frontend/app/globals.css`, `frontend/lib/planning.ts`, `frontend/lib/release.ts`, `api/openapi.yaml` e esta documentação. A implementação está nos commits `58e3887`, `b5ef413` e `d7ce5bb`; não houve deploy ou alteração de infraestrutura.

### Feedback pós-treino com recuperação e confiança — versão local `0.18.0` (validado localmente; fora da produção)

- O formulário de conclusão passa a registrar `recovery_after` (recuperação percebida) e `repeat_confidence` (confiança para repetir), ambos em escala de 1 a 5. Os valores aparecem no resumo da sessão e no histórico de `/atividades`.
- Os campos são opcionais no banco para preservar feedbacks antigos, mas o formulário atual envia a seleção neutra `3 de 5`. A API, o banco e a integridade observacional rejeitam valores fora da faixa.
- `planned-vs-actual-v1` registra os sinais quando presentes em `observed_fields`, sem interpretar tolerância, prontidão ou efeito da prescrição. `rules-v1`, o trigger pós-feedback e a carga das próximas sessões não foram alterados.
- A migração `000021_post_workout_context` foi aplicada e registrada no PostgreSQL local; o teste SQL transacional, `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram. A verificação direcionada do lint não apontou erro no componente de conclusão; a página de atividades mantém avisos anteriores de navegação por `<a>`.
- A versão local passou para `0.18.0` e a tela de novidades informa a mudança. A validação manual confirmou o registro e a exibição dos dois campos no resumo/histórico e no retorno observacional do plano. A implementação foi registrada no commit `34f17b3`; produção permanece em `0.16.0`/`000019`, sem deploy ou alteração de infraestrutura.

Arquivos desta fatia: `backend/internal/httpapi/workout_session_handlers.go`, `backend/internal/planning/service.go`, `backend/internal/planning/data_integrity.go`, `backend/internal/planning/execution_comparison.go`, testes de `backend/internal/planning`, `backend/internal/repository/planning.go`, `backend/internal/repository/workout_sessions.go`, `database/migrations/000021_post_workout_context.*`, `database/tests/000021_post_workout_context.sql`, `frontend/components/workout-session-actions.tsx`, `frontend/app/atividades/page.tsx`, `frontend/lib/planning.ts`, `frontend/lib/release.ts`, `api/openapi.yaml`, `README.md`, `docs/training-adaptation-rules.md`, `docs/architecture-decisions.md`, `infrastructure/cadencia/README.md` e esta documentação. A implementação foi registrada no commit `34f17b3`; não houve deploy ou alteração de infraestrutura.

### Histórico permanente de novidades — versão local `0.19.0` (validado localmente; fora da produção)

- O aviso inicial agora apresenta somente as notas da versão atual, evitando que o primeiro acesso fique excessivamente longo.
- A nova rota autenticada `/novidades` apresenta o histórico completo agrupado por versão, com versões anteriores recolhidas para facilitar a leitura.
- O acesso foi incluído no menu lateral, no menu móvel e no cabeçalho das telas internas. O histórico usa `frontend/lib/release.ts` como fonte única, sem duplicar as descrições.
- O build do frontend passou e a rota `/novidades` foi reconhecida. O lint específico dos arquivos novos e a formatação dos arquivos da interface passaram; o lint geral mantém pendências antigas de navegação por `<a>` no dashboard.
- A validação visual foi concluída pelo proprietário. Produção permanece em `0.16.0`/`000019`, sem deploy ou alteração de infraestrutura.

Arquivos desta fatia: `frontend/app/novidades/page.tsx`, `frontend/app/globals.css`, `frontend/app/page.tsx`, `frontend/components/account-actions.tsx`, `frontend/components/update-notice.tsx`, `frontend/lib/release.ts`, `README.md`, `docs/architecture-decisions.md` e esta documentação. A implementação foi registrada no commit `8798ea3`; ainda não foi publicada.

### Contexto pós-treino integrado ao shadow — versão local (sem mudança visual)

- `post-workout-context-v1` classifica a cobertura de `recovery_after` e `repeat_confidence` dentro de `workouts.explanation.adaptation_shadow`. O bloco distingue os dois sinais completos, contexto parcial, ausência de registro e valores fora da faixa, mantendo `observed_fields`, `missing_data`, `data_issues` e motivos explícitos.
- O bloco é estritamente observacional: `progression_eligible` e `used_for_prescription` permanecem `false`, `rules-v1` continua sendo o único motor ativo e a resposta `maintain_observed` significa apenas que os dados foram registrados, não que uma prescrição foi validada.
- Foram adicionados testes para contexto completo, parcial, inválido e para o isolamento da avaliação dentro do shadow. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram.
- A validação manual via API local confirmou os dois valores no bloco `post_workout_context`, com `status: "observed"`, e preservou `progression_eligible: false` e `used_for_prescription: false`. A implementação foi registrada no commit `46a900f`; não houve migração, mudança visual, atualização de versão, alteração de infraestrutura ou deploy. Produção permanece em `0.16.0`/`000019`.

Arquivos desta fatia: `backend/internal/planning/post_workout_context.go`, `backend/internal/planning/post_workout_context_test.go`, `backend/internal/planning/rules_v2_adaptation.go`, `frontend/lib/planning.ts`, `api/openapi.yaml` e esta documentação.

### Auditoria da decisão do shadow — versão local (sem mudança visual)

- `adaptation-audit-v1` registra, junto da avaliação `rules-v2-adaptation-v1`, os dados considerados, as lacunas, as restrições aplicadas, os caminhos de adaptação não selecionados e as condições informativas para uma futura revisão.
- O campo `confidence` permanece `not_calibrated`; nenhum nível de confiança é inventado. O bloco também mantém `used_for_prescription: false`, e as condições registradas não funcionam como gatilhos automáticos.
- Foram adicionados testes para proveniência, lacunas de evidência e serialização JSON estável. `go test -count=1 ./...`, `go vet ./...`, `npm run build`, `oxlint` da tipagem alterada e `git diff --check` passaram.
- Não houve migração, mudança visual, atualização de versão, alteração de infraestrutura, commit ou deploy nesta fatia. Produção permanece em `0.16.0`/`000019`.

Arquivos desta fatia: `backend/internal/planning/adaptation_audit.go`, `backend/internal/planning/adaptation_audit_test.go`, `backend/internal/planning/rules_v2_adaptation.go`, `frontend/lib/planning.ts`, `api/openapi.yaml` e esta documentação.

### Décima fatia de melhorias — piloto publicado de intervalos aeróbicos XCO

- O catálogo passa a selecionar `xco_aerobic_intervals` somente quando a disciplina `mtb_xco` é informada explicitamente, o atleta é avançado, o objetivo é performance ou prova, a avaliação submáxima está apta, há pelo menos 75 minutos disponíveis, a semana não é de recuperação e não há proteção ativa por limitação, dor ou sinais recentes de recuperação insuficiente.
- A sessão usa cinco blocos de 4 minutos com 4 minutos leves, alvo RPE 7 e uma única sessão de qualidade no ciclo. É uma adaptação conservadora do HIT estudado em mountain bikers treinados; não inclui sprint máximo, técnica de trilha, descida, salto ou meta rígida de potência.
- A migração `000016` registra `xco-hit-2016`, um ensaio randomizado de 2016. A revisão sistemática contemporânea de XCO de 2026 orienta a especificidade intermitente, mas ressalta a escassez de avaliações diretas de desempenho; por isso, o protocolo permanece um piloto publicado apenas para o perfil elegível.
- Gravel continua apenas como contexto de endurance, sem protocolo próprio baseado em um único estudo de campo. Sprint/pista/BMX e downhill/enduro estão fora do produto.
- Como a seleção é visível ao atleta, `frontend/lib/release.ts` foi atualizado para a versão `0.8.0` e a tela de novidades passou a explicar o piloto XCO. A migração `000016`, a nova regra e a nota foram validadas localmente e publicadas após backup e autorização.

Arquivos desta fatia: `backend/internal/planning/protocols.go`, `backend/internal/planning/service.go`, `backend/internal/planning/service_test.go`, `database/migrations/000016_xco_catalog_evidence.up.sql`, `database/migrations/000016_xco_catalog_evidence.down.sql`, `docs/cycling-evidence-catalog.md`, `docs/training-adaptation-rules.md`, `docs/architecture-decisions.md`, `frontend/lib/release.ts`, `README.md`, `docs/README.md` e `planejamento.md`. Não foram alteradas infraestrutura ou regras prescritivas do shadow.

### Topologia mantida

```text
Navegador / PWA
       |
       | HTTPS pelo Cloudflare Tunnel
       v
frontend (cadencia_edge)
       |
       | REST / cookies HttpOnly
       v
api (cadencia_edge + cadencia_data)
       |
       | rede Docker interna
       v
PostgreSQL (cadencia_data, sem porta no host)
```

- Desenvolvimento usa PostgreSQL 17 em Docker, normalmente em `127.0.0.1:5433`.
- Produção usa PostgreSQL 17 na VPS Oracle, em rede Docker interna.
- O navegador nunca recebe credenciais nem acessa o PostgreSQL.
- A composição de produção não publica portas do Cadência no host.
- Configurações e segredos permanecem fora do Git, no `.env.production` da VPS.

## Organização

- `frontend/`: React/TypeScript com Vinext, PWA e interface responsiva.
- `backend/`: API REST em Go.
- `database/migrations/`: migrações PostgreSQL até `000030`; as `000013` e `000014` sustentam feedback e resumo semanal, a `000015` registra as fontes do catálogo inicial, a `000016` registra a fonte do piloto XCO, a `000017` registra as fontes do taper pré-prova, a `000018` registra as fontes do piloto VO₂max de estrada, a `000019` registra as fontes do piloto de intervalos curtos, a `000020` registra o contexto de conclusão parcial, a `000021` registra o contexto adicional pós-treino, a `000022` registra o contexto de limitações, a `000023` registra o feedback estruturado, as `000024`/`000025` registram equipamento e sinais de segurança, a `000026` amplia os metadados científicos, a `000027` protege a adaptação contra dados inválidos e sinais protetivos recentes, a `000028` registra evidências de recuperação pós-prova, a `000029` registra cadência média observacional e a `000030` registra o contexto adicional de perfil e segurança. Em produção, todas estão aplicadas até `000030`.
- `database/tests/`: verificações SQL.
- `api/openapi.yaml`: contrato da API local e de produção.
- `infrastructure/cadencia/`: composição Docker, Dockerfile, migrações, backup e unidades systemd de produção.
- `docs/`: regras de produto, ciclo de vida, arquitetura e operação.

## Funcionalidades implementadas

### Conta e segurança

- Cadastro, login, logout e sessão por cookie `HttpOnly`.
- Senhas com bcrypt e tokens de sessão armazenados somente como hash.
- Confirmação de e-mail por token aleatório, expirável e de uso único.
- Recuperação de senha por token expirável, com revogação das sessões após a troca.
- Produção configurada com Resend e remetente verificado.
- Geração e ativação de planos bloqueadas enquanto o e-mail não estiver confirmado.

### Perfil e planejamento

- Perfil em quatro etapas: dados básicos, limitações, objetivos e disponibilidade.
- Até dois objetivos priorizados.
- Disponibilidade individual dos sete dias, com opções de duração até 8 horas.
- Contexto opcional de ciclismo: horas, pedais e distância semanal recente, semanas de regularidade, situação atual do treino, maior distância e pedal, preferências de sessão, equipamento, terreno, sensores, FTP e meta de prova.
- Resumo observado dos últimos 28 dias: sessões concluídas, minutos realizados, RPE e fadiga médios, dor relatada e check-ins de recuperação.
- Motor `rules-v1` com ciclos de quatro semanas, progressão, recuperação e datas calculadas para a semana corrente.
- Geração de rascunho, revisão, ativação e geração do próximo ciclo sem apagar o histórico.

### Treinos, feedback e evolução

- Sessões planejadas, iniciadas, concluídas e canceladas.
- Feedback com conclusão completa/parcial, motivo controlado quando parcial, RPE, dificuldade, fadiga, dor e observações.
- Métricas opcionais: distância, elevação, frequência cardíaca média e potência média.
- Adaptação conservadora após feedback e check-in diário de sono, estresse e fadiga.
- Avaliação inicial submáxima, sem teste máximo ou diagnóstico.
- O histórico observado agora participa da geração: sinais recentes de dor, fadiga ou recuperação insuficiente protegem as sessões futuras de forma conservadora e ficam no snapshot do plano.
- Sessões específicas para perfis adequados: cadência, subidas, sweet spot, ritmo de prova e intervalos controlados. O piloto `road_moderate_intervals` e suas referências estão publicados, com a elegibilidade e os limites documentados.
- Histórico em `/atividades` e agregações observadas em `/evolucao`.
- A aba `/evolucao` também compara as últimas sessões concluídas com a prescrição original (tempo, RPE e métricas registradas), sem transformar a diferença em ajuste automático.
- O plano exibe o resumo do contexto observado usado na geração do ciclo, com sessões, minutos, RPE, check-ins e alertas conservadores de recuperação quando aplicável.
- Indicadores de consistência, carga semanal, prontidão e explicabilidade.
- A adaptação shadow pós-treino também registra `load-tolerance-v1`, uma leitura observacional dos dois períodos recentes com session-RPE, feedback e recuperação completos. Ela permanece sem autoridade prescritiva e protege diante de dor, fadiga alta, recuperação necessária ou esforço acima do alvo.
- Aba `/feedback` para o atleta registrar uma experiência, problema ou sugestão com nota de 1 a 5. O relato fica vinculado à conta no PostgreSQL, sem coleta adicional de contato nesta primeira versão.
- Resumo semanal de feedback implementado como comando separado (`cadencia-feedback-digest`). Ele busca até 50 relatos ainda não enviados, envia um único e-mail pelo Resend ao endereço `FEEDBACK_DIGEST_TO` e marca os registros somente depois de um envio bem-sucedido. O serviço não é iniciado junto da API e fica desativado quando o destinatário não está configurado.
- Contrato inicial da IA explicativa no backend, com Ollama opcional, limites de recurso e fallback determinístico para as regras. O cliente do Worker Cloudflare está preparado como provedor remoto, e a rota protegida `/cadencia/explanation` foi publicada sem alterar o endpoint legado. O segredo `CADENCIA_WORKER_TOKEN` foi configurado no Worker e na VPS; uma chamada sintética autenticada respondeu `200` usando `openai/gpt-oss-20b`. O serviço Ollama foi instalado na composição de produção, sem porta pública, e o modelo `qwen3:4b-instruct` foi baixado e testado, mas permanece parado para não pressionar a VPS. A variável `AI_ENABLED` está `true` na VPS com `AI_PROVIDER=worker`; o valor seguro padrão permanece `false`.

### Interface e PWA

- Dashboard, plano, atividades, avaliação, recuperação e evolução.
- Modal de sessão no mobile, check visual de treinos concluídos e logout.
- O painel principal prioriza a sessão em andamento antes de procurar o próximo treino planejado, mantendo o estado consistente após iniciar pela tela inicial.
- Os gráficos semanais da Evolução exibem o intervalo completo de cada semana para deixar claro que os valores são agrupados por período de sete dias.
- Informativo de novidades versionado no primeiro acesso autenticado: aparece uma vez por conta e versão neste navegador, com linguagem simples e os principais recursos da atualização. Cada funcionalidade visível deve atualizar `APP_VERSION` e `UPDATE_NOTES` na mesma entrega; essa exigência foi cumprida na publicação do piloto XCO em `0.8.0`.
- PWA instalável, manifesto, ícones e tela offline segura.
- Cache offline limitado a recursos estáticos; dados autenticados não entram no cache.
- Interface em português do Brasil, responsiva e sem rolagem horizontal indevida no mobile; os gráficos que precisam mostrar oito períodos usam rolagem interna controlada.

## API disponível

As rotas estão descritas em `api/openapi.yaml`. Os grupos principais são:

- Saúde: `GET /health`, `GET /ready`.
- Conta: `/v1/auth/*` e `GET /v1/me`.
- Perfil/onboarding: `/v1/profile` e `/v1/onboarding/*`.
- Avaliação e recuperação: `/v1/assessments/*` e `/v1/recovery/today`.
- Planejamento: `/v1/plans/*`.
- Sessões: `/v1/workouts/{workoutID}/*`.
- Histórico: `GET /v1/activities`.
- Evolução: `GET /v1/evolution/summary`.
- Feedback de produto: `POST /v1/feedback`.

## Banco e migrações

- Migrações versionadas no checkout local e aplicadas em produção: `000001` a `000030`. A migração mais recente foi executada pelo perfil `maintenance` após o backup verificável `cadencia-20260915T113044Z.dump`, revisão e autorização explícita.
- `000012` adiciona confirmação de e-mail e recuperação de senha.
- Produção possui registro de migrações em `cadencia_schema_migrations`.
- O usuário da API não é superusuário; o proprietário do banco é reservado para operações administrativas.
- Não há alterações de esquema aplicadas parcialmente na produção. Novas migrações devem continuar sendo executadas em ordem pelo perfil `maintenance`, após backup verificável.

## Produção validada

Em 2 de setembro de 2026:

- Código `41638da` atualizado na VPS por fast-forward.
- Imagem da API reconstruída com Go 1.25.
- Somente o container `cadencia-api-1` foi recriado.
- `cadencia-api-1`, `cadencia-frontend-1` e `cadencia-postgres-1` ficaram saudáveis; o túnel permaneceu ativo.
- API interna: `/health` retornou `{"service":"cadencia-api","status":"ok"}`.
- API interna: `/ready` retornou `{"status":"ready"}`.
- API pública e frontend público retornaram HTTP 200.
- Nenhuma porta do Cadência foi publicada no host.
- Cadastro, confirmação de e-mail, ativação de plano e recuperação de senha foram testados em produção; uma mensagem de confirmação caiu em spam, sem falha funcional.

Em 3 de setembro de 2026, o commit `33de28a` foi atualizado na VPS por fast-forward. Foi criado e verificado o backup preventivo `cadencia-20260904T023630Z.dump` (UTC), somente o container `cadencia-frontend-1` foi reconstruído e recriado, e o túnel permaneceu ativo. O frontend interno e as rotas públicas `/` e `/evolucao` retornaram HTTP 200; API, frontend, PostgreSQL e túnel permaneceram saudáveis. O ajuste corrige a sobreposição dos períodos e da barra de rolagem nos gráficos em telas pequenas.

Em 4 de setembro de 2026, o commit `5fbc668` foi atualizado na VPS por fast-forward. O backup preventivo `cadencia-20260905T003553Z.dump` (UTC) foi criado e verificado, a migração `000015` foi aplicada pelo perfil `maintenance` e as imagens de API e frontend foram reconstruídas. Os containers `cadencia-api-1` e `cadencia-frontend-1` foram recriados; PostgreSQL e túnel permaneceram ativos. A API respondeu `{"status":"ready"}` no endpoint interno `/ready`, e os domínios públicos retornaram HTTP 200.

Na sequência, o commit `c768ef7` atualizou somente o frontend para publicar a versão `0.7.0` e a nota sobre o catálogo baseado em evidências. A página pública passou a entregar a versão `0.7.0`; a tela de novidades foi confirmada em uma conta autenticada.

Durante uma tentativa inicial, uma cópia privada do frontend foi publicada por engano no ambiente Sites, fora da infraestrutura oficial. Ela foi excluída manualmente pelo proprietário e não tinha acesso público. O Sites não faz parte do fluxo de produção do Cadência; futuras publicações devem usar exclusivamente a VPS Oracle e o Cloudflare Tunnel dedicado.

## Dependências e segurança

- GitHub Dependabot: 0 alertas abertos e 39 fechados após a atualização do commit `41638da`.
- `pgx` atualizado para `5.9.2`.
- `golang.org/x/crypto` atualizado para `0.55.0`.
- `golang.org/x/text` atualizado para `0.41.0`.
- Toolchain de build da API atualizado para Go `1.25`.
- O backend foi validado com `go test ./...`, build Docker e `govulncheck`.
- O `govulncheck` não encontrou vulnerabilidades alcançáveis pelo código; permanece uma advisory de `openpgp` não utilizado e sem correção upstream.

## Backups e operação

- Backup diário do Cadência ativo em `cadencia-backup.timer`, às 03:30 UTC.
- Retenção configurada: 14 dias.
- Dumps em formato customizado, validados por `pg_restore --list`.
- Diretório de produção: `/var/backups/cadencia`.
- Backup preventivo do deploy de 3 de setembro: `cadencia-20260904T023630Z.dump` (UTC).
- O backup preventivo anterior, `cadencia-20260902T104801Z.dump`, permanece registrado e validado.
- O teste de restauração completo foi concluído em 2 de setembro de 2026 com o dump `cadencia-20260902T104801Z.dump`: um PostgreSQL 17 temporário restaurou o arquivo com sucesso, apresentou 15 tabelas públicas e `cadencia_schema_migrations`, e foi removido ao final. O banco e os volumes de produção não foram alterados.

## Auditoria da VPS e pendências operacionais

O Cadência está isolado, mas a VPS hospeda outros aplicativos. Foram observadas portas Docker publicadas para serviços como Rotas, Despesas, Estoque, n8n, Immich, Uptime Kuma, Tecboard e Nginx Proxy Manager.

O teste externo realizado a partir do ambiente atual confirmou acesso à porta 22 e à porta 2283 (Immich); as demais portas testadas não responderam externamente. A política local de entrada ainda está permissiva (`accept`), não há `ufw` instalado e a cadeia `DOCKER-USER` está vazia.

Na auditoria somente leitura de 2 de setembro de 2026, o host também apresentou Home Assistant na porta 8123, além das portas já catalogadas. O processo nessa porta é o Python do Home Assistant (`/config`); a porta 8888 pertence ao `casaos-gateway` e a 2283 é a publicação Docker do Immich. O Nginx Proxy Manager possui os destinos `casaos.oraclecloud.com.br` → `100.67.151.30:8888` e `immich.photo.com.br` → `100.67.151.30:2283`, ambos por Tailscale. Existe um segundo container Cloudflare Tunnel, separado do túnel dedicado do Cadência, que encaminha o Immich; seus logs recentes registraram reconexão bem-sucedida e aviso de versão desatualizada. Os testes externos confirmaram inicialmente apenas 22 e 2283 acessíveis. Em seguida, foi aplicada uma regra persistente na cadeia `DOCKER-USER` para bloquear `tcp/2283` somente pela interface pública `enp0s6`; as regras TCP públicas `22`, `81`, `2283`, `8096` e `8097` também foram removidas da Oracle Cloud, restando somente ICMP. Immich continua respondendo via Tailscale e loopback, e Cadência foi validado após as alterações.

Em 3 de setembro de 2026, uma auditoria somente leitura pelo Tailscale mediu 2 vCPUs, 11 GiB de RAM total, 8,2 GiB disponíveis, nenhum swap e 118 GiB livres no disco raiz (40% usado). A carga estava baixa (0,13 / 0,05 / 0,01), mas a ausência de swap exige cautela. Havia 23 containers ativos; os maiores consumos observados foram Immich (servidor e machine learning), n8n e Home Assistant. O Ollama foi instalado isoladamente no serviço `cadencia-ollama-1`, limitado a 4 GiB de memória, 1 CPU e uma chamada simultânea, somente na rede Docker interna e sem porta publicada. O modelo `qwen3:4b-instruct` foi baixado e uma inferência simples retornou `OK`. Com o modelo carregado, o container chegou a aproximadamente 3,3 GiB e uma chamada levou cerca de 72 segundos, consumindo praticamente 100% do limite de CPU; por isso o serviço foi parado após o teste. A API foi recriada com `AI_ENABLED=true` e `AI_PROVIDER=worker`, permaneceu saudável e respondeu `/ready`; a VPS voltou a aproximadamente 8,1 GiB disponíveis.

Também em 3 de setembro, a versão ativa do Worker `flat-rice-6724` foi atualizada para o modelo Groq disponível `openai/gpt-oss-20b`, após o identificador anterior deixar de existir. A rota protegida foi testada com payload mínimo e token válido, sem expor o segredo; o endpoint legado do Worker permaneceu preservado.

Após o teste autenticado mostrar respostas interrompidas, a versão `35f24685` do Worker passou a usar `max_completion_tokens: 512` e `reasoning_effort: 'low'`. A rota também rejeita respostas cujo `finish_reason` não seja `stop`, permitindo que a API use o fallback determinístico em vez de exibir texto incompleto. Os testes autenticados de 3 de setembro para “Giro de base” e “Subidas controladas” retornaram explicações completas.

Pendências, sem executar bloqueios automáticos:

1. Completar o mapa de cada domínio, túnel e proxy dos aplicativos existentes.
2. Monitorar as regras de rede da Oracle Cloud; as regras TCP públicas desnecessárias já foram removidas.
3. Verificar periodicamente o acesso administrativo pelo Tailscale; novas conexões SSH pela interface pública já estão bloqueadas.
4. Fechar outras portas diretas desnecessárias, especialmente serviços que já usam proxy; `2283` do Immich já está bloqueada na interface pública.
5. Definir cópia externa dos backups e monitoramento de falhas.
6. Atualizar esta documentação após cada mudança de infraestrutura.

### Décima primeira fatia de melhorias — rotação segura da recuperação (commit `ac8ed3b`)

- O catálogo geral passa a ter o protocolo `active_recovery`, apresentado como **Recuperação ativa**. Ele é selecionado de forma determinística para uma sessão de base na quarta semana do ciclo, que já usa multiplicador de recuperação, esforço-alvo RPE 3,5 e instrução de pedal leve contínuo.
- A escolha reutiliza a evidência geral `acsm-1998` e não copia dose de um estudo específico. A sessão não cria modalidade nova, não aumenta carga, não usa sprint, potência obrigatória ou metas fisiológicas universais.
- Limitação ativa, dor e sinais recentes de recuperação insuficiente continuam vencendo a variação e produzem `Giro leve protegido`. A regra também não altera a seleção dos protocolos específicos de estrada ou XCO.
- A tela de novidades foi atualizada para `0.9.0`, conforme a decisão de comunicar toda funcionalidade visível. Esta fatia foi validada localmente e está no commit `ac8ed3b`; ainda não foi publicada ou aplicada na produção.

Validação desta fatia: `go test -count=1 ./...`, `go vet ./...` e `npm run build` passaram. O build manteve apenas o aviso preexistente do Vite sobre importação JSON e classificação de rotas dinâmicas. Não foi feita validação visual no navegador nesta etapa.

Arquivos desta fatia: `backend/internal/planning/protocols.go`, `backend/internal/planning/service.go`, `backend/internal/planning/service_test.go`, `frontend/lib/release.ts`, `docs/cycling-evidence-catalog.md`, `docs/training-adaptation-rules.md`, `docs/project-status.md`, `docs/architecture-decisions.md`, `docs/README.md` e `planejamento.md`. Não foram alteradas migrações, infraestrutura ou produção.

### Décima segunda fatia de melhorias — registro explícito de treino não realizado

- A interface passa a oferecer **Não realizei** para treinos `planned` ou `adapted` cuja data já passou. A confirmação registra o treino como `skipped` sem criar uma sessão artificial.
- A nova rota `POST /v1/workouts/{workoutID}/missed` valida o plano ativo, o estado e a data no PostgreSQL. Treinos futuros, iniciados, concluídos ou já encerrados não podem usar essa transição.
- O registro fecha a pendência vencida para a leitura de aderência, mas não reage automaticamente: não há reagendamento, sessão substituta, aumento/redução de carga ou inferência de destreinamento.
- A tela de novidades foi atualizada para `0.10.0`. A proteção contra divergência de hidratação calcula a data local da ação somente depois do primeiro render. Não houve migração, mudança de infraestrutura, deploy ou alteração do motor prescritivo `rules-v1`.

Validação desta fatia: `go test -count=1 ./...`, `go vet ./...`, `npm run build`, `oxlint` do componente alterado, OpenAPI, teste transacional PostgreSQL com `ROLLBACK`, consulta de histórico e confirmação visual no navegador local passaram. O lint geral ainda aponta débitos preexistentes em arquivos não tocados. O commit `051d285` foi feito; não foi feito deploy.

### Décima terceira fatia de melhorias — piloto de intervalos intensos para estrada

- O catálogo local passa a ter `road_high_intensity_intervals`, apresentado como **Intervalos intensos de estrada**. O estímulo usa até cinco blocos de 8 minutos com 4 minutos leves, alvo RPE 8 e uma única sessão de qualidade por semana; a estrutura reduz blocos quando a duração adaptada não comporta o formato completo.
- A seleção exige disciplina `road`, nível avançado, pelo menos oito semanas e três pedais semanais recentes, avaliação submáxima apta, objetivo de performance/evento, pelo menos 75 minutos disponíveis, ciclo alternado e semana de construção. Dor, limitação, recuperação insuficiente, dados inelegíveis, baixa consistência e perfis abaixo do avançado continuam impedindo o piloto.
- A fonte principal é `road-block-comparison-2025`, complementada por `rosenblat-2020`. O estudo recente envolveu ciclistas bem treinados e blocos concentrados; o Cadência não copia sua frequência, seu RPE ou sua carga. A implementação local é uma adaptação conservadora, sem potência obrigatória, sem sprint máximo e sem alteração do `rules-v1` fora dessa escolha contextual.
- A funcionalidade é visível, então `frontend/lib/release.ts` foi atualizado para `0.11.0` e a tela de novidades informa a disponibilidade restrita. A implementação foi registrada no commit local `4312fa9`; não houve deploy, migração ou mudança de infraestrutura.

### Correção da semana de recuperação — versão local 0.11.1

- A quarta semana do ciclo não transforma mais o slot de qualidade em sessão de qualidade. O pedal mais longo continua como `Endurance contínuo` e os demais passam a `Recuperação ativa`, preservando o multiplicador reduzido.
- Isso impede que `Ritmo de prova controlado`, `Tempo controlado` ou intervalos apareçam na semana marcada como `RECUPERAÇÃO`, inclusive quando há meta de prova, avaliação apta e preferência por intervalos.
- A tela de novidades foi atualizada para `0.11.1`. O teste de regressão para meta de prova e a suíte Go completa passaram, assim como `go vet`; não houve commit, deploy, migração ou mudança de infraestrutura nesta correção.

### Auditoria de segurança e correções — versão 0.12.0 publicada

Após a revisão do código, foram corrigidos os bloqueadores funcionais e de segurança que podiam afetar esta etapa: sessões `adapted` agora podem ser iniciadas; corpos JSON da API têm limite e rejeitam campos desconhecidos; autenticação possui limites por janela; mutações autenticadas exigem evidência de origem; respostas recebem cabeçalhos de proteção; cadastro e recuperação reduzem enumeração de contas; e o timestamp do início do treino não é renderizado antes da hidratação do cliente.

Também foi corrigida a regra de meta de prova: datas passadas são rejeitadas, a comparação usa o fuso local de forma consistente e a fase específica só é elegível na janela próxima ao evento, preservando a progressão regular para eventos distantes. A data e a distância ficam no snapshot do plano. O resumo semanal usa trava advisory transacional para impedir execução concorrente do timer e de uma execução manual. A tela de novidades só grava a confirmação depois de o usuário dispensá-la, e `APP_VERSION`/`UPDATE_NOTES` foram atualizados para `0.12.0`.

Validação local desta fatia: `go test -count=1 ./...`, `go vet ./...`, `npm run build`, lint direcionado dos componentes alterados e `npm audit --omit=dev --audit-level=high` passaram; este último reportou zero vulnerabilidades no grafo de produção. O lint geral ainda possui pendências anteriores fora desta fatia. Os avisos restantes do grafo de desenvolvimento não têm correção automática disponível e não entram na imagem/runtime de produção. `govulncheck` não está instalado neste ambiente, portanto não foi usado como evidência desta rodada.

As correções desta auditoria e o pin do digest do Tunnel foram commitados em `e803d46` e `61d7939`. O deploy oficial foi concluído na VPS em 11 de setembro de 2026 após backup, build, manutenção e validação dos serviços. A produção está no commit `61d7939`/versão `0.12.0`; o compose fixa `cloudflare/cloudflared@sha256:e39ee8…`, correspondente ao `cloudflared 2026.7.3` ARM64 validado na VPS.

## Feedback de produto e recebimento dos relatos

O fluxo inicial foi desenhado para a divulgação do MVP em grupos de ciclismo: cada pessoa cria uma conta, abre a aba `Feedback` e envia uma categoria, uma nota e um relato livre. O backend exige autenticação, valida tamanho e categoria e armazena o registro em `user_feedback` ligado ao usuário; ele não altera o plano nem dispara IA.

Nesta primeira etapa, os relatos continuam centralizados no banco e não geram um e-mail individual. O recebimento escolhido é um resumo semanal por e-mail, enviado pelo job separado ao endereço administrativo `FEEDBACK_DIGEST_TO`; os relatos são marcados como enviados para não reaparecerem no próximo resumo. O timer systemd está ativo na VPS e o primeiro ciclo será observado quanto a entrega e utilidade. Uma tela administrativa protegida ou exportação controlada pode ser avaliada depois, se o volume justificar. Não expor o banco nem liberar uma listagem administrativa ao usuário final faz parte do escopo de segurança.

## Próximas etapas do produto

O MVP de ciclismo está concluído. As próximas atividades são de operação e evolução controlada, não de implementação obrigatória para considerar esta versão pronta:

1. Observar feedback real e o resumo semanal do Resend, acompanhando entrega e utilidade sem transformar um caso isolado em autorização de carga.
2. Manter cópias externas dos backups e concluir o hardening da VPS sem interromper Tailscale, Cloudflare ou os demais aplicativos.
3. Reduzir gradualmente o débito do `npm run lint`; os testes Go, `go vet` e o build do frontend permanecem aprovados, mas o lint geral ainda possui pendências antigas.
4. Continuar a revisão científica e a coleta longitudinal. `rules-v1` continua como única autoridade; os shadows não devem ganhar autoridade sem calibração, efeito longitudinal e revisão adequada.
5. Avaliar integrações externas, como Strava, somente depois de definir escopo, consentimento, custos e segurança dos tokens.

Corrida e musculação estão fora deste produto e não devem reaparecer como tarefas do Cadência. O histórico abaixo preserva as decisões e validações das fatias anteriores; ele não representa pendências atuais.

### Vigésima primeira fatia — contexto detalhado de segurança do perfil — 13 de setembro de 2026

O formulário de limitações da etapa 2 do perfil agora permite registrar, opcionalmente, localização, intensidade percebida de 1 a 10, movimento agravante e data de início. O backend normaliza espaços, limita o tamanho dos textos, rejeita intensidade fora da faixa e não aceita data futura. A tela informa que esses dados não são diagnóstico e mantém a recomendação de orientação profissional quando aplicável.

A migração `000022_limitation_context` adiciona os campos ao PostgreSQL sem apagar registros existentes. A consulta do planejamento continua lendo somente o tipo da limitação e a recomendação de liberação profissional; portanto, os detalhes não entram como diagnóstico, não alteram a duração ou o RPE e não transferem autoridade ao `rules-v2`. O `rules-v1` e os planos existentes permanecem inalterados.

A versão local passou para `0.21.0` e a nota foi registrada em `frontend/lib/release.ts`, para aparecer na tela de novidades após a atualização. A migração `000022` foi aplicada no PostgreSQL local e a validação manual confirmou persistência e remoção da limitação. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram. O `npm run lint` geral continua apontando pendências anteriores em arquivos do projeto, além dos avisos do próprio `page.tsx`; elas não foram ampliadas para uma limpeza fora do escopo. A implementação foi registrada no commit `9514a00`; ainda falta backup, aplicação da migração em produção e autorização própria para publicação. A produção permanece em `0.20.0` e `000021`.

### Continuidade — erros de autenticação separados de falhas da API — versão local `0.22.0`

O cliente HTTP agora preserva o status da resposta em `ApiError` e traduz falhas de conexão. Nas telas autenticadas, somente `401 Unauthorized` redireciona para `/entrar`; falhas `500`, indisponibilidade da API ou problemas temporários de banco permanecem na rota solicitada e exibem uma mensagem com opção de tentar novamente. Isso evita mascarar falhas operacionais como sessão expirada.

A mudança é somente frontend, não altera autenticação, banco, prescrição ou produção. A nota `0.22.0` foi adicionada à tela de novidades. `npm run build` e `git diff --check` passaram; o lint direcionado continua apontando regras antigas já existentes no `api.ts` e em páginas do frontend. A validação manual confirmou a permanência da rota com a API desligada e o redirecionamento quando a sessão realmente expira. O commit `77e57ec` foi registrado e está no remoto; produção permanece em `0.20.0` até publicação própria.

### Continuidade — integridade do registro pós-treino mais clara — versão local `0.23.0`

O gate `data-integrity-v1` agora identifica também uma combinação operacionalmente incompatível entre distância e duração, sem transformar o corte em limite fisiológico ou prescrição de velocidade. O registro original continua salvo, mas permanece fora da observação histórica quando há inconsistência.

Após concluir um treino, a tela passa a informar quando o registro foi preservado para revisão e não será usado no histórico observado. A nota `0.23.0` foi adicionada à tela de novidades. A mudança não altera autenticação, banco, catálogo, `rules-v1` ou infraestrutura. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram. A validação manual confirmou `distance_duration_incompatible`, `eligible_for_history: false`, `progression_eligible: false` e `used_for_prescription: false` após concluir um treino com 3 minutos e 55 km. O commit `74f9493` foi registrado; produção permanece em `0.20.0` até deploy autorizado.

## Como iniciar localmente

1. Inicie o Docker Desktop.
2. Na raiz, execute `docker compose up -d postgres`.
3. Inicie a API com `pwsh -NoProfile -File scripts/run-api.ps1`.
4. Em outro terminal, entre em `frontend/` e execute `npm run dev`.
5. Acesse `http://localhost:3000`.
6. API local: `http://localhost:8080/health` e `http://localhost:8080/ready`.

Para testar o PWA localmente, pare o servidor de desenvolvimento e execute `npm run build` e `npm run preview:pwa` dentro de `frontend/`.

## Como retomar

Antes de alterar o projeto:

1. Leia este arquivo, [`docs/README.md`](README.md), `README.md`, `docs/architecture-decisions.md`, `docs/training-cycle-lifecycle.md`, `docs/training-adaptation-rules.md` e `docs/cycling-evidence-catalog.md`.
2. Confira `git status` e os commits recentes.
3. Preserve os bancos PostgreSQL local e da VPS.
4. Não publique, faça commit ou altere infraestrutura sem autorização explícita.

### Continuidade — correção segura de métricas do pedal — versão local `0.24.0`

Sessões concluídas marcadas por `data-integrity-v1` como `incomplete` ou `inconsistent` agora podem receber uma correção controlada somente nas métricas opcionais do pedal: distância, elevação, potência média e frequência cardíaca média. A rota autenticada `POST /v1/workouts/{workoutID}/correct` exige que o treino esteja concluído e inelegível; duração, RPE, feedback, plano ativo e prescrição ficam fora do escopo da operação.

Cada correção preserva os valores anteriores em `workouts.explanation.data_integrity_corrections`, reavalia o gate de integridade dentro da mesma transação e só permite que a sessão volte à observação histórica quando os dados corrigidos forem coerentes. A interface explica que campos vazios removem a métrica e informa que o plano não será recalculado. `rules-v1` continua prescritivo e `used_for_prescription` permanece falso.

Validação concluída localmente: `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram. O build manteve apenas os avisos preexistentes do Vite sobre importação JSON nativa e classificação de rotas dinâmicas. No navegador, uma sessão com 3 minutos e 55 km foi corrigida para `0,3 km`; a mensagem de sucesso apareceu, o aviso desapareceu após `F5`, duração e RPE permaneceram inalterados e a consulta PostgreSQL confirmou `status: valid`, `distance_km: 0.3` e o valor original `55` no histórico de correção. A API precisou ser reiniciada para carregar a rota nova; sem a sessão, a rota respondeu `401`, confirmando que o endpoint estava registrado. Não houve migração, deploy ou alteração de infraestrutura; a produção permanece em `0.20.0`.

### Continuidade — contexto estruturado do feedback pós-treino — versão local `0.25.0`

O formulário de conclusão de um pedal agora permite registrar, de forma opcional e controlada, satisfação da sessão em escala de 1 a 5, terreno (`flat`, `rolling`, `hilly`, `mixed`, `technical` ou `indoor`) e condições externas (`normal`, `heat`, `cold`, `wind`, `rain`, `poor_visibility` ou `other`). O backend valida as faixas e listas permitidas, a migração `000023_feedback_context` adiciona os campos sem reescrever feedbacks antigos e o histórico de `/atividades` passa a exibir os valores disponíveis.

Os três sinais também aparecem no `post-workout-context-v2` e no `decision_audit.data_used` somente como observação. Eles não alteram o `rules-v1`, não liberam progressão e não entram como autorização de carga; a prescrição continua isolada até haver calibração e evidência longitudinal suficientes. A documentação OpenAPI e a nota `0.25.0` foram atualizadas.

A validação local passou com `go test -count=1 ./...` usando cache local do Go, `go vet ./...`, `npm run build`, o teste SQL transacional da migração e `git diff --check`. No navegador, o formulário exibiu os três controles, uma sessão foi concluída com satisfação `5/5`, terreno ondulado e vento, o plano mostrou os dados e `/atividades` confirmou a persistência. A consulta PostgreSQL confirmou `post-workout-context-v2`, estado `observed` e os três campos em `decision_audit.data_used`. Não houve deploy; a produção permanece em `0.20.0` e `000021`.

### Continuidade — consistência do contexto estruturado no shadow — versão local `planned-vs-actual-v2`

A revisão após a `0.25.0` encontrou uma diferença de cobertura: satisfação, terreno e condições externas já eram armazenados, exibidos e considerados pelo `post-workout-context-v2` e pela auditoria, mas não eram validados pelo gate de integridade nem propagados para `planned_vs_actual`. A cadeia observacional agora usa os mesmos valores e as mesmas listas controladas nos três pontos.

Campos opcionais ausentes ficam explícitos em `missing_data`; valores inválidos tornam a comparação e a integridade `not_evaluated`/`inconsistent`, conforme o componente, sem apagar o feedback. A conclusão e a correção de métricas preservam esse contexto durante a reavaliação. Não houve migração, mudança visual, atualização de release, deploy ou alteração do `rules-v1`; os campos de autoridade continuam falsos.

### Continuidade — cobertura longitudinal do feedback estruturado — versão local `training-history-v5`

As consultas de histórico agora contam, nas janelas de 7/28/42 dias e nos seis períodos semanais, as sessões elegíveis com satisfação, terreno e condições externas válidos. A cobertura é separada por campo para distinguir uma sessão que informou apenas parte do contexto; ausências ficam explícitas no `missing_data` do snapshot e da comparação.

O snapshot passou a `training-history-v5` e o comparador a `period-comparison-v3`. A mudança é somente observacional: não interpreta tendência, tolerância ou efeito longitudinal, não alimenta progressão e mantém `rules-v1` como autoridade. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram; não houve migração, mudança visual, release, deploy ou alteração de infraestrutura.

### Continuidade — catálogo com pedal longo explícito — versão local `0.26.0` validada

O maior slot de disponibilidade do ciclo agora é apresentado como `Pedal longo` e usa a chave estável `long_endurance`. A sessão mantém o mesmo RPE-alvo 5, duração limitada pelo nível, disponibilidade e multiplicador, estrutura contínua e todas as proteções existentes; a alteração diferencia o catálogo sem aumentar carga.

Os shadows de periodização e seleção de estímulos reconhecem a nova chave como endurance longo. A nota local `0.26.0` foi adicionada, sem migração, deploy ou alteração de infraestrutura. A validação automatizada e a conferência manual do novo nome passaram.

### Deploy da versão `0.27.0` — 14 de setembro de 2026

O perfil agora diferencia **Não informar**, **Estou treinando regularmente** e **Estou retornando após uma pausa**. Somente a última opção ativa o protocolo `return_after_break`, apresentado como **Retorno gradual**; a regra limita as sessões a 45 minutos e RPE 3,5 e substitui qualidade e maior volume durante a retomada. Semanas preenchidas, sozinhas, não reduzem o plano.

As proteções de limitação, dor e recuperação continuam prioritárias; os shadows reconhecem a necessidade de retorno sem ganhar autoridade prescritiva. A nota `0.27.0` foi ajustada e a versão foi publicada sem migração nova ou alteração de infraestrutura. O backup `cadencia-20260914T102918Z.dump` foi criado e verificado; API, frontend, PostgreSQL e Tunnel ficaram saudáveis, `/ready` respondeu corretamente, os dois domínios públicos retornaram HTTP 200 e o HTML público contém `0.27.0`. A validação manual do menu e dos dois comportamentos passou. A release do GitHub ainda não foi criada.

### Estado atual do checkout — contexto de equipamento e sinais de segurança — base local `0.29.0`

- O feedback pós-treino agora aceita `equipment_used` opcional, limitado a 120 caracteres. O valor é persistido, aparece no resultado e em `/atividades` e entra nas leituras observacionais sem alterar carga ou prescrição.
- O perfil agora aceita sintomas de alerta durante/depois do treino e uma restrição médica atual. A API limita os sintomas a cinco opções controladas, rejeita duplicidades e mantém o contexto sem tratá-lo como diagnóstico.
- O planejamento registra `safety_context` no snapshot e explica quando há restrição médica. A proteção de limitação existente continua vencendo qualidade, taper e progressão; além disso, o início revalida uma limitação criada depois do plano e bloqueia sessões acima de RPE 4, sem permitir bypass; `rules-v1` permanece prescritivo.
- A validação de conclusão passou a rejeitar RPE/distância não finitos e contexto de equipamento acima do limite. As migrações `000024_equipment_feedback` e `000025_limitation_safety_signals` são aditivas.

Validação concluída no checkout local: `go test -count=1 ./...`, `go vet ./...`, `npm run build`, `git diff --check` e os testes SQL transacionais `database/tests/000024_feedback_equipment.sql` e `database/tests/000025_limitation_safety_signals.sql` passaram. A validação manual no navegador também passou, incluindo os ajustes responsivos; a entrega foi registrada nos commits `8ff96e7` e `1da6d91`. O `npm run lint` geral continua falhando por débitos anteriores em componentes e páginas amplas, inclusive regras antigas de acessibilidade e navegação; isso não foi ampliado nem tratado como parte desta fatia. O deploy ainda está pendente, e a produção continua em `0.27.0`/migração `000023`.

### Continuidade — metadados científicos e templates auditáveis — migração local `000026`

A base científica passa a registrar população estudada, objetivo, estímulo, benefícios esperados, limitações, riscos, contraindicações, confiança, data de revisão e regras relacionadas. A migração `000026_scientific_source_metadata` preserva as fontes existentes, usa `not_calibrated` quando a confiança ainda não foi revisada e impede que ausência de calibração seja apresentada como certeza.

Os protocolos já selecionáveis passam a anexar ao treino metadados operacionais versionados: objetivo fisiológico e prático, indicação, contraindicação, nível, pré-requisitos, orientação opcional por frequência cardíaca/potência/cadência, interrupção, progressão e regressão. Duração, RPE, aquecimento, parte principal, recuperações e desaquecimento continuam no próprio treino estruturado. Esta fatia melhora os tópicos 3 e 4 sem criar novo estímulo, alterar carga, mudar o `rules-v1` ou exigir mudança visual.

A migração foi aplicada e registrada somente no PostgreSQL local. O teste SQL transacional confirmou os 25 registros com metadados e rejeitou confiança fora da lista controlada. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram. O lint geral continua com os débitos já registrados; nenhum erro aponta para os arquivos alterados nesta fatia.

### Continuidade — gates de adaptação e recuperação pós-prova — candidata local `0.30.0`

O campo `readiness_assessment.state` agora separa o contexto atual — dados insuficientes, cautela, recuperação, retorno, baixa consistência, preparação específica para evento ou estabilidade observada — da experiência declarada. A classificação permanece observacional e não autoriza progressão sozinha.

A migração `000027_adaptation_integrity_gate` protege a adaptação ativa do `rules-v1`: feedback parcial, duração/RPE/fadiga ausentes ou inválidos e sinais protetivos nos 14 dias anteriores não alteram treinos futuros. Quando a adaptação é permitida, o treino alterado recebe `status: adapted`, preservando o ciclo de estados já suportado pela API.

O protocolo `post_event_recovery` usa a janela de até sete dias após o evento, limita a sessão a 45 minutos e RPE 3,5 e registra as fontes `post-competition-recovery-2019` e `recovery-umbrella-2024` na migração `000028`. A evidência é heterogênea; o protocolo é uma proteção operacional, não tratamento nem dose universal. Retorno, dor, limitação e recuperação insuficiente prevalecem.

A migração `000029_average_cadence_metric` registra `average_cadence_rpm` entre 1 e 300 como métrica opcional. O valor é exibido no resumo e no histórico, validado no banco, API e integridade, e entra somente como campo observado ou ausente em `planned-vs-actual-v3`; não cria meta de cadência, não interpreta desempenho e não altera o `rules-v1`.

Quando o histórico de 28 dias registra treino perdido ou vencido, o `rules-v1` ativo adia a sessão de qualidade e explica a decisão em cada sessão; o shadow continua auditando a necessidade e não ganha autoridade adicional.

Os fixtures SQL `000005`, `000020`, `000027`, `000028` e `000029` foram executados localmente em transações revertidas. `go test -count=1 ./...`, `go vet ./...`, `npm run build`, o lint específico dos arquivos alterados e `git diff --check` passaram. O lint geral mantém apenas débitos anteriores fora desta fatia. Esta fatia ainda não foi commitada, publicada ou aplicada na produção; a produção continua em `0.27.0` e schema `000023`.

### Auditoria real do roadmap antes da candidata `0.30.0`

Implementação agora fechada ou coberta por base testável: escopo exclusivo de ciclismo (tópico 14), parte do catálogo e elegibilidade (4), prontidão observacional (1), regras versionadas em shadow (2), diferenciação por situação de treino (5), integridade e correção auditável (11), coleta estruturada de feedback (12), auditabilidade (13) e regressões automatizadas principais (15).

Ainda não é correto marcar como validados em campo: adaptação em ciclo fechado com autoridade (6), calibração de carga/progressão e efeito da prescrição (7), periodização individual de longo prazo (8), seleção plenamente orientada pelo efeito (9), calibração de segurança clínica (10), novos protocolos fora do catálogo elegível (3 e 4) e critérios que exigem dados reais (16). A matriz de aceitação automatizável do tópico 15 está fechada; as condições restantes dependem de revisão científica específica, volume longitudinal e decisão explícita para ativar qualquer autoridade nova.

### Fechamento verificável do roadmap — candidata local `0.30.0`

A matriz [`roadmap-acceptance.md`](roadmap-acceptance.md) passa a relacionar cada um dos 16 tópicos de `melhorias.md` ao código, contrato e testes que o cobrem. Ela diferencia o que está implementado no checkout das condições externas que nenhum código pode substituir: dados longitudinais, revisão científica/clínica e autorização para alterar a autoridade de prescrição.

Cada sessão nova recebe `workout-decision-audit-v1` dentro de `explanation`: regras avaliadas e aplicadas, dados usados e ausentes, restrições, alternativas descartadas e condições de mudança. A tela do plano apresenta esse contexto de forma recolhível em **Ver detalhes da decisão**. O campo não é um shadow: descreve o `rules-v1` que efetivamente gerou a sessão, com confiança explicitamente `rule_based_not_calibrated`.

O contrato OpenAPI e o tipo do frontend foram alinhados a `planned-vs-actual-v3`; a versão anterior de ambos ainda declarava `v2` mesmo depois de o backend passar a observar a cadência média. A entrega continua local, sem commit, deploy ou migração em produção.

### Vigésima segunda fatia — piloto local de limiar controlado — versão `0.28.0` validada localmente

O perfil agora oferece a preferência opcional **Limiar**. O motor pode apresentar **Limiar controlado** somente para estrada ou indoor, nível avançado, objetivo de performance/prova, avaliação submáxima apta, oito semanas de treino recente, três pedais semanais, pelo menos 60 minutos disponíveis e fase compatível com o evento. A sessão usa três blocos de 8 minutos em RPE 7,5 com 4 minutos leves, sem potência universal ou estimativa automática de limiar.

O protocolo permanece no `rules-v1` local como piloto explícito e não altera o `rules-v2`, os shadows, a carga por feedback ou as proteções de dor e recuperação. Não há migração. `go test -count=1 ./...`, `go vet ./...`, `npm run build` e `git diff --check` passaram, e a validação manual confirmou a seleção elegível e a não seleção nos bloqueios. A funcionalidade foi registrada no commit `d6e36ec`; o commit `011b204` removeu os artefatos de cache gerados e adicionou `.gocache/` ao `.gitignore`. Produção continua na `0.27.0`, sem deploy ou release desta fatia.

## Endurecimento operacional — publicado na `0.33.0` (26–27/09/2026)

Conjunto de melhorias de robustez publicado em 26/09/2026 (PR #5 e #18), a partir do diagnóstico do incidente de 14/09 (schema defasado atrás de healthchecks verdes) e da revisão geral do projeto. A versão local do frontend passou para `0.33.0`.

**Schema e deploy**
- A API confere na inicialização se todas as migrações de `database.RequiredMigrations` estão em `cadencia_schema_migrations`. Em produção, a divergência é fatal; fora dela, apenas um aviso. `GET /ready` retorna `503 schema_behind` enquanto faltar migração (em produção). `TestRequiredMigrationsMatchFiles` impede esquecer de atualizar a lista ao criar uma migração.
- O `HEALTHCHECK` do container da API usa `/ready`; o tunnel só sobe com a API pronta.
- `migrate.sh`: lock consultivo por transação, checksum das migrações aplicadas (coluna aditiva `checksum`), `DRY_RUN=1` e `MIGRATE_STRICT=1`.
- `infrastructure/cadencia/scripts/deploy.sh` automatiza fast-forward, backup, build, migrações, recriação, espera por `/ready` e smoke test (público e autenticado).

**CI**
- `.github/workflows/ci.yml`: `gofmt`, `go vet`, `go test -race`, `govulncheck`; migrações + fixtures SQL em PostgreSQL 17; `tsc`, `oxlint`, `vitest`, build e `npm audit` do frontend. Dependabot para gomod, npm, docker e actions.
- O job `database` roda as fixtures SQL pela primeira vez em CI: se falhar, o motivo provável é uma fixture que dependia de dados do banco de desenvolvimento, não da migração.

**Autenticação**
- Login gasta o mesmo custo de bcrypt para e-mails inexistentes; falhas de login são limitadas também por conta (10 em 15 min), além do limite por IP.
- Novos endpoints `POST /v1/auth/change-password` e `POST /v1/auth/logout-others`, com cartão "Segurança do acesso" em `/configuracoes`.
- Sessões e tokens de e-mail expirados são removidos por uma rotina horária na API.
- Os links de desenvolvimento (`development_*_url`) só existem fora de produção **e** com `APP_BASE_URL` em loopback (falha fechada). `APP_ENV` só aceita `development`, `test` ou `production`; em produção `APP_BASE_URL` e `ALLOWED_ORIGIN` precisam ser `https`.

**Observabilidade e infraestrutura**
- Middleware com `X-Request-ID`, log de acesso estruturado (sondas saudáveis não são registradas) e recuperação de panic com JSON 500.
- Compose: imagens fixadas por digest, `mem_limit` (`API_MEM_LIMIT`, `FRONTEND_MEM_LIMIT`, `POSTGRES_MEM_LIMIT`) e rotação de logs.
- Backup: cópia externa criptografada (rclone `crypt`) no bucket `cadencia-backups` do Oracle Object Storage, com retenção de 60 dias por regra de ciclo de vida do bucket, e teste mensal de restauração (`test-restore.sh` + timer). O alerta por ping é opcional e não é usado (o monitoramento é pelo Uptime Kuma).
- Pool do PostgreSQL configurável (`DB_MAX_CONNS`, `DB_MIN_CONNS`); `WriteTimeout` acompanha o timeout da IA.

**Frontend**
- `apiRequest` com timeout, novas tentativas para GET e redirecionamento ao login quando a sessão expira em qualquer rota protegida.
- CSP e demais cabeçalhos de segurança em `next.config.ts` (verificados com `vinext start`; sem violações no Chrome).
- Service worker não falha mais a instalação quando `/offline` não existe (o precache falhava com `vinext start`).
- Removidos 56 componentes `ui/*` e 8 dependências sem uso; `perfil/page.tsx` (1.946 linhas) dividido em modelo, hook e quatro etapas; lint sem erros; `npm test` (vitest) e e2e Playwright (`npm run e2e`, exige API e banco locais).

**Deploy de 26/09/2026:** primeiro uso do `deploy.sh`. Backup preventivo `cadencia-20260926T233525Z.dump`; container do PostgreSQL recriado pela mudança de digest da imagem (volume intacto). A primeira tentativa parou no `DRY_RUN` do `migrate.sh` (tabela de produção sem a coluna `checksum`), corrigido no PR #18. O smoke test público falhou com 530 porque o tunnel ainda reconectava; `deploy.sh` passou a esperar até ~90 s. Conta de smoke test criada em produção (`smoke-test@cadencia.devsaulo.com.br`), credenciais em `/etc/cadencia/smoke.env` na VPS.

**Dependências e CI (26–27/09/2026):** mesclados após revisão e teste: `pgx` 5.11, `actions/checkout`/`setup-node`/`setup-go` v7, Alpine 3.24 na imagem da API, grupo de 21 atualizações do frontend, migração para Go 1.26 (exigida pelo `x/crypto` 0.57). Fechados sem mesclar: Node 26, Go 1.27, TypeScript 7, `@types/node` 26. O `vinext` beta.11 foi mesclado e **revertido**: passava no CI e em modo dev, mas `vinext start` falhava na imagem de produção (container `unhealthy`); o Dependabot passou a ignorar o `vinext`, e o CI ganhou o job `docker`. A `master` está protegida: 5 jobs obrigatórios do CI, sem force-push nem exclusão. Release publicado: [v0.33.0](https://github.com/Saulorangel87/App-de-treino/releases/tag/v0.33.0). Go 1.26 em produção desde 27/09/2026 (commit `4702d10`).

## Identidade visual "carta topográfica" — publicada na `0.35.0` (29/09/2026)

Motivo: o visual anterior (sidebar verde-escura, verde-limão, títulos em serifa, cards arredondados) seguia o padrão genérico de apps gerados por IA. O dono do produto escolheu, entre três direções (livro de etapa, ciclocomputador e carta topográfica), a carta topográfica, com atenção especial ao celular.

**Identidade**
- Papel de mapa, tinta, curvas de nível e trilha em vermelho. Títulos em Anybody (eixo de largura variável) e texto em Schibsted Grotesk.
- Escala de intensidade única no app inteiro, pela sinalização de trilhas: círculo verde (RPE 1–3), quadrado azul (RPE 4–6) e losango preto (RPE 7+) (`components/trail-symbol.tsx`).
- A estrutura do treino é desenhada como percurso com pontos de controle (`components/route-map.tsx`), gerado de forma determinística, sem medir o DOM.
- Marca nova: curvas de nível formando um "C" em volta de um cume vermelho (`components/brand.tsx`, favicon, ícones do PWA e `og.png`).

**Estrutura do frontend**
- `globals.css` (4.239 linhas) + `contrast-fixes.css` substituídos por tokens em `globals.css` e estilos por área em `app/styles/*.css`. Os nomes de classe das telas foram mantidos; a lógica das telas não mudou.
- `components/app-header.tsx` substitui a sidebar da home, o `AccountActions` e os links "Voltar ao painel": cabeçalho com seções e menu da conta no desktop, barra inferior fixa no celular (Hoje, Plano, Atividades, Evolução, Check-in).
- `Button`, `Input`, `Textarea` e `Label` deixaram de depender de utilitários do Tailwind/shadcn sem tema definido.
- Estilos inline da tela de importação trocados por classes.
- Manifesto com as cores novas e atalhos para Hoje, Check-in e Importar; cache do service worker `cadencia-static-v4` para renovar os ícones.

**Verificação:** `tsc`, `oxlint`, `vitest` (12 testes) e `vinext build` passaram. Todas as telas foram conferidas em 390 px e 1440 px com a API simulada no Playwright, sem rolagem horizontal e sem erros de JavaScript. O e2e (`npm run e2e`) não foi executado porque exige API e banco locais (Docker parado).

**Publicação (29/09/2026):** PR #39 (redesenho) e PR #40 (correção do alerta do CodeQL) mesclados na `master`, com os 5 checks obrigatórios do CI. Deploy pelo `deploy.sh` na VPS: fast-forward `1932a0e` → `c6635c7`, backup preventivo `cadencia-20260929T220231Z.dump` criado e verificado, `0 migração(ões) pendente(s)`, imagens da API e do frontend reconstruídas e `api`, `frontend` e `tunnel` recriados (PostgreSQL permaneceu ativo). `/health`, `/ready`, o frontend e `GET /v1/plans/current` autenticado responderam 200. O site público mostra a versão `0.35.0` e o manifesto, o `og.png` e a página de entrada com o visual novo. Ainda não testado num aparelho real: instalação do PWA com os ícones novos e o atalho de compartilhar do Android.

**Segurança do repositório (29/09/2026):** o `npm audit` do job `frontend` falhava em todo PR por dois avisos altos do `fast-uri` 3.1.6 (GHSA-58mr-gqgx-xq4g e GHSA-qw65-cvwx-89v3, dependência transitiva de `shadcn`). PR #37 atualizou só a entrada do lockfile para 3.1.8, porque o `npm audit fix` do npm 11.9 removia os campos `libc` dos pacotes nativos. O PR #36 do Dependabot foi mesclado depois e trouxe o `wrangler` 4.141.0, que fixa o `miniflare` com `undici` 7.29.0 (seis alertas, um alto); PR #38 subiu `wrangler` para 4.143.1 e `@cloudflare/vite-plugin` para 1.62.1 (lockfile gerado com npm 12.1). O code scanning (CodeQL) foi ativado e seu primeiro alerta (`go/incorrect-integer-conversion` em `config.go`, valores já limitados a 1–50) foi corrigido com `strconv.ParseInt(..., 10, 32)` no PR #40. Resultado: 0 alertas no Dependabot, no code scanning e no secret scanning.

**Correção do aviso de novidades (29/09/2026):** ao abrir o app, o aviso de nova versão não travava a rolagem e a página de trás rolava (reproduzido em 4 tamanhos de tela). PR #42 criou o `useScrollLock` (também usado no modal da sessão), contenção de rolagem nos modais e altura `100dvh`. Publicado sem mudar a versão, para o aviso não reaparecer para todos. Deploy pelo `deploy.sh`: fast-forward `c6635c7` → `8d51e19`, backup `cadencia-20260929T222242Z.dump`, `0 migração(ões) pendente(s)`, `/health`, `/ready`, frontend e `GET /v1/plans/current` autenticado em 200. Release [v0.35.0](https://github.com/Saulorangel87/App-de-treino/releases/tag/v0.35.0) publicado no GitHub em 29/09/2026, apontando para `8d51e19`, depois da validação do dono do produto no celular. O aviso de novidades da `0.35.0` não foi revisto no aparelho, porque a conta já o tinha fechado; a próxima versão o exercitará de novo.


## Vínculo de atividade e proteção graduada do motor — publicados na `0.37.0` (30/09/2026)

**Vínculo de atividade importada (`0.36.0`).** A importação só sugeria o treino do mesmo dia e nenhum código gravava o vínculo; por isso a lista sempre mostrava "Sem treino vinculado". PR #45 adicionou `PUT /v1/activities/imported/{id}/workout` e `GET .../candidates`, o botão "Vincular" e "Desvincular", e a fixture `imported_activity_link.sql`. Sem migração. Publicado por `deploy.sh` (backup `cadencia-20260930T002403Z.dump`, `0 migração(ões) pendente(s)`), sem release próprio; o v0.37.0 cobre as duas versões.

**Proteção graduada do motor (`0.37.0`).** Motivo: um único relato de dor (ou fadiga média alta) nos últimos 28 dias travava o ciclo inteiro em "Giro leve protegido", porque `Generate` tira uma foto do histórico e monta as 4 semanas de uma vez, sem reavaliar depois. Trabalho em 5 etapas, cada uma em seu PR, com o plano e os critérios em [`../motor-protecao-cenarios.md`](../motor-protecao-cenarios.md):

- **Etapa 1 (PR #46):** teste de caracterização do comportamento antigo e tabela de cenários aprovada pelo dono do produto.
- **Etapa 2 (PR #47):** `assessProtection`, função pura de sinais datados com níveis (nenhuma, leve, moderada, forte), validade e rebaixamento por check-in bom.
- **Etapa 3a (PR #48):** o gerador aplica os níveis e cada treino grava `explanation.prescription_inputs`; `ReprescribeWorkout` reconstrói um treino futuro e restaura o original quando a proteção some.
- **Etapa 3b (PR #49):** leitura dos sinais dos últimos 14 dias, `Service.Reevaluate` ao concluir/corrigir treino e ao salvar o check-in, e a chave `PROTECTION_LEVELS_ENABLED`. Duas descobertas mudaram o desenho: a dor agora sempre conta, mesmo em sessão sem dados mínimos (o filtro de integridade da regra antiga descartava esse sinal); e a adaptação de curto prazo ativa vive no gatilho `feedback_adapts_future_workouts` do banco (não só no shadow em Go), então a reavaliação não sobrescreve os treinos que ele já reduziu.
- **Etapa 4 (PR #50):** aviso no plano, botão "Estou recuperado" (`POST /v1/protection/recovered`, tabela `recovery_self_reports`, migração `000032`), nota de versão `0.37.0` e contrato OpenAPI.

**Validação:** testes do backend e do frontend; fixtures SQL (inclui `protection_reevaluation.sql` e `account_deletion.sql`) e reversão da `000032` num banco descartável; fluxo real com API e PostgreSQL (21 verificações, nas variantes com e sem duração no treino concluído); verificação visual no celular e no desktop; e seis contas de demonstração no ambiente local do dono do produto, apagadas depois. Um primeiro teste real mostrou que o gatilho do banco não adapta treinos sem duração, o que confirmou a decisão de a dor contar sempre.

**Deploy:** a linha `PROTECTION_LEVELS_ENABLED=true` foi acrescentada ao `.env.production` da VPS (sem alterar o restante) antes do `deploy.sh`. Fast-forward `d9e3f4f` → `8786881`, backup preventivo `cadencia-20260930T110311Z.dump` criado e verificado, 1 migração aplicada (`000032`), API, frontend e túnel recriados. `/health`, `/ready`, frontend e `GET /v1/plans/current` autenticado responderam 200; a tabela nova existe, a chave vale `true` dentro da API e o endpoint novo responde 401 sem sessão. Release [v0.37.0](https://github.com/Saulorangel87/App-de-treino/releases/tag/v0.37.0), apontando para `8786881`, criado depois da validação do dono do produto.

**Pendências:** gerar um plano novo na conta em produção (os planos anteriores não trazem `prescription_inputs` e não são reavaliados), conferir os avisos de novidades no aparelho e concluir a etapa 5, a revisão das referências científicas de cada critério. Os prazos (3 e 7 dias, 14 para recorrência) e a redução de 10% são escolhas de produto, não doses da literatura.


**Etapa 5: auditoria das referências científicas (30/09/2026).** PR #52. A conferência contra o PubMed (API de metadados do NCBI e resumos originais) mostrou que nenhuma fonte cadastrada define prazos, limiares ou percentuais de proteção por dor ou fadiga; os níveis, os 3 e 7 dias, os 14 dias de recorrência e os 10% são escolhas de produto. Quatro referências tinham dados que não correspondiam ao link: `acsm-1998` (título de outro documento), `bourdon-2017` (link da revisão de Foster em vez do consenso de Bourdon), `impellizzeri-2020` (autor, ano e título de outro artigo, Foster et al. 2021) e `haddad-2017`/`impellizzeri-2020` (marcadas como revisão sistemática, mas são revisões narrativas). A migração `000033` as corrige, acrescenta o nível `narrative_review` e mantém as chaves, porque já estão gravadas nas explicações dos treinos. Os treinos afetados pela proteção em níveis e o aviso da tela passam a dizer que os prazos são critério do Cadência. As demais referências do catálogo não foram auditadas. Validação: testes do backend e do frontend, todas as fixtures e a reversão da `000033` num banco descartável, e fixture nova com verificação negativa. Deploy pelo `deploy.sh`: fast-forward `8786881` → `0ba6efa`, backup `cadencia-20260930T222018Z.dump`, 1 migração aplicada, `/health`, `/ready`, frontend e `GET /v1/plans/current` autenticado em 200; a chave `PROTECTION_LEVELS_ENABLED` continua `true` e os quatro registros corrigidos foram conferidos em produção. Publicado sem mudar a versão e sem release novo. O dono do produto conferiu os avisos de novidades no celular no mesmo dia.

## LGPD, termos e rodapé — publicados sem mudança de versão (30/09 a 01/10/2026)

**Motivo.** O app guarda dados de saúde e vai ganhar mais atletas (e, possivelmente, a integração com o Strava, que exige política de privacidade, consentimento e exclusão). Faltavam política, termos, acesso aos dados e prova do aceite.

- **PR #58 (`6b9134d`):** Política de Privacidade (`/privacidade`) e Termos de Uso (`/termos`), com os textos em `frontend/lib/legal.ts`; exportação de dados em Configurações. Texto conferido contra o código e a infraestrutura (IA recebe só dados do treino, sem analytics, senha com bcrypt, backup de 14 dias no servidor e 60 dias no bucket da Oracle, com regra de ciclo de vida conferida pelo dono do produto).
- **PR #59 (`2a64b4f`):** a exportação deixou de ser JSON e virou planilha `.xlsx` só com o essencial (conta, treinos realizados, atividades importadas; sem dados de saúde), com datas no formato brasileiro e formatação revisada; escritor `.xlsx` próprio (`backend/internal/xlsx`), sem dependência nova. Migração `000035_legal_acceptances`: o cadastro exige aceitar os textos e grava a versão; quem ainda não aceitou vê um aviso que bloqueia o app (Configurações e os textos continuam livres, para exportar ou apagar sem aceitar nada). A versão dos textos (`2026-10-01`) vive em `frontend/lib/legal.ts` e `backend/internal/legal/legal.go`; um teste exige que sejam iguais.
- **PR #61 (`395ea86`):** `cmd/account-export` e `scripts/account-export.sh` geram a cópia completa (com saúde e limitações) de um atleta na VPS, para os pedidos de acesso da política. Só lê o banco, roda pelo perfil `admin` do Compose, sem rede de saída. Um teste com banco falha se uma tabela com dados do usuário ficar fora da cópia.
- **PR #63 (`40898f8`):** rodapé compacto no celular (duas linhas, 59 px) e em coluna centralizada até 860 px.
- **Correções feitas no caminho:** a LGPD não exige o formato JSON (isso é redação do GDPR; uma afirmação minha anterior estava errada); um teste da planilha dependia da data do dia e foi corrigido.
- **Validação:** testes Go e do frontend, fixtures SQL (`000035_legal_acceptances.sql` e `account_deletion.sql` com a nova tabela), teste com banco da planilha e da cópia completa, build, planilha aberta no LibreOffice e em uma biblioteca independente, e fluxo no navegador (cadastro sem e com aceite, aviso para conta sem aceite, download). Em produção, após cada deploy: `/ready`, leitura autenticada do plano e rotas novas sem sessão = 401; o script da cópia foi testado com um e-mail inexistente.
- **Não foi criada release nova** (a versão visível continua `0.37.0`), por decisão do dono do produto.
- **Pendências:** conferência no celular pelo dono do produto; resposta do Strava (a política precisa ganhar a seção do Strava antes de qualquer conexão); automatizar a cópia completa com verificação de identidade só se o app escalar.

## Segurança da VPS — auditoria e contêineres sem privilégios (01/10/2026)

**Auditoria só de leitura.** SSH só por chave e restrito à Tailscale; as 18 portas testadas no IP público estão fechadas; segredos e backups com permissões corretas; contêineres sem root. Lacuna: capacidades padrão do kernel, elevação de privilégio possível e sistema de arquivos gravável nos contêineres do Cadência.

**Mudança.** `x-hardening` no Compose (`cap_drop: ALL`, `no-new-privileges`, `read_only` com `/tmp` em memória, `pids_limit`) aplicado à API, ao frontend, ao túnel e ao `account-export`. O PostgreSQL e os demais aplicativos da VPS não foram alterados. Validado localmente com as imagens de produção (API e frontend saudáveis; cadastro, plano, importação, planilha e cópia completa funcionando; túnel iniciando).

**Pendências (decisão do dono do produto):** reinício da VPS para o kernel novo, ajustes opcionais do SSH, Samba/rpcbind, revisão da Cloudflare. Detalhes em `infrastructure/cadencia/README.md`.

**Aplicado em 01/10/2026:** deploy `65214a4` (contêineres confirmados na VPS com `ReadonlyRootfs`, `CapDrop=[ALL]`, `no-new-privileges` e `pids=256`, sem erros de escrita nos logs) e reinício da VPS com o kernel novo (`7.0.0-1012-oracle`): 19 contêineres e todos os serviços voltaram, a API respondeu `/ready` e o frontend 200. TLS visto de fora: 1.3 negociado, HTTP redireciona para HTTPS e há HSTS. Correção: a afirmação inicial de que o TLS 1.0/1.1 era recusado vinha de um teste inválido (o cliente OpenSSL local já bloqueia essas versões); o painel mostrava a mínima em TLS 1.0. O dono do produto subiu a mínima para TLS 1.2 e, com um teste válido (nível de segurança 0, a partir da VPS), a recusa ficou confirmada.

**Incidente após o reinício (01/10/2026):** o Samba passou a negar acesso à pasta compartilhada ("Server virtual") no Windows. O reinício confinou o `smbd` pelo perfil AppArmor do Ubuntu, que não cobre `/DATA` (51 negações no log do kernel); o serviço antigo rodava fora do perfil desde agosto. Corrigido com regras só para essa pasta em `/etc/apparmor.d/local/usr.sbin.smbd`; listar e gravar foram testados no Windows e as negações pararam. Depois, o Samba foi restringido à Tailscale e ao próprio host com `hosts allow`/`hosts deny`; um primeiro ajuste por interface falhou e foi desfeito em poucos minutos, deixando o acesso do Windows fora do ar nesse intervalo. Lição: reiniciar a VPS pode ativar confinamentos e atualizações que o processo antigo não tinha; conferir os serviços que o dono do produto usa (Samba) logo depois, além dos contêineres.

## Treino futuro bloqueado e desfazer registro (01/10/2026, não publicado)

**Motivo.** Era possível iniciar e concluir um treino futuro e, depois de concluída, uma sessão (por exemplo, de teste) não podia ser apagada nem cancelada: ela ficava no histórico, na evolução, na proteção e na adaptação dos próximos treinos.

- **Início:** o treino precisa estar agendado para hoje ou antes (`409 workout_in_future`). A data local do atleta vem em `?date=`; o servidor a aceita só a até um dia da data UTC (`NormalizeLocalDate`).
- **`POST /v1/workouts/{workoutID}/undo`:** apaga a sessão e o feedback, restaura os treinos que o gatilho de adaptação havia alterado por causa dela (usando `previous_duration_minutes` e `previous_target_rpe`), devolve o treino ao plano, reabre o plano se ele havia sido concluído por esse treino e reavalia a proteção.
- **Tela:** aviso "Disponível no dia planejado" no treino futuro; botão "Desfazer registro" no concluído e "Reabrir treino" no não realizado, com confirmação.
- **Validação:** testes de banco (a reversão do ajuste, plano reaberto, treino de plano antigo ou de outra conta recusado, treino não realizado reaberto, início futuro, de hoje e do passado, e a data local à noite), testes do serviço e da rota, testes do frontend, um fluxo de 27 verificações contra a API local e 14 no navegador. Sem migração.
- **Achado no caminho:** o tempo planejado não é exigido em nenhum ponto. A duração é o cronômetro entre Iniciar e Concluir; sessões com menos de 1 minuto (duração 0) ficam gravadas, mas como dado `incomplete` e fora do histórico elegível, da evolução e da adaptação. Isso motivou o modo tarefa.

## Zonas de esforço no lugar do RPE (01/10/2026, não publicado)

**Motivo.** O RPE é pouco amigável para o ciclista, principalmente para quem usa sensor de frequência cardíaca. Zonas (Z1 a Z5) são a linguagem comum do ciclismo e ainda funcionam sem sensor, pelo teste da conversa.

- **Decisão de desenho:** zonas como camada de apresentação. O motor, o banco, a API e as evidências continuam em RPE; `backend/internal/zones` e `frontend/lib/zones.ts` guardam a mesma tabela (um teste do backend confere) e a ligam ao RPE. Detalhes em [`zonas-de-esforco.md`](zonas-de-esforco.md).
- **Feedback:** o formulário pergunta a zona (cinco cartões, com a planejada marcada). `POST /v1/workouts/{id}/complete` aceita `actual_zone`; clientes antigos com `actual_rpe` continuam funcionando, e a zona vence se vierem os dois.
- **Perfil:** campo opcional `max_heart_rate` (100 a 230 bpm, só com sensor de frequência) para mostrar cada zona em batimentos; com o FTP, também em watts.
- **Telas:** Plano, Hoje, estrutura do treino, cartão de adaptação, Atividades, Evolução, Recuperação e a planilha de dados falam em zona; os símbolos de trilha seguem as zonas (verde Z1 e Z2, azul Z3, preto Z4 e Z5), o que muda a cor de treinos de RPE 4 a 5 (de azul para verde) e de RPE 6,5 (de preto para azul). A aba Avaliação não mudou.
- **Validação:** testes das zonas no backend e no frontend (inclusive a tabela igual nos dois), da validação da frequência máxima, do feedback por zona e da planilha com banco; 17 verificações no navegador (plano, faixas em bpm e watts, formulário, atividades, Hoje, Evolução e perfil).

## Modo tarefa e origem da duração (01/10/2026, não publicado)

**Motivo.** Achado de leitura do código: o tempo planejado não é exigido em lugar nenhum. A duração era o cronômetro entre Iniciar e Concluir, e uma sessão iniciada e concluída em seguida (menos de 1 minuto, duração 0) ficava gravada, com métricas e feedback, mas como dado `incomplete` e fora do histórico elegível, da evolução e da adaptação. Quem pedala e registra depois não conseguia dar uma duração correta.

- **`POST /v1/workouts/{id}/log`** ("Marcar como feito"): duração (1 a 720 minutos) e dia (hoje ou até 7 dias atrás, nunca antes do dia planejado) informados pelo atleta; sessão concluída com `duration_source = reported`. A conclusão pelo cronômetro e o registro "feito" compartilham `recordCompletion` (integridade, planejado e realizado, shadow, status do treino).
- **Migração `000036_task_mode`:** coluna `workout_sessions.duration_source` (`timer`, `reported`, `imported`; sessões antigas são `timer`) e uma nova versão do gatilho de adaptação, igual à da `000027`, em que a progressão exige pelo menos 80% do tempo planejado (`actual_duration >= planned_duration * 0.8`). Fixture `000036_task_mode.sql` (origem padrão e valores aceitos; 33% e 78,9% não progridem; 80% e 100% progridem), que falha antes da migração e passa depois; `down` e `up` repetidos sem problema.
- **Tela:** botão **Marcar como feito** ao lado de **Iniciar treino**; formulário com duração (pré-preenchida com o planejado) e dia, limitado pelo intervalo permitido; o treino concluído mostra a duração e a origem; a planilha de dados ganhou a coluna **Origem da duração**.
- **Achado no caminho:** a tela calculava o intervalo de datas na primeira renderização, quando a data local ainda é vazia, e quebrava com `RangeError: Invalid time value`; o teste no navegador pegou e as funções ficaram seguras para data vazia.
- **Validação:** testes do serviço (janela de 7 dias, limites de duração, feedback, reavaliação só após sucesso) e da rota; testes com banco (registro pela mesma via do cronômetro, dia anterior, recusas, regra dos 80%, fluxo do cronômetro ainda como `timer`, desfazer de um registro "feito"); 22 verificações no navegador.

## Avaliação com zona e números (02/10/2026, publicado em 05a7a5c)

**Motivo.** Revisão da aba `/avaliacao` a pedido do dono do produto, que não entendia como ela funcionava. Achados: o teste era circular (pedia RPE 5 e aprovava quem reportasse 6 ou menos, então só reprovava quem relatava dor ou pedalava menos de 18 minutos), não guardava nenhum número, ainda falava em RPE e não dizia o que o "apto" libera nem quando refazer.

- **Regra do "apto" preservada** por decisão do dono do produto: sem dor, 18 minutos ou mais e esforço até RPE 6 (Z3). Teste confere que números ótimos não salvam um esforço forte e números ruins não derrubam um pedal certo.
- **Zona no lugar do RPE** na tela (`actual_zone`, que vence o `actual_rpe`; clientes antigos seguem funcionando).
- **Números opcionais** (migração `000037`): FC média, potência, distância e FC das duas metades. O servidor deriva (sem gravar) a eficiência aeróbica (W por bpm, ou km/h a cada 100 bpm) e a deriva de FC. A tela compara com a avaliação anterior do mesmo tipo.
- **Tela:** explica o que o "apto" libera, mostra a data para refazer (a partir de 4 semanas), lista as últimas 10 avaliações e oferece preencher com um pedal importado de 15 a 30 minutos. Rota nova `GET /v1/assessments`.
- Ver [`avaliacao.md`](../avaliacao.md). Testes guiados de FC máxima, LTHR e FTP (Fase B) ficam para depois.

## Português e inglês (07 e 08/10/2026, publicado em ef1dc4c, versão 0.38.0)

**Motivo.** Deixar o app mais profissional, com opção de idioma (português padrão e inglês).

- **Frontend:** idioma no cookie `cadencia_lang`, lido no servidor para renderizar sem piscar; textos por componente com `defineMessages`; seletor no topo, no login, nos documentos legais e em Configurações; página offline bilíngue; cache do service worker na versão 5.
- **API:** middleware `Accept-Language` e catálogo `internal/i18n` (tradução na saída; códigos e chaves intactos). Testes exigem tradução de toda mensagem de `writeError` e de todo texto de treino gerado por uma matriz de perfis. Encerramento de conta aceita `DELETE ACCOUNT`. Ollama responde em inglês; o Worker só em português.
- **Legal:** tradução com aviso de prevalência do português; frase do cookie de idioma sem mudar `LEGAL_VERSION`.
- **Ajustes de layout:** nome da zona no cartão do dia, login sem rolagem em notebook, seletor no topo.
- **CI e dependências:** `source-map-js` 1.2.2 e exceção upstream do `braces` na auditoria; PRs do Dependabot #74 a #79; `oxlint` novo reprovou `new Date()` na renderização (corrigido); `proxy-addr` 2.0.8 e SDK do MCP atualizados no lockfile (#80).
- **Deploy:** smoke test autenticado = 200; sem migração.
- Ver [`idiomas.md`](../idiomas.md).

## IA em inglês no Worker (08/10/2026, publicado em ac2ee08)

- Worker da Cloudflare (`flat-rice-6724`) editado no painel: campo `language` permitido e validado, prompt do usuário em inglês e mensagem de sistema em inglês por sobreposição. O código do Worker não está no repositório; as mudanças ficaram descritas em `idiomas.md`.
- `WorkerClient` envia `language` só em inglês e `SupportsLanguage` aceita `pt` e `en` (PR #83). Ordem de publicação: Worker, depois backend.
- Validação: explicação em inglês gerada pela IA em produção, pelo app.

## Resumo semanal por regras (09/10/2026, versão 0.39.0, publicado em 4a1b58c)

- Cartão "Sua semana" na Evolução, montado no frontend com `buildWeeklySummary` a partir dos dados que a tela já recebe. Escolhe a última semana completa; sem treino nela, não aparece. Regras: consistência, comparação de tempo (5% de tolerância), zona média, esforço acima do previsto (`rpe_delta >= 2`), fadiga média (treinos e check-ins; alta a partir de 4), dor e uma frase de próxima carga (cuidado se houve dor, fadiga alta ou esforço acima do previsto).
- Testes cobrem semana vazia, cancelamentos, singular, dor, fadiga, janela de datas e inglês. Também saiu o rótulo "Explicação por IA" (PR #85).

## Meus números e sugestões (09/10/2026, versão 0.40.0, publicado em a028f7f)

- Fase B das zonas, passos 1 e 3. Cartão "Meus números" em Configurações com frequência máxima, limiar de frequência (LTHR, campo novo no contexto de ciclismo) e FTP. Com LTHR, as faixas em batimentos usam % do limiar (Z1 até 81%, Z2 82–89%, Z3 90–93%, Z4 94–99%, Z5 acima de 99%); as telas leem o contexto atual do atleta.
- Importador `.fit`: melhor média de 20 minutos seguidos por atividade (`best_20min_power_watts`, migração `000038`). `GET /v1/activities/reference-suggestions` sugere FC máxima (maior batimento visto) e FTP (95% da melhor média), com mínimo de 3 atividades e sem gravar nada sozinho.
- Deploy com backup `cadencia-20261009T235718Z.dump`, 1 migração e testes de fumaça públicos e autenticados. Fica de fora o passo 2 (testes guiados de esforço máximo), que pede avisos de segurança e decisão de produto.

## Telas com movimento e nova tela de acesso (23/10/2026, versão 0.41.0, publicado em 4b758ce)

- Animações com GSAP 3.15 em todas as telas, por um sistema único: as telas marcam elementos com `data-motion` (`stagger`, `cascade`, `rise`, `fade`, `sheet`, `bars-y`, `bars-x`, `route`, `tab`) e o `MotionRoot` (`components/motion-root.tsx`, montado no layout) anima cada um quando entra no DOM. Regras em `frontend/lib/motion.ts`: o que está abaixo da dobra anima ao rolar (`ScrollTrigger`), o mapa do treino se desenha trecho a trecho (`DrawSVGPlugin`), estilos inline saem ao terminar (`clearProps`), impressão força tudo visível e `prefers-reduced-motion` desliga o movimento.
- Correção durante o desenvolvimento: o `MutationObserver` chamava `ScrollTrigger.refresh()` a cada mutação, e o próprio refresh mexia no DOM, travando a página; agora só recalcula quando algum elemento novo foi animado.
- Tela de acesso: vídeo original gerado por IA (ciclista fictício, sem pessoa real nem marcas; `public/media/ride.mp4`, 1,1 MB, e `ride-mobile.mp4`, 480p, 0,5 MB, comprimidos com ffmpeg), com curvas de nível desenhadas por cima e o quadro inteiro centralizado sobre a mesma imagem desfocada no computador. Pausa fora da tela e com a aba escondida; com movimento reduzido fica no primeiro quadro. Antes disso foram testadas e descartadas uma cena 3D em Three.js e uma ilustração em SVG; a dependência `three` saiu.
- Campos de senha (acesso, redefinição e Configurações) ganharam o botão de mostrar/ocultar (`components/ui/password-input.tsx`), com rótulo acessível em português e inglês; a senha volta a ficar oculta ao enviar o formulário.
- Removido o `<script>` inline de desenvolvimento do `<head>` (a limpeza do service worker já era feita no `AppFooter`). O erro de hidratação visto no console local vem do Kaspersky Password Manager, que injeta `<kpm-field-badge>` nos formulários antes do React carregar; não é do app.
- Sem mudança de API, banco ou motor; sem migração. Validação local: `tsc`, `oxlint`, 68 testes do frontend e `npm run build`; verificação visual no navegador.
- Deploy em 23/10/2026 (PR #96): fast-forward `682af4a` → `4b758ce`, backup `cadencia-20261024T002349Z.dump`, 0 migração, smoke test público e autenticado = 200; vídeos servidos em produção (1,2 MB e 0,5 MB). Levou junto as dependências dos PRs #90 a #95.

## Bloqueio de login por senha errada (23/10/2026, versão 0.41.1, publicado em f988711)

- Regra pedida pelo dono do produto: 5 senhas erradas por IP. Na 4ª, a resposta avisa que resta 1 tentativa e que errar de novo bloqueia por 10 minutos; na 5ª, `429 login_blocked` com `Retry-After: 600`, e o IP fica bloqueado mesmo com a senha certa. Erros espaçados por mais de 10 minutos não se somam; acertar a senha não zera a contagem do IP (senão quem tem conta própria intercalaria logins certos para tentar sem limite).
- Fragilidades corrigidas, achadas na revisão de 23/10: (1) a contagem ficava só na memória e zerava a cada deploy, agora fica na tabela `login_failures` (migração `000039`), com chave SHA-256 do IP ou do e-mail, sem gravar nenhum dos dois em claro, e limpeza automática depois de um dia sem erro; (2) 10 erros num e-mail trancavam o dono por 15 minutos, agora a conta nunca é bloqueada e só fica mais lenta (0,5 s por erro acima de 5 na última hora, até 5 s), zerando quando o dono entra; (3) o limitador em memória, cheio (10 mil endereços), recusava o login de todos, agora descarta a janela mais antiga.
- O limite geral por IP no login subiu de 10 para 30 requisições em 15 minutos (proteção contra rajadas; conta também logins certos). A regra da Cloudflare (10 por 10 s em `/v1/auth/`) continua.
- Falha ao ler ou gravar a contagem não bloqueia ninguém: o erro vai para o log e o login segue.
- Validação: testes do pacote `httpapi` (aviso, bloqueio, fim do bloqueio, outro IP entra, erros espaçados, login certo não zera o IP, conta lenta sem bloqueio, chaves em resumo, limitadores cheios), fixture `000039_login_failures.sql`, e a API local com Postgres: 401, 401, 401, aviso, 429 com 600 s, 429 com 599 s, mensagens em inglês com `Accept-Language: en`.
- Deploy em 23/10/2026 (PRs #98 e #99): fast-forward `4b758ce` → `f988711`, backup `cadencia-20261024T010230Z.dump`, migração `000039` aplicada, smoke test público e autenticado = 200. Em produção, uma senha errada de verificação gravou só as chaves em resumo; os registros foram apagados. Junto foi a correção do #98: com a senha visível, o campo não recebe maiúscula automática, autocorreção nem corretor ortográfico do teclado. Versão visível `0.41.1`.
- Deploy em 23/10/2026 (PR #100, docs e versão visível `0.41.1`): fast-forward `f988711` → `97848e0`, backup `cadencia-20261024T011038Z.dump`, 0 migração, smoke test público e autenticado = 200.
- Teste em produção no 4G pelo dono do produto: aviso na 4ª senha errada e bloqueio de 10 minutos na 5ª, como previsto; o Wi-Fi de casa (outro IP) continuou entrando.

## Túnel com cloudflared 2026.10.3 (25/10/2026, publicado em c30dec2)

- Motivo: a auditoria de segurança da VPS de 25/10 atualizou o outro túnel da VPS (`cloudflared-tunnel`) para o `cloudflared 2026.10.3`; o túnel do Cadência continuava fixo no `2026.7.3`.
- PR #103: o serviço `tunnel` passa a usar `sha256:faa8e0a1475f137c910be6025f43c8e4092fdd35461b31e19fd1390657a1ff39`, o índice multiplataforma do `2026.10.3`, conferido na VPS com `docker buildx imagetools inspect` (é o mesmo digest do `cloudflared-tunnel`).
- Aplicado em 25/10/2026: fast-forward `97848e0` → `c30dec2` e `up -d --no-deps tunnel`. Só o túnel foi recriado; API, frontend e PostgreSQL não reiniciaram. Sem backup nem migração, porque o banco não mudou. O túnel registrou 4 conexões (gru13, gru20, gru21); frontend e `/ready` = 200.
- A versão visível continua `0.41.1`. O checkout da VPS já inclui o `4cb874c` (PR #102, alertas do npm audit no frontend), mas a imagem do frontend não foi reconstruída: ele entra no próximo deploy pelo `deploy.sh`.

## Túnel com cloudflared 2026.10.5 e deploy das dependências (27/10/2026, publicado em 6cb0139)

- Motivo do túnel: a Cloudflare avisou por e-mail que os túneis precisam do `cloudflared 2026.10.2` ou posterior (troca dos certificados intermediários eMudhra comprometidos). O `2026.10.3` já atendia; o painel recomendava o `2026.10.5`, e o `cloudflared-tunnel` da VPS foi atualizado para ele no mesmo dia.
- PR #108: o serviço `tunnel` passa a usar `sha256:1b1d34d0a9c0bfca9de72db8460d328db3f19edd2b96169114e3e893a97bbe53`, o índice multiplataforma do `2026.10.5`. Aplicado com fast-forward `c30dec2` → `f658e1d` e `up -d --no-deps tunnel`; só o túnel foi recriado e o painel mostrou o conector em `2026.10.5`, íntegro.
- PRs do Dependabot #105 (`node:22-bookworm-slim`, frontend), #106 (`alpine:3.24`, API) e #107 (9 dependências do frontend em versões menores e de correção: `lucide-react`, `@cloudflare/vite-plugin`, `@cloudflare/workers-types`, `oxfmt`, `oxlint`, `oxlint-tsgolint`, `shadcn`, `vite`, `wrangler`). CI do master em `6cb0139` passou, incluindo o job do Docker.
- Deploy em 27/10/2026 pelo `deploy.sh`: fast-forward `f658e1d` → `6cb0139`, backup `cadencia-20261027T211157Z.dump`, 0 migração pendente, API e frontend reconstruídos e recriados (túnel e PostgreSQL não reiniciaram). Smoke test público (`/health`, `/ready`, frontend) e autenticado (`GET /v1/plans/current`) = 200.
- Entra também em produção o `4cb874c` (PR #102, alertas do npm audit no frontend), que estava no checkout desde 25/10 sem imagem reconstruída. A versão visível continua `0.41.1`; sem release nova, porque o app não mudou para o usuário.

## Alerta do satori corrigido (27/10/2026, publicado em aa960f1)

- Alerta #65 do Dependabot (GHSA-wx4j-mvgx-mqwp, moderado): o `satori 0.16.0` não escapa certos valores no SVG gerado. Chega por `vinext@1.0.0-beta.8` → `@vercel/og@0.8.6`; a versão corrigida só vem com o `vinext 1.3`, que está no `ignore` do `dependabot.yml`, por isso o bot não abriu PR. O app não gera imagens com `@vercel/og`, então o código afetado não rodava.
- PR #110: overrides `satori: 0.33.5` e `fflate: 0.7.5` no `frontend/package.json` (o `satori 0.33.5` fixa o `fflate 0.7.3`, alvo do GHSA-px8p-9vwx-vf98). Lockfile gerado com npm 12, mantendo os campos `libc`. `npm audit` = 0; `typecheck`, `lint`, `test` (68), `build` e o job `docker` do CI passaram.
- Deploy em 27/10/2026 pelo `deploy.sh`: fast-forward `6cb0139` → `aa960f1`, backup `cadencia-20261027T213857Z.dump`, 0 migração pendente. Só o frontend foi recriado (a imagem da API não mudou); smoke test público e autenticado = 200. O GitHub marcou o alerta #65 como corrigido e não há alertas abertos. A versão visível continua `0.41.1`.

## Versão 0.41.2: dependências atualizadas (04/11/2026, publicada em 78981e2)

- PRs do Dependabot #112 (`pgx 5.11.0` → `5.12.0`, `puddle 2.2.2` → `2.2.3`), #113 (`node:22-bookworm-slim`), #114 (`golang:1.26-alpine`), #115 (7 pacotes do frontend) e #116 (`systeminformation 5.33.19`). O CI do master passou em `03a1e69`. O PR #117 trouxe a versão visível `0.41.2`.
- Segurança do `pgx 5.12.0`: GHSA-j38q-h3ph-jjpq (injeção de SQL em `SendBatch` no protocolo simples) e GHSA-95fj-3fxw-g62g (desvio de `require_auth` e `channel_binding=require`). O backend não usa `SendBatch`, protocolo simples, `require_auth` nem `channel_binding`, então esses caminhos não eram usados; a atualização é preventiva.
- Alertas do Dependabot fechados: #66 (`systeminformation`, GHSA-3f7j-7jwc-fxfj, só no Windows) e #67 (`@hono/node-server`, GHSA-rmxm-3fg6-px4f), ambos em dependências de desenvolvimento.
- Alertas que continuam abertos: #69 (`minimatch 10.2.6`, GHSA-g3hv-75wg-m249, moderado) e #68 (`deepmerge 4.3.1`, GHSA-gcqx-w48m-w2h4, baixo, sem versão corrigida). Ambos são transitivos de desenvolvimento e as versões já estavam no lockfile antes destes PRs. `npm audit --omit=dev` = 0.
- Deploy em 04/11/2026 pelo `deploy.sh`: fast-forward `aa960f1` → `78981e2`, backup `cadencia-20261104T204116Z.dump`, 0 migração pendente, API e frontend recriados (túnel e PostgreSQL não reiniciaram). Smoke test público (`/health`, `/ready`, frontend) e autenticado (`GET /v1/plans/current`) = 200.

## Alerta do minimatch corrigido (04/11/2026, publicado em 42fdc56)

- Alerta #69 do Dependabot (GHSA-g3hv-75wg-m249, moderado): um padrão glob malicioso faz o `minimatch` consumir CPU e memória em excesso. Chega só por `shadcn` → `@ts-morph/common`, que pede `^10.0.1`, e a correção só existe na `11.0.1`, por isso o bot não abriu PR.
- Override `minimatch: 11.0.4` no `frontend/package.json`. Lockfile gerado com npm 12. `typecheck`, `lint`, `test` (68) e `build` passaram, e o `shadcn` continua carregando.
- É dependência só de desenvolvimento, fora da imagem final do frontend, e a versão visível continua `0.41.2`. Quando o `@ts-morph/common` aceitar o `minimatch` 11, o override pode sair.
- Continua aberto o alerta #68 (`deepmerge 4.3.1`, baixo), sem versão corrigida. `npm audit --omit=dev` = 0.
- Deploy em 04/11/2026 pelo `deploy.sh`: fast-forward `78981e2` → `42fdc56`, backup `cadencia-20261104T210055Z.dump`, 0 migração pendente. Só o frontend foi recriado (a imagem da API não mudou); smoke test público e autenticado = 200.

## Versão 0.41.3: dependências e check-in (22/11/2026, publicada em b4bdd9e)

- PRs do Dependabot #129 (`golang.org/x/crypto 0.59.0`, com `x/sync 0.25.0` e `x/text 0.44.0`), #130 (`alpine:3.24` em novo digest), #131 (`pgx 5.13.0`), #132 (`node:22-bookworm-slim` em novo digest) e #133 (10 pacotes do frontend: vite 8.3.8, wrangler 4.162.0, oxlint 1.93.0, lucide-react 1.73.0, entre outros).
- Os 5 PRs estavam vermelhos desde 17/11 só pela auditoria do frontend: o alerta GHSA-fc5q-39xc-vjpf (`picomatch` <= 4.0.7, ReDoS) foi **retirado pelo GitHub em 18/11/2026**. Bastou rodar o CI de novo; nenhum override foi necessário. `npm run audit` = 0.
- Mesclados com squash; o CI do master passou em `ff41ee5` com tudo junto (#129 e #131 mexem no mesmo `go.mod`).
- Deploy em 22/11/2026 pelo `deploy.sh`: fast-forward `aad107a` → `ff41ee5`, backup `cadencia-20261122T152621Z.dump`, 0 migração pendente, API e frontend recriados. Smoke test público e autenticado = 200.
- PR #134: versão visível `0.41.3`, cobrindo também o que tinha ido ao ar sem versão desde a `0.41.2` (#121 a #123, #125 e o check-in que volta para a tela principal, #127). Deploy pelo `deploy.sh`: `ff41ee5` → `b4bdd9e`, backup `cadencia-20261122T153120Z.dump`, só o frontend recriado, smoke test público e autenticado = 200, `0.41.3` no HTML público. Release `v0.41.3` publicada no GitHub.

## Versão 0.41.4: dependências (24/11/2026, publicada em 14c7632)

- PRs do Dependabot #136 (`golang:1.26-alpine` em novo digest, build da API), #137 (`muktihari/fit 0.28.7`, leitor de `.fit`) e #138 (9 pacotes do frontend: lucide-react 1.77.0, tailwind-merge 3.7.1, @cloudflare/vite-plugin 1.70.1, @cloudflare/workers-types, oxfmt 0.79.0, oxlint 1.94.0, oxlint-tsgolint, vitest 5.1.1 e wrangler 4.166.0). Todos com CI verde; mesclados com squash; o CI do master passou em `9294e6b`.
- Deploy em 24/11/2026 pelo `deploy.sh`: fast-forward `d2b9361` → `9294e6b`, backup `cadencia-20261124T210024Z.dump`, 0 migração pendente, API e frontend recriados. Smoke test público e autenticado = 200.
- PR #139: versão visível `0.41.4`, com nota em português e inglês. Deploy pelo `deploy.sh`: `9294e6b` → `14c7632`, backup `cadencia-20261124T210819Z.dump`, só o frontend recriado, smoke test público e autenticado = 200, `0.41.4` no HTML público. Release `v0.41.4` publicada no GitHub.

## Versão 0.41.5: dependências (06/12/2026)

- PRs do Dependabot #141 (`node:22-bookworm-slim` em novo digest, imagem do frontend) e #142 (12 pacotes do frontend: lucide-react 1.83.0, @cloudflare/vite-plugin 1.70.2, @cloudflare/workers-types, @types/node, @types/react, oxfmt 0.80.0, oxlint 1.95.0, oxlint-tsgolint, shadcn 4.23.1, vite 8.4.0, vitest 5.1.2 e wrangler 4.169.0). Todos com CI verde; mesclados com squash; o CI do master passou em `f1e8df7`.
- Deploy em 06/12/2026 pelo `deploy.sh`: fast-forward `14c7632` → `f1e8df7`, backup `cadencia-20261206T105809Z.dump`, 0 migração pendente, API e frontend recriados. Smoke test público e autenticado = 200.
- Versão visível `0.41.5`, com nota em português e inglês, publicada pelo `deploy.sh` depois do merge deste PR (só o frontend recriado). Release `v0.41.5` no GitHub.

## Versão 0.41.6: dependências (09/12/2026)

- PRs do Dependabot #143 (`cross-spawn` 7.1.0 → 7.1.2, dev, alerta crítico do Windows) e #144 (`terser` 5.51.4, build), mesclados em 08/12/2026 sem deploy; #146 (`golang.org/x/crypto` 0.60.0, API), #147 (`alpine` 3.24 → 3.25 na imagem da API) e #148 (8 pacotes do frontend: lucide-react 1.88.0, tailwind-merge 3.7.3, @cloudflare/vite-plugin 1.72.1, @cloudflare/workers-types, @playwright/test 1.65.2, @vitejs/plugin-react 6.3.1, @vitejs/plugin-rsc 0.5.41 e oxfmt 0.81.0), mesclados em 09/12/2026. Todos com CI verde, squash.
- Versão visível `0.41.6`, com nota em português e inglês. Deploy único pelo `deploy.sh` depois do merge deste PR (API e frontend recriados, sem migração). Release `v0.41.6` no GitHub.

## Versão 0.41.7: dependências (17/12/2026)

- PRs do Dependabot #150 (`node:22-bookworm-slim` em novo digest, imagem do frontend), #151 (`golang.org/x/crypto` 0.61.0, API), #152 (`golang:1.26-alpine` em novo digest, imagem da API), #153 (`muktihari/fit` 0.28.8, API) e #154 (8 pacotes do frontend: lucide-react 1.91.0, vite 8.4.2, wrangler 4.173.1, @playwright/test 1.66.0, oxfmt 0.82.0, oxlint 1.97.0, @cloudflare/workers-types e @types/node). Todos com CI verde; mesclados com squash (o #153 depois de rebase, por conflito no `go.mod`).
- O #155 (`@cloudflare/vite-plugin` 1.72.1 → 2.0.3) não foi mesclado: o build falha (`pluginConfig.config is not a function`) e exige migrar o `vite.config.ts`.
- Versão visível `0.41.7`, com nota em português e inglês. Deploy único pelo `deploy.sh` depois do merge deste PR (sem migração). Release `v0.41.7` no GitHub.

## Versão 0.41.8: saída do plugin do Cloudflare (17/12/2026)

- PRs #157 (`minimatch` 11.0.8, só desenvolvimento) e #158 (sai o `@cloudflare/vite-plugin`, com `wrangler` e `@cloudflare/workers-types`; o build passa a ser só do `vinext`).
- `minimatch` 11.0.8 → 11.0.10 no próprio PR de versão: o alerta 77, criado no mesmo dia, atinge a 11.0.8.
- Motivo: o `@cloudflare/vite-plugin` 2.x (#155, fechado) grava o build em `.cloudflare/output` e deixa o `dist/` sem servidor para o `vinext start`; o app não usa recursos do Workers.
- `npm start` e `preview:pwa` usam `vinext start`; `npm run dev` roda o servidor em Node. O Worker de IA na Cloudflare é separado e não mudou.
- Versão visível `0.41.8`, com nota em português e inglês. Deploy único pelo `deploy.sh` depois do merge deste PR (sem migração). Release `v0.41.8` no GitHub.

## Versão 0.41.9: cabeçalhos de segurança (17/12/2026)

- Na Cloudflare, `cadencia.devsaulo.com.br` saiu da regra "Cabeçalho de segurança" e ganhou a regra "Cadência - sem Web Analytics": o domínio público voltou a entregar a CSP completa do app.
- A API passa a enviar `Cache-Control: no-store` e `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`, e a regra de cabeçalhos da Cloudflare deixa de sobrescrever os do frontend e os da API.
- Versão visível `0.41.9`, com nota em português e inglês. Release `v0.41.9` no GitHub.

## Versão 0.41.10: dependências (23/12/2026)

- PRs do Dependabot #161 (imagem golang), #162 (`x/crypto` 0.62.0), #163 (imagem alpine), #164 (imagem node), #165 (9 pacotes do frontend) e #166 (`postcss-selector-parser` 7.2.1, só desenvolvimento).
- Sem migração e sem mudança visível. Versão `0.41.10` com nota em português e inglês. Release `v0.41.10` no GitHub.
