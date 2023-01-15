# JSMapper
![untitled](https://user-images.githubusercontent.com/111317032/212550210-99e92ce4-ef56-4a60-85f5-05ae330e8d9c.png)

# Notes and Faqs
* JSMapper is intended for users with little to medium amounts of coding experience, if you have any experience with typescript or are slightly more experienced in coding, I woud reccommend [ReMapper](https://github.com/swifter1243/remapper)
* All utils, classes and functions are currently contained in the script.js file, this will hopefully be adressed in a future update but for now - I will tell you how to minimize all the classes and functions so that they are less annoying



# Minimizing functions
before making changes to the script, select everything in it (ctrl + a) then press ctrl + shift + p and search for \
`Create Manual Folding Range From Selection`

![image](https://user-images.githubusercontent.com/111317032/212550971-35b1daea-279d-497e-af91-9af4b5100759.png)

 click on it and all of the src code will be folded and much less annoying
 
 # Getting Started
 This section of the docs will cover each class and function with examples, make sure to start your code **AFTER** the folded source code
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
# Objects 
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