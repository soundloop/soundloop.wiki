## Installation
To install this repo and get it running, go to your terminal and run `git clone git@github.com:soundloop/soundloop.git`. 

## Running local edits
`cd` into the folder and then run `npm start`. You'll now have a server at http://localhost:3000/ to see changes prior to build.


## How the app works

Each note is a circle that can be dragged onto a loop. During play, these notes will rotate around the loop and make sound upon striking the cord. 

There are two different modes to SoundLoop - linear and angular. 

### Linear Mode
In linear mode, each loop plays at a constant linear velocity. This means that the smaller the loop is, the faster the notes will complete a loop cycle. This mode is great for creating rhythmic harmonies and crafting interesting new compositions.

### Angular Mode
In angular mode, each loop plays at a constant angular velocity. If lining up notes across loops, they will all play at the same time and make a chord. This mode is best for recreating your favorite songs.