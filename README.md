# Media Buying Dashboard SaaS

Starter repo/folder for Claude Code.

## How to use

1. Unzip this folder.
2. Open the folder in Claude Code / Cursor / VS Code.
3. Select this folder as the repo.
4. Paste the prompt from `CLAUDE_PROMPT.md` into Claude Code.
5. Ask Claude Code to implement the SaaS step by step.

## Local setup after Claude Code finishes implementation

```bash
npm install
cp .env.example .env
npx prisma generate
npx prisma migrate dev
npx prisma db seed
npm run dev
```

## Recommended development order

1. Auth + workspace system
2. Prisma schema + seed data
3. Dashboard layout
4. Main metrics dashboard
5. Campaign analytics
6. Creative analytics
7. AI insights engine
8. Alerts
9. Reports
10. Integrations architecture
11. Deployment
