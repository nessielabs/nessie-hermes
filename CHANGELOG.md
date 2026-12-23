# Changelog

## 0.1.39 - 2026-12-23

- Skill: when a nessie_grep hit on an AI message includes sessionId, use it with nessie_cat to read the surrounding conversation. The hit ID still identifies the matching message.

## 0.1.38 - 2026-12-21

- Skill: document `nessie_wiki_history_delete`, which permanently erases one past value of a wiki Field. The agent erases only when asked, shows the exact entry first, and corrects a wrong value with `nessie_wiki_set` instead.

## 0.1.37 - 2026-12-21

- Skill: start questions about one person, company, or project from its wiki page when the user's account has a wiki, then follow the page's cited sources for exact or recent details.
- Skill: add a section on the wiki: find pages by Type or title with `nessie_ls`, read them with `nessie_cat`, and edit them like contexts, re-reading a page right before changing its body. Field values change only through `nessie_wiki_set`, with the source noted in `comment`.
- Skill: document `nessie_wiki_types`, `nessie_wiki_enums`, `nessie_wiki_history`, `nessie_wiki_results`, `nessie_wiki_backlinks`, and `nessie_wiki_rebuild`. The agent rebuilds a page only when asked, asks before deleting a page or changing its Type, and points to the Mac app or Mac CLI for setting up Types.

## 0.1.36 - 2026-12-20

- Skill: run a Nessie skill by name without installing it. The agent finds it with `nessie_skill_ls`, loads its validated files with `nessie_skill_installable`, and reports any tool the skill needs that is missing.
- Skill: install and refresh Nessie skills and bundles under `~/.hermes/skills`. The agent previews changes with `nessie_skill_sync_plan`, writes through `skill_manage`, and flags local edits instead of overwriting them.
- Skill: keep synced skills up to date by default. The first approval also covers future updates and skills added to a bundle, and a daily scheduled job applies them. Ask for a one-time install to skip it.
- Skill: review a skill's failures over a named period, or one failed use, and propose changes before editing.
- Skill: create a skill from a Nessie suggestion when asked, after checking that no existing skill already covers it.
- Skill: document Viewer sharing for individual provider folders, meetings, notes and files.

## 0.1.35 - 2026-12-03

- Setup: create the agent API key under Settings, then Security in the Nessie app (Settings, then API Keys on older app versions).
- Skill: add a "Creating Signals" section and document `nessie_signal_list`, `nessie_signal_preview`, `nessie_signal_create`, and `nessie_signal_retire`: reuse an existing signal when one fits, preview a definition on a few of the user's nodes, create it once the user agrees, and ask before overriding a built-in signal or retiring one.
- Skill: add iMessage and SMS to imported messaging, with the `text_message`, `text_conversation`, and `text_contact` kinds for `nessie_query`. `nessie_cat` shows each message's send time as `[sent] Sender: text`, and listing a chat or thread returns its messages newest first with an `offset` column to pass to `nessie_cat` for reading a long chat from that message.
- Skill: list Hermes profiles as shareable with `nessie_sharing_add`, with Viewer access and scope `all` only, like ChatGPT Projects.

## 0.1.34 - 2026-10-22

- Skill: document `startedFrom`, `startedSessions`, and `startedSessionCount` on a session's `nessie_stat`: when resuming or taking over a started session, read its `startedFrom` session for the original brief and decisions, and from a parent, follow `startedSessions` to the work it handed off, such as Claude Desktop side sessions and forks.
- Skill: describe Slack as a `messaging` source alongside Microsoft Teams, and add an "Imported messaging" section: a Slack channel or DM reads as its top-level messages and lists one `slack_thread` per message with replies, a thread reads its parent message and then the replies, and `nessie_stat` reports `threads` and `messages` counts.
- Skill: add a "Structured queries" section for `nessie_query` and `nessie_kind`: list email, meeting, AI session, and messaging nodes by fields, relations, and signals with a CEL `where` expression, plus `select`, `sort`, `owner`, and `limit`/`offset` paging.
- Skill: document the profile edit tools `nessie_edit_profile_field`, `nessie_edit_profile_text`, `nessie_add_profile_card`, and `nessie_remove_profile_card` alongside `nessie_update_profile_card`.
- Skill: explain `nessie_grep` result order: literal, email, header-filtered, and `since` searches return the newest matches first, other searches rank by relevance, and `sort` overrides either. A bounded newest-first search may omit older matches.
- Skill: show `from:`/`to:`/`cc:` lines and the provider's `providerMessageId` and `providerThreadId` on email hits. Read and search synced mail in Nessie, use a mail connector only to draft or send, and find the latest email from or to a person by listing the mailbox with `sender` or `recipient`.
- Skill: document the `platform`, `status`, and `teamId` filters on `nessie_integration_list`.
- Skill: add a "Product feedback" section for `nessie_feedback`, used only when the user asks to send feedback to the Nessie team.

