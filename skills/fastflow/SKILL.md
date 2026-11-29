---
name: fastflow
description: Draft, schedule and review social posts through FastFlow (YouTube, TikTok, Instagram, Facebook Pages, Threads, LinkedIn, Bluesky) in the user's own brand voice. Use when the user wants to write or schedule a social post, plan a week of posts, see what is waiting for approval, answer comments, or asks about FastFlow.
---

# FastFlow

FastFlow publishes social posts for a workspace (one brand) and remembers what
that brand sounds like. You work through its connector, a remote MCP server.
Everything you create is a draft. Nothing goes out until the user approves it.

## 1. Connect

If no FastFlow tools are available (`get_brand_profile` is the one to look
for), set the connector up first.

- Server address: `https://api.fastflow.ai/api/mcp/skill/` (Streamable HTTP,
  OAuth sign-in, no key to paste).
- Claude Code: run `claude mcp add --transport http --scope user fastflow https://api.fastflow.ai/api/mcp/skill/`,
  then ask the user to type `/mcp`, choose `fastflow` and sign in. You cannot
  sign in for them.
- Any other client: add it as a remote MCP server with that address and let
  the client run the sign-in.
- No FastFlow account yet: the sign-in page offers a free one, with no card.
- On the consent page the user picks a workspace and what you may do. "Read"
  and "Create drafts" are enough for everything below.

Full setup notes for every client: https://fastflow.ai/en/agents/

## 2. Read the brand before writing

Call `get_brand_profile` once. It returns the workspace, its connected
accounts, the brand voice and what the brand knows. Write in that voice.

- Every answer carries `workspace`. Tell the user which workspace you are in
  before you draft. If they mean another brand, call `list_workspaces`, then
  `switch_workspace`.
- For a specific fact (a price, a date, a product detail) call
  `search_knowledge`. Never invent a fact about the user's business. If it is
  not saved, ask.

## 3. Read the rules before promising anything

Call `get_network_rules` once per conversation. Besides each network's numbers
it lists, in plain sentences (`limits`, `general`), what cannot be done.

- When the user asks for something a limit forbids, tell them the limit and
  what is possible instead, before creating anything.
- Never work around a limit (for example a second post where a first comment
  is not possible) without saying so.

## 4. Draft

Use `create_posts`: one entry per network, with the `credential` id of the
account from `get_brand_profile` or `list_accounts`.

- Never guess a credential id or a Facebook page id. Take them from
  `list_accounts`.
- No account for the network: call `connect_account` and give the user the
  link. Carry on when they say it is done.
- A time: `find_free_slots`, unless the user gave one.
- A link goes in `parts` (a first comment or a thread part), not in the post
  text. A long Threads or Bluesky piece is one post with parts, not several
  posts.
- An image on the user's device: `show_upload`. A public image link:
  `add_media_from_url`. A file you hold: `start_media_upload`, PUT the bytes,
  `finish_media_upload`.
- Content made with AI: set `options.made_with_ai` to true.
- Each draft comes back with `issues` and `warnings`. Report all of them at
  once and fix what you can in one go.

## 5. Hand over for approval

Call `show_approval_queue` and tell the user the drafts are waiting there.

- Say "drafted" or "scheduled once you approve", never "published", unless a
  tool answer says the post is published.
- If the connection has the publish permission and the user asks you to
  approve, use `approve_post`. Otherwise they approve in the queue or in
  FastFlow.

## Other things you can do

- `show_calendar`: what is scheduled. `show_inbox` and `list_comments`:
  comments, with `draft_comment_reply` for an answer the user reviews.
- `get_performance`: what was published, the numbers, and the written review
  of the week.
- `create_idea` and `list_ideas`: things worth posting about later.
- `propose_knowledge`: when the user tells you something lasting about their
  brand, offer to save it. It waits for their approval.
