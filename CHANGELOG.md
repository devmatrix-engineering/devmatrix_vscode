# Changelog

## 0.14.0

- Inside a request, completion and highlighting know `@max_items(N)`: how many rows a received typed list may hold, and `@field_purpose(repeat_key)`: the reference that identifies a retry of the same request.
- Inside `file_operation`, completion knows `type = import` with `import_format = csv`, and inside its flow `$file.name`, `$file.rows_total` and `$file.rows`.
- A build whose spec is still being validated says «Validating the spec…» instead of showing a place in the queue.
- Completion, hovers and highlighting follow the current DMX language.

## 0.13.0

- Inside `security`, completion and highlighting know `token_store NAME { }`, and inside a flow `authority = redeemed_secret(…)`: a public flow, such as accepting an invitation, authorized by a secret that works once.
- Inside `verification`, completion and highlighting know `taken_mail`: the mail a sign-up sends to an address an account already holds.
- Completion, hovers and highlighting follow the current DMX language.

## 0.12.0

- A revision always starts from the sealed version. When a newer build that is not sealed exists, its row says whether it can be sealed and what stops it.
- Inside the role membership entity, completion and highlighting know `@field_purpose(grant_active)` and `@field_purpose(grant_expiry)`: the column that says a role grant is in force and the one that says when it ends.
- Completion, hovers and highlighting follow the current DMX language.

## 0.11.0

- Inside a separation-of-duties rule, completion and highlighting know `record`: the record both duties act on.
- Inside `bootstrap_principal`, completion and highlighting know `set_ref { }`: a unique value for the first administrator, such as a tax id, read from an environment variable at deploy and never written in the spec.
- A finding the validator raises that is not yours to fix shows what kind of finding it is, and findings served as information show as Information in Problems.
- The Applications table shows the grade of the QA run that tested each build, as the web's Grade cell does.

## 0.10.0

