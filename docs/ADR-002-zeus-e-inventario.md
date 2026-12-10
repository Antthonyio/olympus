# ADR-002: Zeus (NPC com IA), raio e inventário "Céu do Olimpo"

Data: 2026-12-09. Estado: aceito.

## Contexto
O pedido foi um Zeus controlado 100% por IA, andando pelo Olimpo (`Lvl_GenshinWorld`), com a personalidade do deus, e um inventário com estética fora do comum.

As escolhas do usuário foram:
- modelo gerado na Tripo;
- casas de inventário iguais;
- estética "céu de constelações";
- IA de jogo, sem LLM.

## Decisões

### Zeus
- `AOlympusZeusCharacter` e `AOlympusZeusAIController` ficam em `Source/Olympus/OlympusZeus.*`.
- A IA é uma máquina de estados simples que roda só no servidor. Os estados são: contemplar, passear pelo NavMesh, cumprimentar o herói e lançar raio.
- As falas e o raio chegam aos clientes por propriedade replicada e multicast.
- O raio é desenhado só no cliente. O servidor envia apenas o ponto do impacto e uma semente aleatória (`MulticastStrike`). Assim, todos os jogadores veem o mesmo raio sem gastar rede. Servidores dedicados não desenham nada.
- Como o raio é feito:
  - um raio fractal (deslocamento do ponto médio) com galhos;
  - um "líder" desce em 0,12 s;
  - depois vêm o golpe de retorno e 2 repiques, em 0,8 s no total;
  - 64 cilindros reaproveitados usam o material aditivo `M_Raio`;
  - há uma luz pontual e o impacto Niagara da Vefects.
- A matemática do raio é testada em `Olympus.Zeus.Bolt`.
- A malha, o AnimBP, o material e o efeito do Zeus são referências fracas (`TSoftObjectPtr`). Isso evita `ConstructorHelpers` e permite trocar os assets sem mexer no código.

### Pipeline do modelo do Tripo (lições aprendidas)
1. **Nunca importe outro rig no esqueleto do herói.** O motor recria a árvore de ossos, o herói fica incompatível e cai em pose T.
   - O Zeus tem esqueleto próprio, `SKM_Zeus_Skeleton`.
   - `SetupZeus` restaura o esqueleto do herói se encontrar o problema.
2. O FBX do Tripo tem dois problemas:
   - vem em metros, com o osso `root` ampliado 100x;
   - olha para +X, enquanto o Manny e o herói olham para +Y.

   Nesse estado, o retarget deitava o Zeus no ar e a escala sumia com ele no jogo. Por isso:
   - `SourceArt/Zeus/clean_zeus.py` (Blender, sem janela) gira o modelo e grava `Zeus_UE.fbx` em cm, sem escala em nenhum osso;
   - o original `Zeus.fbx` fica intocado.

   Para repetir:
   `blender --background --factory-startup --python SourceArt/Zeus/clean_zeus.py -- SourceArt/Zeus/Zeus.fbx SourceArt/Zeus/Zeus_UE.fbx`
3. As animações vêm do AnimBP de locomoção do Manny, traduzidas por IK Retarget (`RTG_Manny_Zeus`) para `Personagem/Zeus/Animacoes/Z_*`.
4. A malha do Zeus fica girada 270° no personagem, igual ao herói.

### Inventário
- Fica em `UOlympusInventoryComponent`, replicado, com casas iguais. As intenções do cliente usam RPCs `Server` validados.
- Os itens são `UOlympusItemData` em `Personagem/Itens`: armas e relíquias com glifos gregos e raridades.
- A tela é um widget Slate desenhado à mão (`SOlympusInventoryWidget`). Mostra um céu noturno com nebulosas e estrelas piscando, e cada item é uma estrela colorida pela raridade, ligada às outras como uma constelação.
- **Tela cheia (2026-12-09):** o céu ocupa a tela inteira, sem painel nem moldura. À esquerda aparece o herói em 3D, ao vivo: uma `USceneCaptureComponent2D` presa à cápsula filma só o herói (`PRM_UseShowOnlyList`, `SCS_SceneColorHDR`), e o widget desenha a imagem com `ESlateDrawEffect::InvertAlpha`, então ele sai recortado sobre o céu. A captura existe só com o inventário aberto e só no dono. À direita fica a grade. Se o herói sair claro ou escuro demais, ajuste `olympus.InventoryPreviewExposure` (EV); o valor vale na próxima vez que o inventário abrir.
- Observação técnica: `FSlateDrawElement::MakeBox` não aplica a cor do pincel sozinho. É preciso passar `Brush.GetTint(Style)`, senão o painel sai branco.
- O teste fica em `Olympus.Inventory.Slots`.

## Referências consultadas
Massively Overpowered, Abratabia (inventory UI), Out of Games, StraySpark, PC Gamer, GamesRadar e Punished Backlog (Zeus em Hades II).

## Fora do escopo por enquanto
- efeitos de consumíveis;
- largar itens no chão;
- conversa com o Zeus via LLM.

## Riscos
- O impacto Niagara da Vefects tem um emissor de "impact frame" estilizado e pode destoar do realismo.
- O `ball_*` do rig do Tripo fica em outro ponto do pé, por isso os pés ficam na pose do modelo durante o retarget e podem parecer duros ao andar.
- `SK_Zeus` e `SK_Zeus_PhysicsAsset` são da primeira importação e estão obsoletos. As versões antigas descartadas estão em `Saved/Backup_Zeus_Antigo`.
