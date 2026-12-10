# ADR-014: Mundo Inferior em biomas, clima do servidor e herói fixo

Data: 2026-12-10. Estado: aceito, em implantação.

## Contexto

O mapa anterior tinha cerca de 840 m e um só bioma. Os problemas apontados:
- vegetação rala;
- chão feio;
- herói customizável torto, com cabeça grande;
- NPCs com o manequim da Unreal.

O usuário pediu:
- um mundo vivo, com colinas e muita vegetação;
- campos de flores e divisas misturadas entre biomas;
- mapa na tecla M;
- dia e noite;
- chuva e neve no servidor inteiro, com chão molhado, neve cobrindo e o sol secando.

## Decisões

**Um mapa com 4 biomas em quadrantes.** O mapa é `Lvl_MundoInferior`, montado por `UOlympusSetupTools::BuildWorld`, com um Landscape de 2016 m.

| Bioma | Estação | Quadrante |
| --- | --- | --- |
| Bosque de Perséfone | primavera | -X -Y |
| Campos de Asfódelos | bioma sombrio | +X -Y |
| Tártaro | fogo, rios de lava | -X +Y |
| Cocito | inverno, lago congelado | +X +Y |

- **Fonte única da planta:** `OlympusMundoLayout.h`. Contém os pontos de interesse, os pesos dos biomas e o ruído. É usada pelo editor (relevo, texturas, vegetação), pelas missões (lugares) e pelo mapa M. O clima também a usa, para saber o que cai onde.
- **Divisa sem linha reta:** os quadrantes são distorcidos por ruído em duas escalas, com transição suave de cerca de 80 m. Isso cria ilhas de um bioma dentro do outro. O teste `Olympus.Clima.Biomas` confere a mistura.
- **Chão:** texturas próprias geradas por `SourceArt/Terreno/gerar_texturas.py`.
  - O material `M_TerrenoMundo` mistura as texturas pelo peso dos biomas.
  - Encostas viram rocha (vulcânica no Tártaro); trilhas, lava e gelo vêm das máscaras.
- **Vegetação:**
  - **Árvores e pedras:** HISM por espécie, com modelos da Tripo em Nanite e árvores StyleHex no Bosque.
    - Espécies que ainda não têm modelo próprio usam outro modelo pintado e aparecem no log como "provisório".
  - **Grama, plantas e campos de flores:** Landscape Grass com malhas StyleHex, gerada só perto da câmera. Isso permite densidade de campo sem custo no mapa inteiro.
- **Assets:** packs gratuitos são permitidos, menos casas. Casas vêm da Tripo.

## Clima do servidor (`AOlympusClima`)

- **O que o servidor replica:** só a hora inicial e o tempo (Limpo, Chuva ou Neve).
  - A hora sai do relógio do servidor (`GetServerWorldTimeSeconds`), então todos veem o mesmo céu sem tráfego por quadro.
  - O ator é `bAlwaysRelevant`, com taxa de envio de 1/s.
- **Ciclo:** o dia inteiro dura 48 min reais. O servidor sorteia o tempo (mais limpo que chuva, neve rara), e depois de cada chuva ou neve vem um período limpo.
- **O que cada cliente desenha:**
  - sol e lua na mesma luz direcional, com o céu da SkyAtmosphere;
  - chuva e neve em cilindros em volta da câmera;
  - cinza caindo no Tártaro, neve sempre no Cocito;
  - pétalas e folhas ao vento (Vefects).
- **Chão e plantas:** o cliente acumula `Molhado` e `Neve` em `MPC_Clima`.
  - A chuva molha em cerca de 1,5 min; o sol seca em cerca de 2,5 min (à noite, bem mais devagar).
  - A neve cobre o que olha para cima e derrete com o sol.
  - O terreno e `M_FloraTripo` leem esses valores.
- **Teste:** `Olympus.Clima.Ciclo` cobre a hora, a elevação do sol, o acúmulo e o sorteio.

## Herói fixo

- Não há mais tela de criação: quem não usa skin paga é sempre o `heroi_fixo` (Tripo), com cabelo e rosto no modelo.
- Para servir às animações, armas e montaria existentes, o rig é encaixado no esqueleto do herói pelo Blender, sem mudar a orientação dos ossos:
  1. `SourceArt/Personagens/riggar.py` faz o rig e os pesos;
  2. `ajustar_ao_base.py` encaixa o rig no esqueleto do herói.
- Skins pagas continuam no esqueleto compartilhado, mas foram modeladas no corpo antigo.

## Pendências

