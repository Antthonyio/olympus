# Plano técnico do Olympus

Data: 2026-12-09. Este plano é a resposta ao "Prompt Mestre". Ele parte do que o projeto **já tem**, define a ordem das etapas e diz com clareza o que depende de recursos externos.

## 1. O que já existe (preservar e reaproveitar)
| Sistema | Onde | Estado |
|---|---|---|
| Mapa do Olimpo | `Content/Maps/Lvl_GenshinWorld` (atores externos/OFPA) | Jogável. Templos, colunas e packs gregos (`Ancient_Pillars`, `DoricColumnPack`). |
| Herói | `Content/Personagem/BP_Heroi` (Tripo, retarget UAL2/Manny) | Locomoção, sprint e mão fechada na arma (ADR-001). |
| Armas | `UOlympusWeaponComponent`, `UOlympusWeaponData`, pedestais | Replicado e autoritativo. Categorias atuais: Espada, Machado, Espadão, Machado Grande, Foice, Cajado. |
| Inventário "Céu do Olimpo" | `UOlympusInventoryComponent` + widget Slate | Replicado só para o dono, RPCs validados. |
| Zeus | `AOlympusZeusCharacter` + IA própria + raio fractal | Anda pelo Olimpo, fala e lança raio (ADR-002, STATUS-zeus). Gestos pendentes. |
| **Contas e persistência** | `Backend/`, `Web/portal`, `UOlympusAccountComponent` | **Novo (Etapa 1, ADR-003).** Compila e passa nos testes; falta ligar a um projeto Supabase. |
| Testes | `Olympus.Inventory.Slots`, `Olympus.Weapons.GripAnalysis`, `Olympus.Zeus.Bolt`, `Olympus.Account.Slots` + teste SQL | |

## 2. Bloqueios estruturais (resolver antes de crescer)
1. **Não existe binário de servidor.** A engine do Launcher não compila servidor dedicado; isso exige a engine compilada do código-fonte (150–300 GB). Em desenvolvimento, o `UnrealEditor.exe -server` faz esse papel sem build extra (ADR-004, `Tools/local.ps1`). O módulo `Olympus` ainda depende de `UnrealEd`/`IKRigEditor`; separar o `OlympusEditor` fica para quando o cliente for empacotado.
2. **Não existe sistema de vida/dano/atributos.** Combate, chefes, classes e extração de almas dependem dele.
   → Recomendação: **Gameplay Ability System (GAS)**, que já vem na engine. Ele traz atributos, efeitos, cooldowns, custos, tags e replicação com previsão no cliente. As 16 classes viram conjuntos de habilidades e efeitos, em vez de código à parte para cada uma.
3. **O inventário vive no herói (pawn).** Isso basta enquanto não existe morte ou respawn. Com o GAS, estado persistente (inventário, almas, títulos) passa para o `PlayerState`, que sobrevive à troca de pawn.

## 3. Arquitetura alvo
```
Portal web ──(Supabase Auth)──► JWT
Cliente UE ──(-OlympusToken, intenções via RPC)──► Servidor dedicado UE (1 por mapa/região)
                                                    │  valida tudo, simula combate/IA
                                                    └─(service_role, HTTPS)──► Supabase Postgres
```
- **Um processo de servidor por mapa:** Olimpo, Mundo Inferior e instâncias de masmorra. Viajar entre mundos (o raio de Zeus) é `ClientTravel` para outro servidor, com o progresso já salvo antes.
- **Escala depois:** um orquestrador escolhe o servidor de cada região, com Replication Graph ou Iris para relevância por distância. Isso só vale a pena depois de medir carga real.
- **Módulos C++** (pastas dentro de `Source/Olympus` até a separação valer a pena): Accounts, Multiplayer, Inventory, Equipment, Classes, Abilities (GAS), Combat, AI, Bosses, World, Quests, Titles, Souls (extração, coleção e invocação), UI, Cinematics. Blueprints ficam para composição visual, animação e apresentação.

## 4. Etapas
Cada etapa só fecha com build, testes de automação, teste em multiplayer (PIE com 2 clientes + servidor dedicado) e documento em `docs/`.

