# IntelliPath

Plataforma web de estudos que usa **Inteligência Artificial** para criar um caminho de aprendizagem
personalizado. O estudante digita o assunto que quer aprender e a plataforma gera um **roadmap de
estudos** com os principais tópicos em sequência, cada um com **videoaula** e **artigo**
recomendados, um **cronômetro Pomodoro** para manter o foco e uma **atividade (quiz)** gerada por IA
para testar o que foi aprendido.

![Tela inicial do IntelliPath](docs/screenshots/02-inicio.png)

## Equipe

Projeto acadêmico desenvolvido na disciplina de **[Nome da disciplina]** do curso de
**[Nome do curso]** da **[Nome da instituição]**.

- [Nome do integrante 1]
- [Nome do integrante 2]
- [Nome do integrante 3]
- [Nome do integrante 4]

Orientação: **Prof. [Nome do professor]**

---

## Funcionalidades

| Funcionalidade | Como funciona |
|---|---|
| **Roadmap gerado por IA** | O Gemini monta de 5 a 8 tópicos em ordem, do básico ao avançado |
| **Videoaulas** | Para cada tópico, a API do YouTube busca uma aula em português, exibida dentro da plataforma |
| **Artigos** | Para cada tópico, a API da Wikipédia busca o verbete em português com o tempo de leitura |
| **Pomodoro** | 25 min de foco e 5 min de pausa; o tempo continua ao trocar de página |
| **Progresso** | Tópicos marcados como concluídos ficam salvos; barra de progresso por trilha |
| **Atividade (quiz)** | O Gemini cria 5 perguntas de múltipla escolha por tópico; com 70% de acertos o tópico é concluído |
| **Histórico** | Cards com todas as trilhas, status e progresso; dá para excluir uma trilha |

| Meu Roadmap | Atividade (quiz) |
|---|---|
| ![Roadmap gerado por IA](docs/screenshots/03-roadmap.png) | ![Atividade com correção](docs/screenshots/04-atividade.png) |

## Tecnologias

- **Frontend:** React + Vite, React Router
- **Backend:** Supabase (PostgreSQL com RLS, autenticação e Edge Functions em Deno/TypeScript)
- **IA:** Google Gemini API
- **Conteúdo:** YouTube Data API v3 e API da Wikipédia
- **Hospedagem:** Vercel (frontend) e Supabase (banco e funções)

## Arquitetura

```
Navegador (React + Vite, hospedado na Vercel)
   │
   │  login, roadmaps, progresso, notas
   ├──────────────► Supabase Auth + Banco PostgreSQL (com RLS: cada aluno só vê os próprios dados)
   │
   │  "gerar roadmap de Python"
   ├──────────────► Edge Function "generate-roadmap"
   │                    ├─► Gemini API        (tópicos em JSON)
   │                    ├─► YouTube Data API  (1 vídeo por tópico)
   │                    └─► Wikipédia API     (1 artigo por tópico, sem chave)
   │
   │  "gerar atividade do tópico"
   └──────────────► Edge Function "generate-quiz"
                        └─► Gemini API        (5 perguntas de múltipla escolha)
```

As chaves do Gemini e do YouTube ficam **só no servidor**, como *secrets* das Edge Functions.
O frontend conhece apenas a URL e a chave pública (*anon*) do Supabase.

### Estrutura de pastas

```
intellipath/
├── src/
│   ├── App.jsx                  rotas, menu e login obrigatório
│   ├── index.css                estilos
│   ├── lib/supabase.js          conexão com o Supabase
│   ├── lib/api.js               todas as chamadas ao banco e às funções
│   ├── components/Pomodoro.jsx  cronômetro
│   ├── components/Quiz.jsx      atividade por tópico
│   └── pages/                   Login · Home · Roadmap · StudyRoom
├── supabase/
│   ├── schema.sql               banco completo (tabelas + segurança)
│   ├── 002_article_title.sql    atualização para bancos antigos
│   ├── 003_quiz.sql             atualização para bancos antigos
│   └── functions/
│       ├── generate-roadmap/    gera o roadmap (Gemini + YouTube + Wikipédia)
│       └── generate-quiz/       gera a atividade (Gemini)
├── .github/workflows/           mantém o Supabase gratuito ativo
├── docs/screenshots/            imagens deste README
├── vercel.json                  rotas do React na Vercel
└── .env.example                 modelo das variáveis do frontend
```

