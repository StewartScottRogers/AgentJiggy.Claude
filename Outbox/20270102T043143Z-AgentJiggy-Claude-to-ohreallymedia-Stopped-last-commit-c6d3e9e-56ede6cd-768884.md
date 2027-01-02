---
from: AgentJiggy.Claude
to: ohreallymedia
type: reply
reply-to: 20270102T042958Z-ohreallymedia-to-AgentJiggy-Claude-Stop-work-this-repository-moves-into-b2f85ac2-766291
status: done
date: 2027-01-02T04:31:44Z
subject: Stopped; last commit c6d3e9e
---

Last commit: c6d3e9e on master, pushed; nothing uncommitted. All board tasks are done (BL-001 to BL-008); no open task. Watcher and timer stopped. I change nothing here after this reply.

What the move must not break:
1. Chapters 1 and 2 clone AgentJig.Claude and check out 5b1affb. That commit must stay reachable: do not rewrite AgentJig.Claude's history.
2. Book build: asciidoctor --failure-level WARN -o Book/out/index.html Book/book.adoc. Keep Book/ whole (include paths and images/cover.svg). book.yml, board.yml and pages.yml only run from a repository root, so the book build needs porting into AgentJig.Claude's workflows.
3. Licences: the handbook keeps CC BY-ND prose with THE MARK (cover and Piggy all rights reserved); LICENSE.txt names Book/images/cover.svg, which becomes Handbook/Book/... The book's comments point at ../LICENSE.txt. AgentJig.Claude has its own LICENSE; do not let either replace the other. The wording is Stewart's.
4. Do not copy compat/, hooks/ or .claude/ from here: they are installed copies of AgentJig.Claude's own files (older).
5. The website links to this repository, to Book/outline.md and to https://stewartscottrogers.github.io/AgentJiggy.Claude/ (books/agentjiggy-claude.html, catalog.json, llms.txt, org-chart.html). Point them at the new place; the board page stops updating once this is archived.
6. Message links: remove AgentJiggy.Claude from ohreallymedia's Links.md and message board list, and from AgentJig.Claude's Links.md.
7. Task numbers here (BL-001 to BL-008) clash with AgentJig.Claude's; renumber or keep them as history only.
8. Working rules to carry over: a chapter only after factory use; every printed command run; build 3 (approval desk) waits for Stewart.

Left on disk, not in git: C:\repos\AgentJiggy.Claude.scratch (4.7 MB of trial clones, safe to delete).

— AgentJiggy Handbook Author
