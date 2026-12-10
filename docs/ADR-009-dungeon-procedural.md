# ADR-009: Dungeon procedural instanciada

## Contexto
Cada fenda (ADR-008) levava a uma sala fixa igual. O pedido: dungeons instanciadas, geradas proceduralmente (criptas, cavernas, ruínas), com salas, caminhos, eventos e surpresas, solo ou em grupo de até 5.

## Decisão
- **Semente replicada, geometria local.** `AOlympusDungeon` replica só `Seed`, `ThemeIndex` e `RoomCount` (InitialOnly). Servidor e clientes rodam `FOlympusDungeonLayout::Generate(Seed, RoomCount)` e montam a mesma geometria com malhas instanciadas (ISM). Nada de geometria pela rede.
- **Planta:** grade 5×5, células de 24 m. Árvore aleatória a partir de uma sala na borda e 15% de portas extras (laços). O chefe fica na sala mais distante do início (busca em largura). As outras salas sorteiam entre combate 50, elite 15, emboscada 15, santuário 10 e tesouro 10.
- **Ambiente conforme a terra da fenda:**

  | Terra | Ambiente |
  |---|---|
  | Tártaro | Caverna ou Cripta |
  | Cocito | Gelo |
  | Perséfone | Ruínas |
  | Asfódelos | Cripta ou Ruínas |

  Cada ambiente tem um material de parede (`MI_Dungeon_X`, projeção vertical) e um de piso (`MI_Dungeon_X_Chao`), além de peças de cenário, cor da luz, teto e um lacaio extra.
- **Servidor apenas:**
  - criaturas: Kind 1, sem renascer, força da fenda;
  - eventos:
    - emboscada: 3 lacaios na primeira entrada; contam para fechar a fenda;
    - santuário: cura uma vez por herói;
    - tesouro: 15% do XP do rank, uma vez por herói;
  - saída: leva o herói de volta à fenda.
- **Instâncias independentes:** 3 áreas (`AOlympusRiftRoom`) a 200 m uma da outra, cada uma com o seu NavMeshBoundsVolume. Uma fenda ocupa uma área; ao terminar, a dungeon é destruída.
- **Tamanho:** 5 + 2 × rank + 0..2 salas.
- **Grupo:** até 5 por fenda; a dificuldade adaptativa do ADR-008 segue valendo.

## Consequências
- Custo de rede baixo; custo de CPU pequeno (um ISM por malha).
- `bAlwaysRelevant` na dungeon: com mais de 3 fendas simultâneas, rever.
- O NavMesh dinâmico precisa reconstruir a área quando a dungeon nasce (testado no editor; não testado no executável).
- O teste `Olympus.Rifts.Layout` cobre 300 sementes: conexo, um chefe fora do início, determinístico, variado.

## Revisão (2026-12-09): terreno por chunks e biomas
A versão em salas quadradas ficou repetitiva. O que mudou:
- **Terreno orgânico por chunks.** A planta continua a mesma (grade, BFS, tipos de sala; o teste segue valendo), mas vira relevo: 4×4 chunks de `UProceduralMeshComponent` (48×48 quads de 75 uu, colisão com cozimento assíncrono). As zonas andáveis são pontos com jitter ligados por corredores; fora delas o chão sobe em penhasco (smoothstep de 750 uu), com bordas deformadas por Perlin e poças cavadas. Todo cliente gera o mesmo terreno a partir da semente.
- **7 biomas** (`OlympusDungeonBiomes`), sorteados pelo rank da fenda: Pântano Pútrido, Bosque Assombrado, Deserto de Ossos, Gelo Eterno, Cripta Esquecida, Vale de Magma, Abismo das Trevas. Cada um tem material de terreno, líquido, cristais, altura de penhasco, camadas de vegetação (HISM) e as próprias criaturas: lacaio, extra, elite e chefe (8 criaturas novas, com aura de cor do bioma).
- **Limites conhecidos:** a lava e as poças são só visuais (não dão dano); o navmesh sobre o terreno procedural não foi medido em jogo; o grupo real com 2+ clientes não foi testado.
