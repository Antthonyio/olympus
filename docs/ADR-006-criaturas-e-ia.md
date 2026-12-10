# ADR-006: Criaturas e IA (Etapa 4, parte 2)

Data: 2026-12-09. Estado: aceito, verificado no PIE.

## Contexto
- A Etapa 4 tinha combate entre heróis (ADR-005), mas nenhum inimigo.
- Decisão do usuário: o Mundo Inferior terá estações, biomas, locais sombrios e assombrados, chefes e monstros, e **todo monstro é humanoide**.

## Decisão
- **Criaturas como dados** (`OlympusCreature.h/.cpp`, `FOlympusCreatureDef`): nível, vida, ataque, defesa, velocidades, escala, cor, malha, visão, alcance, recarga, limite de perseguição (*leash*) e tempo de renascimento. Os testes conferem a tabela sozinha.
- **`AOlympusCreature`** (ACharacter), com autoridade só do servidor:
  - vida e morte replicadas;
  - dano pelo caminho normal: o herói chama `OlympusDealDamage`, que cai no `TakeDamage` da criatura com a defesa dela; crítico, fúria e roubo de vida do herói também valem contra criaturas;
  - XP de `OlympusKillXp(nível)` para quem mata;
  - golpe com acerto no meio da animação: dá para esquivar saindo do alcance;
  - ao morrer, toca a animação de morte; depois de `RespawnSeconds` renasce em casa como ator novo.
- **`AOlympusCreatureAI`**: `AIPerception` com visão, mais uma máquina de estados em C++ (parada → vagando → perseguindo → voltando).
  - Volta para casa quando o alvo morre, foge para longe ou ela passa do *leash*.
  - Enquanto volta, não leva dano (*evade*, padrão de MMO contra puxar e bater de longe) e, ao chegar, recupera a vida cheia.
  - Sem caminho na NavMesh, anda em linha reta. Presa por 20 s, volta direto para casa.
- **Corpo:** humanoide no esqueleto do Manny (mesmas animações de ataque e morte). Hoje é o manequim tingido; na Etapa 6 cada criatura ganha modelo próprio do Tripo, humanoide e riggado.
- **As habilidades acertam qualquer peão hostil:** antes só acertavam quem tinha o GAS de herói. Cura e fortalecimento continuam só em heróis aliados.
- **Criaturas não recebem arma, mochila nem classe de herói** (`UOlympusWeaponSubsystem::EnsureComponent`).

## Alternativas
- **Behavior Tree ou StateTree.** Adiado: para 4 estados, a máquina em C++ é menor e testável sem assets. Fica marcado com `shortcut:` no código. Trocar quando houver chefes com fases (Etapa 6).
- **GAS nas criaturas.** Rejeitado por agora: o ASC do herói é ligado à tabela de classes e ao HUD. As criaturas usam vida simples replicada. Rever se criaturas ganharem habilidades com efeitos (veneno, atordoar).

## Verificado no PIE (2026-12-09)
1. Três criaturas (sombra, carniçal, colosso) viram o herói e perseguiram, inclusive fora da NavMesh.
2. Atacaram, o herói caiu (220 → 0), elas voltaram para casa e o herói renasceu.
3. Herói com espada e Golpe Titânico matou a sombra em menos de 4 s e ganhou 25 de XP.
4. A sombra renasceu em 20 s e voltou a perseguir.
5. Testes automáticos: 8 de 8, incluindo `Olympus.Creatures.Table`.

## Como testar
- No PIE, pelo MCP: `ConsolePIE("olympus.Criatura <id> [qtd] [dist]")` e `ConsolePIE("olympus.Criaturas")`.
- Ids: `sombra_errante`, `carnical_estige`, `colosso_tartaro`.

## Falta
- **Corpos próprios** (Tripo).
- **Spawners por bioma** no mapa do Mundo Inferior (Etapa 5). Hoje as criaturas são criadas por comando, para teste.
- **Chefes com fases.**
- **Teste em servidor dedicado com 2 clientes:** o código é de servidor, mas este teste foi feito só no PIE.
- **Ameaça por dano:** hoje a criatura persegue o primeiro herói que vê ou que bate nela.
