# JusCash Comunicações

Aplicação para consultar as comunicações processuais do Diário de Justiça Eletrônico Nacional (DJEN): cadastro e login, lista paginada com filtros (número do processo, tribunal e período), detalhe do processo com o selo "Transitou em julgado" e resumo de cada comunicação (bônus).

| | Produção |
|---|---|
| Front | https://juscash-web-zjso.onrender.com |
| API | https://juscash-api-hbyo.onrender.com (documentação em [`/docs`](https://juscash-api-hbyo.onrender.com/docs)) |

Hospedado no plano gratuito do Render: depois de um tempo sem uso, a API entra em repouso, e a primeira requisição pode levar até cerca de 1 minuto. Crie a sua conta em `/cadastro`; não há usuário pré-cadastrado.

**Entregáveis:**
- **Respostas da Parte 2:** [`RESPOSTAS.md`](RESPOSTAS.md).
- **Uso de IA:** [`AI_USAGE.md`](AI_USAGE.md).
- **Solução da P1:** [`problemas/01-migracao/solucao/`](problemas/01-migracao/solucao/).

## Visão geral

| Pasta | Conteúdo |
|---|---|
| `api/` | NestJS 11 + TypeScript + Prisma 6 + PostgreSQL 17. Autenticação JWT, consulta das comunicações e OpenAPI em `/docs`. |
| `web/` | Vite + React 19 + TypeScript + Tailwind 4, fiel ao Figma nas 6 larguras (1920, 1366, 1024, 768, 430 e 360). |
| `dados/` | JSONs do DJEN importados na subida da API (importação idempotente). |
| `problemas/` | Artefatos e solução da Parte 2. |
| `scripts/smoke.mjs` | Smoke test de ponta a ponta contra um ambiente local ou publicado. |
| `render.yaml` | Blueprint do deploy no Render (banco, API e front). |

**Rotas da API:**

| Rota | Autenticação | O que faz |
|---|---|---|
| `POST /auth/cadastro` | pública | Cria a conta: 400 para dados inválidos, 409 para e-mail já cadastrado |
| `POST /auth/login` | pública | Devolve `{ "accessToken": "<JWT>" }`; 401 para login errado |
| `GET /tribunais` | Bearer | Tribunais para o filtro |
| `GET /comunicacoes` | Bearer | Lista paginada (`page`, `pageSize` ≤ 50) com os filtros `numeroProcesso`, `tribunal`, `dataInicio` e `dataFim` (inclusivos) |
| `GET /processos/:numero` | Bearer | (bônus) Detalhe do processo e as suas movimentações |
| `POST /comunicacoes/:id/resumo` | Bearer | (bônus) Resumo da comunicação |

## Requisitos para execução local

- Docker e Docker Compose: sobem o banco, a API e o front.
- Node.js 24 (ou 20.19+) e npm: só para rodar os testes ou o modo de desenvolvimento fora do Docker.
- Python 3.10+, só para a solução da P1.

## Como rodar

```bash
git clone <url-do-repositorio> && cd <pasta>

cp .env.example .env            # defina JWT_SECRET com no mínimo 32 caracteres
docker compose up --build       # banco, API e front; use -d para liberar o terminal
```

Abra **http://localhost:5173**. Na subida, a API aplica as migrations e importa os dados (de forma idempotente); o front só sobe depois que a API responde.

| Serviço | Endereço no host | Observação |
|---|---|---|
| `web` | http://localhost:5173 | Build do Vite servido pelo Nginx, com fallback das rotas para o `index.html` |
| `api` | http://localhost:3000 | OpenAPI em `/docs` e `/docs-json`; o healthcheck usa `/docs` |
| `db` | localhost:5433 | PostgreSQL 17; os dados ficam no volume `db-data` |

| Variável (`.env` da raiz) | Padrão | Para que serve |
|---|---|---|
| `JWT_SECRET` | — (obrigatória) | Assinatura dos tokens; no mínimo 32 caracteres |
| `JWT_EXPIRES_IN` | `8h` | Validade do token |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | `juscash` | Credenciais do banco local |
| `DB_PORT`, `API_PORT`, `WEB_PORT` | `5433`, `3000`, `5173` | Portas publicadas no host |
| `VITE_API_URL` | `http://localhost:${API_PORT}` | Endereço da API **visto pelo navegador** (porta do host, não o nome `api` da rede do Docker). Entra no build do front: depois de mudar, rode `docker compose up --build` |
| `CORS_ORIGIN` | `http://localhost:${WEB_PORT}` | Origem aceita pela API; várias origens separadas por vírgula |
| `ANTHROPIC_API_KEY`, `RESUMO_MODELO` | vazia, `claude-opus-5-5` | Resumo com IA (opcional) |