- Run QA on DevMatrix from the editor: after a build ends, run its tests (UTS, Load and your app's own test suite) on DevMatrix servers, or on this machine as before. The status bar shows the run, then its grade, and the build output names every test that did not pass and how.
- With no QA session left this week, the editor says when the sessions reset and shows the QA packs your plan can add, priced as on DevMatrix, with a link to Plan & usage. Nothing is bought from the editor.
- A build tested in a QA run shows that run's grade in the Applications table, and «Ready for QA» while it waits for one.
- A build that cannot be QA-run says so before anything is started, and offers to compile it again. No QA session is used.
- A finished QA run shows your app's test suite as a share of what ran, lists the tests that were not run and why, and says why load was not measured when it was not.
- Every application lists its versions under «Versions», the current one first: «v3 · Draft», «v2 · Sealed Nov 18». Open one to see its specs (read-only once sealed), builds, tests and seal, as for the current version; the hover says who started it, when and why.
- «Start a Revision from This Version…» on a sealed version asks why you are starting it and starts it. When the application already has an open revision, the editor says so and offers to open it.
- «Compare with…» on a version picks another version and opens any spec of the two side by side in the diff editor, with each version's result beside it.

## 0.9.5

- Validating a spec opened from DevMatrix works again: the check had been refused on every spec since 1 September, and the editor showed only the compiler's findings.
- A spec file that is not open from DevMatrix is validated when it is a standalone spec. A platform or service file is not, and the editor says why in Problems and in the status bar: open it from DevMatrix.
- When DevMatrix refuses to validate a spec, the spec shows that validation did not run, and DevMatrix's reason, where it used to stay silent.
- Validate all names each spec DevMatrix refused to validate and still checks the others.
- The «Latest build» row opens the application's Overview on DevMatrix (progress, build status, QA score and seal), on the DevMatrix you are signed in to; «Open in DevMatrix» in its menu does the same. Its arrow still opens the findings.

## 0.9.4

- A test run whose application is not the one this build produced says so, and says to download the build again, run its tests and upload again.
- Inside `security`, completion and highlighting know `bootstrap_principal { }` with `role`, `login_ref`, `password_ref` and `set { }`: the application's first administrator, whose login and password are read from environment variables at deploy, never written in the spec.

## 0.9.2

- Every graded test run shows its letter: a score below 80% reads D, where it used to say no grade.
- The Applications table shows when each application was last compiled, in place of when it was created: «Compiling now» while a build runs.
- A failed test on your machine says why in the same sentence the DevMatrix site shows, with the expected and actual status side by side when the status was wrong.
- A check that needs the running application says whether it was not run in this build or has no result in this build.
- A run whose results are being checked again says so, and one that could not be checked says to upload it again.
- Inside `notifications`, completion offers `state_change(...)`: a notification sent when a record enters a state.
- A token domain can say who issues its tokens: completion and highlighting know `issued_by` (`login` or `external`), `for_roles` and `jwks_uri`.
- A file operation can cap how many rows it exports: completion and highlighting know `max_rows`.
- A spec of a sealed application opens read-only. To change it, start a new revision.
- When some of DevMatrix's checks could not finish on your spec, the editor shows one notice that says so, and does not ask you to report it.
- An application with a single spec can declare `platform_roles` at the top of that spec, where completion offers it and highlighting knows it.
- Completion, hovers and highlighting follow the current DMX language.

## 0.9.0

- The Applications table lists your applications, with a search and a summary that filters it. Each row opens the application's own dashboard: its grade, how many services it has built, its declared port, and the spec it compiled compared with the previous build's.
- Seal an application, and publish its seal or a build's attestation from the editor, after a preview and only when you confirm.
- Download a build's code, run its tests on this machine after you confirm, and upload the results to see how DevMatrix judges them.
- VS Code's agent can use the DevMatrix MCP server.
- Compilations update live while they run.
- Completion and hovers match what the compiler accepts.
- The check of whether an application's port is free stays on this machine: it no longer opens the port to your network.

## 0.8.6

- Documentation: data disclosure; VS Code only. The README and the listing description state
  when the extension sends data, what it sends, how it is used and kept, where it goes and who
  receives it. No code changed.

## 0.8.5

- The key you sign in with is now called the DevMatrix Key, in the commands, prompts, messages
  and settings. It is the same key and works the same way: a key stored by an earlier version is
  still used, and nothing has to be signed in again.
- DMX highlighting and completion recognise alert receivers in the observability block, with
  the alert severities each one receives.
- Version 0.8.4 carried only one of these two changes on each store: the alert receivers on the
  Visual Studio Marketplace, the DevMatrix Key on Open VSX. 0.8.5 carries both on both.

## 0.8.3

- The Marketplace listing is named "DevMatrix DMX", because the name "DevMatrix" is already taken
  there. Versions 0.8.1 and 0.8.2 were not published on the Marketplace. The extension id stays
  `Dev-Matrix.devmatrix-dmx`.

## 0.8.2

- The extension id is now `Dev-Matrix.devmatrix-dmx`, because the name `devmatrix` is already
  taken on the Visual Studio Marketplace. The display name is still DevMatrix. Version 0.8.1 was
  not published there, so there is nothing to migrate: install `Dev-Matrix.devmatrix-dmx`.

## 0.8.1

- The Marketplace publisher is `Dev-Matrix`, so the extension id is `Dev-Matrix.devmatrix`; the
  Open VSX namespace is the same. The manifest names DevMatrix Inc. as author.
- The extension no longer lists activation events VS Code derives on its own from the
  language and views it contributes. It still starts when you open a `.dmx` file or the
  DevMatrix view, and when a `devmatrix:` spec is opened.

## 0.8.0

### Connecting to DevMatrix

- Your Workshop key is sent only over `https://`, the local stack included, and only to
  the destination it was checked against: each destination keeps its own key. The key is
  never written into your project or copied to the clipboard.
- **Connect Claude Code** registers the DevMatrix MCP server with browser sign-in. The
  `.mcp.json` it writes holds the server address and nothing else: no key. An existing
  `.mcp.json` that cannot be read is left untouched instead of being replaced.
- The **Select MCP Destination** command is removed. Choose where the extension connects
  with **Set Backend URL**, then run **Connect Claude Code**: it registers that backend's
  MCP server, and Claude Code signs you in through your browser. A
  `~/.config/devmatrix/destination` file left by an earlier version is not deleted;
  nothing reads it any more, so you can remove it.
- **Set Backend URL** lists Production first. Production stays the default; Dev and the
  local stack are used only when you choose them.
- The extension now tells you, once per value, when `devmatrix.apiBaseUrl` or
  `devmatrix.mcpUrl` holds a value it cannot use (for example an old `http://` address),
  with buttons to reset that setting or open Settings. Nothing is changed unless you choose
  to.
- It also tells you when an earlier setup left a DevMatrix MCP entry that sends a key:
  in this workspace's `.mcp.json` it offers to replace the entry, and for entries in Claude
  Code's own configuration it gives you the exact commands to remove them. That file is
  never edited by the extension.

### Working with specs

- Deep validation of a `.dmx` file on disk checks it as the spec type its top-level
  block declares (platform, service, or standalone when it has neither). A file with
  both roots, or with no top-level block, is not sent, and the Problems panel says why.
- A monolith is shown and validated as one unit: its platform spec.
- **Validate All** lists every platform and spec it could not validate, and why.
- Each spec shows which pack compiles it, as the Workshop does.
- Deep validation reports in English, names the checks that did not run, says so when a
  spec is above the size the backend accepts, and keeps your markers when it could not
  validate.

### Editor

- Highlighting, completion and hover follow the current DMX language, including the new
  entity and field annotations and the `$query` helpers.
- Panels follow your color theme: light, dark and high contrast.
- The Command Palette shows a DevMatrix command only where it can act.

## 0.7.1

- Completion and hover descriptions for sequence settings updated to match current DMX.

## 0.7.0

- Completion now offers the allowed values for more settings, depending on where the
  cursor is (for example inside a block that only accepts a fixed set of values).

## 0.6.0

- Highlighting, completion and hover now cover the full current DMX language and stay in
  step with it.

## 0.5.0

- Highlighting and completion for `precondition` blocks, the `observability` block and
  new `security` keys.

## 0.4.0

- Spec status updates arrive live when a spec changes elsewhere, without waiting for the
  next refresh.

## 0.3.3

- A status change made elsewhere now replaces a stale local badge on the next refresh.
  Specs with unsaved edits keep their "needs revalidation" badge.

## 0.3.2

- Compilable specs show their own green `▶` badge.

## 0.3.1

- Valid specs show a green badge; editing a validated spec switches it to "needs
  revalidation" right away.

## 0.3.0

- New commands: **DMX Language Reference** and **DMX Grammar (live)**.

## 0.2.10

- Uploading several wiki documents at once works reliably.
- **Diff with Previous Version** button on each spec and in the editor toolbar.

## 0.2.9

- Fixed spec names showing `.dmx` twice.

## 0.2.8

- **Delete Wiki Doc** action.
- Fixed multi-file wiki upload.

## 0.2.7

- **Spec Version History**: browse versions, diff any of them against the current spec,
  or open one read-only.

## 0.2.6

- **Get Started** walkthrough.
- **Manage Workshop Keys** opens key management in the web Workshop.

## 0.2.5

- Platforms are labelled by their application name.
- **Change Workshop Key**, **Sign Out & Reset**, connection status in the status bar,
  **Apply DevMatrix Dark Theme** and **Open Workshop in Browser**.
- **Upload Wiki** button in the view toolbar.

## 0.2.4

- Fixed the logo on the extension page.

## 0.2.3

- Branded extension page and sign-in view.

## 0.2.2

- **Connect Claude Code (MCP)** works without an open folder: copy the command or pick a
  folder.

## 0.2.1

- Status badges on specs, **Validate All Specs** and **Make Compilable**.
- Open editors reload when a spec changes on the server.

## 0.2.0

- **Connect Claude Code (MCP)**, **Set Backend URL**, hover documentation, **Match
  Workshop Colors**.
- Per-spec **Validate** with a list of issues by line.
- Open specs reload when they change on the server; unsaved edits are never overwritten.
- Status badges, dashboard status pills, branded sign-in view and dashboard.

## 0.1.0

- DMX language support: highlighting, **DevMatrix Dark** theme, brackets, indentation and
  comments.
- Completion and snippets.
- Sign in with a Workshop API key, stored in VS Code SecretStorage.
- Platforms view with specs and wikis; edit specs and save them to the server.
- Validation results in the Problems panel.
