DBS FOOTBALL ANALYST — NETLIFY EDITION (PHONE FRIENDLY)

WHAT THIS IS
A mobile-first football match preview app. It supports manual fixture entry and CSV import,
up to five fixtures per request, Claude-assisted research via Anthropic's web search tool,
and optional last-five completed team fixtures from API-Football.

It is an analysis/preview tool, not a betting slip generator or wagering recommendation tool.

DEPLOY USING YOUR PHONE
1. Download and extract this ZIP on your phone (Files app may offer Extract).
2. In a mobile browser, open github.com and sign in or create an account.
3. Create a new repository named: dbs-football-analyst
4. Upload the extracted project files and folders to the repository root.
   Make sure index.html, package.json and netlify.toml are at the repository root,
   and keep netlify/functions/analyze.mjs in its folder.
5. Open app.netlify.com and sign in.
6. Choose Add new project / Import an existing project, then connect GitHub.
7. Select the dbs-football-analyst repository.
8. Confirm the build settings from netlify.toml and deploy.
9. In Netlify: Site configuration (or Project configuration) > Environment variables,
   add these variables:
      ANTHROPIC_API_KEY = your private Anthropic API key
      ANTHROPIC_MODEL = claude-sonnet-4-5 (or a model enabled for your account)
      API_FOOTBALL_KEY = optional API-Football key
10. Trigger a new deploy after adding/changing environment variables.
11. Open your Netlify site URL in Chrome. Use Chrome menu > Add to Home screen
    or Install app if available.

IMPORTANT SECURITY
- Never place API keys in index.html or commit them to GitHub.
- Add keys only in Netlify's environment variable settings.
- Do not share screenshots that expose secret key values.
- Review provider pricing, current model availability and usage limits.
- The API-Football integration retrieves recent completed fixtures; it does not verify
  injuries, suspensions or confirmed lineups. Claude's web search is instructed to research
  those topics and label anything it cannot verify.
- If the Anthropic model name is not enabled for your account, change ANTHROPIC_MODEL
  to a currently available model in your Anthropic account settings.

SAMPLE CSV
See sample_matches.csv. Required headers: home,away. Optional: league,kickoff.