## 0.1.33 - 2026-10-16

- Skill: update the bundled Nessie guidance.

## 0.1.32 - 2026-10-08

- Skill: list skills and skill bundles among the nodes `nessie_sharing_add` can share, passing the UUID from `nessie_skill_ls`. Skill sharing is no longer described as managed only in the Nessie app; only the owner can manage a skill's or bundle's grants.
- Skill: state that skills and bundles accept `viewer` or `editor` with scope `all`, that a bundle grant covers every skill in the bundle, and that `nessie_sharing_get` on a skill inside a shared bundle lists only that skill's own direct grants.

## 0.1.31 - 2026-10-07

- Skill: list Apple Notes and Granola folders and notes among the nodes `nessie_sharing_add` can share, alongside integration accounts, imported provider-chat sessions, ChatGPT Projects, and Nessie contexts and folders.
- Skill: state that these grants are Viewer-only with scope `all`, like ChatGPT Projects: a grant covers the shared folder or note and its live contents, never the rest of the integration, and a shared Granola note includes its transcript.

## 0.1.30 - 2026-10-05

- Skill: document email header filters on `nessie_ls`: pass `sender`, `recipient`, `to`, `cc`, `bcc`, or `subject` with a mailbox root or an email thread as `parentId` to list mail without a search query, for example every thread the user wrote in.
- Skill: explain what each listing returns: a mailbox lists the threads holding a matching message, a thread lists its matching messages, and `recursive: true` lists the matching messages themselves with a `thread` column.
- Skill: state that the filtered listing is complete and newest first with an exact total, is paged with `offset`, and cannot be combined with `name` or `initiated`.

## 0.1.29 - 2026-10-05

- Skill: add a "Skills platform" section for Nessie's managed skill library on hosted MCP: browse with `nessie_skill_ls` and `nessie_skill_stat`, create skills and bundles with `nessie_skill_create` and `nessie_skill_bundle_create`, edit package files with the `nessie_skill_file_*` tools, and check `nessie_skill_validate` after editing.
- Skill: route requests to create a skill to the Nessie skill platform unless the user names another destination, and document rename, move, feedback, and the two-step `nessie_skill_remove` preview that passes the preview's `revision` as `ifRevision`.
- Skill: explain how to install or update a managed skill in an agent that has no Nessie installer, using `nessie_skill_installable` and `packageHash`, after confirming with the user.

## 0.1.28 - 2026-09-29

- Skill: document the provider-neutral `document` group: files from a selected local folder and from a connected SharePoint document library share one shape (folders of extracted-text files), browsed with `nessie_ls` `sourceType: "document"` and searched with `nessie_grep` `type: "document"`.
- Skill: add the provider-neutral `notes` group covering every note-taking app (Obsidian, Apple Notes), and route note, vault, and memo requests to `notes` instead of `obsidian`.
- Skill: replace the "no per-provider values" statement with the narrowing rule: `obsidian` narrows `notes`, and `local_folder` and `sharepoint` narrow `document`, to be used only when the user names that provider.

## 0.1.27 - 2026-09-22

- Skill: document Microsoft Teams as a `messaging` source: teams, channels, threads, and direct or group chats, browsed as a hierarchy with `nessie_ls` and read with `nessie_cat` as sender-attributed messages.
- Skill: add `messaging` to the `nessie_ls` `sourceType` and `nessie_grep` `type` groups, and state that groups are provider-neutral (`meeting` covers every meeting recorder, `messaging` every messaging platform) with no per-provider values.
- Skill: list `local_folder`, `email`, and `messaging` in the source-type guidance that previously omitted them.

## 0.1.26 - 2026-09-18

- Skill: clarify that new direct sharing grants are limited to owned integration accounts, imported provider-chat sessions, ChatGPT Projects, Nessie contexts, and folders; Outlook threads and Nessie-native chats cannot receive new grants.
- Skill: use `nessie_sharing_get` and `nessie_sharing_remove` to inspect and clean up direct grants on any owned node, including legacy or no-longer-shareable kinds.

## 0.1.25 - 2026-09-18

