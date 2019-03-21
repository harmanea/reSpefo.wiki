# User documentation for the program reSpefo (v0.9.0)

All the program's functionality can be accessed through the menu in top-left corner:
* File

   → Import

   → Export

   → Quit
* Tools

   → Fits to Lst

   → Prepare Directory

   → Rectify

   → Clear Cosmics

   → Measure RV

   → RV Results
* Extra

   → Chiron to Ascii

   → Extract FITS Header

The currently supported file formats are FITS – Flexible Image Transport System (.fts, .fits, .fit) and ASCII plain-text (.txt, .ascii, no file extension). Old Spefo formats are currently partially supported as well (.uui, .rui, .con).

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

## Fits to Lst
This function is used to create a new .lst file from a directory of FITS files. As of this version, the user can select a directory, .lst file header and optionally if nested directories should be included as well.

The program will scan the selected directory (and possibly also nested directories) for FITS files. All discovered files will be used to create a table in the .lst file. The program will also try to extract date and time as well as the exposure time of the spectrum and write that information into the created table. All invalid files will be skipped.

Note: Some functionality in the dialog is disabled and will be implemented in the future.

## Prepare Directory
This function isn't implemented yet.

## Rectify (Ctrl + R)
The way rectification works is that the user places rectification points in the chart defining the continuum. The program models and displays the continuum in real-time using hermite polynomials. When confirmed, the flux values of the original spectrum are divided by the values defined by the continuum, therefore transforming them into relative values.

When this option is selected, the program's behavior is similar to the function **Import**. In addition, two initial rectification points are created or points are transferred from the previous rectification (if there was any). One of the points is always considered to be active and is displayed in a different color. If a mouse moves, then the closest point to it is selected as the active one.
Movement in the chart is similar to the one described in the function **Import**. Other additional control elements are:
* **Insert** → a new point is added in the center of the view (and is selected as active)
* **Mouse Click** → a new point is added at the cursor location (and is selected as active)
* **Delete** → the active point is deleted (unless it is the last one)
* **‘i’** → move the active point up
* **‘j’** → move the active point left
* **‘k’** → move the active point down
* **‘l’** → move the active point right
* **‘n’** → change the active point to the one to the left if there is any (this also moves the view so that the new point is in the center but only if it wasn’t visible before)
* **‘m’** → change the active point to the one to the right if there is any (this also moves the view so that the new point is in the center but only if it wasn’t visible before)
* **‘p’** → moves the view so that the active point is in the center
* **Ctrl + X** → a confirmation dialog opens and if confirmed all the rectification points are deleted and two new ones are created (as if the rectification just started) – this is useful if points were transferred from a previous rectification but are not wanted
* **Enter** → the spectrum is rectified and displayed as if it was just loaded. Press **Enter** again to confirm and save the spectrum (as in the **Export** function). Press **Esc** to go back to rectification.

## Clear Cosmics (Ctrl + C)
Sometimes a spectrum contains noise that can get in the way of measuring it. This function can remove this noise.

When the option is selected, the user is prompted to choose a spectrum to work with. It is then loaded and displayed. One point is always selected as active (similarly to the function **Rectify**) and when the mouse moves, the closest point to it is always selected as active. The active point can be cleared using **Del**. This will calculate a new position for it using hermite polynomials. The deleted point is still visible in a different color and can be restored by selecting the new point (which is highlighted by a different color) and pressing **Insert**. The active point can be moved up and down using **'i'** and **'k'** and a different point can be selected as active using **'n'** and **'m'**. When **Enter** is pressed, the spectrum is cleared and displayed. Pressing **Enter** again confirms the result, **Esc** goes back to the function.

## MeasureRV (Ctrl + M)
A file dialog opens where the user specifies which spectrum and .stl files are to be used. There are two lists of .stl files. The first one should be used for all regular measurements, the second one for corrections. The user can also choose to specify the rv step taken by a single button press.

When confirmed, the program will try to load all provided files and display an error message if it fails. If the program fails to find information about rv correction from the spectrum file header, it will display a new dialog asking the user to specify it manually. There are three options: The user can decide to skip this step, specify correction that is already applied or specify correction that will be applied.

After the dialogs, a special interface appears. On the left side, a part of the spectrum is displayed. This is where the user measures the middle of the line. That is done by moving the blue mirrored part of the spectrum to it's appropriate place using the **Left and Right Arrows**, **‘a’** and **‘d’** or using **Mouse Drag**. The radius that is flipped can be extended by pressing **Tab** or shrunk using **Ctrl + Tab**. Other controls work similarly as described in the function **Import**. The result is saved using **Enter** or **Insert**. That opens up a dialog window prompting for the measurement category which has to be a valid integer and an optional comment. Correction measurements have their category pre-filled. A measurement can be skipped using **Esc** or **End**.

On the right side, there are two lists. The top one corresponds to valid measurements from the provided .stl files. This list can be used to browse through them. The bottom list corresponds to results. By clicking on one of them, they can be edited and saved using **Enter** or saved as a different result using **Insert**. They can also be deleted using **Del** or **Backspace**. Under the lists there is a label showing the rv step. It can be changed in a dialog opened by pressing the button next to the label similarly to the first dialog.

When the last point is measured, the whole spectrum is displayed with points showing measurement points locations. By pressing **Enter**, the results are confirmed and saved into a .rvr  file. This can also be done using the button on the bottom right.

## RV Results (Ctrl + T)
This function serves to create an overall result table from measurements gathered using the **Measure RV** function. In a dialog the user selects a .lst file with a table of spectra. When a valid file is selected, it is loaded and the table underneath is populated with it's entries. If it isn't a valid file, the field is marked red.

Some .lst files contain corresponding file names and some don't. If they do the table is populated with the correct file names and the program will attempt to find them in the same directory. If it doesn't succeed, the field is marked red. The user can manually select the file by double-clicking the cell, pressing **Enter** when the row is selected or by pressing the **Select file** button. File name can be cleared by pressing **Del** or the **Remove file** button.

If the files in a project are named using an incrementing number in their file name, then the first one can be selected and using the **Fill below** button, the program will automatically fill in the rest of the table.
(e.g. abc001.fits, abc002.fits, ...)

## Chiron to Ascii
This is a special function that converts Chiron FITS spectra to Ascii format and extracts their header.

It is meant for a very limited use case, use with caution.

## Extract FITS header
This function extracts the FITS file header and prints it to a .header file that can be easily viewed in a text editor.

## Notes
* The movement sensitivity depends on the zoom level. If you want to be more precise, it is advisable to zoom in. It is useful to zoom out if you want to move faster.
* The program might write debugging output in the console. These aren’t meant for the user and shall be ignored.
* All functions are still in active development and might change and crash unexpectedly.