# User documentation for the program reSpefo (v0.5.5)

All the program's functionality can be accessed through the menu in top-left corner:
* File

   → Import

   → Export

   → Quit
* Tools

   → Rectify

   → Clear Cosmics

   → Measure RV

   → RV Results
* Extra

   → Chiron to Ascii

   → Extract FITS Header

The currently supported file formats are FITS – Flexible Image Transport System (.fts, .fits, .fit) and ASCII plain-text (.txt, .ascii, no file extension). In the future, the old Spefo formats will be supported as well (.uui, .rui).

## Import (Ctrl + I)
A file selection dialog opens after selecting this option. The user shall select the spectrum file to be imported. When confirmed, the program will attempt to load the file. If it fails to do so, a dialog informing about the situation will be displayed. If the import is successful the spectrum is displayed in a line chart.
Movement in the chart is done with the following keys:
* **Arrow Up / ‘w’** → move up
* **Arrow Left / ‘a’** → move left
* **Arrow Right / ‘d’** → move right
* **Arrow Down / ‘s’** → move down
* **‘+’ / Ctrl + Mouse Wheel Up** → zoom in
* **‘-’ / Ctrl + Mouse Wheel Down** → zoom out
* **Numpad 8 / ‘8’** → zoom in y-axis
* **Numpad 2 / ‘2’** → zoom out y-axis
* **Numpad 6 / ‘6’** → zoom in  x-axis
* **Numpad 4 / ‘4’** → zoom out x-axis
* **Space** → adjust the view so that the whole spectrum is visible
* **Click and Drag** → move around
* **Ctrl + Click and Drag** → draw a selection box and zoom into it
## Export (Ctrl + E)
If there is a spectrum loaded, a file selection dialog opens and the user is prompted to choose the save destination. Then the program attempts to save the spectrum at the specified location. The file format is determined based on the chosen file extension. If an error occurs during the saving process or there is no spectrum currently loaded a dialog informing about the problem is displayed. If there is a file with the same name, a dialog opens to confirm overwriting the original file.

Note: This function is available all the time but it might not make sense to use it in some situations (for example in the middle of rectification).
## Quit (Ctrl + Q)
A confirmation dialog opens. If confirmed, the program is terminated. Otherwise it returns to it’s previous state.
## Rectify (Ctrl + R)
The way rectification works is that the user places rectification points in the chart defining the continuum. The program models and displays the continuum in real-time using hermite polynomials. When confirmed, the flux values of the original spectrum are divided by the values defined by the continuum, therefore transforming them into relative values.

When this option is selected, the program's behavior is similar to the function **Import**. In addition, two initial rectification points are created or points are transferred from the previous rectification (if there was any). One of the points is always considered to be active and is displayed in a different color.
Movement in the chart is similar to the one described in the function **Import**. Other additional control elements are:
* **Insert** → a new point is added in the center of the view (and is selected as active)
* **Mouse Click** → a new point is added at the cursor location (and is selected as active)
* **Delete** → the active point is deleted (unless it is the last one)
* **Mouse Drag** → when holding and dragging the mouse a selection box appears, when released if there is a point in the box, it is selected as the new active point (or the left-most one if there are more points)
* **‘i’** → move the active point up
* **‘j’** → move the active point left
* **‘k’** → move the active point down
* **‘l’** → move the active point right
* **‘n’** → change the active point to the one to the left if there is any (this also moves the view so that the new point is in the center but only if it wasn’t visible before)
* **‘m’** → change the active point to the one to the right if there is any (this also moves the view so that the new point is in the center but only if it wasn’t visible before)
* **‘p’** → moves the view so that the active point is in the center
* **Ctrl + X** → a confirmation dialog opens and if confirmed all the rectification points are deleted and two new ones are created (as if the rectification just started) – this is useful if points were transferred from a previous rectification but are not wanted
* **Enter** → the spectrum is rectified and displayed as if it was just loaded. Press Enter again to confirm and save the spectrum (as in the Export function). Press Esc to go back to rectification.
## MeasureRV (Ctrl + M)
Two file selection dialogs open. The first one prompts to select a .stl file with the measurement points and the other one prompts to select a spectrum file to measure. If both files are successfully loaded, the measurement starts.

One by one the measurement points defined in the .stl file are displayed. Movement in the chart is done in a similar way as described in the function **Import** with the exception of **left** and **right arrow**s (and **‘a’** and **‘d’**) which move the mirrored line. This can also be done by dragging with the mouse. When the user is satisfied with the mirrored line position it is confirmed with the **Enter** key. That opens up a dialog window prompting for the measurement category which has to be a valid integer and an optional comment. If confirmed, the measurement is saved and the view moves to the next point. If canceled, the measurement isn’t saved and the view stays at the same point. The keys **‘m’**  and **‘n’** move the view to the previous or next point respectively (if possible) without saving any measurements. The **Backspace** key deletes the last measurement and moves the view one point back (if possible). When the last point is measured or skipped, the whole spectrum is displayed with points showing measurement points locations. By pressing **Enter**, the measurements are confirmed and saved into a .rv  file. Afterwards the program asks if the user wants to measure another spectrum. If confirmed the same .stl file is used and next measurement starts. Otherwise the user will be prompted to select a new .stl file the next time this function is selected.

Note: This function is in active development and will most likely be changed soon.
## Notes
* The movement sensitivity depends on the zoom level. If you want to be more precise, it is advisable to zoom in. It is useful to zoom out if you want to move faster.
* The program might write debugging output in the console. These aren’t meant for the user and shall be ignored. 
* All functions are still in active development and might change and crash unexpectedly.