- Skill: require an IANA `timezone` for skill analytics and use the caller's local 30-day window; document independent user-feedback pagination with `feedbackLimit` and `feedbackCursor`.
- Skill: distinguish exhaustive `nessie_grep` pagination from a bounded relevance pool using `exhaustive` and `candidateLimit`; an absent `pageToken` alone does not establish a complete search.
- Skill: document `nessie_sharing_get`, `nessie_sharing_add`, and `nessie_sharing_remove` for inspecting and managing direct grants on owned integrations, sessions, ChatGPT Projects, contexts, and folders, including scope and role restrictions.

## 0.1.24 - 2026-09-17

- Skill: document imported-email search with `type: "email"`, sender/recipient/subject filters, message and thread reads, and `pageToken` pagination in `nessie_grep`.
- Skill: clarify that `nessie_integration_list` discovers personal and incoming shared integration roots, excluding native folders, contexts, and skills.
- Skill: distinguish cloud literal-search behavior from local contiguous-substring matching.

## 0.1.23 - 2026-09-15

- Skill: `nessie_ls` gains `recursive: true` (the CLI's `find`: every descendant of a parent at any depth, newest first, the reliable answer to "most recent context") and `sort: "updated"` on the Contexts root, which now lists folders first by name like Unix `ls`; `since` / `until` are documented as bounding the listed rows' own updated times. ChatGPT Projects (`chatgpt_project`) are surfaced as read-only directories of chats with Viewer-only grants. Conversation delete previews eligibility before confirming.

## 0.1.22 - 2026-09-08

- Skill: browse and search synced local files, read their extracted text, and preserve file references in generated contexts; explain when Cloud Sync is required.

## 0.1.21 - 2026-09-03

- Skill: regenerate from nessie-codebase's canonical instructions (skill analytics, initiation filters, teammate resolver workflow, host auth recovery); drop the OpenClaw-specific write-confirmation policy.

## 0.1.20 - 2026-09-03

- Skill: document the `nessie_skill_analytics_overview` and `nessie_skill_analytics` tools and `hour` granularity on token analytics.
- Setup: recommend both skill analytics tools in the read-only tool list.
- Skill: mention skill analytics in the mental-model intro.

## 0.1.19 - 2026-09-01

- Skill: add read-only native coding-agent memory discovery, verification
  guidance, and a fallback for older MCP hosts.

## 0.1.17 - 2026-08-30

- Skill: make session initiation filters discoverable in the list and search
  reference guidance.

## 0.1.16 - 2026-08-29

- Skill: filter session discovery and resume workflows by human, agent, or
  automation initiation while preserving raw execution metadata.

## 0.1.15 - 2026-08-27

- Setup: label hosted MCP requests as Hermes while retaining the shared Nessie
  endpoint, with a shell-safe quoted setup URL.

## 0.1.13 - 2026-08-25

- Skill: describe meeting reports and transcripts with provider-neutral
  meeting-source language.

## 0.1.12 - 2026-08-25

- Skill: search meeting integrations through the provider-neutral `meeting` category instead of defaulting to Granola.

## 0.1.11 - 2026-08-22

- Skill: detect published skill updates at first Nessie use and point the user at `hermes skills update nessie`; add the `skill-version.json` pointer installed copies poll.

## 0.1.10 - 2026-08-20

- Skill: find named folders and contexts before pagination, and follow
  `nessie_ls` continuation offsets until discovery is complete.

## 0.1.9 - 2026-08-17

- Skill: teach Hermes to answer token-usage questions with the hosted
  `nessie_analytics` tool.

## 0.1.8 - 2026-08-06

- Skill: batch multiple inline edits to one context in a single ordered,
  all-or-nothing `nessie_sed` call.

## 0.1.7 - 2026-08-01

- Skill: distinguish incoming direct and team shares, teach the canonical owner
  scopes and collaborative permissions, and require explicit trace access.

## 0.1.6 - 2026-07-31

- Security: make Nessie read-only by default and require an exact preview plus
  explicit user confirmation before every persistent write.

## 0.1.5 - 2026-07-31

- Skill: prefer structured complete-line context edits for Markdown rows and
  require a canonical readback after every edit.

## 0.1.4 - 2026-07-29

- Skill: update the bundled Nessie guidance.

## 0.1.3 - 2026-07-29

- Skill: update the bundled Nessie guidance.

## 0.1.2 - 2026-07-28

- Skill: update the bundled Nessie guidance.

## 0.1.1 - 2026-07-28

- Skill: recency-first teammate search (enumerate root children, not roots), no prior-seeded topic terms, and per-surface search operator semantics.

## 0.1.0 - 2026-07-28

- Initial release: hosted Nessie MCP setup guide and the nessie agent skill.
