---
title: Diagrams with Mermaid
date: 2025-12-22 09:15:00 -0600
categories: [Writing]
tags: [mermaid, diagrams]
---

Chirpy supports Mermaid, which is handy for quick diagrams in Markdown.

```mermaid
flowchart TD
  A[Write Markdown] --> B{Build site}
  B -->|Local| C[bundle exec jekyll s]
  B -->|CI| D[GitHub Pages]
  D --> E[Your live blog]
```

Try editing the chart above and refresh the page to see it update.

> Tip: Keep diagrams small and focused—readability matters more than completeness.