- **Modelos próprios na Tripo** (a conta está sem créditos):
  - árvore de outono e asfódelos;
  - árvore carbonizada, rocha de lava e arbusto de cinza;
  - pinheiro de gelo, bloco de gelo e arbusto de neve;
  - casa grega para as vilas.
- **Rigs dos NPCs:** usar o mesmo pipeline do herói.
- **Teste com 2 ou mais clientes:** ver o mesmo tempo e a mesma hora.

## 2026-12-10: floresta, água e cavernas

- **Floresta:**
  - Densidade de até 45 árvores por hectare.
  - Cada copa reserva o próprio raio. Nenhuma árvore invade a copa de outra (folga de 0,8 da soma dos raios).
  - "Picadas" sinuosas por ruído ficam sem árvore nem arbusto, para atravessar a mata a pé.
- **Lagos:** Lago de Perséfone e Lagoa das Ninfas na Primavera; Lago do Lete e Lagoa Turva no Asfódelos.
  - Cada lago ocupa o ponto mais baixo achado no bioma, longe de trilhas, vilas e pontos.
  - O nível fica abaixo da borda, com a margem torta e em rampa.
- **Rios:** Aqueronte e Lete.
  - Nascem na serra da borda e descem até um lago.
  - O nível só desce, e o rio é escolhido pelo menor corte no relevo, com no mínimo 400 m.
  - Nos cruzamentos com trilha há um vau de 45 cm.
  - O Rio Cocito fica sem trajeto válido nesta seed.
- **Água:** malha gerada (disco ou faixa) com `M_PaisagemAgua`.
  - Material translúcido com cor rasa e funda pela profundidade da cena e duas camadas de ondas.
  - O rio corre em V. A água não tem colisão.
- **Cavernas de chefe:** uma por bioma.
  - É um morro oco gerado por código (`OlympusPaisagem::Caverna`): teto em abóbada, corredor sinuoso, salão e nichos.
  - A colisão usa os próprios triângulos. O piso é o Landscape aplanado.
  - Tem luz da cor do bioma, lacaios no corredor e no nicho e o chefe no salão.
  - As fendas (`AOlympusRiftDirector`) não mudam.

## 2026-12-10: cavernas reformadas no padrão MMORPG

Substitui o item "Cavernas de chefe" acima.

- **Planta (`OlympusPaisagem::PlantaCaverna(Seed)`):** cada caverna tem cinco câmaras ligadas por seis túneis sinuosos. A semente define o desenho, e ele sai espelhado ou não, então as quatro cavernas são diferentes. As câmaras são:
  - entrada;
  - galeria com colunas;
  - lateral que fecha um laço até o chefe, para os grupos poderem flanquear;
  - câmara sem saída;
  - salão do chefe, com 3 a 5 colunas de rocha que dão cobertura.
- **Malha:** o teto é uma abóbada sobre câmaras e túneis, com estalactites por ruído. As colunas descem do teto até o chão. O piso continua sendo o Landscape aplanado, e o chão de terra agora cobre a caverna inteira.
- **Povoamento:** há ninhos de lacaios em todas as câmaras (2 a 4 por câmara) e, no salão, o chefe com a sua guarda. A luz é da cor do bioma, com tochas ao longo dos túneis e um anel de luzes em cada câmara. Há rochas e estalagmites junto às paredes, e as de lava, trevas e gelo brilham.
- **Ninho:** procura o chão a partir de 1,5 m acima dele, para não parar em cima do teto da caverna.
- **Chefe de mundo aberto (`AOlympusCreature`), sempre no servidor:**
  - Crédito compartilhado: todo herói que causou dano recebe XP e conta na missão. Antes, só quem dava o último golpe ganhava.
  - Cada participante recebe moedas (`BossCoins`: 25 + 15 × nível).
  - Fica mais forte com o grupo: no primeiro golpe, conta os heróis num raio de 35 m. A força é 1 + 0,6 por herói a mais, com teto de 10 heróis (`GroupFactor`).
  - Se a luta for abandonada, a força e o crédito voltam ao zero quando o chefe retorna para casa.
  - Avisos para o mapa todo quando o chefe cai e quando ele desperta de novo.
  - Renascimento de 8 a 15 minutos, conforme o chefe. O corpo some depois de 15 s.
- **Testes:** `Olympus.Caverna.Planta` e `Olympus.Chefe.Grupo`.
- **Saque:** feito no mesmo dia por `OlympusLoot` (ver ESPECIFICACAO-EXPANSAO-MMORPG, drops por classe).
