# Changelog — Plataforma de Process Management IRN

## 2026-12 · Refresh CVE (relatório de dezembro) e sweep OSV

O relatório trouxe 7 CVEs comuns às duas apps. O relatório manda subir o
`spring-boot-starter-parent` para 4.0.8+, mas a causa está em três bibliotecas e só uma delas
precisa mesmo do Boot 4:

| CVE | Biblioteca | Fix | Estado |
|---|---|---|---|
| CVE-2026-101356, CVE-2026-101296 | `tomcat-embed-core` 10.1.59 | 10.1.61 | `tomcat.version=10.1.63` |
| CVE-2026-110879 | `jackson-databind` 2.21.6 | 2.21.8 | `jackson-bom.version=2.21.10` |
| CVE-2026-8763, CVE-2026-13506 | `bcprov-jdk18on` 1.84 | 1.85 | BC 1.87 (`bcprov`, `bcpkix`, `bcutil`) |
| CVE-2026-47884 (XsltView), CVE-2026-47890 (SSE com fragments) | `spring-webmvc` 6.2.19 | 7.0.9 | não afectado, ver abaixo |

O sweep OSV da árvore resolvida apanhou mais: `jackson-core`/`databind` (4 ALTO, fechados pelo
mesmo 2.21.10), `guava` 33.7.2-jre, `lz4-java` 1.11.4, `snappy-java` 1.1.10.12 (management),
`spring-data-commons` 3.5.13, `opentelemetry` 1.67.0 com o `opentelemetry-instrumentation-bom`
2.33.0 e, só no studio, `spring-data-rest` 4.5.13 (4 CVEs, dois ALTO: JSON Patch e SpEL) e
`micrometer` 1.15.12. O micrometer entra por import do `micrometer-bom` acima do
`process-runtime-bom`, como o jackson e o security: a property sozinha perde para esse BOM.
O framework passa o `bcprov` do `process-runtime-irn-integration` para 1.87 na próxima release;
as apps já o fixam por `dependencyManagement` e não ficam à espera.

**Não afectado (Spring Framework 6.2.19).** A linha 6.2 não tem release OSS com o fix; só a 7.0.9,
que obriga a Boot 4. As três CVEs dependem de APIs que nenhuma das apps usa:

- CVE-2026-47884: só o `XsltView` lê o caminho afectado. Não há views XSLT; as apps são APIs REST
  que devolvem JSON.
- CVE-2026-47890: só afecta respostas SSE que renderizam fragments (`FragmentsRendering`). Não há
  `SseEmitter`, `ServerSentEvent` nem fragments no código.
- CVE-2026-59281 (MODERADO, `spring-web`): XSS via `EscapedErrors`, usado pelas tags de formulário
  JSP/FreeMarker. Não há templates server-side.

Ficam por fechar até à migração para Boot 4. Também ficam `commons-lang` 2.6 e
`commons-configuration` 1.10 (MODERADO e BAIXO), que vêm do eureka-client e não têm versão
corrigida.

**Validação:** management 385/385 testes; studio 42/43 (a falha é a pré-existente do
`contextLoads`, `${KUBERNETES_DISCOVERY_ENABLED}`). O `dependency-check` do management não correu
desta vez: a NVD devolveu 429. Re-scan OSV depois dos bumps: só sobram as cinco acima.

## 2026-10 · Webhooks: falhas visíveis, retries e reprocessamento

Os dois delegates de webhook eram singletons com os campos BPMN injectados a cada execução: dois
processos em simultâneo podiam trocar URL ou headers entre si. Passam a `prototype`. As falhas, que
só iam para o log (o erro do `IgrpWebhookDelegate` numa variável transient que se perdia), ficam em
`<taskId>StatusCode` e `<taskId>Error`. Num service task `activiti:async="true"`, uma falha
repetível (sem resposta, 5xx, 408, 429) é relançada: o job executor repete-a
(`failedJobRetryTimeCycle` da task ou `IGRP_ASYNC_JOB_RETRIES`/`IGRP_ASYNC_JOB_RETRY_WAIT`) e, esgotadas
as tentativas, o job fica em dead letter. Tasks síncronas continuam a não falhar a acção do
utilizador. Novo `/failed-jobs` (módulo `FAILED_JOBS`: `visualizar`, `diagnosticar`, `reprocessar`)
para listar, ver a stack trace e voltar a pôr na fila. Detalhe em `DELEGATES.md`.

