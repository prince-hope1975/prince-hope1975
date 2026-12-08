# Prince Charles-Amachree

Software and systems engineer with five years of production shipping and a B.Eng in Electrical and Electronics Engineering (4.02/5.00), preparing for graduate study and co-op work in Electrical Engineering.

Most of my day-to-day work lives in private company repositories (948 GitHub contributions in the past year, 840 in private repos). I build backend services, AI orchestration pipelines, billing ledgers, and hardened Linux infrastructure, and I bring formal verification and security discipline from earlier smart-contract work.

- Portfolio: [amachree.dev](https://amachree.dev)
- LinkedIn: [linkedin.com/in/princeam](https://linkedin.com/in/princeam)
- Email: amachreeprince7@gmail.com

## Selected production systems (private repos)

**simplecx (Retink Media, Jul 2025 - Present).** Primary author of an AI content platform built on Next.js, TypeScript, Python services, PostgreSQL, and Redis. Authored 2,200+ commits (about 80% of the codebase), 187 database migrations, and 600+ automated test files.
- Replaced a general-purpose LLM agent with deterministic staged workflows, cutting generation latency from 1-4 minutes down to seconds with typed, testable stages.
- Built an offline prompt evaluation lab that scores prompt variants against fixture sets across five generation routes and applies winners back to source.
- Moved off managed Cloud SQL onto self-hosted PostgreSQL on Linux with automated backups, cutting GCP spend from roughly $5,000/mo to $300/mo (94% reduction).
- Built the Stripe and Flutterwave billing stack: idempotent webhooks, a currency-exact revenue ledger, monthly and bonus credit entitlements, Stripe Connect affiliate payouts, and a card-issuer-country check that flags localized pricing abuse for admin review.
- Built a 20-file multi-format content ingestion pipeline feeding retrieval-backed generation, plus production failure monitoring with incident fingerprinting.

**Nash FintechX (Senior Engineer -> Head of Blockchain, May 2023 - Jul 2025).** Promoted to Head of Blockchain in May 2025, leading 2 to 3 engineers across production web platforms and smart contracts on Algorand and Cosmos (`cnet0.com`, `ctrackx.com`, `collects.biz`).
- Implemented JWT authentication and role-based access control across protected workflows.
- Re-architected legacy React/Python services into Next.js and Node.js, cutting on-chain transaction latency by 35% and raising performance and SEO visibility by 90%+.
- Advised on multi-cloud and Azure database migrations to cut query latency and hosting cost.

**Contract engineering (Aug 2021 - May 2023).** Delivered concurrent builds for Choice Coin DAO (Algorand voting and reward distribution), Atlas DAO (Cosmos frontend), Lzy Labs (AR fashion platform), Cashbuddy (React Native), and 3Bux Studios, while mentoring smart-contract developers at Reach.

## Security and engineering depth

- **Application and payment security.** Multi-tenant data isolation via tRPC middleware, RBAC, bcrypt password hashing, JWT and signed httpOnly cookie auth, Stripe webhook verification, idempotent financial ledgers, and issuer-country fraud flagging.
- **Formal verification.** Smart contracts written in Reach with SMT-backed assertion checks for asset conservation and state-machine invariants.
- **Systems and numerical rigor.** Strictly causal zero-lookahead backtesting and stress testing in Python, MATLAB experience for engineering analysis, checksum-verified image processing pipelines, deterministic workflow orchestration, and self-hosted Linux/PostgreSQL operations.
- **Electrical engineering foundation.** B.Eng in Electrical and Electronics Engineering (Afe Babalola University, 4.02/5.00), heading into M.Eng Electrical Engineering and co-op work.

## Core stack

- **Languages:** TypeScript, Python, SQL, JavaScript, MATLAB, Reach/SMT
- **Backend and data:** Node.js, PostgreSQL, Redis, SQLite, Drizzle ORM, Prisma, tRPC, REST
- **AI and numerical:** LLM orchestration, deterministic workflows, RAG, prompt evals, NumPy, PyTorch
- **Infrastructure and security:** Linux, Docker, GCP, AWS, Azure, GitHub Actions, self-hosted PostgreSQL, JWT/RBAC, Stripe/Flutterwave
- **Frontend:** React, Next.js, Tailwind CSS, Vitest, Jest, Cypress
