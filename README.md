# AISlop-killer

A strict, opinionated UI/UX & Frontend Engineering ruleset (`ai.md`) designed to prevent AI coding assistants from generating generic "AI Slop" interfaces.

## Core Philosophy
- **Tinted Neutrals Only:** Zero harsh `#FFFFFF` or `#000000`. Uses soft off-whites, low-contrast grays, and off-blacks with subtle cool or warm undertones.
- **Single-Accent Discipline:** Monochromatic foundation with strictly one purposeful accent color for primary actions and focus states.
- **Architectural Restraint:** No excessive pill-shaped borders, muddy drop shadows, neon glows, or rainbow gradients.
- **Tactile & Interactive:** Subtle, `prefers-reduced-motion`-safe interactive backgrounds and crisp `150ms` micro-interactions.

## Quick Usage

### 1. Reference in AI Chat
Copy `ai.md` into your project root and tag it in your prompt:
> `@ai.md Build a SaaS analytics dashboard using the Dark Tactile theme and a single emerald accent (#059669).`

### 2. Symlink as Default Agent Rules
Link directly from your local clone so any updates to `ai.md` apply everywhere:
```bash
# Claude Code
ln -s /path/to/AISlop-killer/ai.md CLAUDE.md

# Cursor
ln -s /path/to/AISlop-killer/ai.md .cursorrules
```
* **Token-First Styling:** If `tokens.css` is present in the project, strictly use its semantic tokens (`--bg-canvas`, `--bg-surface`, `--border-subtle`, `--text-primary`, `--accent` or Tailwind classes `bg-canvas`, `bg-surface`, `border-subtle`, `text-primary`, `bg-accent`) instead of hardcoding raw hex values.
> **SYSTEM DIRECTIVE:** Treat every rule in this document as a hard design constraint. Before writing any UI code, internally verify that no pure `#FFFFFF`/`#000000`, heavy drop shadows, excessive border-radius, or multiple accent colors are used.