A app só copiava as user tasks do engine dentro do pedido (start, signal, complete). Um task async
corre depois do pedido, e a tarefa seguinte ficava no engine sem nunca chegar à app; o processo nunca
fechava. `EngineJobSyncListener` (registado no `RuntimeService`; o `TimerEventListener` nunca o foi)
corre `syncFromEngine` depois do commit de cada job, numa transação nova. `createNextTaskInstances`
passa a ignorar tarefas que a app já tem: não havia guarda contra duplicados.
A mesma sincronização cancela na app as tarefas abertas que o engine já não tem (timer de fronteira
que interrompe, terminate end): ficam `CANCELED`, com um evento `CANCEL` novo e o utilizador de
sistema. Não corre com o processo suspenso no engine, que não lista tarefas activas.

`TaskReconciler` cobre o que a sincronização em memória perde (pod que morre entre o commit do job
e a sincronização, sincronização que lança erro): de `IGRP_TASK_RECONCILE_INTERVAL` em
`IGRP_TASK_RECONCILE_GRACE`, um pod de cada vez (advisory lock do Postgres) procura tarefas activas
no engine que a app não tem, tarefas abertas na app que o engine já não tem e processos concluídos
no engine que a app tem em curso, e sincroniza-os. Primeiro `@Scheduled` da app.

Duplicação concorrente: duas sincronizações do mesmo processo ao mesmo tempo (dois jobs paralelos, um
pedido e um job) podiam ambas criar a mesma tarefa, porque a guarda era ler e depois inserir.
`createNextTaskInstances` passa a trancar a linha do processo (`FOR UPDATE`) antes de ler o engine,
e a V14 põe um índice único em `t_task_instance.external_id` como salvaguarda. A V14 pára se já houver
duplicados: correr antes a consulta do runbook.

`FailedJobDTO` ganha `processName`, `executionId` (separa os caminhos de um processo), `attempts`,
`firstFailedAt` e `lastFailedAt`. O Activiti não guarda nem a hora da falha nem o número de
tentativas (o job muda de id a cada uma), por isso `JobFailureRecorder` regista-as em `t_job_failure`
(V15) a partir do evento `JOB_EXECUTION_FAILURE` e limpa no sucesso.

`/activities/progress` passa a incluir as actividades paradas. O histórico do engine deixava-as de
fora (a tentativa que falha é desfeita), por isso um ramo parado não aparecia. Agora vêm no fim da
lista com status `FAILED` (tentativas esgotadas) ou `RETRYING`, e com `jobId`, `errorMessage`,
`attempts`, `firstFailedAt` e `lastFailedAt`; em processos com vários ramos, uma linha por falha.

Limpeza e consistência com a interface: o cancelamento de tarefas que o engine retirou passa para
dentro de `createNextTaskInstances` (sob o mesmo lock, para todos os caminhos: pedidos, sinais,
mensagens e jobs) e compara com as tarefas que o engine ainda tem, suspensas incluídas, em vez das
activas; deixa de ser preciso tratar o processo suspenso à parte. As actividades paradas entram no
timeline na infraestrutura e substituem a linha PENDING que o framework listava para elas (aparecia
duas vezes). `activityKey` vinha sempre a null. Concluir ou guardar uma tarefa CANCELED ou COMPLETED
dá 409 em vez de 500. V16: índice em `t_process_instance.engine_process_number`. O reconciliador só
selecciona processos que a app conhece; o registo de falhas só apaga quando o job tinha falhado.
`TimerEventListener`, que nunca foi registado, foi removido.

Datas: o `/activities/progress` convertia `startTime`/`endTime` para Cabo Verde com a zona fixa no
código, ao contrário do resto da app, que usa a zona do servidor. Passa a usar a zona do servidor,
tal como `/failed-jobs`. Cada deploy define o fuso com `TZ` no contentor; um deploy em Cabo Verde
sem `TZ` vê as horas do timeline em UTC até o definir.

Na mesma ronda: utilizador de sistema configurável (`IGRP_PROCESS_SYSTEM_USER_EMAIL`) no lugar de
`system-bot@nosi.cv`/`demo@nosi.cv`, com a V13 a reescrever as linhas antigas.


## 2026-09 (b) · Revisão de código do acesso por email (framework 24.10)

