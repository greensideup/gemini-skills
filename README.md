# Gemini Skills

Verified, drop-in custom skills for **Google Gemini Apps**, structured under the open [Agent Skills Specification](https://agentskills.io/specification) (`skills/<skill-name>/SKILL.md`).

> **Compatibility:** Skills in this repository are built and tested for **Google Gemini Apps (web)** unless marked otherwise in the table below. Each skill declares its exact runtime prerequisites in its `SKILL.md` `compatibility` frontmatter field.

## Available Skills

| Skill | Version | Target Runtime | Purpose |
|---|---|---|---|
| [`notebook-distill`](./skills/notebook-distill/SKILL.md) | `v2.1.0` | Gemini Apps (Web) + Gemini Notebooks | Manages active Gemini Notebook sessions (Turn-1 Open Next Steps rollup + 25-point context fuel gauge) and distills active or standalone chats into retrieval-optimized, versioned canonical `.md` files. |

## Install Into Gemini Apps

Gemini Apps accepts a single `SKILL.md` file, an unzipped skill folder, or a `.zip` archive with `SKILL.md` at the archive root (allowed internal file types: `PDF`, `CSV`, `PY`, `TXT`, `MD`; up to 100 files / 100 MB).

### Option A: Single-file upload (fastest for `notebook-distill`)
1. Open the skill's `SKILL.md` file on GitHub (e.g., [`skills/notebook-distill/SKILL.md`](./skills/notebook-distill/SKILL.md)) and click **Download raw file**.
2. In Gemini Apps, open **Customize → Skills → Create → Upload**.
3. Drag or select the downloaded `SKILL.md` file, click **Continue**, and save.
4. Invoke with `@notebook-distill` inside any Gemini Notebook or standalone chat.

### Option B: Pre-packaged Release `.zip` (1-download, 1-upload)
1. Go to [**Releases**](https://github.com/greensideup/gemini-skills/releases) and download `<skill-name>-vX.Y.Z.zip` (built automatically with `SKILL.md` at the archive root).
2. In Gemini Apps, open **Customize → Skills → Create → Upload**.
3. Upload the `.zip` archive directly, click **Continue**, and save.

### Option C: Unzipped folder upload (from full repository download)
1. Click **Code → Download ZIP** on this repository and **unzip** it locally. *(Do not upload GitHub's repo-wide ZIP directly—it nests files under an outer `gemini-skills-main/` folder.)*
2. In Gemini Apps, open **Customize → Skills → Create → Upload**.
3. Select the specific inner skill subfolder (e.g., `gemini-skills-main/skills/notebook-distill/`, with `SKILL.md` at its root), click **Continue**, and save.

### CLI Discovery Note
Because skills follow the standard `skills/<skill-name>/SKILL.md` layout, CLI installers (`gemini skills install https://github.com/greensideup/gemini-skills.git --path skills/<skill-name>` and `npx skills add greensideup/gemini-skills`) can discover them automatically—check each skill's **Target Runtime** column before installing into a coding CLI.

## Versioning & Design Rules

* Every skill here is empirically verified end-to-end before tagging a release.
* Skills enforce fail-loud tool handling, strict write gates, and zero hidden assumptions—no personal formatting wrappers or private workflow rules are bundled.

## License

Released under the [MIT License](./LICENSE).
