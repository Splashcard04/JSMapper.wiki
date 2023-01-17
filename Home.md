# JSMapper
![untitled](https://user-images.githubusercontent.com/111317032/212550210-99e92ce4-ef56-4a60-85f5-05ae330e8d9c.png)

# Notes and FAQs
* JSMapper is intended for users with little to medium amounts of coding experience, if you have any experience with typescript or are slightly more experienced in coding, I would recommend [ReMapper](https://github.com/swifter1243/remapper)
## Prequesites
* You must have [Node.js](https://nodejs.org/) installed
* it is heavily suggested to have [Visual Studio Code](https://code.visualstudio.com) installed

# Getting Started
first, right click on your map folder and click `open with code`

in vsc (visual studio code) go to terminal -> new terminal

![image](https://user-images.githubusercontent.com/111317032/212730656-bcaabaf1-dd43-4a36-a862-746e2b90f429.png)

then run 
```powershell
npm i splashcard_jsmapper
```
this will install the main js file to your node modules directory in your map. 
now create a new `.js` file and call it `script.js`

![image](https://user-images.githubusercontent.com/111317032/212731247-25de1fb2-bba5-4878-9e88-7c20b8570ff7.png)

in the script, write
```js
const { Map } = require(`splashcard_jsmapper`)
```
going forward with scripting, you can add other features to your script by adding them to the curly braces
```js
const { Map, cinemaScreen, Wall, Environment, lookup, lightEvent } = require(`splashcard_jsmapper`)
```
# Start Scripting
 ## Initializing a map
 ```js
 const eyelids = new Map("ExpertPlusLawless.dat", "ExpertPlusStandard.dat")
 ```
 
## Writing data to a map
**After** all of your changes (function and class calls and the such) put at the end
```js
eyelids.save()
```
remember that you can replace the map variable, eyelids just happens to be the name of my map

## Map Config
```js
eyelids.config({
    beatmapCharachter: charachter.Standard,
    require: [
        "Chroma",
        "Noodle Extensions"
    ],
    settings: {
        disableChroma: false,
        mirrorQuality: 3
    }
})
```
* for config you will have to specify a beatmap character to push your settings / requirements to, a beatmap character is the `Standard` in `ExpertPlusStandard` and the `Lawless` in `ExperetPlusLawless` and the such, there is also a constant for standard and lawless characters called `character` which is shown used above.
### Requirements
you can add a requirement with the map config method, `require: []`, all contents of this array will be added to the requirements array in the info file
### Suggestions
suggestions are similar to requirements, you can use the map config method `suggest: []` and all contents of this array will be added to the suggestion array for your difficulty
### Settings
you can also add heck settings to your map
```js
eyelids.config({
    beatmapCharachter: character.Standard,
    settings: {
        disableChroma: false,
        mirrorQuality: 3,
        shockwaveParticles: 1
    }
})
```
settings are contained in a set of curly brackets within the map's config method as shown above. 
#### Setting Options
`mirrorQuality`: `number 1| 2| 3` - the quality of mirror reflections in the diff

`noHud`: `boolean` - is player hud disabled for this diff?

`advancedHud`: `boolean` - is advanced hud enabled for this diff?

`bloom`: `number 0| 1` - the value of bloom in the diff

`disableEnvironmentEnhancements`: `boolean` = are Chroma environment enhancements disabled for this diff?

`smoke`: `number 0|1` - the value of smoke particles in this diff

`shockwaveParticles`: `number` - the max amount of shockwave particles in the diff

`burnMarks`: `boolean` - are saber burn mark enabled for this diff?

`disableChroma`: `boolean` - are chroma features enabled for this diff?

### Map colors
```js
map.config({
    beatmapCharachter: "Standard",
    colors: {
        left: [1, 0, 0, 1],
        right: [0, 0, 0, 0]
    }
})
```
you can set environment (light and note) color overrides by using the `color` setting in map config as shown above
# Objects 
* on each object's `.push()` statment, there is one argument titled `fake`, if this is set true - the object will be pushed to the fake array for the designated object, if false - it will be pushed to the vanilla version of its respective object.  This defaults to true.
## Notes
```js
new Note({
    time: 0,
    type: 1,
    animateColor: [
        [0, 0, 0, 0], [3, 0, 0, 1]
    ]
}).push()
```
this will create a new note at beat 0 with type 1, animating the color from black to red across its life
### Params
`time`: `number` - the beat that the not will start on

`type`: `number(0-1)` - the type (red or blue) of the note

`cutDirection`: `number(0-8)` - the direction the note is to be cut

`angleOffset`: `number` - the offset of the notes cut direction angle

`worldRotation`: `Vec3` - the world rotation of the note

`position`: `Vec2` - the x, y of the note

`njs`: `number` - the movement speed of the note

`timeOffset`: `number` - the beat offset of the note's life

`color`: `Vec4` - the static color of the note (r, g, b , a)

`track`: `string` - the track to assign the note to

`dissolve`: `Vec2 animation` - the animated dissolve of the note's body

`dissolveArrow`: `Vec2 animation` - the animated dissolve of the note's arrow

`animatePosition`: `Vec3 animtion` - the animated position of the note

`definitePosition`: `Vec3 animation` - the animated definite position of the note

`animateScale`: `Vec3 animation` - the animated scale of the note

## Wall
```js
new Wall({
    time: 10,
    duration: 13,
    color: [1, 1, 0, 1],
    animateDissolve: [
        [0, 0], [1, 1]
    ]
}).push()
```
this will create a wall at beat 0 with a duration of 13 beats, a yellow color and dissolving from 0 => 1
### Params
`time`: `number` - the beat to start the wall at

`duration`: `number` - the time in beats that the wall will last

`position`: `Vec 2` - the walls x and y position

`width`: `number` - the walls vanilla width (sale on x axis)

`height`: `number` - the walls vanilla height (scale on y axis)

`color`: `Vec4` - the chroma color of the wall

`scale`: `Vec2` - the **modded** scale of the wall ([x, y])

`worldRotation`: `Vec3` - the world rotation of the wall

`njs`: `Vec3` - the movement speed of the wall

`timeOffset`: `number` - the offset in beats from the starting wall time

`interactable`: `boolean` - if the wall can be interacted with by the player

`definitePosition`: `Vec4 animation` - the walls animated definite position

`animateRotation`: `Vec4 animation` - the rotation animation of the walls

`animateLocalRotation`: `Vec4 animation` - the individual rotation animation of the wall

`dissolve`: `Vec2 animation` - the dissolving animation of the wall

## Bomb
```js
new Bomb({
    time: 12,
    position: [1, 1],
    interactable: false
}).push()
```
this will make a bomb at beat 12 at position [1, 1] which is uninteractable
### Params
`time`: `number` - the time in beats for the bomb to start

`position`: `Vec2` - the modded position of the bobm (x, y)

`timeOffset`: `number` - the offset of the bomb's start time

`worldRotation`: `Vec3` - the world rotation of the bomb

`njs`: `number` - the movement speed of the bomb

`color`: `Vec4` - the static chroma color of the bomb

`interactable`: `boolean` - if the player can interact with the bomb

`rotation`: `Vec3` - the static rotation of the bomb

`dissolve`: `Vec2 animation` - the animated dissolve of the bomb

`animatePositon`: `Vec4 animation` - the animated position of the bomb

`definitePositon`: `Vec4 animation` - the animated **definite** position of the bomb

`scale`: `Vec4 animation` - the animated scale of the bomb

`animateColor`: `Vec5 animation` - the animated chroma color of the bomb

## Environment
```js
new Environment({
    id: "Sun$",
    lookup: lookup.regex,
    duplicate: 1,
    lightID: 100,
    lightType: 0
}).push()
```
this will duplicate everything matching "Sun$" with "Regex" lookup method with lightID 100 and light type 0

### Params

`id`: `string` - the id to lookup for this environment enhancement

`lookup`: `string` - the lookup method for this environment enhancement

`position`: `Vec3` - the position of the environment object

`scale`: `Vec3` - the scale of the environment object

`rotation`: `Vec3` - the rotation of the environment object

`duplicate`: `number` - the number of times to duplicate this environment object

`active`: `boolean` - is the environment piece active?

`localPosition`: `Vec3` - the local position of selected environment pieces

`localRotation`: `Vec3` - the local rotation of selected environment pieces

`track`: `string` - the track value of the environment piece

`lightID`: `number` - the light id of the environment piece (for lasers)

`lightType`: `number` - the light type (light lane) of the environment piece (also for lasers)
## Geometry
```js
new Geometry({
    type: "Capsule",
    material: {
        material: "InterscopeCar",
        shaderKeywords: []
    }
}).push()
```
### Params
`type`: `string` - the shape of the geometry

`material`: **{**

   `color`: `Vec4` - the color of the geometry piece

   `shader`: `string` - the shader of the geometry

   `shaderKeywords`: `string[]` - literally nobody knows what this does

   `track`: `string` - the track to assign the geometry to **which can only animate color**

**}**

`scale`: `Vec3` - the scale of the geometry piece

`position`: `Vec3` - the position of the geometry peice

`rotation`: `Vec3` 0 the rotation of the geometry piece

## Custom Events

### Animate Track
```js
new animateTrack({
    time: 0,
    track: "track",
    animatePosition: [
        [1, 1, 1, 0], [10, 10, 100 ,1]
    ]
}).push()
```
this will create an animate track starting at beat 0 named "track" animating the position
#### Params

`time`: `number` - the beat to start the animate track

`track`: `string` - the name of the created animate track

`animatePosition`: `Vec4 animation` - the position animation of the track

`animateRotation`: `Vec4 animation` - the rotation animation of the track

`animateScale`: `Vec4 animation` - the scale animation of the track

`animateDissolve`: `Vec2 animation` - the dissolve animation of the track

`animateDissolveArrow`: `Vec2 animation` - the arrow dissolve animation of the track

`animateDefinitePosition`: `Vec4 animation` - the definite position animation of the track

`animateScale`: `Vec4 animation` - the scale animation of the track

`animateColor`: `Vec4 animation` - the color animation of the track

### assignPlayerToTrack
```js
new assignPlayerToTrack({
    time: 0,
    track: "track"
}).push()
```
this will assign the player to track "track" at beat 0
#### Params
`time`: `number` - the time to assign the player to the track

`track`: `number` - the name of the track to assign the player to

### assignPathAnimation

```js
new assignPathAnimation({
    time: 0,
    animateColor: [
        [0, 0, 0, 0], [1, 0, 1, 1]
    ]
}).push()
```
this will assign a path animation to all objects starting at beat 0 animating their color
#### Params

`time`: `number` - the time to assign the path animation

`animatePosition`: `Vec4 animation` - the position animation of the objects

`animateDissolve`: `Vec2 animation` - the dissolve animation of the objects

`animateDissolveArrow`: `Vec2 animation` - the dissolve arrow animation of the objects

`animateDefinitePosition`: `Vec4 animation` - the definite position animation of all the objects

`animateScale`: `Vec4 animation` - the scale animation of the objects

`animateColor`: `Vec4 animation` - the color animation of the objects

### assignTrackParent
```js
new assignTrackParent({
    childTracks: ["bruh", "hi there"],
    parentTrack: "amazingtrack"
}).push()
```
#### Params
`time`: `number` - **unnecessary** the time to assign

`childTracks`: `string[]` - the created child tracks

`parentTrack`: `string` - the parent track of the child tracks

# Cinema Screens
```js
new cinemaScreen({
    videoID: "ADFakdpASahj",
    position: [0, 10, 14],
    bloom: 2
}).push()
```
this will make a cinema screen with video id of `ADFakdpASahj` and at position `[0, 10, 14]`
### Params
`videoID`: `string` - the youtube ID of the cinema video

`videoFile`: `string` - the video file name with extension

`position`: `Vec3` - the position of the screen

`rotation`: `Vec3` - the rotation of the screen

`duration`: `number` - the duration for the cinema video to last

`loop`: `boolean` - does the video loop?

`height`: `number` - the height of the screen

`transparency`: `boolean` - does the screen have transparency?

`bloom`: `number` - the screen's bloom intensity

`curvature`: `number` - the screen curvature amount

# Models
##### Note
* all model features read `.rmmodel` files, more on that [here](https://github.com/Swifter1243/ReMapper-Blender-Exporter)
* models to not currently support animation
* model to wall's anchor is currently *slightly* off of normal
## modelToEnvironment
```js
new modelToEnvironment("scene", {
    id: "\[\27\]DayAndNight\.\[\0\]Day\.\[\1\]DirectionalLightFront",
    lookup: "Regex",
    lightID: 58
}).push()
```
this will make a billie directional light for each object in the model with light id 58
### Params
`path`: `string` - the path to the `.rmmodel` file **WITHOUT** the file extension
`settings`: {
   `id`: `string` the id of the environment piece to assign
   `lookup`: `string` the lookup method to find the environment piece
   `lightID`: `number` - the light id (for lasers)
   `lightType`: `number` - the light type (for lasers)
}
## modelToGeometry
```js
new modeltoGeometry("scene", {
    type: "Cube",
    material: {
        shader: "Standard",
        shaderKeywords: []
    }
}).push()
```
this will create a geometry cube for each object in the model with a standard shader
### Params
`path`: `string` - the path to the `.rmmodel` file **WITHOUT** the file extension

`settings` {
   `type`: `string` - the shape of the geometry
   `material`: {
      `color`: `Vec4` - the color of the objects
      `shader`: `string` - the shader of the objects
      `shaderKeywords`: `string[]` - the shader keywords of the objects
   }
}

## modelToWall
```js
new modelToWall("scene", {
    time: 0,
    duration: 15
}).push()
```
this will create walls with color matching **blender viewport color** from beat 0 until beat 15

### Params
`time`: `number` - the time in beats that the model walls will start

`duration`: `number` - the time in beats that the model walls will last
# Fog
## staticFog
```js
new staticFog({
    attenuation: 0.001,
    startY: 0
}).push()
```
this will create static fog in your map with attenuation of 0.001 and startY of 0
### Params
`attenuation`: `number` - the density(attenuation) of the fog

`offset`: `number` - the offset of the fog

`startY`: `number` - the starting y value of the fog

`height`: the height of the fog

### animateFog
```js
new animateFog({
    attenuation: [
        [0, 0], [0.001,1]
    ],
    track: "track"
}).push()
```
### Params
`time`: `number` - the time to animate the fog

`track`: `string` - the track to animate the fog with

`attenuation`: `Vec2 animation` - the attenuation animation of the fog

`offset`: `Vec2 animation` - the offset animation of the fog

`height`: `Vec2 animation` - the height animation of the fog

## lightEvent
```js
new lightEvent({
    time: 0,
    type: lightTypes.billieLeft,
    value: lightValues.fade
}).push()
this will create a fade light event at time 0, type of the billie extra left lasers
```
### Params
`time`: `number` - the time of the light event

`type`: `number` - the type (light lane) of the event

`value`: `number` - the value(fade / on etc.)

`floatValue`: `number` - the float value of the light event

`color`: `Vec4` - the chroma color of the light event

`lightID`: `number` - the targeted lightID of the event

# Utils
JSmapper currently has a random function
```js
rand(min, max)
```
a notes between function
```js
notesBetween(time, timeEnd, {
   "position": [0, 0] //JSON formatting
})
```
an arcs between function
```js
arcsBetween(0, 50, {
    "animation": {
        "position": [
            [0, 0, 0, 0], [10, 10, 0, 1]
        ]
    }
})
```
a chains between function
```js
chainsBetween(0, 50, {
    "animation": {
        "dissolve": [
            [0, 0], [1, 1]
        ]
    }
})
```
and a walls between function
```js
wallsBetween(0, 50, {
    "coordinates": [10, 0]
})
```
each `between` function will assign manually written JSON data to objects between 2 time points

# Manual pushing
if you are big into JSON data and manual JSON editing, JSmapper has constants for difficulty arrays so that you can push thing manually yourself
```js
notes.push({
    "b": 0,
    "x": 0,
    "y": 1,
    "c": 1,
    "d": 6,
    "a": 0
})
```
**list of difficulty array constants**

`notes` - colorNotes array

`fakeNotes` - fake color notes array

`wall` - obstacles array

`fakeWalls` - fake obstacles array

`bombs` - bomb notes arrya

`fakeBombs` - fake bomb note arrays

`chains` - burst sliders array

`fakeChains` - fake burst slider array

`arcs` - sliders array

# Future
This mapper could absolutely use more features, more utils and classes and the such.  If you find a bug **PLEASE** dm me on discord @splashcard#2121 or submit an issue through github so that I can fix it, thank you for reading and have a good day.
