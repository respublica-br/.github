# respublica-br

Software aberto sobre dados públicos brasileiros, com IA onde ajuda.

O foco é construir infraestrutura local, auditável e reutilizável: **dado oficial primeiro**, regra determinística antes de modelo, IA local (Ollama) apenas na exceção ambígua e proveniência em cada registro.

## Estado atual

**Dez/2026 — plataforma principal implementada e autocontida.**

- [`garimpo-publico`](https://github.com/respublica-br/garimpo-publico) é um **monorepo Go único**: além da plataforma, ele incorpora **todos os pacotes de fontes** da organização em `internal/fontes/<nome>` (32 fontes, com testes), sem nenhuma dependência `github.com/respublica-br/*`. Os antigos repositórios separados por fonte foram integrados a ele e removidos em dez/2026.
- O garimpo já roda via Docker Compose (PostgreSQL + PostGIS/pgvector + Ollama local + app), com API REST, CLI de coleta/migração e **painel web em `/ui`** (templates embutidos no binário).
- [`anomalias`](https://github.com/respublica-br/anomalias), [`ker-ia`](https://github.com/respublica-br/ker-ia) e [`visualizador`](https://github.com/respublica-br/visualizador) seguem **somente documentação/planejamento** (sem código). A funcionalidade de visualização/revisão foi absorvida pelo `/ui` do garimpo; o repo `visualizador` permanece como registro do desenho.

## Arquitetura em uma frase

- **Garimpo Público** (`garimpo-publico`): Go + PostgreSQL 17 (`PostGIS` + `pgvector` + `pg_trgm` + `unaccent`), `chi`/`pgx`/`goose`/`cobra`, IA local via Ollama. Coleta o bruto com proveniência (URL, hash, ETag, manifesto), limpa, resolve entidades (chave forte → veto por fonte primária → score determinístico → Ollama só na zona cinza → revisão humana), cruza dados e expõe API REST + painel `/ui`. **MCP não está implementado** — é referência de desenho, não funcionalidade atual.
- **Fontes internas** (`internal/fontes/<nome>` no garimpo): cada pacote só baixa e parseia sua fonte oficial, devolvendo registros fiéis com proveniência. Não são mais bibliotecas externas publicadas.
- **Frentes** consumiriam o Garimpo: `ker-ia` (licitações, sem guardar dado próprio de mineração), `visualizador` (exploração e revisão de matches — hoje dentro do `/ui`) e `anomalias` (sinais com trilha de evidência).

## Fontes integradas no `garimpo-publico`

### Núcleo

- `coleta` — cliente HTTP auditável, cache, checksum, manifesto e retry (+ `coletatest` para testes)
- `identificadores` — CPF/CNPJ/IBGE/CNJ normalizados sobre `paemuri/brdoc` v5
- `ckan` — cliente CKAN genérico sobre `coleta`
- `extracao-documentos` — extração de texto/entidades de documentos (PDF/DOCX etc.)

### Federal

- `ibge` · `receita-cnpj` · `pncp` · `comprasgov` · `transparencia-cgu` · `transferegov`
- `camara` · `senado` · `tse` · `dou` · `lexml` · `querido-diario`
- `precos-referencia` (inclui `anp`, `bpscmed`, `sinapisicro`) · `tesouro-siconfi`
- `saude` · `educacao` · `trabalho` · `economia` · `ambiente` · `transporte` · `ciencia-cultura`
- `judiciario` · `reguladoras`
- `controle` (inclui `tcu`, `pgfn`, `siorg`)

### Subnacional

- `tribunais-de-contas` (inclui `tcers`) · `transparencia-estadual` · `transparencia-municipal` · `cep`

A documentação de cada fonte migrada foi preservada no garimpo, em `docs/fontes/<nome>/`.

## Repositórios da organização

| Repositório | Papel | Estado |
|---|---|---|
| [`garimpo-publico`](https://github.com/respublica-br/garimpo-publico) | Plataforma completa: coleta, banco, IA local, API REST e painel `/ui` — **inclui todas as fontes** | Implementado (Go + Postgres + Ollama, Docker) |
| [`anomalias`](https://github.com/respublica-br/anomalias) | Regras R1–R14, alertas com evidência e vereditos | Documentação/planejamento |
| [`ker-ia`](https://github.com/respublica-br/ker-ia) | Frente de licitação (Lei 14.133) | Documentação/planejamento; stack a decidir |
| [`visualizador`](https://github.com/respublica-br/visualizador) | Exploração do acervo, fila de revisão de matches e saúde das coletas | Documentação; funcionalidade absorvida pelo `/ui` do garimpo |
| [`.github`](https://github.com/respublica-br/.github) | Perfil público desta organização | Ativo |

Material transversal de referência (catálogo de fontes públicas e assets da organização) é mantido no workspace local em `geral/` e **não** é um repositório público.

## Como rodar

```bash
git clone https://github.com/respublica-br/garimpo-publico
cd garimpo-publico
cp .env.example .env
docker compose up -d --build
docker compose exec ollama ollama pull qwen2.5:7b
docker compose exec ollama ollama pull bge-m3
# painel em http://localhost:8080/ui
```

## Princípios

1. **Dado oficial primeiro:** sem inventar preço, código ou lei.
2. **Proveniência obrigatória:** URL, data de coleta, hash e método anexados por código, nunca por modelo.
3. **Erro nunca vira vazio:** falha, timeout, `403`, `404` e cobertura parcial são registrados explicitamente.
4. **Match probabilístico não é certeza:** nome nunca é chave de junção; revisão humana e veto de fonte primária.
5. **Licença MIT** no código (a licença dos dados é sempre a da fonte original, declarada ou não).
