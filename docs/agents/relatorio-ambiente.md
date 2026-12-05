# Relatório de ambiente — icarus

Última atualização: 2026-11-28, rodada Etapa 2 (novo).

## O que foi feito

- **GitLab:** subgrupo `personal.daniel.bmend/icarus` (private) com `icarus-workspace`, `icarus-api` e `icarus-frontend` (private, branch `main`, repos vazios, sem push).
- **Remotes (os 3 repos locais):** `origin` = GitLab por SSH; `github` = `https://github.com/danielbmendprofissional/icarus-<repo>.git` (público, espelho/vitrine).
- **Workspace:** conteúdo do template-base copiado para `icarus-workspace/` (sem histórico do template); `CONTEXT-MAP.md` inicial apontando `icarus-api/` e `icarus-frontend/`.
- **Esteira:** `.gitlab-ci.yml` copiado de `templates/` para `icarus-api/` e `icarus-frontend/`, com os valores vazios (`DOTNET_SOLUTION`, `ANGULAR_DIST_PATH`, ...) pro scaffold de stack.
- **Infra compartilhada:** entrada `icarus` em `ai-infra/configs/infra/projects.json` (Postgres, Redis, Keycloak, métricas em `host.docker.internal:5305`); `apply` e `verify` verdes (incluindo `verify --projeto=icarus`).
- **MCP:** `.mcp.json` com GitLab desabilitado (`${GITLAB_TOKEN}`); GitHub não incluído (não necessário).
- **Skills:** base (mattpocock, angular, avoid-ai-design, ui-ux-pro-max) e de segurança (getsentry, briiirussell) instaladas. 113 com `disable-model-invocation: true`; as 8 peças internas ficaram sem a flag (`code-review`, `codebase-design`, `domain-modeling`, `grilling`, `prototype`, `research`, `tdd`, `writing-for-agents`). `code-review` continua de `mattpocock/skills`.
- **impeccable:** instalado em `.claude/skills/impeccable` (engine v0.1.31, agentes em `.claude/agents`, hooks em `.claude/settings.local.json`, ignorado pelo git).
- **Playwright:** imagem `mcr.microsoft.com/playwright:v1.65.1-noble` baixada.

## Acessos

| Serviço | URL | Usuário | Onde achar a senha |
|---|---|---|---|
| Postgres | `localhost:5432`, banco `icarus` (pgAdmin `http://localhost:15432`, grupo `icarus`) | `icarus_owner` / `icarus_app` | `ai-infra/container/.env`, `PROJECT_ICARUS_PG_OWNER_PASSWORD` / `_PG_APP_PASSWORD` |
| Keycloak | `http://localhost:8080/admin`, realm `icarus`, client `icarus-api`, usuário de teste `dev` | — | `.env`, `PROJECT_ICARUS_KEYCLOAK_CLIENT_SECRET` / `_KEYCLOAK_DEV_PASSWORD` |
| Redis | `localhost:6379`, prefixo `icarus:` | ACL user `icarus` | `.env`, `PROJECT_ICARUS_REDIS_PASSWORD` |
| Grafana | `http://localhost:3000`, pasta `infra`, filtro Projeto = `icarus` | admin do Grafana | `.env`, `GF_SECURITY_ADMIN_PASSWORD` |

Contrato pronto para o app em `ai-infra/container/generated/projects/icarus.secrets.json` (e `icarus.env`).

Portas reservadas: API `5305` (`/metrics`), frontend `4400` (callback Keycloak `http://localhost:4400/api/v1/auth/callback`).

## Pendências

- Commit e push dos três repos (humano): `git -C <pasta> add/commit/push origin main` e, para o espelho, `push github main`.
- Scaffold de stack (`dotnet new`, `ng new`) e preenchimento das variáveis vazias dos `.gitlab-ci.yml`: fora do escopo deste agent.
- `node infra-config.mjs secrets icarus --csproj=<csproj da API>`: rodar quando a API existir (pode pedir `dotnet user-secrets init`).
- `/health`, `/metrics` e log JSON na API: pendência de código, verificar quando a API existir. Alvo `projects (icarus)` no Prometheus fica `down` até a API subir na porta 5305.
- `/impeccable init` numa sessão do projeto, depois do scaffold do front.
- Terminais de desenvolvimento do VS Code (`.vscode/tasks.json`): aguardando "sim" explícito.
- Smoke test (`claude-pago`/`claude-free`): aguardando "sim" explícito (custo real, centavos).
- Profiles do VS Code (`angular-frontend`, `dotnet-backend`, `devops`): extensões ainda só 1 por profile (Etapa 1, item 13, depende do humano).

## Comandos de teste

- Infra: `cd ai-infra\configs\infra; node infra-config.mjs verify --projeto=icarus`
- Skills: `/skills` dentro de `claude` aberto em `icarus-workspace` (esperado: ~121 listadas).
- Remotes: `git -C <pasta> remote -v` (origin GitLab, github GitHub).
- Atalhos: num terminal novo, `Get-Command claude-pago, claude-free`.
