- from https://skills.tenten.co/en/docs/skills-atlas-ai-reverse-engineering-ten-skills

# AI reverse-engineering skills: sources, dependencies and evidence checks for 10 tools

## Scope and source identities {#editor kicker="Editor's note"}

[zg0820's original post](https://x.com/zg0820/status/2119399907174011380) lists 10 AI reverse-engineering tools for applications, Android, frontend JavaScript, CTF and public product research. The projects include method documents, skill collections, CLIs, MCP servers and complete workspaces, each with its own installation and runtime requirements.

Neither the original post nor [the author's follow-up](https://x.com/zg0820/status/2119720672821932291) contains GitHub links. The sources were matched by name and features. The Android item has a derivative, and two ctf-skills candidates partially match the description, so the author's intended repositories cannot all be confirmed.

```note title="Research and execution scope"
This guide uses 12 repositories and 67 documents and source files pinned to commits, fetched on 2026-11-10. The research checked skill content, installation entry points and parts of the implementation; it did not install upstream projects, start MCP servers, analyze an actual application or rerun benchmarks. Examples and task prompts are suggested procedures that require separate validation with samples you own or in authorized environments.
```

## Ten tools in source order {#tools kicker="Capabilities and inputs"}

```cards variant=entry
- rank: 1
  repo: morluto/rea
  url: https://github.com/morluto/rea/blob/e9b6c87c1cacac24a0376a93e70aa07d0d530b9a/README.md
  title: REA
  tagline: Connect application analysis tools through MCP or CLI
  desc: Analyze JavaScript, Electron and native binaries with evidence, coverage and unknowns. Static JavaScript analysis does not need a native engine; deeper native analysis still depends on the selected provider.
  chips: [MCP, CLI, Electron]
  featured: true
- rank: 2
  repo: zhaoxuya520/reverse-skill
  url: https://github.com/zhaoxuya520/reverse-skill/blob/cab634bd855fc287f6e420c1f36fd1a6b9245960/README.md
  title: reverse-skill
  tagline: Identify the scenario before choosing methods and tools
  desc: Organize analysis through rules, routing, task scope and a tool index. Produce a timeline, evidence and conclusions; optional client adapters still require the complete local repository.
  chips: [Scenario routing, Tool index, Evidence reports]
  featured: false
- rank: 3
  repo: SimoneAvogadro/android-reverse-engineering-skill
  url: https://github.com/SimoneAvogadro/android-reverse-engineering-skill/blob/0c7cf89830993df7dfc178498f69952262808bea/README.md
  title: android-reverse-engineering-skill
  tagline: Identify APK types, decompile packages and collect API clues
  desc: Use tools such as jadx to analyze APK, XAPK, JAR and AAR files and map call chains and code structure. Kotlin class-name suggestions depend on retained metadata and decompiled text; they cannot guarantee recovery of every name.
  chips: [Android, jadx, Kotlin]
  featured: false
- rank: 4
  repo: Jakeschincariol/replica-skill
  url: https://github.com/Jakeschincariol/replica-skill/blob/77c9436fb3d18c3d58169efb8caf4fe906b0dc51/README.md
  title: replica-skill
  tagline: Independently rebuild functionality and UX from public behavior
  desc: Connect research on public pages and flows to a new product's architecture, implementation, tests and difference analysis. Data models are inferences with confidence labels; branding, assets and backend design require independent work.
  chips: [Public product research, UX, Independent implementation]
  featured: false
- rank: 5
  repo: aicodeking/leanrea
  url: https://github.com/aicodeking/leanrea/blob/09ba4aa0217f82cd880f855a60b877f59f39b22b/leanrea/SKILL.md
  title: leanrea
  tagline: Direct existing command-line tools with one skill document
  desc: Identify the file type, then use the agent's shell and local analysis tools. The pinned skill file is 8,374 bytes; it starts no MCP server, but still requires tools and execution permissions for the target.
  chips: [CLI, Local tools, Method document]
  featured: false
- rank: 6
  repo: ctf-skills
  url: "#identity"
  title: ctf-skills
  tagline: A CTF skill collection with an unresolved repository identity
  desc: Both ljagiello and Huoxing999 have projects with this name, with different challenge categories and dependencies. The original post has no owner link; select a candidate before reading its category and installation documentation.
  chips: [CTF, Same-name candidates, Challenge routing]
  featured: false
- rank: 7
  repo: P4nda0s/reverse-skills
  url: https://github.com/P4nda0s/reverse-skills/blob/a2baa31c58a3567977188414da68c8c842057152/README.md
  title: reverse-skills
  tagline: Infer symbols and structures from decompiled data
  desc: Includes rev-symbol, rev-struct and guidance for observing with Frida and emulating snippets with Unicorn. Some skills read IDA exports or a connected IDA Pro MCP; tool requirements depend on the module.
  chips: [Native analysis, Frida, Unicorn]
  featured: false
- rank: 8
  repo: WhiteNightShadow/hello_js_reverse_skill
  url: https://github.com/WhiteNightShadow/hello_js_reverse_skill/blob/9fb8e001d68a5e0b83f12285950f667f219623a9/SKILL.md
  title: hello_js_reverse_skill
  tagline: Analyze frontend behavior with versioned evidence
  desc: Provides problem routing, Cookie attribution, signature clues and comparison methods. Check generation, acceptance, target success and continued usability separately; a single HTTP 200 does not establish success.
  chips: [JavaScript, Browser evidence, Layered validation]
  featured: false
- rank: 9
  repo: LING71671/open-reverselab
  url: https://github.com/LING71671/open-reverselab/blob/d0ccbdca39419b0f2261c32659fe4fa16664f435/README.md
  title: Open-ReverseLab
  tagline: A workspace with a knowledge base, MCP and evidence directories
  desc: Manage Web, Android and Windows analysis in separate areas. The source declares more than a hundred MCP tools; actual availability requires starting the server and checking each tool's local dependencies.
  chips: [Knowledge base, MCP, Workspace]
  featured: false
- rank: 10
  repo: Fausto-404/js-reverse-automation--skill
  url: https://github.com/Fausto-404/js-reverse-automation--skill/blob/d8969b1bf9fbb445b32de4187a4e04bcd5db75b6/js-reverse-automation/SKILL.md
  title: js-reverse-automation--skill
  tagline: Browser evidence and JSRPC artifact delivery
  desc: The actual skill name is js-reverse-automation; it connects Chrome MCP, JSRPC, Flask and Burp artifacts. The pinned version lacks the requirements.txt required by its installation documentation, so resolve the missing dependency list before startup.
  chips: [Chrome MCP, JSRPC, Installation blocker]
  featured: false
```

## Same-name sources and description differences {#identity kicker="Mappings to confirm first"}

| Item | Sources read | Selection guidance |
| --- | --- | --- |
| Android skill | SimoneAvogadro original; CreditTone derivative | Use the original for the APK, Kotlin class-name and API guidance here; the derivative focuses on Codex and dynamic scripts, so keep their installation steps separate |
| ctf-skills candidate A | [ljagiello/ctf-skills](https://github.com/ljagiello/ctf-skills/blob/2ad85d368a86c2bc1ce13143a3768f4e55fd1c61/README.md) | Separates Reverse, Pwn, Crypto, Forensics and other categories, with a central tool installation process |
| ctf-skills candidate B | [Huoxing999/ctf-skills](https://github.com/Huoxing999/ctf-skills/blob/130e3a1e3546924cfb3f682a719ed7ea765f7958/README.md) | Centers on six modules, Web, Crypto, Reverse, Stego, SQLi and Misc; prepare each environment from its own documentation |

[The CreditTone derivative's README](https://github.com/CreditTone/android-reverse-engineering-skill/blob/21315ec1121352c204933e668e062885b571cf78/README.md) supports version comparison but cannot replace the current original documentation. The module counts, installers and Python requirements of the two CTF candidates must also remain separate.

| Source or promotional wording | Verified limits |
| --- | --- |
| Pixel-level replication with replica-skill | The official guidance requires independent branding; the difference tool compares layout edges and ignores color by default, without targeting pixel parity with the original site |
| Recovering backend architecture from public screens | Public screens support data-model hypotheses and a new architecture, without confirming the original service's private schema or APIs |
| leanrea's 8 KB size and lower cost | 8,374 bytes is the skill file size; the README benchmark compares old REA 6.5.0 on one machine and model, with 3 repetitions per cell, and was not rerun here |
| Hundreds of Open-ReverseLab tools | Static server declarations do not establish that every tool is installed, connected and tested |
| Kotlin name recovery | Available metadata and annotations support class-name suggestions, without guaranteeing recovery of method, field or pure Java class names |

## Installation forms and dependencies {#install kicker="Prepare skills, servers and tools separately"}

Skill documents supply operating rules, MCP registration gives an agent tool interfaces, and analysis engines process samples. Check all three separately before treating a listed skill as a working environment.

| Tool | Official installation entry point | Additional environment or limits |
| --- | --- | --- |
| REA | npm setup, or the documented plugin/CLI route | Node.js and npm that meet the version requirements; native analysis also needs a provider, and some Linux routes need procps-compatible ps |
| reverse-skill | Clone the complete repository and update the local tool index | Java/JDK, Node.js, Python and scenario-specific tools; the Codex adapter does not install external tools automatically |
| Android original | Claude Code marketplace plugin | Java JDK 17+ and jadx; Kotlin mapping scripts use Python 3, with other decompilers selected by route |
| replica-skill | Claude Code plugin, or a copy of the skill directory | Bundled offline tools need Python 3.8+; prepare the browser, application framework and deployment services separately |
| leanrea | skills CLI or a manual copy of the skill directory | A working shell and file, rg, asar, jadx or native tools required by the target |
| ctf-skills | The selected candidate's README | ljagiello's pyproject requires Python 3.12+; check category-specific tools separately |
| reverse-skills | skills CLI | IDA exports or a working MCP; prepare Frida, Unicorn and other tools by module |
| hello_js_reverse_skill | Copy into the host's skill directory as the README describes | Check the Node, Python, WASM or browser route; the browser route also needs a Camoufox MCP environment |
| Open-ReverseLab | Clone the workspace and read the platform's START_HERE entry | Python 3.10+, uv and tools for the relevant area; Windows GUI tools are not automatically available across platforms |
| JS automation skill | Chrome MCP registration plus the internal skill directory | Python 3.10+, Flask, requests, jsonschema and external JSRPC; the missing requirements.txt remains unresolved |

### Documented installation entry points

REA setup proposes changes to agent configuration and backs up existing settings; review them, follow the tool's prompts and restart the agent. Running setup is an installation step that can change configuration.

```bash
npx rea-agents setup
```

Each line below is an independent option; choose the one you need. The CTF command explicitly selects the ljagiello candidate, without confirming that the original post intended it.

```bash
npx skills add aicodeking/leanrea
npx skills add P4nda0s/reverse-skills
npx skills add ljagiello/ctf-skills
```

The Android and replica entry points below apply to Claude Code. Other hosts require a project's adapter or manual directory setup; these plugin commands cannot be applied directly.

```text
/plugin marketplace add SimoneAvogadro/android-reverse-engineering-skill
/plugin install android-reverse-engineering@android-reverse-engineering-skill
/plugin marketplace add Jakeschincariol/replica-skill
/plugin install replica-skill@replica-skill
```

```warning title="JS automation installation blocker"
The pinned README and pipeline require requirements.txt, but the complete source tree lacks that file. Package checks in the doctor source are not a complete version list; confirm dependencies and installation with upstream before testing startup, and do not treat a command requiring the missing file as a complete installation process.
```

## Task types and suggested deliverables {#selection kicker="Choose an entry point for the question"}

| Known question or input | Evaluate first | Required deliverable |
| --- | --- | --- |
| Locating functionality in an Electron/JavaScript release you own | leanrea or REA | Module and IPC clues, file locations, observations and unknowns |
| Choosing tools for an APK, JS or native sample | reverse-skill | Scenario identification, tool index, task scope and a minimal analysis plan |
| Classes and API clues in an Android package | Android original | Framework identification, call chains and class-name mappings with sources |
| Symbols and data structures in native decompiler output | reverse-skills | Checkable hypotheses based on strings, constants, cross-references and offsets |
| Name mappings in a Unity IL2CPP release you own | rev-u3d-dump in reverse-skills | Binary-to-metadata mappings and symbol artifacts for analysis tools |
| Designing another product from public product behavior | replica-skill | Screens/flows, inferred models, a new architecture, independent branding and a test plan |
| Request differences and Cookie origins in a Web interface you own | hello_js_reverse_skill | Versions, actions, paired evidence and layered validation results |
| Local CTF attachments and lab challenges | The selected ctf-skills candidate | Challenge routing, dependencies and reproducible records |
| Shared directories for evidence and tools across areas | Open-ReverseLab | Source mappings for samples, exports, notes and reports |
| JSRPC/Flask/Burp deliverables | JS automation skill, after resolving its installation blocker | Separate checks of artifact contracts and evidence from actual operations |

The Unity module and Android analysis can support maintenance and research on game releases, though this list covers general reverse engineering. For game planning, engine implementation and interface skills, see the [game development topic](https://skills.tenten.co/?tag=game-development#documents).

## Evidence records and acceptance checks {#evidence kicker="Observations, inferences and unknowns"}

REA, leanrea and the JS method documents require a distinction between direct observations and inferences. Limit the work to one question, preserve sample identities, tool versions, inputs and outputs, and link every conclusion to an evidence location.

| Evidence type | Supported conclusion | Conclusion not yet supported |
| --- | --- | --- |
| Strings, files and decompiled snippets | Specific content or a candidate call relationship exists in that version | The path was triggered at runtime |
| Reproducible execution records | A specified version behaved a certain way under specified actions | All versions, accounts or environments behave the same way |
| Model-proposed architecture and class names | Hypotheses for later checking | The original author's architecture or names have been recovered |
| Generated code and test artifacts | Files meet the checked contract | The real service, JSRPC action or complete workflow works |

hello_js_reverse_skill separates generation, acceptance, target success and continued usability. The JS automation skill also distinguishes port connectivity, artifact contracts and actual actions; timeouts, error responses and evidence from old pages cannot count as passes.

### Comparison case for an Electron application you own

This suggested case uses read-only copies of two versions of the same application you own, with one question: "What changed in the modules and IPC calls after search was added?" Establish candidate paths through static analysis, then arrange runtime observation when execution evidence is needed.

```note title="Task for the agent"
Compare the old and new Electron samples I provide, investigating only module and IPC changes for search. Record sample identities and available tools, then select the JavaScript analysis route in leanrea or REA; classify each conclusion as a direct observation, inference or unknown, with file locations and tool output. Do not modify the original samples; list concrete requirements before launching an application, installing tools or using the network.
```

1. Create a separate working directory and preserve the mapping between original samples and output locations.
2. Inventory modules, imports and IPC clues by file type, keeping the scope limited to search.
3. Compare candidate call paths across both versions using the same inputs for the same question.
4. Mark branches lacking execution evidence as unknown and state the next action that could verify them.
5. Deliver sample versions, tools, commands and output paths so another person can repeat the comparison.

```checkpoint
Every confirmed conclusion has an evidence location that can be opened; label inferences and unobserved branches separately. Another person can reproduce the corresponding output with the same samples and commands; file generation, an open port or HTTP 200 alone cannot establish that a complete workflow passed.
```

## Limits and troubleshooting {#warnings kicker="Check prerequisites first"}

| Symptom | Check first | Next action |
| --- | --- | --- |
| A skill appears but its tools cannot run | Host shell permissions, tool locations and versions | Complete the dependencies for the selected scenario without installing every tool at once |
| MCP is registered but the analysis engine is unavailable | Server status, provider paths and platform | Validate the required capability with the same minimal sample |
| Decompiled names are unreliable | Metadata, obfuscation and artifact sources | Preserve original names and evidence without overwriting facts with inferences |
| A Unicorn snippet cannot execute | External functions, memory and system dependencies | Reduce the snippet and list the missing environment; do not treat it as full OS emulation |
| JS returns 200 but the result is wrong | Application content, evidence version and action pairing | Check target success and continued usability separately |
| Evidence is unavailable for closures, internal WASM functions or cross-origin iframes | The skill's stated capability limits | Record the unsupported scope and use accessible sources and methods |
| Code exists without evidence of a real action | Contract tests being conflated with execution tests | Report file checks, connectivity and actual operation results separately |

Analysis output can contain sample content, request data or credentials. Before sharing it, check source paths and export scope, retain versions and steps needed for troubleshooting, and remove private data unrelated to the question.

## Selection guidance and further reading {#recommend kicker="Start with your existing environment"}

```cards variant=rec
- label: Local tools already available
  title: Start with leanrea's file identification and inventory
  body: Produce an evidence report for one sample you own, then evaluate REA if you need consistent MCP or CLI output; document size does not establish analysis capability.
- label: Unclassified question
  title: Plan the scenario and tools with reverse-skill
  body: Check the tool index, scope and minimal analysis target before reading the relevant skill; avoid loading the entire tool collection at once.
- label: Native and Android
  title: Choose Android or reverse-skills for the sample
  body: Use the Android route for APK structure and Kotlin clues; select a specific module for symbols and structures in existing decompiled data or Unity mappings.
- label: Public product research
  title: Define an independent product with replica-skill
  body: Separate observations, inferred models and new product design, and keep independent branding; validate functionality and flows without treating inferences as the original service's architecture.
- label: Web and workspaces
  title: Confirm the evidence route and actual dependencies
  body: JS method documents support versioned evidence and layered validation, while Open-ReverseLab manages work across areas; resolve the missing dependency list before taking the JSRPC route.
```
