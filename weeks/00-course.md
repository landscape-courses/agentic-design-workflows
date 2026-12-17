# Course: Agentic Design Workflows

Pre-semester prep for Spring 2027. Sections as in `AGENTS.md`, "How prep works".

## Open
- Meeting day, time and room, and the first-class date: pending the Spring 2027 calendar. Once set,
  they go into `index.html` (Attendance, Weekly Schedule dates) and the first-class date into `AGENTS.md`.
- The grade scale is LAAR 61400's graduate scale, without D grades, while 4th and 5th-year BArch
  students may enroll. Kept as LAAR 61400 has it; raise with the department if it matters.
- The course has no card on `zihao-site/teaching/index.html`; add one when it is confirmed in the catalog.
- Should a Part II tool include an AI feature (2026-12-17)? Proposed: optional. Every student answers in
  one sentence whether the tool needs a model while it runs, and why. A tool that calls one follows three
  rules: the key stays out of the repo and the page, the key has a spending limit, and the public site
  works without a key, from saved example answers or the visitor's own key. In the code of 13 ARCH 540
  finals, 5 show no model call, 1 shows AI advice generated beforehand, 2 ask visitors for their own key,
  3 read a key on the student's own machine, 1 publishes a demo with saved answers, and 1 supplies a
  capped Cloudflare proxy (`skills/ek-chat/PROXY.md` in clcabana/pocket-charrette).

## Decided
- Part I, one way of working with an agent per week: First Session · Context through Folders ·
  Checking the Agent's Work · Standards the Agent Follows · Managing Agents · Skills · Aligning with Claude.
- Part II (Weeks 8–13) is light by design: a live log, desk crits and the student's own tool. Each
  week the student does one thing and has Claude tag it with a message saying what was done.
  Week 8 opens with two live demos (an agent-written Grasshopper Python plugin, and MCP). Week 14
  is the graded final.
- A coding-agent subscription is a department requirement, stated flatly in Course Logistics.
- All Part I week pages are built. Week 4 tests the design system with a footer; Week 6 starts its
  cloud session in class, from the phone.
- Claude Code 101 is a Reference page in the nav, a list of plain facts about Claude Code that
  grows through the semester. It opens with: every message resends the whole conversation, so long
  sessions burn tokens fast and /clear or a fresh session resets it; auto is the default permission
  mode and students keep it.
- A Glossary is a Reference page beside Claude Code 101: each term the course uses, one line, grouped
  Git, Web and Agent, added to as weeks introduce terms. Claude Code 101 holds behavior; the
  Glossary holds meanings. Week 1 defines repository, Git, commit, push and tag and links to it.
- The ideas of the prompting video (youtube.com/watch?v=Jz4QT0vH-MU) go into the weeks they belong to,
  with the video as a reference link and no section of its own.
- Reference example of a designer building their own tool (2026-12-02): Bradley Cantrell's GitHub,
  github.com/bradcantrell, and two of its repos. Lead: github.com/bradcantrell/flume-interface, a lab flume in
  section in the browser: draw solids, porous rock, plants and sediment, run a river or wave flume on
  the GPU (WebGPU), export a 2D OpenFOAM case. Built with a coding agent in one week (Nov 24–30,
  2026, 48 commits, in named stages), with a README table checking it against textbook hydraulics
  and OpenFOAM. Its `AGENTS.md` is a short standards file. Second: github.com/bradcantrell/sediment-interface,
  the river sandbox the family grew from (Oct–Nov 2026), whose long `AGENTS.md` shows the checking rules
  ("a check must be shown to fail") and the shared-interface split. Fits Part II (`build-your-tool.html`) and
  the Standards and Checking weeks.
- Second reference of a designer building with an agent (2026-12-08): Xun Liu's Generative
  Environments Lab at UBC SALA, genenv.ai, source at github.com/GenEnv/genenv-site. The site itself
  was made in Claude design, exported as static HTML and kept up by hand-and-agent edits on GitHub
  Pages, with its README as the working log; this is the same path students take with their own
  site. Its project pages front the lab's tools (Landscape Agent, Grasshopper MCP, Digital Thermal
  Sandbox, ArchSim, Generative Planting).
- The GenEnv entry also carries Liu's ARCH 540 final projects page (2026-12-17),
  genenv.github.io/arch540-2026-projects/final/, repo GenEnv/arch540-2026-projects: 14 projects from
  the December 10, 2026 final review, each with a screenshot, a short description and, for most, a
  presentation page, the live tool and the repo. It is the course's reference for the Week 14
  final, a class of designers each shipping a tool, and the model for this course's Gallery, since
  it is a static page read from one data file (`data/final.json`).
- A Precedents page joins the nav's Reference section, one entry per designer who builds tools with
  an agent (who, what they built, the repo to read and what to look at in it). It opens with
  Cantrell and Liu and grows through the semester.
- A Gallery page in the nav shows one card per student: their site, their repo and a short
  description of the tool (2026-12-08). Claude builds it from the students' repos: once a week,
  during the `week-NN` tag check, Claude reads each repo on a roster list, rewrites the cards and
  pushes the page. The roster of repos lives in the gitignored `_prep/`. Cards show the project
  title and links only, without student names.

## To build
- Link the Cantrell flume-interface reference in `workshops/build-your-tool.html`, and cite its `AGENTS.md` on the
  Standards the Agent Follows page.
- `reference/precedents.html` with the Cantrell and GenEnv entries, added to the Reference nav on
  every page, and linked from `workshops/build-your-tool.html`; the GenEnv entry includes the ARCH 540
  final projects page, which `build-your-tool.html` also links as the example for the Week 14 final.
- `gallery.html` in the nav, with its card layout ready for the first roster; the weekly refresh
  starts once students have repos.
- A school-submission PDF of the syllabus, when asked for: `_tools/docx/syllabus_to_docx.py` in the
  local `landscape-courses` folder is set up for LAAR 61400 and needs this course's `COURSE` block.
