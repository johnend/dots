# Jira and Confluence (twg)

Read before using `twg` for Jira or Confluence. Formatting and permission rules stay in the global `AGENTS.md`.

- Issue types vary by Jira project. List the project's types before choosing one; some teams use `Task` plus a label instead of a dedicated type.
- Custom fields such as Team are set by field ID (`customfield_NNNNN`), not display name. Look the ID up before writing.
- `twg jira workitem link workitem --id A --target-id B --link-type-id Blocks` means A blocks B.
- `--description-format markdown` converts headings, lists and links to ADF cleanly.
- To cross-link new tickets, create them first, then update their descriptions with the real keys.
- Confluence Cloud deep links: a heading's anchor is its text with spaces as hyphens (`#Key-findings`), generated at render so absent from storage HTML; anchor macros link by their name (`#E07`). Check anchor macros exist in the `--format html` body before linking.
- `--format md` for Confluence can't create panels or expands (a markdown read shows them as `> [!INFO]` / `> [!EXPAND] Title`, but `twg confluence content body-formats md` sends panels to HTML and doesn't list either as supported on write). Author such pages with `--format html`: `<div data-type="panel-info">` and `<details><summary>`. Panels can't hold tables, expands or blockquotes. When drafting in Obsidian first, use `> [!info]` and collapsible `> [!expand]- Title` callouts so the mapping is one-to-one; convert each callout's inner markdown with `pandoc -f gfm -t html` and wrap it. A bare `<a href="#Heading-text">` is stored but renders unclickable in live docs, even though the format guide suggests it; publish first, then link with the full page URL plus `#Heading-text` (Confluence then adds self-link `anchorName` metadata). Expands have no anchor, so don't link to one.
- A page's title emoji can only be set on `content create --title-emoji`; `update` has no emoji flag and `get` doesn't return it. Ask for the emoji before creating. A WIP flag is the status badge: `content list-available-statuses <id>`, then `content status set <id> --state-id <id> -y`.
- `twg confluence content update` in agent mode refuses to write without `--yes`. Add it only after the user has approved that exact edit. `content comments list` takes `--id`, not a positional ID.
- Before attributing a page comment to a team or person, compare its `authorAccountId` with comments whose author is known. Different accounts on one page can belong to different teams.
- For Confluence restructures, edit the `--format html` body with a script that targets elements by `data-local-id` and asserts each match is unique. To move commented text, move its `<span class="annotation" data-annotation-id=...>` intact; the inline comment stays attached. Compare annotation IDs before and after publishing.
- When annotating questions put to another team, mark an item "answered" only when someone from that team confirmed it. Evidence you found yourself, such as logs, is an assumption until they do.
