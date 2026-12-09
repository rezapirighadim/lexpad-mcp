<p align="center"><img src="icon.png" width="96" height="96" alt="Lexpad"></p>

# Lexpad MCP server

Lexpad is a vocabulary notebook with spaced repetition: https://lexpad.app

This repository documents Lexpad's remote MCP server, so your assistant can use your own Lexpad notebook. Ask ChatGPT or Claude to save a word you just talked about, look up the words you saved, or quiz you on the ones due today. Each quiz answer counts as practice in Lexpad, so the word moves through its review boxes just as it would in the app.

The server is hosted by Lexpad. There is nothing to install or run, and this repository holds documentation only.

| | |
|---|---|
| Server URL | `https://api.lexpad.app/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE, on a Lexpad page |
| MCP Registry name | `app.lexpad/lexpad` |
| Tools | 21 |
| Prompts | 3 |
| Price | Free to connect. Cards the assistant writes: Free, up to 10 a day (300 a month); Pro, up to 1,000 a day (30,000 a month). Details: https://lexpad.app/pricing |
| Full guide | https://lexpad.app/features/assistants |
| Directories | [ChatGPT Plugins Directory](https://chatgpt.com/plugins/plugin_asdk_app_6ac15aade0e8819181a05df59f14f4a3) · [Glama](https://glama.ai/mcp/connectors/app.lexpad/lexpad) · MCP Registry `app.lexpad/lexpad` |

## Connect

You need a Lexpad account (free). You never paste a key or a password into the assistant. You approve the connection on a Lexpad page, and that's all.

**ChatGPT.** Find Lexpad in ChatGPT's Plugins Directory ([listing](https://chatgpt.com/plugins/plugin_asdk_app_6ac15aade0e8819181a05df59f14f4a3)), choose + and connect. A Lexpad page opens; choose Allow. We suggest setting the plugin's permission to "Allow read-only tools". ChatGPT then reads your notebook freely and asks you before any change. The default setting silently blocks the edit and delete tools.

**Claude.** Open https://claude.ai/directory/lexpad and choose Connect, then Allow on the Lexpad page.

**Claude Code.**

```sh
claude mcp add --transport http lexpad https://api.lexpad.app/mcp
```

Then start Claude Code, type `/mcp`, pick `lexpad` and choose Allow in the browser.

**Other MCP apps.** Any app that supports remote MCP servers with OAuth sign-in can add `https://api.lexpad.app/mcp`. The app must send you back to a localhost address, or to its own allowed address, after sign-in. The approval page names it "An app on this computer".

## Sign-in details

For client developers. All of this can be read from the server itself.

- An unauthenticated request gets `401` with `WWW-Authenticate: Bearer resource_metadata="https://api.lexpad.app/.well-known/oauth-protected-resource"`.
- Protected resource metadata: `https://api.lexpad.app/.well-known/oauth-protected-resource`
- Authorization server metadata: `https://api.lexpad.app/.well-known/oauth-authorization-server`
- Dynamic client registration: `https://api.lexpad.app/oauth/register`
- Authorization code grant with PKCE (`S256` only), plus refresh tokens. Public clients (`token_endpoint_auth_method: none`).
- Revocation: `https://api.lexpad.app/oauth/revoke`

Scopes:

| Scope | What it allows |
|---|---|
| `words:read` | Read your notebooks and words |
| `words:write` | Add, edit, star and pause the words and meanings you ask for |
| `practice:write` | Record your practice answers |
| `words:delete` | Delete the words you ask it to delete. Separate, and shown on the approval page |

Before you choose Allow, the approval page shows which app is asking, where the answer will be sent, what it can and cannot do, and which Lexpad account you are signed in to. The page is valid for ten minutes, in the browser that opened it.

## Tools

Tools that overwrite, remove or delete are marked destructive (`destructiveHint: true`), so ChatGPT and Claude ask you before using them. Read tools are marked read-only.

