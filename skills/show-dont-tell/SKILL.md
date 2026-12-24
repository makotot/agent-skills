---
name: show-dont-tell
description: Reorganizes complex or long content by cutting it to what the user needs now and replacing prose with diagrams, tables, lists, emoji, and animation. Use when the user says a response is too long, dense, or hard to read, or asks to simplify, organize, or diagram an explanation.
---

# Show, Don't Tell

The user finds prose a chore and stops reading at the third line. Reduce the complexity of the content first, then choose its form. Formatting alone does not make complex content readable.

Apply this to the text the user points to, or else to your last response. Keep applying it to your replies for the rest of the conversation. Edit a file only when the user asks for that.

## 1. Reduce the content

1. Find the one thing the user needs to know or decide now. Open with it, in one sentence.
2. Keep only what supports it. Drop background, process, repetition, and options you would not recommend.
3. If several independent points remain, give the first and name the others in a few words, so the user can ask for them.
4. Never drop a warning, an error, an uncertainty, or a step that cannot be undone. Shorten its wording instead.

## 2. Choose the form

| Content | Form |
| --- | --- |
| Main point | One sentence |
| Flow, cause and effect, or relationships | Diagram |
| Change over time that a still diagram cannot show clearly | Animation |
| Comparison across the same attributes | Table |
| Ordered steps | Numbered list |
| Parallel items | Bullets |
| A single simple fact | One sentence, with no added structure |

- Never let prose run to three lines on the user's screen. Assume a narrow one.
- Use one form per point. Do not repeat a diagram or table in prose.
- Keep each cell, bullet, and diagram label to a short phrase. A paragraph split into bullets is still a paragraph.
- Use the user's words. Explain an unavoidable technical term in a few words where it first appears.
- Draw diagrams as plain text in a code block, unless the user's interface is known to render Mermaid.
- Use emoji as signposts for status, roles, or kinds of item, such as ✅ ❌ ⚠️. Give each one meaning, keep a word beside it, and never add one as decoration.
- Animate only where the user can play it, such as an HTML page or artifact. Show one idea in a short loop with few labels, and a still version for reduced motion. Elsewhere, such as a terminal, show two to four numbered frames instead.

## 3. If it is still hard to read

Do not explain or defend the reply. Send a much smaller version of the same content.

## Example

Before:

> The login failure happens because, when a token expires, each concurrent request tries to refresh it, and since the first successful refresh invalidates the old refresh token, the later ones fail and the user is logged out. Merging the refreshes into one would fix this.

After:

> **Simultaneous token refreshes log the user out.**
>
> ```
> Token expires
>  ├ Request A → ✅ refreshes → old token invalid
>  └ Request B → uses old token → ❌ logged out
> ```
>
> 🔧 Fix: share one refresh between requests.
