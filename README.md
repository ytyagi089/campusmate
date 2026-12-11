# CampusMate AI — Personalized Student Support

A full-stack starter application built with Next.js App Router, TypeScript, Supabase Auth/Postgres/pgvector, and the OpenAI Responses API.

## Included
- Student signup/sign-in with Supabase Auth
- Private student conversations and message history
- OpenAI-powered academic assistant
- Retrieval-augmented generation (RAG) over uploaded TXT/Markdown course notes
- Admin dashboard with conversation list
- Admin Human/AI mode switch; AI requests are blocked while a conversation is in Human mode
- Manual human replies
- Role-aware API checks and database Row Level Security (RLS)

## Important scope note
This is a deployable project starter, not a managed hosted service. You must create and configure your own OpenAI and Supabase projects, supply your own secrets, promote an admin account, test security and behavior, and deploy it. WhatsApp Cloud API, PDF parsing, email notifications, realtime push updates, rate limiting, audit logs, and institutional SIS/LMS integrations are not included in this version.

## Requirements
- Node.js 20.9+
- npm
- Supabase project
- OpenAI API key with API billing/usage enabled

## 1. Install
```bash
npm install
cp .env.example .env.local
```
On Windows PowerShell:
```powershell
Copy-Item .env.example .env.local
```

## 2. Create Supabase database
1. Create a project at https://supabase.com/dashboard
2. Open SQL Editor.
3. Paste and run `supabase/schema.sql`.
4. In Authentication → Providers, enable Email. For a quick local demo you may turn off email confirmation; for a real deployment keep email confirmation enabled and configure SMTP.
5. Copy Project URL, publishable/anon key, and service_role key from Project Settings → API into `.env.local`.
6. The service role key is server-only. Never prefix it with `NEXT_PUBLIC_`, commit it, or expose it in browser code.

## 3. Configure OpenAI
1. Create an API key in the OpenAI platform.
2. Add it to `OPENAI_API_KEY` in `.env.local`.
3. Keep `OPENAI_CHAT_MODEL` set to a model available to your account. The default in `.env.example` is `gpt-6.2-sol`; change it if that model is not available to your API project.
4. `OPENAI_CHAT_MODEL=gpt-6.2-sol` is the example chat model; choose a model enabled for your API project if needed.
5. `OPENAI_EMBEDDING_MODEL=text-embedding-3-small` is used for document retrieval.

## 4. Run locally
```bash
npm run dev
```
Open http://localhost:3000. Create an account, sign in, and try a student chat.

## 5. Promote an administrator
Register the account you want to use as admin. Then in Supabase SQL Editor run:
```sql
update public.profiles
set role = 'admin'
where email = 'YOUR_ADMIN_EMAIL';
```
Do not expose a public admin signup option. Only a trusted project owner should promote admin accounts. Sign out and back in, then open `/admin`.

## 6. Add course knowledge
From `/admin`, upload `.txt` or `.md` course notes (maximum 1 MB per file). The server chunks the text, creates OpenAI embeddings, and stores them in the Supabase vector table. The chat API retrieves matching chunks before asking the model to answer.

## 7. Deploy to Vercel
1. Push this project to a private GitHub repository.
2. Sign in to https://vercel.com and import the repository.
3. Add the same environment variables from `.env.local` under Project → Settings → Environment Variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `OPENAI_API_KEY`
   - `OPENAI_CHAT_MODEL`
   - `OPENAI_EMBEDDING_MODEL`
   - `NEXT_PUBLIC_APP_URL` (your final Vercel URL)
4. Deploy. Every time you change environment variables, redeploy.
5. In Supabase Authentication → URL Configuration, set Site URL to your deployed URL and add it to Redirect URLs.
6. Re-test student signup, login, chat, knowledge upload, admin takeover, and sign-out on the production URL.

## 8. Before real institutional use
- Add rate limits and abuse protection to all AI and upload routes.
- Add file scanning, quotas, document deletion/versioning, and PDF/DOCX parsing if needed.
- Add admin audit trails and stronger admin MFA.
- Add a retention policy, privacy notice, consent flow, and institution-approved data processing terms.
- Add monitoring, backups, and incident response.
- Test RLS policies with student and admin test accounts. Consider a separate admin membership table or custom claims for larger deployments.
- Do not upload private student records or sensitive personal information without institutional approval.
- Add automated tests and dependency/security scanning.
- Consider streaming responses and Supabase Realtime for live updates.

## Troubleshooting
- `Invalid API key`: check OpenAI key and server environment.
- `relation does not exist`: run `supabase/schema.sql` in the correct project.
- `match_knowledge_chunks` error: confirm pgvector extension and schema script succeeded.
- Admin page redirects: promote the account using the SQL above, then sign out and back in.
- No RAG context: upload TXT/MD notes and ensure embeddings are generated successfully.

## Project layout
```text
app/
  api/chat/route.ts
  api/conversations/...
  api/admin/...
  admin/page.tsx
  chat/page.tsx
  login/page.tsx
  globals.css
lib/
  auth.ts
  chunk.ts
  openai.ts
  supabase/
supabase/schema.sql
middleware.ts
```
