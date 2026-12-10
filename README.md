# Olympus

MMORPG multiplayer em desenvolvimento na **Unreal Engine 5.8**, com arquitetura
cliente-servidor: o servidor é a autoridade sobre posição, dano, inventário,
economia e progressão; o cliente apenas apresenta e envia intenções.

> **Este repositório é público apenas como vitrine do projeto.**
> O código-fonte, os assets, as configurações, a arte e a documentação de
> arquitetura **não estão aqui**. O que é versionado: este README e o
> `.gitignore`. A documentação técnica (ADRs, especificação, plano técnico)
> fica em um repositório **privado** separado.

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

As decisões de arquitetura (ADRs), a especificação da expansão MMORPG e o plano
técnico existem e evoluem junto com o jogo, mas ficam em um repositório
**privado** — elas revelam os sistemas internos, e o projeto ainda está em
desenvolvimento fechado.

Se você tem interesse no projeto (parceria, publisher, imprensa ou
oportunidade de trabalho), fale comigo pelo contato abaixo.

## Estado do desenvolvimento

Projeto em desenvolvimento ativo, em fase de protótipo jogável: mundo inicial,
herói com classes e combate por arma, Zeus como NPC, contas com login,
inventário e multiplayer local funcionando em testes internos.

## Contato

Repositório mantido por **Antthonyio** — [github.com/Antthonyio](https://github.com/Antthonyio).

© Todos os direitos reservados. O conteúdo deste repositório (textos e
documentação) não pode ser redistribuído sem autorização.
