1. Manage Local Storage Extension:
Allows users to manage saved drawing functions in browser local storage by renaming, removing, and resetting entries directly from the interface.
Using the icon menu next to each entry in the "Drawing" dropdown, users can rename functions to stay organized or delete drawings they no longer need.
Users can also restore the default function list using the "Reset All" button located next to the "New Drawing" row in the dropdown.

2. Axes Extension:
Displays X and Y axes resembling a graph, preparing the drawing for a 3D version.
Users can switch the axes on and off using a checkbox on the left side of the control panel beneath the drawing.

3. Zoom Extension:
Allows users to zoom in and out of the drawing to see its details.
Users can adjust the zoom level using a slider in the control panel beneath the drawing.

3. Oval Extension:
Allows the user to draw smooth, curved, and round shapes—such as circles and ellipses—using the Oval type.
Oval is a new shape defined by the starting and ending points of its two primary diameters (axes).
This makes it much easier to illustrate organic figures and rounded features.
See the rabbit example for a demonstration of how to construct and use the Oval type in a drawing.

3. Color Extension:
Allows the user to draw in color to personalize and customize their drawings. 
Colors are also helpful in the 3D implementation to show depth. 
The user can draw in color using the ColorLine or ColorOval types. 
ColorLine and ColorOval parameters are the same as Line and Oval type parameters, except for an additional color parameter.
Type definitions are listed in the built-ins dropdown found under the code editor. 
The user can define colors using RGB values or, for basic colors, standard names (for example, "blue").
See the flower example for how to use the ColorOval type.

4. 3D Extension:
Allows the user to draw in 3 dimensions, expanding the canvas from a flat 2D plane into a 3D space by adding a Z-axis.
The user can define shapes using X, Y, and Z coordinates with the Point3D, ColorLine3D, and ColorOval3D types.
Point3D is the same as the Point type, except it has an additional Z coordinate.
ColorLine3D and ColorOval3D are similar to ColorLine and ColorOval, except they take Point3D as parameters instead of the Point type.
The Point3D, ColorLine3D, and ColorOval3D definitions are listed in the built-ins dropdown found under the code editor.
See cube, flower_dimensional, and string_art_dimensional examples for how to use 3D types.
