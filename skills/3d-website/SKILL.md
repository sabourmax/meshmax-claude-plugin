---
name: "3d-website"
description: Make a web page or a small website with live 3D on it, using the MeshMAX connector's page tools — a landing page, a product page, a portfolio page or a launch page that shows the user's MeshMAX 3D project in its hero, in a section, behind the text or as a scroll scene. Use it whenever the user asks MeshMAX for a website, a web page, a landing page, a product page, "put my 3D on a page", a hero with 3D, or wants their 3D project online with words around it.
---

# A 3D website with MeshMAX

The result to aim for: a page that looks designed for this product, with the 3D as its hero moment, real words, and a
link the user can open now. It stays a draft until they ask for it to go live.

The page tools work on MeshMAX's server with nothing open. Making or changing the 3D itself needs the user's MeshMAX
Studio open, as always.

The usual failures: a page with no 3D because the project was never published; the same three generic sections every
time; invented contact details, prices or pictures; and fields the page builder dropped without anyone reading the
page back.

MeshMAX's words: a 3D model is an **object**, a built-in primitive is **geo**, a **shape** is always 2D.

## The order of work

1. **Read what is there.** `pages_list` (the user's pages and sites) and `project_status` (is the open project saved
   and published?). When the page belongs to an existing site, it joins that site and takes its header, footer and
   design.
2. **Read the guides once.** `page_guide` "basics" before the first page change. Before writing sections yourself:
   "sections" and "design"; "canvas" for a Free canvas of layers placed by hand; "motion" for animation.
3. **Take the brief — briefly.** What the page is for and who reads it, the product's real facts, the brand's colours
   and fonts if there are any, and the one thing a visitor should do (buy, book, write, configure). Use what the user
   already said; ask only for what is missing and matters. Contact details, prices, links and pictures come from the
   user or are left out.
4. **Get the 3D ready.** A page shows a project's latest publish, so the project must be saved and published first
   (`project_save`, `project_publish`, with the Studio open on it). A user who asks for their 3D on a web page is
   asking for it on the web, so publish it for that. Either order works: 3D first, or the page now and the 3D later
   with `page_add_3d`.
5. **Create the page in one call.** `page_create` with:
   - `project` — the 3D for the hero ("open" is the project open in the Studio);
   - `theme` — the accent and background colours, a real Google Font for headings and body, the button shape, and a
     wide page width;
   - `seo` — a title and a description a search engine can use;
   - `sections` — written by you as "sections" describes: usually 5–8, chosen and ordered for this product (a header
     with navigation, the hero, then for example features, a 3D scene section, numbers, a gallery, questions, a call
     to action, a footer).
6. **Place more 3D where it earns its place.** `page_add_3d`, once per project: "hero", "background" (behind the
   hero's words), "section" (a 3D scene with a heading), "scroll" (the 3D holds while the visitor scrolls past big
   words), or "canvas" (a layer on a Free canvas). More sections later: `page_section_add`.
7. **Read the page back.** `page_read`. The builder keeps only what it knows, so check that the sections, the theme
   and the 3D are all there as you wrote them, and fix what was dropped.
8. **Hand it over.** Give the preview link and the Dashboard link, say that it is a draft, and say what is still the
   user's to add (pictures, contact details, a link). `page_publish` only when they ask to put it live.

## Design that reads as made for this product

- Feature the 3D. It is why the page is on MeshMAX: in the hero, and where it helps, once more as a scene or a scroll
  section — not a flat picture in its place.
- Give the page rhythm: alternate plain and tinted bands, switch the side of text and media, and let one section be
  the signature moment. At most one scroll scene a page.
- Choose fonts and colours for the brand. A characterful heading face with a clean body face; one accent colour used
  with restraint.
- Write short, real copy in the user's language, about their product. One accented word in a heading at most.
- Vary the structure between pages. A hero, three features and a footer every time is the generic page to avoid.

## Rules of the page tools

- A new page is a draft, shown only by its preview link.
- A page that is already live is not changed by these tools. For a live website, add a new page to it (`page_create`
  with `site`), or the user makes the change in the Dashboard.
- The page as it was before a request's first change is kept in its Versions, so a change can be taken back.
- The page tools and `project_save` / `project_publish` are each called on their own, not as steps of `run_many`.
- Publishing the 3D again updates every page that shows it; the page itself needs no change.

## What a finished page has

- The 3D in place, from a published project.
- A theme of its own and 5–8 sections in an order that suits the product.
- No invented email, phone number, address, price or picture.
- `page_read` shows what you meant to make.
- The user holds the preview link and knows it is a draft.
