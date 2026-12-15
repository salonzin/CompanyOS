# MAPA do repositório (fork pessoal do Kortix CompanyOS)

Guia rápido de onde fica cada parte do sistema. Caminhos relativos à raiz do repositório.
Arquivos `*.test.ts` foram omitidos.

## Visão em 1 minuto

```
Navegador (apps/web, Next.js)
   │  usa @kortix/sdk (packages/sdk) + componentes (packages/ui)
   ▼
API (apps/api, Bun)  ──►  LLM Gateway (apps/llm-gateway + packages/llm-gateway)  ──►  Anthropic / OpenAI / ...
   │
   │  cria um sandbox por sessão (Platinum) e faz proxy até ele
   ▼
Sandbox (imagem apps/sandbox/Dockerfile)
   └─ kortixd (apps/kortix-sandbox-agent-server) roda o agente "pi" (loop do agente + ferramentas)
         │
         └─ computer-link ◄──► seu PC (packages/agent-tunnel, app desktop, extensão Chrome)
```

---

## 1. Configuração de provedores e modelos de LLM

| O quê | Caminho |
| --- | --- |
| Catálogo de modelos (lista, preços, capacidades) | `packages/llm-catalog/src/catalog-data.ts`, `packages/llm-catalog/src/catalog.generated.json` |
| Variáveis de ambiente por provedor | `packages/llm-catalog/src/provider-env.generated.json` |
| Quais modelos ficam habilitados | `packages/llm-catalog/src/enablement.ts` |
| Núcleo do gateway (roteamento, chamadas aos provedores) | `packages/llm-gateway/src/create-gateway.ts`, `packages/llm-gateway/src/domain/routing.ts`, `packages/llm-gateway/src/pipeline/dispatch.ts`, `packages/llm-gateway/src/pipeline/chat-dispatch.ts` |
| Chamada HTTP ao provedor e tratamento de erros | `packages/llm-gateway/src/http/call-upstream.ts`, `packages/llm-gateway/src/upstream-fetch.ts` |
| Entradas compatíveis (Anthropic Messages / OpenAI Responses) | `packages/llm-gateway/src/ingress/anthropic-messages.ts`, `packages/llm-gateway/src/ingress/openai-responses.ts` |
| Passthrough para assinatura Claude Code | `packages/llm-gateway/src/claude-code/passthrough.ts` |
| Serviço do gateway (processo que roda no Docker) | `apps/llm-gateway/src/main.ts`, `apps/llm-gateway/src/routes.ts`, `apps/llm-gateway/src/config.ts` |
| Lado da API: registro de provedores e BYOK | `apps/api/src/llm-gateway/models/provider-registry.ts`, `apps/api/src/llm-gateway/custom-providers.ts`, `apps/api/src/llm-gateway/provider-verify.ts`, `apps/api/src/llm-gateway/models/platinum-byok-models.ts` |
| Escolha do modelo padrão e do modelo da sessão | `apps/api/src/llm-gateway/resolution/default-model.ts`, `apps/api/src/llm-gateway/resolution/choose-default-model.ts`, `apps/api/src/llm-gateway/resolution/session-model.ts`, `apps/api/src/llm-gateway/models/seed-default.ts` |
| Lista mostrada no seletor de modelos | `apps/api/src/llm-gateway/models/picker.ts`, `apps/api/src/llm-gateway/models/picker-catalog.ts` |
| Orçamentos e regras de acesso a modelos | `apps/api/src/llm-gateway/budgets.ts`, `apps/api/src/llm-gateway/model-access.ts`, `apps/api/src/llm-gateway/routing/project-policy.ts` |
| Contas de assinatura Claude | `apps/api/src/claude-subscription/accounts.ts` |
| Modelo usado dentro do sandbox pelo agente | `apps/kortix-sandbox-agent-server/src/harness/pi/model.ts` |
| Tela de configuração de modelos (front-end) | `packages/ui/src/session/models/` |

## 2. Execução de ferramentas e sandbox (Docker / terminal)

