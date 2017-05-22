# A proposed folder structure for MQL development
Tobias Polley |
2017-05-22

Working with MQL many times I came across the fundamental question of how to organize dependencies inside my projects. Some code developed for one project may be also available to other project. Thats what Libraries and Header files are good for. But doing so is not quite as easy as it sounds and brings up some complications. So, I finally decided to find a workable solution that inherently addresses those ever recurring complications.

Splitting up projects into independent modules that can be used by several projects is generally a good idea, but quickly sends you off on a highway to dependency hell. Every developer runs into these problems sooner or later.

There are professional approaches to manage dependencies, especially for large projects with many contributing parties. For me, these solutions seemed to be too heavy weighted and inappropriate for my work. Besides, adding another layer of complexity and possibly adopting yet another software spurred at lease some reluctance.

So I searched for my own way to tackle these problems in a pretty and simple manner. This article presents a convenient solution to mange dependencies in MQL development placing emphasis on being lightweight, practical and distributable. All this is backed by the use of Git and a fractal folder structure.

But first, lets narrow down the problems.

## Problem \#1: Where ...?

There are two types of dependencies that can be referenced in a MQL program: Header files and Libraries. Both can be located either in the MQL4 standard directories, which is the "Include" and the "Libraries" folder or relative to the current file. The first option is achieved by referencing dependencies with the `#include <...>` and `#import <...>` directives, the latter by `#include "..."` and `#import "..."`.

When the referenced dependency is located outside our project folder, we immediately run into problems when we want share our project. Somehow the dependencies have to find a way into the package we want to distribute. This can only happen by including a copy of that dependency within the package, implying that the path referencing to that dependency has to be adjusted. This appears to be impractical and error prone.

When the reference is located within our project folder, we run into another problem. In this case, the two projects are melted together into one, which again, makes it impractical to reference from inside another project.

As I plan to share at lease some of my work, I was looking for a way to organize the dependency structure of my projects that offers both: the ability to use code across different projects and the ability to easily create distributable packages that contain all necessary elements to be instantly compiled without further ado.

## Problem \#2: When ...?

It is worth mentioning that this brings up yet another question of how to deal with dependencies that receive further development. Discussing this is beyond the scope of this article, but some basic concepts shall be outlined here that underpin my path of decision making towards my favored model.

Modifying dependencies after a project has been considered stable, has always inherent problems. A bad update can possibly break functionality or the entire program. Therefor, following the golden rule of not changing any parts of the code after being declared as stable prevents from this kind of complications. The downside of this is that possible bug-fixes for the dependency will never find its way into projects that use it, because they reference to a fixed copy of this dependency at the state it was in when it was copied. In practice dependencies are updated until something changes in the API. That will generally keep incompatibilities away, but the only way to find out if everything still works as expected, is another episode of thorough testing. This is not always an option. So the general rule should be: do not update unless you have a compelling reason to do so.

## Solution to Problem \#1: Nesting

As the possibility to share a project with others is important to me, there is no way around keeping a copy of all dependencies within the project. The complications that might arise with this, get addressed by the solution to problem \#2, which is the use of git-modules. More on this later.

The great advantage of having all dependencies inside the project folder, is that the path referencing to the dependencies can stay untouched no matter where the copy of that reference lives. That saves time and prevents possible mistakes when adjusting.

An unwanted side-effect resulting from this approach is redundant nesting. It is very likely that a file, used by more than one module, is present in different sub-folders. Furthermore, the resulting folder structure may become unnecessary deep. As source files are usually small, this bares no practical problems for projects of the size I am working on. A way to avoid this possibly heavy nesting is, again,  adjusting the paths to the dependencies to point to a hierarchically parallel folder where the dependency then lives.

## Solution to Problem \#2: Git-submodules

After working with Git for a while I stumbled across 'git-submodules' which offers a way to nest an entire git repository within a folder of another. The nested git repository though can be set to a defined state, which is awesome. This offers a practical and very flexible solution to problem \#2. For more information on 'git-submodules' take a look inside the [Git documentation].

Now we can keep copies of other projects inside the project we currently reference it from, either pointing to a tag which is static or a branch that does potentially move. This amount of control is grained finely enough for my matters.

## Towards a practical folder structure

This section outlines a folder structure that incorporates the considerations elaborated above. The truly modular approach facilitates flexible usage of code across different projects while still being easy to handle in terms that it takes care of the dependency structure itself, and thus, being easy to bundle up and to share with other people.

Figure 1 below illustrates the hierarchical relationship of source files within the folder structure. Header files that are part of the project itself are placed in the "src/inc/" folder while header files from other projects are placed in the "src/sub/inc/" folder. Likewise, libraries that are part of the project itself are placed in the "src/lib/" folder while libraries from other projects are placed in the "src/sub/lib/" folder. Expert advisors, indicators and scripts go into the base folder for source files, which is "src/".

```
src/
├── expert.ex4
├── expert.mq4
├── inc
│   └── include.mqh
├── indicator.ex4
├── indicator.mq4
├── lib
│   ├── library.ex4
│   └── library.mq4
├── script.ex4
├── script.mq4
└── sub
    ├── inc
    │   └── submodule-0
    │       └── inc
    │           └── submodule-0_include.mqh
    └── lib
        └── submodule-1
            └── lib
                ├── submodule-1_library.ex4
                └── submodule-1_library.mq4
```

It is to mention that header files (.mqh) will always go into a dedicated "inc/" folder. This seems to be a bit clunky, but by this, header files can always be referenced in a unified way. Same applies for library files that go into their own dedicated "lib/" folder.

All dependencies that are not part of the actual project, (i.e. code that is shared with other projects) will go into the "sub/" folder (for sub-modules) and the respective sub-folders in a hierarchically parallel fashion. As this approach is kind of fractal, external projects will already have their header files in an "inc/" folder and library files in a "lib/" folder.

Although there are several advantages of using git-modules for managing sub-modules, as above mentioned, it does not make it mandatory to use it. The logic of this approach can still be maintained, when untracked copies of external projects are simply placed in the respective folders and managed manually.

## Summary

In this writing a workable approach on how to organize MQL projects is presented. It addresses many difficulties that arise from using code across projects and wrapping it up into distributable packages.

The most appealing part of this approach is its modularity, or its fractal nature. All components are truly independent of one another and changes introduced by ongoing development in some parts are managed in a secure and clean way.

By and large this makes development of MQL applications very robust and easy to maintain. I encourage everyone interested to share your thoughts and experiences.

[Git documentation]: https://git-scm.com/book/en/v2/Git-Tools-Submodules
