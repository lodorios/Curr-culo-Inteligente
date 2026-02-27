# 🎯 Currículo Inteligente

MVP de SaaS que usa IA (OpenAI GPT-4o) para gerar currículos profissionais otimizados para ATS, com pagamento via Mercado Pago e exportação em PDF.

---

## 🏗️ Stack

| Camada | Tecnologia |
|--------|-----------|
| Frontend | Next.js 14 (App Router) + Tailwind CSS |
| Backend | API Routes (Next.js) |
| Banco de dados | Supabase (PostgreSQL) |
| Autenticação | Supabase Auth |
| IA | OpenAI API (GPT-4o-mini) |
| Pagamento | Mercado Pago |
| PDF | Puppeteer + @sparticuz/chromium |
| Deploy | Vercel |

---

## 📁 Estrutura do projeto

```
src/
├── app/
│   ├── page.tsx                  # Landing page
│   ├── layout.tsx                # Layout raiz
│   ├── globals.css               # Estilos globais + classes do currículo
│   ├── auth/
│   │   ├── login/page.tsx        # Página de login
│   │   └── register/page.tsx     # Página de cadastro
│   ├── dashboard/
│   │   └── page.tsx              # Dashboard com currículos do usuário
│   ├── curriculo/
│   │   ├── novo/page.tsx         # Formulário de criação
│   │   └── preview/page.tsx      # Preview + paywall + download PDF
│   └── api/
│       ├── auth/callback/        # Callback OAuth Supabase
│       ├── curriculo/            # CRUD de currículos + chamada OpenAI
│       ├── pdf/                  # Geração de PDF com Puppeteer
│       └── pagamento/
│           ├── route.ts          # Criar preferência MP
│           └── webhook/route.ts  # Webhook de notificação MP
├── lib/
│   └── supabase/
│       ├── client.ts             # Cliente browser
│       └── server.ts             # Cliente server + admin
├── services/
│   ├── openaiService.ts          # Geração de currículo com IA
│   ├── paymentService.ts         # Integração Mercado Pago
│   └── pdfService.ts             # Geração de PDF
├── types/
│   └── index.ts                  # TypeScript types
└── middleware.ts                  # Proteção de rotas
```

---

## ⚙️ Setup local

### 1. Clone e instale dependências

```bash
git clone <repo-url>
cd curriculo-inteligente
npm install
```

### 2. Configure variáveis de ambiente

```bash
cp .env.example .env.local
```

Preencha cada variável no `.env.local`:

```env
# Supabase — encontre em: Settings > API
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# OpenAI — https://platform.openai.com/api-keys
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini

# Mercado Pago — https://www.mercadopago.com.br/developers
MERCADOPAGO_ACCESS_TOKEN=APP_USR-...
NEXT_PUBLIC_MERCADOPAGO_PUBLIC_KEY=APP_USR-...

# URL da aplicação
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Preço em centavos (1990 = R$ 19,90)
PRECO_CURRICULO_CENTAVOS=1990
```

### 3. Configure o banco de dados Supabase

No **SQL Editor** do Supabase, execute:

```sql
-- Cole o conteúdo de: supabase/migrations/001_initial_schema.sql
```

### 4. Configure a autenticação no Supabase

Em **Authentication > URL Configuration**:
- Site URL: `http://localhost:3000`
- Redirect URLs: `http://localhost:3000/api/auth/callback`

### 5. Rode o projeto

```bash
npm run dev
```

Acesse: [http://localhost:3000](http://localhost:3000)

---

## 🚀 Deploy na Vercel

### 1. Push para GitHub

```bash
git init && git add . && git commit -m "feat: MVP inicial"
git remote add origin <seu-repo>
git push -u origin main
```

### 2. Importe na Vercel

- Acesse [vercel.com](https://vercel.com) > New Project
- Selecione o repositório
- Adicione todas as variáveis de ambiente
- Deploy!

### 3. Configure o webhook do Mercado Pago

Após o deploy, adicione a URL de webhook no painel do MP:
```
https://seu-dominio.vercel.app/api/pagamento/webhook
```

> **Importante:** Para testes locais, use [ngrok](https://ngrok.com) para expor localhost:
> ```bash
> ngrok http 3000
> # Use a URL gerada como NEXT_PUBLIC_APP_URL
> ```

### 4. Atualize as Redirect URLs no Supabase

Em **Authentication > URL Configuration**, adicione:
```
https://seu-dominio.vercel.app/api/auth/callback
```

---

## 💳 Fluxo de pagamento

```
Usuário preenche formulário
       ↓
API /api/curriculo → OpenAI gera currículo otimizado
       ↓
Preview com conteúdo bloqueado (blur)
       ↓
Clica em "Pagar" → API /api/pagamento → Mercado Pago Checkout
       ↓
Usuário paga → MP envia webhook → /api/pagamento/webhook
       ↓
Webhook atualiza status para "pago" no banco
       ↓
Usuário retorna → Preview desbloqueado → Download PDF
```

---

## 🗄️ Schema do banco de dados

### `profiles`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | UUID (PK) | FK para auth.users |
| nome | TEXT | Nome do usuário |
| email | TEXT | E-mail |
| plano | TEXT | free / pro / enterprise |
| created_at | TIMESTAMPTZ | Data de criação |

### `curriculos`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | UUID (PK) | Identificador único |
| user_id | UUID (FK) | Dono do currículo |
| dados_originais | JSONB | Formulário preenchido |
| conteudo_ia | TEXT | HTML gerado pela OpenAI |
| status | TEXT | rascunho/gerado/pago/exportado |
| pagamento_id | TEXT | ID no Mercado Pago |

### `pagamentos`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | UUID (PK) | Identificador |
| curriculo_id | UUID (FK) | Currículo relacionado |
| mp_payment_id | TEXT | ID do pagamento no MP |
| valor_centavos | INTEGER | Valor cobrado |
| status | TEXT | pending/approved/rejected |

---

## 🔮 Melhorias futuras

### Produto
- [ ] **Plano Pro mensal** — geração ilimitada por R$ 29,90/mês
- [ ] **Múltiplos templates** — diferentes layouts de currículo
- [ ] **Carta de apresentação** — geração por IA integrada
- [ ] **Análise de aderência** — comparar currículo com descrição de vaga
- [ ] **Editor inline** — editar o currículo gerado antes de exportar
- [ ] **LinkedIn import** — importar dados via URL do perfil

### Técnico
- [ ] **Fila de processamento** — Upstash Queue para picos de uso
- [ ] **Cache de currículos** — Redis para respostas da IA
- [ ] **Testes E2E** — Playwright para fluxo completo
- [ ] **Rate limiting** — proteção da API OpenAI por usuário
- [ ] **Painel Admin** — métricas de uso e receita

### Escala
```
Plano Free:    1 currículo grátis (sem PDF)
Plano Start:   R$ 19,90/unidade (atual MVP)
Plano Pro:     R$ 29,90/mês — ilimitado
Plano Team:    R$ 99,90/mês — até 5 usuários
```

---

## 🧪 Testando localmente sem Mercado Pago

Para testar o fluxo de pagamento sem integração real, você pode:

1. Criar um endpoint de teste que marca o currículo como `pago` diretamente
2. Usar a [sandbox do Mercado Pago](https://www.mercadopago.com.br/developers/pt/docs/checkout-pro/additional-content/your-integrations/test/cards)

**Cartões de teste do Mercado Pago:**
- Aprovado: `5031 4332 1540 6351` | CVV: `123` | Venc: `11/25`
- Recusado: `4235 6477 2802 5682`

---

## 📝 Licença

MIT © Currículo Inteligente
