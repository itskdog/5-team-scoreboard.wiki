# Source code documentation

The program was written in Processing with the official editor and in Java mode. Using other modes may not output exactly the same.

* [Global Variables](#global-variables)
* [Constants](#constants)
* [Functions](#functions)

## Global Variables

|Identifier|Type|Description|
|---|---|---|
|[teamInfo](#teaminfo)|[Table][docsTable]|Details loaded from `scores.csv`|
|[gridSizeWidth](#gridsizewidth-gridsizeheight)|[float][docsFloat]|1/24th of the screen/window width|
|[gridSizeHeight](#gridsizewidth-gridsizeheight)|[float][docsFloat]|1/24th of the screen/window height|
|[maxScore](#maxscore)|[int][docsInt]|Top score out of all teams.|
|[randomScores[][]](#randomscores)|[int[10][5]][docsInt]|Random scores for the animation|
|[chartArea](#chartarea)|[float[4]][docsFloat]|Chart corners/edges.|
|[showTeam](#showteam)|[boolean[]][docsBoolean]|Which teams should show?|
|[animationFrame](#animationframe)|[int][docsInt]|Current animation frame?|

### teamInfo
Type: [Table][docsTable]

This contains loaded data from `scores.csv`. It is recommended that you use a string for the column name to access the properties contained within.

It is not available until `setup()` has completed.

### gridSizeWidth, gridSizeHeight
Type: [float][docsFloat]

To keep the positioning and sizing relative, all sizes and positions are in multipliers of these variables. They are set to 1/24 of their respective dimension related to the screen.

This is unavailable until after `setup()`.

### maxScore
Type: [float][docsFloat]

This is the maximum score of all the teams. This is most commonly used to ensure that random numbers for the animation are no taller than the chart itself, and to scale bars relative to the chart height.

This is unavailable until after `setup()`.

### randomScores[][]
Type: [int][docsInt] two-dimensional array, 10 values in first dimension, 5 values in the second

Random numbers are generated to use as score values when running the animation. Iterate through first dimension, teams in second dimension.

It is not available until `setup()` has completed.

### chartArea[]
Type: [float][docsFloat] one-dimensional array, 4 values

Four values detailing where different points on the chart go in the sketch.

chartArea[0] = Top line y co-ordinate
chartArea[1] = Bottom line y co-ordinate
chartArea[2] = Left line x co-ordinate
chartArea[3] = Right line x co-ordinate

### showTeam[]
Type: [boolean][docsBoolean] one-dimensional array, 5 values  
Default Value: `{false, false, false, false, false}`

True/False values based on which bars should be showing. 

`draw()` uses this when drawing the bars to decide which bars to show.

### animationFrame
Type: [int][docsInt]  
Default Value: -1

The current frame of animation. Value between -1 and 10.

Frames between 0 and 9 are their animation counterparts, and get incremented every 200ms.

Frame 10 or higher shows bars based on the [`showTeam[]`](#showteam) variable.

Frames below 0 show nothing but -1 is recommended to use for a blank screen.


## Constants

### animationHotKey
Type: [char][docsChar]  
Value: space

The key to use to trigger the animation sequence.

### doAllHotkey
Type: [char][docsChar]  
Value: `a`

The key to use to make all bars show.

### showNoneHotkey
Type: [char][docsChar]  
Value: `n`

The key to use to hide all bars from the screen.

## Functions

|Identifier|Return Type|Description|
|---|---|---|
|[setup()](#setup)|[void][docsVoid]|Processing setup sketch handler|
|[draw()](#draw)|[void][docsVoid]|Processing draw loop handler|
|[drawBgChart()](#drawbgchart)|[void][docsVoid]|Draw background and chart bars|
|[drawBar(int, int)](#drawBar-int-team-int-score)|[void][docsVoid]|Draw one bar to the screen|
|[keyPressed()](#keypressed)|[void][docsVoid]|Processing keyPressed event handler|
|[checkTeamHotkey](#checkteamhotkey)|[void][docsVoid]|Is key pressed a custom hotkey|
|[runAnimation()](#runanimation)|[void][docsVoid]|Get the animation going|
|[setAllBars(boolean)](#setallbars)|[void][docsVoid]|Change show/hide of all bars|

### setup()
Returns: `void`

The standard `setup()` function. Sets the size to fullscreen, and initialises certain global variables that need to be within a function.

### draw()
Returns: `void`

The standard `draw()` loop function. Runs every frame to draw the latest version of the chart.

### drawBgChart()
Returns: `void`

Sets the background colour and gridlines. Also removes the stroke from the bars after running.

### drawBar(int team, int score)
Returns: `void`  
Parameters:
    * team - [int][docsInt] - Team to load colours, names and positions from
    * score - [int][docsInt] - Score to use and display

Draws a bar, team name and score. Normally called from `draw()`.

### keyPressed()
Returns: `void`

Handles all keypresses, and runs relevant code as necessary.

### checkTeamHotkey()
Returns: `void`

Final check from `keyPressed()` to handle custom keybinds from `scores.csv`

### runAnimation()
Returns: `void`

Gets the animation going the next time the `draw()` loop runs.

### setAllBars(boolean value)
Returns: `void`

Sets all values in `showTeam[]` to value. Mostly used by `keyPressed()`.

[docsTable]: https://processing.org/reference/Table.html
[docsInt]: https://processing.org/reference/int.html
[docsFloat]: https://processing.org/reference/float.html
[docsBoolean]: https://processing.org/reference/boolean.html
[docsChar]: https://processing.org/reference/char.html
[docsVoid]: https://processing.org/reference/void.html