# ADR-016: Contas no servidor do jogo

## Contexto
As contas ficavam no site (ADR-004-banco-proprio-do-site). O pedido foi claro: o banco e o sistema de contas são do próprio jogo. Além disso, o jogo é um MMORPG e não pode funcionar offline nem sem conta. Também foi pedido que nenhum jogador novo comece com itens, que exista uma conta de mestre do jogo (GM) com acesso a tudo e que haja um botão para chamar a montaria.

## Decisão
- **Banco do jogo.** O `OlympusContas` guarda tudo num SQLite (plugin SQLiteCore) no processo do servidor, em `Saved/Olympus/contas.db` ou `ContasDb=` em `[Olympus.Backend]`. São três tabelas: `contas`, `personagens` e `sessoes`. O site não participa mais. Este ADR revoga o ADR-004-banco-proprio-do-site e substitui a parte de "API do site" do ADR-012.
- **Senhas:** PBKDF2-SHA256 com 120 mil iterações e sal aleatório (OpenSSL da engine). O token de sessão só é guardado como SHA-256. Depois de 5 senhas erradas, a conta trava por 5 minutos. Cada conta tem uma sessão por vez, que expira em 90 s sem heartbeat.
- **Login pela rede:** o servidor atende `POST /entrar` e `POST /criar-conta` na `LoginPorta` (7780), com no máximo 20 pedidos por minuto por IP. A rota decide a ação, então perfil e gravação não ficam expostos na rede.
  - **shortcut:** o login é HTTP sem TLS. Em produção, ponha um proxy HTTPS na frente e aponte `OlympusLoginUrl` para ele.
- **Sem modo offline:**
  - `UOlympusAccountSubsystem::IsEnabled()` é sempre verdadeiro;
  - a tela de login abre em todo mundo de jogo, inclusive no PIE;
  - um jogador remoto que não se identifica a tempo é expulso;
  - no jogo local, o próprio processo hospeda o banco e autentica com `AuthenticateLocal`.
- **Herói novo começa do zero:** nível 1, sem moedas e sem itens. O `GrantStartingItems` foi removido, e o `StartingCount` dos itens não é mais usado.
- **Mestre do jogo (GM):**
  - só o banco marca uma conta como GM (`contas.gm`). O cliente nunca consegue se declarar GM;
  - o GM tem mana e recargas infinitas, 999.999.999 moedas, todas as armas e todas as montarias;
  - o painel GM fica no menu Esc. Ele tem os comandos modo deus, todos os itens, nível máximo, próxima classe, curar, derrubar criaturas perto e viajar;
  - cada comando é um RPC `ServerGm`, que é recusado se a conta não for GM;
  - a conta é criada por `UOlympusSetupTools::CriarContaGM()`, que grava e-mail e senha em `Saved/Olympus/CONTA-GM.txt`. A senha não vai para o log. Rodar de novo troca a senha.
- **Montaria:** foi adicionado um 5º atalho no canto da tela ("Montaria"), que chama ou dispensa a montaria, como a tecla G. A tecla H continua trocando de montaria.
- **Correção:** o jogo lia `level` e `version` do perfil, mas o banco usa `nivel` e `versao`. Por isso nível e inventário salvos não voltavam.

## Testes
- `Olympus.Contas.Banco` verifica:
  - o hash da senha com sal;
  - as regras de criar conta (senha curta e classe rara são recusadas, e-mail repetido também);
  - a recusa de senha errada;
  - a sessão única;
  - o perfil de herói novo (nível 1, sem moedas, sem itens, sem GM);
  - que o token deixa de valer depois de sair.
- Cada rodada deixa uma conta `teste_*@teste.local` no banco local.

## Não verificado
A tela de login, o painel GM e o botão da montaria ainda não foram vistos no PIE.
