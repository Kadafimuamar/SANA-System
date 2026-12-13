# Contributing to SANA System

First off, thank you for considering contributing to SANA! It's people like you that make open-source tools for education better.

## 🛑 The Golden Rules

1. **Never push directly to `main`.** The `main` branch is protected. All changes must go through a Pull Request (PR).
2. **CI must pass.** Your PR will automatically run tests, linting, and a build. If it's red, it cannot be merged.
3. **Use Conventional Commits.** (e.g., `feat: add student CSV upload`, `fix: resolve login bug`, `chore: update dependencies`).

## 🚀 How to Submit a Pull Request

1. Fork the repository.
2. Clone your fork locally.
3. Create a feature branch: `git checkout -b feat/your-feature-name`.
4. Install dependencies: `npm install`.
5. Make your changes.
6. Run tests, lint, and formatting locally:
   ```bash
   npm run test
   npm run lint
   npm run format

Commit your changes: git commit -m "feat: added your feature".

Push to your fork: git push origin feat/your-feature-name.

Open a Pull Request against the main branch of the main SANA repository.

Fill out the PR template (it will appear automatically).

💾 Database Setup
We use Supabase and the Supabase CLI for database migrations.

Link the project: ./node_modules/.bin/supabase link --project-ref <your-project-ref>

Apply migrations: ./node_modules/.bin/supabase db push --remote

🧠 Local Development Setup
Create a Supabase project.

Add your .env variables (VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY).

Start the dev server: npm run dev.


### 🛠️ Step 4: Create the PR Template

Create a folder `.github/` and inside it, create `pull_request_template.md`. This forces contributors to explain their work.

```markdown
## Description
<!-- Please include a summary of the change and which issue is fixed. -->

Fixes # (issue)

## Type of change
<!-- Please delete options that are not relevant. -->
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## How Has This Been Tested?
<!-- Please describe the tests that you ran to verify your changes. -->
- [ ] Unit tests pass (`npm run test`)
- [ ] Linter passes (`npm run lint`)
- [ ] I have tested the UI manually in the browser.

## Checklist:
- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] My changes generate no new warnings

