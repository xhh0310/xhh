# Dense Academic Figures and Slides

## Sort the inputs before designing

- Separate style references from actual figures before you lay out anything. Style references set palette, density and typography only, while actual structure diagrams, screenshots and result plots are content the user expects to see embedded as supplied.

- Embed every actual figure the user supplied for the piece, at its original aspect ratio. Never squash, stretch or crop away its content to fit a slot, and never replace it with your own cleaner redraw, decorative icon or invented plot.

- Enlarge the slot, rebalance the layout or split the content when an actual figure would be illegible at the planned size. Tell the user it is illegible and ask before substituting anything, because a legible substitute the user did not supply reads as a different result.

- Measure each image's native width and height before placing it, then place it with a contain fit inside its slot. Verify the placed width-to-height ratio still matches the native ratio wherever the format lets you check it.

## Plan the fill before building

- Carry every constraint from earlier rounds into each revision at the same time. Fixing blank space with full colour fills, adding figures until text stops dominating, or densifying until text overflows just trades one correction for the next.

- Sketch the page or slide as a grid of regions and assign substantive content to every region before building. Count the white interior of a half-empty box as blank space, not as filled area, because that is how it reads on the page.

- Fill with substance drawn from the source material, such as inputs, process steps, outputs, formulas, parameters, constraints, metrics and evidence boundaries.

- Keep text the dominant element and figures in a supporting role when the user asks for that balance, roughly seventy percent text to thirty percent figures on a one-page framework figure. Check the balance again after adding figures, since each added figure moves it.

- Keep margins, gutters and inter-module gaps to the minimum the arrows and labels need. Put signal names and parameter tags in the gaps instead of leaving them empty.

- Choose each slide's layout from its own image shapes and text amount instead of forcing one card structure across the deck. A wide diagnostic figure, a tall screenshot and a text-only argument each want a different arrangement.

- Write substantial text on every slide when the user asks for a full deck, expanding each point with its mechanism, numbers and caveats from the source. Sparse bullets on a dense-looking slide still count as too little text.

- Follow the user's template and inclusion instructions exactly when they supply them, including what to leave out. Wait for approval of the outline first when the user asks to see the plan before building.

## Match the academic look

- Take the palette from the user's reference figures, usually light low-saturation pastel accents on a colourless white background with unfilled base frames and pale outlines.

- Avoid the generated look of rainbow pastel cards, coloured label strips, uniform rounded corners and icon rows. Prefer plain academic typography, thin rules, straight edges and figure captions in the style of a journal or thesis figure.

- Keep one clear main line through the piece, with side paths such as feedback and fallback visibly subordinate. Use arrow weight and placement to rank the paths rather than colour alone.

## Render, inspect and iterate before delivering

- Render the actual output file to images and look at it before delivering, at full size and in zoomed crops of each region or slide. Check for blank patches, text overflowing or clipped by its box, text under figures, overlapping labels and distorted images.

- Shrink and blur a copy of the render as a squint test. The main line and overall structure must stay readable at that size while detail recedes, and if they do not, strengthen the main path instead of adding more detail.

- Iterate on your own until every check passes, then deliver one best version. When the user asks for a timed run of self-iteration, use the time for several build and inspect rounds and compare the candidates before choosing.

- Claim the piece is checked, blank-free or the best version only after the rendered inspection actually shows it. Repeated unchecked claims that the user then falsifies cost more trust than one honest note about what still needs work.

- Rebuild from scratch when the layout itself is the problem and the user has said to redo it. Patching a rigid or sparse layout round after round preserves the flaw that drew the correction.

- Deliver a one-page figure as an editable vector file such as SVG plus a PDF of the same version, so the user can both revise it and drop it into a document unchanged.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for the user's actual figures up front when a framework figure or results deck would otherwise rely on redrawn substitutes. Real diagnostic plots carry evidence that a tidy schematic cannot.

- Offer a print variant such as a monochrome version only after the main version passes inspection. Variants multiply the checking work and do not fix a layout that is not yet right.
