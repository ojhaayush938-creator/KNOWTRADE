# KnowTrade — Vercel + Claude API

This package keeps the existing KnowTrade page design and replaces the Claude Artifact-only `window.claude.use()` call with a Vercel serverless endpoint at `/api/ask`.

## Deploy

1. Upload this folder's contents to a new GitHub repository (keep `index.html` at the repository root and `api/ask.js` inside `api/`).
2. Import that repository into Vercel and deploy it.
3. In Vercel → Project → Settings → Environment Variables, add:
   - `ANTHROPIC_API_KEY` = your Claude API key
   - Optional `CLAUDE_MODEL` = a model ID enabled for your Anthropic account (default: `claude-sonnet-4-5`)
4. Redeploy after adding the environment variable.
5. Open the Vercel deployment URL and test a general learning question, such as “What does diversification mean?”

## Important

- Never put the Claude API key in `index.html`, GitHub, or browser JavaScript.
- Claude API usage may be billed separately by Anthropic. Vercel hosting and Claude API usage are separate services.
- The AI feature is deliberately limited to general financial-literacy explanations. It does not analyse charts or provide trading recommendations, signals, predictions, or brokerage instructions.
- The small in-memory rate limit is only a basic guard. For a public launch, also configure Vercel/Anthropic usage limits and monitor API usage.