Revisão com oito ângulos e verificação; nove correcções aplicadas nas duas apps e no framework:
`IAuthorizationServiceAdapter.hasSession` (24.10) passa a ser a única leitura de "tem sessão", usada
pelo gate da consola em vez de ler cookies (dois cookies `session_id` com o primeiro vazio abriam a
consola a um token mapeado); filtro por email com `%` e `_` escapados; revogar um revogado é 204 sem
tocar na auditoria; validações do create antes de qualquer escrita; conflito do índice único detectado
pelo nome da constraint e outros erros de integridade a subir como 500; `requestParams` no modelo do
gerador; helper `AuditPrincipals` partilhado pelo M2M e pelo acesso por email; sobrecargas `Jwt` com
cache no adaptador igrp. e2e 78/78. Não aplicado por decisão: nomes de env do `accept-also` no studio
continuam partilhados com a management.


## 2026-09 (a) · Mapeamento de acesso por email (framework 24.9)

A alternativa ao M2M para integradores que já têm token Keycloak (client credentials) com claim
`email`: em vez de uma chave nossa, uma tabela **email → permissões** gerida por super admin. O
adaptador IRN mantém a regra **sessão primeiro**: com cookie `session_id` o `/Auth/me` decide e uma
falha do IRN continua a negar; só um pedido sem sessão consulta o mapeamento pelo `email` do JWT
validado. Só `MODULO:acao`, nunca grupos nem super admin: o novo `PermissionFormat` do framework, agora
partilhado com o introspector M2M, rejeita também os prefixos `ROLE_`/`GROUP_` que a regex deixava
passar (`ROLE_X:y`). M2M fica como estava.

- Framework 24.9: SPI `EmailAccessResolver` (default no-op), sobrecarga
  `IAuthorizationServiceAdapter.getPermissions(Jwt, request)`, `PermissionFormat`.
- App: `t_email_access_mapping` (V10, índice único parcial por email activo), `DbEmailAccessResolver`,
  `/email-access-mappings` (POST/GET/PUT/DELETE) no catálogo como módulo `EMAIL_ACCESS_MAPPINGS`, com
  a permissão honrada só em pedidos com sessão IRN (super admin isento; sem catálogo fica super-admin
  only). O converter passa a chamar as sobrecargas `Jwt` de `getPermissions` e `isSuperAdmin`.
- Primeira slice MockMvc do filter chain (`SecurityConfigEmailAccessTest`). Suite: 325/325. e2e
  `e2e/email-access-mapping.sh` 46/46 nas duas apps; apanhou um `Set.of` com o mesmo principal (criador a
  editar o próprio mapeamento dava 400), corrigido.
- Docs: `SPEC_EMAIL_ACCESS_MAPPING.md`, `EMAIL_ACCESS_FRONTEND_HANDOFF.md`, guia devops (pré-condições
  do realm Keycloak), e2e README.

## 2026-09 · Super admin sem sessão IRN (framework 24.8)

Com `adapter=irn` o super admin só era reconhecido pelo email do `/Auth/me`, que exige o cookie
`session_id`. Um JWT válido do super admin sem esse cookie era um utilizador normal, e cada pedido
gerava três WARN "No IRN session id".

- **Sem cookie, decide o JWT.** Um pedido sem `session_id` compara o claim `email` do token validado
  com `IRN_API_SUPER_ADMIN_EMAIL`. Bate: `ROLE_DEPT_IGRP.superadmin` sem consultar o IRN. A role
  sozinha passa em todas as regras de rota; grupos e permissões ficam vazios.
- **Com cookie, decide o IRN, como sempre.** O `/Auth/me` continua a ser a autoridade para quem tem
  sessão. Revogar ou desativar no IRN continua a tirar a role dentro do TTL do cache (5 min).
- **O adapter recebe o token já decodificado.** Nova forma `isSuperAdmin(Jwt, request)` no SPI; a
  forma com string continua a existir mas nunca faz parse (só sessão). Nenhum claim é lido de um token
  que o resource server não tenha validado.
- **Comparação unificada.** Trim + case-insensitive nos dois adapters (o IRN usava `equals` exato),
  via `SuperAdminEmail` no `process-runtime-auth-core`.
- **Cookie em falta é caso normal.** O aviso passa a DEBUG. Uma negação continua a ser registada em
  WARN pelo `AuthorizationAuditListener`.

**Risco assumido.** No caminho sem cookie, a identidade do super admin é o claim `email` do IdP. Só
funciona com segurança se o Keycloak não permitir que utilizadores editem o próprio email nem emita
tokens do mesmo realm para clientes que não controlamos. Enquanto o cookie existir, o IRN manda.

