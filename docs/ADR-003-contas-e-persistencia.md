# ADR-003: Contas, personagem único e persistência (Etapa 1)

Data: 2026-12-09. Estado: aceito; compila e passa nos testes. **Falta o teste de ponta a ponta com um projeto Supabase real** (ver "Verificação").

## Contexto
O jogo precisa de contas, um único personagem por conta e progresso salvo, sem confiar no cliente.
O pedido fixou Supabase (PostgreSQL) como persistência e servidores dedicados como autoridade da simulação.

## Decisões

### Quem faz o quê
| Peça | Responsabilidade |
|---|---|
| Portal web (`Web/portal`) | Cadastro, login, recuperação de senha, criação do personagem. Fala só com o Supabase, com a chave **anon** (pública). |
| Supabase Auth | Contas, senhas, e-mail de confirmação e de recuperação, tokens JWT. |
| Postgres (`Backend/supabase/migrations`) | Guarda os dados. RLS: o jogador **só lê** o que é dele e só cria o personagem pela RPC `create_character`. |
| Servidor do jogo (UE) | Valida o token, reserva a sessão, carrega, aplica e grava o personagem. Usa a chave **service_role**, que fica só na variável de ambiente `OLYMPUS_SUPABASE_SERVICE_KEY` da máquina do servidor. |
| Cliente do jogo | Só envia o token (`-OlympusToken=`) e intenções. Nunca grava no banco. |

### Personagem único
`characters.account_id` é `unique`. `create_character` também confere antes de inserir. O nome é `citext unique` (Heracles = heracles), 3 a 16 letras/números, começando por letra.
Na criação só entram as 6 classes normais. Épicas, lendárias e o Monarca serão obtidas em jogo (regra a definir, ver PLANO-TECNICO).

### Anti-duplicação
1. **Uma sessão por conta no cluster inteiro.** `claim_session` só devolve token se a conta não estiver ativa em *outro* servidor (heartbeat com validade de 90 s). No mesmo servidor, `UOlympusAccountSubsystem` recusa a segunda conexão.
2. **Gravação só com a sessão ativa.** `save_character` exige o token da sessão. Se outro servidor assumiu a conta, o antigo não grava mais e o jogador é desconectado.
3. **Trava otimista.** Cada gravação precisa da `version` atual e a incrementa. Gravações fora de ordem são recusadas.
4. **Atômico.** Estado e inventário são gravados na mesma transação. Casa repetida ou quantidade inválida desfazem tudo.
5. **Leitura defensiva.** Ao carregar, `OlympusSlotsFromJson` descarta casa fora da grade, repetida, item desconhecido ou fora de `/Game/Personagem/Itens/`, e limita a pilha ao `MaxStack`.

### Fluxo no servidor (`UOlympusAccountComponent`, no PlayerController)
1. Cliente envia o token por `ServerAuthenticate` (RPC; 1 vez por conexão; até 4096 caracteres).
2. Servidor confirma em `GET /auth/v1/user`. Jogador remoto sem token válido em `AuthTimeoutSeconds` (20 s) é desconectado.
3. `claim_session` → carrega `characters` + `inventory_slots`.
4. Aplica no herói: inventário, arma equipada e posição (se o mapa salvo for o atual). Personagem novo (versão 0) fica com os itens iniciais e o ponto de nascimento.
5. Autosave a cada `AutosaveSeconds` (30 s, sempre abaixo da validade da sessão). Ao sair: gravação final e `release_session`.

### Modo offline
Com `SupabaseUrl` vazio em `Config/DefaultGame.ini` ([Olympus.Backend]), nada disso roda: PIE e testes continuam como antes. O host local (PIE/listen) nunca é expulso.

### O que é salvo hoje
Nome, aparência, classe, nível, experiência, atributos, moedas, equipamento, inventário, localização e história/exploração (`story`). Hoje o servidor só **escreve** localização, arma equipada e inventário, porque são os sistemas que existem no jogo. Os outros campos já têm coluna e a RPC grava qualquer um deles quando o sistema correspondente existir (campos ausentes ficam como estão).
Almas, invocações, evoluções, títulos, conquistas, missões e habilidades ganham tabelas próprias na migração da etapa de cada sistema, para não criar tabela de sistema que ainda não existe.

## Como ligar
1. Criar um projeto no Supabase. Em *Authentication › URL Configuration*, adicionar a URL do portal às *Redirect URLs* (para o link de recuperação de senha).
2. Rodar `Backend/supabase/migrations/0001_fundacao.sql` no SQL Editor (ou `supabase db push`).
3. Portal: preencher `Web/portal/config.js` (URL + chave anon) e servir a pasta por HTTP, por exemplo `npx serve Web/portal`.
4. Servidor: preencher `SupabaseUrl` e `SupabaseAnonKey` em `Config/DefaultGame.ini` e definir `OLYMPUS_SUPABASE_SERVICE_KEY` no ambiente do processo do servidor.
5. Cliente: o portal copia `Olympus.exe <servidor> -OlympusToken=<token>`.

## Verificação
- **Banco:** `Backend/supabase/tests/0001_fundacao_test.sql` cobre personagem único, nome repetido, classe proibida, jogador sem acesso de escrita, sessão em dois servidores, versão velha, gravação parcial e servidor que perdeu a sessão. Passou em Postgres 19 (PGlite; o Supabase usa 15–17, e nada do SQL depende de versão nova) com o ambiente do Supabase simulado. Também foi confirmado que o teste falha se a trava de sessão for removida. **Não rodou num projeto Supabase real.**
- **UE:** o editor compila sem avisos. `Olympus.Account.Slots` (conversão do inventário e descarte de dados ruins) passa junto com os 3 testes que já existiam.
- **Portal:** cadastro, senhas diferentes, criação sem classe, nome repetido, login errado/certo, saída e recuperação testados contra um Supabase simulado.
- **Servidor dedicado + Supabase local (ADR-004):** login, autosave, expulsões, saída e volta com estado restaurado testados com clientes reais. Isso achou e corrigiu a leitura da resposta de `claim_session`.
- **Não testado:** portal e servidor contra um projeto Supabase real na nuvem.

## Limitações conhecidas
- O token do portal vale 1 hora e só é conferido na entrada. A reconexão depois disso exige voltar ao portal. Um protocolo `olympus://` com renovação automática fica para quando houver instalador.
- Se o processo do servidor fecha de repente, perde-se até 30 s de progresso. A sessão é liberada sozinha em 90 s.
- Falha de rede ou 5xx numa gravação só é registrada; o próximo autosave tenta de novo. Uma gravação **recusada** (4xx) desconecta o jogador.
- Itens vinculados à **conta** (banco, loja) ainda não têm tabela. Hoje todo item é do personagem.
- Reconexão no mesmo servidor enquanto a conexão antiga não expira é recusada ("conta já conectada"), por segurança.
