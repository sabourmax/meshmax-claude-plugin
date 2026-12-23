---
name: scroll-story
description: Tell a 3D product as a story in chapters in MeshMAX Studio through the MeshMAX connector — a scroll-told landing page, a guided product tour, an exploded view, a 3D explainer or manual, with camera moves, words and buttons over the 3D. Use it whenever the user asks MeshMAX for a scroll story, scrollytelling, a scroll animation, a product tour or walkthrough, chapters, an explainer of how something works or what is inside, or "the camera moves as you scroll".
---

# A scroll story in MeshMAX

The result to aim for: a short story a visitor scrolls through. Each chapter shows one thing — a new camera view,
something that moves or stands out, a title and a sentence — and the whole reads as one calm film of the product.

MeshMAX tells this with the **Sequencer**: chapters, each with a camera view, what plays when it is entered, what is in
focus, and words over the 3D. It has no keyframes: motion is an object going from one saved **state** to another.

The usual failures: chapters that all look from the same place; words that describe what the visitor already sees;
motion put on the Animate Timeline, where the story never plays it; and a story that was never set to move by scroll.

MeshMAX's words: a 3D model is an **object**, a built-in primitive is **geo**, a **shape** is always 2D.

## The order of work

1. **Read what is there.** `scene_map` (objects, groups, states, saved views) and `seq_list` (chapters already made —
   change that story instead of starting a second one).
2. **Read the guides once.** `studio_guide` "sequencer", and "animate" for states and camera views. Most `seq_*` tools
   are listed with no inputs: read them with `tool_info` (up to six names in one call) before the first use.
3. **Write the outline in the chat and agree it.** 3–7 chapters, each about ONE thing, named as a visitor would read
   them in a menu. For each: the view, what moves or stands out, a title of 2–5 words and one or two short sentences.
   Use the user's own facts and language. Figures, prices and links only as they gave them. If they already gave the
   outline, do not ask again.
4. **Camera views first** — `camera_view_add`, one per chapter, from words (what to look at, from where, how close).
   Vary them: a wide hero view to open, closer for the details, wide again to close.
5. **Then the states the chapters play.** For each motion: `state_capture` the start, change the object,
   `state_capture` the end, then `state_go` back to the start in 0 seconds. A state works on an object or a group, not
   on a piece inside one imported object — say so if the product cannot come apart, and offer to build it in parts.
6. **Then the chapters**, in one `run_many` where you can. Set the look of the words once, before the first text
   (`ui_look`: one colour taken from the product, light or dark, a font). Then `seq_chapter_add` with its view,
   what it plays (`seq_chapter_plays`), what stands out (`seq_chapter_focus`, with a look that is clearly visible
   on this background), the words (`seq_text_add`) placed where the object is not, and a button on the last chapter
   only if the user gave a link or a next step.
7. **Make it move by scroll.** `seq_settings` moves_by "scroll", then `seq_scroll`: "snap" when each chapter should
   settle on its own view (the default), "glide" when the page is one flowing camera move, "step" for one chapter per
   scroll.
8. **Check and look.** `seq_check` last; fix what it lists and run it again until it is all good, then `ui_check` for
   the words (what covers what, what does not read over the 3D). `seq_preview` a chapter and `view_look` show its 3D
   — the view, the motion's end, the focus — not its words: one look a chapter is enough, and tell the user to scroll
   through once to read the texts in place.
9. **Finish.** Give the user the chapter list in one or two lines each. Offer `project_save`. When they ask to publish:
   `project_publish`, and hand over the link and the embed code.

## Putting the story on a web page

A published story can be the scroll section of a MeshMAX web page: `page_add_3d` with place "scroll" holds the 3D on
the screen while the visitor scrolls past the page's words. Read `page_guide` "basics" first. The project must be
published before a page can show it; the page is a draft until the user asks for `page_publish`.

## Details that decide the result

- Every motion of the story lives in its chapter. A chapter can play several objects at chosen seconds, fly the camera
  on to a second view (`seq_chapter_camera_moves`) and time the focus (`seq_chapter_focus_at`). The Animate Timeline
  plays on its own and is not part of the story.
- Calm reads as quality: a camera move of about a second, a state of about a second, one thing moving at a time.
- Words say why something matters, not what is on screen. No marketing filler, and nothing invented.
- An explainer (how it works, what is inside) has its own shape: the product whole, the exploded view, a chapter for
  each key part with the rest seen through, sizes, then together again. The guide gives the steps.
- Labels that belong to a part (a callout, a part name, a measure) are graphic elements or pins that follow the object —
  one or two a chapter.
- Put the build in `run_many` (up to 25 steps a call). `project_save` and `project_publish` are each called on their
  own. A tool that refuses says why: correct the call, never rebuild the project to get past it.

## What a finished story has

- `seq_check` says all good.
- 3–7 chapters with different views, each with a title and a sentence in the user's language.
- It moves by scroll, and the last chapter invites the visitor to the next step the user named.
- No sample words left ("Sample title", a button with no link): `project_publish` hands those back.
