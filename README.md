# FIT.AI

Frontend da plataforma FIT.AI — uma experiência mobile-first para acompanhar treinos, planos de exercícios, consistência e evolução física. O projeto utiliza Next.js 16, React 19 e integração com uma API REST por meio de clientes gerados com Orval.

## Funcionalidades

- Login com Google via Better Auth
- Proteção de rotas com sessão autenticada
- Onboarding guiado por Coach AI
- Página inicial com treino do dia e sequência de dias treinados
- Visualização da consistência semanal
- Estatísticas e histórico de evolução
- Listagem de planos e dias de treino
- Execução de exercícios e conclusão de sessões
- Coach AI conversacional integrado à API
- Navegação fixa adaptada para o fluxo mobile

## Tecnologias

- [Next.js 16](https://nextjs.org/) — App Router e Server Components
- [React 19](https://react.dev/) — interface e gerenciamento de estado
- [TypeScript](https://www.typescriptlang.org/) — tipagem estática
- [Tailwind CSS 4](https://tailwindcss.com/) — estilização
- [shadcn/ui](https://ui.shadcn.com/) e Radix UI — componentes de interface
- [Better Auth](https://better-auth.com/) — autenticação com Google
- [Orval](https://orval.dev/) — geração de clientes para a API
- [AI SDK](https://sdk.vercel.ai/) — integração com o Coach AI
- [Nuqs](https://nuqs.47ng.com/) — estado na URL
- [Day.js](https://day.js.org/) — manipulação de datas
- ESLint e Prettier — qualidade e formatação

## Estrutura das rotas

- `/` — painel principal, consistência e treino do dia
- `/auth` — autenticação por Google
- `/onboarding` — início do onboarding com o Coach AI
- `/profile` — perfil do usuário e logout
- `/stats` — estatísticas e sequência de treinos
- `/workout-plans` — planos de treino disponíveis
- `/workout-plans/[id]` — detalhes de um plano
- `/workout-plans/[id]/days/[dayId]` — exercícios e execução de um dia de treino

## Pré-requisitos

- Node.js 20 ou superior
- npm
- Uma API FIT.AI compatível com a documentação Swagger

## Configuração

### 1. Instale as dependências

```bash
npm install
```

### 2. Configure as variáveis de ambiente

Crie um arquivo `.env.local` na raiz do projeto:

```env
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_BASE_URL=http://localhost:8081
```

| Variável | Descrição |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | URL base da API FIT.AI. Também é usada pelo Orval para gerar o cliente a partir do `/swagger.json`. |
| `NEXT_PUBLIC_BASE_URL` | URL pública deste frontend, usada no callback de autenticação. |

## Executando o projeto

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

A aplicação ficará disponível em:

```text
http://localhost:8081
```

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor Next.js na porta `8081` |
| `npm run build` | Gera o build de produção |
| `npm start` | Executa o build de produção |
| `npm run lint` | Executa o ESLint |

## Geração do cliente da API

A configuração do Orval está em `orval.config.ts`. Depois de configurar `NEXT_PUBLIC_API_URL`, execute:

```bash
npx orval --config orval.config.ts
```

O cliente gerado é salvo em:

```text
app/_lib/api/fetch-generated/index.ts
```

As requisições passam pelo adaptador `app/_lib/fetch.ts`, que envia os cookies da sessão e usa credenciais inclusivas.

## Estrutura principal

```text
app/
├── auth/                 # Login e autenticação
├── onboarding/           # Onboarding com Coach AI
├── profile/              # Perfil e logout
├── stats/                # Estatísticas e consistência
├── workout-plans/        # Planos e dias de treino
├── _components/          # Componentes compartilhados da aplicação
└── _lib/                 # Autenticação, fetch e cliente gerado da API
components/
└── ui/                   # Componentes base da interface
lib/
└── utils.ts              # Utilitários compartilhados
public/                   # Imagens e assets estáticos
```

## Build de produção

```bash
npm run build
npm start
```

Antes do deploy, confirme que `NEXT_PUBLIC_API_URL` e `NEXT_PUBLIC_BASE_URL` apontam para os ambientes corretos da API e do frontend.