| O quê | Caminho |
| --- | --- |
| Imagem do sandbox (já inclui ffmpeg, LibreOffice, pandoc, Chromium, python-docx, openpyxl, PyMuPDF…) | `apps/sandbox/Dockerfile`, `apps/sandbox/entrypoint.sh`, `apps/sandbox/MACHINE.md` |
| Provedor de sandbox (Platinum) e contrato de provedores | `apps/api/src/platform/providers/platinum.ts`, `apps/api/src/platform/providers/contract.ts`, `apps/api/src/platform/providers/index.ts` |
| Proxy da API até o sandbox | `apps/api/src/sandbox-proxy/index.ts`, `apps/api/src/sandbox-proxy/backend.ts`, `apps/api/src/sandbox-proxy/provider.ts` |
| Daemon que roda dentro do sandbox (kortixd) | `apps/kortix-sandbox-agent-server/src/main.ts` |
| Ferramentas do agente (bash, read, write, edit, glob, grep, question) | `apps/kortix-sandbox-agent-server/src/harness/pi/tools.ts` |
| Terminal (PTY) do sandbox | `apps/kortix-sandbox-agent-server/src/routes/kortix/pty.ts`, `apps/kortix-sandbox-agent-server/src/routes/kortix/pty-ring.ts` |
| "Code mode" (execução de código como ferramenta) | `apps/kortix-sandbox-agent-server/src/harness/pi/codemode.ts`, `apps/kortix-sandbox-agent-server/src/extensions/codemode/` |
| Navegador dentro do sandbox | `apps/kortix-sandbox-agent-server/src/harness/pi/extensions/browser-warm.ts` |
| Ferramentas hospedadas / conectores | `apps/kortix-sandbox-agent-server/src/services/`, `apps/api/src/connectors/` |
| Build local das imagens (para rodar o SEU código no lugar das imagens do Docker Hub) | `scripts/build-local-images.sh`, `scripts/compose/docker-compose.yml` |
| Self-host (CLI que gera o compose e os segredos) | `apps/cli/src/commands/self-host.ts`, `apps/cli/src/self-host/secrets-registry.ts`, `apps/cli/src/self-host/compose-assets.ts` |

## 3. Loop de planejamento e verificação do agente

| O quê | Caminho |
| --- | --- |
| Regras do harness (leia antes de mexer) | `apps/kortix-sandbox-agent-server/src/harness/README.md` |
| Seleção do harness (só existe o `pi`) | `apps/kortix-sandbox-agent-server/src/harness/harness.ts` |
| Runtime do agente pi (boot, turnos, eventos) | `apps/kortix-sandbox-agent-server/src/harness/pi/runtime.ts`, `apps/kortix-sandbox-agent-server/src/harness/pi/service.ts`, `apps/kortix-sandbox-agent-server/src/harness/pi/program.ts` |
| Execução de cada turno | `apps/kortix-sandbox-agent-server/src/harness/pi/turns.ts`, `apps/kortix-sandbox-agent-server/src/harness/pi/turn-events.ts`, `apps/kortix-sandbox-agent-server/src/harness/pi/transient-retry.ts` |
| Prompt de sistema e monitor do harness | `apps/kortix-sandbox-agent-server/src/harness/pi/kortix-harness/prompt.ts`, `apps/kortix-sandbox-agent-server/src/harness/pi/kortix-harness/monitor.ts` |
| Plano de tarefas (todo/plan) | `apps/kortix-sandbox-agent-server/src/harness/pi/extensions/task-plan.ts` |
| Modo objetivo (trabalha até concluir) | `apps/kortix-sandbox-agent-server/src/harness/pi/extensions/goal-mode.ts`, `apps/kortix-sandbox-agent-server/src/harness/pi/extensions/follow-through.ts` |
| Subagentes e workflows (vários agentes em paralelo) | `apps/kortix-sandbox-agent-server/src/harness/pi/extensions/subagents.ts`, `apps/kortix-sandbox-agent-server/src/harness/pi/extensions/workflow.ts`, `apps/kortix-sandbox-agent-server/src/harness/pi/cloud-subagent.ts` |
| Proteção da resposta final | `apps/kortix-sandbox-agent-server/src/harness/pi/extensions/reply-guard.ts` |
| Outcomes/Goals no servidor (verificador separado, acordar de novo) | `apps/api/src/projects/goals/service.ts`, `apps/api/src/projects/goals/rules.ts`, `apps/api/src/projects/goals/reconcile.ts`, `apps/api/src/projects/lib/goal-wake.ts`, `apps/api/src/projects/routes/goals.ts` |
| Avaliação de qualidade dos turnos (qualiloop) | `apps/api/src/qualiloop/index.ts`, `apps/api/src/projects/qualiloop/turn.ts` |
| Agente "My Kortix" (roteador principal) | `apps/api/src/projects/lib/my-kortix-agent.ts`, `apps/api/src/projects/lib/my-kortix-prompt.ts`, `packages/shared/src/my-kortix-agent.ts` |
| Definição de agentes e skills de um projeto | `packages/starter/templates/base/kortix.yaml`, `packages/starter/templates/base/agents/worker.md` |
| Skills prontas úteis para o objetivo do fork | `packages/starter/templates/general-knowledge-worker/skills/` (`docx`, `pdf`, `xlsx`, `website-building`, `webapp`, `web-publishing-and-deployments`) e `packages/starter/templates/marketing/skills/video/` |

