# AGENTS.md — IntelliPath

Guia para agentes de IA (e pessoas) que forem trabalhar neste repositório.

## O que é

IntelliPath é uma plataforma web de estudos. O aluno digita um assunto, a IA (Gemini) monta uma trilha de 5 a 8 tópicos e, para cada tópico, o sistema busca uma videoaula no YouTube e um artigo da Wikipédia. Tem cronômetro Pomodoro, progresso por tópico e quiz de 5 perguntas gerado pela IA (70% de acertos conclui o tópico).

Produto publicado: https://intelli-path-beta.vercel.app

## Stack

- **Frontend:** React 19 + Vite, React Router. CSS puro em `src/index.css`.
- **Backend:** Supabase (PostgreSQL com RLS, Auth por e-mail e senha, Edge Functions em Deno/TypeScript).
- **APIs externas:** Gemini (`generateContent`), YouTube Data API v3, API de busca da Wikipédia (sem chave).
- **Hospedagem:** Vercel (frontend). `vercel.json` redireciona todas as rotas para o `index.html`.

## Estrutura

```
src/
  App.jsx                 rotas e sessão (sem login, mostra a tela de Login)
  lib/supabase.js         cliente do Supabase (lê VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY)
  lib/api.js              TODAS as chamadas ao banco e às Edge Functions
  pages/                  Login, Home (gerar + histórico), Roadmap, StudyRoom
  components/             Pomodoro (contexto global), Quiz
supabase/
  schema.sql              banco completo (roda em projeto novo)
  002_article_title.sql   migração: título do artigo da Wikipédia
  003_quiz.sql            migração: tabelas do quiz
  functions/generate-roadmap/index.ts   Gemini + YouTube + Wikipédia
  functions/generate-quiz/index.ts      Gemini (5 perguntas)
.github/workflows/        keep-alive do Supabase gratuito (a cada 3 dias)
docs/screenshots/         prints usados no README
```

## Comandos

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # gera dist/
npm run lint     # oxlint
```

Edge Functions (Supabase CLI):

```bash
supabase functions deploy generate-roadmap
supabase functions deploy generate-quiz
supabase secrets set GEMINI_API_KEY=... YOUTUBE_API_KEY=...
```

## Regras

1. **Chaves nunca no frontend.** `GEMINI_API_KEY` e `YOUTUBE_API_KEY` ficam só como secrets do Supabase. No frontend, só `VITE_SUPABASE_URL` e a chave `anon`.
2. **Nunca commitar `.env`.** Use `.env.example` como modelo.
3. **Toda tabela nova tem RLS** com a política "cada usuário só vê os próprios dados" (`auth.uid() = user_id`) e `user_id default auth.uid()`.
4. **Mudança no banco = arquivo de migração novo** (`004_...sql`) e o `schema.sql` atualizado junto, para quem começa do zero.
5. **Chamadas ao Supabase só em `src/lib/api.js`.** As telas não falam direto com o banco.
6. **Erros da IA viram mensagem amigável** (`FriendlyError`): recusa do modelo → 422, sobrecarga (503) → tenta 3x e usa o modelo reserva, depois avisa o aluno.
7. **Textos da interface em português do Brasil**, com linguagem simples.
8. **Fluxo de trabalho:** uma branch por tarefa (`feat/`, `fix/`, `docs/`, `chore/`), Pull Request para a `main`, e o time revisa antes do merge.
9. Ao terminar uma tarefa, atualize o `TASKS.md`.

## Como testar

- `npm run build` e `npm run lint` sem erros.
- Edge Functions: simular as respostas do Gemini (normal, recusa, 503, erro de chave) e conferir status e mensagem.
- Banco: rodar `schema.sql` + migrações num Postgres limpo e conferir que um usuário não acessa dados de outro.
- Telas: login, gerar roadmap, abrir tópico, Pomodoro, quiz, excluir roadmap, no computador e no celular.
