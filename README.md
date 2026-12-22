# UX Case Study & Presentation Skills

Two reusable AI agent skills for turning raw product design folders into scannable UX portfolio case studies and keynote-grade presentation decks.

<img width="2688" height="1512" alt="csestudyskills" src="https://github.com/user-attachments/assets/60e36812-24a9-4b4c-852d-3e6456358155" />


## Included Skills

| Skill | Path | Purpose |
| :--- | :--- | :--- |
| **`ux-case-study`** | `skills/ux-case-study/SKILL.md` | Audits raw project files and screenshots, writes tight 400 to 550 word portfolio case studies (Problem -> Process & Iterations -> Impact), plans custom thumbnails and impact graphics, and produces section image maps. |
| **`presentation-craft`** | `skills/presentation-craft/SKILL.md` | Structures slide decks as visual anchors for live talks using takeaway headlines, the 6x6 text limit, generous open space, one hero visual per slide, and presenter speaker notes. |

## Install

### Option 1: Install via `npx skills` (Recommended)

```bash
npx skills add elroychibex/ux-case-study-skills
```

### Option 2: Manual Install (Antigravity / Claude Code / Cursor / Codex)

Clone the repository and copy the skill folders into your global or project skills directory:

```bash
git clone https://github.com/elroychibex/ux-case-study-skills.git

# Global install for Antigravity
cp -r ux-case-study-skills/skills/* ~/.gemini/config/skills/

# Or project-level install
mkdir -p .agents/skills
cp -r ux-case-study-skills/skills/* .agents/skills/
```

## Quick Usage

1. **Write or tighten a UX case study:** Point your agent to a folder containing project screenshots, PRDs, and research notes, then ask:
   > "Use `ux-case-study` to audit this folder and write a 500-word portfolio case study focused on the problem, iterations, and impact."

2. **Expand into a live slide deck:** After finishing the written case study, ask:
   > "Use `presentation-craft` to turn this case study into a visual-anchor presentation deck with takeaway headlines and speaker notes."

## License

MIT
