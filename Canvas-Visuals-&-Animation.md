SoundLoop uses [Konva.js](https://konvajs.org/api/Konva.html) to draw and animate its tones and loops. Konva objects are drawn within the Stage.

## Tones

Tones are Konva Circles with different fills, radii, and rotation values. All tones are dispatched at load but invisible until the user starts dragging from the Creation Menu. On drag, all tones that are attached to an active loop temporarily change to a purple fill to indicate their location. If the `active` property of a tone's `attachedLoop` is false, it remains invisible and cannot be dropped onto. 

On play, all tones (regardless of their visibility and whether the `attachedLoop` is active) rotate at an angular speed determined by their `attachedLoop`. This is done using a Konva Animation for each Konva Circle. The angular speed of the each rotation may differ depending on the playback mode (see the Linear/Angular Mode sections in "Using SoundLoop"). This allows for the rotations of all tones to stay the same.

Before being dropped onto the canvas, each tone in the Creation Menu is a draggable button. When dropped within the area of a snap point, the button passes information like color, radius, and sound to the ToneKonva object. Visual information like color and radius are then passed to the Konva Circle on the Stage. Visually, this looks like the button is being dropped onto the loop at the snap point, when in reality it transforms the existing Konva Circle to the properties of the button.

## Loops

Each loop is a Konva Circle with a transparent fill and visible stroke. Loops are purely visual and pass their radius values to tones when they are dropped onto the loop. 

All five loops are dispatched at load. Activating a loop simply makes it visible and makes the `active` property of the LoopKonva object true.
