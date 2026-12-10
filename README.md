# AI-Practitioner

jMM's AI Practitioner Blog

## Maintaining the Blog

### Structure

- **jekyll-src/**: Jekyll source files (edit here)
   - `_posts/`: Blog posts in `.blog.md` format
  - `_config.yml`: Site configuration
  - `index.md`, `about.md`: Page content
- **docs/**: Generated static HTML (served via GitHub Pages)

### Creating a New Post

1. Create a new `.blog.md` file in `jekyll-src/_posts/` with the naming format:

   ```
   YYYY-MM-DD-your-post-title.blog.md
   ```

2. Add front matter at the top of the file:

   ```yaml
   ---
   layout: post
   title: "Your Post Title"
   date: YYYY-MM-DD HH:MM:SS +0000
   categories: [category1, category2]
   ---
   ```

3. Write your content in Markdown below the front matter.

### Building the Site

1. Navigate to the Jekyll source directory:

   ```powershell
   cd jekyll-src
   ```

2. Install dependencies (first time only):

   ```powershell
   bundle install
   ```

3. Build the site:

   ```powershell
   bundle exec jekyll build --destination ../docs
   ```

4. Preview locally (optional):
   ```powershell
   bundle exec jekyll serve
   ```
   Visit http://localhost:4000 in your browser.

---

```powershell
$msg="update post: AIAGSD11";cd jekyll-src; bundle exec jekyll build --destination ../docs; cd ..; git add jekyll-src/ docs/; git commit -m $msg; git push origin main
```

---

### Publishing Changes

1. Build the site using the command above
2. Commit both source and generated files:

   ```powershell
   git add jekyll-src/ docs/
   git commit -m "Add new post: [post title]"
   git push origin main
   ```

3. GitHub Pages will automatically serve the updated content from the `docs/` folder.

### Editing Existing Content

- **Posts**: Edit files in `jekyll-src/_posts/`
- **Pages**: Edit `index.md`, `about.md`, etc. in `jekyll-src/`
- **Styles**: Edit `jekyll-src/assets/css/style.css` (or theme-specific CSS)
- **Configuration**: Edit `jekyll-src/_config.yml`

After making changes, rebuild the site and commit both source and generated files.

### Tips

- Always edit source files in `jekyll-src/`, never directly in `docs/`
- Test locally before pushing to ensure everything looks correct
- Keep the Jekyll version and dependencies up to date with `bundle update`

## GitHub Multi-Account Setup

This repository includes tools for managing multiple GitHub accounts:

- **[GITHUB_ACCOUNTS_SETUP.md](GITHUB_ACCOUNTS_SETUP.md)**: Comprehensive setup guide for three GitHub accounts
- **[scripts/github-setup.ps1](scripts/github-setup.ps1)**: PowerShell script for managing SSH keys and testing connections

### Quick Setup Commands

```powershell
# Show SSH public keys to add to GitHub accounts
.\scripts\github-setup.ps1 -Action show-keys

# Test all GitHub connections
.\scripts\github-setup.ps1 -Action test-connections

# Configure git settings for current repository
.\scripts\github-setup.ps1 -Action setup-git-configs
```

## Copilot Custom Agents

- **[.github/agents/blog-author.agent.md](.github/agents/blog-author.agent.md)**: Repository-scoped custom agent for drafting and refining AIAGSD-style technical blog content.

## Copilot Prompts

- **[.github/prompts/create-blog-section.prompt.md](.github/prompts/create-blog-section.prompt.md)**: Reusable prompt to generate or revise a single AIAGSD-style blog section with explicit constraints and scope.

## Copilot Skills

- **[.github/skills/convert-pdata-post-to-code/SKILL.md](.github/skills/convert-pdata-post-to-code/SKILL.md)**: Converts a pdata.com post in `jekyll-src/_posts/` into a CODE Magazine copy in `CODE/`. It replaces links and contact details, converts prompt and response blockquotes to the PROMPT and RESPONSE blocks in [CODE/CODE-STYLE-GUIDE.md](CODE/CODE-STYLE-GUIDE.md), and contains the CODE publication checklist. [AI log](ai-logs/2026/12/07/eaa9f94d-52c6-4ba6-8347-976c1a447b8e/conversation.md)

## Comments

- **[jekyll-src/\_includes/giscus.html](jekyll-src/_includes/giscus.html)**: Adds Giscus-based reader comments to blog posts through the Jekyll post layout.

## Blog Posts

Post covers use a consistent editorial SVG style and are stored by publication date in [jekyll-src/assets/images/](jekyll-src/assets/images/).

- **[jekyll-src/\_posts/2024-10-14-BDPwAI.blog.md](jekyll-src/_posts/2024-10-14-BDPwAI.blog.md)**: Practical ways to improve developer productivity with AI, preserve deep work, and keep engineering guardrails in the loop.
- **[jekyll-src/\_posts/2026-11-29-software-archaeologist-part-2.blog.md](jekyll-src/_posts/2026-11-29-software-archaeologist-part-2.blog.md)**: Part 2 of Software Archaeology with AI, a step-by-step guide from an unfamiliar codebase to a verified, targeted change using MusicBot as the example. [AI log](ai-logs/2026/11/29/ab6f643d-61dd-4ca4-ac3e-1fb46e7cab17/conversation.md)
- **[jekyll-src/\_posts/2026-12-29-software-archaeologist-part-3.blog.md](jekyll-src/_posts/2026-12-29-software-archaeologist-part-3.blog.md)**: Part 3 of Software Archaeology with AI, using a pinned MusicBot revision to build and challenge a repeatable behavior baseline. [Header illustration](jekyll-src/assets/images/2026-12-29/software-archaeologist-part-3-test-baseline.svg). [Image provenance](ai-logs/2026/12/07/6ac374a6-abac-4ca0-b1c4-99fe624d3045/summary.md). [Article AI log](ai-logs/2026/12/07/6dc0d189-269c-4ec9-b0a2-ef3d71382034/conversation.md)

## CODE Publication Copies

- **[CODE/2026-12-08-BDPwAI.blog.md](CODE/2026-12-08-BDPwAI.blog.md)**: CODE Magazine publication copy of Boosting Developer Productivity with AI Tools and Effective Strategies, including a practical AI-assisted workflow and engineering guardrails. [AI log](ai-logs/2026/12/08/convert-bdpwai-to-code-20261208/conversation.md)
- **[CODE/2026-12-29-software-archaeologist-part-3.blog.md](CODE/2026-12-29-software-archaeologist-part-3.blog.md)**: CODE Magazine publication copy of Software Archaeology with AI, Part 3, capturing a repeatable behavior baseline before changing legacy code. [AI log](ai-logs/2026/12/07/c95d2f74-b487-4bd6-aa25-509f14454d4c/conversation.md)
- **[CODE/2026-04-17-AIAGSD7.blog.md](CODE/2026-04-17-AIAGSD7.blog.md)**: CODE Magazine publication copy of AIAGSD Part 7 with CODE links/contact details preserved for publication workflow.
- **[CODE/2026-04-23-AIAGSD8.blog.md](CODE/2026-04-23-AIAGSD8.blog.md)**: CODE Magazine publication copy of AIAGSD Part 8 covering the first implementation wave, starting with the shared kernel and foundational reference-data slices. [AI log](ai-logs/2026/04/23/08140724-bc73-4680-9f5f-2f3b307fc6b5/conversation.md)
- **[CODE/2026-06-28-AIAGSD9.blog.md](CODE/2026-06-28-AIAGSD9.blog.md)**: CODE Magazine publication copy of AIAGSD Part 9 implementing the ManageRanks reference-data slice for canonical rank codes and access-level mappings.
- **[CODE/2026-07-27-AIAGSD10.blog.md](CODE/2026-07-27-AIAGSD10.blog.md)**: CODE Magazine publication copy of AIAGSD Part 10 describing how the ManageDegrees implementation prompt establishes a durable reference-data slice for downstream academic workflows.
- **[CODE/2026-08-22-AIASD11.blog.md](CODE/2026-08-22-AIASD11.blog.md)**: CODE Magazine publication copy of AIAGSD Part 11 showing how the ManageUniversities and ProvisionExtension slices were delegated to specialized AI subagents and executed in parallel. [AI log](ai-logs/2026/08/26/2026-08-26-aiagsd11-code-publication/conversation.md)
