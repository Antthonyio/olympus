# Olympus

MMORPG multiplayer em desenvolvimento na **Unreal Engine 5.8**, com arquitetura
cliente-servidor: o servidor é a autoridade sobre posição, dano, inventário,
economia e progressão; o cliente apenas apresenta e envia intenções.

> **Este repositório é público apenas como vitrine do projeto.**
> O código-fonte, os assets, as configurações e a arte **não estão aqui**.
> O que é versionado: este README, a documentação de arquitetura (`docs/`)
> e o `.gitignore`. Veja [docs/GIT-E-PUBLICACAO.md](docs/GIT-E-PUBLICACAO.md)
> para entender o que fica de fora e por quê.

## O jogo

| | |
|---|---|
| **Nome de trabalho** | Olympus (projeto `Olympus.uproject`) |
| **Engine** | Unreal Engine 5.8 (C++ + Blueprints) |
| **Gênero** | MMORPG com mundo aberto, combate por arma, montarias, criaturas e dungeons |
| **Modo** | Multiplayer autoritativo (servidor dedicado + cliente) |
| **Plataforma alvo** | Windows (Desktop) |
| **Idioma** | Português (Brasil) |

### Pilares do mundo

- **Olimpo** — mapa inicial, templo de Zeus, área de convivência.
- **Mundo dos Biomas** — regiões distintas com clima próprio.
- **Mundo Inferior** — área de risco, com dungeons procedurais.
- **Fendas dinâmicas** — eventos que abrem e fecham no mundo.
- **Zeus** — NPC vivo: anda, fala, gesticula e tem inventário próprio.
- **Herói** — criação de personagem, classes, aparência e progressão.

## Documentação

A pasta [`docs/`](docs/) guarda as decisões de arquitetura (ADRs) e o plano
técnico. É a parte mais interessante do repositório — mostra como o jogo foi
pensado, mesmo sem o código.

| Documento | Assunto |
|---|---|
| [ESPECIFICACAO-EXPANSAO-MMORPG.md](docs/ESPECIFICACAO-EXPANSAO-MMORPG.md) | Visão geral da expansão MMORPG |
| [PLANO-TECNICO.md](docs/PLANO-TECNICO.md) | Plano técnico e fases |
| [ADR-001-sistema-de-armas.md](docs/ADR-001-sistema-de-armas.md) | Sistema de armas |
| [ADR-002-zeus-e-inventario.md](docs/ADR-002-zeus-e-inventario.md) | Zeus e inventário |
| [ADR-003-contas-e-persistencia.md](docs/ADR-003-contas-e-persistencia.md) | Contas e persistência |
| [ADR-004-banco-proprio-do-site.md](docs/ADR-004-banco-proprio-do-site.md) | Banco próprio do site |
| [ADR-004-multiplayer-local.md](docs/ADR-004-multiplayer-local.md) | Multiplayer local |
| [ADR-005-classes-e-combate.md](docs/ADR-005-classes-e-combate.md) | Classes e combate |
| [ADR-006-criaturas-e-ia.md](docs/ADR-006-criaturas-e-ia.md) | Criaturas e IA |
| [ADR-007-mundo-inferior.md](docs/ADR-007-mundo-inferior.md) | Mundo inferior |
| [ADR-008-fendas-dinamicas.md](docs/ADR-008-fendas-dinamicas.md) | Fendas dinâmicas |
| [ADR-009-dungeon-procedural.md](docs/ADR-009-dungeon-procedural.md) | Dungeon procedural |
| [ADR-010-missoes-npcs-hud.md](docs/ADR-010-missoes-npcs-hud.md) | Missões, NPCs e HUD |
| [ADR-011-montarias.md](docs/ADR-011-montarias.md) | Montarias |
| [ADR-012-tela-de-login.md](docs/ADR-012-tela-de-login.md) | Tela de login |
| [ADR-013-criacao-de-personagem.md](docs/ADR-013-criacao-de-personagem.md) | Criação de personagem |
| [ADR-014-mundo-dos-biomas.md](docs/ADR-014-mundo-dos-biomas.md) | Mundo dos biomas |
| [ADR-015-habilidades-por-arma.md](docs/ADR-015-habilidades-por-arma.md) | Habilidades por arma |
| [ADR-016-contas-no-servidor-do-jogo.md](docs/ADR-016-contas-no-servidor-do-jogo.md) | Contas no servidor do jogo |
| [HUD.md](docs/HUD.md) | HUD |
| [GIT-E-PUBLICACAO.md](docs/GIT-E-PUBLICACAO.md) | O que é e o que não é versionado |

## Estado do desenvolvimento

Projeto em desenvolvimento ativo, em fase de protótipo jogável: mundo inicial,
herói com classes e combate por arma, Zeus como NPC, contas com login,
inventário e multiplayer local funcionando em testes internos.

## Contato

Repositório mantido por **Antthonyio** — [github.com/Antthonyio](https://github.com/Antthonyio).

© Todos os direitos reservados. O conteúdo deste repositório (textos e
documentação) não pode ser redistribuído sem autorização.
