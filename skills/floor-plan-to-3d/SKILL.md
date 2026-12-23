---
name: floor-plan-to-3d
description: Turn a floor plan into a furnished 3D house, flat or building in MeshMAX Studio through the MeshMAX connector — walls, doors and windows at true size, each room furnished by its use, with room areas, dimensions, a plan cut and a walk-through. Use it whenever the user gives a floor plan (a picture, a sketch, a DXF, SVG or PDF drawing, or rooms with sizes in words) or asks for a house, an apartment, an office, a shop or an interior in 3D, for architecture or real estate, for "plan to 3D", for furnishing rooms, or for a walk-through of a building.
---

# A floor plan to a furnished 3D house in MeshMAX

The result to aim for: the plan the user gave, standing in 3D at its true size, that a client can read at once —
every room where the plan puts it, doors and windows in their walls, each room furnished as what it is, the areas
written in, and a way to look around: from above, and walking through.

The usual failures: a wrong scale; rooms that do not add up to the outline; doors and windows floating beside their
walls; furniture through a wall or across a door; a closed box with a ceiling, so nothing inside can be seen;
furniture stacked from boxes; every wall in a grey of its own. The order below prevents them.

MeshMAX's words: a 3D model is an **object**, a built-in primitive is **geo**, a **shape** is always 2D.

## The order of work

1. **Read the project.** `scene_map`. When it is not empty, the house is added to what is there — never a new project.
2. **Read the plan into numbers before any tool.** A picture or a sketch is a reference you read yourself; a DXF, SVG
   or PDF drawing comes in as 2D shapes with `import_file`. Write in the chat, short:
   - the scale, taken from the plan's own numbers (one written size is enough to fix every other); with no number at
     all, an ordinary door of 0.9 m sets it — say that you assumed it;
   - the outline's overall size, and every room: its name, its use, its width and depth in metres, and which rooms it
     touches. The rooms and the walls between them must add up to the outline — do that sum now, not in 3D;
   - every door (which two rooms, on which wall) and every window (which wall, how wide);
   - one corner of the outline as the origin, x along the plan's width, z along its depth.
   Ask the user only what the plan cannot answer and the result depends on (the number of storeys, a room with no
   name). Everything else: choose, and say what you chose.
3. **Read the guides once.** `studio_guide` "scene" holds the rules for architecture, the building geo (door, window,
   stair) and the interior geo (seating, storage, table, bed, kitchen, bathroom); "material" and "lighting" before
   those steps. `geo_types` lists the geo and their options; `tool_info` gives the inputs of the tools listed short.
4. **Build the shell at true size.** The floor slab first, then the outer walls, then the inner walls, at the wall
   thicknesses and the storey height the guide gives when the plan gives none. Leave the ceiling and the roof out, or
   keep them in a group of their own that starts hidden: a house is shown open, from above.
5. **Doors, windows and stairs are the building geo** (`scene_add_geo`), never boxes: each sized to its opening, its
   depth the wall's thickness, standing in its wall. The wall is open where they stand — `part_seat` cuts the opening
   and seats the part, or draw the openings into the wall's outline before it is extruded.
6. **Look from above** (`view_look` top) and compare with the plan before anything else goes in: room by room, door
   by door. A wrong wall is cheap to move now and expensive after the furniture.
7. **One group a storey** (`group_create`: "Ground floor", "First floor"), with its walls, slab, doors, windows and
   furniture, so a floor can be lifted, hidden or shown alone (`floors_find`, `floors_set`).
8. **Materials that read as a building.** One named project material for each kind of surface — wall paint, each
   room's floor, window frame, door wood — made once and shared with `mat_use`. Floors and walls are never a plain
   colour: a ready floor or wall of `mat_library` first. Window glass is the "window" glass of `mat_set`.
9. **Furnish each room by its use**, with the interior geo at true size — and with the user's own saved models
   first when `scene_map` shows they have some that fit (`my_library`, `import_file`):
   - living: a sofa facing a TV unit or the view, a coffee table, an armchair; dining: a table with its chairs;
   - bedroom: a bed with its head to a wall and not under the window, bedside tables, a wardrobe;
   - kitchen: the kitchen geo along a wall, with a clear metre in front; bathroom: toilet, basin or vanity, a bath or
     a shower, each backed against a wall; hall: a console or storage; a study: a desk and a chair.
   Backs go to walls, fronts to the room. Keep every door's swing and a walking path of 0.8 m clear. Nothing stands
   in a wall, in a window's way or in another piece. A few details where the eye goes — a rug, a plant, a lamp — and
   no clutter.
10. **Light it as a place.** Daylight through the windows and an environment for the glass (`environment_set`), warm
    lamps inside where there are shades (`light_add`). Walls should read light, not grey.
11. **The drawing layer.** `room_area` in every room (its name and its square metres), `dimension_chain` along the
    outer walls, `level_mark` for a house of more than one storey, and `section_add` for a plan cut when a ceiling or
    an upper floor hides the rooms.
12. **Ways to look.** Saved views (`camera_view_add`): the plan from above, the whole house from a corner, one view
    inside each main room. `view_save_home` on the best one. `navigation_set` "walk" when the user wants visitors to
    walk through it.
13. **End check.** `scene_check`, then `view_look` from above and from a corner. Fix what the check lists and what
    the pictures show: furniture through a wall, a door with no opening, a room with nothing in it.
14. **Finish.** Tell the user the rooms with their areas, what you assumed (the scale, the heights, the storeys) and
    what the plan did not say. Offer `project_save`. Publish only when the user asks (`project_publish`).

## An explainer on top

When the user wants the house presented, not only built: a story that opens it floor by floor (`floors_set`, or
`story_add`), or the rooms told one by one as chapters with a view and a few words each — that is the scroll-story
skill's work, on this house. A room's details (a material, a size, a price) go on hotspots (`hotspot_add`).

## Working with the connector

- Do the arithmetic before you place: every wall, door and piece of furniture gets its position from the numbers of
  step 2, not by eye.
- Build with `run_many` (up to 25 steps a call): the shell in one or two calls, each room's furniture in one.
  `tool_info`, `view_look`, `project_save` and `project_publish` are each called on their own.
- Many equal windows or chairs: make one well, then `scene_duplicate`.
- `view_look` at the checkpoints — the shell from above, the furnished house, the end — not after every step.
- A tool that refuses says why and lists what it accepts. Correct the call; never rebuild the project to get past a
  problem.

## What a finished house has

- The outline and every room at the plan's sizes; the top view reads as the plan.
- Every door and window in an opening of its wall.
- Every room furnished for its use, with nothing through a wall and every door free.
- Shared, named materials; no default grey.
- An area in every room, and the outer dimensions.
- Saved views, and the walk-through when it was asked for.
- A report of what was assumed.
