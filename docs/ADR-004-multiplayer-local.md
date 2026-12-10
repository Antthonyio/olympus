# ADR-004: Servidor dedicado e multiplayer local sem compilar (Etapa 2, parte 1)

Data: 2026-12-09. Estado: aceito e testado.

## Contexto
A Etapa 2 pede servidores dedicados. Também há um pedido do usuário: testar sem compilar a toda hora, porque o build gasta tempo e o disco C: está 84% cheio.

## Achados
1. **A engine do Launcher não gera binário de servidor dedicado.** `Engine/Intermediate/Build/Win64` só tem `UnrealEditor` e `UnrealGame`. Um `OlympusServer.Target.cs` exige compilar a engine a partir do código-fonte, o que ocupa 150 a 300 GB e não cabe no disco atual.
2. **O próprio `UnrealEditor.exe` roda como servidor dedicado** (`-server`). Usa o mesmo módulo já compilado, então não há build extra nem espaço extra. Serve para desenvolvimento e testes. Para produção, o servidor será compilado numa máquina de build separada (decisão pendente no PLANO-TECNICO).
3. Rodar um servidor dedicado de verdade revelou **2 bugs** que o PIE não mostrava:
   - **O servidor travava ao carregar o Zeus.** `UTextRenderComponent` (o balão de fala) não é criado no servidor dedicado e o código o usava sem checar. Corrigido em `OlympusZeus.cpp`.
   - **Todo login era recusado.** O Supabase devolve o token da sessão como texto JSON solto (`"uuid"`), e o leitor JSON da UE só aceita objeto ou lista na raiz. O servidor tratava isso como "sessão negada" e desconectava todo jogador. Corrigido com `OlympusParseRpcString`, que está coberto em `Olympus.Account.Slots`.

## Decisões
- **`Tools/local.ps1`** sobe o ambiente inteiro sem compilar:
  ```
  .\Tools\local.ps1 supabase               # banco local (deixe aberto)
  .\Tools\local.ps1 servidor               # servidor dedicado, porta 7777, autosave a cada 10 s
  .\Tools\local.ps1 cliente -Conta 1       # Heracles (2 = Atalanta, 0 = sem login)
  .\Tools\local.ps1 cliente -Conta 2 -SemTela
  ```
  Os logs ficam em `Saved/Logs/local-*.log`.
- **`Tools/supabase-local`** roda as **migrações reais** de `Backend/supabase/migrations` num Postgres embutido (PGlite) e imita só os endpoints que o servidor usa. Já vem com 2 contas e 2 personagens. `GET http://127.0.0.1:54321/debug` mostra personagens, sessões e inventários. Como roda a mesma SQL, as regras anti-duplicação são as de produção.
- A configuração do servidor local vai por linha de comando (`-ini:Game:[Olympus.Backend]:...`). O `DefaultGame.ini` continua vazio, ou seja, em modo offline, e o PIE não muda.
- **Quando compilar:** só quando o C++ muda, e de preferência uma vez por lote de mudanças. Mapa, Blueprint, dados, SQL, portal e testes de rede/persistência **não precisam de build**.

## Verificação (servidor dedicado + 2 a 3 clientes + Supabase local)
| Caso | Resultado |
|---|---|
| Servidor dedicado carrega o Olimpo | ok (depois da correção do Zeus) |
| Login com token válido | personagem carregado (versão 0) |
| Autosave | versões 1→5 em 40 s, com posição e inventário |
| Cliente sem token | desconectado após 20 s ("Sessão não autenticada") |
| Mesma conta 2× no mesmo servidor | segunda conexão recusada |
| Mesma conta em outro servidor | recusada (`claim_session` devolve null) |
| Queda do cliente | gravação final + sessão liberada em ~2 s |
| Volta com estado salvo | inventário restaurado sem duplicar os itens iniciais; item fora de `/Game/Personagem/Itens/` descartado; posição e direção restauradas |
| Testes de automação | 4/4 passam |

## Limitações conhecidas
- Se a posição salva estiver bloqueada pela geometria, o `TeleportTo` recusa e o herói nasce no PlayerStart. Isso é seguro, mas **ainda não gera aviso no log**. O aviso entra na próxima compilação.
- A mensagem de conta duplicada mostra "(sem conta)" no log porque a conta só é registrada depois de passar nessa checagem.
- A desconexão abrupta foi testada só na mesma máquina, onde o socket fecha na hora. Em rede real, o servidor espera o tempo limite da conexão (padrão da engine, ~60 s) antes de gravar e liberar.
- O módulo `Olympus` ainda depende de `UnrealEd`/`IKRigEditor`. Separar um módulo `OlympusEditor` fica para quando for empacotar o cliente (`Game`), já que exige compilar e só é necessário para o pacote.

## Espaço em disco
- `Intermediate/Build/Win64/x64/` tem **dois PCH de 2,5 GB e os dois estão em uso**. O de `OlympusEditor/` serve o build por linha de comando (`Build.bat`); o de `UnrealEditor/` serve o Live Coding dentro do editor (arquivos `*.lc.rsp`). Apagar qualquer um só obriga a recriá-lo no próximo build daquele tipo. Isso foi testado em 09/12: apagar e recompilar devolveu os mesmos 5,3 GB.
- Para economizar de verdade: compilar sempre do mesmo jeito (só pelo editor ou só pela linha de comando). Assim um dos PCH deixa de ser recriado depois de apagado.
- Caches globais da engine (`%LOCALAPPDATA%/UnrealEngine/Common`): DDC 1,7 GB e Zen 2,4 GB. O que mais ocupa no projeto é `Content` (5,9 GB) e `Saved/Autosaves` (369 MB).
