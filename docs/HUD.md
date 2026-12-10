# HUD do Olympus — o que mudou e como testar

O HUD saiu de dentro de `OlympusAbilitySystem.cpp` (uma classe anônima de ~550 linhas) e virou
`Source/Olympus/OlympusHud.h` + `OlympusHud.cpp`. Nada de asset, nada de UMG: tudo é
`FSlateDrawElement` (retângulo, linha e texto), então não há tela preta, nem dependência de pasta
de conteúdo, nem importação de widget.

## Layout (segue a referência, com o canto superior esquerdo diferente)

| Canto | Conteúdo |
|---|---|
| superior esquerdo | retrato em losango + nome + vida/mana (compacto) |
| superior direito | minimapa circular com bússola N/L/S/O; **missões** logo abaixo |
| inferior esquerdo | chat com abas Geral / Grupo / Guilda / Sistema |
| centro de baixo | 4 habilidades (teclas 1-4, recarga com cortina e segundos) |
| **abaixo das habilidades** | **placa grega (meandro)** com vida, mana, medalhão de nível e barra de XP |
| inferior direito | atalhos: Personagem, Inventário, Loja, Configurações |
| **Esc** | menu: Continuar, Personagem, Inventário, Loja, Configurações, Sair |

A vida/mana/XP **saíram** do canto superior esquerdo e passaram para a placa grega encaixada sob as
habilidades, como pedido. O canto ficou só com identidade (retrato + nome + duas barras finas).

## Botões ligados nas telas que já existem

| Botão do HUD | O que abre |
|---|---|
| **Personagem** | a tela de Personagem (a mesma da tecla `C`): atributos, equipado e habilidades |
| **Inventário** | o Céu do Olimpo, o painel de casas (a mesma da tecla `I`/`Tab`) |
| **Loja** | ainda não: a loja é do jogo (mercador no mundo), não a vitrine do site |

Os dois primeiros fecham o menu do HUD antes de abrir o painel: com um painel aberto as teclas
`I`/`Tab`/`M` ficam bloqueadas, e sem isso a tecla morreria dentro do menu. Se o painel já estiver
aberto, ele não empilha outro — apenas volta ao foco.

A vitrine do site **não** é a loja do jogo: preço e compra não vêm de lá, então o botão Loja não abre
navegador nenhum. Por enquanto ele mostra a faixa "Loja: chegue perto de um mercador no mundo para
negociar." — o mercador é o próximo passo.

## Tela de Personagem (nova, separada do inventário)

`OlympusPersonagem.h/.cpp` (componente) + `OlympusPersonagemWidget.h/.cpp` (desenho). Abre com `C`
ou com o botão **Personagem** do HUD.

- **Moedas:** logo abaixo do nome — a carteira do personagem (`UOlympusMoedasComponent`), com o
  valor formatado como no resto do jogo (`1.234`).
- **Esquerda:** o herói em 3D ao vivo sobre o céu do Olimpo — reaproveita a câmera do inventário
  (`UOlympusInventoryComponent::GetPreviewTarget`), que o componente liga enquanto a ficha está aberta.
- **Direita, coluna 1 — Atributos:** vida, mana, ataque, defesa (com quanto ela corta), dano da arma,
  crítico e experiência até o próximo nível. **Passiva:** nome e os modificadores que ela tem.
- **Direita, coluna 2 — Equipado:** arma na mão + os itens marcados no inventário. **Habilidades:**
  as 4, com custo de mana e recarga.
- Não guarda dado nenhum: lê do `UOlympusAbilitySystemComponent`, do inventário e da arma. O servidor
  continua sendo o dono.
- Abrir uma fecha a outra (as duas usam a mesma câmera e as teclas `I`/`Tab`/`C`).
- Teste: `Olympus.Personagem.Resumo` — `Result={Success}`.

### Moedas

`OlympusMoedas.h/.cpp` — componente `UOlympusMoedasComponent` em todo herói (ao lado do inventário).

- **O servidor manda:** `SetMoedas` (carregamento do banco), `AddMoedas` (ganho/gasto) e
  `SpendMoedas` (gasta se houver saldo) só funcionam no servidor; o cliente apenas lê `GetMoedas`.
- **Nunca negativa:** saldo abaixo de zero vira 0, e gastar sem saldo devolve `false` sem mudar nada.
- **Gravação:** a conta leva `moedas` na foto do herói e no `campos` do salvar (o site guarda o
  saldo em `personagens.moedas`, como no contrato `docs/API-JOGO-SITE.md`); ao carregar o
  personagem, o saldo volta para a carteira.
- Teste: `Olympus.Moedas.Carteira` — `Result={Success}` (formato do texto, piso em zero, gasto).

## Tamanho

Três escalas: **0,78 (pequeno) / 1,00 (médio) / 1,15 (grande)**. A pilha de baixo é calculada de
baixo para cima (`Size.Y - 14 - placa - 10 - casas`), então em nenhuma resolução a placa sai da tela.
Botão direito do mouse também alterna a escala. A escolha fica gravada no
`GameUserSettings.ini` (console variable `Olympus.Hud`, uma linha só).

## O que só aparece com Esc

Configurações (tamanho do HUD, liga/desliga mapa, missões e chat) e Sair. Durante o jogo ficam
apenas os atalhos do canto inferior direito; clicar em Configurações abre o menu já na aba certa.

## Teste

`Source/Olympus/OlympusHudTests.cpp` — `Olympus.Hud.Layout` confere, para 6 resoluções
(1280×720 até 3840×2160) × 3 escalas:

- cartão, minimapa e missões cabem e não se sobrepõem;
- a placa fica **abaixo** das habilidades e **dentro** da tela, centrada;
- atalhos não passam por baixo da placa; chat não invade as habilidades;
- as 4 habilidades existem e têm nome e recarga para todas as classes.

Resultado da última execução: `Test Completed. Result={Success}`.
O editor compila limpo (`Build.bat OlympusEditor Win64 Development` → `Result: Succeeded`).

## Arquivos

- `Source/Olympus/OlympusHud.h` / `.cpp` — o HUD novo
- `Source/Olympus/OlympusHudTests.cpp` — teste de layout
- `Source/Olympus/OlympusAbilitySystem.cpp` — HUD antigo removido; `Esc` ligado ao menu do HUD
