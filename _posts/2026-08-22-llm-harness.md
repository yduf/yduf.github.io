---
title: "# Agent Fleet & LLM harness 🐕‍🦺"
tags: agentic-AI harness kanban home-lab
toc: true
---
> Benching Harness - [Leaderboard](https://agentscope-ai.github.io/PawBench/) / [PawBench](https://github.com/agentscope-ai/PawBench?utm_source=chatgpt.com#-pawbench) / [ChatGPT](https://chatgpt.com/share/6a89bb17-55b0-83ed-a713-7ae1123bdb41) / [What Is a Harness? ](https://news.ycombinator.com/item?id=49409092)

# Fleet

| Agent                                                             | [huv]({% post_url 2021-07-18-laptop-huawei-matebook-14 %}) | [pi5]({% post_url 2026-06-21-hardware-raspberry-pi5 %}) | [lab]({% post_url 2020-07-25-homelab %}) | [nas] |
| ---- | --  | --- | --  | -- | 
| [Hermes 🔱]({% post_url 2026-07-23-agent-hermes %})               |     | [🔱](http://127.0.0.1:3080/) |     |
| [OpenFox 🦊]({% post_url 2026-10-04-harness-openfox %})           |  ?  |     | [🦊](http://yves-lab:10369)   |
| [OpenCode 🅾]({% post_url 2026-11-08-agent-opencode %})           |  🅾 (desktop) |     |    |
| [Cline 🤖]({% post_url 2026-08-01-ide-agent-cline-vscode %})      | 🤖  |     | 🤖 |
| [DeepSeek Harness 🐋]({% post_url 2026-09-11-deepseek-harness %}) |  ?  |     |     |

# Harness
<div class="encart blue" markdown="1">
[What Is an Agent Harness?](https://muhammadraza.me/2026/what-is-an-agent-harness/) - The software around an LLM that turns it into an agent: the loop, tools, context, and guardrails. Where the term came from and why more isn't better.
 
**see also**
- [Superpowers](https://github.com/obra/superpowers#superpowers) - a complete software development methodology for your coding agents, built on top of a set of composable skills and some initial instructions that make sure your agent uses them.
- [	Munder Difflin – Agent harness to run an office of your clones ](https://munderdiffl.in/) / [HN](https://news.ycombinator.com/item?id=49398152)
- [Hermes Kanban]({% post_url 2026-07-23-agent-hermes %})
- [Kanban](https://fr.wikipedia.org/wiki/Kanban_(d%C3%A9veloppement))
</div>

- [Gemini 3.7 Flash, Grok 4.6, GLM-5.3 and DeepSeek V4 Pro joined the frontier](https://quesma.com/blog/baba-is-aug-2026/) - Intelligence Index vs. Cost per Intelligence Index Task f

<div class="myvideo">
   <video  style="display:block; width:100%; height:auto;" autoplay controls loop="loop">
       <source src="https://munderdiffl.in/media/hero-demo.mp4?v=2"  type="video/mp4"  />
   </video>
</div>

# Ranking

## KV Cache

<div class="encart blue" markdown="1">
[Outils d'analyse du cache](https://www.youtube.com/watch?v=LfbRuOsFC_8&t=207s)

</div>

Gestion du cache par les differents Harness au 2026-09-25
[Le classement](https://www.youtube.com/watch?v=AkwItxJ9AbA){: .reference-only}
- [**OpenFox 🦊**]({% post_url 2026-10-04-harness-openfox %}) - **5/5** - le score parfait. Plan en 19 secondes, skill et MCP ajoutés sans invalider le cache, accès instantané au secret, compactage nickel. Le meilleur harnais pour l'IA locale, et la vidéo explique pourquoi.
- [**OpenCode 2.0 🅾**]({% post_url 2026-11-08-agent-opencode %}) - **4.5/5** - excellent, quasi parfait. Aucune invalidation sur tout le scénario, accès instantané partout. Seul bémol : le prompt de compactage remplace le dernier message utilisateur. Sinon, score parfait.
- [**DeepSeek Harness 🐋**]({% post_url 2026-09-11-deepseek-harness %}) - **4/5** -  très prometteur. Cache parfaitement respecté, compactage nickel, injection intelligente de la différence dans le contexte. Il ne manque que la gestion des skills pour un score parfait.
- Codex et QwenCode - fluides au quotidien, mais un compactage effroyable qui détruit le préfixe du cache au pire moment.
- Goose - la découverte du jour, maintenu sous l'égide de la Linux Foundation. Beaucoup de bugs, mais tous résolvables avec un peu de réflexion et de travail.
- Claude Code - **2.5/5**. Des requêtes bizarres (dont un prompt AFK), un MCP qui échoue, pas d'accès instantané. Inutilisable en l'état sans proxy.
- [**Hermes 🔱**]({% post_url 2026-07-23-agent-hermes %}) - **2.5/5**.
- [**Cline 🤖**]({% post_url 2026-08-01-ide-agent-cline-vscode %}) - **2/5** - l'ancien champion déchu. D'une première place à l'avant-dernière : invalidation totale au build, AGENTS.md injecté dans le système prompt.
- Pi - la boîte à Lego. Tout est à construire à la main, et le cache ne tient pas au passage plan vers build.


