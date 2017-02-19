In this wiki I explain how the application works from the source point of view. I detail the internal structure of Amuyaña and the structure of its classes, how they communicate and how the Table of deductions is created.

I do not address the question of semantics, i.e. what a "Disjunction" or a "Conjunction" actually mean from the point of view of the logic of the contradictory. For that please visit this [site](https://sites.google.com/site/ayarportugal/logica-dinamica-de-lo-contradictorio/).

I apologize in advance for my English, you might find a lot of "linguistic bugs".

# General informations
Amuyaña is divided in three packages:
- **amuyaña**: Classes related to the notions of the logic of the contradictory

- **ñ**: This package contains mainly the Swing JFrames and the class Ñ.class which handles the information between the amuyaña package and the UI. This package contains a folder named _resources_ which contains the images used in the application

- **tabulator**: Classes that generate the actual Tables of deductions

Amuyaña uses one library and two external classes:
- **[gson](https://github.com/google/gson)**: Used to import/export the java objects to json representations, distributed under Apache 2.0 license
- **[AlphaContainer.java](https://tips4java.wordpress.com/2009/05/31/backgrounds-with-transparency/)** in tabulator container: used to make JPanels transparent. This is temporary since we will migrate from Swing to JavaFX
- **[ScreenImage.java](https://tips4java.wordpress.com/2008/10/13/screen-image/)**: Used to export to the disk a screen capture of the created JPanels that contain the Tables of Deductions, in common formats (gif, jpg, png...).