**Validação:** framework 28/28 (novos: `SuperAdminEmailTest`, adapter IRN, cache service). Ambas as
apps passam o `Jwt` decodificado ao adapter. O artefacto **24.8 tem de estar no Sonatype** antes do
build das apps.


## 2026-08 (f) · Sweep OSV proativo da árvore completa (pós-refresh)

A pedido, verificou-se se as próprias versões atualizadas têm vulnerabilidades conhecidas — scan
OSV.dev aos **307 artefactos runtime** das duas apps. Resultado do primeiro passe: 16 com advisories,
6 delas HIGH (todas transitivas, fora do relatório Accenture). Fechadas:

- **spring-framework 6.2.18 → 6.2.19** — 8 advisories (7× webmvc: XSS, path traversal, request
  smuggling, open redirect, DoS; 1× core DoS). Import direto do `spring-framework-bom` acima do
  `process-runtime-bom` (a property é vencida pela cadeia-pai desse BOM, como jackson/security).
- **Boot parent 3.5.14 → 3.5.16** — fecha autoconfigure (temp dir Artemis) e starter-mail (TLS), e
  puxa spring-retry 2.0.13.
- **Pins diretos de transitivos** (entradas de dependencyManagement ganham a qualquer BOM):
  spring-data-commons 3.5.12 (2 HIGH: heap/cache exhaustion) · protobuf-java 3.25.5 (HIGH DoS) ·
  xstream 1.4.21 (HIGH DoS) · jose4j 0.9.6 (HIGH DoS) · httpcore5/-h2 5.4.3 (2 HIGH parsing) ·
  httpclient5 5.6.3 · bcpkix 1.84 (alinha com bcprov) · lz4-java 1.11.1 · log4j-api/-to-slf4j 2.25.5 ·
  httpclient 4.5.13.

**Re-scan final: 2 residuais aceites**, ambos do legado Netflix do eureka-client 2.0.4
(`commons-configuration:1.10` LOW sem fix publicado; `commons-lang:2.6` MODERATE cujo fix é a migração
para commons-lang3, que já temos — o GA antigo continua exigido pelo archaius). Sem fix na própria
linha; risco documentado, pendente da modernização do eureka. Suites: management 309/309, studio 18/19
(falha pré-existente).


## 2026-08 (e) · Refresh CVE do relatório Accenture (verificação de 28-08)

Cruzamento linha a linha do `IGRP_Zing-Accenture_v1.0.xlsx` contra as versões resolvidas atuais:
**43/51 corrigidas** pela vaga 24.4; **8 abertas** por CVEs publicadas depois dela — 7 de
`tomcat-embed-core` a exigir ≥10.1.55 (5 ALTO: CVE-2026-41284/-41293/-42498/-43512/-43515) e
CVE-2026-47838 a exigir `spring-security ≥6.5.11`.

Fecho nas duas apps: `tomcat.version=10.1.59` e `spring-security.version=6.5.11` — o security via
import direto do `spring-security-bom` **acima** do `process-runtime-bom` (o mesmo trap do jackson:
a cadeia-pai desse BOM expande versões concretas que ganham à property). **51/51 Corrigido**;
management 309/309, studio 18/19 (falha pré-existente).


## 2026-08 (d) · Autorização machine-to-machine (framework 24.6)

Um backend externo (job) chamava a API com token Keycloak válido mas sem sessão IRN — o `/Auth/me`
devolvia 401 e a autorização falhava. Desenho revisto em painel (segurança + arquitetura + boas
práticas Spring); ver `docs/SPEC_M2M_AUTHORIZATION.md`.

- **API keys M2M de credencial única** — `Authorization: Bearer igrpm2m_<32B>`, emitidas por nós.
  Roteamento por prefixo no `authenticationManagerResolver` do resource server: `igrpm2m_` → introspector
  opaco (SPI `M2mKeyResolver` no `process-runtime-auth-core`, lookup por HMAC-SHA-256+pepper na BD);
  resto → caminho JWT+sessão intocado. Sem filtro custom; 401 idênticos aos de JWT.
- **Principal `m2m:<client>`** — sempre distinguível de humanos na auditoria/`createdBy`; email é só
  metadado de contacto. `ROLE_ACTIVITI_USER` auto-concedida (o motor exige-a); nunca ADMIN.