Acesse o front por `localhost`, não por `127.0.0.1`: a origem precisa ser a mesma de `CORS_ORIGIN`.

**Parar:**

```bash
docker compose stop             # para os containers
docker compose down             # remove os containers; os dados do banco continuam no volume
docker compose down -v          # remove também o volume: o banco volta vazio e é reimportado na próxima subida (usuários criados são perdidos)
```

**Modo de desenvolvimento do front (opcional, com recarga automática):** pare o serviço `web` (`docker compose stop web`), porque ele ocupa a porta 5173, e rode:

```bash
cd web
cp .env.example .env            # VITE_API_URL=http://localhost:3000
npm ci
npm run dev                     # http://localhost:5173
```

Crie a sua conta em `/cadastro` e entre em `/login`. Não há usuário pré-cadastrado.

**Resumo com IA (opcional):** com `ANTHROPIC_API_KEY` no `.env`, o resumo usa o Claude (modelo em `RESUMO_MODELO`). Sem a chave, o resumo é extrativo: as frases mais relevantes do próprio texto. A resposta informa qual estratégia foi usada.

**Testes:**

```bash
(cd api && npm ci && npm test)             # unitários (61)
(cd api && npm run test:e2e)               # e2e (180); requer o banco do docker compose
(cd web && npm ci && npm test)             # Vitest + Testing Library (387)
(cd problemas/01-migracao/solucao && python -m pytest)  # P1 (73)
node scripts/smoke.mjs http://localhost:3000 http://localhost:5173
```

## Exemplos de requisições

```bash
API=http://localhost:3000

curl -s -X POST $API/auth/cadastro -H 'Content-Type: application/json' \
  -d '{"nome":"Maria Silva","email":"maria@example.com","senha":"senhaSegura123"}'          # 201

TOKEN=$(curl -s -X POST $API/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"maria@example.com","senha":"senhaSegura123"}' | sed 's/.*"accessToken":"\([^"]*\)".*/\1/')

curl -s $API/tribunais -H "Authorization: Bearer $TOKEN"

curl -s "$API/comunicacoes?page=1&pageSize=10&tribunal=TJSP&dataInicio=2025-01-01&dataFim=2025-12-31" \
  -H "Authorization: Bearer $TOKEN"
# { "items": [...], "page": 1, "pageSize": 10, "total": 123, "totalPages": 13 }

curl -s "$API/comunicacoes?numeroProcesso=5449024-33.2021.8.12.0119" -H "Authorization: Bearer $TOKEN"

curl -s "$API/processos/5449024-33.2021.8.12.0119?page=1" -H "Authorization: Bearer $TOKEN"

curl -s -X POST "$API/comunicacoes/<id>/resumo" -H "Authorization: Bearer $TOKEN"
# { "comunicacaoId": 1, "resumo": "...", "estrategia": "extrativo" }

curl -s -o /dev/null -w '%{http_code}\n' $API/comunicacoes   # 401 sem token
```

## Deploy (Render)

O `render.yaml` descreve os três serviços:

| Serviço | Tipo |
|---|---|
| `juscash-db` | PostgreSQL 17 |
| `juscash-api` | Docker, a partir de `api/Dockerfile`; roda as migrations e a importação na subida |
| `juscash-web` | Site estático, com rewrite para o roteamento do SPA |

1. No Render: **New → Blueprint**, aponte para este repositório.
2. Preencha as variáveis marcadas como `sync: false`:
   - em `juscash-api`: `CORS_ORIGIN` (URL do front) e, se quiser, `ANTHROPIC_API_KEY`;
   - em `juscash-web`: `VITE_API_URL` (URL da API).
   - O `JWT_SECRET` é gerado pelo Render.
3. Depois do primeiro deploy, confira com `node scripts/smoke.mjs <API_URL> <WEB_URL>`.

Os endereços `.onrender.com` são definidos na criação do serviço. Se o nome já estiver em uso, o Render acrescenta um sufixo (aqui, `-zjso` e `-hbyo`). Por isso, `CORS_ORIGIN` e `VITE_API_URL` só podem ser preenchidas com as URLs reais. Depois de mudar `VITE_API_URL`, é preciso refazer o build do front (**Manual Deploy → Clear build cache & deploy**), porque o valor entra no build.

