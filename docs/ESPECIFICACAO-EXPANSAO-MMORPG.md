# Especificação: expansão do mundo do Olympus (recebida em 2026-12-09)

Requisitos enviados pelo usuário no chat, resumidos e organizados. O status de cada item fica em `PLANO-TECNICO.md`.

## Dungeons: falha e invasão
- A dungeon só é concluída quando seus objetivos forem cumpridos.
- Se os jogadores não a fecharem no tempo:
  - o portal entra em estado de falha;
  - criaturas poderosas podem escapar para o mundo aberto.
- Os monstros que escaparam:
  - perseguem os jogadores que encontram na sua área de atuação;
  - continuam ativos até serem derrotados ou resolvidos por uma mecânica própria;
  - representam um perigo real para a região.
- Deve haver categorias de dungeon, cada uma com dificuldade, tempo, criaturas e recompensas próprias.
- Há configurações de frequência, duração, dificuldade e quantidade de criaturas.
- O aparecimento não pode ser excessivo nem pesar no servidor.
- Os itens 1 a 5 desta seção não chegaram no chat; só a partir do item 6.

## História principal e missões
- Uma história completa, não só missões de matar monstros. Ela apresenta o universo, explica os acontecimentos e dá propósito à progressão.
- A campanha principal tem:
  - capítulos com continuidade;
  - personagens importantes e NPCs recorrentes;
  - diálogos de acordo com o contexto;
  - cutscenes que não interrompem o multiplayer sem necessidade;
  - apresentação gradual do universo, das regiões e de seus perigos;
  - apresentação das classes e dos sistemas de combate e progressão;
  - confrontos importantes;
  - missões que desbloqueiam conteúdo.
- **Seleção de classe** no início da campanha, dentro da narrativa e não como um menu solto: escolher, confirmar e aplicar a classe, respeitando a progressão que já existe.
- **Missões secundárias** espalhadas pelo mundo, com:
  - NPCs com histórias próprias e narrativas regionais;
  - investigações, coleta, caça e exploração;
  - locais secretos e eventos especiais.
- Recompensas proporcionais a esforço, dificuldade e tempo, sem prejudicar a economia.

## Classes e progressão (revisar e balancear)
- Pontos a revisar:
  - XP por nível e curva de evolução;
  - atributos por nível;
  - ataque, defesa, vida e recursos;
  - escala das habilidades;
  - especialização das classes;
  - equipamentos;
  - dificuldade de monstros e chefes;
  - recompensas.
- O nível dos monstros acompanha a região: nada desproporcional no início e nenhuma região avançada fácil demais.

## Multiplayer e mundo compartilhado
- Um só mundo para todos, com sincronização de:
  - personagens, monstros e chefes;
  - eventos de dungeon e estado dos portais;
  - objetivos de grupo.
- Recompensas individuais, sem duplicação de itens, com persistência. O servidor tem autoridade sobre combate, drops e recompensas.
- Os monstros são os mesmos para todos, nunca uma cópia por jogador. Vários jogadores na mesma região sem perder estabilidade.

## Drops condicionados à classe
- A primeira frase chegou legível ("Implemente um sistema de drops baseado na classe do jogador"). O resto veio embaralhado no chat.
- Feito em 2026-12-10 com a regra dos "pedidos posteriores" (`OlympusLoot`):
  - monstro comum: material às vezes e, raramente, uma arma que a classe de quem matou pode usar (até Épico);
  - chefe (caverna ou fenda): sempre uma arma de qualquer classe (universal, para trocar), mais materiais, com chance de Lendário ou Divino;
  - todo participante sorteia o próprio saque direto no inventário, no servidor: nada cai no chão, nada é disputado nem duplicado;
  - a Dracma não cai: dinheiro é o `UOlympusMoedasComponent`.
  - Se o pedido original tinha mais regras, falta reenviar.

## Pedidos posteriores (mesmo dia)
- Expansão completa do mundo com assets do Tripo:
  - planícies, relevo, florestas, vegetação variada, minérios;
  - monstros, elites e chefes com modelo próprio;
  - drops por classe (só chefes de caverna e dungeon dão itens universais e comercializáveis);
  - moeda, mineração, crafting e comércio;
  - Coliseu greco-romano de treino;
  - módulos separados e documentados.
- Menu ESC de configurações: áudio, gráficos, resolução, atalhos e controles, salvos entre sessões.
- Câmera de MMORPG profissional: distância, zoom, sensibilidade e suavidade.
- Melhor qualidade visual em ambientes, personagens e monstros.
- Dungeons solo ou em grupo de até 5, com dificuldade que se adapta ao número e ao nível dos jogadores.
- Dungeons instanciadas e geradas proceduralmente (criptas, cavernas, ruínas), com salas, caminhos, eventos e surpresas.
- Prioridade sempre: multiplayer com autoridade do servidor, grupos, instâncias independentes e desempenho.

