# respublica-br

Software aberto sobre dados públicos brasileiros, com IA onde ajuda.

O foco é construir infraestrutura local, auditável e reutilizável: **dado oficial primeiro**, regra determinística antes de modelo, IA local (Ollama) apenas na exceção ambígua e proveniência em cada registro.

## Estado atual

**Em desenho e organização (dez/2026) — sem código implementado ainda.**

Os repositórios desta organização foram criados com `README.md`, `LICENSE` e `docs/` para registrar a arquitetura, as fontes conhecidas, as armadilhas já mapeadas e a separação entre as peças. Nenhuma funcionalidade está pronta ou em produção aqui.

## Arquitetura em uma frase

- **Pacotes por fonte** (Go) apenas baixam e parseiam fontes oficiais, devolvendo registros fiéis com proveniência.
- **Garimpo Público** (`garimpo-publico`, Go + Postgres) consome os pacotes, guarda o bruto imutável, limpa, resolve entidades, cruza dados e expõe API REST e MCP — **sem interface própria e sem uso de negócio embutido**.
- **Frentes** consomem o Garimpo: `ker-ia` (licitações, sem guardar dado próprio de mineração), `visualizador` (exploração e revisão de matches) e `anomalias` (sinais com trilha de evidência).

## Mapa de repositórios

### Núcleo
- [`coleta`](https://github.com/respublica-br/coleta) — cliente HTTP auditável, cache, checksum, manifesto e retry (Go)
- [`identificadores`](https://github.com/respublica-br/identificadores) — tipos normalizados para CNPJ, CPF, IBGE e CNJ sobre `paemuri/brdoc` v5 (Go)
- [`ckan`](https://github.com/respublica-br/ckan) — cliente CKAN genérico sobre `coleta` (Go)
- [`extracao-documentos`](https://github.com/respublica-br/extracao-documentos) — *(nome de trabalho)* cascata PDF nativo → OCR dedicado → Docling → visão local
- [`garimpo-publico`](https://github.com/respublica-br/garimpo-publico) — base de dados e API/MCP nacional (Go, Postgres, River, chi, sqlc, goose)

### Pacotes por fonte — federal (Go)
- **Fase 0:** [`ibge`](https://github.com/respublica-br/ibge) · [`receita-cnpj`](https://github.com/respublica-br/receita-cnpj)
- **Fase 1:** [`pncp`](https://github.com/respublica-br/pncp) · [`comprasgov`](https://github.com/respublica-br/comprasgov) · [`transparencia-cgu`](https://github.com/respublica-br/transparencia-cgu) · [`transferegov`](https://github.com/respublica-br/transferegov)
- **Fase 2:** [`camara`](https://github.com/respublica-br/camara) · [`senado`](https://github.com/respublica-br/senado) · [`tse`](https://github.com/respublica-br/tse)
- **Fases 3–4:** [`precos-referencia`](https://github.com/respublica-br/precos-referencia) · [`tesouro-siconfi`](https://github.com/respublica-br/tesouro-siconfi) · [`saude`](https://github.com/respublica-br/saude) · [`educacao`](https://github.com/respublica-br/educacao) · [`cep`](https://github.com/respublica-br/cep) · [`trabalho`](https://github.com/respublica-br/trabalho)
- **Fase 5:** [`controle`](https://github.com/respublica-br/controle) · [`reguladoras`](https://github.com/respublica-br/reguladoras) · [`dou`](https://github.com/respublica-br/dou) · [`querido-diario`](https://github.com/respublica-br/querido-diario) · [`transporte`](https://github.com/respublica-br/transporte) · [`ciencia-cultura`](https://github.com/respublica-br/ciencia-cultura) · [`economia`](https://github.com/respublica-br/economia) · [`lexml`](https://github.com/respublica-br/lexml)
- **Fase 7:** [`ambiente`](https://github.com/respublica-br/ambiente) · [`judiciario`](https://github.com/respublica-br/judiciario)

### Pacotes por fonte — subnacional (Go)
- [`tribunais-de-contas`](https://github.com/respublica-br/tribunais-de-contas) — subpacotes por tribunal com massa/API
- [`transparencia-municipal`](https://github.com/respublica-br/transparencia-municipal) — conectores por fornecedor/padrão (`fiorilli`, `elotech`, `ipm`, `betha`, `sapl`, `pntp`)
- [`transparencia-estadual`](https://github.com/respublica-br/transparencia-estadual) — executivos estaduais por UF sobre `ckan` e APIs próprias

### Frentes e documentação
- [`ker-ia`](https://github.com/respublica-br/ker-ia) — frente de licitação (Lei 14.133); **stack a decidir**
- [`visualizador`](https://github.com/respublica-br/visualizador) — exploração do acervo, fila de revisão de matches e saúde das coletas
- [`anomalias`](https://github.com/respublica-br/anomalias) — regras R1–R14, alertas com evidência e vereditos
- Material geral ainda sem repositório próprio: `geral/docs/` (catálogo transversal de fontes públicas) e `geral/assets/` (logos da organização).

## Princípios

1. **Dado oficial primeiro:** sem inventar preço, código ou lei.
2. **Proveniência obrigatória:** URL, data de coleta, hash e método anexados por código, nunca por modelo.
3. **Erro nunca vira vazio:** falha, timeout, `403`, `404` e cobertura parcial são registrados explicitamente.
4. **Match probabilístico não é certeza:** nome nunca é chave de junção; revisão humana e veto de fonte primária.
5. **Licença MIT** no código (a licença dos dados é sempre a da fonte original, declarada ou não).