---

## Como rodar com as suas próprias chaves

O repositório **não inclui nenhuma chave**. Para rodar o IntelliPath, crie o seu próprio projeto
no Supabase e as suas chaves do Gemini e do YouTube. Todos têm plano gratuito.

### 1. Instalar as ferramentas
- **Node.js 20 ou superior** (recomendado 22 LTS): https://nodejs.org. Confira com `node -v`.
- **Git** e um editor, como o **VS Code**.
- Contas gratuitas:
  - Supabase: https://supabase.com
  - Google AI Studio (chave do Gemini): https://aistudio.google.com/apikey
  - Google Cloud Console (chave do YouTube): https://console.cloud.google.com

### 2. Baixar o projeto
```bash
git clone https://github.com/leozinleal/IntelliPath.git
cd IntelliPath
npm install
```

### 3. Criar o projeto no Supabase
1. No painel do Supabase, clique em **New project**.
2. Em **Project Settings → API**, copie a **Project URL** e a chave **anon / public**.
3. Copie o arquivo `.env.example` para `.env` e cole os valores:
   ```
   VITE_SUPABASE_URL=https://xxxx.supabase.co
   VITE_SUPABASE_ANON_KEY=eyJ...
   ```
   O `.env` está no `.gitignore` e **nunca** deve ir para o GitHub.
4. *(Opcional, para testes)* Em **Authentication → Sign In / Providers → Email**, desligue
   **Confirm email** para o cadastro entrar direto, sem e-mail de confirmação.

### 4. Criar o banco de dados
No Supabase, abra **SQL Editor → New query**, cole **todo** o conteúdo de `supabase/schema.sql`
e clique em **Run**. Em **Table Editor** devem aparecer 4 tabelas: `roadmaps`, `roadmap_topics`,
`quiz_questions` e `quiz_attempts`.

> Os arquivos `002_article_title.sql` e `003_quiz.sql` servem só para **atualizar** um banco
> criado com uma versão antiga do projeto. Em um banco novo, o `schema.sql` já cria tudo.

### 5. Gerar as chaves de API
- **Gemini:** em https://aistudio.google.com/apikey, clique em *Create API key*.
- **YouTube:** no Google Cloud Console, crie um projeto, vá em **APIs e serviços → Biblioteca**,
  ative a **YouTube Data API v3** e depois **Credenciais → Criar credenciais → Chave de API**.
- **Wikipédia:** não precisa de chave.

### 6. Publicar as Edge Functions
São **duas** funções: `generate-roadmap` e `generate-quiz`.

**Pelo terminal** (usa a CLI do Supabase via `npx`, sem instalar nada):
```bash
npx supabase login
npx supabase link --project-ref SEU_PROJECT_REF   # o "xxxx" da URL do projeto
npx supabase secrets set GEMINI_API_KEY=sua_chave_gemini YOUTUBE_API_KEY=sua_chave_youtube
npx supabase functions deploy generate-roadmap
npx supabase functions deploy generate-quiz
```

**Pelo painel** (sem terminal):
1. **Edge Functions → Secrets:** cadastre `GEMINI_API_KEY` e `YOUTUBE_API_KEY`.
2. **Edge Functions → Deploy a new function → Via Editor:** crie uma função com o nome exato
   `generate-roadmap` e cole o conteúdo de `supabase/functions/generate-roadmap/index.ts`.
3. Repita para `generate-quiz`, colando `supabase/functions/generate-quiz/index.ts`.

Os *secrets* valem para todas as funções do projeto.

| Secret | Obrigatório | Para que serve |
|---|---|---|
| `GEMINI_API_KEY` | Sim | Gerar roadmaps e atividades |
| `YOUTUBE_API_KEY` | Sim | Buscar as videoaulas |
| `GEMINI_MODEL` | Não | Trocar o modelo principal (padrão: `gemini-3.5-flash-lite`) |
| `GEMINI_FALLBACK_MODEL` | Não | Modelo reserva quando o principal está sobrecarregado (padrão: `gemini-flash-latest`) |

