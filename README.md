# bolt.new vs cursor: which fits an MVP, an existing repo, or a client project? (plans, hidden limits, and switching checklist)

If you need a working, hosted app this week and you don't want to install anything, use Bolt.new. If you already have a repository and your work is refactoring, debugging, or reviewing pull requests, use Cursor.

Those two sentences cover most of the decision. What follows is the part people usually get wrong: which plan actually unlocks the features you're paying for, where each tool quietly stops working, and what "switching later" really costs in setup time.

> **Quick pick.** Building an MVP from a prompt, a Figma frame, or a Google Stitch design, and you want hosting, database, auth and Stripe in the same tab: **Bolt Pro at $25/month** is the plan, and it includes all of that. Testing the water first? The free tier gives 1M tokens a month. 👉 [Check Bolt.new's current plans and pricing](https://bolt.cello.so/1jCAVtlxjfe)

## Bolt.new plans, plan by plan

Bolt.new is StackBlitz's browser-based builder. It runs a full development environment on WebContainers, so there is no local install, and it publishes through Bolt Cloud, which bundles hosting, a database, authentication, file storage, server functions and Stripe payments. Native iOS and Android builds go through Expo.

| Plan | What you get | Price (monthly) | Billing | Best for | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | 1M tokens/month (300K daily, no rollover), 10MB uploads, 333K web requests, Bolt branding, up to 3 collaborators | $0 | Monthly | Testing the workflow before paying | [Start on the free tier](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro | From 10M tokens/month, no daily cap, rollover tokens, custom domains, branding removed, 100MB uploads, 1M web requests, private sharing, connectors and MCPs | **$25/mo** | Monthly | Solo founders, marketers, agencies shipping client work | [See Bolt Pro at $25/month](https://bolt.cello.so/1jCAVtlxjfe) |
| Teams | Everything in Pro per member, plus centralized billing, team-level access management, admin controls, org-wide sharing, team templates, private NPM registries, design system knowledge, SSO | **$30/member/mo** | Monthly, per member | Studios and in-house teams with more than one builder | [Open Bolt Teams seats](https://bolt.cello.so/1jCAVtlxjfe) |
| Enterprise | Custom tokens, audit logs, advanced security reviews, dedicated infrastructure, data governance and retention, dedicated account manager, MSA and procurement support, 24/7 priority support | Custom | Consumption-based | Companies with compliance or procurement requirements | [Ask about Bolt Enterprise](https://bolt.cello.so/1jCAVtlxjfe) |

Two things about this table. Teams bills per member and each member's tokens are theirs alone, so a heavy builder can run dry while a teammate's allowance sits unused. And the annual discount you'll see quoted around the web is a third-party conversion, not something Bolt publishes on its pricing page, so plan on $25 and $30 as the real numbers.

### What the Bolt table doesn't show

Hosting is metered, and it is metered across your whole account, not per project. Free gets roughly 10GB of bandwidth and 333,333 requests a month with a hard stop: go over and the site goes offline until the period resets. Pro raises that to about 30GB and 1M requests, with pay-as-you-go beyond, up to a spending cap you set. Hit the cap and **the published site pauses until your usage resets**. For a client site that's live, this is the single most important line in Bolt's documentation.

Token burn also scales with the project. The same change costs more tokens as the app grows, which is why Bolt is comfortable for a first version and less comfortable as a maintenance environment.

Git is deliberately simple: your code stays on `main`, the GitHub connection can only be created by the project owner, and Bolt pulls outside changes to `main` every 30 seconds. Disconnecting GitHub from Bolt is permanent. If you plan to hand the repo to a developer, that's fine. If you plan to work in both places long-term, understand you're working on one branch.

## What you're actually choosing: a browser builder vs an AI-native editor

Bolt starts from a prompt, a Figma frame, a Google Stitch design, a GitHub repo, or a Lovable project. Cursor starts from your repo. That single difference explains almost everything else.

|  | Bolt.new | Cursor |
| --- | --- | --- |
| Where it runs | Browser, no install | Desktop editor, CLI, cloud agents, mobile, SDKs |
| Starting point | Prompt, Figma, Google Stitch, GitHub repo, Lovable project | Your existing repository |
| Git | Stays on `main`; owner-only GitHub connection | GitHub, GitLab, Bitbucket, Azure DevOps; one branch per cloud agent |
| Hosting | Bolt Cloud: `bolt.host` subdomain, custom domains on paid plans | None, you set it up |
| Mobile apps | Expo builds for both stores | Whatever your code does |
| Model choice | Platform picks the model; you pick Standard or Max agent | You pick per task across Anthropic, Google, OpenAI, xAI and Cursor's own Composer |
| Review | Version history you can restore | Bugbot reviews PRs, Autofix pushes fixes |

Cursor's cloud agents run in isolated VMs, many in parallel, each on its own branch. That's a workflow Bolt doesn't replicate, and it matters the moment two people or two tasks touch the same code. Cursor also asks clarifying questions in Plan Mode, researches the codebase, and drafts a plan you can edit before it writes anything. Bolt's Plan mode sticks to strategy and skips the code.

For a non-technical founder, Cursor's power is mostly unusable: you still have to read what it produces, run it, host it, and pay for the hosting separately. For a developer maintaining an existing product, Bolt's prompt-first loop gets in the way once a feature touches five files.

## Cursor's plans: what $8 actually buys

Cursor's official pricing runs Free, Plus at $8/month, Premium at $30, Super at $100, Ultra at $200, Teams at $30/$100/$200 per seat, and Enterprise custom. Annual billing is $80, $300, $1,000 and $2,000 respectively.

The $8 Plus plan is where most people stop reading and where most of them get caught. Plus includes a weekly usage pool for Cursor's first-party models only: Grok 4.7, 4.6, 4.5 and Composer 2.5, at fixed settings. It does **not** include Auto, Cloud Agents, Automations, Bugbot, Origin, or any third-party model. If parallel cloud agents and PR review are the reason you're considering Cursor, Plus doesn't have them.

Premium at $30/month multiplies Plus usage by four and adds cloud agents, Bugbot and access to Claude, GPT and Gemini. Those third-party models are billed at API list price from prepaid credit on top of the subscription. A $30 plan is not unlimited frontier-model access, and anyone budgeting on that assumption will be surprised at the first invoice.

You'll find older write-ups quoting a "Cursor Pro at $20/month" and a $40 Teams seat. Those don't match Cursor's current published tiers, which start at Plus. Check the plan name on the pricing page before you compare anything against Bolt's $25.

## The real cost comparison: $25 vs $8 vs $30

The $8 sticker makes Cursor look like a third of Bolt's price. It isn't, because the two numbers buy different things.

Bolt Pro at $25/month includes hosting, database, auth, file storage, server functions and Stripe integration. Cursor Plus at $8/month buys an editor and Cursor's own models. Hosting, database and sign-in are yours to build and pay for elsewhere. Add a Postgres instance, a host, and an auth provider, and the $17 gap disappears fast, before you count the hours.

Then add the features you probably came for. Cloud agents and Bugbot start at Premium, $30/month. Put the two side by side honestly:

- **Bolt Pro, $25/month:** builder plus hosting plus backend, one bill, no local setup.
- **Cursor Premium, $30/month:** editor plus cloud agents plus Bugbot, plus prefunded credit for Claude, GPT and Gemini at API rates, plus separate hosting and database costs.

Cursor is the better spend for a developer with a repo and a hosting setup already in place. For anyone starting from zero, the cheap plan is the expensive path.

👉 [Compare Bolt Pro at $25/month against the free tier before you commit](https://bolt.cello.so/1jCAVtlxjfe)

## Switching from Bolt.new to Cursor: the checklist

The code moves cleanly. Almost nothing else does.

1. **Connect Bolt to GitHub as the project owner** and create a private repo. Only the owner can do this, so sort out ownership before anyone else needs access.
2. **Clone the repo and open it in Cursor.** Bolt stays on `main` and pulls external changes every 30 seconds, so commits you push to `main` come back into Bolt.
3. **Merge Cursor's work into `main`.** Cloud agents push to their own branches; Bolt won't see anything until those branches land on `main`.
4. **Decide about the GitHub link before you cut it.** Disconnecting GitHub from Bolt is permanent.
5. **Rebuild environment variables by hand.** They don't export. Screenshot your Bolt env settings first.
6. **Expect the hosting and the published site to stay behind.** Bolt Cloud and your `bolt.host` address don't migrate; Supabase auth and database connections and your deployment pipeline move only partly.

Four failure modes account for most of the pain, per migration write-ups: a local Node version that doesn't match Bolt's (anything below 18 breaks packages), a forgotten Supabase callback URL that makes auth work locally and fail in production, Vite env variables missing the `VITE_` prefix, and packages that were pre-installed in Bolt's browser environment but aren't in your `package.json`. Read the npm errors and install them.

The pattern in public accounts is consistent. Inithouse, a product studio, builds the first version in Bolt or Lovable, then moves the product to Cursor for backend logic, edge functions, security hardening and fine-grained refinement once real users show up. Sam Julien scaffolded an Astro site in Bolt from screenshots of an old Gatsby build, downloaded it into Cursor, and finished a migration he'd postponed for two years in about two weeks, rewriting much of the AI-generated integration code himself.

👉 [Start the Bolt project you'll eventually export](https://bolt.cello.so/1jCAVtlxjfe)

## Who should not pick Bolt.new, and who should not pick Cursor

Don't pick Bolt if you need multi-branch collaboration, fine control over dependencies and terminal behaviour, or if the project is already large. Token costs climb with project size, and the single-`main` Git model will frustrate a team used to feature branches. If a published site going offline when a hosting cap is hit is unacceptable, either raise the cap deliberately or host elsewhere.

Don't pick Cursor if you can't read and run the code it writes. You'll be responsible for the deployment stack, the database, the auth, and the bills. The learning curve is real, and the entry plan deliberately withholds the agent features that make Cursor interesting.

A useful middle path exists for client work: build the first version in Bolt where speed and integrated hosting matter, hand the repo over through GitHub, then do the hardening in Cursor. Agencies that run both treat them as stages, not substitutes.

## Final decision rules

- Idea to live, hosted app, no developer: **Bolt Pro, $25/month**.
- Testing feasibility with no spend: Bolt Free, and accept the branding and the 333K request ceiling.
- Two or more people building in Bolt: **Teams at $30/member/month**, and watch per-member token silos.
- Existing repo, refactoring, multi-file changes, PR review: **Cursor Premium, $30/month**, and budget separately for API-priced models and hosting.
- Client project going to production: Bolt for the build, Cursor for the hardening, GitHub as the handoff.

Before you pay, confirm two things on the page you're buying from: whether the annual price is actually offered where you are, and what the hosting cap on your plan does when you exceed it. Those two determine whether the monthly number you compared is the number you'll pay.

👉 [See Bolt.new's current plans and pick the one that matches the project](https://bolt.cello.so/1jCAVtlxjfe)