- **Anti-escalada** — permissões validadas (`MODULO:acao`, rejeição de `ROLE_*`) na criação e na
  resolução; rotas `/m2m-keys/**` com gate dedicado (JWT super-admin only) — uma key nunca cunha keys.
- **Gestão completa** nas duas apps (mgmt V7, Studio V2 + baseline flyway): `POST` (plaintext uma vez),
  `GET` (sem segredos), `DELETE` (revogação em runtime, sem restart), `POST /{id}/rotate` (grace
  `IGRP_M2M_ROTATE_GRACE`, default 7d). Pepper por `IGRP_M2M_KEY_PEPPER` — **obrigatório em produção**.
- **Fail closed** — key desconhecida/revogada/expirada ou BD em baixo → 401; `last_used_at` best-effort
  fora do caminho de auth.

**Validação:** framework 4/4 · mgmt **309/309** · studio 18/19 (falha pré-existente). E2e ao vivo:
criar key → search **200** sem sessão IRN · fora da permissão **403** · key em `/m2m-keys` **403** ·
key falsa **401** · JWT normal **200** · revogar → **401**. Verificado também via Swagger UI no browser
(Authorize com a key → Execute → 200).

## 2026-08 (c) · Autorização multi-frontend (framework 24.5)

Vários frontends IRN (`FILA_TRABALHO`, `TASK_MANAGEMENT`, `MY_TASKS`, `AVAILABLE_TASKS`) frenteiam os
mesmos `/tasks-instances/*`, cada um com o seu código de módulo e verbos, e o backend não os distingue.
Como só os códigos dos frontends estão atribuídos aos perfis, gatear só pelo catálogo `TASK_INSTANCES:*`
dava **403 a toda a gente**.

- **`accept-also` por ação** — cada tier de rota passa a aceitar **qualquer de**: a permissão derivada
  (`TASK_INSTANCES:acao`) **ou** as permissões IRN reais dos frontends. Novo campo
  `ModuleRoutes.acceptAlso` + helper `authoritiesFor` no `process-runtime-auth-irn`; o `SecurityConfig`
  não muda (o `anyAuthority` já é um `Set`). Config em `irn.authorization.routes.modules[*].accept-also.<acao>`.
- **`pesquisar_todos` → lista configurável** — `igrp.authorization.task-search-all-permissions`
  (any-of, default `TASK_INSTANCES:pesquisar_todos`), porque a mesma capacidade tem códigos diferentes
  por módulo. `TaskInstanceService` concede se o utilizador tiver **qualquer** uma.
- **Placeholders** — só `TASK_MANAGEMENT:ver` está confirmado; os restantes verbos entram por config
  (uma linha, sem recompilar) quando saírem do System Administration.
- **Retrocompatível** — sem `accept-also`, o comportamento é idêntico ao catálogo puro; quem já tem
  `TASK_INSTANCES:*` continua a passar (híbrido).
- **Preparado em todas as rotas** — os restantes módulos das duas apps (`AREAS`,
  `PROCESS_DEFINITIONS`, `PROCESS_INSTANCES`, `ACTIVITIES`, `STUDIO_*`) já trazem as linhas
  `accept-also.<ação>` comentadas, com botão de env var e TODO dos candidatos. Ativar noutra rota é
  descomentar o tier e pôr o código real — sem código nem rebuild. Só o bloco de tarefas está ativo.

**Validação:** unitários do adapter (retrocompat + any-of) verdes; management **305/305**; e2e ao vivo
(`irn-e2e`): `sess-fila-trabalho` → search **200** / complete **403**, `sess-task-mgmt` → search **200**,
`sess-mgmt-viewer` → search **200** (híbrido), `sess-none` → search **403**. Framework bump
`0.1.0-beta.24.4` → `0.1.0-beta.24.5` nas duas apps.

## 2026-08 (b) · Endurecimento de segurança (pós-24.4)

Segunda vaga sobre a release 24.4, a fechar itens abertos do `docs/SECURITY_RECOMMENDATIONS.md`.
Só configuração e código de app — **framework 24.4 mantém-se** (exceto o item residual assinalado no
fim). Ver o novo estado na tabela de prioridades do `SECURITY_RECOMMENDATIONS.md` (Feito 11 · Aberto 3).

### ⚠️ Breaking / mudanças de comportamento

1. **CORS deixa de ser wildcard.** Sem `IGRP_CORS_ALLOWED_ORIGINS` definido, **nenhuma** origem
   cross-origin é aceite (antes: qualquer origem, com credenciais). Frontends noutro domínio param de
   funcionar até a origem ser listada. Ver guia DevOps §3.
