## Minimal list:
- Landing gear 2x2
- Bridge 3x3
- Static missile 2x4
- Dynamic gun 4x4
- Static engine 2x3
- Dynamic engine 3x3
- Quarters 3x4
- Fueltank 3x9
- Generator 3x4
- Magazine 2x3

## Part structure

Part is constructed of cells: this is easy to grasp and helps with rotation of part.

Since corridors have to be one tree, they have to be more common connection type.

Cell type:
 - Impassable
 - Corridor: Corridors have to be connected to bridge. Parts without corridor connections are not hermetic. Corridors are battle space and repair space.
 - Corridor with utilities: Utilities form its own networks. Parts not connected to any utility network have no light. They connect power, fuel and ammo sources and users.
 - Functional room with specific type
Edge between cells:
 - Wall/floor/ceiling - must separate different room types
 - None
 - Load bearing wall/floor/ceiling: You do not have to connect parts load bearing walls - but then this module becomes a leaf. Nothing else can be connected to leaf module. 
 - External armor

Interaction points:
 - Doors
 - Ladders
 - Equipment

Load bearing root node:
 - Node in the module that if lost connection to load bearing walls will cause module to snap off

I would like structure of the part to be defined once, not like 4 times for each of it possible orientations. This means that doors/hatches/ladders need to placed as post processing step.

## Part post processing

Algorithm for post processing connection of parts.
 - If unconnected load bearing wall separates different room types, degrade it to wall, other wise remove it.
 - Merge same room types between parts - remove walls
 - Each room (not part) has to have 1 door connection with each neighboring room
 - Build navigation in each room
  - Connect all doors and action points with shortest path
  - Glue together path that run closely
 - Replace non functional rooms of certain size in 3 dimensions with specific render.
 - Smoothing out:
   - Cutting: of corner of cell, or cutting off half diagonally
   - Filling: inserting cutoff corner, or entire slope

### Smoothing algorithm:
  - Mark edges as:
    - outside - belongs to one cube
    - flat - belongs to 2 cubes
    - inner - belongs to 3 cubes or to 2 diagonal cubes
    - invisible - belongs to 4 cubes

Possible outputs:
 - 6 sides connected - 0 outside edges
 - 5 sides connected - 0 outside edges
 - 4 sides connected - 1 outside edge
 - 3 sides connected - 3 outside edges - corner cut
 - 2 sides connected - 5 outside edges
 - 1 side connected - 8 outside edges
 
Fill inner edges, cut outside edges
 - if you need to cut one edge - that is slope
 - if you need to cut 3 - cutoff corner

Ambiguous cases:
   
Problem with smoothing - when you have an entire edge of big cube - you will be able to cut off only corners. But it is preferable to cut an entire edge, is int it? And that is possible only if you are looking not at single cube, but at entire shape...

We can not merge stuff between parts - this will make destruction per part impossible.

## Z Dimensions of part

Cells are used for part z dimension as well. Cells in Z dimension share same room type as in base layer.

Minimal Z dimension of part is 0, and it will have central cell - one we blueprint and run and calculate stuff with. Plus back and front cells - for rounding off connections in 3d. When switching to inside view of the ship you see only central layer and back cells, front cell is hidden - basically you cut ship. 

Parts can have extra Z dimension - for turrets - minimal is 1. That means that in addition to 3 cells of depth, they have 2 more in front and 2 more in background for total of 5. You need to layers for same reason - to smooth out transitions between parts.

Highest you can go is z dimension of 2, so your turrets can clear other turrets. With total maximum depths in cells or 9

## Oversized cells
* Static, impassable - like generator itself, fuel tanks
* Turrets - have special mesh - take a space need for module to rotate. Still we need at a base layer interaction point for repairs minimum.
* Decorative - passable

Question is how do they take damage?

Actually it is simple.
 * Armor, load bearing wall, and walls take on damage
 * Utility corridors take on damage of explosions
 * Ladder take damage from explosions
 * Functional cells take damage

Can we put this many geom collections into cluster union?

Can we put only load bearing walls into cluster union, and attach rest of elements to them?

We still can process damage per part. Resolution per cell is probably overkill. Only issue is - destroyed part leaves nothing behind!

# Ship part format

JSON - best support in the engine.

Arrays [] preserver order.



    {
      "type": "gun",
      "gun":
      {
      }
      "specs":
      {
         "mass": 100,
         "cost": 100,
         "turret": 
      }
      "model":
      {
      }
      "cells":
      [
        [ {}, {"type": "LB"}, {"type": "Corridor" } ],
        [ {}, {"type": "Root"}, {"type": "LB"} ],
        [ {}, {}, { "type": "} ]
      ]
    }


What to do with oversized cells?

You can have only one special render per part - so you do not need to reference it.

For static you need 2 renders - inside and outside part.

For turret you need 2 inside, outside + turret itself.

For turret you need some kind of handle to show center of rotation.

You actually need specs block!

Oversized cells better be squareish - this will make post-processing and damage calculations simpler.

Oversized cells have to traversable.

This means that oversized cells are subject to post-processing - adding floors and ladders.

How do we define format that enforces this requirements? 
We have subset of cells that are special - they are subject only to partial post-processing - navigation and wall placement\degradation. 
They have to define root of the module for loadbearing walls.

Since we need to layout cells inside oversized cell - there is no point in specifying size as separate field.

So cells have to be marked as part of oversized cell.

So if we need to postprocess and navigate inside oversized cell - we can actually say that special geometry does not touch inside layer, only outside layers. 

I.e. interaction point is actually like a door into player facing wall - that is part of special geometry render.

How do we define root for loadbearing walls?

Answer actually in the way we will store such data in memory!

How would you go about it?

Well we would need full graph for walls! Including capability to go diagonally!

We will need format for fully processed ship as well. Should it be different?

* Probably yes. They server different purposes. Like for example processed ship will have all modules linked up - it does not need rarity info for rewards screens, or stats summary for editor, or lore description.

* Well each part is actually like mini-ship in it own right - you can derive all the stats from it

* No we do not need diagonals in our parts - we need to focus on part functionality - on it core. 

What about format for saved ship in editor? That one should only save part references and their positions - i.e. only stuff that player have decided to do. We need that info - because editor will operate on parts and their boundaries.

Finally we need ship format for saves - with current damage status. Damage status can be as extra field on fully intact ship. With all subsystems statuses as well. With module statuses as well - direction of turret orientations, inertial, thrust etc. If we allow saves mid fight that it, which we porbably should not.

So ship part format  should be some thing that editor panel works with, reward screen works with, and finally ship layout to work with.

Editor does not save ship in its post processed form, it saves it just in form of parts with their transforms. Post processing is separates step, that does have cache. That means that ship save should have a some kind of crc\hash attached to it to detect when ship needs new post process, or local cache can be used.

Finally - ship processing is happening in 3d as well. But for the rest of the game it does not matter. Well may be for destruction, and for projectiles and animations and vfx id does matter, but for game play - it should not.

Would be nice if after post processing all 3d structure would have been removed.