| Tool | What it does | Kind | Scope |
|---|---|---|---|
| `whoami` | Your display name and how many notebooks you have. Never your e-mail address | Read | `words:read` |
| `list_notebooks` | Your notebooks, with their languages | Read | `words:read` |
| `notebook_stats` | Counts of due, new, mastered and struggling words, and your streak | Read | `words:read` |
| `list_words` | Every word, a page at a time (up to 100 a page). Filters for status, level, topic, date added and text | Read | `words:read` |
| `get_word` | One word in full: meanings, examples, word partners, its box and when it is next due | Read | `words:read` |
| `search_words` | The 50 best matches for a text | Read | `words:read` |
| `get_recent_words` | The words you added most recently | Read | `words:read` |
| `get_due_words` | The words due for practice today | Read | `words:read` |
| `add_word` | Saves a word you asked for, with the card the assistant wrote. A word you already have moves to the top and only gets the meanings it lacked | Change | `words:write` |
| `add_meaning` | Adds a meaning, with examples, to a word | Change | `words:write` |
| `update_meaning` | Changes a meaning or its examples | Destructive | `words:write` |
| `remove_meaning` | Removes one meaning from a word | Destructive | `words:write` |
| `reorder_meanings` | Changes the order of meanings. Practice asks about the first one | Change | `words:write` |
| `update_word` | Edits the word's details (spelling, level, topic, pronunciation, notes and more). Practice progress is untouched | Destructive | `words:write` |
| `set_starred` | Stars or unstars a word | Change | `words:write` |
| `set_retired` | Pauses a word, or brings it back into practice | Change | `words:write` |
| `delete_word` | Deletes a word on every device | Destructive | `words:delete` |
| `record_answer` | Records a practice answer. The word moves through the Leitner boxes and the answer counts for your day and streak | Change | `practice:write` |
| `record_answers` | Records several practice answers in one call, with the same effect as `record_answer` for each | Change | `practice:write` |
| `lexpad_help` | Answers questions about Lexpad itself (features, how-to, plans, prices, limits, platforms, privacy, what's new) from lexpad.app's own pages, with a link for each answer | Read | `words:read` |
| `send_feedback` | Sends your own message to the Lexpad team, only after you say yes | Change | `words:write` |

The assistant writes the meanings and examples itself. Requests from an assistant never call Lexpad's own AI.

## Prompts

| Prompt | What it does |
|---|---|
| `quiz_me` | A short quiz on the words due today, one at a time, with each answer counted in Lexpad |
| `my_hardest_words` | Explains the words you keep getting wrong, with new examples, then a quick check |
| `save_word` | Saves one word or phrase you name (argument `word`), with its meanings and examples |

## Things to try

- "What's due in Lexpad today? Quiz me, one word at a time."
- "Save *meticulous* to my Lexpad with one example sentence."
- "From the article I pasted, save *mitigate* and *scrutiny* with the sentences they were in."
- "Which words am I struggling with?"
- "Use my newest words in a short story, then test me on them."

Write in any language. Lexpad works with 81 languages, in any pair.

## What it can't do

A connected assistant cannot see your e-mail address or password, change your settings, pay for anything, delete your account or a notebook, or see anybody else's notebooks.

## Your control

- Every connected app is listed in Lexpad under Settings, Connected apps, with when it was last used. Disconnect ends it at once.
- When a new app connects, Lexpad tells you on Today and by e-mail.
- Changing or resetting your password disconnects every assistant.
- Lexpad stores only a fingerprint of each token, never the token itself.

## Links

- Guide with screenshots: https://lexpad.app/features/assistants
- Flashcards in ChatGPT or Claude: https://lexpad.app/guides/chatgpt-vocabulary-flashcards
- Privacy policy: https://lexpad.app/privacy
- Terms of use: https://lexpad.app/terms
- Help: https://lexpad.app/support or hello@lexpad.app

The Lexpad server code is not public. This repository is for documentation, questions and bug reports about the connector. Open an issue, or write to hello@lexpad.app.

Made by Reza Pirighadim.
