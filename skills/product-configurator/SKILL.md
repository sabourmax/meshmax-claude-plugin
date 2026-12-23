---
name: product-configurator
description: Build or change a product configurator in MeshMAX Studio through the MeshMAX connector — the options a shopper picks on a 3D product (colours, finishes, sizes, add-ons, prices, rules between options) and what each choice changes. Use it whenever the user wants a 3D product people can customise, a "choose your colour / material / size" page, options with prices, a product page for a shop (Shopify, Wix, Webflow, WordPress), or says configurator, customiser, variants or options about a MeshMAX project.
---

# A product configurator in MeshMAX

The result to aim for: a product a shopper can configure without thinking. A few clear groups named as a shop names
them, every option really changing what is seen, a sensible page as it opens, and a link or embed code the user can
put in their shop.

The usual failures: options that change nothing because the part or material they aim at is not there; a second group
of the same thing beside one that already existed; invented prices; and a build that is never checked the way a
visitor would see it. The order below prevents them.

MeshMAX's words: a 3D model is an **object**, a built-in primitive is **geo**, a **shape** is always 2D.

## The order of work

1. **Read what is there.** `scene_map` (objects, materials, states, views), `cfg_list` (groups already made — change
   them instead of adding a second set) and `cfg_parts` (the parts an option can aim at, each with its id, path and
   materials).
2. **Read the guide once.** `studio_guide` "configurator". Also "material" when you will make finishes, and "animate"
   when an option plays a motion or flies the camera. Most `cfg_*` tools are listed with no inputs: read them with
   `tool_info` (up to six names in one call) before the first use.
3. **Settle the options with the user — briefly.** What can be chosen, the names a shopper would read, and which choice
   is the default. If the user already listed them, do not ask again. Prices, a product code and a brand go in only as
   the user gives them: never invent a price.
4. **Make the product configurable before making options.** An option can only change what exists:
   - a colour or finish option needs the parts it paints to be separate parts, or to share one material — check with
     `cfg_parts`; when many parts wear one material, aim the option at the material name;
   - a finish (oak instead of steel) is a material option on the SAME parts, never a second set of parts. Make each
     finish once as a named project material — `mat_pattern` or `mat_set` on a part, a name with `mat_set`, shared
     with `mat_use` from it — and see that `mat_library` lists it in the project. Then put the opening finish back on
     the parts. The option then uses it as its saved material;
   - an add-on (a cushion, a shelf, a handle) must exist as an object first — the option shows it;
   - a size or shape choice needs each version in the scene, or a state for each;
   - an option that plays motion needs its states (`state_capture`), and a camera option needs a saved view
     (`camera_view_add`).
   Finish the object, its materials, the light and the view here, before the first option: after this step the
   product is only changed through its options.
5. **Build the configurator in one `run_many`.** Groups (`cfg_group_add`), options (`cfg_option_add`) and what each one
   does (`cfg_option_do`). Hold to this shape:
   - 2–6 groups, 3–8 options in a group, real names ("Oak", "Walnut", "Charcoal") with matching swatches;
   - the look the product has now is the default of each single-choice group;
   - colours as swatches, add-ons in a multi-choice group as toggles, anything that runs from less to more as a
     slider with its options in rising order. When the user names a look, use that look;
   - five or more groups read better as tabs (`cfg_set_add`) — then every group goes in a set;
   - rules between options (`cfg_rule_add`) only for what the user said may not be combined.
6. **Check it as a visitor.** `cfg_check` last: it chooses every option, measures what really changes and lists
   problems with fixes. Fix them and run it again until it is all good. Then `cfg_preview` a combination that shows the
   work, and `view_look` to see it. End on the opening look (`cfg_preview` with no choices).
7. **Finish.** Tell the user the groups, the options and the default, and anything you could not do. Offer
   `project_save`. When they ask to publish, share or embed: `project_publish`, and give them the link and the embed
   code. For a product page around it, the MeshMAX page tools make one with the configurator in its hero.

## Details that decide the result

- **A previewed choice is on the real product.** `cfg_preview` and `cfg_check` put a choice's look on the parts
  themselves: while Oak is shown, the legs' own material carries the oak look under its usual name. So go back to the
  opening look (`cfg_preview` with no choices) before any `mat_*` or scene change. When a look is wrong, correct the
  saved material or the option from the opening look — an edit made during a preview lands on the opening finish,
  and the two finishes mix.
- A part with a texture loses its pattern under a plain colour. Use a material option with a saved material there, or
  tell the user.
- A default must never hide another group's default, and must never need an option that is not chosen at the start.
  The page has to make sense as it opens.
- One number that moves the scene (a width, a light level, an open lid) is a **control** — a slider, a stepper, a
  switch — not a row of options. The guide says how.
- Never delete a group or an option the user did not ask about.
- Put the whole build in `run_many` (up to 25 steps a call). `project_save`, `project_publish` and `tool_info` are
  each called on their own.
- Look with `view_look` at the opening look and at one or two combinations that show every group, not after each
  step: `cfg_check` already measures every option.
- A tool that refuses says why and lists what it accepts. Correct the call; do not repeat it unchanged, and never
  rebuild the project to get past a problem.

## What a finished configurator has

- `cfg_check` says all good.
- Every group has a default that matches what the product shows as the page opens.
- Names a shopper understands, with no "Option 1" or "Group 2" left.
- Prices only where the user gave them, with the base price and currency set (`cfg_price`).
- The user has been told how to get it on their site: the link, or the embed code, after they asked to publish.
