# Frontend & Design Tools

**Last Updated:** 2026-12-16

Design systems, UI generators, and design-focused resources for AI agents.

## Tools
- **[claude-webkit](https://github.com/hainrixz/claude-webkit)** — Automated landing page builder. No-code website generator with 21 bundled skills, professional design output, and Vercel deployment.
- **[HTML Anything](https://github.com/nexu-io/html-anything)** — Agentic HTML editor: local coding-agent CLI writes ship-ready HTML (75 skills × 9 surfaces: magazine, deck, poster, XHS/tweet, prototype, data report, Hyperframes). Sandboxed preview; export WeChat/X/Zhihu/HTML/PNG. No API key. Site: [open-design.ai/html-anything](https://open-design.ai/html-anything/). Run: `pnpm install` then `pnpm -F @html-anything/next dev`.
- **[MotionSites](https://motionsites.ai/)** — Library of AI website prompts and motion/3D landing-page inspiration for Lovable, Bolt, Cursor, and Claude. Free Claude skill: [Motionsites-AI/claude-skill](https://github.com/Motionsites-AI/claude-skill) (`/plugin marketplace add Motionsites-AI/claude-skill` then `/plugin install motionsites-web-builder@motionsites`).
- **[LandingPagePrompts](https://landingpageprompts.com/)** — ~640 free landing-page, hero, and portfolio designs with live previews; copy each page's full design brief into Cursor, Claude Code, Codex, Lovable, Bolt, or v0. Prompts are MIT (original) or CC BY 4.0 (community).
- **[design.dev Templates](https://design.dev/templates/)** — Free copy-paste prompt templates for landing pages and UI components (WebGL, 3D, text effects, chat UIs) with live demos; prompts pin exact colors, sizes, and easing. Free for personal and commercial use.
- **[Herofold](https://herofold.dev/)** — 212 live landing pages plus blocks and motion components, each with its prompt, `DESIGN.md`, and code. Free and Pro tiers.
- **[Design Hub](https://dsgnhub.org/prompts/)** — Gallery of 631 animated sections and full pages; hover to preview, then open the prompt for Lovable, Cursor, Bolt, or Claude. Free and Pro prompts (Pro via MotionSites).
- **[Ping](https://ping.design/)** — 36 hand-picked real websites (Linear, Stripe, Vercel, …), each with a style prompt, hex palette, fonts with free alternatives, downloadable `DESIGN.md`, and CSS variables. Free.

## Design systems (DESIGN.md)
- **[DESIGN.md (Google Labs)](https://github.com/google-labs-code/design.md)** — Format spec for describing a visual identity to coding agents (tokens + rationale). Lint/diff CLI: `npx @google/design.md lint DESIGN.md`. Spec: [stitch.withgoogle.com/docs/design-md/specification](https://stitch.withgoogle.com/docs/design-md/specification).
- **[Awesome Design.md](https://github.com/voltagent/awesome-design-md)** — Curated collection of 73+ DESIGN.md files from major brands (Claude, Stripe, Figma, Notion, Apple, Tesla, Spotify). AI-readable design systems with color palettes, typography, and components. 60+ companies analyzed. 117k stars.
- **[Refero Styles](https://styles.refero.design/)** — 2,000+ AI-readable design systems. DESIGN.md examples for AI agents. MCP integration.

## Design skill packs
These are installed in the Claude Code harness; see [claude-code/skills.md](../claude-code/skills.md#design--ui-34-skills).
- **[Taste-Skill](https://www.tasteskill.dev/)** — Anti-slop frontend design skill set (13 skills).
- **[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — AI design-intelligence skill (79 searchable UI styles, design-system generator). Site: [uupm.cc](https://uupm.cc/). Install CLI: `npm install -g ui-ux-pro-max-cli` then `uipro init --ai <assistant>`. Claude Code: `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` then `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`.
- **[Impeccable](https://impeccable.style/)** — Complete design vocabulary for agents (critique, audit, polish, and more).
- **[Emil Kowalski skills](https://emilkowal.ski/skill)** — Design engineering and animation (13 skills).
- **[Interface Design](https://github.com/Dammyjay93/interface-design)** — Design-engineering skill for Claude Code and other agents, aimed at dashboards, apps, and admin panels (not marketing sites). Principle-based craft plus memory: saves spacing, color, and depth decisions to `.interface-design/system.md` and reloads them each session for consistent UI. Site: [interface-design.dev](https://interface-design.dev). Install: `npx skills add https://github.com/dammyjay93/interface-design --skill interface-design`.
- **[Apple Design Skill](https://github.com/dickwu/apple-design-skill)** — Cross-platform UI/UX design reviewer grounded in Apple’s Human Interface Guidelines (123 HIG pages). Works with Flutter, React Native, Tauri, Electron, SwiftUI, UIKit, AppKit; Claude Code, Cursor, Codex, and more. Install: `npx skills add dickwu/apple-design-skill`.

## UI components
- **[Kokonut UI](https://github.com/kokonut-labs/kokonutui)** — 100+ open-source React components built with Tailwind CSS, Motion, and shadcn/ui (AI, buttons, forms, and more). Install via shadcn registry. Site: [kokonutui.com](https://kokonutui.com). Example: `npx shadcn@latest add @kokonutui/slide-to-confirm`.
- **[Bklit UI](https://github.com/bklit/bklit-ui)** — Open-source charts and utility UI components (shadcn registry) with interactive Studio. Site: [ui.bklit.com](https://ui.bklit.com) / [bklit.com](https://bklit.com). Example: `npx shadcn@latest add @bklit/line-chart`.
- **[React Bits](https://github.com/DavidHDev/react-bits)** — Large open-source library of animated, interactive React/Next.js components (built for humans and AI agents). Site: [reactbits.dev](https://reactbits.dev). Example: `npx shadcn@latest add @react-bits/SplitText-TS-TW`.
- **[VengeanceUI](https://github.com/Ashutoshx7/VengenceUI)** — Animated copy-paste React/Next.js components for landing pages (Tailwind + Framer Motion). Site: [vengenceui.com](https://www.vengenceui.com/).
- **[Animate UI](https://github.com/imskyleen/animate-ui)** — Fully animated open-source component distribution (React, TypeScript, Tailwind, Motion, shadcn CLI) for Radix/Base UI/React Aria. Site: [animate-ui.com](https://animate-ui.com). Example: `npx @animate-ui/cli@latest animate all`.
- **[Uiverse Galaxy](https://github.com/uiverse-io/galaxy)** — Large community open-source UI library (CSS or Tailwind); browse and copy free elements. Site: [uiverse.io](https://uiverse.io).
- **[ForgeUI](https://github.com/AmanShakya0018/forgeui)** — Animation-first React component library (shadcn/ui + Framer Motion) for interactive UI. Site: [forgeui.in](https://forgeui.in).
- **[affectUI](https://www.affectui.com)** — React 19 component library for AI products (agent runs, tool calls, traces, handoffs, approvals, chat) plus general inputs, menus, charts and motion. Each item is one self-contained `.tsx` file (no Tailwind or animation library); 75 free items, some Pro. MCP server and `llms.txt` for Claude Code, Cursor and Codex. Repo: [flohoeller/affectui](https://github.com/flohoeller/affectui). Example: `npx shadcn@latest add https://www.affectui.com/r/reaction-bar.json`.

## Animation & motion libraries
General animation and graphics libraries for the web and programmatic video, useful when coding agents build animated frontends, motion graphics, or video.

### Animation engines
- **[Anime.js](https://animejs.com/)** — JavaScript animation engine ([juliangarnier/anime](https://github.com/juliangarnier/anime)). Lightweight API for timeline, stagger, SVG, and CSS-driven motion in the browser.
- **[Motion](https://motion.dev/)** — Production animation library for React, JavaScript, and Vue (formerly Framer Motion): layout, scroll, gestures, springs, 3D. Free and open source; agent-friendly docs/examples via Motion AI. Install: `npm install motion` (optional: `npx motion-ai`).

### Canvas & 2D graphics
- **[Konva](https://konvajs.org/)** — HTML5 Canvas 2D framework for interactive graphics: scene graph with per-shape events, drag and drop, transforms, animations, and export. Used for design editors, whiteboards, and diagrams; React, Vue, Svelte, and Angular bindings. Repo: [konvajs/konva](https://github.com/konvajs/konva). Install: `npm install konva`.
- **[Two.js](https://two.js.org/)** — Renderer-agnostic 2D drawing API: the same code renders to WebGL, Canvas 2D, or SVG. Repo: [jonobr1/two.js](https://github.com/jonobr1/two.js). Install: `npm install two.js`.

### 3D
- **[LUME](https://lume.io)** — Toolkit of HTML custom elements (`<lume-scene>`, `<lume-box>`, …) for rich, interactive 2D and 3D experiences powered by CSS3D, WebGL, or both. Repo: [lume/lume](https://github.com/lume/lume). Install: `npm install lume`.

### Tweening
- **[Shifty](https://jeremyckahn.github.io/shifty/doc/)** — Lightweight, fast tweening engine for TypeScript, meant to be wrapped by higher-level tools: playback control, lifecycle hooks, and Promise/`async` support. Repo: [jeremyckahn/shifty](https://github.com/jeremyckahn/shifty). Install: `npm install shifty`.
- **[Ola](https://github.com/franciscop/ola)** — Smooth animation library that interpolates numbers, objects, or arrays of numbers in real time toward changing targets (good for following the pointer or live data). Install: `npm install ola`.

### Video & programmatic animation
- **[Motion Canvas](https://motion-canvas.io/)** — TypeScript library that programs animations with generators, plus an editor with real-time preview. Built for informative vector animations synced to voice-overs. Repo: [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas). Create a project: `npm init @motion-canvas@latest`.
- **[Manim Community](https://www.manim.community/)** — Community-maintained Python engine for programmatic explanatory math animations, as in 3Blue1Brown videos. Repo: [ManimCommunity/manim](https://github.com/ManimCommunity/manim). Install: `pip install manim` (needs extra system dependencies; see docs).
- **[Remotion Agent Skills](https://www.remotion.dev/docs/agents/skills)** — Official Agent Skills from Remotion with best practices for building videos in React: project creation, markup, Studio, rendering, maps, captions, upgrades, and docs lookup. For Claude Code, Codex, OpenCode, and other agents. Repo: [remotion-dev/skills](https://github.com/remotion-dev/skills). Install: `npx remotion skills add` (or `npx skills add remotion-dev/skills` if Remotion isn't installed).
- **[HyperFrames](https://hyperframes.studio)** — HeyGen's open-source AI video editor: describe a video, edit your own footage, or remake a video you love with Claude Code, Codex, other coding agents, or the free Studio app (browser or desktop). Underneath, an HTML/CSS/JS framework that renders deterministic MP4s with headless Chrome and FFmpeg, with no React required. Agent skills teach the production loop (plan, write HTML, animate, preview, render). Repo: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes). Skills: `npx skills add heygen-com/hyperframes` (pick Core Skills). CLI: `npx hyperframes init my-video`, `npx hyperframes preview`, `npx hyperframes render` (needs Node.js 22.19+ and FFmpeg).

### Animation assets
- **[Lottie Web](https://lottie.airbnb.tech/)** — Airbnb's player that renders Adobe After Effects animations exported as JSON (Bodymovin) natively on the web, with SVG, canvas, and HTML renderers. Repo: [airbnb/lottie-web](https://github.com/airbnb/lottie-web). Install: `npm install lottie-web`.
- **[gifenc](https://github.com/mattdesl/gifenc)** — Fast, lightweight pure-JavaScript GIF encoder for browser and Node.js, with built-in color quantization and palette mapping; best for flat vector-style graphics. Install: `npm install gifenc`.
