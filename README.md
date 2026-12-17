# Gemini Skills

Verified, drop-in custom skills for Google Gemini Apps. Each subfolder contains a standalone `SKILL.md` package formatted for native import via **Customize → Skills → Create → Upload**.

## Available Skills

| Skill | Version | Purpose |
|---|---|---|
| [`notebook-distill`](./notebook-distill/SKILL.md) | `v2.1.0` | Manages active Gemini Notebook sessions (Turn-1 Open Next Steps rollup + 25-point context fuel gauge) and distills active or standalone chats into retrieval-optimized, versioned canonical `.md` files. |

## Install Into Gemini Apps

1. Download or zip the specific skill folder (e.g., `notebook-distill/`, with `SKILL.md` at the folder root).
2. In Gemini Apps, open **Customize → Skills → Create → Upload**.
3. Upload the folder or `.zip` archive and save.
4. Invoke with `@notebook-distill` inside any Gemini Notebook or standalone chat.

## Versioning & Design Rules

* Every skill here is empirically tested before tagging a release.
* Skills enforce fail-loud tool handling, strict write gates, and zero hidden assumptions—no personal formatting wrappers or private workflow rules are bundled.

## License

Released under the [MIT License](./LICENSE).
