# Intro
map key is a library of functions designed to extend [ReMapper](https://github.com/Swifter1243/ReMapper) if you don't know what that is then im sorry but this is not the tool for you.  If you do then welcome! Map Key is designed to make otherwise tedious things easier, here are a few examples:

**despawning environment pieces**
**base ReMapper**
```ts
const piece1 = new Environment("Building$", "Regex")
peice1.position = [-9999, -9999, -9999]
peice1.push

const piece2 = new Environemnt("Track$", "Regex")
piece2.position = [-9999, -9999, -9999]
piece2.push();
```
**with Map Key**
```ts
new despawner("Regex", [
    "Building$",
    "Track$"
])
```
**moving the player**
**with base ReMapper**
```ts
new CustomEvent(0).assignPlayerToTrack("player").push();

const track = new CustomEvent(0).animateTrack()
track.animate.position = [[0, 0, 0, 0], [0, 10, 0, 0.5], [0, 0, 0, 1, "easeOutQuad"]]
track.push();

new CustomEvent().assignTrackParent(["notes"], "player").push();

notesBetween(0, 10, n => {
   n.customData.track = "notes"
})
```
**with Map Key**
```ts
new PlayerAnim(0, 10).position([[0, 0, 0, 0], [0, 10, 0, 0.5], [0, 0, 0, 1, "easeOutQuad"]])
```
# Documentation
there are 2 similar ways to call these functions, one using const and one not, each function will be documented here
**option 1**
```ts
new despwner("Contains", [
   "Environment"
]).exclude([
   "Lighting",
   "Auroras"
])
```
**option2**
```ts
const des = new despawner("Contains", [
   "Environment"
])
des.exclude([
   "Auroras",
   "Lightning"
])
```
these 2 choices will apply to almost all of the functions here, for any that it doesn't I'll say that in the documentation for the function
# Documentation
### importing
```ts
import { } from "https://deno.land/x/mapkey@0.0.0/src/exports.ts"
```
you can add classes and functions to the import just like this
```ts
import { despawner, noteFilter, lightGroup } from "https://deno.land/x/mapkey@0.0.0/src/exports.ts"
```
you can also import everything
```ts
import * as mk from "https://deno.land/x/mapkey@0.0.0/src/exports.ts"
```
this isnt recommended though, because you will have to prefix everything with `ml`
```ts
new ml.despawner()
```
### despawner

```ts
const des = new despawner("Contains", [
   "Environment"
])
des.exclude([
   "Towers",
   "Auroras"
])
```

despawn will take the selected environment pieces from your array and move them out of the player's sight with the capability to exclude environment pieces from your original array and completely despawn your selected environment pieces if you would rather do it that way.
#### Parameters
| Parameter        | type                        | description                                                                                                                                                                                       |
|------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `lookup`         | `rm.LOOKUP` (lookup method) | the lookup method to find your IDs to despawn and exclude                                                                                                                                         |
| `ids`            | `string[]`                  | an array of environment IDs to despawn (hint, use `"Enviornment"` and `"Contains"` to despawn an entire environment                                                                               |
| `.excludes()`    | `string[]`                  | exclude anything from your original array if ids (useful for bringing back small amounts of environment pieces after despawning a lot)                                                            |
| `.hardDespawn()` | void                        | set all selected environment pieces to `active = false` rather than moving them out of the player's sight, note that you can not use the environment piece duplicated or not if this is initiated |

### playerAnim
```ts
new playerAnim(0, 100).position([[0, 0, 0, 0], [0, 0, 100, 1, "easeInSine"]]).rotation([[0, 0, 0, 0], [0, 90, 0, 1])//please dont rotate in player movement
```
playerAnim **will animate the player and the notes together** so no need for an extra parent track to assign to the notes, you can move and rotate the player with any amount of keyframes.
#### Parameters
| Parameter     | type            | description                                                      |
|---------------|-----------------|------------------------------------------------------------------|
| `time`        | number          | the time to start the player movement                            |
| `timeEnd`     | number          | the time to end the player movement **not the same as duration** |
| `.position()` | `KeyframesVec3` | the position keyframes for the player track                      |
| `.rotation()` | `KeyframesVec3  | the rotation keyframes for the player track                      |
### geoMaterial
```ts
new geoMaterail("water", {
    shader: "BaseWater"
}).addGroup({
    scene,
    "water",
    "Cube"
})
```
geoMaterial will add a customizable preset geometry material to your map.geoMaterials field. This class can add the current, you will have to use a new function for each, but an update is planned where an array of materials is used so that you can create all of your materials as easily as possible.  GeoMaterials allows you to construct a material just like you do in rm but also allows for an option to add to a primary group of your ModelScene.
#### Parameters
| Parameter            | type                    | description                                                    |
|----------------------|-------------------------|----------------------------------------------------------------|
| `name`               | string                  | the name of your created geometry material                     |
| `material`           | {}                      | the material properties of your material                       |
| `.addGroup()`        | {}                      | add a primary group for the created material                   |
| `.addGroup() params` | ======================= | ============================================================== |
| `sceneName`          | `ModelScene` \| rawText | the name of your ModelScene to add the primary group to        |
| `blenderMatName`     | string                  | the name of your material in blender                           |
| `type`               | `GEO_TYPE` \| string    | the type of geometry to add to your group (cube, sphere, ect.) |
## ModelScene Utils
### lightGroup
```ts
new lightGroup(
   new Environment("Aurora$", "Regex"),
   15,
   [1, 1, 1]
).sceneName(scene).matName("aurora").lightIDMin(100).lightType(0)
```
this one can get a little confusing so ill explain it better here, this will add a primary group of any light object to a scene of your choosing with customizable lightID, lightType and blender material name.  With the blender material name you will need to add to the end, that number will determine the lightID for the placed light, for example a laser with material `matname1` would have light id based on your lightID min so `lightIDmin + number after blender material = lightID` in this case my id would be 101.
### Parameters
|  Param         | Type          | description                                              |
|----------------|---------------|----------------------------------------------------------|
| `object`       | `ModelObject` | the environment/ geometry piece of your light            |
| `amount`       | integer       | the amount of the specified object                       |
| `scale?`       | Vec3          | the scale offset of your object (for environment pieces) |
| `.sceneName()` | `ModelScene`  | The name of your ModelScene                              |
| `.matName()`   | string        | the name of your material for this object in blender     |
| `.lightIDMin`  | integer       | the minimum lightID of your model lasers                 |
| `.lightType()` | integer       | the light type (lane) to light your model lasers with    |
### Note Filter
```ts
new noteFilter(0, 50, n => {
   n.NJS = 6;
   n.animate.dissolve = [[0, 0], [1, 0.5]]
   n.animate.dissolveArrow = [[0, 0], [1, 0.5]]
}).positions([
   [0, 0], [0, 1]
])
```
This class is fairly self explanatory, it will take any specified note positions and apply custom data to them.
#### Params
|  Param         | Type        | description                                     |
|----------------|-------------|-------------------------------------------------|
| `timeStart`    | number      | the time to start applying customData           |
| `timeEnd`      | number      | the time to stop applying the custom data       |
| `forNote`      | `n: (Note)` | the note passing (`n=>`) and custom data (`n.`) |
| `.positions()` | number[[]]  | the positions to select and apply               |
### noteSplit
```ts
new noteSplit(0, 50).left(l => {
   l.NJS = 6;
   l.animate.dissolve = [[0, 0], [1, 0.5]]
   l.animate.dissolveArrow = [[0, 0], [1, 0.5]]
   l.animate.position = [[-10, 10, 0, 0], [0, 0, 0, 0.3, "EaseOutSine", "SplineCatlumRom"]]
}).right(r => {
      l.NJS = 6;
   l.animate.dissolve = [[0, 0], [1, 0.5]]
   l.animate.dissolveArrow = [[0, 0], [1, 0.5]]
   l.animate.position = [[10, 10, 0, 0], [0, 0, 0, 0.3, "EaseOutSine", "SplineCatlumRom"]]
})
```
This will split your notes into 2 groups: left and right.  You can apply custom data to each of these making note paths very easy
#### Params
|  Param      | Type         | description                                                        |
|-------------|--------------|--------------------------------------------------------------------|
| `timeStart` | number       | the time to start applying customData                              |
| `timeEnd`   | number       | the time to stop applying the custom data                          |
| `.left()`   | `for note L` | the note passing (`l=>`) and custom data (`l.`) for the left note  |
| `.right()`  | `for note R` | the note passing (`r=>`) and custom data (`r.`) for the right note |
## Other Functions
### rgb
```ts
const note = new Note(0, 10)
note.color = rgb([255, 255, 255, 1])
note.push()
```
rgb will let you use 0 - 255 color values rather than 0-1 which are still beat saber compatible.
#### Params
|  Param | Type   | description                                |
|--------|--------|--------------------------------------------|
| `r`    | number | the red value to be / 255                  |
| `g`    | number | the green value to be / 255                |
| `b`    | number | the blue value to be / 255                 |
| `a`    | number | the alpha value which **will not** be /255 |
### All Between
```ts
allBetween(true, 0, 10, a => {
   a.animate.definitePosition = [[0, 0, 0, 0], [0, 10, 10, 1, "splineCatlumRom"]]
})
```
this will select all notes (notes, chains, arcs) with an option to also select walls and apply custom data to them
#### Params
|  Param         | Type       | description                                                         |
|----------------|------------|---------------------------------------------------------------------|
| `includeWalls` | boolean    | does the statment include walls?                                    |
| `timeStart`    | number     | the time to start applying custom data                              |
| `timeEnd`      | number     | the time to start applying custom data                              |
| `forAll`       | `a => all` | the passing (`a=>`) and custom data (`a.`) for the selected objects |

Thank you for using map-key, bye bye :)