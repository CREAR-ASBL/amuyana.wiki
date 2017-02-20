Amuyaña is a program that generates Tables of deductions (ToD). A ToD is a "conceptual tool" used in the Logic of the contradictory or Logic of contradictions (LoC).

This wiki explains the program Amuyaña from its source code point of view: the internal structure of Amuyaña and the structure of its classes, how they communicate and how a Table of deductions is created. The question of semantics is not addressed here, i.e. what a "Disjunction" or a "Conjunction" mean from the point of view of the logic of the contradictory. If you want to know more about the LoC or the ToD visit this [site](https://sites.google.com/site/ayarportugal/logica-dinamica-de-lo-contradictorio/) (in spanish only at the moment).

We chose the Object Oriented language Java because it is very popular (so very well documented and easy to use) and also it's very general in the sense that anything can be considered an Object, including the notions of the logic of the contradictory, such as an _element_, _phenomenon_ or _logical event_, a _contradictional conjunction_,  a _contradictional disjunction_ or the reality-values (in contrast to the truth-values in the classical logic): the _actualization_, _potentialization_ and the value that signifies a contradiction which is called _T value_ in reference to the fact that in the logic of the contradictory the contradiction is a Third value instead of just two as in the classical True or False logic. Java was a logical choice.

The most important thing to know about the **LoC** in order to understand the general structure of Amuyaña is an "axiom" from the logic of the con 

I apologize in advance for my English, you might find a lot of "linguistic bugs".

# General informations
So Amuyaña creates/designs/generates Tables of Deductions. What is a ToD? Well, an "instance" of a ToD is precisely an instance of the Amuyaña.class.

The members of Amuyaña are disjunctions (instances of Disjunction.class), which in turn have only one member that is an instances of Conjunction.class. An instance of this last class has two types of members: subconjunctions (one instance of Positive.class, Negative.class and Symmetric.class) and phenomena (two instances of Phenomenon.class). An instance of this last class (Phenomenon) has one member of each "logical value class" (A.class, P.class and T.class). 

The last important thing to mention (probably the "signature" of the logic of the contradictory) is that each instance of the three subconjunctions (Positive, Negative and Symmetric) has two members that belong to the "logical value classes" that are the same members of the Phenomenon class, in this order: a positive instance has the 'A' instance that belong to the first phenomenon and the 'P' instance of the second phenomenon; the negative instance has the 'A' instance that belong to the second phenomenon and the 'A' instance of the first, and finally the symmetric instance has the 'T' values of both phenomena.

This simple relation between the main objects of Amuyaña can be illustrated as follows:

![general structure of Amuyaña](https://dl.dropboxusercontent.com/content_link/8o69hlDIwV2QLqdbidBhuDOL75Y3CHIqTmW0gYRHHSwjIAoyyN4e9jpBr0wMeOEe/file?dl=0&duc_id=eXjS2WODY9Y36uRa25rXPyL6CUqAwWHwd5MmJAMSDWvZxU70LQjukzwHQuxy3zXt&raw=1&size=1280x960&size_mode=3)

## Packages
Amuyaña is divided in three packages:
- **amuyaña**: This package contains the objects of the main structure (shown in the diagram above), so these are classes that represent the notions of the logic of the contradictory

- **ñ**: This package contains the Swing JFrames (the UI) and the "special" class Ñ.class (will be called Operations.class when we migrate to JavaFX) which handles the information between the amuyaña package and the UI. This package contains a folder named _resources_ which contains the images used in the application

- **tabulator**: This package contains the classes that generate the visual representations of the Tables of deductions to be either shown in the UI or exported in any allowed format (.jpg, .gif, .png, .tex, .html or .odt). As in version 1.3 the last two have not been implemented yet

## External sources
Amuyaña borrows one library and two classes:
- **[gson](https://github.com/google/gson)**: Used to import/export the java objects to json representations, distributed under Apache 2.0 license
- **[AlphaContainer.java](https://tips4java.wordpress.com/2009/05/31/backgrounds-with-transparency/)** in tabulator container: used to make JPanels transparent. This is temporary since we will migrate from Swing to JavaFX
- **[ScreenImage.java](https://tips4java.wordpress.com/2008/10/13/screen-image/)**: Used to export to the disk a screen capture of the created JPanels that contain the Tables of Deductions, in common formats (gif, jpg, png...).

You'll need the GSON library at compilation. The two classes are already in the tabulator and ñ packages respectively.

If you are using NetBeans, the easiest way to import GSON is: right click in "Libraries" in the Projects tab (Menu &rarr; Window &rarr; Projects), click on "Add JAR/Folder" and then select *gson-2.8.0.jar*.

# General flow
As soon as the code is executed, the public static void main method is called. It only contains this line of code:
    ñ.Ñ.newÑ(args);
The newÑ method in the abstract class Ñ initializes the graphical user interface, which is an implementation of Swing components. 


At execution the main method 