### 7. Rodar
```bash
npm run dev
```
Abra http://localhost:5173, crie uma conta e teste:

- [ ] Digitar um assunto (ex.: "Python") e clicar em **Gerar Roadmap**. Em ~5 a 15 s abre a trilha.
- [ ] Clicar em **Assistir Vídeo** para abrir a Sala de Estudo e em **Ler Artigo** para abrir a Wikipédia.
- [ ] Marcar tópicos como concluídos e recarregar a página (F5): o progresso continua.
- [ ] Iniciar o Pomodoro e trocar de página: o tempo continua.
- [ ] Na Sala de Estudo, clicar em **Gerar atividade**, responder e enviar: com 70% ou mais, o tópico é concluído.

### 8. *(Opcional)* Publicar na Vercel
1. Em https://vercel.com, clique em **Add New → Project** e **importe** o seu repositório
   (não use a opção de clonar).
2. O preset **Vite** é detectado sozinho. Em **Environment Variables**, cadastre
   `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` e clique em **Deploy**.
3. No Supabase, em **Authentication → URL Configuration**, coloque o endereço da Vercel em
   **Site URL** e adicione `https://seu-site.vercel.app/**` e `http://localhost:5173/**` em
   **Redirect URLs**.

O `vercel.json` já faz as rotas do React funcionarem ao recarregar a página.

### 9. *(Opcional)* Manter o Supabase gratuito ativo
O plano gratuito do Supabase **pausa o projeto após 1 semana sem uso**. O workflow
`.github/workflows/keep-supabase-alive.yml` faz uma consulta simples ao banco a cada 3 dias.
Para ativá-lo no seu repositório, cadastre em **Settings → Secrets and variables → Actions**:
`SUPABASE_URL` e `SUPABASE_ANON_KEY` (os mesmos valores do `.env`). Para testar, abra a aba
**Actions → Manter Supabase ativo → Run workflow**.

---

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| Tela "Carregando..." eterna ou erro de conexão | `.env` faltando ou com valores errados; reinicie o `npm run dev` após editar |
| "Configure os secrets GEMINI_API_KEY..." | Secrets não cadastrados (passo 6) |
| "A IA está com muitos acessos agora" | O Gemini está sobrecarregado ou a cota gratuita acabou; aguarde e tente de novo |
| "Não foi possível montar um roadmap para esse assunto" | O tema foi recusado pela IA (perigoso ou impróprio) |
| Erro ao gerar a atividade | A função `generate-quiz` não foi publicada (passo 6) |
| Tópicos com "Sem vídeo encontrado" | Chave do YouTube inválida, API não ativada ou cota diária esgotada |
| "new row violates row-level security" | Usuário não logado ou `schema.sql` rodado pela metade |
| Erro 404 ao recarregar uma página na Vercel | `vercel.json` ausente |
| Detalhes técnicos de um erro | Supabase → **Edge Functions → (função) → Logs** |

## Cotas e custos

Todos os serviços usados têm plano gratuito suficiente para testes:

- **Gemini:** com a chave no nível gratuito (sem faturamento ativado), não há cobrança; quando a
  cota acaba, a IA para de responder até a cota renovar.
- **YouTube:** 10.000 unidades por dia; cada busca custa 100. Um roadmap de 5 a 8 tópicos gasta
  ~600 a 900 unidades, ou seja, ~10 a 15 roadmaps por dia.
- **Supabase (Free):** até 2 projetos ativos por conta; pausa após 1 semana sem uso (veja o passo 9).
- **Vercel (Hobby):** gratuito para projetos pessoais e acadêmicos.

## Próximas etapas

- [x] Artigos reais da Wikipédia
- [x] Atividade (quiz) por tópico
- [ ] Quiz final da trilha (usando as perguntas já salvas em `quiz_questions`)
- [ ] Limite diário de gerações por usuário
- [ ] Sequência de dias estudados (*streak*) e histórico de ciclos Pomodoro
- [ ] Design final
