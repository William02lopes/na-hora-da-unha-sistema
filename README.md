# Na Hora da Unha 💅

SaaS de agendamentos online para manicures profissionais.

## Stack

- **Frontend:** Next.js 14 + TailwindCSS + Framer Motion
- **Backend:** Supabase (PostgreSQL + Auth + Storage)
- **Pagamentos:** Cakto (webhook)
- **WhatsApp:** Z-API ou Evolution API
- **Deploy:** Vercel

---

## 🚀 Setup Rápido

### 1. Clone e instale

```bash
git clone <repo>
cd na-hora-da-unha
npm install
```

### 2. Configure o Supabase

1. Crie um projeto em [supabase.com](https://supabase.com)
2. Vá em **SQL Editor** e cole o conteúdo de `supabase/migrations/001_schema.sql`
3. Execute — isso cria todas as tabelas, políticas RLS e triggers

### 3. Configure as variáveis de ambiente

Copie `.env.local` e preencha:

```
NEXT_PUBLIC_SUPABASE_URL=        # Dashboard Supabase > Settings > API
NEXT_PUBLIC_SUPABASE_ANON_KEY=   # Dashboard Supabase > Settings > API
SUPABASE_SERVICE_ROLE_KEY=       # Dashboard Supabase > Settings > API

NEXT_PUBLIC_APP_URL=https://seudominio.com.br

CAKTO_WEBHOOK_SECRET=            # Configure no painel Cakto
NEXT_PUBLIC_CAKTO_CHECKOUT_URL=https://pay.cakto.com.br/n6py9h3_904848

WHATSAPP_API_URL=                # Z-API ou Evolution API
WHATSAPP_API_TOKEN=
WHATSAPP_CLIENT_TOKEN=
```

### 4. Configure o webhook do Cakto

No painel da Cakto, configure o webhook para:
```
https://seudominio.com.br/api/webhooks/cakto
```

Eventos a ativar:
- `payment.approved`
- `subscription.activated`
- `subscription.cancelled`

### 5. Rode localmente

```bash
npm run dev
```

Acesse: http://localhost:3000

---

## 📁 Estrutura de Rotas

| Rota | Descrição |
|------|-----------|
| `/` | Landing page |
| `/register` | Cadastro (7 dias grátis) |
| `/login` | Login |
| `/dashboard` | Painel principal |
| `/dashboard/appointments` | Agendamentos |
| `/dashboard/services` | Serviços |
| `/dashboard/clients` | Clientes |
| `/dashboard/financial` | Financeiro |
| `/dashboard/portfolio` | Portfólio |
| `/dashboard/reviews` | Avaliações |
| `/dashboard/coupons` | Cupons |
| `/dashboard/subscription` | Assinatura |
| `/booking/[slug]` | Página pública de agendamento |
| `/blocked` | Acesso bloqueado |

---

## 🌐 Deploy na Vercel

```bash
npm install -g vercel
vercel login
vercel --prod
```

Configure as variáveis de ambiente no painel da Vercel em:
**Settings > Environment Variables**

---

## 💳 Fluxo de Pagamento

```
Cadastro
  └─ 7 dias trial grátis
       ├─ Middleware verifica trial_expiration
       │    └─ Expirou → redireciona /blocked
       └─ /blocked → link Cakto → pagamento
            └─ Webhook Cakto → POST /api/webhooks/cakto
                 └─ subscription_status = 'active'
                 └─ next_payment_date = now + 30 dias
```

---

## 📱 WhatsApp (Z-API)

1. Crie uma instância em [z-api.io](https://z-api.io)
2. Conecte seu número via QR Code
3. Preencha `WHATSAPP_API_URL` e tokens no `.env.local`

As confirmações e lembretes são enviados automaticamente via API.

---

## 🔒 Segurança

- Row Level Security (RLS) ativo em todas as tabelas
- Cada manicure só acessa seus próprios dados via `user_id`
- Webhook validado com HMAC SHA-256
- Autenticação via Supabase Auth (JWT)
