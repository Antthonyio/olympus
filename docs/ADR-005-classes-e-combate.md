# ADR-005: Classes, atributos e combate com GAS (Etapas 3 e 4, parte 1)

Data: 2026-12-09. Estado: aceito e testado (servidor dedicado + clientes reais + Supabase local).

## Decisões
- **GAS (Gameplay Ability System)** passa a ser a base. Era a recomendação do PLANO-TECNICO, e o usuário mandou seguir o projeto.
  - Por enquanto o `UOlympusAbilitySystemComponent` fica **no herói**, injetado pelo servidor como a arma e o inventário (`UOlympusWeaponSubsystem`). Ele só passa para o `PlayerState` quando a troca de pawn existir de verdade. Hoje morrer não troca o pawn, porque o herói renasce no mesmo pawn.
  - Atributos (`UOlympusAttributeSet`): Vida, VidaMáx, Mana, ManaMáx, Ataque, Defesa. São replicados.
  - Recarga, custo e "Fortalecer" são GameplayEffects em C++ (`UOlympusCooldownEffect`, `UOlympusCostEffect`, `UOlympusBuffEffect`) com SetByCaller. Não existe asset de efeito para manter.
- **As 16 classes são dados em C++** (`OlympusClasses.cpp`). Cada classe tem:
  - raridade;
  - armas permitidas;
  - atributos base e crescimento por nível;
  - uma passiva;
  - 4 habilidades: 3 + uma suprema na tecla 4.

  A tabela não depende do GAS. O teste confere: 16 classes (6/6/3/1), ids únicos, animações e efeitos existentes no disco, e as 6 classes iniciais iguais às de `olympus_starter_classes()` no SQL.
- **Tipos de habilidade:** Golpe, Explosão, Disparo, Cura, Investida e Fortalecer. Cada classe combina tipos e valores diferentes. As passivas mudam o jeito de jogar:
  - Fúria do Berserker: mais dano com menos vida;
  - Colheita do Ceifador: dreno de vida e execução abaixo de 30% de vida;
  - Golpe Fatal do Assassino: crítico;
  - Muralha do Guardião: dano recebido -20%;
  - Graça de Asclépio do Curandeiro: cura +30%;
  - e outras.
- **Autoridade do servidor:**
  - As habilidades são `ServerOnly`: o cliente só pede (teclas 1-4 ou `olympus.Habilidade N`). O servidor confere morte, mana e recarga, aplica o efeito e manda animação e partículas por multicast.
  - Classe, nível e XP vêm do banco (`characters.class/level/experience`). O cliente nunca envia esses valores. O XP vem só de abates calculados no servidor e é salvo no autosave.
  - Equipar arma confere a classe (`AllowsWeapon`) e o nível (`UOlympusWeaponData::RequiredLevel`, novo, padrão 1), tanto no pedestal quanto ao restaurar o save.
- **Dano** (`OlympusDealDamage`): todo dano passa aqui, das armas e das habilidades.
  - Do lado de quem ataca: crítico, fúria e execução.
  - Do lado de quem recebe: defesa (`dano × 100 / (100 + defesa)`), passiva, e 70% de redução se estiver defendendo com arma.
  - Atores sem GAS continuam recebendo `TakeDamage`, como antes.
- **Morte:** o herói cai, perde movimento e renasce em 6 s no PlayerStart, com vida e mana cheias. A regeneração é de 2%/s de mana (vezes a passiva) e 1%/s de vida depois de 5 s sem levar dano.
- **PvE por padrão.** Jogador não fere jogador, a não ser com `olympus.PvP 1` no servidor (`Tools/local.ps1 servidor -PvP`), usado para testar ou para arenas futuras.
- **HUD** (`SOlympusHud`, Slate em OnPaint, sem assets): classe e nível, vida, mana, XP e as 4 habilidades com recarga e falta de mana.

## Verificação
- Compila sem avisos. 6/6 testes de automação passam, incluindo `Olympus.Classes.Table` e `Olympus.Classes.Progression`, que cobre a curva de XP, a subida de nível, o nível máximo, o XP negativo e a defesa.
- No servidor dedicado, com Heracles (guerreiro, nível 30 de teste) e Atalanta (arqueira, nível 1):
  - classe e nível carregados do banco;
  - a Fúria de Ares derrubou Atalanta;
  - a recarga apareceu no HUD, e a tecla 4 apertada de novo foi recusada pelo servidor;
  - XP do abate (25) salvo no banco;
  - a Investida deslocou o herói e mostrou o efeito.

## Ainda não feito (honesto)
- **Inimigos:** ainda não existem criaturas. Fora do PvP de teste, as habilidades de dano não têm em quem acertar. Isso chega com a IA da Etapa 4 (parte 2) e os biomas da Etapa 6.
- **Armas novas:** arcos, lanças, adagas, grimórios e escudos não têm modelo nem animação no projeto. Cada classe usa as categorias existentes mais próximas (`shortcut:` em `OlympusClasses.cpp`).
- **Mecânicas próprias** (precisam de IA e criaturas): invocações (Invocador), clones (Soberano das Sombras) e extração, coleção e invocação de almas (Monarca, Etapa 8). Por enquanto essas classes usam habilidades dos 6 tipos.
- **Ainda faltam:** árvores de habilidades, especializações, sons das habilidades e previsão no cliente. As habilidades esperam o ping, e a Investida é corrigida pelo servidor (`shortcut:` no código).
- **Classe épica, lendária ou Monarca:** ainda não há como obter. Depende da decisão em aberto 1 do PLANO-TECNICO. O servidor já aceita qualquer classe da tabela que esteja no banco.
- **Não testados no jogo:** a recusa de arma incompatível no pedestal (só a regra é testada) e a subida de nível com recálculo de atributos (só a matemática é testada).