2. **Profile default passa a `production`.** Sem `SPRING_ACTIVE_PROFILE`, a app arranca em `production`
   (antes: `development`, com `ddl-auto=update` e `show-sql`). Ambientes que dependiam do default de
   desenvolvimento têm de o definir explicitamente.
3. **OIDC inacessível no arranque = arranque falha.** O JWT decoder deixou de devolver um decoder que
   rejeita tudo silenciosamente; se o Keycloak estiver em baixo ao arrancar, a app **não sobe** (usar
   readiness probes). Falha visível em vez de degradação silenciosa.
4. **Webhooks: destinos internos bloqueados.** Chamadas de saída dos delegates (webhook + assignment)
   para loopback/IPs privados/metadata deixam de passar. Um webhook legítimo para um serviço interno
   exige agora o host em `IGRP_OUTBOUND_ALLOWED_HOSTS`. HTTPS obrigatório fora de `development`.
4b. **Referências `$[VAR]` restritas.** Um process definition só pode referenciar env vars da allowlist
   (`IGRP_OUTBOUND_ALLOWED_ENV_VARS`, default `IGRP_WEBHOOK_*`). Processos que referenciam outras vars
   (email, tópico, payload…) param com erro até a var ser adicionada à lista.
5. **Imagens correm como não-root** (UID 1001) — volumes/paths montados têm de ser legíveis por esse UID.

### Segurança — itens fechados

- **SSRF nos webhooks (P0)** — `OutboundRequestGuard` em todos os delegates com URL vinda de variáveis
  de processo: bloqueia loopback/RFC1918/link-local (incl. `169.254.169.254` metadata)/CGNAT/IPv6-ULA/
  irresolúveis/`user:pass@`; allowlist opcional de hosts (`igrp.delegate.outbound.allowed-hosts`, exato
  ou `*.sufixo`); HTTPS obrigatório fora de dev; respostas limitadas a 1MB; **redirects desativados** no
  client (o factory Apache seguia-os por default — um destino público podia 302 para o espaço bloqueado).
- **Exfiltração de segredos via `$[VAR]` (P0, mesmo bloco)** — a resolução de `$[VAR]` do `EnvVarUtil`
  referenciava **qualquer** env var; um autor de processo com deploy podia mandar `$[POSTGRES_PASSWORD]`
  ou `$[KEYCLOAK_CLIENT_SECRET]` para um host público (o guard de SSRF só bloqueia destinos internos).
  Agora restrita a uma allowlist (`igrp.delegate.outbound.allowed-env-vars`, exato ou `PREFIX*`, default
  `IGRP_WEBHOOK_*`), imposta no `EnvVarUtil` — cobre **todos** os delegates (webhook, mail, parse,
  message). Referenciar var fora da lista falha com erro claro.
- **Headers de credencial por proveniência** — em vez de bloquear `Authorization`/`Cookie`/`Proxy-*`/
  `X-Forwarded-*` pelo nome (o que também partia o padrão legítimo `Authorization: Bearer $[IGRP_WEBHOOK_…]`),
  o filtro passou a julgar a **origem do valor**: um header de credencial só passa se o valor for
  `[esquema] $[VAR-allowlisted]` — segredo do servidor, nunca um literal do processo. Literais e
  variáveis não-allowlisted continuam a cair. 5 testes novos (3 de proveniência + 2 de allowlist).
- **JWT decoder fail-closed (P0)** — try/catch removido; arranque falha se o OIDC estiver inacessível.
- **CORS restrito (P0)** — origens por `IGRP_CORS_ALLOWED_ORIGINS`; vazio = sem cross-origin; wildcard
  eliminado nas duas apps.
- **Erros saneados (P1)** — `GlobalExceptionHandler`: NPE/IllegalState/PSQL/Jackson só no log do
  servidor; `IllegalArgument` e exceções de engine mantêm as mensagens de negócio (o frontend depende).
- **Segredos (P1)** — default público `delegate-secret-token` removido; password de exemplo → placeholder.
- **Fuga do OpenAPI (P2)** — `springdoc.api-docs.enabled` amarrado ao `ENABLE_SWAGGER`: o `/v3/api-docs`
  deixou de servir o contrato completo anonimamente em staging (e em production no Studio). O toggle de UI
  sozinho não o cobria — **achado do deep test**.