## Status (2026-12-09)
| Item | Status |
|---|---|
| Fendas aleatórias com tempo, fechar, romper e invasão (ADR-008) | **feito e testado no PIE** |
| Categorias E/D/C/B e configurações do diretor | **feito** |
| Grupo de até 5 com dificuldade adaptativa | **feito**, não testado com 2+ jogadores |
| Chefes com fases (fúria 50%, desespero 20%) | **feito**, não testado em luta |
| Mundo Inferior: locais assombrados, montanhas, Cripta de Hades | **feito** (montanhas são rochas grandes, não Landscape) |
| Normal maps do herói (Tripo) | **corrigido** |
| Inventário: grade quadrada e herói visível | **feito** |
| Dungeon procedural instanciada (ADR-009): planta por semente, 4 ambientes, salas de combate/elite/emboscada/santuário/tesouro/chefe | **feito; testado no PIE** (3 fendas, 3 ambientes); grupo real com 2+ clientes não testado |
| Drops por classe, moeda, mineração, crafting e comércio | pendente |
| História em capítulos (15 principais, 5 capítulos), missão de classe, 10 secundárias, NPCs pelo mapa (ADR-010) | **feito; testado no PIE** (Caronte → Quíron → missão de classe) |
| HUD: vida/mana/XP separados, barra de habilidades própria, rastreador de missões | **feito; visto no PIE** |
| Menu ESC, câmera e qualidade visual | **feito, não visto no PIE**: Configurações ganharam qualidade gráfica (baixa→épica) e distância da câmera, gravadas entre sessões; HUD com paleta neutra, texto com sombra e painel de vidro (barras de vida/mana ainda no desenho antigo) |
| Otimização (2026-12-10) | **feito; testes passam, não medido no PIE**: `UOlympusOtimizacao` limita a distância de desenho de props, instâncias e luzes pelo tamanho (nada removido; HLOD e montanhas ficam); vento desligado além de 80 m; criaturas e NPCs só animam na tela; IA ociosa pensa 4×/s |
| Shaders de vegetação e água (2026-12-10) | **feito, não visto no PIE**: `RefreshShaders` — vento na copa e oclusão de contato na flora (pedras sem vento); água com espuma na margem, Fresnel e especular |
| Fendas: intervalo sorteado | **feito**: próxima tentativa entre 0,5× e 2× o intervalo (antes fixo em 240 s) |
| Viagem entre reinos (B ou menu Esc) | **feito; testes passam, não visto no PIE**: `AOlympusRetorno` — 5 s parado canalizando (círculo mágico, aura, luz dourada e barra no HUD); andar, apanhar ou morrer interrompe; recarga de 30 s; no fim o raio de Zeus leva o herói (Mundo Inferior → Olimpo; no Olimpo, B desce). O Zeus só conta a história a quem ainda não tem missões |
| Clima no Olimpo | **feito**: o servidor cria o `AOlympusClima` se o mapa não tiver; fora do Mundo Inferior só há dia e noite, sempre com tempo limpo |
| Cavernas reformadas (2026-12-10) | **feito; testes passam, mapa reconstruído, não visto no PIE**: 5 câmaras e 6 túneis por caverna, colunas, estalactites, ninhos em todas as câmaras; chefe com crédito compartilhado, força por grupo, moedas, avisos no mapa e renascimento de 8 a 15 min (ADR-014). Saque: ver a linha de drops |
| Drops por classe (2026-12-10) | **feito; teste `Olympus.Loot.Classe` passa, não visto no PIE**: `OlympusLoot`, sorteio individual no servidor, chefes dão armas universais. Comércio entre jogadores ainda não existe |
| Habilidades pela arma (2026-12-10) | **feito; testes passam, não visto no PIE**: casa 1 é o golpe da arma, casas 2–4 o kit da classe; sem arma só socos e nenhuma habilidade (ADR-015) |
| Contas no servidor do jogo (2026-12-10) | **feito; teste `Olympus.Contas.Banco` passa, não visto no PIE**: SQLite no servidor, login obrigatório sem modo offline, herói novo sem itens, conta GM com painel no Esc, botão da montaria (ADR-016) |
| Coliseu | pendente |
| Armas do Tripo: espada do Estige, machado do Tártaro, cajado de Hécate, foice ceifadora (importadas e calibradas por `ImportWeapons`) | **feito; vistas na mão no PIE** |
| Tripo: NPCs, monstros e montarias próprios | montarias feitas (ADR-011); NPCs no Manny/Quinn por pedido; só o Zeus e os monstros usam corpo próprio |
| Balanceamento geral por região | parcial (fendas por nível; criaturas por terra) |
