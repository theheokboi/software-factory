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
	- For a new project, set **Start date** to the calendar date on which you create it. With the Multica CLI, pass `--start-date YYYY-MM-DD` on `project create`, using the date at creation time.
	- Set **Priority** to **Medium**, or use the priority explicitly requested by the user. Use the project's Priority control in Multica if the installed CLI does not support writing project priority. Keep a reused project's start date and priority unless the user requests a change.
	- [ ] Attach the Github repo to the Multica project landing page (via **Overview → Resources → Add → GitHub repository**)
	- [ ] Keep note of the ==🟣project URL== and ==🟣project UUID== after `/projects/` 
- [ ] **Create a new Obsidian folder** named `PROJECT_NAME` under the default vault `Obsidian` unless the user provides an alternative folder name or existing folder. 
	- [ ] **Create a new Obsidian note** named `README` under the folder. 
	- [ ] **Copy the** [[#Project README Template|Markdown block below]] into the readme and replace the prompts with confirmed details. 
- [ ] **Preview the final note body before connecting it to Multica.** Compare the visible Markdown with the current GitHub root README and Multica Overview. Carry over content from either destination that needs to be preserved, and resolve any conflicting edits before publishing. If the note is already watched, keep draft edits outside the watched folder until they are ready to publish. Check that the shared text is appropriate for the repository's visibility. Recheck reused destinations for intervening edits before saving the note or registering the mapping.
- [ ] **Connect the note to Multica**.
	- [ ] On *Mila*, open `~/.config/obsidian-multica/config.json` and add the project mapping if it is missing. Use `{"folder": "PROJECT_NAME", "project_id": "<Multica project UUID>"}` and include `workspace_id` for a project outside the default workspace.
	- [ ] Set `folder` to the vault-relative folder that directly contains the note.
- [ ] **Publish the same rendered Markdown to the GitHub repository root as `README.md`.** Recheck reused destinations before writing. Generate the README from the watcher preview of the note at its final location, and let the watcher publish that same body to Multica. If the README needs a PR under the repository's workflow, verify the default branch after it merges.
- [ ] **Verify the saved dates, priority, and published Markdown** before reporting setup complete.

## Project README Template

Edit the template in Obsidian. Use the watcher's rendered body for both the GitHub README and the Multica Overview. The watcher removes YAML frontmatter and hidden `%% … %%` comments and applies its existing Markdown rendering rules.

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

- [ ] **Check the destinations.** Look up the proposed GitHub owner and repo slug, the Multica workspace and project, and the vault-relative Obsidian folder and note. Record which resources would be created or reused. For a new project, show the planned start date as the day of creation and the planned priority as Medium or the requested value. Flag name conflicts and any unconfirmed visibility settings.
- [ ] **Draft the sync mapping.** Record the note folder and Multica project UUID. Use the same UUID for the note's `multica_project_id` and the config's `project_id`. Include `workspace_id` in the config for a project outside the default workspace. Mark the project UUID as pending if the project hasn't been created.
- [ ] **Check what would publish.** Show the proposed visible Markdown and compare it separately with the GitHub root README on the default branch and the Multica **Overview** description. Record missing destinations, matching content, and text to carry over from either destination. Resolve conflicts before publishing. If the project UUID is pending, mark the draft as provisional and rerun the comparison with the actual UUID before publishing.
- [ ] **Report the result.** List what would be created, reused, or updated, together with any unresolved decisions or failed checks.

### Preview the watcher output on Mila

Use a separate copy of the watcher config whose `projects` array contains only the mapping for this project. The folder must exist and contain exactly one note with the matching project ID. Set `PREVIEW_CONFIG` to that config's path, then run:

```sh
/usr/bin/python3 "$HOME/Library/Application Support/Calypso Brief Sync/sync_brief.py" \
  --config "$PREVIEW_CONFIG" --preview > project-readme.preview.md
```

Use the output only if the preview exits successfully. The preview leaves the Obsidian note, Multica Overview, and GitHub README untouched.

### Verify setup on Mila

Set `PROJECT_ID` to the Multica project UUID and `REPO` to `OWNER/REPO`. Run in a scratch directory with the target Multica workspace selected and the authenticated GitHub CLI:

```sh
"$MULTICA_CLI_PATH" project get "$PROJECT_ID" --output json > project.json
jq '{created_at, start_date, priority}' project.json
jq -r '.description // ""' project.json > overview.md
gh api "repos/$REPO/contents/README.md" \
  -H 'Accept: application/vnd.github.raw+json' > github-readme.md
diff -u overview.md github-readme.md
```

Use the authenticated `multica` executable if `MULTICA_CLI_PATH` is unset. Check that each read succeeds. For new projects, confirm that the saved start date is the creation day and the saved priority matches the planned value. The comparison adds one final newline to the Overview, matching the newline written by the watcher preview for the README. Confirm the diff is empty and the published body matches the reviewed preview.
