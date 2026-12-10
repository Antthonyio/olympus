# ADR-011: Montarias

## Contexto
Pedido: montarias diferentes e bonitas, nada genérico, com a melhor qualidade possível, feitas no Tripo.

## Decisão
- **4 montarias, uma por terra.** Cada uma é liberada por nível:

  | Montaria | Terra | Nível | Velocidade |
  |---|---|---|---|
  | Corcel do Estige | hub, Estige | 1 | ×1,8 |
  | Cervo Lunar de Perséfone | Perséfone | 5 | ×1,9 |
  | Lobo Glacial de Cocito | Cocito | 10 | ×2,0 |
  | Leão de Magma do Tártaro | Tártaro | 15 | ×2,1 |

- **Qualidade:** Tripo HD v3.5 com PBR e textura 4K ("detailed"), limite de 80 mil faces. O rig é de quadrúpede, também do Tripo, e a animação "walk" do Tripo é aplicada sobre esse rig.
- **Servidor decide.** `UOlympusMountComponent` fica no herói. O cliente só pede (G monta e desmonta, H troca). O servidor confere se o herói está vivo, no chão e com nível suficiente, e replica `bMounted` e `Index`. Cada máquina monta o visual no `OnRep`, e o servidor dedicado não carrega a malha. Dano ou morte derrubam da montaria.
- **Velocidade:** `Apply()` multiplica o `MaxWalkSpeed` do herói pela velocidade da montaria. Roda no servidor e no cliente dono, então o servidor não corrige o movimento.
- **Onde vive:** o herói do jogo é o `BP_Heroi`, que não herda de `AOlympusHeroCharacter`. Por isso o componente (`OlympusMount`) é adicionado pelo `UOlympusWeaponSubsystem`, junto da arma, da mochila e do GAS. As teclas G e H são lidas no `TickComponent`, como a arma lê o F.
- **Subir e descer:** em 0,5 s o herói faz um arco de pulo (`H_MM_Jump` ao subir, `H_MM_Land` ao descer) até a altura da sela, e a montaria cresce do chão ou encolhe até sumir. É só visual: cada máquina anima a partir do `bMounted` replicado.
- **Calibragem:** o cervo e o leão vieram do Tripo deitados no eixo X e giram 90°. O cervo é maior (escala 3,0, sela 50). Cada montaria foi conferida em captura no PIE.
- **Importação:** `SetupMount(Id)` (editor) importa `SourceArt/Montarias/<Id>.fbx` com esqueleto e passo para `/Game/Montarias/<Id>/<Id>` e `<Id>_Passo`. Escala, rotação e altura da sela ficam na tabela em `OlympusMount.cpp`.

## Limites conhecidos
- **shortcut:** não há animação de cavaleiro. O herói fica na pose parada sobre a sela. Próximo passo: gerar no Tripo uma animação "montado" no rig do herói.
- Só há o passo: parada, a montaria congela no meio do passo; correndo, o passo acelera. O Tripo só tem a predefinição "walk" para quadrúpedes.
- A montaria escolhida não é gravada na conta; volta ao Corcel no login.
