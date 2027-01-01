# Changelog

All notable changes to this plugin will be documented here.

## 1.2.14 — new PostZen logo

- Cursor and Codex: the plugin logo is the current PostZen mark, a white "P" on a blue square.
- Claude Code and Grok: version bump only.

## 1.2.13 — Claude Code plugin text without commands or links

- Claude Code: the README no longer has a command, a code block or links, and the `connect` skill names the PostZen dashboard without its address. The plugin also ships without this changelog. The Claude plugin directory accepts a text change automatically only when the plugin's files hold none of those.
- Grok, Cursor and Codex: version bump only.

## 1.2.12 — README says what the PostZen tools can do

- Claude Code: the README has a new section, "What the PostZen tools can do". It says in plain words what the PostZen server's tools can publish, send, delete and edit, how they change which accounts are connected, and what can add to your bill. The plugin description says the same in one sentence. The Claude plugin directory requires this before it accepts a version.
- Claude Code: the README has a new "Data and privacy" section on what the plugin sends to PostZen.
- Claude Code: the README's tool count is corrected to more than 100.
- Grok, Cursor and Codex: version bump only.

## 1.2.11 — Claude Code plugin back on the original server URL

- Claude Code: the `postzen` MCP server entry is `https://mcp.postzen.dev/mcp?ref=codex-plugin` again, exactly as in the live directory version. The Claude plugin directory accepts an update automatically only when that entry is unchanged.
- Grok, Cursor and Codex: version bump only.

## 1.2.10 — no bundled image in the Claude Code plugin

- Claude Code: removed the bundled icon file, so the plugin's files match the live directory version, which has no image. The Claude plugin directory does not accept an update that adds one.
- Grok, Cursor and Codex: version bump only.

## 1.2.9 — Bluesky removed from the Claude Code plugin

- Claude Code: the plugin no longer lists Bluesky or starts Bluesky connections, to meet the Claude plugin directory's policy. The other nine platforms are unchanged.
- Grok, Cursor and Codex: version bump only. Bluesky is unchanged there.

## 1.2.8 — skill wording

- All hosts: the `queue` and `post` skills now describe tool parameters with "use", "set" and "include". The Claude plugin directory's automated check had read the earlier wording as a shell command. Behaviour is unchanged.
- Claude Code: the README links to PostZen in the Claude and ChatGPT directories.

## 1.2.7 — README cleanup

- Claude Code: removed the README's Development section, which showed a clone-and-run command. Contributors work in `postzen-dev/postzen-plugins`. No changes to skills or the MCP connection.
- Grok, Cursor and Codex: version bump only.

## 1.2.6 — AI content labels

The `post` skill now sets each platform's AI label when the media is AI-generated or AI-edited: `settings.isAiGenerated` on Instagram targets (feed, reel, story, carousel) and `settings.isAigc` on TikTok direct posts. Neither label can be added after publishing, so the skill asks when it's unclear whether the media is AI-made. No changes to packaging or the MCP connection.

## 1.2.5 — MCP signup attribution

The hosted MCP server URL is `https://mcp.postzen.dev/mcp?ref=codex-plugin`. PostZen reads the `ref` query parameter to attribute signups that start from this plugin. The server name stays `postzen`.

## 1.2.4 — wording cleanup

- Claude Code: removed the README's headless setup section.
- All hosts: the `connect` skill rewords the Bluesky step and the rule against handling login details in chat. Behaviour is unchanged.

## 1.2.3 — directory listing fixes

- Claude Code: the README's headless setup section now links to the PostZen docs. The plugin connects with OAuth.
- Claude Code: added a plugin icon and a privacy policy link to the manifest. No changes to skills or the MCP connection.
- Grok, Cursor and Codex: version bump only.

## 1.2.2 — tagged links

Links to postzen.dev and the PostZen dashboard in the README and the connect skill now carry UTM parameters naming the plugin, so PostZen can tell which plugin a sign-up came from. No changes to skills, commands or the MCP connection.

## 1.2.1 — skill corrections

Factual fixes to the four skills, verified against the MCP tool schemas. No packaging changes.

- `queue`: `updateQueueSlot` replaces a queue's whole slot list (it does not move one slot), and `deleteQueueSlot` without `queueId` deletes every queue on the profile. The skill now reads the queue, edits the list, and sends it back with `queueId`; deleting a queue requires an explicit `queueId` and the user's confirmation by name. Placed posts keep their times instead of "redistributing". `previewQueue` returns free upcoming slots only; queued posts come from `listPosts` with `status: "queued"`. Profiles have no timezone, so the skill no longer refers to one.
- `analytics`: `getDailyMetrics` aggregates post metrics by publish or received date; it is not account-level data. Added the `attribution` modes and the UTC/`post_count` caveats for `getBestTimeToPost`.
- `post`: `scheduledFor` accepts any ISO 8601 offset, not only UTC. Documented the `queuedFromProfile` + `queueId` mode as the fourth creation mode, the mode combinations that return 400, and the 100 MB / direct-URL rule for external media.
- `connect`: PostZen's own OAuth callback completes the connection; `completeConnect` is not part of this flow. Added `profileId` and the 10-minute expiry to the start step, the 30-minute Pinterest board-selection window, and Telegram's access-code flow alongside Bluesky's hosted sign-in page.

## 1.2.0 — OpenAI Codex plugin

- Added the OpenAI Codex plugin (`postzen-dev/postzen-codex-plugin`): same hosted MCP server and four skills, packaged in the `.codex-plugin/plugin.json` format. No changes for other hosts.

## 1.1.0 — generated from the unified source repository

- The plugin is now generated from `postzen-dev/postzen-plugins`, with no functional changes.
- The Claude Code plugin version jumps from 0.1.0 to align with the other hosts.

## 1.0.0 — initial release

- Added the `postzen` MCP server pointing at `https://mcp.postzen.dev/mcp?ref=codex-plugin` (OAuth 2.1 with dynamic client registration — nothing to configure).
- Added four skills: `postzen-post`, `postzen-queue`, `postzen-analytics`, `postzen-connect`.
- Logo: PostZen's official mark.
