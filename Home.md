This wiki explains the application from the source point of view: the internal structure of Amuyaña and the structure of its classes, how they communicate and how a Table of deductions (ToD) is created.

I do not address the question of semantics, i.e. what a "Disjunction" or a "Conjunction" actually mean from the point of view of the logic of the contradictory. For that please visit this [site](https://sites.google.com/site/ayarportugal/logica-dinamica-de-lo-contradictorio/) (in spanish only at the moment).

I apologize in advance for my English, you might find a lot of "linguistic bugs".

# General informations
So Amuyaña creates/designs/generates Tables of Deductions. What is a ToD? Well, an "instance" of a ToD is precisely an instance of the Amuyaña.class.

The members of Amuyaña are disjunctions (instances of Disjunction.class), which in turn have only one member that is an instances of Conjunction.class. An instance of this last class has two types of members: subconjunctions (one instance of Positive.class, Negative.class and Symmetric.class) and phenomena (two instances of Phenomenon.class). An instance of this last class (Phenomenon) has one member of each "logical value class" (A.class, P.class and T.class). 

The last important thing to mention (probably the "signature" of the logic of the contradictory) is that each instance of the three subconjunctions (Positive, Negative and Symmetric) has two members that belong to the "logical value classes" that are the same members of the Phenomenon class, in this order: a positive instance has the 'A' instance that belong to the first phenomenon and the 'P' instance of the second phenomenon; the negative instance has the 'A' instance that belong to the second phenomenon and the 'A' instance of the first, and finally the symmetric instance has the 'T' values of both phenomena.

This simple relation between the main objects of Amuyaña can be illustrated as follows:

![general structure of Amuyaña](https://dl.dropboxusercontent.com/content_link/8o69hlDIwV2QLqdbidBhuDOL75Y3CHIqTmW0gYRHHSwjIAoyyN4e9jpBr0wMeOEe/file?dl=0&duc_id=eXjS2WODY9Y36uRa25rXPyL6CUqAwWHwd5MmJAMSDWvZxU70LQjukzwHQuxy3zXt&raw=1&size=1280x960&size_mode=3)

## Packages
Amuyaña is divided in three packages:
- **_amuyaña_**: This package contains the objects of the main structure (shown in the diagram above), so these are classes that represent the notions of the logic of the contradictory

- **ñ**: This package contains the Swing JFrames (the UI) and the "special" class Ñ.class (will be called Operations.class when we migrate to JavaFX) which handles the information between the amuyaña package and the UI. This package contains a folder named _resources_ which contains the images used in the application

- **tabulator**: Classes that generate the actual Tables of deductions

## External sources
Amuyaña borrows one library and two classes:
- **[gson](https://github.com/google/gson)**: Used to import/export the java objects to json representations, distributed under Apache 2.0 license
- **[AlphaContainer.java](https://tips4java.wordpress.com/2009/05/31/backgrounds-with-transparency/)** in tabulator container: used to make JPanels transparent. This is temporary since we will migrate from Swing to JavaFX
- **[ScreenImage.java](https://tips4java.wordpress.com/2008/10/13/screen-image/)**: Used to export to the disk a screen capture of the created JPanels that contain the Tables of Deductions, in common formats (gif, jpg, png...).

# General flow


At execution the main method 
