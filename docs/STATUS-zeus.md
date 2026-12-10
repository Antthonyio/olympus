# Status: Zeus (pausado em 2026-12-09)

Este arquivo registra onde paramos no Zeus para retomar depois. A decisão de arquitetura está em [ADR-002-zeus-e-inventario.md](ADR-002-zeus-e-inventario.md).

## Feito e verificado no jogo (PIE)
- **Textura:** o material do corpo (`tripo_mat_01a25a89`) é aplicado em tempo de execução (`BodyMaterial` em `OlympusZeus.cpp`). Antes o Zeus aparecia cinza, porque o reimport zerava o material para `WorldGridMaterial`.
- **Andar dentro do Olimpo:** o motivo era o `NavMeshBoundsVolume` de tamanho zero, então a IA nunca achava caminho. Agora:
  - o volume `NavMesh_Olimpo` fica em volta de (1500, 0), com escala 35 × 35 × 15 (cerca de 7000 × 7000 cm);
  - o Zeus nasce no centro do Olimpo (`PlaceZeus(1500, 0, 3500)`), e a casa dele é esse ponto;
  - `WanderRadius` = 2200 cm, então ele não sai da área do templo (o Olimpo vai de X −4272 a 7328 e de Y −3672 a 3672).
  - Verificado: estado "andando", velocidade 150, foto nos degraus do templo.
- **Raio e inventário:** verificados nos testes anteriores (ver ADR-002). Inventário com fundo noturno corrigido (`GetTint(Style)` no painel).

## Em andamento (não verificado)
- **Gestos quando ele fala:**
  - `OlympusSetupTools.cpp` (`SetupZeus`, bloco 3c): retarget das animações do UAL2 `Yes`, `Idle_Rail_Call` e `Idle_FoldArms_Loop` para o esqueleto do Zeus, com prefixo `Z_` (`Z_Yes`, `Z_Idle_Rail_Call`, `Z_Idle_FoldArms_Loop`) e retargeter `RTG_UAL_Zeus`.
  - `OlympusZeus.cpp`: `PlayGesture()` toca um gesto aleatório quando ele fala (só se estiver parado), em modo single node. Depois volta ao `Z_ABP_Unarmed`.
  - **Falta:** o último build compilou com sucesso, mas `SetupZeus` ainda não foi rodado de novo com a malha do UAL2 corrigida. Então os `Z_Yes` etc. podem não existir ainda. Próximo passo: rodar `SetupZeus(1)`, conferir o log `gestos do Zeus: 3 de 3` e testar com `ZeusPIE` (ação "" ou esperar o Zeus falar).

## Pendente
- **Pé torto: corrigido (2026-12-09).** O motivo não era o retarget: o `Z_ABP_Unarmed` foi copiado do ABP do Manny e ainda tinha o nó `ControlRig` (`CR_Mannequin_FootIK`), o mesmo que já entortava o herói. O nó foi removido pelo MCP (Slot → Saída direto), e o AnimBP foi compilado e salvo. Na foto de perfil, os pés ficam retos no chão. Se `SetupZeus` recriar o AnimBP do zero, remova o nó de novo.
- **Textura bugada: corrigida (2026-12-09).** O material `tripo_mat_01a25a89` ligava o `Zeus_roughness` no **Metallic** e deixava o Roughness vazio. Assim o corpo inteiro virava metal, refletia o céu e ficava azul na sombra. Agora:
  - `Zeus_metallic.jpg` (de `SourceArt/Zeus/Zeus_UE.fbm`) foi importado, e o canal R vai para o Metallic;
  - o canal R de `Zeus_roughness` vai para o Roughness;
  - as duas texturas estão sem sRGB e com `TC_Masks`.

  Pele, barba e capa ficaram foscas. A armadura é metal e escurece onde o cenário tem pouca reflexão, o que é uma questão de iluminação do mapa, não do Zeus.
- **Testes automáticos:** os 3 testes (`Olympus.Inventory.Slots`, `Olympus.Weapons.GripAnalysis`, `Olympus.Zeus.Bolt`) passaram antes destas mudanças. Rodar de novo.
- **Limpeza:** `SK_Zeus` e `SK_Zeus_PhysicsAsset` são obsoletos. Os arquivos antigos do Zeus estão em `Saved/Backup_Zeus_Antigo`.

## Mudanças de assinatura (atenção)
- `PlaceZeus(DistanceFromStart, NavHalfSize)` virou `PlaceZeus(CenterX, CenterY, NavHalf)`. Não reusar a chamada antiga.
- O `NavMeshBoundsVolume` não é mais criado por código: o construtor de cubo deixava a caixa sem geometria. Se o volume sumir, criar pela ferramenta de cena (`add_to_scene_from_class`) e rodar `PlaceZeus` de novo.

## Como retomar
1. Abrir o editor (já reaberto com o último build).
2. `SetupZeus(1)` (gera gestos; reimporta a malha, mas o material agora é aplicado em runtime).
3. `PlaceZeus(1500, 0, 3500)`.
4. `StartPIE`, depois `ZeusPIE` para checar andar, falar e gesto.
5. Resolver o pé e rodar os testes automáticos.
