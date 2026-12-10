# ADR-007: Mundo Inferior e a descida pelo raio do Zeus

**Status:** aceito (Etapa 5 parte 1 e Etapa 9 parte 1)

## Contexto
O jogador nasce no Olimpo. O Zeus conta a história, lança um raio e o jogador desperta no Mundo
Inferior, um mundo de fantasia com estações, biomas, lugares assombrados, chefes e monstros (todos
humanoides). O plano técnico prevê um processo de servidor por mapa, e a viagem entre mundos é um
`ClientTravel` para outro servidor, com o progresso salvo antes.

## Decisão
1. **Um mapa próprio:** `/Game/Maps/Lvl_MundoInferior`, montado pela ferramenta de editor
   `UOlympusSetupTools::BuildMundoInferior` (`Source/Olympus/OlympusMundoInferiorTool.cpp`). A ferramenta
   pode ser rodada de novo: apaga tudo o que tem a tag `MundoInferior` e refaz. O mapa tem 840 m de lado:
   - **Portões de Hades** (centro): praça, 8 pilares, PlayerStart "Despertar".
   - **Quatro terras, uma por estação:**

     | Terra | Estação | Monstros |
     |---|---|---|
     | Bosque de Perséfone | Primavera | Sombra Errante |
     | Campos de Asfódelos | Outono | Sombra Errante e Carniçal do Estige |
     | Tártaro | Verão infernal, com fendas de lava | Colosso do Tártaro (chefe no centro) e Carniçal |
     | Cocito | Inverno, com blocos de gelo | Carniçal e Sombra |

   - **Céu do submundo:** sem atmosfera, luar fraco (3,5 lux), neblina roxa e luzes pontuais na cor de
     cada terra. A exposição é fixa, igual à do projeto.
   - **NavMesh:** a caixa sai da fábrica de volumes do editor. Criada à mão, ela fica sem geometria e a IA
     não anda.
2. **Ninhos de criaturas:** `AOlympusCreatureSpawner` (CreatureId, Count, Radius). Só o servidor cria as
   criaturas, no chão, sempre nos mesmos lugares (semente fixa). Cada criatura renasce sozinha.
3. **Corpos próprios do Tripo:** Sombra, Carniçal e Colosso foram gerados, riggados (esqueleto
   "unreal"), limpos no Blender e importados com `SetupCreature`. O IK de pé do ABP traduzido é removido,
   porque deixava os pés tortos. Script: `SourceArt/Criaturas/preparar_criatura.ps1`.
4. **História do Zeus:** o humor `EZeusMood::Story` tem 7 falas, em ordem. Quando um jogador chega perto,
   o Zeus saúda, conta a história (5,5 s por fala), lança o raio no jogador, a tela fica branca (o
   desmaio) e `OlympusSendToMap(PC, "Lvl_MundoInferior")` leva o jogador.
5. **Viagem e persistência:** antes de viajar, o personagem é gravado com `local = {map: "Lvl_MundoInferior"}`,
   sem coordenadas, e no destino nasce no PlayerStart. No login, se o mapa gravado for outro e existir
   `Servidor_<Mapa>=host:porta` em `[Olympus.Backend]`, o servidor manda o jogador para lá. Sem esse
   endereço (PIE, offline), o próprio cliente carrega o mapa.

## Consequências e o que falta
- **Produção:** é preciso subir um servidor dedicado por mapa e preencher `Servidor_Lvl_MundoInferior`.
  Há uma janela entre o `sair` do servidor antigo e o `perfil` do novo. Se a API ainda vir a sessão
  presa, ela recusa com `ja_conectado`. Ainda não foi testado com dois servidores reais.
- **Ainda não feito:**
  - World Partition e HLOD (o mapa ainda é um nível único).
  - Chão modelado (hoje são placas planas, não Landscape).
  - Vegetação por PCG.
  - Masmorras, chefes com fases e a cutscene do raio no Sequencer (hoje são o raio do Zeus e um fade).
  - O despertar com animação no Mundo Inferior.
- **Empacotar:** `Lvl_MundoInferior` precisa entrar na lista de mapas do cook, e `/Game/Criaturas` e
  `/Game/MundoInferior` nos diretórios sempre cozidos, porque esses assets são carregados por caminho, em
  tempo de execução.
- **Comandos de teste:**
  - `olympus.Ir x y [z]` leva o herói a um ponto.
  - `olympus.Criaturas` mostra o estado das criaturas.
  - `olympus.Criatura <id>` cria uma criatura perto do herói.

## Executável empacotado (2026-12-09)
- As ferramentas do editor (MCP, importação, geração do Mundo Inferior, retarget) foram para o módulo `Source/OlympusEditor` (tipo Editor). O módulo `Olympus` não depende mais de UnrealEd e compila no alvo Game.
- O include de `OlympusClasses.h` no módulo de editor usa caminho relativo, porque o UHT gera um `OlympusClasses.h` com o mesmo nome.
- Em `DefaultGame.ini`, as pastas carregadas por caminho em C++ entram em `DirectoriesToAlwaysCook`.
- Comando: `RunUAT BuildCookRun -project=... -platform=Win64 -clientconfig=Development -build -cook -stage -pak -iostore -archive -archivedirectory=..\Olympus_Build`.