## 4. Interface de chat (front-end)

| O quê | Caminho |
| --- | --- |
| Página de uma sessão (o chat) | `apps/web/src/app/[locale]/(app)/workspaces/[id]/sessions/[sessionId]/page.tsx`, `.../sessions/[sessionId]/layout.tsx` |
| Página de chat do workspace e lista de sessões | `apps/web/src/app/[locale]/(app)/workspaces/[id]/chat/page.tsx`, `apps/web/src/app/[locale]/(app)/workspaces/[id]/sessions/page.tsx` |
| Componentes do chat | `packages/ui/src/session/composer/` (caixa de mensagem), `packages/ui/src/session/thread/` (conversa), `packages/ui/src/session/turn/` (cada turno), `packages/ui/src/session/tool/` (exibição das ferramentas), `packages/ui/src/session/outcomes/` |
| Dados e streaming da sessão (fonte da verdade) | `packages/sdk/src/` (`useSession` e hooks em `packages/sdk/src/react/`) |
| Shims do app web (não colocar lógica aqui) | `apps/web/src/ui/index.ts`, `apps/web/src/lib/` |
| Interface no terminal (alternativa) | `apps/tui/` |

## 5. Integração e controle local do computador

| O quê | Caminho |
| --- | --- |
| Agente que roda no SEU PC (shell, arquivos, desktop) | `packages/agent-tunnel/src/agent/agent.ts`, `packages/agent-tunnel/src/agent/capabilities/shell.ts`, `packages/agent-tunnel/src/agent/capabilities/filesystem.ts`, `packages/agent-tunnel/src/agent/capabilities/desktop.ts`, `packages/agent-tunnel/src/agent/capabilities/desktop/cua-driver.ts` |
| Política de acesso (perguntar / sempre / desligado) | `packages/agent-tunnel/src/agent/access.ts`, `packages/agent-tunnel/src/agent/computer-link/policy.ts` |
| Conexão PC ↔ sandbox (lado do sandbox) | `apps/kortix-sandbox-agent-server/src/services/computer-link/` (`link.ts`, `local-command.ts`, `mount.ts`, `fuse/`), `apps/kortix-sandbox-agent-server/src/routes/kortix/computer.ts` |
| Conexão PC ↔ sandbox (lado da API) | `apps/api/src/computer-link/service.ts`, `apps/api/src/computer-link/routes.ts`, `apps/api/src/sandbox-proxy/computer-link-socket.ts` |
| Comando `kortix computer connect` | `apps/cli/src/commands/computer.ts` |
| App desktop (Electron) que embute o agente local | `apps/desktop-electron/src/main.js`, `apps/desktop-electron/src/computer.js`, `apps/desktop-electron/src/computer-tray.js` |
| Extensão do Chrome (controle do seu navegador) | `apps/chrome-extension/src/manifest.json`, `apps/chrome-extension/src/background/` |
| Estado do computador no front-end | `packages/sdk/src/react/use-session-computer.ts`, `packages/sdk/src/core/session/computer-status.ts` |
