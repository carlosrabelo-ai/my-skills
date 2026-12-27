# my-skills

Skills reutilizáveis para layout de projeto, specs e workflows de git.

## Destaques

- Instala skills públicas só em pastas de skills que já existem
- Detecta o stack e aplica um layout para Go, C++, Rust, Pascal, Python ou PlatformIO
- Mantém as convenções de Makefile, gitignore e README cada uma numa skill compartilhada
- Escreve uma suíte de specs, revisa, e implementa a próxima task ou a fila inteira
- Sugere um comando Conventional Commits (`git commit`) a partir do diff atual
- Audita os arquivos de skill e compara as cópias instaladas antes de sincronizar

## Sumário

- [Visão Geral](#visão-geral)
- [Skills](#skills)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Desenvolvimento](#desenvolvimento)
- [Contribuição](#contribuição)
- [Licença](#licença)

## Visão Geral

As skills deste repositório são a fonte da verdade. Edite-as aqui e instale as públicas nos destinos que já existem. Cada skill é um guia que o agente segue para o mesmo layout, as mesmas specs e os mesmos hábitos de git aparecerem em todo projeto.

Os nomes compartilham um prefixo de família para as skills relacionadas ficarem juntas: `git-*`, `skeleton-*`, `spec-*` e as internas `skills-*`.

## Skills

Skills `manual` rodam quando você as invoca. Skills `agent` carregam quando a tarefa corresponde.

### Git

| Skill | Modo | Descrição |
|-------|------|-----------|
| `git-commit-execute` | manual | Delega a análise do diff para `git-commit-suggest` e executa imediatamente os comandos `git add` + `git commit` gerados (sem push) |
| `git-commit-suggest` | manual | Analisa as mudanças no repositório e gera comandos `git add` + `git commit` no formato Conventional Commits |
| `github-repo-editor` | manual | Gera comandos `gh repo edit` com descrição e tópicos derivados automaticamente para um repositório |

### Skeleton

| Skill | Modo | Descrição |
|-------|------|-----------|
| `skeleton-cpp` | agent | Layout C++ padrão: Makefile orquestrador na raiz + `projectname/` (`src/`, `tests/`, `lib/`), scripts `.make/`, g++, Catch2. Cria do zero ou reorganiza projetos existentes. |
| `skeleton-deb` | agent | Empacotamento Debian `.deb` padrão para CLIs compiladas (`make deb`, binário em `/usr/bin`). |
| `skeleton-gitignore` | agent | Estrutura padrão de `.gitignore`: segredos, tipo de projeto (Go/C++/Rust/Pascal/Python/Node/PlatformIO/Ansible), editores, SO. Cria do zero ou atualiza arquivos existentes. |
| `skeleton-go` | agent | Layout Go padrão: `go.mod` + Makefile + `.make/` na raiz; código em `projectname/` (`cmd/`, `internal/`, `pkg/`). Cria do zero ou reorganiza projetos existentes. |
| `skeleton-ins` | agent | Instalador Windows NSIS padrão para CLIs compiladas (`make ins`, setup `.exe` em `dist/`). Cross-build com `makensis` no Linux. |
| `skeleton-makefile` | agent | Estrutura padrão de Makefile: linhas de abertura, ajuda autodocumentada, targets padrão, delegação para scripts em `.make/`. Cria do zero ou atualiza arquivos existentes. |
| `skeleton-monorepo` | agent | Layout padrão de monorepo multi-linguagem: raízes por componente, Makefile orquestrador na raiz, convenções de nomes consistentes. |
| `skeleton-pascal` | agent | Layout Pascal padrão: Makefile orquestrador na raiz + `projectname/` (`src/`, `tests/`), scripts `.make/`, fpc, ptop. Cria do zero ou reorganiza projetos existentes. |
| `skeleton-platformio` | agent | Layout PlatformIO para ESP32/ESP8266: PlatformIO, `src/`, scripts `.make/`. |
| `skeleton-python` | agent | Layout padrão de projetos Python: flat root, `pyproject.toml`, `.venv`, Makefile único, scripts `.make/`. Cria do zero ou reorganiza projetos existentes. |
| `skeleton-readme` | agent | Estrutura padrão de README e sincronização bilíngue: ordem de seções, formato Highlights, seção Development, tradução README-PT.md. Cria do zero ou atualiza arquivos existentes. |
| `skeleton-rust` | agent | Layout Rust padrão: Makefile orquestrador na raiz + `projectname/` (`Cargo.toml`, `src/`, `tests/`), scripts `.make/`, cargo, rustfmt, clippy. Cria do zero ou reorganiza projetos existentes. |
| `skeleton-scaffold` | agent | Orquestrador central (Apply Mode + Contract Mode somente leitura para `spec-*`): detecta o stack e encadeia layout de linguagem/plataforma, makefile, deb / ins (CLIs Go/C++/Rust/Pascal), gitignore e readme; sempre adapta a estrutura do diretório e o `.skeleton.yaml` em que está rodando. Matriz de deteção: só em [skeleton-scaffold/SKILL.md](skeleton-scaffold/SKILL.md). |

### Spec

| Skill | Modo | Descrição |
|-------|------|-----------|
| `spec-audit` | manual | Audita e corrige uma suíte `specs/` em ordem numérica, validando conformidade com a cadeia `skeleton-scaffold`, docs-last, checkpoints humanos, tasks atômicas e paridade do INDEX/DAG. |
| `spec-implement-all` | manual | Repete `spec-implement-next` com scanner determinístico de fila até zerar todas as tasks (não-doc primeiro, depois docs), um commit por task. |
| `spec-implement-next` | manual | Implementa a próxima task aberta da spec ativa com leitura completa, gates de task/spec e um `git commit`. |
| `spec-rewrite` | manual | Reescreve uma suíte `specs/` do zero a partir do código e testes atuais (zero-delta, sem histórico evolutivo), verifica cobertura de reconstrução e roda `spec-audit` automaticamente. |
| `spec-write` | manual | Gera ou atualiza uma suíte `specs/` autocontida (`INDEX.md`, `TEMPLATE.md`, `000-constitution.md` e `001..NNN`) carregando `skeleton-scaffold` (Contract Mode) e sua cadeia a partir do `TODO.md`, código e testes. |

### Internas

Ficam em `.agents/skills/` e não são copiadas para os destinos globais.

| Skill | Modo | Descrição |
|-------|------|-----------|
| `skills-audit` | manual | Audita os arquivos SKILL.md deste repositório quanto à conformidade estrutural |
| `skills-sync` | manual | Copia todas as skills públicas deste repositório para cada diretório global configurado (veja [Instalação](#instalação)) |
| `skills-sync-check` | manual | Compara as skills de origem com os destinos existentes e reporta divergência, inclusive nomes obsoletos ainda instalados |

## Pré-requisitos

- Pelo menos um diretório de destino (o script de sync **nunca cria** pastas ausentes — crie a pasta antes, se precisar):
  - CommandCode: `~/.commandcode/skills/`
  - Cursor: `~/.cursor/skills/` ([Agent Skills](https://cursor.com/docs/skills))
  - [Claude Code](https://docs.anthropic.com/en/docs/claude-code): `~/.claude/skills/`
  - Codex: `~/.codex/skills/`
  - OpenCode: `~/.config/opencode/skills/`
  - Gemini / Antigravity / Qwen: `~/.gemini/config/skills/`, `~/.qwen/skills/`
- **Nota (Cursor):** não instale skills pessoais em `~/.cursor/skills-cursor/` — esse caminho é reservado às skills embutidas do Cursor.

## Instalação

Clone o repositório e execute a skill de sincronização para instalar todas as skills públicas:

```bash
git clone https://github.com/carlosrabelo-ai/my-skills
cd my-skills
```

Em seguida, execute **skills-sync** a partir deste repositório (por exemplo `/skills-sync`, ou o bloco bash em `.agents/skills/skills-sync/SKILL.md`).

Isso copia cada skill pública (um diretório na raiz com `SKILL.md`) para cada destino existente. Apaga os nomes obsoletos primeiro e depois substitui os diretórios atuais. Destinos em falta são ignorados.

Para copiar uma skill à mão:

```bash
cp -r git-commit-suggest ~/.claude/skills/
cp -r git-commit-suggest ~/.cursor/skills/
```

## Uso

No Claude Code, invoque uma skill manual com um comando slash (por exemplo `/git-commit-suggest`). No Cursor, invoque pela UI de Agent Skills ou nomeando a skill na tarefa.

As skills de agente carregam quando a tarefa corresponde. **skeleton-scaffold** detecta o stack. Um **skeleton-\\*** específico vale quando a tarefa já é só daquele layout. **spec-write**, **spec-rewrite**, **spec-audit**, **spec-implement-next** e **spec-implement-all** rodam só quando invocadas.

## Estrutura do Projeto

```
my-skills/
├── .agents/skills/          ← skills-audit, skills-sync, skills-sync-check
├── git-commit-execute/
├── git-commit-suggest/
├── github-repo-editor/
├── skeleton-cpp/
├── skeleton-deb/
├── skeleton-gitignore/
├── skeleton-go/
├── skeleton-makefile/
├── skeleton-monorepo/
├── skeleton-pascal/
├── skeleton-platformio/
├── skeleton-python/
├── skeleton-readme/
├── skeleton-rust/
├── skeleton-scaffold/
├── spec-audit/
├── spec-implement-all/
├── spec-implement-next/
├── spec-rewrite/
├── spec-write/
├── AGENTS.md
├── README.md
└── README-PT.md
```

Cada skill pública é um diretório na raiz. O ponto de entrada é `SKILL.md`.

## Desenvolvimento

Edite skills só neste repositório. Não edite as cópias nas pastas globais de skills.

1. Adicione ou altere um diretório de skill. O nome do diretório é o `name` do frontmatter. Use um prefixo de família (`git-`, `skeleton-`, `spec-`, `skills-`).
2. Para um layout novo de linguagem ou plataforma, acrescente uma linha de detecção em `skeleton-scaffold/SKILL.md` e uma linha em [AGENTS.md](AGENTS.md).
3. Execute **skills-audit** e depois **skills-sync-check**.
4. Execute **skills-sync** quando as skills públicas devem substituir o que está instalado. Esse comando também remove os nomes de diretório antigos listados como obsoletos.

Uma skill manual precisa de `disable-model-invocation: true`. `description` fica dentro de 1024 caracteres. Os `SKILL.md` públicos são em inglês e não citam um runtime de agente específico.

## Contribuição

1. Faça um fork do repositório
2. Crie uma branch de feature: `git checkout -b feat/nome-da-nova-skill`
3. Adicione ou atualize a skill seguindo [Desenvolvimento](#desenvolvimento)
4. Faça o commit usando Conventional Commits: `git commit -m "feat: add nome-da-nova-skill skill"`
5. Faça o push e abra um Pull Request

## Licença

MIT
