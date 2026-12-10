# ADR-004 — O banco é do site; o jogo fala com ele por uma API

> **Revogado pelo ADR-016:** as contas agora ficam no banco do próprio servidor do jogo.

**Status:** aceito
**Substitui:** ADR-003 (contas e persistência no Supabase)

## Contexto

O ADR-003 ligava o servidor de jogo direto no Supabase: o C++ abria REST em
`/rest/v1/characters`, chamava RPCs (`claim_session`, `save_character`,
`release_session`) e usava `OLYMPUS_SUPABASE_SERVICE_KEY`. O projeto Supabase
nunca chegou a responder (DNS não resolvia), e a decisão do dono foi ter o banco
**dentro do próprio site**, sem serviço externo e sem porta aberta.

O site (antthonyi.com) passou a guardar contas e personagens num SQLite embutido
(`data/olympus/olympus.db`, `node:sqlite`), com e-mail e nome cifrados
(AES-256-GCM) e senha em scrypt. O jogo não tem acesso a esse arquivo: ele fica
no disco do site, fora do alcance da rede.

## Decisão

1. **Uma porta só.** O servidor de jogo fala com `POST /api/jogo/servidor`.
   Não existe outra rota de escrita, e o arquivo do banco não é servido.
2. **Autenticação por chave de serviço.** O cabeçalho `x-olympus-servidor` traz
   `OLYMPUS_API_KEY`, comparada em tempo constante. Sem ela, 401. A chave vive
   só no `.env` do site e no ambiente do servidor dedicado — nunca no `.ini`,
   nunca no cliente, nunca em log.
3. **Ações**: `entrar` (e-mail + senha do jogador → token de sessão), `heartbeat`,
   `sair`, `perfil`, `salvar`, `criar_personagem`.
4. **Trava otimista.** `salvar` manda a `versao` que o servidor conhece; se o
   banco já está numa versão maior, a resposta é 409 `versao_desatualizada` e o
   servidor de jogo não sobrescreve nada (é assim que dois servidores não se
   atropelam).
5. **Uma sessão por conta.** `entrar` recusa (`ja_conectado`) quando outro
   servidor está com a mesma conta e o heartbeat dele tem menos de 90 s.
6. **O cliente do jogo não fala com a API.** Ele continua mandando só
   `-OlympusToken=<token>`, e o servidor é quem lê e grava.

## Consequências

- O jogo depende do site estar no ar para entrar. Sem `OlympusApiUrl` em
  `Config/DefaultGame.ini`, a persistência fica desligada e PIE/testes rodam como
  antes (modo offline).
- Se o site cair no meio de uma sessão, o autosave falha e registra no log; a
  gravação seguinte tenta de novo. O jogador perde no máximo `AutosaveSeconds`.
- Um banco SQLite só escala num servidor. Com mais de um servidor de jogo
  escrevendo, é preciso migrar para Postgres (a API continua a mesma).
- A API é a fronteira de confiança: todo dado do cliente que chega nela é
  validado (zod), e o personagem é do banco, nunca do cliente.

## Como ligar

1. No site, `.env`: `OLYMPUS_API_KEY` (já gerada) e o banco em `data/olympus/`.
2. No servidor dedicado: `OlympusApiUrl=https://antthonyi.com` em
   `Config/DefaultGame.ini` e `OLYMPUS_API_KEY` no ambiente do processo.
3. O portal entrega ao jogador: `Olympus.exe <servidor> -OlympusToken=<token>`,
   com o token que a API devolveu no `entrar`.
