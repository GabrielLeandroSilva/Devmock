# DevMock — API Contract & Mocking for Front-end

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/devmock.devmock-vscode?label=Marketplace&logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=devmock.devmock-vscode)
[![CI](https://github.com/GabrielLeandroSilva/Devmock/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/GabrielLeandroSilva/Devmock/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node >= 22](https://img.shields.io/badge/node-%E2%89%A522-339933?logo=node.js&logoColor=white)](#desenvolvimento)

> **Build your frontend without waiting for the backend.**

Defina o contrato da API uma vez e desenvolva o front sem esperar o backend: mock local, dados realistas (incluindo brasileiros), cenários de erro, documentação, OpenAPI e tipos TypeScript — tudo derivado do Schema.

**Instale pela [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=devmock.devmock-vscode)** · [Guia completo na Wiki](https://github.com/GabrielLeandroSilva/Devmock/wiki)

![Demo da CLI do DevMock: init, generate, export, start e chamadas com cenário](docs/media/devmock-demo.gif)

*Fluxo completo pela CLI — `init → generate → export → start → GET → 403 → Empty`. Dentro do VS Code, a extensão tem os mesmos passos pela paleta de comandos e pela Tree.*

## Por que DevMock

- **Contrato como fonte única** — um Schema JSON gera o mock, a documentação, o OpenAPI, o JSON Schema e os tipos TypeScript. Nada de duplicar definição entre back, front e testes.
- **Sem backend e sem sair do editor** — mock server local em `:4010`, Tree com cenários e rotas, Studio de Schema e request log dentro do VS Code. Precisa de terminal ou CI? A CLI faz o mesmo (`init`, `start`, `generate`, `export`, `import`, `validate`).
- **Cenários de erro de verdade** — 7 cenários embutidos (`Default`, `Empty`, `401`, `403`, `500`, `429`, `Slow`) por endpoint, **sem restart**; force um cenário só naquela chamada com `?scenario=` ou header `X-Mock-Scenario`; simule instabilidade com `errorRate` (0–100) determinístico por seed.
- **Dados realistas e brasileiros** — geradores `br.*` com CPF, CNPJ, CEP, celular, PIX, banco/agência/conta, endereço e nome (além de `brl`, `email`, `uuid`, `date`/`datetime`), com `seed` reproduzível.
- **Confere a API real contra o contrato** — `Validate Real API` compara as respostas da API de verdade com o contrato e reporta `Compatible / Warning / Breaking` por endpoint. No CI, a [DevMock Action](https://github.com/GabrielLeandroSilva/devmock-action) roda a mesma validação a cada pull request.

![Validação de contrato pela CLI](docs/media/cli-validate.png)

## Instalação

Na [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=devmock.devmock-vscode): procure **DevMock** na aba Extensions (`Ctrl+Shift+X`) e instale. Sem configuração adicional.

## Começo rápido (5 min)

1. Abra seu projeto e rode `DevMock: Initialize Project` (`Ctrl+Shift+P`).
2. `DevMock: New Schema…` — crie o model `User` (o Studio mostra preview dos dados na hora).
3. `DevMock: Start Mock Server` → `🟢 http://localhost:4010`.
4. Aponte sua `baseURL` para `http://localhost:4010` e desenvolva.

## Comandos (`Ctrl+Shift+P` → `DevMock: …`)

| Comando | O que faz |
|---|---|
| Initialize Project | Cria `.devmock/` versionável no projeto |
| New Schema… / Edit Schema… | Studio: edita campos, preview com seed, salva |
| Create API… | From scratch, Import OpenAPI ou Detect from project |
| Import OpenAPI… | Gera Schemas de `openapi.yaml/json` |
| Generate / Save Fake Data… | Preview em aba ou salva em `docs/examples/` |
| Start / Stop Mock Server | Sobe/derruba `:4010`; Stop mostra o request log |
| Switch Scenario… | Default, Empty, 401/403/500/429, Slow — lista todas as rotas e aplica por método, sem restart |
| Export Contract… | OpenAPI JSON+YAML, JSON Schema, `types.ts`, Markdown, HTML — por rota (custom, `summary`) |
| Validate Real API… | Compara a API real com o contrato (Compatible/Warning/Breaking); pula com aviso rotas sem `kind: list` |
| Show Request Log | Método, rota, status, ms, cenário e bodies (request/response, truncados em 1KB) |

Na Tree, o botão **Ações** concentra os comandos; clique num **cenário** para aplicá-lo a um ou mais Schemas. Cada endpoint (incluindo POST/PUT/PATCH/DELETE e rotas custom) tem seu próprio menu de **cenário**, **cURL** e **abrir no browser**.

Quer testar instabilidade? Defina **`errorRate`** (0–100) em `.devmock/config.json` para injetar falhas 500 de forma determinística — e use o Switch Scenario para os estados `403/429/slow`. Para forçar um cenário **só naquela chamada**, use `?scenario=` ou o header `X-Mock-Scenario`.

## CLI

Prefere terminal? O pacote `packages/cli` expõe os mesmos passos da extensão:

```bash
devmock init [dir]                                  # cria .devmock/
devmock start [dir]                                 # sobe o mock server em :4010
devmock generate <schema> [dir] [--records N] [--seed S] [--out arq]
devmock export [dir]                                # 6 artefatos + .hashes.json
devmock import <arquivo> [dir] [--force]            # OpenAPI → schemas/
devmock validate <baseUrl> [dir]                    # API real × contrato
```

![Quickstart pela CLI: init, generate, start, curl e export](docs/media/cli-quickstart.png)

## CI (GitHub Actions)

Leve a validação para o pipeline com a [DevMock Action](https://github.com/GabrielLeandroSilva/devmock-action) (`v0.1.0`): a cada pull request ela compara a API real com o contrato (`.devmock/` ou OpenAPI avulso), publica a tabela por endpoint no Job Summary e falha o job em breaking changes.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: GabrielLeandroSilva/devmock-action@v1
    with:
      contract: .devmock
      base-url: https://api.staging.exemplo.com
      fail-on: breaking # breaking (padrão) | warning | never
```

Outputs `compatible`, `warnings`, `breaking` e `result`; relatório em `devmock-report.md`; inputs `contract`, `base-url`, `fail-on`, `timeout-ms` e `report-path`. Sem token: a Action só faz `GET` na `base-url`. Veja o [README da Action](https://github.com/GabrielLeandroSilva/devmock-action#readme) e a [release v0.1.0](https://github.com/GabrielLeandroSilva/devmock-action/releases/tag/v0.1.0).

## Exemplo

```bash
# com o servidor rodando:
curl "http://localhost:4010/users?page=1&limit=5"
curl -X POST http://localhost:4010/users -H "Content-Type: application/json" -d "{}"
curl -X PUT http://localhost:4010/users/1 -H "Content-Type: application/json" -d "{\"name\":\"Ana\"}"
curl -X PATCH http://localhost:4010/users/1 -H "Content-Type: application/json" -d "{\"name\":\"Ana\"}"
curl -X DELETE http://localhost:4010/users/1

# forçar um cenário só nesta chamada:
curl "http://localhost:4010/users?scenario=Empty"
curl -H "X-Mock-Scenario: Forbidden" "http://localhost:4010/users"
```

Schema mínimo (`.devmock/schemas/user.json`):

```json
{
  "name": "User",
  "fields": [
    { "name": "id", "type": "uuid", "required": true },
    { "name": "name", "type": "string", "generator": "br.nome" },
    { "name": "cpf", "type": "string", "generator": "br.cpf" }
  ]
}
```

## Rotas custom

Sem `routes`, cada Schema expõe o CRUD padrão (`GET/POST /users`, `GET/PUT/PATCH/DELETE /users/:id`). Declare `routes` para caminhos e ações próprios:

```json
{
  "name": "User",
  "fields": [{ "name": "id", "type": "uuid", "required": true }],
  "routes": [
    { "method": "GET", "path": "/v1/users", "kind": "list", "summary": "Lista usuários" },
    { "method": "POST", "path": "/auth/login", "kind": "custom", "response": { "status": 200, "body": { "token": "abc" } } }
  ]
}
```

`kind`: `list`, `item`, `create`, `update`, `patch`, `delete` ou `custom` (usa `response.status`/`response.body`). `:param` casa um segmento; rota estática vence param. Rotas inválidas/duplicadas falham no start (e no `export`).

## DevMock × alternativas

| | **DevMock** | [MSW](https://github.com/mswjs/msw) | [Prism](https://github.com/stoplightio/prism) | [json-server](https://github.com/typicode/json-server) | [Mockoon](https://github.com/mockoon/mockoon) |
|---|---|---|---|---|---|
| Ponto de partida | Schema JSON (ou OpenAPI importado) | Handlers em código TS/JS | OpenAPI v2/v3 ou Postman Collection | Arquivo JSON | Ambiente criado na GUI |
| Onde roda | VS Code (extensão) ou CLI — mock server local | No processo do app/teste (Service Worker no browser, interceptores no Node) | CLI / servidor Node | CLI / servidor Node | App desktop + CLI/Docker |
| Gera mock a partir da fonte | Sim — mock + cenários por Schema | Sim — o handler responde o que você programar | Sim — respostas do spec | Sim — CRUD REST do JSON | Sim — rotas criadas na GUI |
| Exporta contrato, docs e tipos TS | Sim — OpenAPI JSON/YAML, JSON Schema, `types.ts`, Markdown e HTML | Não | Consome o spec; não gera tipos/docs | Não | Compatibilidade OpenAPI |
| Cenários de erro sem restart | Sim — 7 embutidos, por endpoint/requisição + `errorRate` | Via código (um handler por cenário/teste) | Respostas previstas no spec | Só com rotas/middlewares custom | Sim — regras por rota |
| Valida a API real contra o contrato | Sim — `Compatible / Warning / Breaking` | Não | Sim — validation proxy | Não | Não (proxy + logs de requests) |
| Dados brasileiros prontos | Sim — `br.cpf`, `br.cnpj`, `br.cep`, `br.pix`, `br.celular`… | Via código (ex.: Faker) | Exemplos do spec | Dados do arquivo | Templates (Handlebars) |
| Licença | MIT | MIT | Apache-2.0 | MIT | MIT |

> Comparação qualitativa feita em **dez/2026** a partir dos READMEs oficiais de cada projeto. Cada ferramenta tem seu ponto forte — MSW em testes e interceptação, Prism em validar OpenAPI, json-server em prototipar em segundos, Mockoon em GUI — e o DevMock é para quem quer o **contrato como fonte única dentro do VS Code**, com cenários, docs e validação no mesmo lugar.

## Roadmap

Próximas versões são planejadas **sem data** e priorizadas por feedback — veja o [Roadmap](https://github.com/GabrielLeandroSilva/Devmock/wiki/Roadmap). Já publicado: [Versões](https://github.com/GabrielLeandroSilva/Devmock/wiki/Vers%C3%B5es) · [Correções](https://github.com/GabrielLeandroSilva/Devmock/wiki/Corre%C3%A7%C3%B5es) · [Releases](https://github.com/GabrielLeandroSilva/Devmock/releases).

Última versão: **v1.5.0** — rotas completas por Schema: mapa de rotas, POST/PUT/PATCH/DELETE e ações custom no mock, na Tree e nas docs. Veja as [notas da release](https://github.com/GabrielLeandroSilva/Devmock/releases/tag/ext-v1.5.0).

## Links

- [Marketplace](https://marketplace.visualstudio.com/items?itemName=devmock.devmock-vscode)
- [Wiki — guia completo](https://github.com/GabrielLeandroSilva/Devmock/wiki)
- [Releases](https://github.com/GabrielLeandroSilva/Devmock/releases) · [Changelog](apps/extension/CHANGELOG.md)
- [Discussões](https://github.com/GabrielLeandroSilva/Devmock/discussions) — ideias, dúvidas e feedback
- [Reportar bug](https://github.com/GabrielLeandroSilva/Devmock/issues/new?template=bug.yml) · [Pedir funcionalidade](https://github.com/GabrielLeandroSilva/Devmock/issues/new?template=feature.yml)

## Contribuindo

Feedback, bug e ideia são bem-vindos — abra uma issue (ou Discussion) contando o que você tentou fazer e o que aconteceu. Para mandar código: leia o [CONTRIBUTING.md](CONTRIBUTING.md) (fluxo `des` → PR para `main`, testes e build obrigatórios).

## Desenvolvimento

Este repo é o monorepo (`packages/core`, `packages/cli`, `apps/extension`) + vault Obsidian de docs (`DevMock Cerebro`). Branches: `des` (diário) e `main` (estável, só via PR). Ver `package.json` (scripts `build`/`test`) e `.github/workflows/`.

## Licença

[MIT](LICENSE) © Gabriel Leandro Silva
