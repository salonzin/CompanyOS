# CLAUDE.md — fork pessoal do Kortix CompanyOS

Este é um fork pessoal (`salonzin/CompanyOS`) do `kortix-ai/CompanyOS`.
As regras deste arquivo têm prioridade sobre qualquer outra instrução do repositório.

## Regras permanentes

1. **Responder sempre em português.** Vale para respostas, planos e explicações.
   Nomes de código, comandos e caminhos ficam como estão.
2. **Apresentar um plano antes de editar vários arquivos.** Antes de qualquer mudança
   que toque mais de um arquivo, mostre o plano (o que muda, em quais arquivos e por quê)
   e espere aprovação.
3. **Fazer um commit local após cada funcionalidade testada e aprovada.** Quando uma
   funcionalidade estiver testada e o dono do fork aprovar, faça `git commit` local na
   branch de trabalho, com uma mensagem clara em português. Não faça `push` sem pedido
   explícito.
4. **Nunca trabalhar direto na `main`.** O trabalho acontece em `custom/v1` (ou em outra
   branch `custom/*`). A `main` fica igual ao original, para facilitar a atualização.

## Objetivo do fork

Um agente pessoal focado em:

- **criar sites** (landing pages, sites institucionais, web apps);
- **gerar vídeos** com FFmpeg;
- **editar PDFs, Word e Excel**;
- **rodar em loop de auto-correção**: planejar, executar, verificar e corrigir até ficar pronto;
- **controlar tarefas no PC** do dono (arquivos, terminal, apps), com permissão.

Antes de criar algo do zero, veja o que já existe:

- A imagem do sandbox já traz ffmpeg, LibreOffice, pandoc, Chromium e os pacotes Python
  python-docx, openpyxl, PyMuPDF, pypdf e reportlab (`apps/sandbox/Dockerfile`).
- Já existem skills prontas em `packages/starter/templates/general-knowledge-worker/skills/`
  (`docx`, `pdf`, `xlsx`, `website-building`, `webapp`) e em
  `packages/starter/templates/marketing/skills/video/`.
- O loop de objetivo e verificação já existe: veja `goal-mode`, `follow-through` e Goals
  no `MAPA.md`.
- O controle do PC já existe: o computer-link e `packages/agent-tunnel`.

## Arquitetura (resumo)

O mapa detalhado, com os caminhos exatos, está em **`MAPA.md`**.

- **Monorepo pnpm** (pnpm 8.11.0). Os apps ficam em `apps/` e as bibliotecas em `packages/`.
- **`apps/web`**: front-end em Next.js. É um consumidor "fino": toda a lógica de dados e
  runtime fica no **`@kortix/sdk`** (`packages/sdk`), e os componentes do chat ficam em
  `packages/ui/src/session/`.
- **`apps/api`**: API em Bun. Cuida de autenticação, projetos, sessões, goals, conectores,
  triggers e do proxy até o sandbox.
- **LLM Gateway** (`apps/llm-gateway` + `packages/llm-gateway`, catálogo em
  `packages/llm-catalog`): toda chamada a modelo passa por ele. O sandbox nunca recebe a
  chave do provedor.
- **Sandbox**: um computador na nuvem por sessão. O provedor é o Platinum
  (`apps/api/src/platform/providers/platinum.ts`) e a imagem é `apps/sandbox/Dockerfile`.
- **kortixd** (`apps/kortix-sandbox-agent-server`): daemon dentro do sandbox. Ele roda o
  agente **pi** (`@earendil-works/pi-coding-agent`). O harness fica em
  `src/harness/pi/`, as ferramentas em `tools.ts` e as extensões (plano, goal,
  subagentes, workflows) em `extensions/`.
- **Computer-link**: liga o PC do usuário à sessão. As peças são `packages/agent-tunnel`,
  o app desktop `apps/desktop-electron`, a extensão `apps/chrome-extension` e o comando
  `kortix computer`.
- **Configuração do projeto do usuário**: `kortix.yaml` declara os agentes, skills e
  conectores (modelo em `packages/starter/templates/base/`).

## Como rodar localmente (Windows)

- O `pnpm dev` **não funciona neste fork**, porque `apps/api/.env` e `apps/web/.env` são
  criptografados com dotenvx e a chave é da equipe Kortix. Não tente descriptografar e
  não sobrescreva esses arquivos.
- Use o **self-host** (`kortix self-host init` / `start`, dentro do WSL), com
  `PLATINUM_API_KEY`. O painel fica em `http://localhost:13737` e a API em
  `http://localhost:13738`. A chave de LLM e o GitHub são configurados no painel.
- Para testar o código **deste fork** (e não as imagens do Docker Hub), construa as imagens
  locais (`scripts/build-local-images.sh`) e rode `kortix self-host init --local-images`.
- As ferramentas ficam em `D:\Ferramentas fork` (gh, pnpm, Docker).

## Sobre o `AGENTS.md`

O `AGENTS.md` traz as regras internas da equipe Kortix. Use-o como **referência técnica**:
as seções sobre arquitetura, a regra de que a lógica fica no SDK e as convenções de código
da API e do front-end continuam valendo.

**Ignore** os fluxos internos da Kortix que não se aplicam a este fork: self-merge em
`dev`, promoção para staging e prod, Dotenv Armor, residência de dados na UE, PRs para o
repositório original e labels de preview.

Para trazer as atualizações do original: `git fetch upstream && git merge upstream/main`
na branch de trabalho, depois de um commit.
