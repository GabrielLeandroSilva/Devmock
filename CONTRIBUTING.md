# Contribuindo com o DevMock

Obrigado pelo interesse! Feedback, bug reportado e ideia são tão valiosos quanto código.

## Antes de abrir uma issue

- **Bug?** Use o template [Bug](https://github.com/GabrielLeandroSilva/Devmock/issues/new?template=bug.yml) e conte: versão do DevMock, VS Code/Node/SO, passos para reproduzir, o que esperava e o que aconteceu (com logs/saída).
- **Ideia ou dúvida?** Abra uma [Discussion](https://github.com/GabrielLeandroSilva/Devmock/discussions) ou o template [Ideia ou funcionalidade](https://github.com/GabrielLeandroSilva/Devmock/issues/new?template=feature.yml).
- Procure antes se já existe algo parecido — e se existir, some informações lá em vez de duplicar.

## Como o projeto é organizado

| Caminho | O que é |
|---|---|
| `packages/core` (`@devmock/core`) | Regras puras: Schema, validação, geradores (incluindo `br.*`), mock server, cenários, export (OpenAPI, tipos, docs), validate |
| `packages/cli` (`devmock-cli`) | CLI `devmock`: `init`, `start`, `generate`, `export`, `import`, `validate` |
| `apps/extension` (`devmock-vscode`) | Extensão VS Code: Tree, Studio, comandos, request log |
| `DevMock Cerebro/` | Vault de produto (PRDs, arquitetura, processos, roadmap) — fonte da verdade |
| `docs/media/` | Mídia usada no README |

Regra de ouro: **o Core não conhece o VS Code** — a extensão e a CLI são adaptadores finos. Toda regra nova mora em `packages/core`.

## Preparando o ambiente

Requisitos: **Node ≥ 22** (`.nvmrc` = 24) e npm.

```bash
npm ci
npm run build   # core → cli → extensão, nesta ordem
npm test        # suítes de core, cli e host da extensão
npm run lint    # tsc --noEmit de cada pacote
```

Para testar a extensão na mão: abra o repo no VS Code e rode a task **F5** (ou `npm run build:host` + *Run Extension* em `apps/extension`).

## Fluxo de branches e commits

- `des` é o branch de trabalho do dia a dia; `main` é estável e **só recebe mudanças via Pull Request**.
- Crie sua branch a partir de `des` (ex.: `feat/import-openapi-2`), abra o PR para `des`. A promoção `des → main` é feita pelo mantenedor.
- Commits seguem [Conventional Commits](https://www.conventionalcommits.org/pt-br/) em PT-BR: `tipo(escopo): resumo` — ex.: `feat(cli): adiciona flag --seed`, `fix(core): corrige validação de CNPJ`.

## O que um PR precisa ter

- [ ] Teste cobrindo o comportamento novo ou o bug corrigido (regressões levam ID `AUD-xx` no nome do teste)
- [ ] `npm run build` + `npm test` verdes (o CI exige em Node 22 e 24)
- [ ] Docs atualizadas quando muda algo visível: `README.md`/`apps/extension/README.md`, wiki, `apps/extension/CHANGELOG.md`
- [ ] PR pequeno e com título claro (o template de PR lembra os itens)

Onde começar: issues com [`good first issue`](https://github.com/GabrielLeandroSilva/Devmock/labels/good%20first%20issue) ou [`help wanted`](https://github.com/GabrielLeandroSilva/Devmock/labels/help%20wanted).

## Releases (para mantenedores)

- Versão da extensão: `ext-vX.Y.Z` (precisa bater com `apps/extension/package.json`) — o workflow `Publish Extension` builda, roda os testes do host e publica no VS Code Marketplace.
- Versão do monorepo: `vX.Y.Z`.
- Toda release ganha notas no GitHub Releases e entra na wiki ([Versões](https://github.com/GabrielLeandroSilva/Devmock/wiki/Vers%C3%B5es) · [Correções](https://github.com/GabrielLeandroSilva/Devmock/wiki/Corre%C3%A7%C3%B5es)).

## Conduta

Seja direto e respeitoso. Critique ideia e código, não pessoas. Havia dúvida? Pergunte na Discussion antes de investir tempo em uma implementação grande.