- **Defaults seguros (P2)** — profile `production`, swagger staging `false`, `USER 1001` non-root nos 2
  Dockerfiles.

### Validação

- Testes: management **305/305** (guard SSRF + proveniência de headers + allowlist de env vars).
- Deep test (Docker, 35 verificações, 5 perfis): fail-closed provado com container de issuer inválido
  (morre em ~4s), CORS nos dois sentidos, imagem non-root com build **real contra o Nexus** (`id -un` →
  `appuser`), erros saneados com corpos como evidência, matriz de autorização intacta.

### Residual (framework, tarefa separada)

Com `igrp.restclient.provider=irn`, os delegates usam o RestClient **assinado**, cujo interceptor anexa o
token RS256 da plataforma a **todos** os pedidos — incluindo webhooks para terceiros. A validação de URL
aplica-se na mesma (o guard vive nos delegates), mas a separação do cliente assinado é uma correção do
monorepo (prevista para 24.5).

### Ficheiros

**Management** (`features/security-harding`): `7e1906e` (quick-wins), `439f9ef` (fuga api-docs),
`70fa329` (SSRF), `e944fc9` (allowlist de env vars + proveniência). Novos:
`shared/delegates/outbound/{OutboundRequestGuard,OutboundGuardProperties,EnvVarAllowlistConfigurer}.java`
+ testes; `e2e/docker-compose.deeptest.yml`.
**Studio** (`feacture/security-harding`): `4bc8280` (quick-wins), `e1cb759` (fuga api-docs).

---

## 2026-08 · Autorização IRN + Remediação CVE

**Framework:** `cv.igrp.framework:*` **0.1.0-beta.24.4** (publicado no Nexus `igrp-framework-releases`)
**Apps:** management API (branch `features/security-harding`) · studio API (branch `feacture/security-harding`)

### ⚠️ Breaking changes

1. **Fail closed por omissão.** Toda a rota de negócio exige agora uma permissão IRN (`MODULO:acao`
   vinda do `/Auth/me`). Sem as permissões registadas no System Administration **e associadas aos
   perfis**, qualquer utilizador autenticado recebe **403** em tudo exceto health/swagger.
   Registar as permissões **antes** do deploy (ver guia DevOps).
2. **Studio: fim dos GET anónimos.** `requestMatchers(GET).permitAll()` foi removido — listar
   projetos/diagramas passa a exigir token + sessão + permissão.
3. **Java 25 obrigatório em runtime.** Os jars do framework 24.x são bytecode Java 25; um JRE
   inferior morre com `UnsupportedClassVersionError`. O Dockerfile do Studio passou de chainguard
   `latest` para `eclipse-temurin:25-jre` pinado (o da management API já lá estava).
4. **`IGRP_AUTHORIZATION_SERVICE_ADAPTER=igrp` é inválido** nestas apps (o módulo auth-igrp não está
   no classpath): o arranque falha. Valores válidos: `irn` (produção IRN) ou `default` (sem regras).
5. **Pedidos ao backend exigem dois credenciais:** `Authorization: Bearer <jwt keycloak>` **e**
   `Cookie: session_id=<sessão IRN>`. Frontends que não enviem o cookie recebem 403.

### Framework 0.1.0-beta.24.4 (monorepo)

- **Novo — SPI de autorização de rotas** (`process-runtime-auth-core`): `IRouteAuthorizationAdapter`
  + `RouteAuthorizationRule`; adapter no-op por omissão via `@ConditionalOnMissingBean`.
- **Novo — adapter de rotas IRN** (`process-runtime-auth-irn`): deriva regras Spring Security da
  configuração `irn.authorization.routes.*` — ação pelo método HTTP (GET→`visualizar`, POST→`criar`,
  PUT/PATCH→`editar`, DELETE→`eliminar`) com *overrides* ordenados (pesquisas por POST; `deploy`
  exige ação própria `publicar`).
- **`/Auth/me` ativado e cacheado**: `getPermissions()` deixou de devolver vazio; `IrnMeCache`
  reduz 3 chamadas HTTP por pedido a **1 por sessão** (TTL 5 min, Caffeine). Sessão nula
  curto-circuitada antes do interceptor de cache.
- Beans IRN condicionados a `adapter=irn` — deployments não-IRN arrancam sem `RestClient`.
- **Parent Spring Boot 3.5.3 → 3.5.14** — desbloqueia jackson/spring/spring-security nos
  consumidores (o BOM importado prendia-os aos níveis de 3.5.3).
