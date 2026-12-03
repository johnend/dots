# Provider APIs, HTTP diagnostics and large reviews

Read when working with provider APIs, HTTP diagnostics or large PR reviews. Tool-specific lessons live in their own modules (GitHub, Datadog, Atlassian). Tool permissions remain in the global instructions.

- Verify public API documentation before treating frontend endpoints as supported provider interfaces.
- Large PR reviews: use the 1M-context model or delegate to subagents.
- Match application headers in HTTP diagnostics; default tool headers can change responses.
- Verify provider HTTP responses before treating web-reader failures as unavailable documentation.
- Don't assume a provider's REST API is available to the team; confirm which interface they actually use (often only CI file sync) before recommending API-based fixes.
- When provider docs are silent on how a file format round-trips, look for real sync output (bot PRs, pulled files) in repos that already use it. Example: Lokalise imports only the single `#` line directly above a `.properties` key as its description and drops every other comment on export.
