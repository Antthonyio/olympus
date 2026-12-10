# ADR-012: Tela de login e login obrigatório

## Contexto
O dono do jogo pediu: "não é possível iniciar o jogo sem login de forma alguma", com os personagens salvos na conta. Até aqui o jogo entrava direto no Olimpo. O login era só o `-OlympusToken=` que o portal passava na linha de comando (ADR-004), e sem `OlympusApiUrl` tudo rodava em modo offline.

## Decisão
- **A tela de login abre ao iniciar o jogo** (`UOlympusLoginSubsystem`), por cima do mapa inicial e bloqueando o controle (`FInputModeUIOnly`). Ela tem e-mail, senha, ENTRAR e "Sair do jogo". Não existe botão de jogar offline. Se o jogo já veio do portal com token, a tela não aparece.
- **A senha vai direto para o site, por HTTPS.** O cliente faz um `POST` para `OlympusLoginUrl`; sem esse valor, o padrão é `<OlympusApiUrl>/api/jogo/entrar`. O corpo é o mesmo do `entrar` (`OlympusCorpoEntrar`). A resposta esperada é `{"token": "..."}`.
  - Endereço sem `https` é recusado; só `127.0.0.1` e `localhost` aceitam `http`, para teste.
  - A senha nunca passa pelo servidor de jogo, cuja rede não é cifrada, nunca vai para log e sai da tela logo depois do envio.
  - O cliente não tem a chave de serviço (`OLYMPUS_API_KEY`).
- **Depois do login**, o cliente viaja para o servidor de jogo. O endereço vem do primeiro argumento da linha de comando ou de `Servidor=` em `[Olympus.Backend]`. O token fica só na memória (`OlympusSessionToken`). O servidor valida o token com o site e carrega o personagem salvo da conta, que é o fluxo do ADR-004 sem mudança.
- **O servidor garante o login.** Um servidor de jogo real, fora do editor, sem `OlympusApiUrl`, desconecta todo jogador remoto. Com a API ligada, quem chega sem token válido já era desconectado (`AuthTimeout`). A tela é só a porta da frente: a regra vale no servidor.
- **No editor (PIE)** a tela não abre sozinha, para os testes continuarem rodando. Ela abre com o comando `olympus.Login`.

## Pendência do lado do site
O site (antthonyi.com) precisa expor a rota pública `POST /api/jogo/entrar` (ou a que estiver em `OlympusLoginUrl`) com estas regras:
- **Entrada:** `{acao:"entrar", email, senha, servidor}`.
- **Validação:** com zod.
- **Limite de tentativas:** por IP e por conta.
- **Respostas:**
  - 200 `{token}`;
  - 401 para senha errada;
  - 409 se a conta já está conectada;
  - 429 para tentativas demais.

Hoje só existe `/api/jogo/servidor`, que exige a chave de serviço e por isso não pode ser chamada pelo cliente. O código do site não está neste repositório.

## Testes
`Olympus.Login.Url` cobre:
- quais endereços aceitam a senha;
- a leitura do token na resposta do site (erro, token curto, HTML).
