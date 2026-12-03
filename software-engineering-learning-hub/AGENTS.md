# Repository Guidelines

## Project Structure & Module Organization

This repository is a documentation-first software engineering learning hub. Put domain-specific notes and examples in `backend/`, `frontend/`, `devops/`, `system-design/`, or `computer-science/`. Use `projects/` for work that combines multiple domains, `roadmap/` for learning plans, and `resources/` for reviewed external material. Start notes from `templates/note-template.md`. Every section's `README.md` acts as its table of contents; link new content there so readers can find it.

## Coding Style & Naming Conventions

Use Markdown for notes and lowercase kebab-case for file and directory names, such as `http-status-codes.md`. Keep one primary topic per file. Prefer short runnable examples over large unexplained code blocks. Add language identifiers to fenced code blocks. Preserve the headings in the note template when they apply, but omit empty sections. Use relative links for repository content and descriptive text for external links.

## Content Verification

Run every code example before committing it. Check that relative links resolve from the file containing them. Technical claims should reference an authoritative source when practical. Never commit credentials, `.env` files, private URLs, personal information, or copied course content. Store only sanitized example configuration and use `.env.example` for documented environment variables.

## Commit & Pull Request Guidelines

No commit history or pull request template exists yet, so there is no established project-specific convention. Keep each commit focused and write an imperative summary, for example `Add notes on HTTP caching`. Pull requests should identify the learning area, summarize the change, mention how examples were verified, and link any related issue. Include screenshots only when visual output or diagrams changed.
