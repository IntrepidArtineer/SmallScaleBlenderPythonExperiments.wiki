To do: Write a better explanation

[Get the code from here](https://github.com/IntrepidArtineer/SmallScaleBlenderPythonExperiments/blob/master/pysubpanelbox.py)

You can't use the built-in Blender Panel class dynamically with any kind of ease since you can only add Sub-Panels by declaring them. BUT! You **can** create Layout Boxes that do almost exactly what one might use Sub-Panels for (Showing/Hiding large numbers of things in an area).

The basic idea is to:
1. Add a Layout.box() where you would want a Sub-Panel
2. Declare a BoolProperty to remember whether the box is showing or hiding
3. Put the BoolProperty as the first thing in the Box
4. Have everything else that goes in the box/fake sub-panel be within an if/then statement that only triggers when the BoolProperty is True

Since the Draw function of the Panel the Box is in runs whenever the BoolProperty is changed, the user can simply check/uncheck the BoolProperty to Show/Hide the contents of the Box/Fake Sub-Panel.