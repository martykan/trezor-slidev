# Trezor Slidev Skill

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) for creating Slidev presentations with Trezor's branding, design system, and assets.

## What's Included

- **SKILL.md** — Design system (colors, typography, spacing), project setup instructions, slide conventions
- **references/layouts.md** — 11 copy-pasteable HTML+CSS slide layout templates (cover, chat bubbles, icon grids, architecture diagrams, etc.)
- **references/assets.md** — Complete catalog of bundled brand assets with path conventions
- **assets/** — All Trezor brand assets: logos, device renders, 2,400+ icons (Phosphor set), 155+ illustrations, hand-drawn decorations

## Installation

Clone the repo and symlink it into your Claude Code skills directory:

```bash
git clone https://github.com/martykan/trezor-slidev.git
ln -sf "$(pwd)/trezor-slidev/trezor-slidev/skills/trezor-slidev" ~/.claude/skills/trezor-slidev
```

## Usage

Once installed, the skill activates automatically when you ask Claude Code to create or modify a Trezor presentation. For example:

- "Create a new presentation about Trezor Safe 7"
- "Add a slide comparing hardware wallets vs software wallets"
- "Set up a new Slidev project with Trezor branding"

Claude will use the bundled design system, copy assets into your project, and generate slides following Trezor's visual identity.

## Design System

| Token | Value | Usage |
|-------|-------|-------|
| Accent green | `#60e198` | Highlights, links, badges, CTAs |
| Background | `#062d16` | Slide background |
| Card bg | `#1a1a1a` | Cards, panels |
| Font | Inter | Weights 400–900 |

Dark theme with white text, green accents, 12px border-radius cards, and uppercase bold headings.

## Slide Layouts

The skill includes templates for:

1. **Cover** — Hero with logo, title, and illustration
2. **Chat Bubbles** — Conversational user/agent messages
3. **Code Block + Bullets** — Config file display with callout
4. **Icon Grid** — 2x2 cards with icons and descriptions
5. **Two-Column** — Text left, image right
6. **Pros/Cons** — Checkmark/X list with callout
7. **Comparison** — Today vs Tomorrow side-by-side
8. **Spectrum** — Gradient bar with labeled endpoints
9. **Architecture Diagram** — Connected node flow
10. **Vertical Stack** — Layered badges with descriptions
11. **Closing** — CTA with contact info

## Tech Stack

Presentations built with this skill use:

- [Slidev](https://sli.dev/) v52+ — Vue-powered presentation framework
- [Inter](https://rsms.me/inter/) — Typography
- [Shiki](https://shiki.style/) — Syntax highlighting

## License

Brand assets are property of SatoshiLabs. The skill instructions and templates are MIT licensed.
