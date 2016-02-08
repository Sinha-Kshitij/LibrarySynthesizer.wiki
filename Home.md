#LibrarySynthesizer 

Library Synthesizer is a program designed to ease the addition of C/C++ (and similarly) structured external libraries and projects into your own project. It is capable of discerning the dependency structure of a library, partially determining the files that occupy the dependency, and synthesizing them with an output that can be used in substitute of the particular files of that library.

If you would like to get involved within the project, have ideas/changes to contribute, or would simply like to get in touch, please send your emails at **sinha_kshitij@outlook.com**.

***
###Usage
In using this application, you would generally begin by adding the source folder of a library in the _Accumulation Sources_ section, with the recursive search box checked if the library is contained in multiple subdirectories. The program will automatically find all the headers and sources throughout all folders which are desired to be searched. The definitions of what classifies as headers and sources can be modified in the _Analyze and Synthesize_ section by clicking the settings (gear) icon and adding/removing from the definitions as deemed necessary.

![GUI Sample Picture](https://github.com/Sinha-Kshitij/LibrarySynthesizer/GUI-PictureA.png)

In the _Information Display_ section, you can go through the files and find the dependencies of those files and if you have analyzed the files, you can also view the files that fulfill that dependency, if any. In instances where the program is unable to find the files approriate to fulfill the dependencies on its own or has selected the wrong file, you can override the dependency, and assign dependencies beyond the scope of the all current files in the _Dependency Assignment_ section.

Note when the program searches for viable candidates to fulfill the dependencies, it looks only within the set of files currently under examination, a set defined by all the files in _Accumulation Sources_ section.

***
###Examples of Usage
Under construction...



***
###Progress
As of last update (Feb 6, 2015), need to do the following
- Remove and display files with main functions to remove the possibility of multiple entry points
- Need to ensure standard state allows for manipulation of definition types
- Need to allow for the construction of a behind database that can be used to store themes and data types
- Need to complete writing the dependency filler function, committed as a result of "Analyze"
