This page presents different guidelines that Xolotl developers should follow. This is still under development.

* [Contributing](#contributing)
* [Deployment and Testing](#deployment-and-testing)
* [Code Style](#code-style)
* [Pointers](#pointers)
* [Documentation](#documentation)
* [Git](#git)
* [Problem or Question](#problem-or-question)

Contributing
-----

You don't need to have write access to contribute to the development of Xolotl, but you need a Git account. We have decided that people that want to contribute but are not part of the core developers should use [pull requests](https://help.github.com/articles/about-pull-requests/). The process is the following:
* fork the repository from the main code page, there is an icon located in the top right corner
* clone your own forked repository and apply the changes you want using git add, git commit, git push, etc.
* when you are ready to merge your changes with the main repository, create a pull request 
* the request will be reviewed and accepted/commented 

Deployment and Testing
-----

Xolotl development is done through [Continuous Integration](http://en.wikipedia.org/wiki/Continuous_integration) and [Test Driven Development](http://en.wikipedia.org/wiki/Test-driven_development). This means that Xolotl has a lot of tests and it is expected that for every piece of code being committed there will be some sort of test or test update associated with it. [Boost Unit Tests](http://www.boost.org/doc/libs/1_56_0/libs/test/doc/html/index.html) are used, if Boost is not present on the machine where Xolotl is installed the tests won't run. See the [Build Configuration](https://sourceforge.net/p/xolotl-psi/wiki/Build%20Configuration/#boost-for-tests) page for more information on how to get Boost.

Code Style
-----

K&R is the preferred style of development on Xolotl. The code can be auto-formatted into K&R by hitting ctrl+shift+f when using the Eclipse editor. 

About the naming convention, the names should be as descriptive as possible. Depending on what is being named there are some rules to follow:

* class: noun starting with a upper case letter (example: InterstitialCluster)
* method: verb starting with a lower case letter (example: createReactionConnectivity)
* attribute: noun starting with a lower case letter (example: reactionRadius)

Underscores are mainly avoided, as well as the use of other special characters.

When including header files, the use of <> is preferred to "", meaning the corresponding CMakeLists must be updated.

Pointers
-----

The strategy in Xolotl is to use both shared pointers and raw pointers for optimization reasons. Smart pointers are excellent at managing memory, but they are expensive because their reference counting must be atomic. Raw pointers are fast, but should no longer (in C++11) be used directly in the creation and deletion of objects because they can be lost, corrupted or directly and unceremoniously deleted. The rule for Xolotl is that smart pointers should be used if a client class is going to be responsible for modifying the existence of an object (create it, delete it, reallocate it, etc.) or needs to know when such an event happens. Otherwise, raw pointers should be used. This is consistent with guidance from the broader [C++11 community](https://channel9.msdn.com/Events/GoingNative/GoingNative-2012/C-11-VC-11-and-Beyond).

Documentation
-----

In the code itself, every class, method, attribute should be documented using JavaDoc style. For methods, every parameter and/or return value has to be described using @param and @result. Almost every line of the code should be documented, even when an obvious operation is performed. This will not only help a new developper to understand the code, but also the one that is writting the code check that the code is actually doing what he/she wants it to do.

This wiki must be well documented too, sometimes it only means copying and pasting the documentation from the code to here, so it is not such a humongous task. Redundant documentation is better than no documentation.

Git
-----

[Git](https://git-scm.com/) is used to track changes and have different copies of the code at the same time. When committing to the repository, always write a clear comment message and end it with you initials and date. For instance "Writing an example of comment. SB 20170101".

Problem or Question
-----

To be updated.
