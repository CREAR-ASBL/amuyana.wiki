In this wiki I explain how the application works from the source point of view. I detail the internal structure of Amuyaña and the structure of its classes, how they communicate and how the Table of deductions is created.

I do not address the question of semantics, i.e. what a "Disjunction" or a "Conjunction" actually mean from the point of view of the logic of the contradictory. For that I invite you to visit my [website](https://sites.google.com/site/ayarportugal/).

I apologize in advance for my English, you might find a lot of "linguistic bugs".

# General structure of Amuyaña

Amuyaña is divided in three packages:
- **amuyaña**: Contains classes related to the notions of the logic of the contradictory, for example the actualization (A.class), the potentialization (P.class) and the contradictory (T.class). Most of these classes only contain basic fields and methods.

- **ñ**: This package contains mainly the GUI JFrames (GUI, GUI_Subcons, GUI_Acerca and GUI_Visualize), but it also contains Ñ.class which is special because it handles the information between the amuyaña package and the GUI. This package contains a folder named _resources_ which contains the images used in the application.

- **tabulator**: This packages contains the classes that generate the actual Tables of deduction.

# External sources
In release 1.1 Amuyaña uses three external classes:
- **[gson](https://github.com/google/gson)** . d