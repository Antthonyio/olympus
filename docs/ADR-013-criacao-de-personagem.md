# ADR-013: Criação de personagem, novo herói e skins pagas

Data: 2026-12-10. Status: aceito e implementado.

## Contexto

O jogador pediu:
- um personagem personalizável (corpo, cabelo, cor do cabelo, cor dos olhos) escolhido na criação, logo após o login;
- um novo personagem principal, gerado no Tripo;
- skins de roupa pagas, que nunca são dadas ao jogador direto pelo jogo.

## Decisão

1. **Esqueleto único.**
   - `base_masculino` (Tripo HD, rig `unreal`) virou o herói. O esqueleto `base_masculino_Skeleton` é compartilhado por todos os corpos (base_feminina e as 4 skins).
   - O AnimBP, as animações (`/Game/Animacoes/Heroi`, retarget do UAL2) e os sockets das armas valem para todos.
   - As animações do herói antigo foram para `/Game/Animacoes/HeroiAntigo`.
2. **Exportação do Tripo em FBX com `fbx_preset: 3dsmax`.**
   - O preset padrão sai em metros: o osso root fica com escala 100 e os ossos em metros, e o retarget estoura (o personagem ficava a 98 m de altura).
   - O preset 3dsmax sai em centímetros. `NormalizeBodies` continua como rede de segurança para FBX antigos.
3. **Cabelos** são `StaticMesh` presos ao osso `head`.
   - A escala e a altura saem da caixa da malha: a largura da cabeça vale 19.4 e o topo fica 20.8 acima do osso.
   - A tabela `GHairs` guarda só o ajuste fino. A cor vem do parâmetro `Cor` do `M_CabeloOlympus`.
4. **Aparência no servidor.**
   - `UOlympusAppearanceComponent::Look` é replicado. O cliente só manda `ServerChoose`, e o servidor valida com `OlympusLookIsAllowed`.
   - Uma skin paga só passa se o id estiver no array `skins` da conta, lido do banco do site, nunca do cliente.
   - O visual salvo vai em `equipamento.aparencia` (`corpo:cabelo:cor:olhos`).
5. **Skins pagas.** O jogo só lê `skins`; não existe código que acrescente skin à conta. A compra e a entrega ficam no site (loja do portal).

## Consequências e pendências

- O site precisa do campo `skins` (array de ids) na conta e da loja que o preenche. Hoje a conta sem esse campo vê as skins marcadas como "bloqueada: loja do portal".
- **Cor dos olhos:** os materiais do Tripo não têm o parâmetro `CorOlhos`, então a escolha é salva, mas ainda não muda a cor. Para funcionar, é preciso uma máscara dos olhos (segmentação ou pintura da textura).
- **Capas das skins:** o rig automático do Tripo prende a capa ao braço, e ela levanta junto. A correção é repintar os pesos ou usar física de pano.
- **Prévia local:** `olympus.Previa corpo:cabelo:cor:olhos` troca o visual só no cliente, sem salvar. Serve para testar assets.
