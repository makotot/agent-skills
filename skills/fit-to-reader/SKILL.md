---
name: fit-to-reader
description: Reorganizes complex or long content to fit how the user reads, by cutting it to what they need now and replacing prose with diagrams, tables, and lists. Use when the user says a response is too long, dense, or hard to read, asks to simplify, organize, or diagram an explanation, or asks for output that suits their reading style.
---

# Fit to Reader

Reduce the complexity of the content first, then choose its form. Formatting alone does not make complex content readable.

Apply this to the text the user points to, or else to your last response. Keep applying it to your replies for the rest of the conversation. Edit a file only when the user asks for that.

## 1. Load the reader's preferences

Read `~/.claude/reader-profile.md` if it exists. Its preferences, and anything the user says in the conversation, override the defaults in steps 2 and 3, but never the facts protected in step 2.

## 2. Reduce the content

1. Find the one thing the user needs to know or decide now. Open with it, in one sentence.
2. Keep only what supports it. Drop background, process, repetition, and options you would not recommend.
3. If several independent points remain, give the first and name the others in a few words, so the user can ask for them.
4. Never drop a warning, an error, an uncertainty, or a step that cannot be undone. Shorten its wording instead.

## 3. Choose the form

| Content | Form |
| --- | --- |
| Main point | One sentence |
| Flow, cause and effect, or relationships | Diagram |
| Comparison across the same attributes | Table |
| Ordered steps | Numbered list |
| Parallel items | Bullets |
| A single simple fact | One sentence, with no added structure |

- Never let prose run to three lines on the user's screen. Assume a narrow one.
- Use one form per point. Do not repeat a diagram or table in prose.
- Keep each cell, bullet, and diagram label to a short phrase. A paragraph split into bullets is still a paragraph.
- Use the user's words. Explain an unavoidable technical term in a few words where it first appears.
- Draw diagrams as plain text in a code block, unless the user's interface is known to render Mermaid.

## 4. Learn from feedback

When the user says a reply is still hard to read, do not explain or defend it. Send a much smaller version of the same content.

When their reaction shows a lasting preference, offer to save it to `~/.claude/reader-profile.md`, and write it only if they agree. Record how they read, not the topic discussed:

```md
- Stops reading at about three lines of continuous prose.
- Reads tables and diagrams easily.
```

## Example

Before:

> The login failure happens because, when a token expires, each concurrent request tries to refresh it, and since the first successful refresh invalidates the old refresh token, the later ones fail and the user is logged out. Merging the refreshes into one would fix this.

After:

> **Simultaneous token refreshes log the user out.**
>
> ```
> Token expires
>  ├ Request A → refreshes → old token invalid
>  └ Request B → uses old token → logged out
> ```
>
> Fix: share one refresh between requests.