| # | Etapa | Entregas | Depende de |
|---|---|---|---|
| 1 | **Fundação** | Portal, contas, personagem único, banco, autosave, anti-duplicação. **Compila e passa nos testes; falta ligar ao Supabase.** | Projeto Supabase do usuário |
| 2 | Multiplayer | **Parte 1 feita (ADR-004):** servidor dedicado rodando o Olimpo, login, autosave, saída e volta testados com clientes reais e Supabase local, sem compilar. Falta: módulo Editor separado, servidor de produção (engine do código-fonte ou máquina de build), teste em rede real e com muitos jogadores | 1 |
| 3 | Personagens | **Parte 1 feita (ADR-005):** GAS, atributos, 16 classes como dados com passiva e 4 habilidades, nível/XP salvos, restrição de arma por classe/nível no servidor. Falta: armas novas (Lança, Arco, Adaga, Grimório, Escudo; precisam de modelos), árvores de habilidades, tela de criação 3D no jogo | 2 |
| 4 | Combate | **Parte 1 feita (ADR-005):** vida, dano, defesa, habilidades com recarga e custo, morte e renascimento, HUD. **Parte 2 feita (ADR-006):** criaturas humanoides com IA no servidor (AI Perception, perseguir, atacar, voltar, renascer) e XP ao matar. Corpos próprios do Tripo e ninhos por bioma feitos (ADR-007). Falta: teste com servidor dedicado | 3 |
| 5 | Mundo | **Parte 1 feita (ADR-007):** mapa `Lvl_MundoInferior` com Portões de Hades e 4 terras por estação (Perséfone/primavera, Asfódelos/outono, Tártaro/verão, Cocito/inverno), luz e neblina do submundo, ninhos de criaturas e NavMesh. Falta: World Partition + HLOD, Landscape, PCG para vegetação, metas de desempenho medidas | 2 |
| 6 | Conteúdo | Criaturas por bioma, NPCs, 3 chefes com fases, masmorra, missões | 4, 5 |
| 7 | Monarca | Extração (chance no servidor), coleção persistente, invocações com IA e comandos, evolução, visualizador 3D, aba exclusiva | 4, 6 |
| 8 | Progressão | Títulos, conquistas, recompensas validadas, forma de obter classes épicas/lendárias | 4 |
| 9 | Narrativa | **Parte 1 feita (ADR-007):** Zeus conta a história (7 falas), lança o raio no jogador, tela branca e viagem ao Mundo Inferior com o progresso salvo. Falta: cutscene no Sequencer, animação de despertar, missão | 2, 5 |
| 10 | Finalização | UI completa, otimização medida, testes de carga, documentação | todas |

## 5. Recursos externos (não dá para gerar só com código)
- **Modelos 3D (Tripo, consome créditos):** cada criatura, chefe, NPC, árvore e construção precisa ser gerado, limpo (escala/eixo, como no `clean_zeus.py`), riggado e com LODs. Plano: gerar por bioma, na ordem em que o conteúdo entra, e confirmar os créditos antes de cada lote.
- **Animações:** humanoides reaproveitam UAL2 e Manny via retarget (já funciona). Quadrúpedes, chefes e golpes exclusivos precisam de animação própria, do Tripo (motion) ou de um animador.
- **Som e música:** ainda não existe fonte definida.
- **Infraestrutura:** projeto Supabase e máquinas para os servidores dedicados.

## 6. Decisões em aberto (do usuário)
1. **Como se obtém uma classe épica, lendária ou o Monarca**, se o personagem é único e nasce com uma classe normal: evolução por missão? Item raro? Troca de classe?
2. **Metas de desempenho:** FPS mínimo, hardware de referência e jogadores por servidor. Sem isso, não há como otimizar com critério.
3. ~~GAS~~: adotado (ADR-005).
4. **Hospedagem e build dos servidores dedicados:** compilar a engine do código-fonte (precisa de ~300 GB livres) ou usar uma máquina/serviço de build separado.

## 7. Riscos
- O escopo completo leva anos de produção. As etapas entregam sistemas que funcionam, não o conteúdo final. Cada bioma é um projeto de arte próprio.
- Modelos de IA (Tripo) variam em topologia e escala: cada asset passa por uma checagem antes de entrar no mapa.
- A estética "inspirada em Genshin" precisa de identidade própria (paleta, silhuetas, shaders) para não virar cópia.
