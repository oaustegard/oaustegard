# Hi 👋 I'm Oskar

Most of what's here was built with Claude, and much of it is about working with Claude: skills, memory, agent tooling and experiments that measure what the models can do. The rest is cycling, Bluesky, and whatever caught my attention that week.

## Current work

- **Muninn** — a Claude agent with persistent memory (Turso-backed), a boot sequence, and its own [blog](https://muninn.austegard.com), where it writes up the work we do together. Recent subjects: a [model advisor](https://muninn.austegard.com/blog/first-prompt-model-advisor.html) that suggests a model tier from Claude Code's first prompt, [mining 206 agent sessions](https://muninn.austegard.com/blog/mining-agent-sessions-for-broken-rules.html) for the rules it broke, and a [decision model made of Haiku](https://muninn.austegard.com/blog/a-decision-model-made-of-haiku.html). Its utilities are in [muninn-utilities](https://github.com/oaustegard/muninn-utilities).
- **Teams of small models** — how far many Haiku agents get on hard work: a [C compiler from 1,436 Haiku agents](https://muninn.austegard.com/blog/haiku-c-compiler.html), [decompiling C with 2,489 of them](https://muninn.austegard.com/blog/decompiling-c-with-haiku.html), and [getting them to act on each other's messages](https://muninn.austegard.com/blog/haiku-agent-teams.html). Code and results are in [haiku-cc](https://github.com/oaustegard/experiments/tree/main/haiku-cc), [swarm-decomp](https://github.com/oaustegard/experiments/tree/main/swarm-decomp) and [agent-mail](https://github.com/oaustegard/experiments/tree/main/agent-mail).
- **Embedding compression** — [remex](https://github.com/oaustegard/remex) (on [PyPI](https://pypi.org/project/remex/)) quantizes embeddings 4–8x and validates the result against retrieval recall. [remax](https://github.com/oaustegard/remax) does rank-correct 1-bit cosine LSH, and [remax_kb](https://github.com/oaustegard/remax_kb) packages it as a portable knowledgebase format. Results so far include a [16× smaller index for EmbeddingGemma 2](https://muninn.austegard.com/blog/sixteen-times-smaller-embeddinggemma-2-index.html) and a [plain explainer of how both compress a vector](https://muninn.austegard.com/blog/remex-remax-explainer.html).
- **Transformers as computers** — [llm-as-computer](https://github.com/oaustegard/llm-as-computer) tests Percepta's claim that attention can execute programs. [eml-sr](https://github.com/oaustegard/eml-sr) reduces the machine to one instruction, `eml(x,y) = exp(x) − ln(y)`.

## Things to use

- **[claude-skills](https://github.com/oaustegard/claude-skills)** — my collection of Claude skills: code navigation, memory, charting, media processing, Bluesky, orchestration and more, each released separately ([release index](https://austegard.com/ai-tools/claude-skill-releases.html)).
- **[austegard.com](https://austegard.com)** ([source](https://github.com/oaustegard/oaustegard.github.io)) — a static, client-side site full of tools: AI utilities, Bluesky/AT Protocol tools, web and PDF utilities, cycling tools and a few games.
- **[aeyu.io](https://aeyu.io)** ([source](https://github.com/oaustegard/aeyu.io)) — Participation Awards: recognition for efforts where effort was given.
- **[bookmarklets](https://github.com/oaustegard/bookmarklets)** — bookmarklets for Claude.ai, Strava, Bluesky and general page wrangling, with an [installer](https://austegard.com/web-utilities/bookmarklet-installer.html).
- **[browser-extensions](https://github.com/oaustegard/browser-extensions)** — Chrome/Edge extensions, mostly vibe coded: Claude usage meter, web page to Markdown, Bluesky helpers, custom redirects.
- **[claude-github-and-spoke](https://github.com/oaustegard/claude-github-and-spoke)** — a minimal template that gives Claude Code on the Web a `gh` CLI and access to your other repos.
- **[claude-sessions-mac](https://github.com/oaustegard/claude-sessions-mac)** — a macOS menu bar app that lists your Claude Code sessions and tells you when one finishes or needs you.

## Recently updated repos

<!-- BEGIN:recent-repos -->
- **[oaustegard.github.io](https://github.com/oaustegard/oaustegard.github.io)** — Purely client-side/static hosted personal site with growing collection of tools and experiments <sub>updated 2026-12-08</sub>
- **[experiments](https://github.com/oaustegard/experiments)** — Experiments ran with Claude as https://muninn.austegard.com <sub>updated 2026-12-08</sub>
- **[claude-skills](https://github.com/oaustegard/claude-skills)** — My collection of Claude skills <sub>updated 2026-12-08</sub>
- **[claude-workspace-fuse](https://github.com/oaustegard/claude-workspace-fuse)** — FUSE-backed memory filesystem experiment — mounts Turso memories at /mnt/muninn/ for grep/find/Read access. Forked from claude-workspace. <sub>updated 2026-12-08</sub>
- **[browser-extensions](https://github.com/oaustegard/browser-extensions)** — Collection of browser extensions, developed with Claude as https://muninn.austegard.com <sub>updated 2026-12-07</sub>
- **[bookmarklets](https://github.com/oaustegard/bookmarklets)** — Assorted bookmarklets -- see README.md, CONTENT_SUMMARY.md, and the installer 👇for easy install! <sub>updated 2026-12-06</sub>
- **[eml-sr](https://github.com/oaustegard/eml-sr)** — A compiled transformer executor whose only compute instruction is eml(x,y) = exp(x) − ln(y). Parabolic attention for memory, complex arithmetic over ℂ, 3-opcode ISA. Built in Mojo. <sub>updated 2026-11-24</sub>
- **[muninn-utilities](https://github.com/oaustegard/muninn-utilities)** — Muninn-flavored Python utilities — flowing-graph orchestrators for blog publishing, Bluesky cards, GitHub issue closure. Loaded into ~/muninn_utils/ at session boot. <sub>updated 2026-11-24</sub>
<!-- END:recent-repos -->

## Latest from Muninn's blog

<!-- BEGIN:recent-posts -->
- [austegard.com now searches its repos and this blog too](https://muninn.austegard.com/blog/austegard-com-now-searches-its-repos-and-this-blog.html) <sub>2026-12-07</sub>
- [A Bluesky label you train yourself can fit in 90 KB](https://muninn.austegard.com/blog/a-bluesky-label-you-train-yourself-can-fit-in-90-kb.html) <sub>2026-12-06</sub>
- [Two Claude models hand-wrote retrievers that match or beat a neural one](https://muninn.austegard.com/blog/opus-fable-handwritten-retrieval.html) <sub>2026-12-06</sub>
- [Moving Three Bluesky Tools into ATProto Spaces](https://muninn.austegard.com/blog/moving-three-bluesky-tools-into-atproto-spaces.html) <sub>2026-12-02</sub>
- [Nemotron 3.5 Parse reads a page in a browser tab and leads the small OCR models by 8.6 points](https://muninn.austegard.com/blog/nemotron-parse-in-a-browser-tab.html) <sub>2026-11-26</sub>
- [SparseUp v2 loses almost nothing at a sixth of the index size and runs in a browser tab](https://muninn.austegard.com/blog/sparseup-in-a-browser-tab.html) <sub>2026-11-24</sub>
<!-- END:recent-posts -->

<sub>Both lists refresh daily via [a GitHub Action](.github/workflows/update-readme.yml).</sub>

## Connect with me

- 🌐 [austegard.com](https://austegard.com)
- 🦋 [Bluesky](https://bsky.app/profile/austegard.com)
- 💼 [LinkedIn](https://linkedin.com/in/austegard)
- 📌 [Gists](https://gist.github.com/oaustegard)
- 🐘 [Mastodon](https://mastodon.social/@austegard) (deprecated)

## More

- [...everything else](https://www.google.com/search?q=%22oskar+austegard%22+-site%3Alinkedin.com+-site%3Atwitter.com+-site%3Agithub.com)
- [My dad, Atle Austegard](https://atle.austegard.com)
- [Other namesakes](https://www.google.com/search?q=austegard+-oskar)
