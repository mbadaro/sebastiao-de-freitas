# Sebastião de Freitas — Exposição Histórica Digital

Acervo histórico digital sobre a vida, a trajetória e o legado de Sebastião de Freitas
(séculos XVI–XVII), português ligado à formação de São Paulo colonial.

- **Site publicado:** <https://sebastiaodefreitas.com.br>
- **Método:** Spec-Driven Development com [Spec Kit](https://github.com/github/spec-kit)
  (constituição → especificação → plano → tarefas → implementação).

---

## Arquitetura em uma frase

**Site estático gerado no build:** o acervo fica em arquivos Markdown e YAML, o
[Astro](https://astro.build) (gerador de site estático) lê, valida e transforma esse
acervo em HTML puro, e o GitHub Pages serve os arquivos prontos. Não há servidor de
aplicação, banco de dados nem API em produção.

```text
 conteudo/ (Markdown + YAML)          src/ (código Astro)
        │                                   │
        └──────────────┬────────────────────┘
                       ▼
             npm run build  (Astro)
   ┌─────────────────────────────────────────────┐
   │ 1. Carrega as coleções (content.config.ts)  │  ← esquemas Zod: regras da Constituição
   │ 2. Confere integridade (lib/integridade.ts) │  ← ligações, "fato" com fonte real
   │ 3. Processa marcadores :fonte (remark)      │  ← todo parágrafo precisa de fonte
   │ 4. Gera mapas SVG (lib/mapa.ts + d3-geo)    │  ← nenhum código de mapa no navegador
   │ 5. Gera páginas HTML, sitemap, CSP          │
   └─────────────────────────────────────────────┘
                       ▼
                    dist/  ──►  GitHub Pages  ──►  sebastiaodefreitas.com.br
```

**Se qualquer regra de validação falhar, o build é interrompido e nada é publicado** —
é essa a garantia de qualidade do acervo.

### Decisões principais

| Decisão | Por quê |
|---|---|
| Site estático (Astro, `output: 'static'`) | Custo quase zero, sem servidor para manter, longevidade (Princípios VII e IX) |
| Conteúdo separado do código (`conteudo/`) | Acrescentar um acontecimento ou capítulo não exige mexer em código |
| Validação no build (esquemas Zod + verificação de integridade) | As regras históricas da Constituição viram erro de compilação, não revisão manual |
| Marcadores no Markdown (`:fonte{...}`, `::divergencia{...}`) | Cada afirmação carrega sua natureza (fato, historiografia, tradição, hipótese) e sua fonte |
| Mapas gerados como SVG no build | Funcionam sem JavaScript e sem serviço de mapas externo |
| JavaScript mínimo no navegador | Só pequenos scripts de interação (navegação, filtro da linha do tempo); tudo funciona sem JS |
| CSP restrita a `'self'` | Nenhum recurso de terceiros: fontes tipográficas e imagens servidas pelo próprio domínio |

As justificativas completas estão em `specs/001-acervo-mvp/plan.md` (decisões D1–D11).

---

## Estrutura de pastas

```text
sebastiao-de-freitas/
├── conteudo/                  ACERVO — o que o leitor lê (Markdown + YAML)
│   ├── capitulos/             Capítulos da exposição (01-origem-em-portugal.md …)
│   ├── paginas/               Páginas temáticas: início, sefarditas, sobre
│   ├── acontecimentos.yaml    Eventos da linha do tempo
│   ├── lugares.yaml           Lugares do mapa (coordenadas, precisão, vista)
│   ├── trajetos.yaml          Deslocamentos entre lugares (documentado / presumido)
│   ├── pessoas.yaml           Família e vínculos notáveis
│   ├── referencias.yaml       Fontes em ABNT (primária, secundária, informal)
│   ├── divergencias.yaml      Versões conflitantes entre fontes
│   ├── imagens.yaml           Metadados de imagens (alt, crédito, licença)
│   └── alteracoes.yaml        Histórico de revisões do acervo
│
├── src/                       APLICAÇÃO Astro
│   ├── content.config.ts      Esquemas das coleções — as regras de validação do acervo
│   ├── pages/                 Cada arquivo vira uma rota (ex.: exposicao/[slug].astro)
│   ├── components/            Blocos de interface (Mapa, LinhaDoTempo, PessoaCard …)
│   ├── layouts/               Layout base (cabeçalho, rodapé, SEO, Open Graph)
│   ├── lib/                   Lógica de build: integridade, mapas, datas, ligações
│   ├── plugins/remark-fonte.ts  Interpreta os marcadores :fonte e ::divergencia
│   ├── styles/                Tokens de design, tipografia e CSS global
│   └── assets/                Imagens processadas pelo Astro
│
├── public/                    Copiado sem alteração para o site (CNAME, robots, fontes, og/)
├── dados-geo/                 Contornos geográficos (Natural Earth, domínio público)
├── scripts/                   Utilitários avulsos (recorte do mapa de São Vicente)
├── tests/
│   ├── e2e/                   Testes ponta a ponta no navegador (Playwright + axe)
│   └── validacao/             Testes que provam que conteúdo inválido derruba o build
│
├── specs/001-acervo-mvp/      SDD: spec, plano, tarefas, modelo de dados, contratos
├── .specify/                  Spec Kit: constituição (memory/), templates e scripts
├── .claude/skills/            Comandos /speckit-* para o Claude Code
├── pesquisa/                  Catálogo de fontes e fichamento (trabalho; não publicado)
└── .github/workflows/         CI (verificação) e publicação no GitHub Pages
```

### Rotas do site

| Rota | Conteúdo |
|---|---|
| `/` | Página inicial |
| `/exposicao/` e `/exposicao/<slug>/` | Sumário e capítulos da exposição |
| `/sefarditas/` | Contexto: judeus sefarditas e cristãos-novos |
| `/linha-do-tempo/` | Acontecimentos em ordem cronológica |
| `/mapa/` e `/lugares/<id>/` | Mapa (duas vistas) e página de cada lugar |
| `/familia/`, `/familia/<id>/`, `/familia/vinculos-notaveis/` | Família e vínculos |
| `/fontes/` | Todas as referências, com "onde é usada" |
| `/sobre/` e `/sobre/historico-de-revisoes/` | Método do projeto e registro de alterações |

As rotas são **permanentes** depois de publicadas (contrato em
`specs/001-acervo-mvp/contracts/rotas.md`).

---

## Como executar localmente

### Pré-requisitos

- **Node.js 26** (o Astro 7 exige Node ≥ 22.23) e **npm 11** — confira com `node -v` e `npm -v`
- Git

### Passo a passo

```bash
git clone <url-do-repositorio>
cd sebastiao-de-freitas
npm install                     # instala as dependências (node_modules/)
npm run dev                     # servidor local com recarga automática
```

Abra <http://localhost:4321/>. Ao salvar um arquivo em `conteudo/` ou `src/`, a página
recarrega sozinha. `Ctrl+C` encerra o servidor.

Para ver o site **exatamente como será publicado**:

```bash
npm run build                   # gera o site estático em dist/
npm run preview                 # serve dist/ em http://localhost:4321/
```

### Comandos

| Comando | O que faz |
|---|---|
| `npm install` | Instala as dependências |
| `npm run dev` | Servidor de desenvolvimento com recarga automática |
| `npm run build` | Valida o acervo e gera o site estático em `dist/` |
| `npm run preview` | Serve o conteúdo de `dist/` para conferência |
| `npm run validar` | Verifica tipos TypeScript (`astro check`) e gera o site |
| `npm run test:validacao` | Prova que conteúdo inválido faz o build falhar |
| `npm test` | Testes ponta a ponta: acessibilidade, layout em 360 px, SEO, links |

Antes do primeiro `npm test`, instale o navegador do Playwright:
`npx playwright install chromium`. O `npm test` sobe o `preview` sozinho, mas precisa de
um `npm run build` feito antes.

---

## Como editar o acervo

O fluxo normal de manutenção **não exige mexer em `src/`**:

1. Edite os arquivos em `conteudo/`.
2. Rode `npm run build` — se alguma regra for violada, o erro aparece em português,
   indicando o arquivo e o item.
3. Confira com `npm run preview` e faça o commit.

Toda afirmação de capítulo precisa de um marcador de fonte com a sua natureza:

```markdown
Sebastião de Freitas chegou ao Brasil em 1591, como soldado
:fonte{nat=historiografia ref="silva-leme-v7" p="168-169"}.

::divergencia{id=titulo-marques-das-minas}
```

- `nat` — `fato`, `historiografia`, `tradicao` ou `hipotese` (aparece como selo para o leitor)
- `ref` — `id` de uma referência em `referencias.yaml`; `p` — página(s)
- `::divergencia` — insere o bloco com as versões conflitantes de `divergencias.yaml`

### Regras que o build impõe

- Parágrafo de capítulo sem `:fonte` → falha.
- `fato` sustentado só por fonte informal ou `sem-fonte` → falha.
- Referência, lugar, pessoa ou acontecimento citado que não existe → falha.
- Pessoa sem óbito e nascida há menos de 100 anos (privacidade) → falha.
- Imagem sem `alt`, crédito ou licença → falha.
- Trajeto "documentado" sem fonte formal → falha.
- Divergência com menos de duas versões → falha.

O formato de cada arquivo está em `specs/001-acervo-mvp/data-model.md` e
`specs/001-acervo-mvp/contracts/conteudo.md`.

---

## Publicação e CI

Dois workflows do GitHub Actions rodam a cada `push` no `main`:

| Workflow | Arquivo | O que faz |
|---|---|---|
| **CI** | `.github/workflows/ci.yml` | `npm audit`, `validar`, `test:validacao` e testes ponta a ponta |
| **Publicar** | `.github/workflows/publicar.yml` | Gera o site e publica no GitHub Pages |

O domínio próprio é configurado por `public/CNAME`. O Dependabot
(`.github/dependabot.yml`) abre PRs de atualização de dependências.

---

## Documentos do projeto (SDD)

| Documento | Caminho |
|---|---|
| Constituição (9 princípios: rigor histórico, fontes, privacidade, acessibilidade, simplicidade…) | `.specify/memory/constitution.md` |
| Especificação (requisitos FR-xxx e critérios SC-xxx) | `specs/001-acervo-mvp/spec.md` |
| Plano técnico e decisões D1–D11 | `specs/001-acervo-mvp/plan.md` |
| Tarefas (T001–T086) | `specs/001-acervo-mvp/tasks.md` |
| Modelo de dados e contratos | `specs/001-acervo-mvp/data-model.md`, `contracts/` |
| Roteiro de verificação | `specs/001-acervo-mvp/quickstart.md` |

## Licenças de terceiros

- Tipografia: Playfair Display e Source Sans 3 (SIL Open Font License — `public/tipografia/`)
- Dados geográficos: [Natural Earth](https://www.naturalearthdata.com) (domínio público)
