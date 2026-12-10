# ADR-008: Fendas dinâmicas (dungeons com tempo, falha e invasão)

Data: 2026-12-09. Status: implementado, aguardando teste no PIE e no executável.

## Contexto
O usuário quer dungeons que surgem aleatoriamente pelo Mundo Inferior, no estilo dos portais de Solo Leveling:
- elas têm tempo limite e só fecham quando os objetivos são cumpridos;
- se o tempo acaba, criaturas fortes escapam para o mundo e caçam jogadores até serem mortas;
- cada categoria tem dificuldade, tempo, criaturas e recompensas próprias;
- frequência, duração, dificuldade e quantidade são configuráveis, sem pesar no servidor.

## Decisão
O módulo fica em `Source/Olympus/OlympusDungeon.h/.cpp` e tem três classes, todas com o servidor como autoridade.
- **`AOlympusRiftDirector`**: um por mapa, colocado pelo construtor do Mundo Inferior.
  - A cada `SpawnIntervalSeconds`, abre uma fenda se houver menos de `MaxOpenRifts` abertas e alguma sala livre.
  - Configurações editáveis no ator: `TimeScale` (duração), `DifficultyScale` (vida e ataque), `CreatureCountScale` (quantidade) e `MaxInvaders` (teto de invasores vivos no mapa).
- **`AOlympusRiftRoom`**: marca uma sala fechada fora do mapa. São 3 salas, uma fenda por sala.
  - O número de salas é o teto físico de fendas simultâneas, o que limita o custo no servidor.
- **`AOlympusRift`**: o portal no mundo, replicado. Os clientes recebem `RankIndex`, `State` e `EndTime`, este no relógio do servidor via GameState. Cada cliente mostra a contagem regressiva sozinho, sem tráfego por segundo.
  - Ao abrir, cria lacaios e o chefe na sala com `Kind=1` (não renascem). A vida e o ataque são multiplicados por `Power`.
  - Quem entra é teleportado pelo servidor e registrado como participante.
  - **Fechar** acontece quando todas as criaturas de dentro morrem. Cada participante ganha o XP da categoria uma única vez, todos são levados para fora e a sala é liberada.
  - **Romper** acontece quando o tempo acaba. As criaturas de dentro somem e os invasores (`Kind=2`) saem no lugar da fenda, até o teto de invasores. Quem está a menos de 150 m é avisado.
- **Invasores** (`AOlympusCreature::bInvader`):
  - enxergam 2,5× mais longe;
  - perseguem até 5× o limite normal de distância de casa;
  - não renascem e continuam no mundo até alguém matá-los.

As 4 categorias ficam em `GRanks`, dentro de `OlympusDungeon.cpp`:

| Rank | Nível recomendado | Tempo | Lacaios | Chefe | XP por participante | Onde surge |
|---|---|---|---|---|---|---|
| E | 1 | 5 min | sombras | Carniçal | 90 | Perséfone e Asfódelos |
| D | 4 | 7 min | carniçais | Colosso | 550 | Asfódelos e Cocito |
| C | 8 | 10 min | carniçais | Rei da Cripta | 1700 | Tártaro e Cocito |
| B | 12 | 12 min | colossos | Rei da Cripta (Power 1,6) | 3200 | Tártaro |

- O XP de cada categoria é no máximo um nível inteiro no nível recomendado, para não desequilibrar a progressão. O teste `Olympus.Rifts.Ranks` garante isso.

Os chefes têm fases: na faixa de 50% da vida entram em fúria (chamam 2 carniçais e batem 1,3× mais forte e mais rápido); na faixa de 20%, em desespero (pisão em área a cada 6 s, raio de 5,5 m).

## Consequências e limites
- Os monstros são os mesmos para todos os jogadores, nunca cópias por jogador. A fenda é um ator só, replicado.
- Por enquanto a fenda não dá itens. Isso depende do sistema de drops por classe, que é a próxima etapa.
- shortcut: a sala é a mesma caixa para toda categoria; trocar por salas temáticas, geradas pelo Tripo, por categoria.
- O comando `olympus.Fenda [0-3] | lista | romper` serve para testar no PIE e no servidor.
