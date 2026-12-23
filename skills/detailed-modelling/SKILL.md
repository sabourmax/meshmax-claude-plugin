---
name: detailed-modelling
description: Model a realistic, detailed 3D object in MeshMAX Studio through the MeshMAX connector, from a description or a reference picture — a product, a piece of furniture, a device, a vehicle, a prop. Use it whenever the user asks MeshMAX for something realistic, detailed, accurate, close-up, "like the real one" or "like this picture", gives a reference image or real dimensions, or when scene_map reports modelling "detailed". Use it too when a first model came out as rough boxes or plain grey and the user wants it to look right.
---

# Detailed modelling in MeshMAX

The result to aim for: an object that reads as the real thing at a close look. Right proportions, real edges, the small
parts a real one has, a material for each kind of surface, and light that shows the form.

The usual failure is a model made in one pass from plain geo: the right number of parts, but a wrong silhouette,
knife-sharp edges and default grey. The connector's guides say how each tool works. This skill is the order of work and
the bar to hold, so the model is finished in one request instead of left "for later".

MeshMAX's words: a 3D model is an **object**, a built-in primitive is **geo**, and a **shape** is always 2D (a spline,
a profile). Use them with the user.

## The order of work

1. **Read the project.** `scene_map` gives what is there, every object's size in metres, the modelling setting and what
   the person saved (`my_library`). Build to the scale of what is already in the scene.
2. **Read the guides once, before modelling.** `studio_guide` "detailed", then `modeling_guide` "reference" and
   "surfacing", then the recipe for the kind of product ("furniture", "device", "appliance", "vessel", "car", "vehicle",
   "footwear", "headphones"). They are what MeshMAX's own AI is told, and they save wrong tries.
3. **Write the plan in the chat.** Two lists:
   - the **detail list**: real size, proportions as numbers, symmetry, the base body, every part and every detail a real
     one has, counted ("4 feet", "6 vents", "2 hinges");
   - **how each part is made**: the tool and the technique, chosen per part (see below).

   Ask only what you cannot decide. The one question that changes the build: will it be **animated or configured**?
   Parts that move or get swapped stay separate objects. Wait for the user's go-ahead on the plan; if they already said
   to build without asking, give the plan in a few lines and go on.
4. **Build the base body to the numbers and check it alone** (`view_look` "grid") before adding any part. A wrong
   silhouette is cheap to fix now and expensive later.
5. **Build the parts, then the details pass, in this same request.** `modeling_guide` "details" says how: fillets on
   every made edge, real gaps and seams between parts, parts seated in their openings, fasteners, vents, feet, labels.
6. **Surfaces.** `studio_guide` "material" first. One named project material per kind of surface, reused on every part
   that wears it. Metal and plastic are never one flat value: give them a fine pattern on roughness (`mat_pattern`).
   Glass or metal needs an environment (`environment_set`). Set the smoothing angle (`object_smooth`) on every object
   that is not plain geo.
7. **Light and view.** `studio_guide` "lighting", then a setup that shows the form (`light_setup` or `light_rig`), and
   save the best angle as the home view (`view_save_home`) so the project opens on it.
8. **Check against the reference.** Look from the reference's angle (`view_look` front, right, top or angle), list the
   differences in proportion, silhouette and missing parts, fix them, look again. Up to three rounds.
9. **End check.** `scene_check` with the detail list in "details", and `view_look` "grid". Build what is missing, and
   clear what the check lists — or tell the user what you left as it is, and why.
10. **Finish.** Say what the list held, that every item is in, and what still differs from the reference. Offer
    `project_save`. Publish only when the user asks (`project_publish`).

## Choosing how each part is made

One technique for everything is the second usual failure. Choose per part:

| The part | Reach for |
|---|---|
| A made product with exact radii, shells, holes (a housing, a bracket, a bottle and cap, a knob) | `cad_build` after `modeling_guide` "cad" — sizes in **millimetres** |
| A turned part (a leg, a vase, a knob, a wheel) | a 2D profile and a lathe — `modeling_guide` "lathe" |
| A flat part with an outline (a panel, a plate, a logo) | a 2D shape, extruded, with a bevel — "shapes", "bevel", "bool2d" |
| A flowing body (a car body, a shoe, a seat shell) | loft, FFD or editable poly — "loft", "ffd", "poly" |
| A tube or rail along a line | sweep — "sweep" |
| A part that sits in another (a button, a screen, a lens, a drawer front) | `part_seat` — it cuts the opening and seats the part |
| Many of the same (slats, bolts, links, spokes, keys) | model one, then `cloner_add` (a grid, a ring, along a path) |
| A form no tool covers (terrain, a lattice) | `mesh_build` |

Everything is in metres with Y up and Y 0 the floor, except a `cad_build` recipe, which is in millimetres.

## Working well with the connector

- Many tools are listed by name with no inputs. Read them with `tool_info` (up to six names in one call) before the
  first use, and never guess inputs.
- Put a build of more than two steps in one `run_many` (up to 25 steps): it is much faster, and the person's plan
  counts changes made close together as one task.
- `view_look` is for checkpoints — the base body, after the details, the end — not after every step.
- A tool that refuses says why. Read it and correct the call. Never start a new project or rebuild to get past a
  problem: the user's work may not be saved.
- Use what the person saved (materials, models, lighting presets) by name when it fits, before making new.

## What a finished model has

- The silhouette and proportions of the reference, checked from its angle.
- No knife-sharp made edges, and no object left in default grey.
- Every item of the detail list built, repeated parts made with a Cloner.
- Parts that touch really touch: nothing floating or sunk in the four-view picture.
- A material per kind of surface, with real roughness, and light that shows it.
- Moving parts as separate objects, when the user said it will be animated or configured.
