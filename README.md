## Guillaume Gallon

**English** · [Français](README.fr.md)

**I love to code.** I started very young on mainframes, moved on to x86, and I have kept writing code ever since. I believe in the line of code, and in a future where humanity uses computers wisely, and not the other way round. My references: Hans Jonas, Frank Herbert, and of course Isaac Asimov and Philip K. Dick. On limits, the thinkers of the [Club of Rome](https://en.wikipedia.org/wiki/Club_of_Rome): its founder [Aurelio Peccei](https://en.wikipedia.org/wiki/Aurelio_Peccei), [Donella](https://en.wikipedia.org/wiki/Donella_Meadows) and [Dennis Meadows](https://en.wikipedia.org/wiki/Dennis_Meadows), authors of [The Limits to Growth](https://en.wikipedia.org/wiki/The_Limits_to_Growth), [Jay Forrester](https://en.wikipedia.org/wiki/Jay_Wright_Forrester), whose system dynamics ran their World3 computer model, and [Hasan Özbekhan](https://en.wikipedia.org/wiki/Hasan_%C3%96zbekhan). The people who shaped my code: [Grace Hopper](https://en.wikipedia.org/wiki/Grace_Hopper), [Alice Recoque](https://en.wikipedia.org/wiki/Alice_Recoque), [Margaret Hamilton](https://en.wikipedia.org/wiki/Margaret_Hamilton_(software_engineer)), [Niklaus Wirth](https://en.wikipedia.org/wiki/Niklaus_Wirth) and his [plea for lean software](https://doi.org/10.1109/2.348001), [Philippe Kahn](https://en.wikipedia.org/wiki/Philippe_Kahn), [Jean-Louis Gassée](https://en.wikipedia.org/wiki/Jean-Louis_Gass%C3%A9e), [Marvin Minsky](https://en.wikipedia.org/wiki/Marvin_Minsky), [Hans Moravec](https://en.wikipedia.org/wiki/Hans_Moravec), [Geoffrey Hinton](https://en.wikipedia.org/wiki/Geoffrey_Hinton), [Yoshua Bengio](https://en.wikipedia.org/wiki/Yoshua_Bengio), [Yann LeCun](https://en.wikipedia.org/wiki/Yann_LeCun), [Gérard Berry](https://en.wikipedia.org/wiki/G%C3%A9rard_Berry), [Christophe Demko](https://l3i.univ-larochelle.fr/personnel-laboratoire/demko-christophe/), [Michel Grave](https://www.researchgate.net/scientific-contributions/Michel-Grave-2362224099), Ivan Bies, [Xavier Prince](https://www.linkedin.com/in/xprince/) and [Edward Snowden](https://en.wikipedia.org/wiki/Edward_Snowden).

**Sustainable IT is computing's age of reason.** We have known the rush of raw power, bottomless data and endless features. Now comes mastery: services that scale without draining the planet or the people who use them, useful, accessible, lean, built to last. Computing in the service of humanity, and never the reverse.

Today I teach AI coding assistants to write thoughtful, short, readable code that does exactly what it needs with few resources. They produce a growing share of the world's software, so they should apply eco-design rules from the very first line.

I work at the [Institut du Numérique Responsable](https://institutnr.org) (French Institute for Sustainable IT), across France, Switzerland, Monaco and Africa. I publish open-source digital commons there: RGESN audits, RAPL energy measurement, impact calculators, and eco-design rules for Claude Code, Codex and Mistral Vibe.

What I love most happens far from my desk: helping water and electricity utilities in developing countries untangle their IT, so that the tap runs, the meter reads true and the bill reaches the right door. I go to listen and to learn as much as to fix. The people on site know their network better than any consultant; I bring code, method, and a second pair of eyes.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Guillaume%20Gallon-2E6B4C?style=flat-square&logo=linkedin&logoColor=white)](https://fr.linkedin.com/in/ggallon)
[![Mail](https://img.shields.io/badge/Mail-guillaume.gallon%40gmail.com-A9502A?style=flat-square&logo=maildotru&logoColor=white)](mailto:guillaume.gallon@gmail.com)
[![INR](https://img.shields.io/badge/Institut%20du%20Num%C3%A9rique%20Responsable-member-2E6B4C?style=flat-square)](https://github.com/Institut-du-Numerique-Responsable)
[![Follow](https://img.shields.io/github/followers/gridboy?style=flat-square&label=follow%20%40gridboy&color=6B7A72&logo=github)](https://github.com/gridboy)

### Lean AI coding: Green Claude, Green Codex, Green Vibe

Your coding assistant makes hundreds of design choices a day: queries, payloads, caching, dependencies, which model to call. These plugins give it sustainable IT rules, so it applies them while it writes, when a better choice still costs nothing.

| | [Green Claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) | [Green Codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) | [Green Vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) |
|---|---|---|---|
| **Assistant** | Claude Code (plugin), Claude.ai, Claude API | OpenAI Codex, ChatGPT | Mistral Vibe (Agent Plugins 1.0) |
| **Rules** | 131 general rules, 137 for 24 languages and frameworks, 13 responsible-use practices | RGESN, GR491, Opquast and RGAA in one workflow, 29 languages and frameworks, 15 responsible-use practices | 312 rule sheets: 128 cross-cutting (accessibility included), 129 for 25 languages, 25 responsible-use practices |
| **Checks** | Local Bash/AWK audit, optional hooks | Audit with severity, confidence and verification steps | Deterministic audit and teaching report: a rule counts as verified only when its check ran |
| **Start here** | [Website](https://institut-du-numerique-responsable.github.io/green-claude/) | [Website](https://institut-du-numerique-responsable.github.io/green-codex/en/) | [README](https://github.com/Institut-du-Numerique-Responsable/green-vibe#readme) |

All three share 30 token sobriety rules (NR-TOK): every token read or generated costs compute. They build on RGESN, the French government's eco-design framework, and GR491, under open licences. They guide the model without certifying compliance, and none of them claims an environmental gain nobody measured.

**Try it in one minute**

```bash
# Claude Code
/plugin marketplace add Institut-du-Numerique-Responsable/green-claude
/plugin install green-claude@green-claude

# Codex
git clone https://github.com/Institut-du-Numerique-Responsable/green-codex.git
mkdir -p ~/.agents/skills && cp -R green-codex/green-codex ~/.agents/skills/green-codex

# Mistral Vibe
git clone https://github.com/Institut-du-Numerique-Responsable/green-vibe.git
cd green-vibe && ./scripts/install.sh   # then /reload-plugins in Vibe
```

### Help spread sustainable IT

Your habits of saving memory, queries and I/O are worth gold to coding assistants. Pass them on.

- **Test** one of the three plugins on your next project, then tell us what works and what breaks.
- **Add a rule** for your language, fix an example, translate a page: open an issue or a pull request.
- **Star** the repos: each star helps other developers find them.
- **Follow** [@gridboy](https://github.com/gridboy) and the [Institut du Numérique Responsable](https://github.com/Institut-du-Numerique-Responsable) for new rules and releases.

### Three tracks

**Frameworks and compliance.** I turn RGESN, GR491, Opquast and RGAA into tools people can use. [GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR) helps prioritise sustainable IT actions; [BP-AIR](https://github.com/Institut-du-Numerique-Responsable/BP-AIR) turns the principles into sheets for IT architects; CLIs and generators bring the frameworks into real projects.

**Impact measurement.** I contribute to [WeNR](https://github.com/Institut-du-Numerique-Responsable/wenr-site), [myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact), the [Digital Cleanup Day dataviz](https://github.com/Institut-du-Numerique-Responsable/dataviz-digital-cleanup), [CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL), [nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli) and [eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia). They measure usage, energy and impact, then turn the results into actions. With [simulateur-reparer-remplacer](https://github.com/gridboy/simulateur-reparer-remplacer), I put a price in euros and kgCO₂e on repairing versus replacing a screen, a computer or a smartphone.

**Frugal AI.** Green Claude, Green Codex and Green Vibe (above) bring these rules into Claude Code, Codex and Mistral Vibe. [green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill) adapts them for 11 assistants in 13 languages. For the data layer itself, [green-sql](https://github.com/gridboy/green-sql) teaches any agent to write lean SQL and design sober schemas.

### Projects to open first

| Project | What it does |
|---|---|
| [green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) | Eco-design plugin for Claude Code: RGESN, GR491, Green Software Foundation |
| [green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) | Eco-design skill for OpenAI Codex |
| [green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) | Sustainable IT agent plugin for Mistral Vibe |
| [green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill) | Eco-design rules for 11 AI coding assistants, 13 languages |
| [green-sql](https://github.com/gridboy/green-sql) | Eco-design skill for the data layer: 128 sourced rules with quantified gains (CPU, I/O, storage) to audit SQL/PL/SQL and schemas — works on Vibe, Claude Code, Codex, Cursor |
| [nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli) | RGESN audit CLI: eco-design and accessibility of a web page |
| [eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia) | Environmental impact calculator for generative AI |
| [clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2) | INR × FTCC sustainable IT contract library: 102 model clauses (French) |
| [CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL) | Carbon footprint of a Linux server through RAPL, no hardware probe needed |
| [myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact) | Personal digital impact calculator for the general public |
| [simulateur-reparer-remplacer](https://github.com/gridboy/simulateur-reparer-remplacer) | Repair or replace? Carbon and money saved depending on device lifetime |
| [libroubli](https://github.com/gridboy/libroubli) | Get your personal data erased from nearly 500 data brokers: GDPR, CCPA or voluntary letters sent from your own mailbox, with deadlines and follow-ups |
| [bw_camera](https://github.com/Institut-du-Numerique-Responsable/bw_camera) | Black-and-white V4L2 virtual camera: less bandwidth in video calls |
| [MOOC-Numerique-Responsable](https://github.com/gridboy/MOOC-Numerique-Responsable) | Free MOOCs and course material on sustainable IT |
| [skull_3D](https://github.com/gridboy/skull_3D) | OpenGL rendering of a CTHead scan: bone, tissue, transparency, slices, exploded view |
| [Wing_3D](https://github.com/gridboy/Wing_3D) | 3D modelling, meshes and geometric transformations |
| [awesome-green-software](https://github.com/Green-Software-Foundation/awesome-green-software) | Reference list of green software, Green Software Foundation |

<details>
<summary><b>The 36 INR repositories I contribute to</b></summary>

**Measurement and audit tools**
[myimpact](https://github.com/Institut-du-Numerique-Responsable/myimpact) ·
[CO2_RAPL](https://github.com/Institut-du-Numerique-Responsable/CO2_RAPL) ·
[nr-analysis-cli](https://github.com/Institut-du-Numerique-Responsable/nr-analysis-cli) ·
[bw_camera](https://github.com/Institut-du-Numerique-Responsable/bw_camera) ·
[GPC-ONR](https://github.com/Institut-du-Numerique-Responsable/GPC-ONR) ·
[dataviz-digital-cleanup](https://github.com/Institut-du-Numerique-Responsable/dataviz-digital-cleanup) ·
[eval_impact_ia](https://github.com/Institut-du-Numerique-Responsable/eval_impact_ia) ·
[Energy-Languages](https://github.com/Institut-du-Numerique-Responsable/Energy-Languages) ·
[perf-sentinel-simulation-lab](https://github.com/Institut-du-Numerique-Responsable/perf-sentinel-simulation-lab)

**AI skills and accessibility**
[green-claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) ·
[green-skill](https://github.com/Institut-du-Numerique-Responsable/green-skill) ·
[green-codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) ·
[green-vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) ·
[green-sql](https://github.com/gridboy/green-sql) ·
[claude_skill_accessibilite](https://github.com/Institut-du-Numerique-Responsable/claude_skill_accessibilite)

**Frameworks, charters and best practices**
[BP-AIR](https://github.com/Institut-du-Numerique-Responsable/BP-AIR) ·
[GR491](https://github.com/Institut-du-Numerique-Responsable/GR491) ·
[charter-site](https://github.com/Institut-du-Numerique-Responsable/charter-site) ·
[charte_benr](https://github.com/Institut-du-Numerique-Responsable/charte_benr) ·
[benr](https://github.com/Institut-du-Numerique-Responsable/benr) ·
[clausier_nr_v2](https://github.com/Institut-du-Numerique-Responsable/clausier_nr_v2) ·
[guide-maturite-parties-prenantes](https://github.com/Institut-du-Numerique-Responsable/guide-maturite-parties-prenantes) ·
[wiki-nr](https://github.com/Institut-du-Numerique-Responsable/wiki-nr)

**Websites, platforms and project management**
[academie-nr-site](https://github.com/Institut-du-Numerique-Responsable/academie-nr-site) ·
[isit-europe](https://github.com/Institut-du-Numerique-Responsable/isit-europe) ·
[wenr-site](https://github.com/Institut-du-Numerique-Responsable/wenr-site) ·
[wenr-tools](https://github.com/Institut-du-Numerique-Responsable/wenr-tools) ·
[boite_a_outils](https://github.com/Institut-du-Numerique-Responsable/boite_a_outils) ·
[member](https://github.com/Institut-du-Numerique-Responsable/member) ·
[Projets-arbo](https://github.com/Institut-du-Numerique-Responsable/Projets-arbo) ·
[inr_pmo](https://github.com/Institut-du-Numerique-Responsable/inr_pmo) ·
[.github](https://github.com/Institut-du-Numerique-Responsable/.github)

Plus 5 private INR repositories: Digital Cleanup Day website, numeville, logos, Matomo and the frameworks hub.

Plus 7 repositories under [TCHADEAU](https://github.com/TCHADEAU) for the IT mission of a water utility in Chad: route optimisation, accounting, CMMS, GIS, monitoring, Linux Mint procedures.

</details>

### Tags

**Frameworks**
![RGESN](https://img.shields.io/badge/RGESN-2E6B4C?style=flat-square)
![GR491](https://img.shields.io/badge/GR491-2E6B4C?style=flat-square)
![RGAA](https://img.shields.io/badge/RGAA-2E6B4C?style=flat-square)
![Opquast](https://img.shields.io/badge/Opquast-2E6B4C?style=flat-square)
![Green Software Foundation](https://img.shields.io/badge/Green%20Software%20Foundation-2E6B4C?style=flat-square)

**Topics**
![Eco-design](https://img.shields.io/badge/Eco--design-A9502A?style=flat-square)
![Frugal AI](https://img.shields.io/badge/Frugal%20AI-A9502A?style=flat-square)
![Energy measurement](https://img.shields.io/badge/Energy%20measurement-A9502A?style=flat-square)
![RAPL](https://img.shields.io/badge/RAPL-A9502A?style=flat-square)
![Low-tech](https://img.shields.io/badge/Low--tech-A9502A?style=flat-square)
![Repair](https://img.shields.io/badge/Repair-A9502A?style=flat-square)
![Device lifetime](https://img.shields.io/badge/Device%20lifetime-A9502A?style=flat-square)
![Digital commons](https://img.shields.io/badge/Digital%20commons-A9502A?style=flat-square)
![Privacy](https://img.shields.io/badge/Privacy-A9502A?style=flat-square)
![Accessibility](https://img.shields.io/badge/Accessibility-A9502A?style=flat-square)
![Computer vision](https://img.shields.io/badge/Computer%20vision-A9502A?style=flat-square)
![3D rendering](https://img.shields.io/badge/3D%20rendering-A9502A?style=flat-square)
![Robotics](https://img.shields.io/badge/Robotics-A9502A?style=flat-square)
![Code poetry](https://img.shields.io/badge/Code%20poetry-A9502A?style=flat-square)

**Tools**
![Shell](https://img.shields.io/badge/Shell-1C2723?style=flat-square&logo=gnubash&logoColor=white)
![C](https://img.shields.io/badge/C-1C2723?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-1C2723?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-1C2723?style=flat-square&logo=javascript&logoColor=white)
![Python](https://img.shields.io/badge/Python-1C2723?style=flat-square&logo=python&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-1C2723?style=flat-square&logo=opengl&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-1C2723?style=flat-square&logo=linux&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-1C2723?style=flat-square&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-1C2723?style=flat-square&logo=ollama&logoColor=white)

### What I enjoy

**Algorithms and code poetry.** Data structures, complexity, the pleasure of a well-posed problem. A program that reads like a poem and a poem that runs: code golf, ASCII art, size-constrained demos, where the shape of the source matters as much as what it prints.

**3D, vision and interaction.** [Wing_3D](https://github.com/gridboy/Wing_3D) and [skull_3D](https://github.com/gridboy/skull_3D) started as school projects. The first explores meshes and 3D transformations; the second lets you browse a CTHead scan in C++ with views of bone, tissue, transparency and slices.

[cocoa_kinect](https://github.com/gridboy/cocoa_kinect) explored natural interaction for the control rooms of Veolia Water: augmented reality in plants and restricted areas, new ways to handle and cross-reference information, and open access to data to improve operations and spark cross-team innovation.

**Sustainable IT.** RGESN, GR491, RGAA and Opquast turned into audit CLIs, architecture sheets and rules an AI assistant can read.

**Energy measurement.** RAPL, watts, grams of CO₂. A meter beats a hunch.

**Artificial intelligence.** Coding agents, local models, the footprint of inference.

**Robotics.** Sensors, motors, control loops, following on from the Kinect work.

**Low-tech.** A server hosted on a refurbished smartphone, a minimal energy-autonomous datacenter, reuse before rebuy. The [repair-or-replace simulator](https://github.com/gridboy/simulateur-reparer-remplacer) puts numbers on reuse: what a repair costs, what manufacturing it avoids, and the point where replacing wins again.

**Digital commons.** Open licences, open frameworks, tools other organisations can reuse. [Libroubli](https://github.com/gridboy/libroubli) applies this to privacy: an open registry of data brokers and a tool that drafts your GDPR and CCPA erasure requests, under the EU's own licence, the EUPL.

<!-- profil -->
