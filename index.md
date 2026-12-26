# Homebrew AI Club
> **Build it. Share it. Let others improve it.**

## What Have You Built With AI?

In the 1970s, a group of hobbyists gathered to share their homemade computer projects. They called it the Homebrew Computer Club.
Today, we are living through another transformative moment.
**Welcome to Homebrew AI Club**: a community for staff exploring, building, testing, and sharing practical applications of Generative AI.

## Bring What You Are Working On

We welcome demonstrations and discussions of:

- Copilot agents and assistants
- AI-powered workflows
- Automated reports and documents
- Custom GPTs
- Research and productivity tools
- Prompt libraries
- Proofs of concept
- Experiments that failed but taught valuable lessons

## How It Works

- **Show & Tell:** Demonstrate something you built.
- **Share & Learn:** Discuss what worked, what didn't, and what comes next.
- **Connect & Collaborate:** Meet others exploring AI across campus.

## Upcoming Meeting

**Date:** TBD  
**Time:** TBD  
**Location:** TBD

## Repositories

| Repo/Author | Description | Deployment |
|------|-------------|------------|
| [Agent Chat Lab](https://github.com/angrave/agentic)<br>Lawrence Angrave | You chat with a large language model. It can't touch your computer directly — instead it asks to use tools: run Python (with pandas), list/read/write files, search the web, and download pages or data. Your browser runs each tool and sends the result back. The model repeats this think → act → observe loop until it can answer. Every step is shown below as a purple card you can open. | [https://angrave.github.io/agentic](https://angrave.github.io/agentic) |
| [Agents](https://github.com/mchenry/agents)<br>Kenton McHenry | Lightweight agents that watch a folder or Google Doc and act when it changes — coach a draft with comments, or regenerate reports when the data updates. Start/stop each from a dashboard, trigger a run on demand, and open or download what they produce. | [https://adal.ncsa.illinois.edu:5080](https://adal.ncsa.illinois.edu:5080) |
| [App Template](https://github.com/mchenry/app-template)<br>Kenton McHenry | A working starter web app to build on — a page, a Python back end, and saved data, already wired together, with double-click, one-command, or Docker ways to start. Describe the app you want to Claude and it reshapes the template for you. | Runs locally (copy, then double-click to start) |
| [Ceramics](https://github.com/hwenchi/ceramics)<br>Wenqi He | Visualize what you're working on. | [https://ceramics.software-dev.ncsa.illinois.edu](https://ceramics.software-dev.ncsa.illinois.edu) |
| [Docent](https://github.com/ncsa/docent)<br>Kenton McHenry | Docent is a configurable voice-and-web AI assistant that answers questions from your own documents — with citations — and can present slide decks, run multi-step document-processing programs, and connect to live systems like your wiki. | [https://adal.ncsa.illinois.edu](https://adal.ncsa.illinois.edu) |
| [EverDraft](https://github.com/ncsa/everdraft)<br>Kenton McHenry | Turn rough notes into a written document: generate a draft, keep every version in history, and diff any version against the current one. Optional read-aloud. | [https://adal.ncsa.illinois.edu:5004](https://adal.ncsa.illinois.edu:5004) |
| [ghInstaller](https://github.com/mchenry/ghInstaller)<br>Kenton McHenry | A small desktop app that installs other apps straight from GitHub: type a repository, click Install, and it downloads and unpacks it into a local Applications folder, ready to launch. Needs only Python — nothing to pip install. | Runs locally (desktop app) |
| [Grant Sift](https://github.com/ncsa/grant-sift)<br>Chen Wang | Reads Grants.gov, 36 foundation and corporate-award pages, three sitemap-expanded funders and an RSS feed, scores each call for RSE relevance against a roster of past collaborators. | [https://grant-sift.software-dev.ncsa.illinois.edu](https://grant-sift.software-dev.ncsa.illinois.edu) |
| [LoRA Studio](https://github.com/mchenry/loraStudio)<br>Kenton McHenry | Train a language model on a folder of documents: it fine-tunes a LoRA on a model you choose (Qwen3-8B by default) on your own GPU, compares the model before and after, lets you chat with it, and exports it to opStudio. Each LoRA is its own project. | Runs locally (desktop app) |
| [Miles](https://github.com/ncsa/miles)<br>Kenton McHenry | A hands-free voice assistant for use while driving: ask questions by voice and have it read your documents aloud, block by block. | [https://adal.ncsa.illinois.edu:5005](https://adal.ncsa.illinois.edu:5005) |
| [opStudio](https://github.com/mchenry/opStudio)<br>Kenton McHenry | Run open-weight language models on your own GPU: search Hugging Face for GGUF models with a 🟢/🟡/🔴 "fits in your VRAM" estimate, download, and chat with streaming replies and tokens/second stats. Serves a local OpenAI-compatible API while a model is loaded. | Runs locally (desktop app) |
| [Paper Tools](https://github.com/mchenry/paper-tools)<br>Kenton McHenry | One Claude plugin with three research-paper skills: novelty-check (is the idea new?), citation-check (do the references exist and support the claims?), and ieee-format (convert to IEEE LaTeX or Word without changing the words). Ask in plain words from any folder, with the paper in the same message. | Runs in Claude (plugin) |
| [pbcardio](https://github.com/mchenry/pbcardio)<br>Kenton McHenry | A 10-minute punching-bag cardio timer: 20 rounds of 30 seconds. The Python server owns the clock and syncs every connected browser over a WebSocket, so a phone by the bag and a TV across the room stay in step — with a bell, spoken drills (ElevenLabs coach voice), countdown beeps, and SVG punch diagrams per round. | [https://adal.ncsa.illinois.edu:5009](https://adal.ncsa.illinois.edu:5009) |
| [PI Suite](https://github.com/ncsa/pisuite)<br>Kenton McHenry | The idea is all that matters, and the team that can realize it! Write, review, revise proposals to a published solicitation.| [https://adal.ncsa.illinois.edu](https://adal.ncsa.illinois.edu) |
| [Prompt or App](https://github.com/mchenry/prompt-or-app)<br>Kenton McHenry | An advisor for a question every builder hits: should the tool you have in mind be a prompt you use with an AI assistant, or an application you build? Describe the tool and it recommends one — prompt, app, both, or prompt now and app later — with a confidence level, the factors that decided it, pros and cons of each, and a suggested starting shape. | Runs in Claude (open the prompt) |
| [Storyboard](https://github.com/mchenry/storyBoard)<br>Kenton McHenry | Storyboard an AI video scene by scene: generate each scene's first frame with Gemini, animate it into a clip with PixVerse, redub voices with ElevenLabs and lip sync them, then stitch the clips into one video with a music track. | Runs locally (double-click Mac app) |
| [SUPERSTES](https://github.com/longshuicy/SUPERSTES)<br>Chen Wang | A short narrative web game in two chapters. Plain HTML/CSS/JS, no build step, no backend, no persistence. | [https://longshuicy.github.io/SUPERSTES](https://longshuicy.github.io/SUPERSTES) | 
| [Tiffin](https://github.com/mchenry/tiffin)<br>Kenton McHenry | Point it at a repository and it serves up a finished, double-click desktop app. An orchestrator (not a new packager) that drives mature tools — PyInstaller, a native WebKit shell, hdiutil — to turn a Python + web-UI app into a self-contained macOS `.app` and `.dmg`, with a first-run bring-your-own-key wizard and a curl-based installer that side-steps quarantine. No Apple account needed. | Runs locally (build tool) |
| [TwentyFour](https://github.com/longshuicy/twentyfour)<br>Chen Wang | Four cards. Use each one exactly once with + − × ÷ to make 24. Clear the deck as fast as you can. | [https://longshuicy.github.io/twentyfour](https://longshuicy.github.io/twentyfour) |
| [U.N.K.](https://github.com/ncsa/UNK)<br>Kenton McHenry | Ultimate NCSA Kombat! | [https://adal.ncsa.illinois.edu:8000](https://adal.ncsa.illinois.edu:8000) |
| [VGCartography]()<br>Max Burnette | Video game maps. | [https://www.vgcartography.com](https://www.vgcartography.com) |
| [WrongUINiverse](https://github.com/longshuicy/wronguinverse)<br>Chen Wang | A universe of four controls, where nothing means what it looks like. | [https://longshuicy.github.io/wronguinverse](https://longshuicy.github.io/wronguinverse) |
| [You are here.](https://github.com/longshuicy/YouAreHere)<br>Chen Wang | Every character starts inside their own story. Choose the worlds, pick someone in them, take the walls down, and watch who they end up knowing. | [(https://longshuicy.github.io/YouAreHere/lab](https://longshuicy.github.io/YouAreHere/lab)|

### Interested in Presenting?

Contact [mchenry@illinois.edu](mailto:mchenry@illinois.edu) and bring your ideas, experiments, and curiosity.

**Everyone Welcome.**

