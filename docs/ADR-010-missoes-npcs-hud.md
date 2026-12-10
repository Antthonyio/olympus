# ADR-010: Missões, NPCs e HUD separado

## Contexto
Pedido: história principal, missões secundárias, NPCs pelo mapa, missão inicial da classe, vida e mana em HUD separado (estilo servidores de RP) e barra de habilidades separada.

## Decisão
- **Missões em tabela C++** (`OlympusQuests.cpp`): 15 principais em 5 capítulos (A Queda, Os Esquecidos, As Fendas, Tártaro, Gelo e Coroa) e 10 secundárias. Objetivos: falar com NPC, derrotar N criaturas, chegar a um lugar (raio de 30 m) e fechar fendas. A m03, "Provação do {classe}", é a missão de classe: o texto usa o nome da classe do jogador.
- **Autoridade no servidor.** `UOlympusQuestLog` fica no PlayerController, é criado no `PossessedBy` do herói e replica só para o dono (`COND_OwnerOnly`). O progresso só avança em ganchos do servidor: `AOlympusCreature::Die` (crédito para quem matou), `AOlympusRift::Clear` (cada participante), `AOlympusNpc::OnTalk`, e um tick de 1 s para os lugares. A recompensa é XP pelo `GrantXp`, uma única vez (`bDone`).
- **NPCs** (`AOlympusNpc`): colocados no mapa pelo `BuildMundoInferior`. São Caronte, Hécate e Quíron no hub, uma sentinela por terra e moradores nas 3 vilas assombradas. A conversa dá prioridade, nesta ordem, à missão ativa, depois à secundária daquele NPC (liberada após a m03) e por fim à fala comum.
- **Gravação:** `missoes` vai em `equipamento` no snapshot da conta (`shortcut:`, ganha coluna própria quando a API crescer). O `Load` descarta id desconhecido e limita a contagem.
- **HUD:** vida, mana e XP no canto inferior esquerdo, cada uma com ícone e número; as 4 habilidades numa barra própria no centro de baixo; missões em andamento no canto superior direito. Tudo no tema marfim e dourado.

## Testes
`Olympus.Quests.Table` confere: ids únicos, criaturas-alvo existentes, NPC e lugar definidos, XP limitado, e a gravação ida e volta com lixo descartado. No PIE, Caronte → Quíron concluíram, o herói subiu de nível e a missão de classe começou.

## Pendente
O crédito de morte vai só para quem deu o último golpe (o grupo não divide). Não há janela de diálogo: as falas saem na faixa de aviso.
