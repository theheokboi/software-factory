---
name: create-new-project
description: "Use when a user requests to create a new project"
---

## About

Set up a Multica project to track the work and a GitHub repository to hold the code and development workflows. Publish the same project description in both places.

## Set up the project

1. Confirm the project name and use it in the template and both destinations unless the user specifies different names. Use the Software Factory Multica workspace by default and honor an explicitly requested workspace.
2. Reuse the GitHub repository the user provides or create one with the confirmed owner, name, and visibility. Record its URL and default branch. Prefer the Codex GitHub plugin for routine repository work and use authenticated `gh` on Mila for shell commands.
3. Reuse the Multica project the user provides or create one with the intended name. For a new project, set **Start date** to the local calendar day of creation using `project create --start-date YYYY-MM-DD`. Set **Priority** to **Medium** unless the user requests another value. Use the project's Priority control when the installed CLI has no project priority write option. Keep the saved start date and priority of a reused project unless the user requests a change.
4. Link the GitHub repository as a Multica project resource. Pass `--repo <url>` when creating the project, or use `project resource list` and add the repository only when the link is missing. Record the project's full URL and UUID.
5. Read any existing Multica Overview and default-branch root README before editing. Fill in the template once in a working Markdown file using confirmed details and the two URLs. Carry forward relevant content from both destinations, resolve conflicting edits before publishing, and check that the shared text is appropriate for the repository's audience.
6. Recheck both saved bodies before writing to a reused destination. If either changed since you read it, incorporate the changes and review the shared file again. For each destination that needs an update, publish the completed file directly to the Multica Overview and to `README.md` at the repository root. Use the repository's normal contribution workflow. If a PR is required, verify the default branch after merge. If one write fails or is pending, report which destination still needs publication and recheck both before retrying.

The Multica Overview body is the project's `description`. To send the working Markdown file as-is through the CLI, including its final newline, set `PROJECT_ID` to the UUID and `PROJECT_MARKDOWN` to the file path:

```sh
overview_body=$(cat "$PROJECT_MARKDOWN" && printf '.') &&
  "$MULTICA_CLI_PATH" project update "$PROJECT_ID" --description "${overview_body%.}"
```

Use the authenticated `multica` executable if `MULTICA_CLI_PATH` is unset. Copy the same file to the GitHub checkout as `README.md`, then commit and publish it.

### Verify setup on Mila

Set `PROJECT_ID` to the Multica project UUID, `PROJECT_MARKDOWN` to the completed template file, and `REPO` to `OWNER/REPO`. In a scratch directory, run with the target Multica workspace selected and authenticated GitHub CLI access:

```sh
"$MULTICA_CLI_PATH" project get "$PROJECT_ID" --output json > project.json &&
  jq '{created_at, start_date, priority}' project.json &&
  jq -je '.description | strings' project.json > overview.md &&
  "$MULTICA_CLI_PATH" project resource list "$PROJECT_ID" --output json &&
  gh api "repos/$REPO/contents/README.md" \
    -H 'Accept: application/vnd.github.raw+json' > github-readme.md &&
  diff -u overview.md github-readme.md &&
  diff -u "$PROJECT_MARKDOWN" overview.md
```

The GitHub read defaults to the repository's default branch. Confirm that both diffs are empty and the attached resource points to the intended repository. Check that the saved start date matches the local creation day and the saved priority matches the default or explicit request for a new project. For a reused project, check the saved fields against the values agreed for reuse.

## Project README Template

```markdown
# <Project name>

## About

## Scope

## Architecture and ownership

## Factory references

### Multica

- [Project page](https://multica.ai/<workspace>/projects/<UUID>)

### GitHub

- [Repository](https://github.com/<owner>/<repo>)
- [Actions](https://github.com/<owner>/<repo>/actions)
```
