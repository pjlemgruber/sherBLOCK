We recommend printing the sherBLOCK+ using high-quality 1.75mm ASA filament. Not all printers are ASA-compatible, as ASA requires higher temperatures as well as an enclosed environment; familiarize yourself with how to print using ASA for your specific printer model. 

We provide both .stl, .FCStd, and .step files for the sherBLOCK models. Files saved as .stl must be uploaded to a slicer before printing. The slicer is where you will adjust the settings of the print to match your specific printer model and desired parameters, and download a print-ready file. Several free slicers are available online to process the files for printing. When selecting a slicer to use/download, ensure that the slicer is compatible with your printer. If you are sending the files for someone else to print for you, this is the right file type to send along our suggested printer setting adjustments below. 

The .FCStd file can be used for a full control of the 3D model's dimensions and features. This file type is only compatible with the [FreeCad software](https://www.freecad.org), which can be downloaded for free with no sign up, and it contains all of the information needed to modify the sherBLOCK. Files saved as .step are compatible with most CAD software, but are limited to how much they can be modified.

When you are ready to print, open your slicer of choice and upload all of the sherBLOCK parts for your desired model. Given you selected the correct printer model, all of the settings you adjust within the slicer will be imported with your final .3mf file to your printer (including the position of the parts within the printing bed). In the slicer app, move each individual part within the printable area in a conformation that keeps parts close without them touching (many slicers will also have an option to automatically arrange parts). Then, rotate the lid of the sherBLOCK so that it rests on its side wall; this is to minimize the amount of supports needed to print and improve the quality of the final product. This is an example of a print configuration that you can use:

<p align = center>
  <img width="512" height="370" alt="sherBLOCK_printingExample" src="https://github.com/user-attachments/assets/b226fff9-b2a5-4dc3-9fb3-4ac8b7b1d39b" />
</p>

Suggested adjustments to the default slicer print settings for ASA:
* Wall loops: 5 
* Top and bottom shell layers: 4
* Top and bottom shell thickness: 0.8mm
* Infill pattern: gyroid
* infill density: 15% 
* Initial layer speed: 35 mm/s
* Initial layer infill speed: 80 mm/s
* Support: Tree (organic)
* Skirt loops: 1
* Outer brim: 6mm
* All vent settings: off / vent speed 0% (exept for overhang cooling [on] with default settings)

We would like to thank Anton Mukhin for his JINKAI 508 connector design made publicly available at grabcad.com (https://grabcad.com/library/jff-jinkai-508-connector-set-parametric-ht-508-ht-508r-jff508-1/details?folder_id=14226921). We have slightly adapted his design to match the other connector part used in the sherBLOCK assembly, and fused it to the enclosure lid to secure a MOSFET and its connections.
