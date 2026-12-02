# Halloween Couple Photo Skill

An Skill that turns your selfie into a personalized **Halloween couple image** — with an AI boyfriend or girlfriend — based on your answers to four playful quiz questions.

Built as a single, self-contained `SKILL.md`. No separate image files, JSON data files, or runtime dependencies: everything the agent needs is embedded in the file.

## How It Works

1. **Upload a selfie** (or use an established portrait).
2. **Answer 4 questions** in a popup or chat quiz:
   - What kind of person are you most attracted to?
   - What does your perfect evening look like?
   - What kind of chemistry makes your heart race?
   - Which kind of picture feels most like you?
3. The skill maps your answers to **embedded per-image visual references** — 66 records covering 64 distinct reference images, each with a structured layer-by-layer analysis (subject, hair, costume/materials, composition, lighting/color/medium, typography, measured palette, geometry).
4. The agent compiles a **fixed master prompt** from the matched references and calls an available image generation/editing tool.
5. You get a finished **3:4 vertical** couple image in your chosen medium: photography, vintage print cover, or retro game visuals.

## Examples

| AI Boyfriend | AI Girlfriend |
|---|---|
| ![boy](examples/boy.jpg) | ![girl](examples/girl.jpg) |

## Design Highlights

- **Component-level separation**: identity input, character design, environment, interaction, and visual style are treated as independent layers, each with its own transfer rules (`keep` / `optional` / `discard_with_reason`).
- **Style authority is explicit**: Q4 controls the entire image medium; other components never override it.
- **Versioned references**: duplicate records keep original IDs without extra selection weight.
- **Evidence-bounded**: unknown details (camera metadata, exact fonts, hidden layers) are declared as unknown rather than invented.
- **Built-in repair flow**: when output colors or textures deviate, the skill locates the specific layer to fix instead of regenerating everything.

## Installation

Drop `SKILL.md` into any Agent that supports skills:

| Platform | How |
|---|---|
| Claude Code / Cursor | Copy to `.claude/skills/halloween-couple-photo/SKILL.md` or the platform's skills directory |
| Other Agentskills-compatible hosts | Place the file at `halloween-couple-photo/SKILL.md` |

Note: the skill prefers `request_user_input_async` for quiz popups when available; on hosts without that tool it falls back to a concise numbered quiz in chat.

## Usage

```
/halloween-couple-photo
```

Then follow the quiz. Optionally add requests such as "draw again" to re-roll a reference version, or describe a color/texture deviation to trigger a targeted repair.

## Repository Structure

```
halloween-couple-photo/
├── SKILL.md   # the complete skill (instructions + all embedded reference data)
├── README.md  # this file
└── LICENSE    # MIT recommended for personal/portfolio use
```

## Disclaimer

The embedded references describe visual characteristics of inspiration images, including some well-known characters. Personal and portfolio use is fine; commercial use may require clearing rights for those character designs.

## License

MIT. 
