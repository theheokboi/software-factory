---
name: create-new-project
description: "Use when a user requests to create a new project"
---

## About

Use this draft when adding a project to the factory. The Obsidian note explains what the project owns, Multica tracks the work, and GitHub holds the code, Github actions, and CI/CD workflows that define the development process. 

## Setting up the new project 

- [ ] **Prompt the user** for the project name (`PROJECT_NAME`). This project name stays consistent across Obsidian, Multica, and Github 
- [ ] **Set up the GitHub repository.** Reuse the URL if the user provides one. Otherwise, use the authenticated `gh` CLI on Mila to create `OWNER/PROJECT_NAME` with the intended visibility. Record the ==🟣repo URL==.
	- Prefer the Codex GitHub plugin for routine work in the repository, such as searching issues, reviewing changes, and opening pull requests. Use `gh` on Mila for repeatable scripts and operations the plugin does not expose.
- [ ] **Create a new Multica project** named `PROJECT_NAME` unless the user provides an alternative name or points to an existing Multica project. The default Multica workspace is `Software Factory` unless the user specifies otherwise. 
	- [ ] Attach the Github repo to the Multica project landing page (via **Overview → Resources → Add → GitHub repository**)
	- [ ] Keep note of the ==🟣project URL== and ==🟣project UUID== after `/projects/` 
- [ ] **Create a new Obsidian folder** named `PROJECT_NAME` under the default vault `Obsidian` unless the user provides an alternative folder name or existing folder. 
	- [ ] **Create a new Obsidian note** named `README` under the folder. 
	- [ ] **Copy the** [[#Project README Template|Markdown block below]] into the readme and replace the prompts with confirmed details. 
- [ ] **Connect the note to Multica**. 
	- [ ] On *Mila*, open `~/.config/obsidian-multica/config.json`  and add an object to the `projects` array following the format `{"folder": "PROJECT_NAME", "project_id": "<Multica project UUID>"}`
	- [ ] Set `folder` to the vault-relative folder that directly contains the note.

## Project README Template

Edit the template in Obsidian. Once the watcher is configured, Multica receives the full visible note body as context for project issues. Obsidian properties and hidden comments stay in the vault.

```markdown
---
type: project
multica_project_id: <UUID from the Multica project URL>
---

# <Project name>

## About

## Scope

## Architecture and ownership

## Factory references

### Obsidian

- **File on Mila**: `<absolute path to this Markdown file>`

### Multica

- **Project page**: `https://multica.ai/<workspace>/projects/<UUID>`

### GitHub

- **Repo**: `https://github.com/<owner>/<repo>`
- **Actions**: `https://github.com/<owner>/<repo>/actions`
```




## Dry run

Use this to preview the setup before creating or linking project resources.

- [ ] **Check the destinations.** Look up the proposed GitHub owner and repo slug, the Multica workspace and project, and the vault-relative Obsidian folder and note. Record which resources would be created or reused. Flag name conflicts and any unconfirmed visibility settings.
- [ ] **Draft the sync mapping.** Record the note folder and Multica project UUID. Use the same UUID for the note's `multica_project_id` and the config's `project_id`. Include `workspace_id` in the config for a project outside the default workspace. Mark the project UUID as pending if the project hasn't been created.
- [ ] **Check what would publish.** Preview the full note body. If reusing an existing Multica project, compare it with the current **Overview** description and identify text to carry over into Obsidian before the first sync.
- [ ] **Report the result.** List what would be created, reused, or updated, together with any unresolved decisions or failed checks.

### Preview the watcher output on Mila

For a registered note, run:

```sh
/usr/bin/python3 "$HOME/Library/Application Support/Calypso Brief Sync/sync_brief.py" --preview
```

The preview finds the note by its project ID and prints the Markdown that would be sent to Multica. It leaves the Obsidian note and Multica Overview untouched. For a prepared note with a proposed mapping, pass `--config /absolute/path/to/draft-config.json` with the preview flag to use a separate copy of the config. The folder must exist and contain exactly one note with the matching project ID.
