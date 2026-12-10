# ADR-015: Habilidades pela arma equipada; sem arma, só socos

Data: 2026-12-10

## Contexto
As 4 habilidades vinham só da classe (`FOlympusClassDef::Abilities`) e valiam com ou sem arma na mão. Sem arma, o herói não tinha nenhum ataque. Pedido do usuário: as habilidades devem depender da arma equipada, e sem arma o boneco só dá socos.

## Decisão
- `OlympusAbilityFor(Classe, TipoDeArma, Casa)` define o que fica em cada casa:
  - **Casas 1 a 3:** vêm do tipo da arma na mão. São 6 conjuntos de 3, um por `EOlympusWeaponCategory`:
    - espada: rápida;
    - machado: pancada e giro;
    - espadão: largo;
    - machadão: o mais forte por golpe;
    - foice: arco e passo sombrio;
    - cajado: distância, área e cura.
  - **Casa 4 (suprema):** continua da classe. A identidade da classe fica na suprema, na passiva, nos atributos e nas armas que ela pode empunhar (`AllowsWeapon`).
- **Sem arma:**
  - nenhuma habilidade ativa: o servidor recusa e o cliente avisa ao apertar 1–4;
  - o HUD mostra as casas apagadas, e a tela de Personagem mostra "sem arma: só socos";
  - o ataque básico vira soco: animação `H_Melee_Hook`, 12 de dano, alcance de 90 e raio de 70;
  - não há defesa sem arma.
- **Servidor como autoridade:** o servidor lê a habilidade pela arma replicada (`UOlympusWeaponComponent::Weapon`). O cliente só pede a casa.

## Consequências
- Mago e Curandeiro, ambos de cajado, passam a dividir as casas 1–3. A diferença entre eles fica na suprema e na passiva. Isso pode mudar se o usuário quiser kits por classe e arma.
- Os números das habilidades por arma são um primeiro balanceamento e ainda não foram medidos em jogo.
- O soco é um golpe só, repetido. O esqueleto do herói (`base_masculino`) só tem uma animação de soco, porque os socos do Manny são de outro esqueleto.
- Teste: `Olympus.Classes.HabilidadesPorArma`.

## Revisão (mesmo dia): kit por classe
A pedido do usuário, cada classe voltou a ter o próprio kit. Esta revisão substitui a distribuição de casas descrita acima.
- **Casa 1:** golpe do tipo de arma na mão:
  - espada: Corte Veloz;
  - machado: Talho Brutal;
  - espadão: Golpe Titânico;
  - machadão: Racha-Crânio;
  - foice: Ceifa Larga;
  - cajado: Dardo Arcano.
  
  Ele substitui o golpe básico que ficava na casa 0 da tabela da classe.
- **Casas 2 a 4:** kit da classe (habilidades de assinatura e suprema). Mago e Curandeiro com cajado agora têm kits diferentes. Uma classe com várias armas, como o Guerreiro, muda só a casa 1 ao trocar de arma.
- **Sem arma:** continua sem habilidade nenhuma, só socos.
- **Teste:** `Olympus.Classes.HabilidadesPorArma` confere essas regras.
