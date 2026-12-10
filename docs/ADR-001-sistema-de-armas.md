# ADR-001: Sistema de armas replicado

## Decisão
- **Dados por arma.** Cada arma é um `UOlympusWeaponData` em `/Game/Personagem/Armas/Dados/DA_<malha>`.
  - Guarda a malha, a categoria, o socket da mão e o `GripTransform` (posição, rotação e escala relativas ao socket).
  - Também guarda dano, alcance e o conjunto de animações.
- **Animações por categoria.** Cada categoria tem um `UOlympusWeaponAnimSet` (`DA_Anims_Leve`, `DA_Anims_Pesada`, `DA_Anims_Cajado`).
  - Equipar uma arma troca o conjunto de animações.
  - Ataques, defesa e postura tocam como montage dinâmica no `DefaultSlot` do AnimBP, com blend de 0,15 a 0,2 s.
- **`UOlympusWeaponComponent`.** O servidor é a autoridade.
  - `Weapon` e `bBlocking` são replicados.
  - O cliente só envia intenções pelos RPCs `ServerInteract` (F), `ServerAttack` (botão esquerdo) e `ServerSetBlocking` (botão direito).
  - O dano, o combo e a escolha do pedestal são calculados no servidor.
  - O golpe chega aos clientes por um `NetMulticast` não confiável. É só visual: o dano já foi aplicado.
- **`UOlympusWeaponSubsystem`.** No servidor, coloca o componente em todo `ACharacter`.
  - Motivo: o `BP_Heroi` herda de `BP_ThirdPersonCharacter`, não de `AOlympusHeroCharacter`.
- **Pedestal.** É replicado (`bTaken`) e só entrega a arma no servidor.
  - Se o campo `WeaponData` estiver vazio, procura `DA_<WeaponMesh>`. Assim, não é preciso editar os pedestais já colocados no mapa.
- **Sockets padronizados.** `socket_arma_r` e `socket_arma_l` ficam no esqueleto do herói.
  - São calculados pelos ossos da mão: X vai do mindinho para o indicador, Y aponta para os dedos e a origem fica no meio da mão fechada.
- **Calibração automática.** `Olympus.OlympusSetup.SetupWeapons` mede os vértices de cada malha.
  - A ponta mais fina é o cabo. A escala vem do comprimento-alvo da categoria em relação à altura do herói.
  - O ajuste fino é feito com `AdjustWeaponGrip`.
- **Retarget.** `SetupHeroAnimation` cria IK Rigs e retargeters automáticos (UAL2 → herói e Manny → herói).
  - O `ABP_Unarmed` do Manny também passa pelo retarget e é ligado ao `BP_Heroi`, que estava em T-pose.

## Limitações conhecidas
- Não há previsão no cliente: o golpe aparece depois da ida e volta ao servidor.
- A defesa ainda não reduz dano, porque o projeto ainda não tem sistema de vida.
- Armas de duas mãos não têm IK para a mão de apoio.
- A locomoção é a mesma para todas as categorias. Andar e correr por categoria exige linked anim layers no AnimBP (Fase 3).
- O módulo `Olympus` depende de `UnrealEd`/`IKRigEditor`. Builds Game/Server precisam separar um módulo Editor antes do empacotamento.

## Correções no herói (esqueleto vindo do Tripo)
- O esqueleto tem `ParentNode` acima de `root`. O root lock da engine trava só o bone 0, então o retarget deixava o deslocamento do andar em `root`: a malha saía da cápsula (até 6 m) e a câmera não acompanhava. `LockHeroRootMotion` fixa `root` na pose de referência em todas as animações `H_*`. Todas são in-place; quem move é o `CharacterMovement`, autoritativo no servidor.
- `H_ABP_Unarmed` veio do ABP do Manny com `CR_Mannequin_FootIK`. No esqueleto do Tripo esse rig entortava pés e pernas. O nó foi removido do AnimGraph. Se o ABP for recriado do zero pelo `SetupHeroAnimation`, remova o nó de novo. O herói fica sem IK de pé em rampas e escadas até existir um rig de IK feito para esse esqueleto.
- No retarget, os pés (`foot_*`, `ball_*`) ficam fora do auto-align e usam a pose do próprio modelo.
- Os 38 materiais `tripo_part_*_material` são two-sided: a malha tem peças finas (saia, toga, tiras), que mostravam buracos vistas por dentro.
- `Espada_Longa`, `Foice_Conjunto` e `Machado_Grande` eram várias armas num arquivo só. Saíram do mapa e dos dados e ficaram guardadas em `Personagem/Armas/Conjuntos`, pasta que o `SetupWeapons` não lê.

## Mão fechada na arma e pegada por categoria

- **Mão fechada:** `H_ABP_Unarmed` agora herda de `UOlympusHeroAnimInstance` (C++). O proxy dele avalia o AnimGraph normal e, por cima, gira os ossos dos dedos da mão direita (`thumb_/index_/middle_/ring_/pinky_*_r`) para a pose do quadro 0 da animação `Block` do conjunto da arma. A transição leva ~0,17 s. Assim a mão envolve o cabo em idle, locomoção e ataque sem mexer no AnimGraph, que não é editável via MCP. `UOlympusWeaponComponent::OnRep_Weapon` liga e desliga a mão fechada; como roda em todas as máquinas, a pose fica igual no servidor e nos clientes.
- **Centro do cabo:** `OlympusAnalyzeWeapon` não usa mais o centro da caixa da seção. Começa no ponto da seção mais perto da ponta do cabo e anda por mean-shift até a parte mais densa do cabo. Cordas penduradas (`Machado_2`) e lâminas que descem até a altura da mão (`Foice_4`) não puxam mais a pegada para fora. Os casos estão cobertos em `Olympus.Weapons.GripAnalysis`.
- **Armas de haste** (cajado e foice, `bHeadUp`): o eixo é invertido (cabeça para cima) e a haste gira 55° no plano da palma. Com o braço solto, os nós dos dedos ficam na horizontal e a haste sairia deitada. Com o giro, ela cruza a palma na diagonal e a cabeça fica atrás do ombro.
- Se o ABP for recriado, refaça o `set_parent` para `OlympusHeroAnimInstance`.
- **Ajuste manual protegido:** o `SetupWeapons` só cria `socket_arma_r` e `socket_arma_l` se eles ainda não existem. Para recalcular, apague o socket no editor do esqueleto. Nos `DA_<Arma>`, o campo **Ajuste Manual** (`bManualGrip`) liga sozinho quando alguém edita Grip Transform ou Hand Socket no editor ou usa `AdjustWeaponGrip`. Com ele ligado, o `SetupWeapons` mantém o encaixe daquela arma. Desligue o campo para voltar à calibração automática.
