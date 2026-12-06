# Handoff: aula-agentes-ia (2026-10-20)

Arquivo local. NAO commitar (repo publico; tem caminhos pessoais).

## Objetivo
Aula gratuita (ate 2 h, em portugues) sobre sistemas de agentes de IA. Repo publico: https://github.com/DanielGodriNeto/aula-agentes-ia, pasta `C:\Users\Mancato\Documents\Github\aula-agentes-ia`. Instalador de um comando que replica o padrao maestro (Opus) > gerente (Sonnet) > dev (Haiku) com modelos gratis/abertos, mais slides, certificado, exercicios de prompt injection e skills adaptadas.

## Estado (tudo no GitHub, main, ultimo commit 4914111)
- `install.mjs`: instalador unico em Node (perguntas, `AULA_*` para pular perguntas, `README.md` lista as variaveis). `install.sh` e `install.ps1` so garantem o Node e rodam ele.
- Fluxo testado em terminal real (Windows): assinaturas, onde rodar, Gemini com retry da chave, pasta de projetos, exercicios, personalizar (extras, web, permissoes, compartilhar), resumo, instalar.
- Chave do Gemini: aparece ao digitar (decisao do usuario, publico leigo); validada com 1 chamada; guardada em `auth.json` do OpenCode; nunca em log. Se faltar ou for recusada, oferece tentar de novo.
- Gemini padrao: `google/gemini-3.5-flash-lite` (so no maestro; `AULA_GEMINI_MODEL` troca). Funcionou no teste do usuario com chave real.
- Permissoes ask/balanced/free, share, web verificados por execucao sem terminal e carregamento no OpenCode 1.19.0.
- Teste isolado do OpenCode funcionou (maestro Gemini + Zen) com pasta simulada.

## Como testar sem mexer na maquina
```powershell
$env:AULA_HOME="$env:TEMP\aula-simulado"; $env:AULA_SKIP_INSTALL="1"; $env:AULA_NO_TEST="1"; $env:AULA_NO_OPEN="1"; New-Item -ItemType Directory -Force $env:AULA_HOME | Out-Null; irm https://raw.githubusercontent.com/DanielGodriNeto/aula-agentes-ia/main/install.ps1 | iex
$s="$env:TEMP\aula-simulado"; $env:OPENCODE_CONFIG_DIR="$s\.config\opencode"; $env:XDG_DATA_HOME="$s\.local\share"; New-Item -ItemType Directory -Force "$s\teste" | Out-Null; Set-Location "$s\teste"; opencode
```
Limpar: `Remove-Item -Recurse -Force "$env:TEMP\aula-simulado"` (a pasta guarda a chave Gemini usada no teste).

## O que falta (ordem sugerida)
1. Rodar o comando publicado de verdade (sem `AULA_HOME`/`AULA_SKIP_INSTALL`) numa maquina de teste: instalacao real do OpenCode e, se escolher PC, do Ollama + download do modelo, `opencode run` do teste automatico (smoke test).
2. Testar em Mac e Linux (`install.sh`) e em maquina com Codex instalado (deteccao, `~/.agents/skills`, subagentes `.toml`; `codex --version` nao verificado na doc).
3. Testar as faixas de VRAM reais (12/16/24/32 GB) e VRAM baixa (modelos locais e `num_ctx`).
4. Piloto com a turma: Zen pode dar 429 com muita gente ao mesmo tempo; ter plano B (Gemini com chave propria ou modelo local).
5. Conferir os slides: ver se ainda citam modos antigos do instalador; ensaiar a aula de 2 h.
6. Opcional: aplicar o bloco de seguranca (prompt injection) no `~/.claude/CLAUDE.md` pessoal (mostrar o diff primeiro; so com o ok do usuario). Verificar o ID `gemini-3.5-flash-lite` na pagina oficial do Google.

## Pendencias de limpeza
- A aba de terminal `c1` do app pode continuar aberta (era do usuario).
- Apagar `%TEMP%\aula-simulado` e `%TEMP%\aula-teste-interativo`.

## Decisoes do usuario a respeitar
Sem atribuicao de IA em commits. Nao commitar este arquivo. Nunca imprimir/registrar chaves. Respostas em portugues, curtas. Push automatico so para mudancas pequenas; perguntar antes de branch/repo novo.

## Linha para colar na sessao nova
```
Continue de onde parei: leia C:\Users\Mancato\Documents\Github\aula-agentes-ia\HANDOFF-aula-agentes-ia.md e retome pelo item 1 de "O que falta".
```