- **bcprov-jdk18on 1.79 → 1.84** — CVE-2025-14813 (CRÍTICO) + CVE-2026-0636.

Commits: `0f7ca34` (SPI + adapter), `9e39cdc` (release 24.4).

### Management API

- **Autorização por rota** (fecha o P0 do SECURITY_RECOMMENDATIONS): `SecurityConfig` consome o
  adapter — nenhuma rota de negócio hardcoded; `denyAll()` para rotas sem regra (controllers novos
  gerados pelo Studio nascem fechados); super admin (`ROLE_DEPT_IGRP.superadmin`) passa em todas as
  regras; enriquecimento de authorities fail-closed (sem role de admin no fallback).
- **Visibilidade da pesquisa de tarefas fail-closed**: `user`/`candidateGroups`/`candidateUsers`/
  `filterByCurrentUser` enviados pelo cliente são ignorados salvo permissão
  `TASK_INSTANCES:pesquisar_todos` ou super admin.
- **Auditoria de 403**: um WARN estruturado por negação (método, path, utilizador, authorities
  exigidas) com atributos OTLP; 401 em DEBUG.
- **Higiene de logs PII-estrita**: payloads Kafka, corpos de webhook, endereços de email,
  identidades em regras de atribuição e formulários/variáveis de tarefas removidos dos logs em
  todos os níveis; um INFO por mutação concluída (IDs apenas).
- **Remediação CVE** (relatório Accenture, 51 CVEs / 17 grupos): jackson 2.21.6, spring 6.2.18,
  spring-security 6.5.10 (pin `oauth2-client:6.3.7` removido), tomcat 10.1.54, logback 1.5.38,
  spring-kafka 3.3.16, postgresql 42.7.13, commons-lang3 3.18.0, guava 33.7.1-jre, otel-api 1.62.0,
  bcprov 1.84. Gate OWASP `failBuildOnCVSS` 10 → 7.
- **Harness e2e Docker** (`e2e/`): stack completo com mocks OIDC + IRN, matriz de perfis, overlay
  Eureka (validação guava 33), cunhagem de tokens.

Commits: `11a895a` (segurança), `203fdc4` (logs), `2708d1d` (CVE), `9e05707` (e2e).

### Studio API

- **Autorização por rota + fim dos GET anónimos** (mesmo desenho da management API); catálogo
  `STUDIO_*` próprio; ordem de padrões garante que `/api/v1/projects/process-definitions` não é
  engolido pelo prefixo `/api/v1/projects`.
- **CSRF desativado** (API stateless de bearer tokens — estava ativo por o `disable` original viver
  num bloco comentado, e bloqueava **todas** as escritas com 403 antes das permissões).
- Claim de principal configurável (`igrp.security.principal-claim-name`, default `sub`) — alinhado
  com a management API; auditor com a mesma cadeia de fallback.
- **Logs**: um INFO por mutação de projeto/definição; parsing BPMN por elemento em DEBUG; cliente
  MOCK do engine promovido a WARN.
- **Mesma remediação CVE** (tinha exposição idêntica, incluindo o mesmo pin 6.3.7) + Java 25.

Commits: `814b7d9` (segurança + CVE), `e9d54f0` (logs), `3064c32` (Dockerfile).

### Validação

- Testes: monorepo 8/8 · management **292/292** · studio 18/19 (falha única = `contextLoads`
  pré-existente por `SERVICE_PORT` sem default).
- E2E (Docker, 36+39 verificações em duas rondas): matriz completa de perfis, overrides,
  independência `publicar`↛`criar`, `denyUnmatched` vence super admin, cache 3 pedidos → 1 `/Auth/me`.
- Performance (ab, stack local): leitura autorizada p50 6-7 ms / ~1100 rps c10, sustentado
  2800-3700 rps; negação 403 (com auditoria) **mais barata** que o caminho autorizado; cache do
  `/Auth/me` corta p50 de 10.7→4.4 ms com o mock local (ganho real maior com o IRN na rede).
- Guava 14→33 validado com Eureka **ligado** (overlay e2e): registo UP, renovações, zero erros de
  classe nos dois serviços.

### Pendentes

- Registo das 17+8 permissões no System Administration (pré-requisito do deploy — ver guia).
- Re-scan Accenture contra o build novo (os IDs de 2026 foram fechados por versão-alvo de grupo).
- Confirmação de rotina do guava/Eureka em staging.
- Push das três branches para os remotes.
