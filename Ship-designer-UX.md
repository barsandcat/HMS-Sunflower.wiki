UX in other games:

* HighFleet: click to select part, click to drop part, shit click to drop part, but keep selection. Drag and drop already placed parts. Box select group of parts. You can shift click with group to paint with it.
* Besiged: click to select part, click to attach part, until other part is selected. There is not drag mode.
* KSP: click to select part, click to attach part. You can drag and drop, including sub tree. Alt+click to copy subtree.
* Miro: click to select tool, click to apply tool. Some tools are work like brushes. Select part - automatically context menu appears. You can drag and drop placed elements.

* Hover over stats display both in menu and over placed parts

Part browsing:
 * Select for placement
 * Researching part stats

Notes:
* HighFleet: dropped parts get in the way. Controls are not obvious at all
* KSP and besiged node based editors not a grid one like I need.
* You actually need to see statistics for targets you are optimizing for:
  * Center of mass and center of trust
  * TWR
  * Alpha strike
  * Sustained rate of fire
  * Dead zones
  * Power balance
  * Ammo consumption and supply balance
  * Remaining budget
  * Utility connection groups
  * Load bearing structure connections
  * Running distance to the bridge

Copy selected parts vs color pick selection - difference is in what happens when you click to place - return to normal mode or not. I think better to not, in this way copy functionality becomes color pick functionality.

Hierarchical filtering
 * Offensive
   * Guns
   * Missiles
 * Utilities

Perk filtering
 * Height
 * Size
 * Turret
 * Manned
 * Ammo type/caliber

Sorting by stats
 * Tracking speed
 * RPM
 * Thrust
 * Power generation
 * Cost
 * Mass


Use cases:
* You can select part attached to the ship, drag it to detach and drop it to reattach at new place.
* You can flip and rotate selected part or dragged part, and short cuts to do so are visible right above cursor.
* You can box select or shit click, ctrl click, or double click select multiple parts. Drag them and rotate flip them as one part.
* You can select multiple parts and copy them, so you can click and paste them
* There is context menu above selected parts with button for copy.
* You can place parts and the snap to the grid, even if not attached to other parts. You can drop part between two separate parts and they will connect.
* You can drop parts on top of other parts, the will be rendered as not attached.
* You can browse parts by category, filter parts and sort parts by metrics
* You can inspect parts both in shop and placed for their detailed stats
* You can zoom out and pan
* You can place parts even if you are out of budget
* You can simultaneously see how module is post-processed and see where valid for connections and what kind of connections edges are
* You can see how module and neighboring modules will look after post processing just buy hovering module, and not needing to place it

How do you render your parts?
 * You can render models to textrue and use textures in editor
 * Highlighting edges shader: https://forums.unrealengine.com/t/is-it-possible-to-create-a-custom-wireframe-shader-material-in-unreal-5-that-only-mostly-renders-quads-and-not-triangles-like-in-this-unity-engine-shader-example/848990
 * You can have multiple textures per module - for each view mode if needed.

