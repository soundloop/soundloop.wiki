
This page goes over a general overview of the transition for Soundloop.
We've documented the React code in-line, and have formed a wiki on Github for further information. 

Things we didn't get to but wish we could have:
- Transcribing the JSON file of the Soundloop into Gibber code to display in the terminal.
- Chords, where when someone places a note on top of an already placed on, it forms a group of notes. (timeline_linear_demo).
    - Possible implementation method: Right now, the Konva Circle within the ToneKonva object that represents a tone is actually within a group. Using this group, it would be possible to have multiple inner circles that could represent a chord. In order to play a chord, it should already be possible within Tone.js to pass a chord of specific notes to the `TriggerAttackRelease()` function. 
- An animation for the tone when it hits the cord.
- Linear sequence to play alongside the loop (shown in video demo)
- Timeline in bottom nav showing a simplified version of the overall song, and where current play is at. 
- Different Soundloop modules that can be added in the bottom nav, so that after one Soundloop finishes, it goes to the next one in the set (shown in timeline_linear demo). 



