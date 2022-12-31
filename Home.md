# Intro
map key is a library of functions designed to extend [ReMapper](https://github.com/Swifter1243/ReMapper) if you don't know what that is then im sorry but this is not the tool for you.  If you do then welcome! Map Key is designed to make otherwise tedious things easier, here are a few examples:

# Documentation
### importing
```ts
import { } from "https://deno.land/x/mapkey@0.0.4/src/exports.ts"
```
you can add classes and functions to the import just like this
```ts
import { despawner, noteFilter, lightGroup } from "https://deno.land/x/mapkey@0.0.0/src/exports.ts"
```
you can also import everything
```ts
import * as mk from "https://deno.land/x/mapkey@0.1.0/src/exports.ts"
```
this isnt recommended though, because you will have to prefix everything with `mk`

```ts
new mk.despawner()
```

## Map Versions
Note that map key is a tool for Beatmaps v3 and only supports ReMapper v3 at this time, to use a v2 version of ReMapper import from this link
```powershell
import {  } from "https://deno.land/x/enviromodder@5.0.0/src/exports.ts"
```
**There ARE broken functions in this version** but it is currently the most compatible with Beatmaps v2

if you would like to use ReMapper 3.0.0 use this link:
```powershell
import {  } from "https://deno.land/x/mapkey@0.0.3/src/exports.ts"
```

# Functions and Documentation
## despawner

despawner will take the selected environment pieces from your array and move them out of the player's sight with the capability to exclude environment pieces from your original array and completely despawn your selected environment pieces if you would rather do it that way.

### Example
```ts
const ds = new despawner("Contains", [
   "Sun",
   "Moon"
])
ds.restore = ["Moon"]
ds.hardDespawn = [
   "Track",
   "Construction"
]
ds.push();
```
this will move all environment pieces to -9999 on all axis, it will then restore the sun's original position, allowing for mass environment removal with small amounts of compensation to restore a non duplicated object's position.  Finally `despawn()` is essentially a push method
### Parameters
| Parameter        | type                        | description                                                                                                                                                                                       |
|------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `lookup`         | `rm.LOOKUP` (lookup method) | the lookup method to find your IDs to despawn and exclude                                                                                                                                         |
| `ids`            | `string[]`                  | an array of environment IDs to despawn (hint, use `"Enviornment"` and `"Contains"` to despawn an entire environment                                                                               |
| `excludes`       | `string[]`                  | exclude anything from your original array if ids (useful for bringing back small amounts of environment pieces after despawning a lot)                                                            |
| `hardDespawn()`  | `string[]`                  | set sleeted environment peice to `active = false`  |

#### AdvancedDespawner
advanced despawner is a subset class of the original despawner which allows you to select different lookup methods for each environment piece.
##### example:
```js
const ds = new advDespawner([["Sun", "Moon"], "Contains"])
ds.hardDespawn = true; //boolean
ds.push();
```
#### Params
| Param         | Type                   | description                                                               |
|---------------|------------------------|---------------------------------------------------------------------------|
| `despawn`     | [`string[]`, `LOOKUP`] | select lookup methods for multiple arrays of ids to despawn               |
| `hardDespawn` | `boolean`              | set all selected pieces to `.active = false` not allowing for farther use |
| `restore`     | [`string[]`, `LOOKUP`] | restore any peices from being despawned with position or `active = false` |

## Player Animation
`playerAnim` is a class allowing to move and rotate the player while simultaneously parenting the notes to make them follow the players movement and rotation, you can also assign extra tracks to the player or the notes, allowing for notemods and small player movements while moving the player.
### Example
```js
const anim = new playerAnim(0, 50, [
   [0, 0, 0, 0], [0, 10, 0, 0.5, "easeOutSine"], [0, 0, 0, 1, "easeInOutQuad]
])
anim.rotate = [[0, 0, 0, 0], [0, 0, 0, 1]]
anim.playerTrack = "player"
anim.noteTrack = "notes"
anim.push();
```
### Params
| Param         | Type            | description                                          |
|---------------|-----------------|------------------------------------------------------|
| `time`        | `number`        | the time to start animating the player               |
| `timeEnd`     | `number`        | the time to end the player animation                 |
| `position`    | `KeyframesVec3` | the positions to assign the player to                |
| `rotation`    | `KeyframesVec3` | the rotations to assign the player to                |
| `playerTrack` | `string`        | the extra player track to assign the player to       |
| `noteTrack`   | `string`        | the extra note track to assign the parented notes to |

## geometry material
`geoMaterial` is a class allowing to make map geometry materials and add them to a primary group of your Model Scene much faster
### example
```js
const water = new geoMaterial("water")
water.material = { shader: "BillieWater" }
water.addGroup = {
   addGroup: true,
   sceneName: scene,
   blenderMatName: "water"
   geoType: "Sphere"
}
```
### Params
| Param       | Type                                    | description                                                         |
|-------------|-----------------------------------------|---------------------------------------------------------------------|
| `name`      | `string`                                | the name of the geoMaterial name                                    |
| `material`  | `RawGeometryMaterial`                   | the material settings of the geometry object                        |
| `addGroup?` | `boolean, ModelScene, string, GEO_TYPE` | the settings for adding a primary group with your geometry material |\
## Multi Environment
`multiEnv` allows for essentially a ReMapper Environment statement which uses multiple lookup methods to select multiple environment pieces
### Example
```js
const menv = new multiEnv([
   ["Sun", "Contains"],
   ["Moon$", "Regex"]
], x => {
  x.active = false
})
menv.push();
```
### Params
| Param     | Type                       | description                                          |
|-----------|----------------------------|------------------------------------------------------|
| `ids`     | `[string, LOOKUP][]`       | the ids and lookup methods in an array for selection |
| `forEach` | `(x: Environment) => void` | the modifications for the selected pieces            |

## noteFilter
`noteFilter` is a class which allows you to filter notes between any amount of positions (x, y) or (lineIndex, lineLayer)
### Example
```js
const fil = new noteFilter(0, 10, [
   [0, 0], [0, 1], [0, 2]
] n => {
  n.animate.dissolve = [[0, 0], [1, 0.5]]
})
fil.push();
```
### Params
| Param     | Type                | description                                                |
|-----------|---------------------|------------------------------------------------------------|
| `time`    | `number`            | the time to start applying modifications to filtered notes |
| `timeEnd` | `number`            | the time to stop applying modifications to filtered notes  |
| `forNote` | `(n: Note) => void` | the modifications to filtered notes                        |

## Left Right Notes
`noteSplit` is a class allowing to split the left and the right notes and applying custom data and modifications to each
### Example
```js
const LR = new noteSplit(0, 20)
LR.forNoteLeft = l => {
   l.animate.position = [[-10, 10, 0, 0], [0, 0, 0, 0.3]]
}
LR.forNoteRight = r => {
   r.animate.position = [[10, 10, 0, 0], [0, 0, 0, 0.3]]
}
LR.push();
```
### Params
| Param          | Type                | description                                             |
|----------------|---------------------|---------------------------------------------------------|
| `time`         | `number`            | the time to start applying modifications to split notes |
| `timeEnd`      | `number`            | the time to stop applying modifications to split notes  |
| `forNoteLeft`  | `(n: Note) => void` | the modifications to left notes                         |
| `forNoteRight` | `(n: Note) => void` | the modifications to right notes                        |


# Unfinished
Filters, LaserGroup, filters, constants