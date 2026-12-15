# Matthew Kissinger

**Software engineer building developer tools, AI systems, and interactive software.**

I work in Python and TypeScript, from agent infrastructure and backend services to browser interfaces, real-time graphics, and simulation. I previously built production AI systems for Electrify America. My earlier work covered financial verification and federal healthcare modernization.

**Open to engineering roles and contract projects.** [matt@instruktlabs.com](mailto:matt@instruktlabs.com)  /  [Instrukt Labs](https://instruktlabs.com/)

## Selected work

### [Greenware](https://github.com/instruktlabs/greenware)

I built **Greenware** as the successor to Kiln. You or your coding agent can write a 3D asset in Python and keep revising it after it reaches a game. In the [bench example](https://github.com/instruktlabs/greenware#build-a-bench), changing one number moves the supports, collision shapes and sitting points together.

I still update Kiln, but most of my 3D tooling work now goes into Greenware. [Explore the gallery](https://greenware.dev/) · [Install from PyPI](https://pypi.org/project/greenware/) · [Choose an engine](https://github.com/instruktlabs/greenware/blob/main/docs/installation.md#editors-on-each-system)

### [Kiln](https://github.com/instruktlabs/kiln)

An **MIT-licensed, open-source procedural 3D engine for coding agents**. Available on npm as **[`@instruktlabs/kiln`](https://www.npmjs.com/package/@instruktlabs/kiln)** under **Instrukt Labs**. [Explore KilnStudio.tools](https://kilnstudio.tools/).

Your agent writes JavaScript; Kiln runs it, returns rendered views and structural checks, and preserves the source for revision. Export a GLB and keep an editable asset rather than just its final mesh.

I built the engine, MCP server, CLI, TypeScript SDK, saved-revision workflow, and workspace tooling. Local plugins support Claude Code and Codex, with setup for other supported coding agents. [Installation](https://github.com/instruktlabs/kiln/blob/main/docs/install.md) · [Gallery](https://kilnstudio.tools/gallery/) · [Interactive scenes](https://kilnstudio.tools/scenes/)

A hosted beta relaunch is in progress, with general availability planned soon. I am working toward inclusion in the official Claude Code and Codex plugin libraries.

### [construkt](https://github.com/instruktlabs/construkt)

An **MIT-licensed MCP server that tells a coding agent where it is running**. Available on npm as **[`@instruktlabs/construkt`](https://www.npmjs.com/package/@instruktlabs/construkt)** under **Instrukt Labs**.

One `orient` call returns the machine, how busy it is, the other machines and storage it can reach over ssh and rclone, who it works for and the local time, in the same shape in Claude Code, Codex, Cursor, OpenCode and other harnesses. Inside a container it reports the container's CPU and memory limits, not the host's, and it recognizes cloud-agent sandboxes.

Built in TypeScript on the official MCP SDK as one dependency-free file for Node and Bun. It answers in about 0.2 s and is tested on Windows, Linux and macOS. [Install](https://github.com/instruktlabs/construkt#install-into-a-harness) · [What each harness showed](https://github.com/instruktlabs/construkt/blob/main/docs/harness-matrix.md)

### [Sheepdog Sim](https://github.com/matthew-kissinger/sds)

A browser game about guiding 25, 75 or 200 sheep into their pen. Play solo or invite friends for co-op or shared-flock competition with two to four players. Built with TypeScript, React and Three.js, with WebGPU and WebGL2 rendering. **AGPL-3.0-or-later.** [Play Sheepdog Sim](https://sheepdogsim.com/).

**22,600+ player profiles** and **3,900+ saved timed finishes** as of December 11, 2026. Since playtime tracking began in late November, the game has recorded **333+ hours of active play** and an estimated **6,800 runs that ended without a completion**.

### [Ski Sim](https://skisim.app/)

My browser skiing game has 12 trails, freestyle tricks and rails, online time and freestyle rankings, and multiplayer. Built with TypeScript, React Three Fiber, and Three.js, with Cloudflare Pages Functions and D1 for rankings.

**9,400+ player profiles** and **25,200+ accepted online runs** as of December 11, 2026. Since playtime tracking began in late November, the game has recorded **1,375+ hours of active play**, including practice and free skiing. Run-end reports captured **637+ hours across 61,600+ ticketed runs without a saved finish**.

### [Three.js Field Grass](https://github.com/matthew-kissinger/threejs-field-grass)

A reusable interactive grass system with deterministic placement, wind, and movement-responsive deformation. Plain Three.js API with an optional React Three Fiber adapter. **MIT-licensed source preview.** [Interactive examples](https://matthew-kissinger.github.io/threejs-field-grass/)

## In development

### [Sperm Whale Simulator](https://spermwhalesim.com/)

I’m building a PC game in Godot, coming soon to Steam. Play through the life of a sperm whale. Swim with your pod, progress through growth phases, dive into the dark, and use echolocation to hunt squid and other creatures. [Watch the reveal trailer on YouTube](https://www.youtube.com/watch?v=2fR5iEitWqo) · [Midnight Zone browser film](https://spermwhalesim.com/midnight-zone/).

### [Ocean Lab](https://matthew-kissinger.github.io/ocean-lab/)

An interactive Three.js ocean and sky playground. Take the helm of a gaff-rigged sloop, change the sea state, and see how the boat responds.

### [OBJEKT 62](https://objekt62.com/)

My closed-source browser salvage game with single-player exploration and private co-op. Its multiplayer systems use server authority, prediction and reconciliation, persistence, and shared vehicle crews.

## Work with me

I build agent integrations, automation, backend services, internal tools, and interactive web applications. Python and TypeScript are my main languages; I use React, AWS, and the Strands Agents SDK, alongside Three.js and WebGPU for graphics work.

Much of my professional code lives in company repositories. The projects above show how I approach systems, tools, and usable interfaces in my own work.

For a role or project, reach me at **[matt@instruktlabs.com](mailto:matt@instruktlabs.com)**.