**Produção (03/12/2026):** o smoke test passou nos 16 casos (cadastro, login, tribunais, lista com filtros, detalhe, resumo e CORS):

```bash
node scripts/smoke.mjs https://juscash-api-hbyo.onrender.com https://juscash-web-zjso.onrender.com
```

## Fluxo de trabalho do Kanban

O quadro é o GitHub Projects do repositório, com as colunas **Backlog → Em andamento → Em revisão → Concluído**.

**Os cards:**
- Cada card é uma história do planejamento: épicos 1 a 6, cada um com critérios de aceite.
- O planejamento foi feito com o BMAD Method: PRD, UX, arquitetura e histórias.

**O fluxo de cada história:**
1. **Backlog → Em andamento** quando a implementação é autorizada.
2. **Em andamento:** código e testes, numa branch por marco (`feature/api-auth`, `feature/api-comunicacoes`, `feature/web`, `feature/parte-2`).
3. **Em revisão:** revisão do código (em várias rodadas, com mais de um revisor), correção dos achados com teste que prova a correção, e lint, tipos, build e testes passando.
4. **Concluído:** commits incrementais por história, depois da revisão.

## Decisões técnicas

- **Contrato do PDF imutável:** rotas, parâmetros e status exatamente como no enunciado. A listagem devolve o envelope `{ items, page, pageSize, total, totalPages }`.
- **Autenticação:**
  - o guard JWT é global, e uma rota pública precisa ser marcada de forma explícita;
  - o JWT usa HS256, com o segredo (de no mínimo 32 caracteres) só no ambiente;
  - a senha é guardada com hash.
- **Número CNJ:** com ou sem máscara, é normalizado para 20 dígitos na entrada. O banco guarda o número e a máscara, e a resposta exibe a máscara.
- **Consultas:** filtros, ordenação (data desc, id desc) e paginação acontecem só no servidor, com `where` tipado do Prisma (sem SQL concatenado). As datas são `DATE`, e os filtros são inclusivos e sem fuso.
- **Trânsito em julgado:** é calculado na API a partir do texto; o front só exibe.
- **Importação dos dados:** é idempotente e auditável (upsert pela chave da fonte e registro dos rejeitados com o motivo).
- **Front:**
  - **Fidelidade ao Figma:** os tokens (cores, tipografia, raios, sombras e medidas) vieram da decodificação do próprio arquivo do Figma, e não de amostras dos PNGs.
  - **Estado na URL:** a página e os filtros ficam na URL, com TanStack Query no lugar do estado global.
  - **Sessão:** o token fica no `sessionStorage`, e as rotas protegidas levam o destino validado até o login.
- **Resumo (bônus):** é extrativo por padrão, sem chave e determinístico. Com `ANTHROPIC_API_KEY`, usa o Claude, com fallback para recusas, e qualquer falha volta ao extrativo. Nada é gravado.

## Premissas, bloqueios e o que ficou de fora

**Premissas:**
- **Fonte da verdade:** o PDF do case prevalece sobre o `ENUNCIADO.md` nas divergências.
- **Telas sem desenho no Figma:** seguem a identidade visual, sem funcionalidades novas. É o caso do "Ler mais" no card, do estado de carregando do resumo e dos estados de erro.
- **Cabeçalho do detalhe:** segue o frame principal de 1366 (com o selo SIJ e o sino) em todas as larguras, porque os frames responsivos o desenham sem esses elementos.

**Bloqueios:** nenhum. O deploy está no ar no Render (veja o início deste README).

**O que ficou de fora:**
- **Menu lateral:** o item "Enviar" é só visual, e o sino fica desabilitado, porque essas funções não fazem parte do escopo. Uma função de envio está prevista como melhoria futura e depende de uma especificação, já que o enunciado e o Figma não a definem.
- **Volta à lista:** o link "Diário Oficial" volta para a lista sem os filtros; o botão Voltar do navegador preserva os filtros.

## Horas gastas

| Parte | Horas |
|---|---|
| Parte 1 — API | 11 h |
| Parte 1 — Front | 22,5 h |
| Parte 2 — Problemas | 2 h |
| **Total** | **35,5 h** |

Medido pelos registros de sessão do Claude Code (27/11 a 01/12/2026), sem as pausas acima de 30 minutos. Não inclui atividades realizadas fora da sessão, como leitura, revisão, testes e commits manuais.
- **API:** inclui 1,7 h de planejamento (análise do PDF e do Figma e artefatos BMAD).
- **Front:** inclui o bônus do resumo, a documentação e a preparação do deploy.
