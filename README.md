# Skills

Reusable skills for Muse — generic, shareable, no personal data.
Skills reutilizables para Muse — genéricas, para compartir, sin datos personales.

## How this repo is organized / Cómo está organizado

Each skill lives in its own folder, with one `SKILL.md` file inside:

```text
Skills/
├── README.md
├── business-automation-kit/
│   └── SKILL.md
└── _template/
    └── SKILL.md
```

- Folder name = skill name, lowercase, words joined with `-`.
- `SKILL.md` = the whole skill, written so anyone can open it and use it with Muse.
- `_template/` = the starting point for a new skill. Copy the folder, rename it, fill it in.
- Nothing in this repo contains personal data, private contacts, prices of a real business, or credentials.

## Skills / Habilidades

| Skill | What it does / Qué hace |
|---|---|
| [business-automation-kit](business-automation-kit/SKILL.md) | Bilingual (EN/ES) automation for any small business: discovery, calls, appointments, email and text follow-up, a landing page with a chatbot, Stripe payments, and messaging APIs. Open source first; paid only where a real phone number is required. Always publishes on Cloudflare. |

## Adding a new skill / Agregar una habilidad nueva

1. Copy `_template/` to a new folder named after the skill.
2. Write the skill in `SKILL.md`: what it asks first, what it does, and what it never invents.
3. Add one row to the table above.
4. Keep it generic — no names, no personal data, no real business details.
