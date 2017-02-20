Amuyaña is a program that generates Tables of deductions (ToD). A ToD is a "conceptual tool" used in the Logic of the contradictory or Logic of contradictions (LoC).

This wiki explains the program Amuyaña from its source code point of view: the internal structure of Amuyaña and the structure of its classes, how they communicate and how a Table of deductions is created. The question of semantics is not addressed here, i.e. what a "Disjunction" or a "Conjunction" mean from the point of view of the logic of the contradictory. If you want to know more about the LoC or the ToD visit this [site](https://sites.google.com/site/ayarportugal/logica-dinamica-de-lo-contradictorio/) (in spanish only at the moment).

#Introduction
We chose the Object Oriented language Java because it is very popular (so very well documented and easy to use) and also it's very general in the sense that anything can be considered an Object, including the notions of the logic of the contradictory, such as an _element_, _phenomenon_ or _logical event_, a _contradictional conjunction_,  a _contradictional disjunction_ or the reality-values (in contrast to the truth-values in the classical logic): the _actualization_, _potentialization_ and the value that signifies a contradiction which is called _T value_ in reference to the fact that in the logic of the contradictory, the contradiction is a Third value not excluded as in the classical True or False logic. Java was a logical choice.

The most important thing to know about the **LoC** in order to understand the general structure of Amuyaña is the most important "axiom" of the LoC called the "Fundamental Postulate of a dynamic Logic of the contradictory" (our translation from the original term in French: "Postulat fondamental d'une Logique dynamique du contradictoire" - [download book in pdf](https://sites.google.com/site/ayarportugal/logica-dinamica-de-lo-contradictorio/descargas/Le%20principe%20dantagonisme%20et%20la%20logique%20de%20-%20Stephane%20Lupasco.pdf?attredirects=0&d=1)):

_To every element (phenomenon or logical event) there is always an anti-element (anti-phenomenon or anti-logical event) structurally and functionally associated with it, in such a way that when one of them actualizes (becomes actual) the other one potentializes (becomes potential), and whenever they change of sign (the actual becomes potential and the potential actual) they adopt the same Third state, i.e. they are in a contradictory state_

The Amuyaña tutorials can help you understand and apply this fundamental postulate of the LoC through real examples. It might be a good idea to start there before trying to understand the Amuyaña code. Nevertheless if you want to start here (which is possible), this postulate is precisely translated in the general structure of Amuyaña (more precisely the amuyaña package) illustrated in the diagram below. The element and anti-element are instances of the Phenomenon.class (called that way to avoid confusion with "element" in Java language). Each phenomenon has three possible states, i.e. three fields of type A, P and T (objects of A.class, P.class and T.class respectively). Since the Postulate indicates that one element is always associated with an anti-element, this relation (referred as the _fundamental link_ in the LoC) translates into the Conjunction.class, since each instance of this class has two fields of type Phenomenon (one for each antagonist element) and creates the combinations between elements and states in such a way that they satisfy the fundamental principle. As we will see below in more detail, the Conjunction.class does that by calling three other classes (Positive, Negative and Symmetric) which signify respectively the _positive contradictional conjunction_, the _negative contradictional conjunction_ and the _symmetric_ or _contradictorial conjunction_ from the LoC. Each one of these three classes then holds the specific phenomena's values that are needed to recreate the _contradictional disjunction_:

![functional disjunction](https://photos-1.dropbox.com/t/2/AABvMym1cV76DDi0i1eD9iOostEU6VKwRpaMsD-0ovl7CQ/12/14982718/png/32x32/3/1487628000/0/2/functional_disjunction.png/EMWakwsYjM8LIAcoBw/QjgX3u3rEPZGKHbHR8elimmIHNMgZ6ITIM15sPF3Qmk?dl=0&size=1280x960&size_mode=3)

# General informations
So Amuyaña creates/designs/generates Tables of Deductions. What is a ToD? Well, in Amuyaña, a ToD is precisely an instance of the Amuyaña.class, and since the _contradictional disjunctions_ are what "populates" a ToD, the members of the Amuyaña.class are instances of Disjunction.class.

An instance of Disjunction.class only has one member, which is an instance of Conjunction.class. An instance of this last class has two types of members: three "subconjunctions" (one instance of Positive.class, Negative.class and Symmetric.class) and two phenomena (instances of Phenomenon.class). An instance of the Phenomenon.class has one member of each "logical value class" (A.class, P.class and T.class).

The last important thing to mention (probably the "signature" of the logic of the contradictory, what translates the _Fundamental postulate_ mentioned above) is that each instance of the three "subconjunctions" declared in Conjunction.class (Positive, Negative and Symmetric) has two members that belong to the "logical value classes" that are the same members of the Phenomenon class, in this order: the Positive object has the 'A' instance that belong to the first phenomenon and the 'P' instance of the second phenomenon; the Negative has the 'A' instance that belong to the second phenomenon and the 'A' instance of the first, and finally the Symmetric has the 'T' values of both phenomena.

This simple relation between the main objects of Amuyaña can be illustrated as follows:

![general structure of Amuyaña](https://dl.dropboxusercontent.com/content_link/DG4wXYyuGp2FPiT8XGllyTYlNJLgEQARxSTtoUUNwFXCkOPMI0sBN6GZmwjfIN5C/file?dl=0&duc_id=p4XXvSBv8VcMt0QEkPy2OXOYgl1cjw2VkSPouMvkdG02vyzsu4fVn500An0uYqf4&raw=1&size=1024x768&size_mode=3)

All these classes are in the amuyaña package.

## Packages
Amuyaña is divided in three packages:
- **amuyaña**: This package contains the objects of the main structure (shown in the diagram above), so these are the classes that represent the notions of the logic of the contradictory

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
As soon as the code is executed, the public static void main method is called in Amuyaña.class. It only contains this line of code:

    // In amuyaña.Amuyaña.class
    public static void main(String[] args) {
        ñ.Ñ.newÑ(args);
    }

The class Ñ is abstract, it's located in the ñ package. The static method _newÑ()_ in Ñ.class initializes GUI.class, which uses Swing components to create the UI, i.e. it extends javax.swing.JFrame:

    // In ñ.Ñ.class
    static public void newÑ(String[] args) {
        GUI.main(args);
    }

At this point, the parser will enter the constructor of the GUI class:

    // In ñ.GUI.class
    GUI() {
        initComponents();
        myInitComponents();
        setIcon();
    }

This JFrame (GUI.class) has been built using the NetBeans editor, so only Event Listeners are of interest in this class and some methods at the very end of the code.

The GUI  (all swing components: panels, buttons, text fields, etc.) is initialized by the _initComponents()_ method. The _myInitComponents()_ method does some details and the _setIcon()_ method sets the icon of the window.

From now on we expect some actions from the user. The first options are:

- [Open an existing Amuyaña document](https://github.com/CREAR-ASBL/amuyana/wiki/Opening-an-Amuya%C3%B1a-document)
- [Start a new Amuyaña document](https://github.com/CREAR-ASBL/amuyana/wiki/Starting-a-new-Amuya%C3%B1a-document)

Once there's an instance of the Amuyaña class, the user has two general options:

- [Edit the ToD](https://github.com/CREAR-ASBL/amuyana/wiki/Editing-the-ToD)
- [Visualize the ToD](https://github.com/CREAR-ASBL/amuyana/wiki/Viualizing-the-ToD)

In future versions it will be possible to use Amuyaña to collect statistics.

When the user has finished, he can:

- [Save the data in an Amuyaña document (in his disk)](https://github.com/CREAR-ASBL/amuyana/wiki/Saving-an-Amuya%C3%B1a-document)
- [Export the ToD in multiple formats (in his disk)](https://github.com/CREAR-ASBL/amuyana/wiki/Exporting-the-ToD)
- [Close the application](https://github.com/CREAR-ASBL/amuyana/wiki/Closing-Amuya%C3%B1a)

In future versions it will be possible to save the data on a server and create collectively ToD's.

# Contribute
We need help to migrate to JavaFX, can you help? Please contact the person at charge of the Amuyaña project : ayarportugal@gmail.com
