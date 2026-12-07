# ChronoGlass ⏳

[🇺🇸 Read in English](README.md)

> Um painel para times distribuídos: veja o horário local de cada pessoa, encontre a sobreposição do expediente e compartilhe as dailies de forma assíncrona.

**Demo:** [chronoglass.vercel.app](https://chronoglass.vercel.app)

**Status:** MVP. Os fluxos principais funcionam de ponta a ponta (login, visão do time, barra de sobreposição e feed de dailies).

## O problema

Times remotos espalhados por vários fusos perdem tempo perguntando "dá para ligar agora?" e fazendo dailies em que metade do time entra às 7h da manhã. O ChronoGlass mostra de relance quando cada pessoa está trabalhando e leva a atualização diária para um feed assíncrono.

## Funcionalidades

- **Cards do time:** horário local e função de cada pessoa, em tempo real.
- **Barra de sobreposição:** posiciona o expediente de 09:00 às 18:00 de cada membro numa mesma linha de 24 horas em UTC, deixando óbvio o melhor horário para uma reunião síncrona.
- **Feed de dailies assíncronas:** cada membro publica *ontem / hoje / impedimentos* sem precisar de chamada.
- **Login:** entrada com GitHub via Supabase Auth (OAuth).

## Stack

| Camada | Escolha |
| --- | --- |
| Framework | [Next.js 16](https://nextjs.org/) (App Router) + React 19 |
| Linguagem | TypeScript |
| Backend / BaaS | [Supabase](https://supabase.com/) (Postgres + Auth) |
| Estilo | Tailwind CSS 4, Framer Motion |
| Datas | `Intl.DateTimeFormat` (cálculo de fusos) + date-fns |

## Como a sobreposição funciona

Cada membro tem um fuso IANA (por exemplo `America/Sao_Paulo`). Para cada um, o ChronoGlass converte a janela local de 09:00 às 18:00 para UTC com `Intl.DateTimeFormat` e desenha um segmento numa barra de 24 horas. Onde os segmentos se acumulam é onde o time se sobrepõe. Como usa a base de fusos do próprio navegador, o horário de verão é tratado sem bibliotecas extras.

## Estrutura

```text
src/
├── app/            # Rotas do Next.js (painel e /login)
├── components/     # TeamMemberCard, TimeOverlapBar, StandupFeed, ...
└── lib/supabase.ts # Cliente do Supabase
```

## Como rodar

```bash
git clone https://github.com/dizodias/chronoglass.git
cd chronoglass
npm install
```

Crie um arquivo `.env.local` com as chaves do seu projeto Supabase (ative o provedor GitHub em Supabase → Authentication):

```bash
NEXT_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua-anon-key
```

O app usa duas tabelas: `profiles` (`name`, `role`, `timezone`, `avatar_url`) e `standups` (`user_id`, `yesterday`, `today`, `blockers`, `created_at`).

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000).

## Próximos passos

- Convites e workspaces por time
- Sugestão de horários de reunião a partir da sobreposição
- Notificação quando alguém publica a daily

## Licença

MIT © 2026 [Lucas Geisler Dias](https://dizodias.com)
