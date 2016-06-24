## Table of Contents
* [Info Box](#info-box)
* [Input Field](#input-field)
* [Function overview](#function-overview)
* [Cheat Sheet](#cheat-sheet)

## Info Box
The info box is a GUI elements that shows the current x and y position 
of the mouse and the y value of the functions at this x position.

By default the info box is hidden (except the `graphics.info-box.hide` 
option is set to `false`). To show it just press the `B` key. To hide 
it just hit the `B` key again. The info box will open in one of the corners 
of the screen. The corner will be dependent on the position of the scale.
If the scale occupies a part of the screen the info box would normally reside 
in, the info box will move to the opposite corner receptively.<br>
To show the info box at the mouse cursor instead of the corner of the screen
just set the `graphics.info-box.docked` option to `false`. Then the info box
will be rendered next to the mouse cursor. It will try to stay in the visible
area so if you move the mouse to one of the edges it will move accordingly.

The info box always will show the x and y value at the position of the mouse 
cursor. The precision of the coordinate will be 3 times more precise than the 
current precision of the scale. If the mouse cursor is outside of the window the 
info box wont be shown until the mouse cursor re-enters it again.<br>
To show the x and y coordinates of the pixel at the mouse cursor you have to activate
the `graphics.info-box.show-pixels` option.

The info box will display the function term and the function's value at the given 
x value in the color of the function.<br>
Which functions will be displayed is controlled by the `graphics.info-box.function-radius`
option. If it is set to `-1` every drawn function will be shown, `0` will show no 
functions and every other value will be used as a radius for a circle around the
mouse. If a drawn function intersects with this circle, it will be shown.

## Input field
The input field is one of the most flexible elements of PolyPlot's GUI. It is used by many key
bindings like the 'Add function' or 'Add constant' dialogs.

Many of these uses have slightly different implementations but the input field has some basic
features accessible by every context.<br>
The input field has a basic output system that can output formatted text from the issued commands.
There are four colors supported:
* A default color. (`graphics.input.output-color.default`)<br>
  Usually the same as the foreground color
* An error color. (`graphics.input.output-color.error`)<br>
  For outputted errors and exceptions
* An output color. (`graphics.input.output-color.output`)<br> 
  Usually used for the output of return values
* An input color (`graphics.input.output-color.input`)<br>
  Used if the input of the user is logged
All of these colors use `graphics.scale.color` as their reference color.

Output as well as input can be selected and copied and the input field can be closed at any time by pressing
the `ESC` key. An additional feature is an internal history (queried by pressing the `↑` (history up) and `↓`  (history down) keys respectively) and multi line support of the input field by pressing any modifier and `Enter`.

All input, output and history will be cleared if the input field is closed. 
  

## Function Overview
The function overview shows all defined functions and constants. It can be toggled by 
pressing the `d`. 

If the function is drawn on the coordinate system, it will displayed in its chosen color 
like in the info box.The constants are shown with their numerical value rounded to two 
decimal places.

If there are too many elements to display they will not be displayed at all and the window 
must be resized to counteract this.

## Cheat Sheet
An internal overview of all key bindings and mouse controls of PolyPlot.<br>
It is divided in the categories 'Movement', 'Zoom', 'Control' and 'View'.
To toggle it just hit the `F1`.
