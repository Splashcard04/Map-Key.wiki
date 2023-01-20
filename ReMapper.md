# Intro
Map key is a library of functions designed to extend [ReMapper](https://github.com/Swifter1243/ReMapper) if you don't know what that is then im sorry but this is not the tool for you.  If you do then welcome! Map Key is designed to make otherwise tedious things easier, here are a few examples:

# Documentation
### importing
A basic import statement for Map Key looks like this:
```ts
import { } from "https://deno.land/x/mapkey@0.1.0/src/exports.ts"
```
You can add classes and functions to the import just like this:
```ts
import { despawner, noteFilter, lightGroup } from "https://deno.land/x/mapkey@0.1.0/src/exports.ts"
```
You can also import everything like this:
```ts
import * as mk from "https://deno.land/x/mapkey@0.1.0/src/exports.ts"
```
this isnt recommended though, because you will have to prefix everything with `mk`.

```ts
new mk.despawner()
```

## Map Versions
Note that map key is a tool for Beatmaps v3 and only supports ReMapper v3 at this time, to use a v2 version of ReMapper import from this link:
```ts
import {  } from "https://deno.land/x/enviromodder@5.0.0/src/exports.ts"
```
**There ARE broken functions in this version** but it is currently the most compatible with Beatmaps v2

If you would like to use ReMapper 3.0.0 use this link:
```ts
import {  } from "https://deno.land/x/mapkey@0.1.0/src/exports.ts"
```

# Functions and Documentation
## Despawner

Despawner will take the selected environment pieces from your array and move them out of the player's sight with the capability to exclude environment pieces from your original array and completely despawn your selected environment pieces if you would rather do it that way.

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
This will move all environment pieces to -9999 on all axis, it will then restore the moon's original position, allowing for mass environment removal with small amounts of compensation to restore a non-duplicated object's position.
### Parameters
| Parameter        | type                        | description                                                                                                                                                                                       |
|------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `lookup`         | `rm.LOOKUP` (lookup method) | the lookup method to find your IDs to despawn and exclude                                                                                                                                         |
| `ids`            | `string[]`                  | an array of environment IDs to despawn (hint, use `"Enviornment"` and `"Contains"` to despawn an entire environment                                                                               |
| `excludes`       | `string[]`                  | exclude anything from your original array if ids (useful for bringing back small amounts of environment pieces after despawning a lot)                                                            |
| `hardDespawn()`  | `string[]`                  | set sleeted environment peice to `active = false`  |

#### AdvancedDespawner
Advanced despawner is a subset class of the original despawner, allowing you to select different lookup methods for each environment piece.
##### example:
```js
const ds = new advDespawner([[["Sun", "Moon"], "Contains"], [["t\\.\\[\\d+\\]\\w+Place$"], "Regex"]])
ds.hardDespawn = true; //boolean
ds.push();
```
#### Params
| Param         | Type                   | description                                                               |
|---------------|------------------------|---------------------------------------------------------------------------|
| `despawn`     | `[string[], LOOKUP][]` | select lookup methods for multiple arrays of ids to despawn               |
| `hardDespawn` | `boolean`                | set all selected pieces to `.active = false` not allowing for farther use |
| `restore`     | `[string[], LOOKUP][]` | restore any peices from being despawned with position or `active = false` |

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

## Geometry material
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

## Laser Group
laser group allows you to add a primary group of your model scene with customizable lightID and type
### Example
```ts
const group = new laserGroup(new Environment("LightingWithTarget", "EndsWith"))
group.amount = 12
group.blenderMatName = "Lightning"
group.lightID = 101
group.lightType = 0
group.addGroup = {
   true,
   scene
}
```
This one can get a little confusing so let me explain - this will add a primary group to your scene with customizable lightID, lightType and blender material name.  This will help you with lighting your lasers by adding a number after your material ie: `Lighting1` which will be assigned to the 1st available interval to your assigned lightID meaning you no longer have to guess which light is which.
### Params
| Param            | Type                           | description                                                              |
|------------------|--------------------------------|--------------------------------------------------------------------------|
| `object`         | `GroupObjectTypes`             | the object (laser) of your added group, Environment or geometry          |
| `ammount`        | `number`                       | the amount of lasers placed in blender with the material name            |
| `blenderMatName` | `string`                       | the name of the material assigned in blender (without the added numbers) |
| `lightID`        | `number`                       | the minimum light id of the 1st laser                                    |
| `lightType?`     | `number`                       | the light type of the assigned lasers                                    |
| `addGroup?`      | `{boolean, ModelScene, Vec3?}` | add as a primary group?, scene name, transform for object                |

## Filters
Filters are functions similar to `notesBetween` allowing you to filter environment and geometry pieces based on certain properties.
### Geometry filter
```ts
filterGeometry(
   "track",
   "sickTrackBruh",
   x = > {
      x.position = [0, 0, 0]
   }
)
```
This will filter geometry with track `"sickTrackBruh"` and assign it to position `[0, 0, 0]`
### Params
| Param      | Type                           | description                                    |
|------------|--------------------------------|------------------------------------------------|
| `property` | `GEO_FILTER_PROPS`             | the property to filter your geometry with      |
| `value`    | `number[] \| string \| number` | the value to filter your geometry with         |
| `forEach`  | `(x: Geometry) => void`        | the modifications to filtered Geometry objects |
### Environment filter
```ts
filterEnvironment(
   "track",
   "lessSickTrackBruh",
   x => {
      x.position = [0, 1, 0]
   }
)
```
This will filter environment pieces with track `"lessSickTrackBruh"` assigning them to position `[0, 1, 0]`
### Params
| Param      | Type                           | description                                       |
|------------|--------------------------------|---------------------------------------------------|
| `property` | `ENV_FILTER_PROPS`             | the property to filter your environment with      |
| `value`    | `number[] \| string \| number` | the value to filter your environment with         |
| `forEach`  | `(x: Environment) => void`     | the modifications to filtered environment objects |

## Shape generator
Shape generator will make a shape with customizable sides, radius, position, scale and rotation.
### Example
```ts
const tri = new shapeGenerator("water")
tri.sides = 3
tri.radius = 6
tri.position = [0, 0, 10]
tri.scale = [1, 1, 1]
tri.rotation = [0, 0, 0]
tri.innercorners = true
tri.push()
```

### Params
| Param          | Type      | description                                                                              |
|----------------|-----------|------------------------------------------------------------------------------------------|
| `material`     | `string`  | the map geomaterial of your shape                                                        |
| `sides`        | `number`  | the number of sides of the shape                                                         |
| `radius`       | `number`  | the radius of the shape                                                                  |
| `position`     | `Vec3`    | the position of the shape                                                                |
| `scale`        | `Vec3`    | the scale of the shape                                                                   |
| `rotation`     | `Vec3`    | the rotation of the shape                                                                |
| `innercorners` | `boolean` | Changes the way that corners are joined. Triangles look better (imo) with inner corners. |
| `track`        | `string`  | the track to assign the shape to                                                         |
| `iterateTrack` | `boolean` | Changes the track value for each piece of the shape                                      |

## Builders
Builders are essentially an alternative syntax for compatible classes, using custom types to allow for named parameters.
### despawnerBuilder
```ts
new despawnerBuilder({
   lookup: "Contains",
   ids: [
      "Environment"
   ],
   restore: [
      "BackLasers"
   ]
}).push();
```
#### Params
| Param          | Type       | description                        |
|----------------|------------|------------------------------------|
| `lookup`       | `LOOKUP`   | the lookup method to select pieces |
| `ids`          | `string[]` | the ids to despawn                 |
| `hardDespawn?` | `string[]` | the ids to set to `active = false` |
| `restore`      | `string[]` | the ids to prevent from despawning |

### Material Builder
```ts
new materialBuilder({
   name: "water",
   material: { shader: "WaterfallMirror" },
   addGroup = {
       addGroup: true,
       sceneName: scene,
      blenderMatName: "water",
      geoType: "Sphere"
   }
}).push();
```
#### Params
| Param       | Type                                    | description                                                                  |
|-------------|-----------------------------------------|------------------------------------------------------------------------------|
| `name`      | `string`                                | the name of the created matreal                                              |
| `material`  | `RawGeometryMaterial`                   | the material settings of the geometry                                        |
| `addGroup?` | `boolean, ModelScene, string, GEO_TYPE` | add a primary group?, model scene name, blender material name, geometry type |
### note filter builder
```ts
new noteFilterBuilder({
   positions: [[0, 0], [0, 1], [0, 2]],
   time: 0,
   timeEnd: 10,
   forNote: n => {
      n.animate.dissolve = [[0, 0], [1, 0.5]]
   }
}).push();
```
#### Params
| Param       | Type                 | description                                                |
|-------------|----------------------|------------------------------------------------------------|
| `positions` | `[number, number][]` | the selected positions to filter to                        |
| `time`      | `number`             | the time to start applying modifications to filtered notes |
| `timeEnd`   | `number`             | the time to stop applying modifications to filtered notes  |
| `forNote`   | `(n: Note) => void`  | the modifications to apply to filtered notes               |

### note path builder
```ts
new notePathBuilder({
   time: 10,
   timeEnd: 20,
   left: l => {
      l.animate.dissolve = [[0, 0], [0, 0.5]]
   }
   right: r => {
      r.animate.dissolve = [[0, 0], [0, 0.5]]
   }
})
```
#### Params
| Param      | Type                | description                                                     |
|------------|---------------------|-----------------------------------------------------------------|
| `time`     | `number`            | the time to start applying custom data to left and right notes  |
| `timeEnd`  | `number`            | the time to stop applying modifications to left and right notes |
| `forLeft`  | `(l: Note) => void` | the modifications to apply left notes                           |
| `forRight` | `(r: Note) => void` | the modifications to apply to right notes                       |
### Player anim builder
```ts
new playerAnimBuilder({
   time: 0,
   timeEnd: 10,
   position: [[0, 0, 0, 0], [0, 10, 0, 1]
}).push();
```
#### Params
| Param          | Type            | description                                    |
|----------------|-----------------|------------------------------------------------|
| `time`         | `number`        | the time to start the player animation         |
| `timeEnd`      | `number`        | the time to stop the player animation          |
| `position?`    | `KeyfamesVec3`  | the position animation of the player animation |
| `rotation?`    | `KeyframesVec3` | the rotation animation of the player animation |
| `playerTrack?` | `string`        | the extra track to assign the player to        |
| `noteTrack?`   | `string`        | the extra track to assign the notes to         |
### Shape builder
```ts
new shapeBuilder({
   material: "water", // map geomaterial
   sides: 6,
   radius: 3,
   position: [0, 0, 0],
   scale: [1, 1, 1],
   rotation: [0, 90, 0]
}).push();
```
### Params
| Param          | Type      | description                                                                              |
|----------------|-----------|------------------------------------------------------------------------------------------|
| `material`     | `string`  | the map geomaterial of your shape                                                        |
| `sides`        | `number`  | the number of sides of the shape                                                         |
| `radius`       | `number`  | the radius of the shape                                                                  |
| `position`     | `Vec3`    | the position of the shape                                                                |
| `scale`        | `Vec3`    | the scale of the shape                                                                   |
| `rotation`     | `Vec3`    | the rotation of the shape                                                                |
| `innercorners` | `boolean` | Changes the way that corners are joined. Triangles look better (imo) with inner corners. |
| `track`        | `string`  | the track to assign the shape to                                                         |
| `iterateTrack` | `boolean` | Changes the track value for each piece of the shape                                      |
## Constants
Map Key offers a variety of constants ranging from environment IDs to light types for ReMapper's dumb lightType system.
### Environment IDS
```ts
const env = new Environment(Env.gaga.Lightning, "Regex")
```
All environment constants will use regex just like ReMapper's.
### Colors
```ts
const note = new Note()
note.color = colors.pink
```
Map Key offers color constants compatible with the RGB function (0 - 255) and with normal Beat Saber colors compatible with ReMapper.
### lightTypes
```ts
const light = new Environment("FrontLaser$", "Regex")
light.lightType = lightTypes.ringLights // returns 1
```
Light types will help with the cross between numbers and light lane names in ReMapper.