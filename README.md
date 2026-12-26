# Soni People

Attendance, leave and payroll. Next.js frontend, Node.js backend, Supabase for data and passwords, hosted on Google Cloud Run.

- To look around, open `demo.html`. It uses sample data.
- To put it live, follow [SETUP.md](SETUP.md).

## Run it on your computer

Needs Node.js 22 or newer.

| Command | What it does |
|---|---|
| `npm install` | Once, first |
| `npm run demo` | Sample data, nothing is saved |
| `npm run dev` | The real app. Fill in `.env.local` first, see `.env.example` |
| `npm run build && npm test` | 100+ checks. **Deletes all data**, so use an empty test project only |

## Where things are

| Folder | What it holds |
|---|---|
| `app/` | Next.js pages and the `/api` entry point |
| `src/App.tsx` | The screens |
| `src/rules.ts` | Attendance, overtime and pay rules, shared by screens and server |
| `src/pdf.ts` | Payslip and report PDFs |
| `src/api/` | How the screens call the server. `types.ts` is the full list |
| `server/api.ts` | Every endpoint and who may use it |
| `server/auth.ts` | Login, sign-in links and access |
| `server/store.ts` | The database |
| `supabase/setup.sql` | The database tables |

## Rules to keep

- The browser never talks to Supabase. Everything goes through `server/api.ts`, which checks who is asking.
- Raw punches are never edited. Approved corrections are added on top.
- A published payslip keeps its saved amounts.
- Changing pay, people or punches cancels a month's approval unless all its payslips are published.
- Every HR change is recorded in the `audit` table.
