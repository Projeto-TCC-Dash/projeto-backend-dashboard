# FinAI Dashboard — Backend API

API REST da plataforma de inteligência financeira pessoal desenvolvida como Trabalho de Conclusão de Curso (Ciência da Computação — UVA, 2026), projetada para operar em conjunto com o [frontend](https://github.com/Projeto-TCC-Dash/projeto-frontend-dashboard).

O sistema adota o modelo **BYOK (Bring Your Own Key)** para uso do Google Gemini sem custos de inferência para o mantenedor, com execução compatível tanto com ambiente local/Docker quanto com deploy *serverless* (Vercel + MongoDB Atlas).

## Principais Recursos

- **Autenticação e Sessões**: cadastro/login com `bcryptjs` e JWT, vínculo opcional com Google OAuth 2.0 e revogação explícita de sessões (`jti` com índice TTL).
- **Segurança BYOK e LGPD**: chaves da API Google Gemini armazenadas com criptografia autenticada `AES-256-GCM` e remoção determinística de PII (CPF, CNPJ, agência/conta e códigos) antes de persistência ou envio à IA.
- **Ingestão de Extratos**: importação idempotente de arquivos `.ofx` e `.csv` (UTF-8 e Windows-1252) com deduplicação por `externalId` e edição manual.
- **IA e Análise Financeira**: categorização em lote, diagnóstico mensal com cache TTL de 24h invalidado por hash de estado, análise multi-mês (3, 6 e 12 meses) e consultor em streaming via SSE.
- **Planejamento e Exportação**: gestão multiconta com segregação de pagamento de faturas, orçamentos mensais, carteira de investimentos por macroclasses, triagem fiscal (IRPF/PJ + OCR de comprovantes) e exportação em CSV (com proteção contra *Formula Injection*), XLSX e PDF.

## Stack

- **Runtime & Framework**: Node.js 20, TypeScript (strict), Fastify 4, Zod
- **Banco de Dados**: MongoDB 7 / MongoDB Atlas (Mongoose ODM)
- **IA**: Google Gemini (`gemini-3.5-flash-lite`) via `@google/genai`
- **Testes & Infra**: Vitest, Docker Compose

## Configuração e Execução

### 1. Variáveis de Ambiente

Copie o arquivo de exemplo e ajuste as variáveis necessárias:

```bash
cp .env.example .env
```

Principais variáveis definidas em [`.env.example`](.env.example):

- `MONGODB_URI`: string de conexão do MongoDB (padrão local: `mongodb://localhost:27017/financial_db`).
- `JWT_SECRET`: segredo para assinatura dos tokens JWT (mínimo 32 caracteres).
- `ENCRYPTION_KEY`: chave mestra para cifragem `AES-256-GCM` (32 caracteres ASCII ou 64 hexadecimais).
- `GOOGLE_GENERATIVE_AI_API_KEY` *(opcional)*: usada pelo `npm run seed` para pré-vincular a chave ao usuário de teste.
- `GOOGLE_CLIENT_ID` e `CORS_ORIGINS` *(opcionais)*: validação do Google OAuth e origens permitidas (padrão dev: `http://localhost:3001`).

### 2. Executando com Docker Compose

```bash
docker compose up --build -d
docker compose logs -f api
```

Para encerrar:

```bash
docker compose down
```

### 3. Executando Localmente

Requer Node.js 20+ e uma instância do MongoDB acessível na porta `27017`:

```bash
npm install
npm run dev
```

A API sobe em `http://localhost:3000`.

### 4. Seed e Dados de Demonstração

Para popular o banco com um usuário de teste (`teste.usuario@exemplo.com` / `SenhaForte#123`), transações sintéticas e análise em cache:

```bash
npm run seed
```

Para o roteiro e os arquivos de demonstração da banca (`.ofx`, `.csv` e recibo `.pdf`), consulte [demo-banca/README-ARQUIVOS.md](demo-banca/README-ARQUIVOS.md).

## Documentação da API

Com o servidor em execução, a especificação OpenAPI 3.0 fica disponível em:

- **Swagger UI**: `http://localhost:3000/docs`
- **JSON**: `http://localhost:3000/docs/json`

Principais grupos de rotas: `/api/auth`, `/api/user`, `/api/accounts`, `/api/transactions`, `/api/analysis`, `/api/chat/stream`, `/api/budgets`, `/api/investments` e `/api/fiscal` (além de `/health`).

## Testes e Verificação

```bash
npm test            # Suíte de testes unitários e de integração (Vitest)
npm run typecheck   # Checagem estática de tipos (tsc --noEmit)
npm run test:flow   # Fluxo automatizado ponta a ponta
npm run build       # Build TypeScript (dist/)
```

## Escopo e Limitações

A ingestão bancária ocorre exclusivamente por arquivos `.ofx` e `.csv` exportados pelo próprio usuário (sem integração direta com APIs de Open Finance). Os módulos de investimentos e planejamento fiscal têm caráter estritamente auxiliar e não substituem aconselhamento regulado (CVM/ANBIMA) ou escrituração contábil oficial.

## Licença

Distribuído sob a licença ISC.
