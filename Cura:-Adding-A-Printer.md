Follow these steps for adding support for a FlashForge/Dremel/PowerSpec printer to Cura.

Add a printer to Cura:
* Go to **Settings > Printer > Add Printer...** 
* Expand the section **Add a non-networked printer**
* Click the subsection **Custom** and select **Custom FFF printer**
* In the text box at the bottom of the dialog enter a name for your new printer, eg FlashForge Finder
* Click the **Add** button at the bottom of the dialog
 
A new dialog should appear allowing you to enter the printer configuration:
* Enter the dimensions in mm for the X, Y and Z axes
* Set **Build plate shape** to **rectangular**
* Select **Origin at center**
* Enter the relevant G-code in the Start G-code and End G-code sections from [here](https://github.com/Mrnt/OctoPrint-FlashForge/wiki/Cura:-Setting-Custom-Start-and-End-Code).

