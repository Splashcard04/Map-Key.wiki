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
