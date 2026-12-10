# Git e publicação: o que entra no repositório

**Decisão:** o repositório no GitHub é público e serve **apenas como vitrine**
do projeto. O jogo em si — código-fonte, assets, configuração e arte — fica
**fora** do versionamento, na máquina de desenvolvimento.

## O que é versionado

- `README.md` — apresentação do projeto
- `docs/` — ADRs, plano técnico, especificação, HUD, status
- `LICENSE` — reserva de direitos
- `.gitignore` — a regra que mantém o resto de fora

Total: algumas centenas de KB de texto.

## O que NÃO é versionado (e por quê)

| Pasta / arquivo | Tamanho | Motivo |
|---|---|---|
| `Content/` | 6,9 GB | Assets do jogo (malhas, texturas, mapas, animações) |
| `Source/` | 1,3 MB | Código-fonte C++ do jogo |
| `Config/` | 96 KB | Configuração do projeto; pode conter tokens e caminhos da máquina |
| `Backend/` | 20 KB | Migrações SQL e esquema do banco |
| `Web/` | 36 KB | Portal web (cadastro, login) |
| `Tools/` | 27 MB | Scripts de servidor local, áudio, automação |
| `SourceArt/` | 542 MB | Arte-fonte (PSD, FBX, texturas originais) |
| `Binaries/`, `Intermediate/`, `Saved/`, `Build/`, `DerivedDataCache/` | ~12 GB | Build, caches e logs |
| `*.uproject`, `.mcp.json`, `.codex/`, `.cursor/`, `CLAUDE.md` | — | Projeto Unreal e configuração de agentes |

## Regras de segurança aplicadas

1. **Nenhum segredo no repositório.** Não há `.env`, chave de API, chave de
   serviço (`service_role`), senha ou token versionado. O `.gitignore` bloqueia
   explicitamente `.env*`, `*.key`, `*.pem`, `*.db`, `CONTA-GM.txt` e
   `node_modules/`.
2. **Nenhum log versionado.** Logs do Unreal podem conter caminhos locais,
   nomes de conta e dados de sessão; todos os `*.log` ficam de fora.
3. **Caminho do projeto oculto.** O README não revela a estrutura interna do
   jogo, apenas a descrição pública.
4. **Histórico limpo desde o primeiro commit.** O `.gitignore` foi criado
   *antes* do primeiro `git add`, então nada sensível jamais entrou no
   histórico.

## Como trabalhar daqui em diante

```bash
# ver o que seria versionado (deve listar só README, docs/, LICENSE, .gitignore)
git status --short

# adicionar e commitar a documentação
git add README.md docs .gitignore LICENSE
git commit -m "docs: ..."

# enviar ao GitHub
git push
```

Para conferir que nenhum arquivo do jogo entrou:

```bash
git ls-files | grep -vE '^(docs/|README\.md|\.gitignore|LICENSE)'
# não deve retornar nada
```

## Se um dia o código for versionado

O caminho seguro é um **repositório privado separado**, com o `.gitignore`
oficial de Unreal (que exclui `Binaries/`, `Intermediate/`, `Saved/`,
`DerivedDataCache/`) e o Git LFS para `Content/`. Enquanto o repositório for
público, o código continua fora.
