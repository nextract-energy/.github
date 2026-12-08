<!--
Title: <emoji> <ticket key> <summary>, for example "🟠 DEV-1234 Add a login form".
Pick the emoji of the highest importance. It sets the version bump on merge.

- 🟢 only config / CI changes
- 🟡 structural, no logic changes
- 🟠 business logic changed
- 🔴 auth/permissions/security-critical/urgent fix

Start the branch name with the ticket key too, for example "DEV-1234-login-form".


## Verification


Show evidence, so a reviewer can judge the change without reading the code. A claim without evidence counts as not verified.
List the tests you ran and what you checked by hand, each with its result.
If the change affects runtime behavior across services or what Coloplan shows, check it in the local stack (data-butler `local-stack/`) and name the scenario.
Embed screenshots of what a user sees, before and after for a fix. Drag them into this description, or pass them to `gh pr create` or `gh pr edit` with `--attach` (gh 2.99 or newer).
Paste log and query output as text.
If you did not use the local stack, say why, for example "docs only" or "Docker not available".
Never paste keys, tokens, or saved browser state.


## Deployment


Fill this in when this PR needs another open PR to go live. One line per PR, in exactly this form:

Deploy after: <repo>#<number>
Deploy with: <repo>#<number>

"after": the other PR goes live first. "with": both go live together.
Name the PR as <repo>#<number>, as #<number> in the same repo, or by its URL.
A PR based on another PR's branch needs no line. Leave the section empty when nothing applies.
-->
