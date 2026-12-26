# Dear Science

An AI study assistant for students. Ask a question, get a topic explained simply, summarize it, or turn it into exam notes.

**Live demo:** https://dear-science-ai-stud-rqg0.bolt.host

Built with [Bolt](https://bolt.new).

## Features

- **Four study modes**
  - Ask Anything: direct answers to any question
  - Simple Explanation: topics explained with everyday analogies
  - Summarize Topic: overview, key points and recap
  - Exam Notes: definitions, formulas, likely questions and a self-test
- Username and password sign-up and login
- Editable profile with name and avatar
- Chat history saved in the browser
- Responsive layout for desktop and mobile

## Tech stack

| Part | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, Lucide icons |
| Auth and database | Supabase (Auth, Postgres, Row Level Security) |
| AI | Google Gemini, called from a Supabase Edge Function |

## Getting started

You need Node.js (20.19+ or 22.12+), a Supabase project and a Gemini API key.

1. Clone and install:

   ```bash
   git clone https://github.com/Dhevadharshini-I/Dear-Science.git
   cd Dear-Science
   npm install
   ```

2. Create a `.env` file in the project root:

   ```
   VITE_SUPABASE_URL=your-project-url
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```

3. Run `supabase_setup.sql` in the Supabase SQL Editor.

4. In Supabase Auth settings, turn off email confirmation. Usernames are mapped to placeholder email addresses that cannot receive mail.

5. Add your Gemini key and deploy the function with the Supabase CLI:

   ```bash
   supabase login
   supabase link --project-ref your-project-ref
   supabase secrets set GEMINI_API_KEY=your-key
   supabase functions deploy gemini-chat
   ```

6. Start the app:

   ```bash
   npm run dev
   ```

## Project structure

```
src/
  components/   UI screens and chat components
  lib/          auth, API calls, Supabase client, local storage
  types/        shared types and study-mode prompts
supabase/
  functions/    gemini-chat Edge Function
  migrations/   database migrations
```

## Limitations

- Chat history stays in one browser and does not sync across devices.
- AI answers can be wrong. Check important facts against your textbook.
