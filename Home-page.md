# Features and implementation overview

## User inputs
Intially the inputs are collected from Unity build-in input system by the `UserInputManager`.

### User Input Manager
Collects user inputs (using the Unitys old input system), filter them based on gameplay configuration and emits them as set of events for observers.
Following events are raised:
- **SelectCell**: Left mouse click

It should be script on some GameObject using the `Update` tick, since it needs to check for user input as much as possible.
This could change once using the new Unity InputSystem.

## Hexagon grid
A "map" of hexagon uniformly sized cells aligned tightly together side by side forming rows and columns. The number of rows and cols is now exposed only edior-time as field on component. It should keep low values since we're on main thread spawning the cells.

Although cells has uniform size, they could have different terrain and therefore visuals.

### Cells
Most atomic part of the hexagon grid. 

On the data layer it's holds data about:
- position on grid (row, col) for internal implementation
- position in world (Unity coords) for rendering
- state: selected, highlighted
- neighbours
- semi-width and semi-height informing about size of this cell (in Unity world). Since they're all uniform this is constant that is set by the prefab and probably could be moved closer to the prefab itself

Presenter of the cell in Unity scene is separate script that impl. **View - View Model** pattern. This way we can decouple individual systems as the grid, pathfinding or cell view itself. Also we expose strict contract (specs) for the visuals to use via interfaces.

### Grid Creation
### Navigation