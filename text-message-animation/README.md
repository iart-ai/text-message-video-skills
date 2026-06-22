# Text Message Animation

Turn a chat script into a scroll-stopping conversation video: bubbles pop in one at a time, a typing indicator pulses before each reply, sounds land on send, and the thread auto-scrolls to keep the newest message in frame. One of the highest-retention faceless short-form formats — a story told in iMessage/WhatsApp/SMS bubbles, rendered from a messages array so one template prints endless videos.

## When it activates

- "Make a fake text message video" or "animate an iMessage conversation."
- "Create a text story video," "WhatsApp/SMS conversation video," or "chat reply animation."
- "Typing indicator animation" or "render a chat thread to a video."
- "Batch text-message videos from a script/CSV."

## Example prompts

- "Turn this script into an iMessage story video with typing dots and read receipts."
- "Animate a WhatsApp conversation, one bubble at a time, with a pop on each send."
- "Batch-render 20 fake-text videos from this CSV of conversations."

## What's inside

- `SKILL.md` — the script → normalize → schedule → animate → decorate → sound → place → export pipeline, with bubble layout, staggered timing + typing indicators, receipts/timestamps, sound-sync, 9:16 safe-area, and the render-stills-then-encode verify loop.
- `references/bubble-recipes.md` — copy-ready build kit: iMessage/WhatsApp/SMS chrome and palettes, the data-model → frame-timeline, spring bubbles + tails, the typing indicator, receipts/timestamps/tapbacks, auto-scroll, per-message sound, the full composition with data-driven duration, and a standalone-HTML preview harness.
- `references/data-driven.md` — the script→messages data shape, JSON/CSV thread authoring, the CSV → `Message[]` mapper, data-dependent duration, and batch-rendering many videos with `@remotion/renderer`.

---
Part of **[Text Message Video Skills](../)** · Built by **[iart.ai](https://iart.ai)** — the AI motion agent for editable, on-brand motion graphics.
